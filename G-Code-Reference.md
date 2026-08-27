# G-code 命令参考

本文列出 `klipper-toolchange-stats` 在 Klipper 中注册的命令，以及仓库随配置模板提供的宏。命令名不区分大小写；参数名按 Klipper 的惯例写成大写。

实现依据：[`klipper/extras/multitool.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool.py)、[`multitool_filament.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_filament.py)、[`multitool_clamp.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_clamp.py)、[`multitool_touch_z.py`](https://github.com/null01024/klipper-toolchange-stats/blob/main/klipper/extras/multitool_touch_z.py)。

## 主模块命令

以下命令由 `[multitool]` 注册。`tool_count` 决定实际注册多少个 `Tn` 命令。

| 命令 | 参数 | 行为 |
| --- | --- | --- |
| `T0` ... `T{tool_count-1}` | 无 | 请求切换到指定工具。工具编号从 `0` 开始，最大为 `tool_count-1`。耗材模块可能先把无料请求解析为同组替代工具；只有解析后的实际目标已经是当前工具时，才跳过机械动作并刷新偏移、活动挤出机和耗材集成。 |
| `UNTOOL` | 无 | 卸下当前工具，等价于 `CHANGE_TOOL T=-1`。如果启用了 `untool_unhomed_prepare`，且当前有工具、XYZ 未全部归位，插件会先归位缺失的 X/Y，临时执行 `SET_KINEMATIC_POSITION Z=0`，再相对抬升 10 mm。 |
| `CHANGE_TOOL` | `T=<整数>`，范围 `-1..tool_count-1` | 通用切换入口。`T=-1` 表示卸下工具；其他值表示抓取对应工具。缺少 `T`、非整数或越界都会报错。 |
| `QUERY_TOOL_STATUS` | 无 | 输出内存中的当前工具、`save_variables` 中的持久化工具、Z 偏移基准、工具数量、每个工具的 Spoolman ID、Orca `lane_data` 同步结果和挤出补偿参数。 |
| `SET_TOOL_SPOOL_ID` | `TOOL=<整数>`、`SPOOL_ID=<整数>` | 将工具通道关联到 Spoolman 料盘 ID，并通过 `SAVE_VARIABLE` 保存为 `tool_<n>_spool_id`。`SPOOL_ID=0` 清除关联。若该工具当前正在使用，会立即刷新活动料盘和 Orca 数据。 |
| `SYNC_ORCA_LANE_DATA` | 无 | 强制请求一次 OrcaSlicer 的 `lane_data` 同步，然后输出“已请求刷新”消息。无 Moonraker webhook 或组件时只会记录警告，不会伪造数据。 |

### 切换流程中的副作用

一次真正的切换按以下顺序执行：

1. 检查是否已有切换在执行，并检查可选的夹紧状态和耗材状态。
2. 保存 G-code 状态，临时设置 `accel_swap`，使用相对模式抬升 `z_hop`；从无工具状态开始时，再移动到 `untool_safe_z`。
3. 清除已有的 G-code XYZ 偏移。
4. 释放旧工具，释放后检查夹紧状态并把当前工具设为无工具。
5. 同步目标挤出机和运动队列，执行抓取宏，抓取后检查夹紧状态。
6. 保存当前工具，等待目标工具温度，执行可选的抓取后挤出补偿。
7. 恢复 G-code 状态和原来的加速度；若启用偏移模块，最后应用目标工具偏移。

用户钩子必须实现为 `multitool_release_tool TOOL=<n>` 和 `multitool_pickup_tool TOOL=<n>`。钩子自身不应调用 `T*`、`CHANGE_TOOL` 或 `UNTOOL`，否则会触发重入保护。完整配置见[自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks)和[CxChanger 示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)。

## 温度命令

仓库模板把 Klipper 原始命令重命名为 `M99104` 和 `M99109`，再提供按工具处理的 `M104`、`M109` 宏。若没有包含模板中的宏，下面两个辅助命令仍可由 `[multitool]` 直接使用。

### `MULTITOOL_SET_TEMPERATURE`

```gcode
MULTITOOL_SET_TEMPERATURE TOOL=1 S=210
MULTITOOL_SET_TEMPERATURE TOOL=1 R=210
MULTITOOL_SET_TEMPERATURE TOOL=1 S=0 BYPASS_FILAMENT=1
```

参数：

- `TOOL`：必填，范围 `0..tool_count-1`。
- `S`：目标温度。大于 `0` 时优先使用它。
- `R`：备用目标温度；当 `S` 不大于 `0` 时使用。
- `COMMAND`：内部错误/提示使用的命令名，默认 `M104`；通常不需要改。
- `BYPASS_FILAMENT`：默认 `0`。非零时跳过续打组的实际工具解析，严格对传入的 `TOOL` 操作。

如果同时启用了 `[multitool_filament]`，请求工具明确无料且属于续打组时，可能被解析到同组后续有料工具；温度目标也会复制到实际工具。组内没有明确有料工具时，内部解析会回退到传入的物理工具并输出提示。命令最终调用原始 `M99104`。

### `MULTITOOL_WAIT_TEMPERATURE`

参数与 `MULTITOOL_SET_TEMPERATURE` 相同，`COMMAND` 默认是 `M109`。目标温度大于等于 `50` °C 时执行：

```text
TEMPERATURE_WAIT SENSOR=<extruder section> MINIMUM=<target-1.5> MAXIMUM=<target+1.5>
```

目标温度低于 `50` °C 时不等待。这是为了让关闭热端时的 `S=0` 不变成长时间冷却等待。

### 模板提供的 `M104` / `M109`

模板中的宏行为如下：

- `M104`、`M109` 未传 `T` 时，使用当前 `current_tool`；当前无工具时使用 `T0`。
- `S` 大于 `0` 时作为目标；否则使用 `R`，两者都没有有效值时目标为 `0`。
- `M104` 调用 `MULTITOOL_SET_TEMPERATURE`。
- `M109` 先调用 `M104`，目标不低于 `50` °C 时再调用 `MULTITOOL_WAIT_TEMPERATURE`。
- 原始 Klipper 命令保留为 `M99104`、`M99109`，可用于绕过模板宏。

## 夹紧检测命令

仅在声明 `[multitool_clamp]` 时注册：

```gcode
QUERY_CLAMP_STATUS
```

输出 `PRESSED`/`RELEASED`/`UNKNOWN` 原始状态及中文状态。模块把 `PRESSED` 映射为 `clamped`（已夹紧），把 `RELEASED` 映射为 `released`（已释放）。启动后超过 2 秒仍未收到 `buttons` 回调时，第一次入口校验会按期望状态种子化并给出警告；真实电平发生变化后会覆盖种子值。

## 耗材检测与续打命令

仅在声明 `[multitool_filament]` 时注册：

### `QUERY_FILAMENT_STATUS`

```gcode
QUERY_FILAMENT_STATUS
```

输出每个通道的 `已装载`、`已卸载` 或 `未知`，以及续打组和延后续打设置。启动宽限期默认为 5 秒；宽限期结束仍没有上报的通道会被定为“已卸载”。

### `CHECK_PRINT_FILAMENT`

```gcode
CHECK_PRINT_FILAMENT TOOLS=0,1,2
```

- `TOOLS`：逗号分隔的通道编号；空值会跳过检查，空段会忽略，重复编号会去重并保持首次出现顺序。
- 非数字或超出 `0..tool_count-1` 会报错。
- 明确无料的任一通道会报错并中止当前宏（适合放在 `PRINT_START`）。
- `UNKNOWN` 只警告并按有料处理。

自动续打不由这个命令直接触发，而是由当前打印中传感器从装载变为卸载触发。详情见[耗材与断料故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Sensors-and-Runout)。

## Touch Z 命令

仅在声明 `[multitool_touch_z]` 时注册。该模块不使用 Klipper 的 `[probe]`。

### `TOUCH_Z_PROBE`

对当前工具执行一次或多次接触探测，不保存偏移：

```gcode
TOUCH_Z_PROBE
TOUCH_Z_PROBE SAMPLES=5 SPEED=2 PROBE_DEPTH=5
```

参数默认值和范围：

| 参数 | 默认值 | 约束 |
| --- | ---: | --- |
| `SAMPLES` | `3` | 整数 `1..20` |
| `SPEED` | `2.0` | `>0`，mm/s |
| `LIFT_SPEED` | `5.0` | `>0`，mm/s |
| `SAMPLE_RETRACT_DIST` | `2.0` | `>=0`，mm |
| `PROBE_DEPTH` | `5.0` | `>0`，mm |
| `SAMPLES_TOLERANCE` | `0.05` | `>=0`，mm |
| `SAMPLES_TOLERANCE_RETRIES` | `3` | 整数 `0..20` |
| `FINAL_LIFT_Z` | `2.0` | `>=0`，mm |

执行前必须已完成 X、Y、Z 归位；超出探测深度未触发，或多次采样极差超过容差且重试次数耗尽，会报错。结果通过 `TOUCH_Z_PROBE: Z=... samples=...` 输出。

### `TOUCH_Z_CALIBRATE_TOOL`

在配置的 `calibration_x`、`calibration_y` 处探测并可保存工具相对基准的 Z 偏移：

```gcode
T0
TOUCH_Z_CALIBRATE_TOOL TOOL=0 CHANGE_TOOL=0
T1
TOUCH_Z_CALIBRATE_TOOL TOOL=1 SAMPLES=5 SAVE=1 CHANGE_TOOL=0 UPDATE_EDDY=1
```

参数：

- `TOOL`：必填，非负整数；代码不会在此处把它限制到 `tool_count`，但实际 `Tn` 切换仍受主模块范围限制。
- `SAVE`：默认 `1`，只能是 `0` 或 `1`。为 `1` 时写入 `<save_prefix><tool>_offset_z`。
- `CHANGE_TOOL`：默认 `1`。为 `0` 时不自动执行 `T<tool>`，调用者必须已经安装正确工具。
- `UPDATE_EDDY`：默认 `0`。为 `1` 时额外执行外部 `SET_TOOL_Z TOOL=<n> Z=<绝对触发坐标>`；只有配置了相应的外部 eddy 校准命令时才应开启。
- `PROBE_DEPTH`、`SAMPLES`、`SPEED`、`LIFT_SPEED`、`SAMPLE_RETRACT_DIST`、`SAMPLES_TOLERANCE`、`SAMPLES_TOLERANCE_RETRIES`、`FINAL_LIFT_Z`：覆盖同名配置默认值。

基准工具默认为 `base_tool=0`，必须先保存基准工具，才能保存其他工具的相对值。基准工具自身保存为 `0.0`。默认 `CHANGE_TOOL=1` 既可能重新应用旧偏移，也可能被耗材续打组改到另一工具，而保存结果仍使用原始 `TOOL` 编号。推荐像上例一样先安全执行对应 `Tn`、确认没有替代提示且物理工具正确，再用 `CHANGE_TOOL=0` 校准。详见 [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)。

### `QUERY_TOUCH_Z` 与 `CLEAR_TOUCH_Z`

```gcode
QUERY_TOUCH_Z
CLEAR_TOUCH_Z
CLEAR_TOUCH_Z TOOL=1
```

`QUERY_TOUCH_Z` 输出最近一次测量、采样值、校准点和当前内存中的各工具结果。`CLEAR_TOUCH_Z` 不带 `TOOL` 时清除所有内存结果；带 `TOOL` 时只清除该工具的内存结果。它不会删除 `save_variables` 中已经写入的 `tN_offset_z`，如需修改持久化值请显式执行 `SAVE_VARIABLE`。

## 仓库配置宏与外部命令

### 换头钩子

这两个宏不是 Python 主模块自动生成的，而是用户必须提供的入口：

```ini
[gcode_macro multitool_release_tool]
gcode:
    # params.TOOL 是要放回的工具编号

[gcode_macro multitool_pickup_tool]
gcode:
    # params.TOOL 是要抓取的工具编号
```

它们应在动作结束时用 `M400` 等待运动队列。默认模板会用 `action_raise_error` 明确报错，因此不替换默认实现时不会发生机械换头。

当断料自动换头时，如果用户另外定义了下面两个可选宏，模块会按存在性调用它们：

```gcode
multitool_filament_before_swap FROM=<旧工具> TO=<新工具>
multitool_filament_after_swap FROM=<旧工具> TO=<新工具>
```

### 校准模板宏

仓库的 `calibration.cfg` 还提供以下宏：

- `CALIBRATE_TOOL TOOL=<n>`：`TOOL` 在该宏中默认是 `0`。它先移动到安全位置并执行 `T<n>`，T0 调用外部 `TOOL_LOCATE_SENSOR`，其它工具调用外部 `TOOL_CALIBRATE_TOOL_OFFSET`，随后把结果写入 `tN_offset_x/y/z` 并卸下工具。
- `CALIBRATE_ALL_TOOLS`：无参数，按 `_TOOL_CALIB_VARS.variable_tool_count`（模板示例值 `4`）逐一调用 `CALIBRATE_TOOL`。

这两个宏是仓库提供的配置宏；它们内部的 `TOOL_LOCATE_SENSOR`、`TOOL_CALIBRATE_TOOL_OFFSET` 属于外部 `tools_calibrate` 插件，不是本项目 Python 模块注册的命令。宏中的 `T<n>` 仍会经过耗材续打组解析，而保存结果仍使用原始 `TOOL` 编号；校准前必须确认传感器不会把请求重定向，并肉眼核对实际工具，否则会把另一工具的结果写到错误编号。

相关页面：[配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)、[状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)、[偏移与校准故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Offsets-and-Calibration)。
