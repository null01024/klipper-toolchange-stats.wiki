# 传感器与断料续打故障排查

本页只讨论 `[multitool_filament]`。它把 `buttons` 的 `PRESSED` 解释为“已装载”，把 `RELEASED` 解释为“已卸载”；电平方向由 pin 前的 `!`、`^`、`~` 控制。

## 症状：装料时显示“已卸载”，拔料时显示“已装载”

**检查**

```gcode
QUERY_FILAMENT_STATUS
```

插拔对应通道，并观察日志的 `通道n，耗材已装载/已卸载` 消息。确认传感器在 `buttons` helper 中的有效电平。

**原因**

源码固定把按钮 `state=True` 映射为已装载；如果传感器是低电平有效而配置未加反相，逻辑会反转。

**恢复**

按 Klipper pin 语法调整 `!`，并根据电路需要增加 `^` 或 `~`。重启后等待 `boot_grace_s`，再次插拔验证。不要修改 Python 中的映射来适配单台机器。

## 症状：启动总览显示未装载，明明传感器已经插着料

**检查**

查看是否等到 `boot_grace_s`（默认 5 秒），然后执行：

```gcode
QUERY_FILAMENT_STATUS
```

实际改变一次电平，观察状态是否更新。

**原因**

`buttons` 只在电平变化时调用回调。宽限期结束仍没有回调的 `None` 会被种子化为 `False`，即已卸载。

**恢复**

检查 pin 是否能被 MCU 读取、上拉/下拉是否正确、传感器是否真的改变了电平。修好后重启，或拔插一次让回调发生。对安全关键的打印，不要用“未知放行”代替修复传感器。

## 症状：换头时提示通道无耗材

**检查**

```gcode
QUERY_FILAMENT_STATUS
QUERY_TOOL_STATUS
```

确认目标通道为 `已装载`。如果显示 `已卸载`，检查该通道传感器；如果目标工具属于组，查看组内其它工具状态。

**原因**

换头前主模块调用耗材模块的 `resolve_tool_for_pickup`。明确无料且不在组内会被拒绝；明确无料且组内有后续有料工具会重定向；组内全是明确无料会整体拒绝。状态 `None` 则只警告并按有料处理。

**恢复**

装入耗材或修正 `continuation_groups`。维护时若只想设置温度而不参与组解析，可使用 `MULTITOOL_SET_TEMPERATURE ... BYPASS_FILAMENT=1`；它不绕过换头安全检查。

## 症状：配置了续打组，但断料只提示，没有自动暂停/换头

**检查**

确认：

- `continuation_groups` 非空且解析成功；
- 传感器变化的通道正是 `current_tool`；
- `print_stats.state` 正好是 `printing`；
- 目标工具在同组且状态为已装载；
- `PAUSE`、`RESUME` 宏由当前 Klipper 配置提供。

**原因**

自动断料处理只在续打组已启用、通道变为卸载、它是当前工具、不在换头/上一次断料处理中、通过去抖窗口且打印状态是 `printing` 时触发。没有续打组时，源码明确保持“只提示”行为。

**恢复**

先用 `QUERY_FILAMENT_STATUS` 和 `QUERY_TOOL_STATUS` 验证状态，再在打印中做可控的传感器测试。确保组顺序包含替代工具，且 `PAUSE`/`RESUME` 正常。若只需要停止而不自动换头，保留空组并在上层宏中实现自己的暂停策略。

## 症状：断料后立即暂停，未消耗管路残料

**检查**

查看：

```ini
[multitool_filament]
runout_continue_length: 50
runout_continue_poll_s: 0.3
```

并读取状态对象中的 `runout.active`、`runout.remaining_mm`、`runout.continue_length`。

**原因**

`runout_continue_length` 默认是 `0`，表示立即进入断料处理。启用延后时，插件记录断料瞬间的 toolhead E 绝对位置，以净送料增量计量；回抽会抵消已消耗量。

**恢复**

把长度设为传感器到喷嘴之间的实测残料长度，再重启验证。延后期间如果手动暂停、补料、换头、当前工具改变或打印结束，计时会自动取消；这时重新恢复打印后不会继续旧倒计时。

## 症状：断料续打选错工具或仍然暂停

**检查**

以 `continuation_groups: [1,2]` 为例：断料发生在 T1 时，源码从 T1 之后按环绕顺序查找 T2；只有 `loaded=True` 才算确定有料，`None` 可能被普通换头解析作为未知放行，但不会作为自动续打的明确有料候选。

**原因**

自动续打使用 `_find_next_loaded`，只选择组内明确已装载工具。当前工具不在组内、组只有它自己、或全组没有已装载成员时，执行 `PAUSE` 并提示无可续打热端。

**恢复**

修正组顺序、补料并让传感器产生真实上报。确认替代工具已加热目标；自动流程会复制旧工具目标温度，再执行 `CHANGE_TOOL`，关闭旧热端并 `RESUME`。

## 症状：续打后坐标偏移或速度限制不对

**检查**

检查自动续打过程是否包含 `RESUME`，以及是否启用了 `[multitool_offsets]`。查看 `multitool_offsets` 的 `applied_tool`、`applied_base` 和 `applied_*`。

**原因**

`RESUME` 内部恢复暂停时的 G-code 状态，可能把旧工具的 G-code 偏移写回；源码因此在 `RESUME` 后再次应用新工具偏移，并额外写回速度/加速度限制，因为 `RESTORE_GCODE_STATE` 不负责恢复 toolhead 层速度限制。

**恢复**

先暂停打印，确认机械位置；检查新工具偏移变量和自适应基准，再小范围恢复。不要在偏移未校准时用续打结果判断机构是否可靠。

## 症状：断料事件反复触发

**检查**

查看 `runout_event_delay`（默认 3 秒），并观察传感器是否抖动。确认断料处理结束后 `runout.active` 已恢复为 `false`。

**原因**

一次处理结束后，源码在 `runout_event_delay` 窗口内抑制新的事件；这只能抑制软件重复触发，不能修复持续抖动或错误电平。

**恢复**

机械上固定传感器、改善去抖或调整 `runout_event_delay`。不要通过无限增大延时掩盖传感器失效；测试时确保打印状态、当前工具和耗材状态一致。

相关页面：[耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)、[打印前耗材检查](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-Filament-Check)、[状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)。
