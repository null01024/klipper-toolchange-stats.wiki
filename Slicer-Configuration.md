# 切片器配置

本页定义切片器和 klipper-toolchange-stats 之间的通用接口。不同切片器的占位符语法不同，因此示例把“宏参数名”和“切片器变量”分开说明，不假定某一台机器已经存在名为 PRINT_START 或 PRINT_END 的私有宏。

> **OrcaSlicer 用户**：请直接使用 [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)。OrcaSlicer 2.4.2 的 `耗材丝更换G-code` 应留空，由它自动生成原生 `Tn`；不要把本页面向其他切片器的自定义换工具模板填进去。

相关页面：

- [QuickStart](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [OrcaSlicer 2.4.2 配置](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Configuration)
- [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)
- [打印开始与结束](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-and-Print-End)
- [G-code 命令参考](https://github.com/null01024/klipper-toolchange-stats/wiki/G-Code-Reference)

## 切片器需要知道什么

切片器只需要把三个事件交给 Klipper：

| 事件 | 推荐接口 | 说明 |
| --- | --- | --- |
| 打印开始 | 用户定义的开始宏，例如 KTC_PRINT_START | 传入热床、首层喷嘴温度和初始工具 |
| 换工具 | T0、T1、T2... | 由插件注册；工具编号必须与 [multitool] 一致 |
| 打印结束 | 用户定义的结束宏，例如 KTC_PRINT_END | 完成关热、卸下热端和你的取件动作 |

PRINT_START 和 PRINT_END 不是插件自动创建的名字。你可以继续使用已有宏，也可以按 [打印开始与结束](https://github.com/null01024/klipper-toolchange-stats/wiki/Print-Start-and-Print-End) 创建示例中的 KTC_PRINT_START/KTC_PRINT_END，再把切片器调用名改成相同名字。

## 后端准备

在修改切片器前，先从 Mainsail 控制台完成：

~~~gcode
QUERY_TOOL_STATUS
T0
T1
UNTOOL
~~~

这些命令必须在归零、工具坞和换头钩子已经完成低速验证后执行。确认 T0..Tn 都能被插件注册，且没有旧的 [gcode_macro T0]、[gcode_macro T1] 等定义冲突。

如果使用独立挤出机或共用一个物理 E 步进，请先按 [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion) 设置 sync_extruder_motion。切片器不应该通过额外的 ACTIVATE_EXTRUDER 或 SYNC_EXTRUDER_MOTION 命令补救硬件模式。

## 打印机与工具数量

切片器中的工具数量必须不大于 [multitool] 的 tool_count，并且工具编号从 0 连续开始：

~~~text
切片器工具 0 -> T0 -> [extruder]
切片器工具 1 -> T1 -> [extruder1]
切片器工具 2 -> T2 -> [extruder2]
~~~

切片器中的喷嘴直径、耗材直径和温度限制应与真实工具一致。**XYZ 工具偏移只能由一处负责**：启用了 `[multitool_offsets]` 时，切片器能设置的工具偏移应设为 `0`，由 Klipper 在换头后应用 `tN_offset_*`；否则切片器和 Klipper 会重复补偿。OrcaSlicer 2.4.2 的逐挤出机项目只提供 X/Y 偏移，逐工具 Z 仍应由 Klipper 负责。只有明确不使用该模块、并决定让切片器负责坐标修正时，才在切片器中设置工具偏移。切片器里的“工具颜色”只影响预览；实际 Spoolman 料盘和 lane_data 映射按 [Spoolman 集成](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman) 设置。

## 通用开始 G-code

### 已有开始宏时

把下面的固定示例放进切片器的开始 G-code，先确认宏名和参数名与你的配置一致：

~~~gcode
; 使用你实际定义的开始宏名称
KTC_PRINT_START BED_TEMP=60 EXTRUDER_TEMP=210 INITIAL_TOOL=0
~~~

再把 60、210 和 0 替换为切片器对应的首层热床温度、首层喷嘴温度和初始工具变量。占位符必须使用你当前切片器版本/打印机配置的语法，不要把其他切片器的花括号或方括号直接复制过来。

一般需要传入的含义是：

| 宏参数 | 值的来源 |
| --- | --- |
| BED_TEMP | 首层热床目标温度 |
| EXTRUDER_TEMP | 初始工具的首层喷嘴目标温度 |
| INITIAL_TOOL | 初始工具编号，整数 0..tool_count-1 |
| TOOLS | 可选，本次打印实际会使用的工具编号列表，如 0,1 |
| TEMPS | 可选，只有你的开始宏实现了该参数时才传 |

如果开始宏不读取 TOOLS/TEMPS，就不要传这两个参数。向一个不支持的宏添加参数不会自动启用耗材检查。

### 没有开始宏时的最小接口

下面是一份与机器布局无关的最小示例。它只做设置热床、归零、选择初始工具和等待喷嘴，不包含床网、擦嘴、腔温或自适应调平；这些动作应按你的机器另外加入。

~~~ini
[gcode_macro KTC_PRINT_START]
gcode:
    {% set bed = params.BED_TEMP|default(60)|float %}
    {% set hotend = params.EXTRUDER_TEMP|default(200)|float %}
    {% set tool = params.INITIAL_TOOL|default(0)|int %}
    M140 S{bed}
    G28
    T{tool}
    M109 T{tool} S{hotend}
~~~

切片器对应的开始 G-code：

~~~gcode
KTC_PRINT_START BED_TEMP=60 EXTRUDER_TEMP=210 INITIAL_TOOL=0
~~~

这个示例假定打印前已经可以安全 G28，且 T0..Tn 的机械钩子已验证。不要把它当作所有运动学、探针或床网配置的完整模板。

## 换工具 G-code

下面的模板只用于不会自动输出原生 `Tn`、确实要求自定义换工具脚本的切片器。OrcaSlicer 2.4.2 不使用本节模板。

优先让切片器在工具变更处输出：

~~~gcode
TTOOL_TOKEN
~~~

其中 TOOL_TOKEN 要替换为当前切片器的工具变量，使最终 G-code 生成 T0、T1、T2。若切片器没有 Tn 模板而允许自定义换工具脚本，可以使用：

~~~gcode
CHANGE_TOOL T=TOOL_TOKEN
~~~

二者只选一种，不要在一个换工具事件中连续发送 Tn 和 CHANGE_TOOL。插件会在换头流程中处理激活的挤出机、共用 E 步进、温度等待、偏移和统计；不要在切片器换工具脚本中再次调用另一个 Tn、CHANGE_TOOL 或 UNTOOL。

不要定义与插件同名的 [gcode_macro T0]、[gcode_macro T1]、[gcode_macro CHANGE_TOOL] 或 [gcode_macro UNTOOL]。连接阶段检测到冲突会拒绝启动。

## 温度命令

仓库提供的默认配置会覆写 M104/M109：

- 不带 T 时，有当前工具就作用于当前工具；还没有工具时默认 T0；
- 带 T 时作用于指定工具；
- M109 目标温度达到 50°C 及以上时等待目标值附近，低于 50°C 时只设置温度，避免 M109 S0 等待冷却；
- 断料续打组启用时，温度命令可能按组内可用工具解析实际目标。

开始 G-code 中建议显式传 T，尤其是刚启动且当前没有工具时：

~~~gcode
M104 T0 S210
M109 T0 S210
~~~

不要把 M99104、M99109 当作切片器接口；它们是默认宏为保留 Klipper 原始命令而使用的内部名称。

## 打印结束 G-code

如果已有结束宏，切片器只需要调用它：

~~~gcode
KTC_PRINT_END
~~~

没有结束宏时，可以从下面的最小版本开始，再加入你的安全抬升、擦嘴和取件位置：

~~~ini
[gcode_macro KTC_PRINT_END]
gcode:
    M400
    TURN_OFF_HEATERS
    UNTOOL
~~~

UNTOOL 会调用你的释放钩子。只有在释放路径、工具坞和未归位场景都已经验证后，才把它放进自动结束流程。不要在切片器结束 G-code 和 KTC_PRINT_END 中各调用一次 UNTOOL。

## 耗材检查参数

启用 [multitool_filament] 后，可以在开始宏中接收切片器传来的工具列表：

~~~ini
[gcode_macro KTC_PRINT_START]
gcode:
    {% set tools = params.TOOLS|default("")|string %}
    CHECK_PRINT_FILAMENT TOOLS={tools}
    # 这里继续写你的归零、加热和初始工具流程
~~~

切片器调用示例：

~~~gcode
KTC_PRINT_START BED_TEMP=60 EXTRUDER_TEMP=210 INITIAL_TOOL=0 TOOLS=0,1
~~~

TOOLS 为空时检查会跳过；明确无料的通道会中止开始流程；启动后从未收到状态的通道只警告并按可用处理。断料自动续打还需要 continuation_groups、PAUSE 和 RESUME，详见 [断料续打](https://github.com/null01024/klipper-toolchange-stats/wiki/Runout-Continuation)。

## 用生成的 G-code 验证

切片后先在文本中检查：

1. 文件开头只调用一次开始宏，并包含 BED_TEMP、EXTRUDER_TEMP 和 INITIAL_TOOL。
2. 工具变更处输出的编号在 0..tool_count-1，且每次事件只有一个换工具命令。
3. 文件结尾调用一次结束宏。
4. 没有残留的旧 Tn 宏名、会自动卸载工具的重复脚本或未定义的私有宏。
5. 直接运行前，复制一份 G-code，去掉实际挤出和高风险移动，先在控制台逐行验证宏展开结果。

## 排错

### Unknown command: Tn

确认 Klipper 已成功启动 [multitool]，tool_count 覆盖该编号，且没有配置加载错误。执行 QUERY_TOOL_STATUS；如果命令也不存在，先修复后端，不要改切片器脚本。

### 启动时提示参数不存在

切片器调用的宏名称或参数名与你的 G-code 宏定义不一致。检查宏中读取的是 BED_TEMP/EXTRUDER_TEMP/INITIAL_TOOL 还是其他名称；二者必须统一。

### 发送一次工具变更却机械动作两次

通常是切片器同时配置了 Tn 和自定义 CHANGE_TOOL，或旧的 Tn 宏仍存在。保留一个换工具入口，删除同名冲突后重启 Klipper。

### M109 等待了错误热端

检查是否省略了 T 参数、当前工具状态是否正确，以及是否启用了断料续打组。多工具开始流程建议给 M104/M109 显式写 T。

### 预览颜色正确但机器使用了另一盘料

预览颜色不是 Spoolman 关联。检查 SET_TOOL_SPOOL_ID、QUERY_TOOL_STATUS 和 lane_data；按 [OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data) 验证 Moonraker 数据。

### PRINT_START 执行到一半失败

先停止自动重试，确认当前热端是否已经夹紧、温度是否仍在升高、打印是否处于暂停状态。执行 QUERY_TOOL_STATUS，再按 [恢复与状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair) 处理状态，不要盲目重新发送整个开始 G-code。
