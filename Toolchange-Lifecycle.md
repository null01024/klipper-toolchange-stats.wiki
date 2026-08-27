# 换头完整生命周期

本页解释 `T0`、`T1`、`CHANGE_TOOL T=n` 和 `UNTOOL` 进入插件后的实际执行顺序。它是排查“机械动作看起来完成，但状态、挤出或偏移不对”的基础。

![工具头切换前端动画](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/home-toolchange.gif)

> 换头进行时，Mainsail 会显示目标工具、释放、抓取和等温阶段。动画是过程提示，不代替机械状态和夹具检查。

插件的主入口在 `klipper/extras/multitool.py` 的 `_do_change_tool()`。工具编号从 `0` 开始：`T0` 对应 `[extruder]`，`T1` 对应 `[extruder1]`，依此类推。`current_tool=-1` 表示当前没有热端。

## 触发方式

在 Mainsail 中点击非当前工具编号会发送对应的 `Tn`；再次点击当前绿色工具会发送 `UNTOOL`。以下命令和这两个界面操作最终都会进入同一条主流程：

```gcode
T0
T1
CHANGE_TOOL T=1
CHANGE_TOOL T=-1
UNTOOL
```

`CHANGE_TOOL T=-1` 和 `UNTOOL` 都表示卸下当前热端。`UNTOOL` 另外支持在 XYZ 尚未完整归位时执行准备动作，详见 [首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)。

## 时序

```mermaid
sequenceDiagram
    participant G as G-code
    participant MT as multitool
    participant C as 夹紧检测
    participant R as release 钩子
    participant P as pickup 钩子
    participant H as 热端/挤出
    participant SV as save_variables

    G->>MT: Tn / CHANGE_TOOL T=n / UNTOOL
    MT->>MT: 检查 active，拒绝递归换头
    MT->>MT: 可选：耗材组解析实际工具
    alt 目标等于当前工具
        MT->>MT: 应用偏移、同步 active extruder、同步料盘
        MT-->>G: 无机械动作，完成
    else 需要机械切换
        MT->>C: 入口状态检查
        MT->>MT: SAVE_GCODE_STATE、切 accel、抬 Z、清偏移
        alt 已安装旧工具
            MT->>H: 释放前回抽（达到 min_extrude_temp 才执行）
            MT->>R: multitool_release_tool TOOL=old
            R-->>MT: M400 后返回
            MT->>C: 检查 released
            MT->>SV: current_tool=-1
        end
        alt 目标不是无工具
            MT->>H: 切换 active extruder/运动队列
            MT->>P: multitool_pickup_tool TOOL=new
            P-->>MT: M400 后返回
            MT->>C: 检查 clamped
            MT->>SV: current_tool=new
            MT->>H: 等待目标温度并执行抓取后补偿
        end
        MT->>MT: 恢复 G-code 状态和原始加速度
        MT-->>G: 成功或抛出错误
    end
```

## 主流程逐步说明

1. **重入保护**：`active=True` 时再次调用 `Tn`、`CHANGE_TOOL` 或 `UNTOOL` 会立即报错。换头钩子不能递归调用这些命令。
2. **耗材解析**：配置了 `multitool_filament` 时，目标通道可能按 `continuation_groups` 被解析为同组中实际有料的通道。没有可用替代时，温度命令会回退到原通道；换头行为应按 [耗材检测与续打页面](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection) 检查。
3. **无动作早退**：目标与 `current_tool` 相同，不执行释放/抓取机械动作，但会刷新工具偏移、active extruder 和料盘/lane 数据。
4. **入口检查**：有夹紧模块时，旧工具存在就必须先是 `clamped`；当前无工具就必须是 `released`。检查不通过时不会进入保存状态和机械动作。
5. **准备阶段**：保存名为 `_tc_change_tool` 的 G-code 状态，临时使用 `accel_swap`，以 `G91` 相对抬升 `z_hop`，再切回 `G90`。如果原本无工具，还会把 Z 移到 `untool_safe_z`。启用偏移模块时，机械动作前清除当前 G-code 偏移。
6. **释放旧工具**：先尝试按 `extrude_compensation_length` 回抽；温度不足时只记录提示并跳过。然后调用 `multitool_release_tool TOOL=<旧编号>`，等待夹紧开关确认已释放，再持久化 `current_tool=-1`。
7. **抓取新工具**：先执行 `ACTIVATE_EXTRUDER`；共享物理 E 步进时还执行 `SYNC_EXTRUDER_MOTION`。调用 `multitool_pickup_tool TOOL=<新编号>`，等待钩子返回后检查 `clamped`，再写入新的 `current_tool`。
8. **等温和补偿**：目标热端的目标温度大于 `50` °C 时执行 `TEMPERATURE_WAIT`，允许范围为目标值的 `±1.5` °C。之后尝试抓取后补偿挤出。
9. **收尾**：无论成功或失败，只要准备阶段已经完成，就恢复 `_tc_change_tool` 状态并恢复换头前的加速度。成功才提交统计；失败会丢弃本次统计并重新同步当前状态。
10. **应用偏移**：成功切换到具体工具后，最后调用偏移模块应用 `tN_offset_x/y/z`；如果启用了自适应 Z，基准工具由偏移模块管理。

## 失败时的状态语义

插件使用 `try/finally` 恢复 G-code 状态和加速度，但它不能把已经完成的机械动作自动倒放。失败后的记录取决于流程已经越过哪个持久化点：

- 释放钩子返回并通过可选的释放校验之前失败，通常仍记录旧工具；机械动作是否已经部分发生仍要现场确认。
- 释放确认后会写入 `current_tool=-1`；随后在抓取钩子内或抓取校验前失败时，记录保持 `-1`。
- 抓取钩子返回并通过可选的夹紧校验后会立即写入新工具；此后的等温超时或抓取后挤出补偿失败，仍记录新工具，即使整次换头不会计入成功统计。

因此不能只凭错误阶段猜测物理状态。此时不要立即重复 `Tn`，先：

1. 急停或暂停运动，确认工具没有卡在路径中。
2. 比较 Mainsail 中的绿色工具编号与机器实际挂载工具；两者不一致时再查看控制台日志和 `QUERY_TOOL_STATUS`。
3. 现场确认夹紧状态、实际挂载工具和停靠坞状态。
4. 按 [状态与持久化](https://github.com/null01024/klipper-toolchange-stats/wiki/State-and-Persistence) 的修复步骤对齐物理状态和记录状态。

换头钩子或夹紧检查抛错时，统计模块不会把未完成的过程计入成功次数。`active` 会在清理路径中恢复为 `False`。

## 安全要求

- 第一次调试必须空载、无打印任务、低速，并且手边有急停；把操作者的手和工具移出运动范围。
- 先用很小的 `feed_safe`、`feed_fast`、`feed_slow` 和 `z_hop` 验证几何方向，再逐步提高速度。
- 每个自定义钩子末尾必须有 `M400`，确保运动队列清空后才让主流程继续。
- 钩子内部禁止调用 `Tn`、`CHANGE_TOOL`、`UNTOOL`，也不要调用会间接触发换头的宏。
- 不要在未确认 `current_tool` 与实际工具一致时开始打印；状态错位时先执行恢复流程。

## 验证清单

完成配置后，在 Mainsail 中逐步完成：XYZ 归零、点击工具 `0`、等待动作完成、点击工具 `1`、再次等待、点击当前绿色的工具 `1` 卸下。每一步都观察换头阶段动画，并确认最终绿色编号依次为 T0、T1、无工具。

<details>
<summary>需要验证 G-code 入口时</summary>

按下面顺序逐条发送，不要一次粘贴：

```gcode
QUERY_TOOL_STATUS
M400
T0
M400
QUERY_TOOL_STATUS
T1
M400
QUERY_TOOL_STATUS
UNTOOL
M400
QUERY_TOOL_STATUS
```

</details>

预期结果：每次机械动作都完成并停在安全位置；`current_tool` 依次为 `T0`、`T1`、无热端；重启后持久化值与实际状态一致；换头前后的加速度和 G-code 模式恢复；没有“当前正在换头中，禁止重入”的报错。

## 常见错误与恢复

| 现象 | 原因 | 安全恢复 |
| --- | --- | --- |
| `当前正在换头中，禁止重入` | 钩子或被钩子调用的宏递归触发换头 | 急停/暂停，删除递归调用，重启后重新核对物理状态 |
| `用户钩子 ... 未定义` | 两个必需宏没有注册，或名称拼写错误 | 在配置中实现两个宏，重启 Klipper |
| 入口夹紧检查失败 | `pin` 电平修饰符错误，或物理状态与记录不符 | 不重复执行机械动作，先用夹紧状态命令和现场检查对齐状态 |
| 抓取后 `clamped` 检查失败 | 工具没有完全进入坞位/磁吸位置，或检测开关未触发 | 急停，手动确认无干涉后低速单步调整钩子路径 |
| 温度等待超时 | 目标热端没有升温、传感器/section 不匹配 | 停止打印，分别检查 `[extruderN]`、加热器和目标温度 |
| 偏移清零后位置异常 | 偏移值未校准或自适应基准未建立 | 先保持空载，查询偏移值并按校准页面重新测量 |

相关页面：[自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks)、[CxChanger 完整示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)、[首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)、[G-code 命令参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Basic-G-Code-Usage)。
