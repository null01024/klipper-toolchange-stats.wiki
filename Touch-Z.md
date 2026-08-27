# Touch Z 接触式校准

`[multitool_touch_z]` 是本项目自有的接触式 Z 探测模块。它使用独立输入引脚，或复用 `[stepper_z]` 的 `endstop_pin`，让当前工具头向下探测一个接触面；它不注册 Klipper 的 `[probe]`，因此可以和用于扫床的涡流 probe 并存。

本页只介绍本模块。微动对刀插件 `tools_calibrate.py` 和涡流对刀插件 `tool_eddy_calibration.py` 属于上游项目，集成边界见 [外部校准方案](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)。

## 依赖与安全前提

需要：

- 已启用 `[multitool]`、正确的工具头钩子和 `[save_variables]`。
- 一个在喷嘴接触校准面时能可靠触发的 endstop 输入。
- 执行探测前 `X`、`Y`、`Z` 都已经归位。模块会拒绝未归位的探测。
- 机器处于空闲、人在旁边观察，且探测深度、校准点和最终抬升高度已经验证。

探测会调用 Klipper 的 `homing.probing_move` 向当前 Z 位置下探。开机第一次使用前，先在断电可控、较小 `PROBE_DEPTH` 和较慢 `SPEED` 下测试触发方向；不要把未知的引脚电平直接用于无人值守打印。

## 选择触发输入

### 独立引脚

```ini
[multitool_touch_z]
use_z_endstop: False
pin: ^!mcu:PA4
```

`pin` 采用 Klipper 的引脚语法，`!` 反相，`^` 上拉，`~` 下拉。上例只是格式示例，必须换成实际 MCU 和接线。

### 复用 Z 限位

```ini
[multitool_touch_z]
use_z_endstop: True
```

此模式读取运动学 Z rail 的第一个 `[stepper_z] endstop_pin`，忽略独立 `pin`。只有当现有 Z 限位电路确实能作为工具头接触触发器使用时才这样配置。模块仍要求 XYZ 已归位，所以它不是用来替代常规 Z homing 的配置。

模块不会创建 `[probe]` section，也不会占用 Klipper 的 probe 命令；使用外部涡流 probe 扫床时，可把二者作为不同的触发输入管理。

## 配置项

下面是 Python 模块中的默认值。仓库提供的配置模板没有预先启用 `[multitool_touch_z]`；只有你在自己的配置中写入该 section 后，其中的值才会覆盖这些默认值。

| 配置项 | 模块默认值 | 说明 |
| --- | ---: | --- |
| `use_z_endstop` | `False` | 为 `True` 时复用 `[stepper_z] endstop_pin`；为 `False` 时 `pin` 必填。 |
| `pin` | 条件必填 | 独立 endstop 引脚。引脚前缀沿用 Klipper 语法。 |
| `save_prefix` | `t` | 保存偏移时的变量前缀，例如 `t1_offset_z`。应与 `[multitool_offsets]` 一致。 |
| `base_tool` | `0` | Touch Z 测量的相对基准工具。校准其他工具前必须先测量它。 |
| `speed` | `2.0` | 向下探测速度，mm/s，必须大于 0。 |
| `lift_speed` | `5.0` | 采样回撤和最终抬升速度，mm/s，必须大于 0。 |
| `sample_retract_dist` | `2.0` | 同一轮样本之间的 Z 回撤距离，mm，大于等于 0。 |
| `samples` | `3` | 每轮样本数，整数 `1..20`。 |
| `samples_result` | `median` | `median` 或 `average`。 |
| `samples_tolerance` | `0.05` | 同一轮样本的最大允许极差，mm。 |
| `samples_tolerance_retries` | `3` | 超出容差后重做整轮采样的次数，`0..20`。 |
| `probe_depth` | `5.0` | 每次探测最大向下距离，mm，必须大于 0。 |
| `final_lift_z` | `2.0` | 一轮探测完成后的相对抬升，mm，大于等于 0。 |
| `clear_xy_offset` | `False` | 校准前为 `True` 时清除 XYZ 偏移；为 `False` 时只清除 Z。 |
| `calibration_x` | 未设置 | `TOUCH_Z_CALIBRATE_TOOL` 的校准点 X，必须配置。 |
| `calibration_y` | 未设置 | `TOUCH_Z_CALIBRATE_TOOL` 的校准点 Y，必须配置。 |
| `calibration_z` | `0.0` | 校准接触面的标称 Z，不是移动安全高度。 |
| `calibration_clearance` | `sample_retract_dist` | 从 `calibration_z` 上方开始探测的距离，mm；自动校准时必须小于 `probe_depth`。 |
| `calibration_travel_speed` | `100.0` | 前往校准点的 XY 速度，mm/s，大于 0。 |
| `calibration_z_speed` | `lift_speed` | 前往探测起始 Z 的速度，mm/s，大于 0。 |

校准流程的起始高度为：

```text
probe_start_z = calibration_z + calibration_clearance
允许下探余量 = probe_depth - calibration_clearance
```

例如配置 `calibration_z: 0`、`calibration_clearance: 2`、`probe_depth: 6` 时，模块先移动到 Z=2，再最多向下 6 mm；配置校准时必须保证 `2 < 6`。`calibration_x/y` 未设置、或 clearance 不小于本次 `PROBE_DEPTH` 时，自动校准会直接报错。

一个完整配置示例：

```ini
[multitool_touch_z]
use_z_endstop: True
speed: 2.0
lift_speed: 5.0
probe_depth: 6.0
sample_retract_dist: 2.0
samples: 5
samples_result: median
samples_tolerance: 0.05
samples_tolerance_retries: 3
final_lift_z: 2.0
calibration_x: 150.0
calibration_y: 150.0
calibration_z: 0.0
calibration_clearance: 2.0
calibration_travel_speed: 100.0
calibration_z_speed: 5.0
base_tool: 0
save_prefix: t
```

## 探测算法

每次探测执行以下动作：

1. 检查 XYZ 是否归位。
2. 从当前 Z 位置向下移动最多 `probe_depth`。
3. 记录 endstop 触发时的 Z。
4. 若尚未完成样本，按 `sample_retract_dist` 抬升后继续下一次。
5. 计算本轮极差；超过 `samples_tolerance` 时重做整轮，最多重试 `samples_tolerance_retries` 次。
6. 用中位数或平均值生成结果，并按 `final_lift_z` 抬升。

任何一次在规定深度内没有触发都会报错，不会把未触发位置当成有效校准值。

## G-code 命令

### `TOUCH_Z_PROBE`

只做一次当前工具的接触探测并输出结果，不保存 `tN_offset_z`：

```gcode
TOUCH_Z_PROBE
```

可临时覆盖所有探测参数：

```gcode
TOUCH_Z_PROBE SAMPLES=5 SPEED=1.5 LIFT_SPEED=4 SAMPLE_RETRACT_DIST=2 PROBE_DEPTH=4 SAMPLES_TOLERANCE=0.05 SAMPLES_TOLERANCE_RETRIES=3 FINAL_LIFT_Z=2
```

输出形如 `TOUCH_Z_PROBE: Z=... samples=...`。命令不会自动 `Tn`，调用前应确认当前物理工具头就是要测的工具；它也不会写入持久化变量。

### `TOUCH_Z_CALIBRATE_TOOL`

在指定校准点测量一个工具，并默认保存相对 `base_tool` 的 Z 偏移：

```gcode
T0
TOUCH_Z_CALIBRATE_TOOL TOOL=0 CHANGE_TOOL=0
T1
TOUCH_Z_CALIBRATE_TOOL TOOL=1 CHANGE_TOOL=0
```

参数：

| 参数 | 默认值 | 说明 |
| --- | ---: | --- |
| `TOOL` | 必填 | 非负整数工具编号。 |
| `SAVE` | `1` | `1` 写入 `{save_prefix}{tool}_offset_z`，`0` 只测量。 |
| `CHANGE_TOOL` | `1` | `1` 先执行 `Tn`，`0` 使用当前已安装工具。 |
| `UPDATE_EDDY` | `0` | `1` 额外执行外部 `SET_TOOL_Z TOOL=n Z=...`；需要已安装并配置 `tool_eddy_calibration`。 |
| `PROBE_DEPTH` 等 | 配置默认值 | 与 `TOUCH_Z_PROBE` 相同的采样、速度、回撤和容差覆盖参数。 |

命令内部流程是：

1. 根据 `clear_xy_offset` 清除旧偏移（默认只清除 Z）。
2. 若 `CHANGE_TOOL=1`，执行 `Tn` 并等待 `M400`。
3. 检查归位和校准点配置，把 XY 移到 `calibration_x/y`，把 Z 移到 `calibration_z + calibration_clearance`。
4. 按采样算法探测，并抬升。
5. 若 `SAVE=1`，计算 `测得 Z - 基准工具测得 Z`，写入 `tN_offset_z`（默认前缀）。
6. 若 `UPDATE_EDDY=1`，把原始触发 Z 传给外部 `SET_TOOL_Z` 命令。

命令先清除偏移，再执行可选的 `Tn`。`CHANGE_TOOL=1` 有两个必须理解的风险：

- `[multitool_offsets]` 可能在换头时把目标工具已有的保存偏移重新应用回来，使重新标定受到旧值影响。
- `[multitool_filament]` 可能把明确无料的 `Tn` 请求重定向到同续打组的另一工具，但 Touch Z 随后仍按原始 `TOOL` 编号保存，造成“实际测量 T2、却写入 `t1_offset_z`”这类错误。

因此推荐始终先安全切换并确认物理工具，再用 `CHANGE_TOOL=0` 探测：

```gcode
T0
TOUCH_Z_CALIBRATE_TOOL TOOL=0 CHANGE_TOOL=0
T1
TOUCH_Z_CALIBRATE_TOOL TOOL=1 CHANGE_TOOL=0
```

这种顺序让 `Tn` 先完成机械切换，随后校准命令清除偏移且不再触发第二次换头。启用了耗材模块时，在每次 `Tn` 前执行 `QUERY_FILAMENT_STATUS`，确保请求工具不是明确无料，并观察控制台没有“改用同续打组”提示。执行每条校准命令前，必须肉眼确认物理安装的工具与 `TOOL` 一致；错误编号或被重定向的 `Tn` 都会把测量结果保存到错误变量中。

必须先校准基准工具。例如 `base_tool: 0` 时：

```gcode
T0
TOUCH_Z_CALIBRATE_TOOL TOOL=0 CHANGE_TOOL=0
T1
TOUCH_Z_CALIBRATE_TOOL TOOL=1 CHANGE_TOOL=0
```

如果先测 T1，模块会报“请先校准基准工具 T0”。`SAVE=0` 可用于只测试探测，但不会绕过基准要求以保存非基准偏移。

### `QUERY_TOUCH_Z`

```gcode
QUERY_TOUCH_Z
```

输出最近一次探测、采样数组、校准点几何参数和当前进程中已测工具的原始 Z。例如会显示 `last_z`、`last_tool`、`samples`、`calibration_point`、`probe_start_z`、`lower_margin` 以及每个 `Tn Z=...`。

### `CLEAR_TOUCH_Z`

清除当前运行中的 Touch Z 结果：

```gcode
CLEAR_TOUCH_Z
CLEAR_TOUCH_Z TOOL=1
```

不带 `TOOL` 会清除全部内存中的 `_tool_z`、最近样本和最近结果；带 `TOOL` 只清除该工具的内存结果。这个命令不会删除 `myvariables.cfg` 中已经保存的 `tN_offset_z`。若要清零持久化值，需在确认机器空闲后显式执行，例如：

```gcode
SAVE_VARIABLE VARIABLE=t1_offset_z VALUE=0.0
```

## 验证步骤

1. 确认触发面没有异物，喷嘴已清洁，探测点坐标在可达范围内。
2. 完成 XYZ homing，空闲时执行 `QUERY_TOUCH_Z`，确认校准点和 `lower_margin` 合理。
3. 手动使开关触发/释放，确认电平方向；独立引脚检查 `pin`，复用模式检查 `[stepper_z] endstop_pin`。
4. 在安全高度运行 `TOUCH_Z_PROBE SAMPLES=1 PROBE_DEPTH=<小值>`，确认能在预期位置停止并最终抬升。
5. 将 `SAMPLES` 调到实际值，重复探测，确认样本极差不超过容差。
6. 按上面的 `Tn` 加 `CHANGE_TOOL=0` 顺序先校准基准工具，再校准其他工具；查看控制台是否显示 `saved tN_offset_z=...`。
7. 执行 `QUERY_TOUCH_Z`，确认每个工具的原始触发 Z；再执行 `Tn`，由 [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets) 应用保存的 Z 值。
8. 若使用 `UPDATE_EDDY=1`，确认外部校准插件的 `SET_TOOL_Z` 接收到结果；没有该外部命令时保持 `UPDATE_EDDY=0`。

### 预期结果

探测在规定深度内触发、样本稳定、基准工具偏移为 0，其他工具的保存值是相对基准的差值。

## 状态字段

在 [Mainsail](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend) 状态页面或 Klipper 状态 API 中，对象 `multitool_touch_z` 暴露：

```text
last_z:       最近一次结果，尚未探测时为 null
last_tool:    最近一次校准工具，可能为 null
last_samples: 最近一轮样本数组
tools:        当前进程已测工具，例如 {"1": {"z": ...}}
base_tool:    配置的 Touch Z 基准工具
calibration:
  x, y, z:    校准点参数
  clearance:  起始间隙
  probe_start_z: z + clearance
  lower_margin:  当前 probe_depth - clearance
  travel_speed: XY 移动速度
  z_speed:      Z 移动速度
```

`tools` 是本次 Klipper 进程内的测量缓存；已写入 `save_variables` 的偏移仍然可以被偏移模块使用，但不会自动填充回 `QUERY_TOUCH_Z` 的运行时测量列表。

## 常见错误与安全恢复

### `需要配置 pin` 或找不到 Z rail

`use_z_endstop: False` 时补上真实 `pin`；`True` 时确认运动学存在可访问的 Z rail 和 `[stepper_z] endstop_pin`。不要为了消除配置错误随意复用不兼容的加热或探针引脚。

### 未归位或探测未触发

模块会拒绝未完成 XYZ homing 的命令；探测中未在 `PROBE_DEPTH` 内触发会报错。停止打印，保持工具头在安全位置，确认校准面、开关电平、`probe_depth` 和机械行程后再用更小速度测试。不要反复增加深度让喷嘴撞床。

### 样本容差超限

检查喷嘴、触发面和工具夹紧是否有污物/松动，确认开关没有抖动。只有在机械重复性已经确认后才考虑放宽 `samples_tolerance` 或增加重试；容差放宽不能修复工具安装偏差。

### `请先校准基准工具`

先按 `base_tool` 配置校准基准工具，再测其他工具。若换了 `save_prefix`，确认 Touch Z 和偏移模块仍使用同一前缀。

### `UPDATE_EDDY` 失败

`UPDATE_EDDY=1` 会调用外部 `SET_TOOL_Z`，这不是本模块注册的命令。安装并配置上游 `tool_eddy_calibration` 后再使用，或保持为 `0` 并只保存 `tN_offset_z`。

### 测量成功但换头后仍没有变化

确认执行时 `SAVE=1`，检查 `myvariables.cfg` 中的变量名和数值，且 `[multitool_offsets] save_prefix` 一致。`CLEAR_TOUCH_Z` 不会删除已保存值；如果手工清零过持久化变量，需重新校准并在安全高度测试。

## 相关页面

- [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)
- [自适应 Z 偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Adaptive-Z-Offset)
- [外部校准方案](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)
- [工具换头生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)
- [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)
- [偏移与校准故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Offsets-and-Calibration)
