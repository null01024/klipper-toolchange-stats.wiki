# 架构与数据流

本项目把“工具状态与换头编排”放在 Klipper extras，把“lane_data 写入 Moonraker 数据库”放在 Moonraker component；机械动作仍属于用户提供的 G-code 宏。可选模块通过 Klipper 对象查找发现，未声明对应 section 时主流程跳过该分支。

实现依据：[`multitool.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool.py)、[`multitool_clamp.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_clamp.py)、[`multitool_filament.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_filament.py)、[`multitool_offsets.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_offsets.py)、[`multitool_stats.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_stats.py)、[`multitool_touch_z.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_touch_z.py)、[`multitool_lane_data.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/moonraker/components/multitool_lane_data.py)。

## 组件关系

```mermaid
flowchart LR
    User[用户 / OrcaSlicer G-code]
    Main[Klipper extras: multitool]
    Hooks[用户宏: release / pickup]
    Clamp[可选: multitool_clamp]
    Filament[可选: multitool_filament]
    Offsets[可选: multitool_offsets]
    Stats[可选: multitool_stats]
    Touch[可选: multitool_touch_z]
    Save[(save_variables\nmyvariables.cfg)]
    Webhooks[Klipper webhooks]
    Moon[Moonraker: multitool_lane_data]
    Spool[Moonraker: Spoolman]
    DB[(Moonraker database\nlane_data)]
    Mainsail[Mainsail 前端]
    Orca[OrcaSlicer]

    User --> Main
    Main --> Hooks
    Main -.入口/释放/抓取自检.-> Clamp
    Main -.换头前耗材解析/断料.-> Filament
    Main -.换头后应用偏移.-> Offsets
    Main -.阶段计时.-> Stats
    User --> Touch
    Main <--> Save
    Offsets <--> Save
    Stats <--> Save
    Main --> Webhooks
    Webhooks --> Moon
    Webhooks --> Spool
    Moon --> DB
    Mainsail --> Main
    Mainsail --> Clamp
    Mainsail --> Filament
    Mainsail --> Offsets
    Mainsail --> Stats
    Mainsail --> Touch
    Orca --> DB
```

图中的虚线表示模块是可选对象：主模块使用 `lookup_object(..., None)` 探测它们，未启用时对应功能不执行。Mainsail 读取 Klipper/Moonraker 提供的状态；它不是机械控制逻辑的拥有者。

## 启动与对象加载

1. Klipper 读取 `[multitool]`，`tool_count` 决定工具数量。
2. 主模块在 `klippy:connect` 阶段等待其它 G-code 宏完成注册，检测 `Tn`、`UNTOOL` 等命令冲突，然后注册自身命令。
3. 在 `klippy:ready` 阶段从 `save_variables` 恢复 `current_tool` 和 `tool_<n>_spool_id`，启动每秒一次的 `print_stats.state` 轮询，并触发 Spoolman/Orca/活动挤出机初始同步。
4. 夹紧模块和耗材模块分别在启动宽限期后处理没有真实按钮回调的初始状态；偏移和统计模块注册到主模块的同一打印状态轮询。

## 一次换头的调用链

```mermaid
sequenceDiagram
    participant G as G-code Tn/CHANGE_TOOL
    participant M as multitool
    participant F as filament (可选)
    participant C as clamp (可选)
    participant H as 用户钩子
    participant O as offsets (可选)
    participant S as stats (可选)
    participant V as save_variables

    G->>M: 请求目标工具
    M->>F: resolve_tool_for_pickup()
    F-->>M: 原工具或续打组替代工具
    M->>C: 入口期望 clamped/released
    M->>M: SAVE_GCODE_STATE、临时加速度、Z 抬升、清偏移
    M->>S: tc_begin()
    M->>H: multitool_release_tool TOOL=n
    H-->>M: 机械动作完成
    M->>C: 释放后期望 released
    M->>V: 保存 current_tool=-1
    M->>M: 同步活动挤出机/共享 E 队列
    M->>H: multitool_pickup_tool TOOL=n
    H-->>M: 机械动作完成
    M->>C: 抓取后期望 clamped
    M->>V: 保存 current_tool=n
    M->>M: 等待目标温度、可选挤出补偿
    M->>M: 恢复 G-code 状态和原加速度
    M->>S: tc_commit()
    M->>O: apply(n, base_tool)
```

入口检查失败时不会进入保存/抬升准备阶段；准备后任意钩子、温度、自检或同步错误都会经过 `finally` 恢复保存的 G-code 状态和原加速度。只有成功路径才提交统计。

## 工具状态和持久化

- `current_tool` 是主模块内存状态，持久化键名固定为 `current_tool`。启动时非法或越界值归一为 `-1`。
- Spoolman 映射键名为 `tool_<n>_spool_id`，由 `SET_TOOL_SPOOL_ID` 写入。
- 偏移模块读取 `<save_prefix><n>_offset_x/y/z`，默认是 `t<n>_offset_*`；缺失值按零。
- 自适应基准使用 `base_tool` 键。
- 统计模块使用 `tc_total_` 前缀（或用户配置的前缀），写入总次数、总耗时、三个阶段和七天 daily JSON。

## 耗材与断料数据流

```mermaid
flowchart TD
    Pin[耗材传感器 pin]
    Btn[Klipper buttons helper]
    Loaded[loaded[channel]]
    Print[print_stats.state]
    E[toolhead E 轴净送料]
    Runout{当前工具断料且 printing?}
    Delay{continue_length > 0?}
    Pause[PAUSE]
    Find[按续打组顺序找下一个 loaded 工具]
    Swap[CHANGE_TOOL / 复制温度 / RESUME]
    Stop[保持暂停并提示]

    Pin --> Btn --> Loaded
    Btn --> Runout
    Print --> Runout
    Runout -->|否| Ignore[仅更新状态]
    Runout -->|是| Delay
    Delay -->|是| E -->|达到长度| Pause
    Delay -->|否| Pause
    Pause --> Find
    Find -->|找到| Swap
    Find -->|没有| Stop
```

按钮回调不会直接执行长 G-code，而是登记 reactor 回调；处理器先发送暂停标志，再决定自动换头还是保持暂停。`runout_event_delay` 用于处理结束后的去抖窗口。

## 偏移、统计和集成边界

- 偏移模块只调用 `SET_GCODE_OFFSET`，不负责测量；Touch Z 与 `tools_calibrate` 是数据生产者。
- 统计模块由主模块调用 Python API，不注册用户可调用的统计命令；打印状态轮询由主模块单点提供。
- Orca 同步链路是 `multitool -> webhooks.call_remote_method -> multitool_lane_data_update -> lane_data`。Moonraker 组件查询 Spoolman 并写数据库；没有组件时主模块只记录不可用状态。
- Spoolman 活动料盘同步是另一条 webhook 调用 `spoolman_set_active_spool` 的链路，由 `sync_active_spool` 控制。

相关页面：[命令参考](https://github.com/null01024/klipper-toolchange-stats/wiki/G-Code-Reference)、[状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)、[备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)。
