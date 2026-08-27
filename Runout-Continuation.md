# 断料续打

`multitool_filament` 的断料续打功能可以在当前工具头断料时，暂停打印并切换到同一续打组中仍有耗材的工具头。它不是“自动把料装入空通道”的功能：传感器必须能反映每个通道是否有料，机械换头钩子和标准 `PAUSE`/`RESUME` 流程也必须先验证。

![断料续打前端动画](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/home-runout-continuation.gif)

> 动图是受控演示状态。只有满足本页启用条件时，真实打印才会自动续打。

## 在 Mainsail 中会看到什么

- 当前通道断料后，面板顶部出现橙色断料横幅。
- 横幅显示断料工具、续打组中按配置顺序的下一成员和剩余长度；`runout_continue_length` 大于 `0` 时才显示进度条。
- 断料工具的料盘会进入警告动画，接替工具仍必须明确显示为有料。
- 工具下方的同色圆点和“断料续打组”卡片用于核对接替顺序。

横幅路线是配置顺序提示，不是后端已经选定工具的确认。后端会跳过明确无料的成员，例如 `[0,1,2]` 中 T0 断料、T1 无料、T2 有料时，横幅可能先提示 `T0 -> T1`，实际会切换到 T2；全组无料时则保持暂停。前端只列出至少包含两个成员的续打组，因此用于边界测试的单成员组不会显示成组卡片。横幅只在断料处理期间显示，处理结束后不会保留成一条恢复记录。没有配置续打组、断料的不是当前工具、打印不在 `printing` 状态或同组没有明确有料工具时，不会出现完整的自动切换过程。

> 需要固定断料检测开关时，可以使用项目作者设计的 [断料检测开关安装模型（MakerWorld）](https://makerworld.com.cn/zh/models/2620355-duo-re-duan-ba-tong-dao-jin-liao-kou-duan-liao-jia#profileId-3022231)。模型是可选的安装方案；接线、配置和插拔验证方法见[耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)。

## 启用条件

在 `[multitool]` 和 `[multitool_filament]` 都正确配置的前提下，只有配置了非空 `continuation_groups` 才启用自动断料处理：

```ini
[multitool_filament]
continuation_groups: [0,1],[2,3]
runout_continue_length: 0
runout_continue_poll_s: 0.3
pin_0: ^multihotend:IO0
pin_1: ^multihotend:IO1
pin_2: ^multihotend:IO2
pin_3: ^multihotend:IO3
```

每个方括号是一个有序组。工具编号必须在 `0..tool_count-1`，同一工具不能出现在多个组中。搜索从当前工具之后开始，按组内顺序环绕查找第一个明确“已装载”的工具；状态为“未知”的工具不会被断料事件选为续打目标。

例如，当前是 `T1`，组为 `[0,1,2]`，搜索顺序是 `T2 -> T0`；当前是 `T2` 时则是 `T0 -> T1`。组只有当前工具、当前工具不在任何组、或组内其他成员都明确无料时，都没有可续打目标。

## 断料事件的精确触发条件

传感器通道回调变为“已卸载”时，以下条件必须同时满足，插件才会安排自动处理：

1. 配置了 `continuation_groups`。
2. 断料通道是 `multitool.current_tool`。
3. 当前不在换头流程中（`multitool.active` 为假）。
4. 当前没有另一个断料事件正在处理。
5. 已经过上一次处理结束后的 `runout_event_delay` 去抖窗口，默认 3 秒。
6. `print_stats.state` 恰好是 `printing`。

因此，开机时某通道无料、手动拔料但当前没有打印、非当前工具通道断料、换头钩子运行期间的电平变化，都不会直接启动续打。没有配置续打组时，传感器仍会报告“已卸载”，但不会自动暂停或换头。

## 延后续打长度

`runout_continue_length` 默认是 `0`，表示断料事件一满足条件就进入暂停/续打处理。大于 0 时，插件会先让当前 G-code 继续运行，以消耗传感器到喷嘴之间的残余耗材：

- 事件触发瞬间记录当前 toolhead E 轴绝对坐标作为基准。
- 每隔 `runout_continue_poll_s` 秒读取一次 E 轴坐标。
- 只有净增量达到配置长度（单位 mm）才触发后续处理。
- 净送料量是 `当前 E - 触发时 E`；回抽会抵消此前的送料，不是简单累加所有 E 运动。

延后期间如果检测到手动暂停、换头开始、当前工具改变、传感器恢复为已装载或打印结束，插件会取消计时器并清除断料处理状态，不会随后自动执行一次过期的续打。轮询异常也会取消延后流程。

## 自动续打时序

找到同组有料工具后，内部脚本按以下顺序执行：

```mermaid
sequenceDiagram
    participant S as 耗材传感器
    participant F as multitool_filament
    participant P as pause_resume
    participant M as multitool
    participant H as 换头钩子
    S->>F: 当前工具 RELEASED
    F->>P: send_pause_command()
    F->>M: PAUSE
    F->>M: M104 T<新工具> S<旧热端目标温度>
    opt 定义了 before_swap
        F->>H: multitool_filament_before_swap FROM/TO
    end
    F->>M: CHANGE_TOOL T=<新工具>
    M->>H: 释放/抓取/等温
    F->>M: 关闭旧热端 S0
    opt 定义了 after_swap
        F->>H: multitool_filament_after_swap FROM/TO
    end
    F->>M: RESUME
    F->>M: 恢复速度限制并 M400
```

具体脚本是：

1. 先设置暂停标志，再执行 `PAUSE`，尽快停止继续进料。
2. 如果旧工具有目标温度，执行 `M104 T<目标工具> S<旧目标温度>`，让新工具开始升温。
3. 若定义了 `multitool_filament_before_swap`，以 `FROM=<旧工具> TO=<新工具>` 调用。
4. 执行 `CHANGE_TOOL T=<目标工具>`。该命令包含正常的释放、抓取、夹紧检查、等温、偏移和状态同步流程。
5. 执行 `MULTITOOL_SET_TEMPERATURE TOOL=<旧工具> S0 COMMAND=runout_close_old BYPASS_FILAMENT=1` 关闭旧热端。`BYPASS_FILAMENT=1` 是为了不因旧通道已经无料而被耗材解析再次拦截。
6. 若定义了 `multitool_filament_after_swap`，在 `RESUME` 前调用它。
7. 执行 `RESUME`，然后恢复断料前的速度/加速度限制并 `M400`。如果启用了偏移模块，`RESUME` 后会重新应用新工具偏移。

两个续打钩子都是可选的。`before_swap` 适合擦嘴等换头前动作；`after_swap` 适合新工具上料、排废或 prime。框架已经在 `before_swap` 前给新工具设置目标温度，不要在钩子中重复做普通 `Tn`/`CHANGE_TOOL`，也不要在已有补偿长度时再无意中挤出过量耗材。

示例：

```ini
[gcode_macro multitool_filament_before_swap]
gcode:
    {% set frm = params.FROM|int %}
    {% set to = params.TO|int %}
    M118 断料续打：T{frm} -> T{to}，执行换头前动作
    M400

[gcode_macro multitool_filament_after_swap]
gcode:
    {% set frm = params.FROM|int %}
    {% set to = params.TO|int %}
    # 按机器的废料区和温度条件填写真实动作
    M400
```

## 同组无料时的行为

如果 `_find_next_loaded` 找不到明确有料的后续工具，插件仍会先暂停打印，然后显示“同组无可续打热端，已暂停打印”，不会强行执行 `CHANGE_TOOL` 或 `RESUME`。这包括：

- 当前工具不在任何续打组。
- 组里只有当前工具。
- 组内其他工具全部明确无料。
- 其他成员状态是 `未知`，而不是明确已装载。

此时保持暂停，装料并确认传感器状态，再由操作者决定使用哪个工具。装料后可以手动执行 `CHANGE_TOOL T=n`，随后按打印系统的恢复流程继续；不要在喷嘴、料路和工具头状态未确认时直接 `RESUME`。

## 后续 OrcaSlicer 换头请求

断料切换到替代工具后，OrcaSlicer 可能仍会继续发送原来的 `T<旧编号>`。当该请求工具明确无料且它属于续打组时，普通换头解析会尝试选择同组后续的有料工具，并复制原请求工具的目标温度。整个组明确无料时会报错。

如果请求工具不属于任何组且明确无料，换头会报错而不是自动寻找其他组。状态未知时会警告并按有料处理，这是为了避免传感器暂时未上报导致误阻塞，但应在无人值守打印前修正传感器状态。

## 查询与验证

正常使用时先观察“换头系统”面板：插拔测试应改变对应料盘状态，续打组卡片应与配置一致，断料处理期间应出现横幅和进度。需要排查时再查询通道、组和延后设置：

```gcode
QUERY_FILAMENT_STATUS
```

断料延后期间，`multitool_filament` 状态中的字段可用于前端/API 观察：

```text
runout.active          true
runout.tool            触发工具编号
runout.remaining_mm    尚需净送料长度
runout.continue_length 配置的目标长度
```

建议按以下顺序做真实验证：

1. 空闲时逐个插拔耗材，确认面板中只有对应工具在百分比或 `--` 与 `空` 之间变化；异常时再用 `QUERY_FILAMENT_STATUS` 检查原始值。
2. 不配置 `continuation_groups` 做一次短打印测试：当前工具断料只更新状态和提示，不会由本模块自动暂停或换头。
3. 配置只含当前工具的组做一次短打印测试：当前工具断料会暂停，但因为没有替代工具，不会换头或自动恢复。
4. 使用 `[0,1]`，让 `T0` 打印、`T0` 传感器变为无料、`T1` 明确有料，先将 `runout_continue_length` 设为 `0` 做短打印测试。
5. 观察橙色横幅的 T0 到 T1 路线、剩余长度和换头动画，并确认打印恢复、旧热端关闭；需要深入判断时再核对日志顺序。
6. 再设置一个小的正数长度，在可控短路径中观察横幅进度；需要精确判断时再查看 `remaining_mm`，回抽不应被算成净送料。
7. 测试同组全无料，预期打印保持暂停；测试非当前通道断料，预期不会触发当前打印的续打。

测试期间将速度、加速度和移动范围限制在安全值，人在机器旁边观察。不要用真实长打印首次验证续打逻辑。

### 预期结果

有料替代工具存在时，打印按 `PAUSE -> 换头 -> 关闭旧热端 -> RESUME` 顺序恢复；同组无可用工具时保持暂停；延后模式只在净 E 送料达到目标后触发，期间的补料、暂停、换头或打印结束会取消计时。

## 常见错误与安全恢复

### 断料后没有反应

检查 `continuation_groups` 是否非空、当前 `print_stats.state` 是否为 `printing`、断料通道是否就是当前工具，以及是否仍在 `runout_event_delay` 去抖窗口。执行 `QUERY_FILAMENT_STATUS` 查看 `loaded`、`runout_enabled` 和当前工具。

### 立即暂停而没有续打

最常见原因是同组没有明确有料的下一个成员，或候选成员仍是未知。先保持暂停，装料并产生传感器回调，再按手动恢复流程处理；不要只修改组配置后直接恢复未完成的 G-code。

### 延后长度一直不归零

它按 toolhead E 轴净增量计数。没有实际正向送料、持续回抽，或期间发生手动暂停/换头/补料/打印结束，计时都会停止或取消。确认 `runout_continue_poll_s` 合法，并用短的正向挤出动作验证 E 轴是否增长。

### `CHANGE_TOOL` 或钩子失败

续打脚本会记录异常并保持打印暂停。先检查工具头是否半释放/半夹紧、目标热端是否达到安全温度、夹紧和耗材传感器是否一致；必要时断开加热并手动把机械状态恢复到明确位置。修复钩子后 `RESTART`，从安全的单次 `Tn` 换头测试开始，不要在失败现场直接重复 `RESUME`。

### 缺少 `PAUSE`、`RESUME` 宏

续打流程依赖 Klipper 的 `pause_resume` 对象和可执行的 `PAUSE`/`RESUME` 宏。先安装/恢复标准暂停宏，再做短测试；没有它们时只能使用手动断料处理。

## 相关页面

- [耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)
- [打印前耗材检查](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-Filament-Check)
- [工具换头生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)
- [温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)
- [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)
- [传感器与断料续打故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Sensors-and-Runout)
