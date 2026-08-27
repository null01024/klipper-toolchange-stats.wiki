# 打印开始与打印结束

klipper-toolchange-stats 只负责工具切换和相关状态，不会猜测你的归零、调平、擦嘴、腔温或取件动作。PRINT_START/PRINT_END 是用户和 OrcaSlicer 之间的约定名称；如果已有同名宏，可以保留并按本页检查参数，也可以使用本页的 KTC_PRINT_START/KTC_PRINT_END 示例。

相关页面：

- [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)
- [工具切换生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)
- [耗材检测](https://github.com/null01024/klipper-toolchange-stats/wiki/Filament-Detection)
- [打印前耗材检查](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-Filament-Check)
- [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)

## 先确定宏接口

推荐让开始宏接受以下参数：

| 参数 | 必需 | 含义 |
| --- | --- | --- |
| BED_TEMP | 建议 | 热床目标温度 |
| EXTRUDER_TEMP | 建议 | 初始工具的喷嘴目标温度 |
| INITIAL_TOOL | 建议 | 打印开始时使用的工具编号 |
| TOOLS | 可选 | 本次打印会用到的工具列表，例如 0,1 |
| MESH_MIN/MESH_MAX 等 | 可选 | 只有你的床网流程实现了这些参数时才传 |

参数名是宏之间的约定，不是插件自动提供的全局变量。OrcaSlicer 必须把值作为 G-code 参数传给宏；宏也必须用 params 读取这些参数。

## 最小可用开始宏

下面的版本适用于需要一个通用起点的机器。启用了 [multitool_filament] 时，它会先做打印前耗材检查；未启用该模块时请删除 CHECK_PRINT_FILAMENT 分支，或不要向宏传入 TOOLS。随后它执行热床加热、归零、选择初始工具和喷嘴等温，不包含床网、擦嘴、腔温或排料动作。

~~~ini
[gcode_macro KTC_PRINT_START]
gcode:
    {% set bed = params.BED_TEMP|default(60)|float %}
    {% set hotend = params.EXTRUDER_TEMP|default(200)|float %}
    {% set initial_tool = params.INITIAL_TOOL|default(0)|int %}
    {% set tools = params.TOOLS|default("")|string %}

    {% if tools|trim %}
        CHECK_PRINT_FILAMENT TOOLS={tools}
    {% endif %}

    M140 S{bed}
    M190 S{bed}
    G28
    T{initial_tool}
    MULTITOOL_SET_TEMPERATURE TOOL={initial_tool} S={hotend}
    MULTITOOL_WAIT_TEMPERATURE TOOL={initial_tool} S={hotend}
    G92 E0
~~~

这个示例使用插件注册的 MULTITOOL_SET_TEMPERATURE 和 MULTITOOL_WAIT_TEMPERATURE，因此不依赖 M104/M109 覆写是否存在。它假定 G28 已经可以安全运行，并且 T0..Tn 的释放/抓取钩子已经完成低速测试。

在 Mainsail 控制台用于确认宏接口的固定值调用：

~~~gcode
KTC_PRINT_START BED_TEMP=60 EXTRUDER_TEMP=210 INITIAL_TOOL=0
~~~

启用了 `[multitool_filament]` 时，可在固定值测试中追加 `TOOLS=0,1`。先确认宏，再把 OrcaSlicer 的 `打印机起始G-code` 改为下面的 2.4.2 占位符模板。

OrcaSlicer 2.4.2 的 `打印机起始G-code` 可以直接使用：

~~~gcode
KTC_PRINT_START BED_TEMP={bed_temperature_initial_layer_single} EXTRUDER_TEMP={first_layer_temperature[initial_tool]} INITIAL_TOOL={initial_tool}
~~~

需要让 `[multitool_filament]` 检查本次使用工具时，使用 [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)中的 `TOOLS` 模板。该版本在常规路径下会在开始宏之后再输出一次初始 `Tn`；目标已经相同时插件不会重复执行机械释放和抓取，这是预期行为。特殊画线路径可能省略该行，最终以导出的 G-code 为准。

## 在开始宏中加入你的机器流程

通用流程通常按以下顺序组织：

1. 检查本次使用的耗材通道；
2. 异步开始热床和腔体加热；
3. 按机器要求归零；
4. 选择 INITIAL_TOOL；
5. 让初始工具达到出料温度；
6. 执行床网、调平、擦嘴和排料；
7. 清零 E 后交给 OrcaSlicer 生成的打印路径。

床网和调平动作应放在工具已经夹紧、喷嘴处于安全温度的阶段。排料位置、抬升高度和取件位置无法由插件替你推断，请使用机器现有宏或自行验证。

如果需要传入多工具温度，不要假定一个 EXTRUDER_TEMP 能代表所有工具。可以在自己的宏中读取额外参数，并对每个工具显式调用：

~~~gcode
MULTITOOL_SET_TEMPERATURE TOOL=0 S=210
MULTITOOL_SET_TEMPERATURE TOOL=1 S=205
~~~

只有真的需要等待时才调用对应的 MULTITOOL_WAIT_TEMPERATURE；未使用的工具可以只设待机温度。

## 保留现有 PRINT_START 名称

如果现有打印机配置已经使用 PRINT_START，可以把 KTC 示例改名为 PRINT_START，或使用一个薄包装：

~~~ini
[gcode_macro PRINT_START]
gcode:
    KTC_PRINT_START BED_TEMP={params.BED_TEMP|default(60)} EXTRUDER_TEMP={params.EXTRUDER_TEMP|default(200)} INITIAL_TOOL={params.INITIAL_TOOL|default(0)}{% if params.TOOLS is defined %} TOOLS={params.TOOLS}{% endif %}
~~~

包装宏中的参数名、默认值和是否传 TOOLS 必须与 OrcaSlicer 的 `打印机起始G-code` 一致。不要同时定义两个同名的 PRINT_START。

## 最小可用结束宏

结束流程至少要等待运动队列、关闭加热并卸下当前工具：

~~~ini
[gcode_macro KTC_PRINT_END]
gcode:
    M400
    TURN_OFF_HEATERS
    UNTOOL
~~~

OrcaSlicer 的 `打印机结束G-code`：

~~~gcode
KTC_PRINT_END
~~~

只有在工具释放路径和停靠坞经过验证后，才把 UNTOOL 自动放进结束流程。你的机器若需要末端回抽、抬升、移动到取件位置或清除床网，应将这些步骤按实际坐标加入结束宏；不要直接复制其他机器的坐标。

如果现有 PRINT_END 已经调用了 UNTOOL，OrcaSlicer 只调用 PRINT_END，不要再调用 KTC_PRINT_END 或额外的 UNTOOL。状态正确时第二次 `UNTOOL` 会因目标同为“无工具”而早退，但重复命令没有价值，也可能掩盖第一次卸载后的状态错位。

## 与断料续打的关系

启用 [multitool_filament] 和 continuation_groups 后，断料处理器会在打印状态为 printing 且当前通道断料时先暂停，再自动选择同组有料工具、复制旧热端目标温度、执行 CHANGE_TOOL、关闭旧热端并 RESUME。它不依赖 PRINT_END。

开始宏中的 CHECK_PRINT_FILAMENT 只负责开打前检查：

- TOOLS 中明确无料的通道会中止开始流程；
- 启动后还没有收到传感器状态的通道只警告；
- TOOLS 为空时跳过检查；
- 没有 continuation_groups 时，断料不会自动续打。

续打前后的额外擦嘴、排料或上料可以实现为：

~~~ini
[gcode_macro multitool_filament_before_swap]
gcode:
    {% set frm = params.FROM|int %}
    {% set to = params.TO|int %}
    ; 在此加入机器特有的换头前动作

[gcode_macro multitool_filament_after_swap]
gcode:
    {% set frm = params.FROM|int %}
    {% set to = params.TO|int %}
    ; 在此加入机器特有的换头后排料/Prime 动作
~~~

这些宏不能再次调用 Tn、CHANGE_TOOL 或 UNTOOL，也不要重复设置已经由框架复制的目标温度。

## 验证顺序

### 配置重启验证

重启 Klipper 后确认没有 section 解析错误、Unknown command 或 Tn/CHANGE_TOOL 冲突。执行：

~~~gcode
QUERY_TOOL_STATUS
~~~

确认当前工具、工具数量和持久化值合理。

### 空载换头验证

在已归零且工具坞附近无障碍时，先用低速手动验证 T0、T1 和 UNTOOL。确认结束后机械状态与 QUERY_TOOL_STATUS 一致，再做任何打印。

### 开始宏验证

用固定温度值运行一次 KTC_PRINT_START，站在急停旁观察热床、归零、抓取和等温顺序。需要中止时先停止运动并确认工具夹紧状态，不要马上重新发送整段宏。

### 首次多工具打印

使用小模型、低速度和少量工具变更。检查生成的 G-code 只有一次开始宏、每个中途工具变更只有一个 Tn/CHANGE_TOOL、结束时只执行一次卸载。OrcaSlicer 在开始宏后可能输出的同号初始 `Tn` 按上一节说明判断，不把它误认为中途重复换头。

## 排错

### CHECK_PRINT_FILAMENT 未知

确认 [multitool_filament] 已启用且 pin_0 到需要的通道都已配置。未知状态会警告而不是阻塞；若实际无料却被放行，应先修复传感器接线和 !、^、~ 电平修饰符。

### 开始宏在 Tn 处失败

确认 INITIAL_TOOL 是整数且不超过 tool_count-1，工具的释放/抓取钩子已定义，且当前打印头已归零。查看失败时的机械状态后再决定使用 [恢复与状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair)。

### 热床等温后喷嘴不加热

检查宏是否传入 EXTRUDER_TEMP、是否在宏中调用了 MULTITOOL_SET_TEMPERATURE，以及目标工具对应的 [extruderN] 是否存在。不要只看 OrcaSlicer 预览的温度文本。

### 结束时 UNTOOL 碰撞

立即停止并确认工具是否已经实际释放。结束宏里的 UNTOOL 不能代替安全 Z、归零和工具坞坐标检查；修正钩子或结束流程前不要重复执行。

### 断料后没有续打

检查 print_stats 是否为 printing、当前工具是否断料、continuation_groups 是否包含该工具、同组是否有料，以及 PAUSE/RESUME 是否可用。执行 QUERY_FILAMENT_STATUS 查看插件当前判断。
