# 偏移与校准故障排查

本页区分两类机制：`multitool_offsets` 负责把 `save_variables` 中的 XYZ 值应用为 G-code 偏移；`multitool_touch_z` 只负责接触式 Z 测量和可选保存。仓库的 `calibration.cfg` 还会调用外部 `tools_calibrate` 进行 XYZ 对刀。

## 症状：换头后偏移始终是 0

**检查**

确认包含：

```ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg

[multitool_offsets]
z_offset_adaptive: False
```

再检查 `myvariables.cfg` 中是否有 `t0_offset_x`、`t0_offset_y`、`t0_offset_z` 等键，并查看状态：

```text
printer.multitool_offsets.applied_x
printer.multitool_offsets.applied_tool
```

**原因**

偏移模块未启用时主流程不会调用 `apply()`。启用后，缺少某个持久化偏移键或值不合法时 `_read_offset()` 按 `0.0` 返回。整个 `[save_variables]` section 不能省略：主换头还要用 `SAVE_VARIABLE` 记录当前工具，否则会在机械动作后中途失败。

**恢复**

启用 section、修正 `save_variables` 路径，并用校准宏或 `SAVE_VARIABLE` 写入正确的值。然后执行一次真正的 `Tn` 切换，确认日志出现“加载校准值”。

## 症状：偏移应用方向或 Z 值不符合预期

**检查**

先关闭自适应做基线：

```ini
[multitool_offsets]
z_offset_adaptive: False
```

逐项确认 `tN_offset_x/y/z` 的坐标系和符号，观察 `SET_GCODE_OFFSET X=... Y=... Z=... MOVE=0` 的日志。

**原因**

关闭自适应时，插件直接应用保存的 XYZ。开启自适应时只对 Z 做 `tool_z - base_z`，X/Y 仍直接使用目标工具值。切换准备阶段会先把偏移清零，成功恢复保存状态后再应用。

**恢复**

用单工具、低速、较高 Z 的方式重新测量，确认每个工具相对于同一基准的定义，再更新持久化变量。不要在未知符号的情况下通过随机翻转值修正碰撞。

## 症状：自适应 Z 基准在打印中被重置

**检查**

查看 `printer.multitool.base_tool` 和 `printer.multitool_offsets.applied_base`。确认打印状态变化是不是 `paused -> printing`，还是从其它结束/待机状态进入 `printing`。

**原因**

`z_offset_adaptive=True` 时，真正开始打印的状态变化会把 `base_tool` 设为 `-1`；下一次应用偏移的工具成为基准并持久化为 `base_tool`。`paused -> printing` 被特别排除，不会重置基准，以支持续打。

**恢复**

确保首个实际抓取的工具就是希望的本次打印基准。暂停恢复时不要手工清除基准；若确需重新开始，结束打印并让状态离开 `printing` 后重新开始。使用 `QUERY_TOOL_STATUS` 验证。

## 症状：`TOUCH_Z_PROBE` 拒绝执行

**检查**

确认 X、Y、Z 都在 `toolhead.homed_axes` 中。确认模块已初始化 endstop；独立模式检查 `pin`，复用模式检查 `[stepper_z] endstop_pin`。

**原因**

源码要求先完成 Z 归位，避免未定义坐标下探；同时要求 XY 归位。MCU endstop 未初始化时会报“尚未初始化 endstop”。

**恢复**

执行完整归位并确认探测区域安全，再重新运行。若复用 Z endstop，修正 Z rail 或 `endstop_pin` 配置后重启 Klipper。

## 症状：探测未触发，或报 samples tolerance exceeded

**检查**

检查 `PROBE_DEPTH`、`SPEED`、`SAMPLES_TOLERANCE` 和 `SAMPLES_TOLERANCE_RETRIES`，并确认触发开关方向。观察探测点是否确实位于接触面上方。

**原因**

单次探测最多向下 `PROBE_DEPTH`；未触发会报告未在该深度内触发。多次采样的极差超过容差时会整轮重试；超过重试次数则报 `samples tolerance exceeded`。

**恢复**

立即停止并检查机械间隙、触发方向和探测深度。先用较慢的 `SPEED`、合理的 `PROBE_DEPTH` 验证单次触发，再设置采样和容差。不要仅通过放宽容差掩盖松动的传感器或工具。

## 症状：`TOUCH_Z_CALIBRATE_TOOL` 报缺少校准点或 clearance 配置错误

**检查**

确认：

```ini
[multitool_touch_z]
calibration_x: <实测 X>
calibration_y: <实测 Y>
calibration_z: 0
calibration_clearance: 2
probe_depth: 5
```

`calibration_clearance` 必须小于本次命令的 `PROBE_DEPTH`。

**原因**

自动校准必须知道 `calibration_x` 和 `calibration_y`。起始 Z 是 `calibration_z + calibration_clearance`，下探余量是 `probe_depth - calibration_clearance`；余量不为正时源码拒绝执行。

**恢复**

填写实测校准点，减小 clearance 或增大探测深度，确保起始高度和下探路径都安全。先运行 `QUERY_TOUCH_Z` 检查计算出的 `probe_start_z` 和 `lower_margin`。

## 症状：校准 T1 时提示必须先校准基准工具

**检查**

查看 `base_tool`（默认 0），并确认是否成功执行过：

```gcode
T0
TOUCH_Z_CALIBRATE_TOOL TOOL=0 CHANGE_TOOL=0
```

**原因**

`_save_z_offset()` 只有在内存中已有基准工具 Z 值时才会保存其它工具；基准工具本身保存为 0 偏移。

**恢复**

先确认 `T0` 没有被耗材续打组重定向，肉眼核对实际工具，再在安全位置用 `CHANGE_TOOL=0` 测量并保存基准工具；之后按工具编号逐一校准。若只想验证探测、不写入偏移，使用 `SAVE=0`。

## 症状：`UPDATE_EDDY=1` 报未知命令或校准结果不一致

**检查**

确认外部 `tool_eddy_calibration.py` 已安装，且提供 `SET_TOOL_Z`。检查本次测量输出：插件传给 `SET_TOOL_Z` 的是绝对触发坐标 `z_value`，而写入 `save_variables` 的是相对基准的 `<prefix><tool>_offset_z`。

**原因**

`UPDATE_EDDY` 不是内置 eddy 校准器；源码只在非零时发出 `SET_TOOL_Z TOOL=<n> Z=<绝对值>`。外部插件不存在时，命令会失败。

**恢复**

先关闭 `UPDATE_EDDY` 验证 Touch Z 和 `save_variables`，再按外部 eddy 项目的版本和配置接入。不要把 eddy 的绝对 Z 表和本模块的相对 Z 偏移混为一套数值。

## 症状：清除 TOUCH_Z 后重启/换头仍然有旧偏移

**检查**

确认你执行的是：

```gcode
CLEAR_TOUCH_Z
```

还是显式清除了 `save_variables` 中的 `tN_offset_z`。

**原因**

`CLEAR_TOUCH_Z` 只清空当前 Python 对象内存中的 `_tool_z`、最近样本和最近结果，不删除已经写入 `save_variables` 的偏移键。偏移模块重启后仍会从持久化文件读取它们。

**恢复**

保留原始值时重新执行校准覆盖；确需清除时先备份 `myvariables.cfg`，再用正确的 `SAVE_VARIABLE` 值覆盖，并重启验证。不要直接删除整个持久化文件。

## 外部 XYZ 校准的边界

`calibration.cfg` 的 `CALIBRATE_TOOL`/`CALIBRATE_ALL_TOOLS` 是仓库宏，但实际 `TOOL_LOCATE_SENSOR` 和 `TOOL_CALIBRATE_TOOL_OFFSET` 来自 `tools_calibrate`。其 pin、探测方式和机械安全条件应按上游项目配置；本项目只消费最终写入的 `tN_offset_x/y/z`。需要接触式 Z 的独立路径才使用 `[multitool_touch_z]`。

相关页面：[工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)、[Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)、[外部校准集成](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)。
