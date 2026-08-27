# 自适应 Z 偏移

自适应 Z 偏移是 `[multitool_offsets]` 的一个工作模式：每次打印使用的第一个工具头自动成为本次打印的 Z 基准，后续工具只应用相对这个基准的 Z 差值。它不会在打印过程中自动重新探测床面，也不会替代床网、Z 归零或工具校准。

![Mainsail 中的换头统计和工具偏移](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/home-stats-offsets.png)

Mainsail 顶部偏移标签中的“自适应 Z”和最近应用 XYZ 可用于快速确认功能正在工作；下面的工具表仍是只读的保存值视图。表中把 T0 标成校准基准，**不代表本次打印的运行基准一定是 T0**。真实基准由本次打印第一次成功应用偏移的工具决定，需要通过后端状态或控制台确认。

## 配置与依赖

```ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg

[multitool_offsets]
z_offset_adaptive: True
save_prefix: t
```

依赖 `[multitool]`、`[save_variables]` 和每个工具的已校准偏移。`save_prefix` 默认是 `t`，对应 `t0_offset_z`、`t1_offset_z` 等；如果由 [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z) 或外部校准写入，前缀必须一致。

## 基准生命周期

插件按 `print_stats.state` 的变化管理基准：

1. 从非打印状态进入 `printing` 时，将内存中的 `base_tool` 重置为 `-1`。
2. 首次成功应用工具偏移时，如果基准仍为 `-1`，当前工具被设为基准并写入持久化键 `base_tool`。
3. 后续工具切换只使用这个基准，直到下一次真正开始打印。
4. `paused -> printing` 被视为恢复同一份打印，不会清除基准，以免断料续打后改变 Z 参考。

主流程在机械换头前清除已有 G-code 偏移，换头成功后调用偏移模块；如果首条工具命令与当前已挂载工具相同，也会执行一次 `apply`，确保首个工具可以建立基准。

```mermaid
stateDiagram-v2
    [*] --> 非打印
    非打印 --> printing: print_stats 进入 printing
    printing --> 基准未设置: base_tool=-1
    基准未设置 --> 基准工具: 首次 apply(Tn)
    基准工具 --> 其他工具: 后续 apply(Tm)
    其他工具 --> 其他工具: 继续切换
    printing --> paused: 暂停
    paused --> 其他工具: 恢复打印，保留基准
    printing --> 非打印: complete/cancelled/error/standby
```

## 计算规则

设保存的工具 Z 值为 `z(tool)`，本次打印基准工具为 `B`：

```text
应用 X = x(tool)
应用 Y = y(tool)
应用 Z = z(tool) - z(B)
```

基准工具自身的应用 Z 为 `0`。例如，若 `t1_offset_z=0.18`、`t2_offset_z=0.05`，本次打印首次使用 T1 时，切换到 T2 会应用 `0.05 - 0.18 = -0.13`。正负号只是保存值的差值结果，不应脱离你的测量坐标系单独修改。

X/Y 不做自适应差值，始终直接应用目标工具保存的 X/Y 值。缺少某个保存键时模块按 `0.0` 读取，因此必须把“未报错”与“校准正确”区分开。

## 与压力 Z 限位和 Touch Z 的关系

常见流程是先让每个工具在同一接触基准上得到 `tN_offset_z`，再开启自适应模式。插件自有 [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z) 可以测量接触 Z；上游微动/涡流方案也可以提供兼容变量。自适应只消费这些结果，不关心它们是如何测得的。

如果机器在每次打印前会改变床面或压力限位的零点，应确保所有工具值在同一校准条件下重新测量。自适应并不能修复工具间的 X/Y 安装误差，也不能替代床网。

## 前端查看与高级查询

先在 Mainsail 中观察“自适应 Z”标签、当前工具和最近应用的 XYZ。需要确认本次打印的真实基准时，再执行：

```gcode
QUERY_TOOL_STATUS
```

输出中的“基准热端”会显示 `Tn` 或“未设置”。换头成功后控制台会显示类似：

```text
T2 加载校准值(自适应,基准T1): X=... Y=... Z=... (ΔZ=...)
```

API 状态 `multitool_offsets`：

```text
applied_tool: 最近应用的工具
applied_base: 本次应用使用的基准
applied_z: 实际写入的相对 Z
adaptive: true
```

建议验证：

1. 备份 `myvariables.cfg`，确认所有工具都有同一前缀的 XYZ 值。
2. 空闲时用工具按钮切换到准备作为首个工具的 T0 或 T1；进入短测试打印后，用 `QUERY_TOOL_STATUS` 确认真实基准已经建立。
3. 使用一份已检查过的短双工具测试文件，让切片 G-code 在打印中切换到另一工具；观察面板的应用值，并在需要精确核对时查看控制台中的 `ΔZ`。打印或暂停期间都不要用工具按钮插入额外换头；暂停时按钮可能仍可点击。
4. 暂停并恢复，确认基准没有被重置；不要把恢复当成新打印测试。
5. 结束打印并开始第二次打印，确认基准会重新由该次打印首次应用的工具接管。
6. 用纸张或量块做低速 Z 安全检查，确认两支喷嘴切换后相对床面的高度符合预期。

### 预期结果

每份打印的首个成功应用工具成为唯一的 Z 基准，后续工具使用 `目标 Z - 基准 Z`；暂停恢复不改变基准，新打印才会重新选择基准。X/Y 始终直接使用目标工具的保存值。

## 常见错误与安全恢复

### 每次打印的基准不是预期工具

基准由“第一次成功应用偏移”的工具决定，而不是由配置中的 `base_tool` 固定决定。检查 `PRINT_START` 是否先调用了某个 T 命令，以及 `print_stats` 是否已进入 `printing`。如需重新测试，结束当前打印后从新的打印状态开始，不要在打印中途手工改基准。

### `ΔZ` 为零或明显错误

检查 `tN_offset_z` 是否存在、是否都是同一次测量得到、`save_prefix` 是否一致，以及校准结果有没有写入 `myvariables.cfg`。缺失键会按零值处理。先抬高 Z、停止打印，恢复备份或重新完成 [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets) 校准，再从安全高度测试。

### 重启后基准残留

模块会在启动时读取持久化的 `base_tool`，但真正开始新打印时会按状态转换重置。若需要在空闲状态清理一个错误基准，可备份变量后写入：

```gcode
SAVE_VARIABLE VARIABLE=base_tool VALUE=-1
RESTART
```

这只清理基准选择，不会清除任何 `tN_offset_*` 值。不要在正在打印时执行。

### 恢复打印后 Z 突然变化

正常的 `paused -> printing` 不会重置基准；断料续打在 `RESUME` 后还会重新应用新工具偏移。如果仍有变化，检查自定义 `RESUME` 宏是否额外执行了 `SET_GCODE_OFFSET`，以及是否在钩子中手工修改了偏移。

### 关闭自适应后的差异

`z_offset_adaptive: False` 时不使用基准差值，直接应用目标工具保存的 Z。切换模式前应确认所有保存值的定义一致，并在空闲状态重新做短测试。

## 相关页面

- [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)
- [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)
- [外部校准方案](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)
- [工具换头生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)
- [打印前耗材检查](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-Filament-Check)
- [偏移与校准故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Offsets-and-Calibration)
