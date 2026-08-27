# 换头故障排查

换头涉及真实机械运动。出现异常时先停止打印、关闭加热或保持在可控状态，确认工具没有卡在坞内，再决定是否重试。插件会在已进入准备阶段的失败路径恢复 `SAVE_GCODE_STATE` 和原加速度，但它不能修复已经发生的机械错位。

## 症状：执行 `Tn` 立即提示钩子未定义

**检查**

确认两个宏都存在，并且名称完全是：

```ini
[gcode_macro multitool_release_tool]
gcode:
    # 放回 params.TOOL 指定工具

[gcode_macro multitool_pickup_tool]
gcode:
    # 抓取 params.TOOL 指定工具
```

也可直接在前端的 G-code 控制台单独调用宏，验证是否能解析 `TOOL` 参数。

**原因**

主模块在实际机械动作前检查宏注册情况。仓库模板的默认宏故意使用 `action_raise_error`，如果没有替换，报错会明确说明钩子未实现。

**恢复**

为真实机构实现释放和抓取动作。宏必须使用 `params.TOOL|int` 处理工具编号，并在动作结束执行 `M400`。不要在钩子中调用 `T*`、`CHANGE_TOOL` 或 `UNTOOL`。

## 症状：提示“当前正在换头中，禁止重入”

**检查**

查看 `multitool_release_tool` 和 `multitool_pickup_tool`，以及它们调用的子宏，搜索 `T`、`CHANGE_TOOL`、`UNTOOL`。

**原因**

主流程设置 `active=True` 后，任何嵌套换头都会破坏保存的加速度、G-code 状态名和统计计时，因此源码在最早阶段拒绝重入。

**恢复**

让钩子只负责机构运动，不再触发换头命令。若是断料自动续打触发，确认 `multitool_filament_before_swap`/`after_swap` 中也没有间接调用换头。

## 症状：提示找不到 `[extruderN]` 或无法同步挤出保护

**检查**

按固定映射确认 section：

```text
T0 -> [extruder]
T1 -> [extruder1]
T2 -> [extruder2]
```

并检查 `tool_count` 没有超过实际配置的挤出机/热端 section 数量。

**原因**

当 `sync_active_extruder=True` 时，插件在目标工具切换前执行 `ACTIVATE_EXTRUDER`；目标 section 不存在会报错。共享物理 E 步进还会执行 `SYNC_EXTRUDER_MOTION`。

**恢复**

补齐或重命名对应 section。多工具头独立挤出机应确认是否需要 `sync_extruder_motion: False`；不要只为消除错误而关闭 `sync_active_extruder`，除非你的宏和挤出机管理确实自行完成了这些动作。

## 症状：夹紧自检失败

**检查**

```gcode
QUERY_CLAMP_STATUS
```

按动作阶段判断：

- 入口期望旧工具为 `clamped`，无工具时期望 `released`；
- 释放钩子后期望 `released`；
- 抓取钩子后期望 `clamped`。

检查 `PRESSED` 是否真的表示夹紧，并检查 `pin` 的 `!` 反相。

**原因**

按钮状态与期望状态不一致时，源码抛出“夹紧自检失败”，不会继续执行后续阶段。启动后没有真实上报时，第一次校验可能是种子化通过，不能代替真实检测。

**恢复**

停止并手动确认工具位置。修正接线、电平修饰符或钩子运动顺序，再用 `QUERY_CLAMP_STATUS` 观察实际状态。必要时调大 `settle_ms`，但不要用过大的延时掩盖机械不到位。

## 症状：目标工具无料，换头被拒绝或换到了同组其他工具

**检查**

```gcode
QUERY_FILAMENT_STATUS
QUERY_TOOL_STATUS
```

查看目标通道是否为 `已卸载`、是否属于 `continuation_groups`。

**原因**

启用耗材模块后，明确无料的工具会被阻止。若目标在续打组内，插件按组定义顺序从目标之后环绕查找下一个明确有料工具，并可能复制原工具目标温度；找不到明确有料但存在未知状态时，可能选择未知工具并给出警告；全组明确无料则报错。

**恢复**

装料后重新执行原命令，或修正续打组顺序和传感器电平。若是维护时确实要在无料状态下设温，使用 `MULTITOOL_SET_TEMPERATURE ... BYPASS_FILAMENT=1`；该参数只绕过温度命令的耗材解析，不会绕过真正 `Tn` 换头的无料检查。

## 症状：换头成功但温度没有等待，或一直在等待

**检查**

确认目标 section 的当前温度、目标温度和 `min_extrude_temp`。查看目标命令是 `M104` 还是 `M109`，并检查目标是否低于 `50` °C。

**原因**

换头后的等温使用目标热端的目标温度；目标小于等于 `50` °C 时跳过等待。`MULTITOOL_WAIT_TEMPERATURE` 在目标低于 `50` °C 时也不等待，正常等待窗口为目标温度 ±1.5 °C。回抽/补偿挤出另受当前温度是否达到每个 `[extruderN]` 的 `min_extrude_temp`（缺省 `170` °C）控制，温度不足时只提示并跳过。

**恢复**

将打印工具目标设为合适温度再换头，或确认关闭热端时的 `S=0` 不应等待。若补偿被跳过，先加热到 `min_extrude_temp`，或把补偿长度设为 `0` 明确关闭；不要在低温下强行挤出。

## 症状：换头失败后加速度或位置状态异常

**检查**

停止继续打印，执行 `QUERY_TOOL_STATUS` 检查 `current_tool` 和持久化值；该命令的控制台文本不包含 `active`、`change_from_tool` 或 `change_to_tool`。需要这些字段时，在 Mainsail 或 Klipper 状态 API 中检查 `multitool` 对象。同时检查日志中钩子错误、自检错误和 `RESTORE_GCODE_STATE` 之前的第一条异常。

**原因**

主流程在准备后使用 `try/finally` 恢复 `_tc_change_tool` G-code 状态和原 `max_accel`。释放确认前失败通常仍记录旧工具；释放确认后、抓取确认前记录 `-1`；抓取确认后的等温或补偿失败仍记录新工具。任何阶段都可能存在部分机械动作，软件记录不能代替现场确认。

**恢复**

先人工确认当前工具是已夹紧、已释放还是卡在中间，必要时断电后手动复位。修复钩子或传感器后再用低速单步测试。不要在物理状态不明时直接执行第二次 `Tn`。

## 症状：换头命令重复发送但没有机械动作

**检查**

看控制台是否输出“目标状态与当前一致 ...，无需机械换头”。

**原因**

目标工具等于 `current_tool` 时，主流程有意跳过释放/抓取。若启用了偏移模块，它仍会重新应用目标偏移；并同步活动挤出机和集成状态。

**恢复**

如果机械工具实际不在记录的工具上，先停止打印并修复状态，不要反复发送相同 `Tn`。确认后可执行正确的 `UNTOOL`/`Tn` 顺序重新建立状态。

相关页面：[换头生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)、[自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks)、[夹紧检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Clamp-Detection)。
