# Mainsail 与集成故障排查

仓库内置的是已经编译好的 Mainsail 前端产物；后端状态来自 Klipper 对象和 Moonraker 组件。Spoolman、OrcaSlicer 和前端都属于外围服务，外围服务故障不应被误判为机械换头故障。

## 症状：Mainsail 页面没有换头状态或页面打不开

**检查**

确认安装目录存在 `index.html`，并检查浏览器访问的目录是否是安装脚本使用的 `~/mainsail`。在 Klipper 控制台执行：

```gcode
QUERY_TOOL_STATUS
```

如果命令正常，后端对象已加载，问题集中在前端部署或 Web 服务路径。

**原因**

安装脚本从本仓库的 `mainsail/` 复制本地产物到 `~/mainsail`，更新时会保留现有 `config.json`。本地 `index.html` 缺失或目标目录不是有效前端安装会使脚本停止。

**恢复**

重新执行安装脚本的 Mainsail 选项，确认 `mainsail/index.html` 存在，并清除浏览器缓存后重新载入。不要从其他前端项目复制插件页面；本仓库只维护这套内置产物。

## 症状：Mainsail 能打开，但工具卡片数据为空/显示旧值

**检查**

在前端或对象查询中检查：

```text
multitool
multitool_clamp
multitool_filament
multitool_offsets
multitool_stats
multitool_touch_z
```

缺少某个对象通常意味着对应 section 没有启用；`multitool` 的 `orca_lane_sync_last` 可显示 Orca 同步状态。

**原因**

各可选模块只有在配置 section 存在时才注册对象；前端不会凭空生成模块。状态刷新依赖 Klipper/Moonraker 的对象更新和前端轮询。

**恢复**

先修复 Klipper 配置并 `RESTART`，再刷新页面。用 `QUERY_*` 命令确认后端数据，避免先修改前端代码。

## 症状：执行 `SYNC_ORCA_LANE_DATA` 提示 webhooks 不可用

**检查**

```gcode
QUERY_TOOL_STATUS
SYNC_ORCA_LANE_DATA
```

查看 `orca_lane_sync_last` 是否为 `webhooks unavailable` 或 `unavailable`。确认 Moonraker 正常运行，并确认 `moonraker.conf` 中有：

```ini
[multitool_lane_data]
```

**原因**

主模块通过 Klipper `webhooks.call_remote_method` 调用 Moonraker 的 `multitool_lane_data_update`。没有 webhook、组件未加载或调用失败时，只记录警告；不会影响基础 T 命令。

**恢复**

确认 Moonraker component 软链接指向本仓库的 `moonraker/components/multitool_lane_data.py`，补 section 后重启 Moonraker，再手动刷新。若暂时不用 Orca，忽略该警告即可。

## 症状：lane data 中没有颜色、材料或温度

**检查**

确认工具已经关联 Spoolman ID：

```gcode
SET_TOOL_SPOOL_ID TOOL=0 SPOOL_ID=123
QUERY_TOOL_STATUS
SYNC_ORCA_LANE_DATA
```

检查 Spoolman 中该 ID 是否存在 filament 元数据。

**原因**

Moonraker component 对每个通道写入 `laneN`。没有有效 ID 时写入空料盘；有 ID 但查不到 Spoolman 时仍保留 ID，颜色/材料/温度字段为空。明确未装料时组件内部会把 ID 视为 `0`，但空料盘的 API 输出是 `spool_id: null`，不是整数 `0`。

**恢复**

修正 Spoolman ID、Spoolman 服务连接和 filament 字段，再手动刷新。组件读取的字段候选是 `material`/`type`、`color_hex`/`color`、`nozzle_temperature`/`nozzle_temp`/`extruder_temp`、`bed_temperature`/`bed_temp`。

## 症状：切换工具没有同步 Spoolman 当前料盘

**检查**

确认：

- `[multitool] sync_active_spool: True`；
- 当前工具的 `spool_ids` 中 ID 大于 `0`；
- Moonraker 的 `[spoolman]` 已启用且 webhook 可用。

**原因**

切换完成后主模块调用 `spoolman_set_active_spool`，无有效映射时传递 `None`。关闭 `sync_active_spool` 会跳过活动料盘设置，但仍执行 lane data 同步。

**恢复**

用 `SET_TOOL_SPOOL_ID` 建立映射，重启/刷新 Moonraker 后再执行 `Tn`。查看日志中的 Spoolman 连接错误；没有 Spoolman 时保留功能关闭即可。

## 症状：Orca 看不到 lane data

**检查**

确认 Moonraker 数据库 namespace 是 `lane_data`，项目名称是 `lane0`、`lane1` 等；组件代码对应的查询路径是：

```text
/server/database/item?namespace=lane_data
```

**原因**

主模块只发送 remote method 请求；Moonraker component 才异步写数据库。组件未安装、section 未启用、工具数量为 0 或异步写入失败都会导致 Orca 看不到数据。

**恢复**

检查 Moonraker 日志中的 `multitool_lane_data` 错误，确认组件软链接和 `[multitool_lane_data]`。先不接 Spoolman，验证是否能看到空 lane 项，再逐步加入料盘 ID。

## 症状：不带 `EXTRUDER` 的压力提前作用到错误工具

**检查**

查看 `[multitool] default_pressure_advance_extruder`，以及当前活动工具对应的压力提前设置。插件默认值是 `extruder`，不是动态跟随 `current_tool`。

**原因**

该配置用于连接阶段覆写 Klipper 命令的默认 mux 入口；它把未指定 `EXTRUDER` 的 `SET_PRESSURE_ADVANCE` 定向到固定 section。只有显式指定 `EXTRUDER` 时才绕过该默认目标。

**恢复**

选择一个实际存在且应作为默认目标的 `[extruderN]`，或留空关闭覆写；OrcaSlicer 生成的 G-code 或宏应显式传入正确 `EXTRUDER`，不要依赖不明确的默认值。

相关页面：[Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend)、[Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman)、[OrcaSlicer lane data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)、[状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)。
