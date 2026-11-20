# 配置参考

配置语法是 Klipper 配置语法。除特别说明外，省略项使用源码中的默认值；数值单位沿用代码读取方式。修改后需要重启 Klipper。

配置加载与最小安装步骤见[QuickStart](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)和[安装与文件布局](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)。

## `[save_variables]`

主模块用它保存当前工具和每个工具的 Spoolman ID；偏移模块和统计模块也通过它持久化数据。仓库模板使用：

```ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg
```

这是主换头流程的必需依赖，不只是重启持久化选项。释放确认后和抓取确认后，主模块都会无条件执行 `SAVE_VARIABLE`；缺少该 section 时，机械动作可能已经发生，流程才因 `Unknown command: SAVE_VARIABLE` 中止并留下状态错位。必须保留唯一一个可写的 `[save_variables]` section。不要把 `myvariables.cfg` 当作普通配置文件手工编辑，使用插件命令或 `SAVE_VARIABLE` 写入。

## `[multitool]`

这是必需的主 section。

| 项目 | 默认值 | 约束/作用 |
| --- | --- | --- |
| `tool_count` | 必填 | 整数 `1..16`。注册 `T0` 到 `T{n-1}`，并决定 `spool_ids`、工具温度和耗材通道数量。 |
| `z_hop` | `0.4` | `>=0`，mm。真正切换前的相对抬升。 |
| `feed_z` | `600` | `>=1`，mm/min。Z 抬升速度。 |
| `accel_swap` | `8000` | `>0`，mm/s²。换头钩子期间临时使用，结束后恢复原值。 |
| `untool_safe_z` | `10` | `>=0`，mm。从无工具状态抓取第一个工具时先移动到的绝对 Z。 |
| `untool_unhomed_prepare` | `True` | 布尔值。`UNTOOL` 在当前有工具且 XYZ 未全部归位时，先归位缺失的 X/Y，设置运动学 Z=0，再相对抬升 10 mm。 |
| `sync_active_spool` | `True` | 布尔值。切换后通过 Moonraker webhook 调用 `spoolman_set_active_spool`；关闭后不设置 Spoolman 当前料盘，但仍可进行 Orca 同步。 |
| `sync_active_extruder` | `True` | 布尔值。切换时执行 `ACTIVATE_EXTRUDER EXTRUDER=<section>`。关闭时也不会执行主模块的运动队列同步。 |
| `sync_extruder_motion` | `True` | 布尔值。把共享物理 E 步进的运动队列同步到当前 `[extruderN]`；独立 E 步进结构应设为 `False`。 |
| `extruder_motion_sync_stepper` | `extruder` | 共享 E 步进名称。`sync_extruder_motion=True` 时不能为空。 |
| `default_pressure_advance_extruder` | `extruder` | 未指定 `EXTRUDER` 的 `SET_PRESSURE_ADVANCE` 默认目标。空字符串关闭插件的默认目标覆写。目标必须是已注册的 Klipper `EXTRUDER` mux 入口。 |
| `extrude_compensation_length` | `0.0` | `>=0`，mm。释放前回抽和抓取后挤出的共用长度；`0` 关闭。 |
| `extrude_compensation_speed` | `1800` | `>0`，mm/min。补偿回抽/挤出速度。 |

### 工具与挤出机映射

主模块固定使用以下 section 名称：

```text
T0 -> [extruder]
T1 -> [extruder1]
T2 -> [extruder2]
...
```

`sync_active_extruder=True` 时目标 section 不存在会在换头时报告错误。每个 `[extruderN]` 的 `min_extrude_temp`（若存在，必须 `>=0`）会被读取；未配置时插件使用 `170` °C。补偿挤出仅在当前温度达到该值时执行，不会为了补偿动作自动升温。

### 固定行为

Orca `lane_data` 同步在当前源码中固定开启，没有 `[multitool]` 配置项可以关闭。`SET_PRESSURE_ADVANCE` 的默认目标覆写发生在插件连接阶段；Klipper 未注册该命令、mux key 不是 `EXTRUDER`、目标入口不存在或默认入口不存在时，启动会报错。

## `[multitool_clamp]`

可选的夹紧开关检查模块：

| 项目 | 默认值 | 约束/作用 |
| --- | --- | --- |
| `pin` | 必填 | 通过 Klipper `buttons` helper 注册。`PRESSED` 映射为 `clamped`，`RELEASED` 映射为 `released`。可使用 Klipper 的 `!`、`^`、`~` 修饰符。 |
| `settle_ms` | `50` | 整数 `>=0`，每次入口/动作后校验前执行 `M400`，再等待该毫秒数。 |

主流程会在入口、释放后、抓取后分别按期望状态校验。启动后 2 秒仍未收到按钮回调时，首次校验会按期望状态做一次种子化并警告；这不是电气状态的真实确认。详情见[夹紧检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Clamp-Detection)和[启动故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup)。

## `[multitool_filament]`

可选的耗材传感器和断料续打模块。通道数量直接复用 `tool_count`，没有 `channel_count` 配置项。

| 项目 | 默认值 | 约束/作用 |
| --- | --- | --- |
| `pin_0` ... `pin_{n-1}` | 全部必填 | 每个工具通道一个按钮输入。`PRESSED` 表示已装载，`RELEASED` 表示已卸载；支持 `!`、`^`、`~`。 |
| `boot_grace_s` | `5.0` | `>=0`，秒。启动后等待按钮状态；仍未上报的通道最终种子化为未装载。 |
| `runout_event_delay` | `3.0` | `>=0`，秒。一次处理结束后，抑制重复断料事件的时间。 |
| `continuation_groups` | 空 | 形如 `[0,1],[2,3]` 的有序组。编号必须在工具范围内；一个工具不能出现在多个组。空值关闭自动断料处理。 |
| `runout_continue_length` | `0.0` | `>=0`，mm。断料后先让打印继续消耗的净送料长度；`0` 表示立即暂停/续打。 |
| `runout_continue_poll_s` | `0.3` | `>=0.05`，秒。延后续打期间轮询 E 轴位置的间隔。 |

配置示例：

```ini
[multitool_filament]
boot_grace_s: 5
continuation_groups: [0,1],[2,3]
runout_continue_length: 50
pin_0: ^multihotend:IO0
pin_1: ^multihotend:IO1
pin_2: ^multihotend:IO2
pin_3: ^multihotend:IO3
```

组解析时，非数字、越界编号、重复出现在多个组都会成为配置错误。未配置组时，传感器仍更新 `loaded`，普通换头的无料检查仍有效，但打印中断料只提示，不自动暂停/续打。

## `[multitool_rgb]` 和 `[multitool_rgb effects]`

启用 RGB 后，两段配置都在 `multitool/multitool_rgb_effects.cfg` 中。接线段使用 `pins` 驱动数据引脚，或用 `leds` 引用已有灯带。亮度上限默认 `0.30`，冷却阈值默认 50 °C。灯效段可以分别配置六种状态的图层。全部参数、接线示例和默认灯效见[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)。

## `[multitool_offsets]`

可选的 XYZ 偏移应用模块：

| 项目 | 默认值 | 作用 |
| --- | --- | --- |
| `z_offset_adaptive` | `False` | 为 `True` 时，每次真正开始打印会清除 `base_tool`；首次应用偏移的工具自动成为本次打印 Z 基准，实际应用 `tool_z - base_z`。 |
| `save_prefix` | `t` | 偏移变量前缀。默认读取 `t0_offset_x`、`t1_offset_y` 等。应与 Touch Z 的 `save_prefix` 保持一致。 |

偏移值从 `[save_variables]` 读取；缺失或不可转换时按 `0.0`。每次切换准备阶段先清除 G-code 偏移，切换成功恢复保存状态后再应用目标工具偏移。详见[工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)。

## `[multitool_stats]`

可选的自动换头计时模块，不注册手动 G-code 命令：

| 项目 | 默认值 | 约束/作用 |
| --- | --- | --- |
| `persist_keys_prefix` | `tc_total_` | 持久化键前缀；会生成 `count`、`elapsed`、`release`、`pickup`、`heat_wait`、`daily` 六类键。 |
| `boot_banner_delay_s` | `5.0` | `>=0`，秒。启动后显示历史摘要的延迟；`0` 不显示摘要。 |

统计按 `release`、`pickup`、`heat_wait` 三阶段计时。只有完整成功的换头提交到本次打印、历史累计和最近 7 天窗口；钩子异常或自检失败会丢弃本次计时。

## `[multitool_touch_z]`

可选的独立接触式 Z 探测模块。它可以使用独立 `pin`，或复用 `[stepper_z]` 的 `endstop_pin`。

| 项目 | 默认值 | 约束/作用 |
| --- | --- | --- |
| `use_z_endstop` | `False` | 为 `True` 时从 Z rail 获取 `[stepper_z]` 的 endstop，忽略独立 `pin`。 |
| `pin` | 条件必填 | `use_z_endstop=False` 时必填，作为 `endstop` pin 注册。 |
| `save_prefix` | `t` | 保存 `<prefix><tool>_offset_z`，如 `t1_offset_z`。 |
| `base_tool` | `0` | 非负整数，保存相对 Z 偏移的基准工具。其他工具前必须先校准它。 |
| `speed` | `2.0` | `>0`，mm/s，向下探测速度。 |
| `lift_speed` | `5.0` | `>0`，mm/s，采样回撤和最终抬升速度。 |
| `sample_retract_dist` | `2.0` | `>=0`，mm，采样间回撤距离。 |
| `samples` | `3` | 整数 `1..20`。 |
| `samples_result` | `median` | 只能是 `median` 或 `average`。 |
| `samples_tolerance` | `0.05` | `>=0`，mm，同一轮采样的最大极差。 |
| `samples_tolerance_retries` | `3` | 整数 `0..20`，极差超限时的整轮重试次数。 |
| `probe_depth` | `5.0` | `>0`，mm，单次最大向下距离。 |
| `final_lift_z` | `2.0` | `>=0`，mm，探测完成后的抬升距离。 |
| `clear_xy_offset` | `False` | 校准前为 `True` 时清除 XYZ 偏移；否则只清除 Z 偏移。 |
| `calibration_x` | 未设置 | 自动工具校准点 X；使用 `TOUCH_Z_CALIBRATE_TOOL` 时必填。 |
| `calibration_y` | 未设置 | 自动工具校准点 Y；使用 `TOUCH_Z_CALIBRATE_TOOL` 时必填。 |
| `calibration_z` | `0.0` | 校准点预期触发 Z，用于计算 `probe_start_z`。 |
| `calibration_clearance` | `sample_retract_dist` | `>=0`，mm；自动校准时必须小于 `PROBE_DEPTH`。 |
| `calibration_travel_speed` | `100.0` | `>0`，mm/s，移动到校准点的速度。 |
| `calibration_z_speed` | `lift_speed` | `>0`，mm/s，移动到起始 Z 的速度。 |

最小独立 pin 示例：

```ini
[multitool_touch_z]
pin: ^multihotend:IO4
calibration_x: 112.5
calibration_y: -4
```

复用 Z 限位时设置 `use_z_endstop: True`，并确保可访问的 Z rail 存在 `[stepper_z] endstop_pin`。详情见[Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)。

## `[multitool_lane_data]`（Moonraker）

这是仓库提供的 Moonraker component，不读取配置项。只需在 `moonraker.conf` 增加：

```ini
[multitool_lane_data]
```

组件注册 remote method `multitool_lane_data_update`，再把每个工具写入数据库 namespace `lane_data` 的 `lane0`、`lane1` 等项目。Spoolman 查询由 Moonraker 组件完成；详见[OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)和[前端与集成故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Frontend-and-Integrations)。

## 仓库模板中的其他 section

`multitool_config.cfg` 还包含温度覆写宏 `M104`/`M109`；`calibration.cfg` 包含 `_TOOL_CALIB_VARS`、`CALIBRATE_TOOL`、`CALIBRATE_ALL_TOOLS` 等宏。选择 CxChanger 时，安装器从 `profiles/toolchange/10-cxchanger.conf` 生成 `change_tool.cfg`，其中包含 `_multitool_cfg`、`_release_tool`、`_pickup_tool`，并按工具数量展开 dock 坐标变量。这些宏的可调参数来自各自的 cfg 文件，不是 Python module 的 `config.get*` 参数；Profile 接口见 [Profile 配置格式](https://github.com/null01024/klipper-toolchange-stats/wiki/Profile-Format)，使用方法见 [CxChanger 示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)。
