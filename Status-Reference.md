# 状态参考

Klipper 对象状态可在仓库内置的 Mainsail 前端对象查询中看到，也可被 Jinja 宏通过 `printer.<对象名>` 读取。下面列出本项目各对象 `get_status()` 返回的字段；没有启用对应 section 时，该对象不存在。

实现依据：[`multitool.py#get_status`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool.py)、[`multitool_clamp.py#get_status`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_clamp.py)、[`multitool_filament.py#get_status`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_filament.py)、[`multitool_offsets.py#get_status`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_offsets.py)、[`multitool_stats.py#get_status`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_stats.py)、[`multitool_touch_z.py#get_status`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_touch_z.py)。

## `multitool`

| 字段 | 类型/初始值 | 含义 |
| --- | --- | --- |
| `current_tool` | 整数，`-1` | 当前工具；`-1` 表示无工具。启动时从 `save_variables.current_tool` 恢复，非法值会归一为 `-1`。 |
| `base_tool` | 整数，`-1` | 偏移自适应基准工具，由 `multitool_offsets` 维护。 |
| `tool_count` | 整数 | `[multitool] tool_count`。 |
| `active` | 布尔值 | 是否正在执行换头流程。 |
| `change_from_tool` | 整数，`-1` | 当前切换开始时的旧工具；空闲时重置为 `-1`。 |
| `change_to_tool` | 整数，`-1` | 当前切换目标；空闲时重置为 `-1`。 |
| `tools` | 字符串数组 | `['T0', 'T1', ...]`。 |
| `spool_ids` | 整数数组 | 每个工具关联的 Spoolman ID；未设置为 `0`。 |
| `sync_active_spool` | 布尔值 | 是否同步 Spoolman 当前料盘。 |
| `sync_orca_lane_data` | 布尔值 | 当前代码固定为 `True`。 |
| `orca_lane_sync_last` | 字符串 | 最近一次状态：初始 `disabled`，无 webhook 为 `webhooks unavailable`，请求成功为 `requested`，调用失败为 `unavailable`。 |
| `sync_active_extruder` | 布尔值 | 是否执行活动挤出机同步。 |
| `sync_extruder_motion` | 布尔值 | 是否同步共享 E 步进的运动队列。 |
| `extruder_motion_sync_stepper` | 字符串 | 被同步的共享步进名称。 |
| `default_pressure_advance_extruder` | 字符串 | 未指定 `EXTRUDER` 时的压力提前目标。 |
| `extrude_compensation_length` | 浮点数 | 换头回抽/补偿长度，mm。 |
| `extrude_compensation_speed` | 浮点数 | 换头回抽/补偿速度，mm/min。 |
| `min_extrude_temps` | 浮点数组 | 每个 `[extruderN]` 的 `min_extrude_temp`，缺失时为 `170.0`。 |

## `multitool_clamp`

| 字段 | 值 |
| --- | --- |
| `state` | `clamped`、`released` 或 `unknown`。 |
| `raw_state` | `PRESSED`、`RELEASED` 或 `UNKNOWN`。 |
| `seeded` | 布尔值。启动后未收到真实按钮上报、但入口校验按期望状态种子化时为 `True`；任何真实回调会变为 `False`。 |

不要把 `seeded=True` 当作传感器确认，它只是为了避免开机后按钮电平没有变化导致第一次换头永久处于未知状态。

## `multitool_filament`

| 字段 | 类型/含义 |
| --- | --- |
| `tool_count` | 工具/通道数。 |
| `loaded` | 布尔值数组；启动回调尚未到达时元素可能为 `null`，宽限期结束仍未上报的元素会被设为 `false`。 |
| `runout_enabled` | 是否配置了至少一个有效 `continuation_groups`。 |
| `continuation_groups` | 有序的整数数组数组，例如 `[[0, 1], [2, 3]]`。 |
| `runout_continue_length` | 延后续打长度，mm。 |
| `runout` | 见下表。 |

`runout` 子对象：

| 字段 | 类型/含义 |
| --- | --- |
| `active` | 是否正在处理断料，包含延后消耗阶段。 |
| `tool` | 断料工具编号；空闲时为 `-1`。延后阶段记录触发工具。 |
| `remaining_mm` | 延后阶段还需净送料的长度；非延后阶段为 `0.0`。 |
| `continue_length` | 当前配置的延后长度。 |

`remaining_mm` 使用 toolhead E 轴绝对位置的增量计算，回抽会抵消已消耗量；手动暂停、补料、换头、工具变化或打印结束会取消延后计时。

## `multitool_offsets`

| 字段 | 类型/初始值 | 含义 |
| --- | --- | --- |
| `applied_x` | 浮点数，`0.0` | 最近一次应用的 X 偏移。 |
| `applied_y` | 浮点数，`0.0` | 最近一次应用的 Y 偏移。 |
| `applied_z` | 浮点数，`0.0` | 最近一次实际应用的 Z 偏移；自适应开启时是差值。 |
| `applied_tool` | 整数，`-1` | 最近应用偏移的工具。 |
| `applied_base` | 整数，`-1` | 最近应用时使用的基准工具。 |
| `adaptive` | 布尔值 | `z_offset_adaptive` 配置值。 |

偏移对象只报告最近一次应用值，不包含所有 `tN_offset_*` 原始持久化变量。原始变量在 `save_variables` 对象中。

## `multitool_stats`

统计状态包含四个部分：

```text
tc_current: {active, elapsed, stages, active_stage}
tc_print:   {count, elapsed, stages}
tc_total:   {count, elapsed, stages}
tc_daily:   [{date, count}, ...]  # 最近 7 天，按日期升序
```

其中 `stages` 固定包含 `release`、`pickup`、`heat_wait` 三个浮点秒数。

| 部分 | 字段说明 |
| --- | --- |
| `tc_current.active` | 当前是否正在计时。 |
| `tc_current.elapsed` | 当前换头已耗时；空闲时为最近一次重置后的值。 |
| `tc_current.stages` | 当前各阶段累计/进行中耗时。 |
| `tc_current.active_stage` | 正在执行的阶段名或 `null`。 |
| `tc_print.count` / `tc_total.count` | 本次打印/历史成功换头次数。 |
| `tc_print.elapsed` / `tc_total.elapsed` | 本次打印/历史成功换头总秒数。 |
| `tc_print.stages` / `tc_total.stages` | 各阶段总秒数。 |
| `tc_daily` | 固定七个日期项，日期由本机日期生成；没有记录的日期 `count=0`。 |

统计模块没有手动查询命令；启用后自动跟随 `print_stats.state`。从非打印态进入 `printing` 时重置本次统计；从 `printing` 进入 `complete`、`cancelled`、`error` 或 `standby` 时输出报告。`paused -> printing` 不会重置。

## `multitool_touch_z`

| 字段 | 类型/含义 |
| --- | --- |
| `last_z` | 最近一次探测结果，尚未探测时为 `null`。 |
| `last_tool` | 最近一次校准命令记录的工具，尚未校准时为 `null`。单独执行 `TOUCH_Z_PROBE` 不会更新该字段，因此它可能仍保留上一次校准命令的工具编号。 |
| `last_samples` | 最近一轮样本数组。 |
| `tools` | 以字符串工具编号为键的对象，如 `{'0': {'z': 12.3}}`；仅包含本次运行内已测量的工具。 |
| `base_tool` | 配置中的基准工具编号。 |
| `calibration` | 校准点和速度信息，见下表。 |

`calibration` 字段为 `x`、`y`、`z`、`clearance`、`probe_start_z`、`lower_margin`、`travel_speed`、`z_speed`。未配置 `calibration_x/y` 时对应值为 `null`，`probe_start_z` 仍按 `calibration_z + clearance` 计算，`lower_margin` 按 `probe_depth - clearance` 计算。

## `multitool_rgb`

加载 RGB 接线段后可通过 Moonraker 查询此对象。只读查询命令和按现象排查的步骤见[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)。

| 字段 | 含义 |
| --- | --- |
| `backend` | `static` 为原生常亮输出，`led_effect` 为 LED Effect 动画引擎。 |
| `states` | 从 T0 开始排列的每工具状态，即使灯柱使用常亮输出也会更新。 |
| `binding` | Klipper 就绪后，`spool_ids` 从 T0 起列出绑定的料盘 ID，`0` 表示未绑定。`token` 用于组件识别本次绑定，无需手填。 |

## Moonraker `lane_data`

启用 `[multitool_lane_data]` 后，组件为每个通道写入数据库 namespace `lane_data` 的 `lane<n>` 项。每项包含：

```json
{
  "color": "",
  "material": "",
  "bed_temp": "",
  "nozzle_temp": "",
  "scan_time": "",
  "lane": "0",
  "spool_id": null
}
```

有有效 Spoolman ID 时，`spool_id` 为整数，并尽力填充 Spoolman filament 的 `material`/`type`、`color_hex`/`color`、`nozzle_temperature`/`nozzle_temp`/`extruder_temp` 和 `bed_temperature`/`bed_temp`。通道明确未装料时，组件内部把 ID 按 `0` 处理，但写入 API 的空 payload 中 `spool_id` 是 JSON `null`，不是整数 `0`。缺少 Spoolman 或查询失败不会抛给 Klipper 换头流程，详情见[OrcaSlicer lane data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)。

相关页面：[G-code 命令参考](https://github.com/null01024/klipper-toolchange-stats/wiki/G-Code-Reference)、[配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)、[架构与数据流](https://github.com/null01024/klipper-toolchange-stats/wiki/Architecture-and-Data-Flow)。
