# 工具偏移

`[multitool_offsets]` 负责在工具切换完成后，把每个工具头的 X/Y/Z 校准值应用为 Klipper 的 G-code 偏移。它不测量几何位置，也不提供校准探头；校准值可以来自 [插件自有 Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)、上游微动对刀或上游涡流对刀。

![Mainsail 中的换头统计和工具偏移](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/home-stats-offsets.png)

## 在 Mainsail 中查看

配置本模块后，“换头系统”面板会显示最近应用工具的 XYZ 偏移，并提供各工具的偏移表。它适合在换头后快速确认“应用到了哪个工具”和保存值是否大致符合预期，但它是**只读显示**，不能测量、修改或校准偏移。

当前表格按默认 `tN_offset_*` 键读取，并把 T0 标为校准基准。使用自定义 `save_prefix` 时表格可能看不到后端实际使用的值；启用自适应 Z 时，本次打印的真实运行基准也可能不是 T0。因此，最终结果仍以同一套校准流程、后端状态和纸张/量块实测为准。

## 依赖与工作方式

```ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg

[multitool_offsets]
z_offset_adaptive: False
save_prefix: t
```

`[multitool]` 必须已启用；`[save_variables]` 用来保存偏移和主插件状态。模块读取的变量名由 `save_prefix` 拼出：

```text
{save_prefix}{工具编号}_offset_x
{save_prefix}{工具编号}_offset_y
{save_prefix}{工具编号}_offset_z
```

默认前缀为 `t`，所以 T1 对应 `t1_offset_x`、`t1_offset_y`、`t1_offset_z`。变量缺失或无法转换为数字时按 `0.0` 读取；这会让换头继续，但很可能造成喷嘴位置错误，因此首次使用必须主动检查结果。

主换头流程在机械动作前临时清除 X/Y/Z 偏移，成功抓取后再调用本模块应用目标工具的值。耗材模块完成实际目标解析后，即使该目标与当前工具相同，插件也会补做一次 `apply`，以确保打印开始时的首个工具偏移生效。偏移使用 `SET_GCODE_OFFSET ... MOVE=0` 写入，不会为了应用偏移自动移动打印头。

启用本模块后，应把 OrcaSlicer 中每个挤出机的 `挤出机偏移` X/Y 设为 0，让几何补偿只由 `[multitool_offsets]` 管理。OrcaSlicer 2.4.2 没有逐工具 Z 项目，Z 差值同样由插件负责。若 OrcaSlicer 和插件同时补偿同一组偏移，最终 G-code 会发生双重偏移；喷嘴直径、耗材和温度等非位置参数不受此限制。

## 配置项

| 配置项 | 默认值 | 说明 |
| --- | ---: | --- |
| `z_offset_adaptive` | `False` | 是否以本次打印首次抓取的工具作为 Z 基准；详见 [自适应 Z 偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Adaptive-Z-Offset)。 |
| `save_prefix` | `t` | 偏移持久化变量的前缀。与 Touch Z 或外部校准宏不一致时，模块会读不到那些结果。 |

关闭自适应时，切换到 Tn 会直接应用保存的 X/Y/Z：

```text
SET_GCODE_OFFSET X=tN_offset_x Y=tN_offset_y Z=tN_offset_z MOVE=0
```

上面是概念表达；实际命令使用从 `save_variables` 读出的数值。

开启自适应时，X/Y 仍直接使用目标工具的值，Z 使用 `目标工具 Z - 基准工具 Z`。这部分逻辑和基准生命周期单独记录在 [自适应 Z 偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Adaptive-Z-Offset)。

## 如何产生偏移值

本模块只负责应用，常见来源有三种：

- 手工测量后使用 `SAVE_VARIABLE` 写入 `tN_offset_x/y/z`。
- `TOUCH_Z_CALIBRATE_TOOL` 测量 Z 并写入 `tN_offset_z`；它不会自动产生 X/Y。
- 上游微动或涡流校准配置在完成测量后写入兼容的 `tN_offset_x/y/z`。

例如，手工写入一组值：

```gcode
SAVE_VARIABLE VARIABLE=t0_offset_x VALUE=0.0
SAVE_VARIABLE VARIABLE=t0_offset_y VALUE=0.0
SAVE_VARIABLE VARIABLE=t0_offset_z VALUE=0.0
SAVE_VARIABLE VARIABLE=t1_offset_x VALUE=1.25
SAVE_VARIABLE VARIABLE=t1_offset_y VALUE=-0.40
SAVE_VARIABLE VARIABLE=t1_offset_z VALUE=0.08
```

写入后在打印机空闲、喷嘴远离床面时执行 `T1`，让主流程重新应用值。不要在不了解坐标正负号时直接复制别人的数字；应由你的机械基准和校准流程确定方向。

## 高级状态

`multitool_offsets` 不注册独立的 G-code 命令。使用以下方式观察它：

- `Tn` 或 `CHANGE_TOOL T=n` 完成后，控制台会显示 `Tn 加载校准值`，并在启用自适应时显示基准 T 和 `ΔZ`。
- `QUERY_TOOL_STATUS` 查看当前工具、持久化当前工具和基准工具。
- [Mainsail](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend) 状态页面或 Klipper 状态 API 的 `multitool_offsets` 对象包含：

```text
applied_x:    最近应用的原始 X 值
applied_y:    最近应用的原始 Y 值
applied_z:    实际应用的 Z 值（自适应时为差值）
applied_tool: 最近应用的工具编号，未应用时 -1
applied_base: 使用的基准工具，未设置时 -1
adaptive:     是否开启 z_offset_adaptive
```

状态字段是最近一次应用结果，不是对床面或喷嘴当前位置的实时测量。

## 验证步骤

1. 备份 `myvariables.cfg`，确认 `save_prefix` 与校准宏写入的前缀一致。
2. 空闲并归零后用当前绿色工具按钮卸下工具，或把打印头放在安全高度，检查 T0 的基准值。
3. 点击工具 `0`，确认换头完成后面板显示应用到 T0；如使用自适应，另按自适应页面确认真实基准。
4. 点击工具 `1`，确认面板中的当前工具、偏移状态和保存值符合预期；有疑问时再核对控制台与状态字段。
5. 在固定安全位置用纸张/量块做小范围验证：切换工具后喷嘴相对位置应保持一致，且不会撞床。
6. 重启 Klipper 后再用面板完成一次安全换头，确认偏移显示和物理结果仍然有效；只有状态异常时才使用 `QUERY_TOOL_STATUS` 排查。

### 预期结果

每次成功换头后，Klipper 的 G-code 偏移与目标工具保存值一致；开启自适应时，目标工具的 Z 是相对本次基准工具的差值，且应用偏移不会额外移动打印头。

开启自适应时，应从一次新的打印状态开始测试：进入 `printing` 会清除旧基准，首个实际应用的工具接管新的基准。不要把打印中 `paused -> printing` 的恢复当作新打印，它不会重置基准。

## 常见错误与安全恢复

### 切换后位置明显错误或撞床风险增加

立即停止运动并抬高 Z，检查 X/Y/Z 的测量方向、单位、工具编号和 `save_prefix`。缺少变量会静默按零值应用，Mainsail 显示的“成功加载”不代表校准值可信。恢复备份的变量文件或写入已验证的值，重启后从 T0 和单个工具开始重新测试。

### 只看到 Z 生效，X/Y 没有改变

Touch Z 只写 Z 是预期行为。要获得 X/Y，需要手工测量或使用兼容的外部 XY 校准，并确保写入的键名正是 `tN_offset_x/y`。不要把 `TOUCH_Z_CALIBRATE_TOOL` 当成完整 XYZ 校准。

### 自适应基准不正确

确认 `z_offset_adaptive: True`，并检查 `QUERY_TOOL_STATUS` 的“基准热端”。新打印必须真正经历 `print_stats.state` 进入 `printing`；`paused -> printing` 恢复会保留原基准。如果基准持久化值明显不对，在打印机空闲时备份变量后将 `base_tool` 写为 `-1` 并执行 `RESTART`，再从安全的首个工具开始测试。

### 修改了前缀后所有值变成零

这是因为模块在读取另一组键名。将 `[multitool_offsets] save_prefix`、`[multitool_touch_z] save_prefix` 和外部校准宏的变量命名统一，或把旧变量迁移到新前缀；迁移前保留 `myvariables.cfg` 备份。

### 换头失败后的状态

主流程只有在机械换头和等温都成功后才应用目标偏移。钩子或夹紧检查失败时，先保持机器空闲，确认当前工具物理状态和 G-code 偏移，再执行 `RESTART` 或一次安全的 `Tn`；不要在半换头状态下手工连续切换工具。

## 相关页面

- [工具换头生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)
- [自适应 Z 偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Adaptive-Z-Offset)
- [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z)
- [外部校准方案](https://github.com/null01024/klipper-toolchange-stats/wiki/External-Calibration-Options)
- [状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)
- [偏移与校准故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Offsets-and-Calibration)
