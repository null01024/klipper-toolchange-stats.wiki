# 恢复与状态修复

换头失败、急停、断电或手动移动工具后，软件记录的 current_tool 可能与机械实际状态不同。本页的原则是：先停止自动动作并确认机械状态，再修复持久化值；不要用一条 Tn 命令去猜测机器当前挂着什么。

相关页面：

- [QuickStart](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [工具切换生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)
- [状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)
- [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets)
- [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)

## 先做安全处理

1. 在 Mainsail 中暂停或停止打印，必要时使用机器急停。
2. 确认加热棒、运动部件和工具坞没有继续动作。
3. 目视确认当前是否有工具被物理夹紧，以及工具位于哪个坞位。
4. 若发生碰撞、失步或断电，重新归零前不要移动到工具坞。
5. 在状态修复完成前，不要重复发送 T0、T1、CHANGE_TOOL 或 UNTOOL。

控制台状态不等于机械事实。尤其在电机失步、手动拆下工具或换头钩子执行到一半时，必须以实物检查为准。

## 验证和查询当前状态

执行：

~~~gcode
QUERY_TOOL_STATUS
~~~

输出包含：

- 当前内存值 current_tool；
- myvariables.cfg 中读取的持久化 current_tool；
- 自适应偏移的 base_tool；
- 工具数量和 T0..Tn 范围；
- 每个工具的 Spoolman ID；
- lane_data 最近一次同步状态；
- 回抽/补偿参数。

当前工具编号 -1 表示软件认为没有热端。插件启动时从 [save_variables] 读取 current_tool；小于 -1 或超出 tool_count 的值会被当作 -1。

## 状态决策表

| 目视确认的机械状态 | QUERY_TOOL_STATUS 状态 | 推荐动作 |
| --- | --- | --- |
| 没有工具 | -1 | 不需要修复工具编号；确认已归零后再继续 |
| 没有工具 | Tn | 不要发送 UNTOOL；将持久化 current_tool 修复为 -1 并重启 |
| Tn 已夹紧 | -1 | 不要发送 Tn（会按“无工具”尝试抓取）；将持久化 current_tool 修复为 n 并重启 |
| Tn 已夹紧 | 另一个 Tm | 先停止并确认没有双工具或位置丢失；按实际工具修复为 n 并重启 |
| 无法确认 | 任意 | 保持停止状态，先人工检查或拆解工具机构，再修复 |

表格只修复软件状态，不会把松动、未锁紧或位置错误的工具变成安全状态。

## 修复 current_tool

### 物理上没有工具时

只有在目视确认工具已经卸下、运动队列停止后执行：

~~~gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=-1
RESTART
QUERY_TOOL_STATUS
~~~

SAVE_VARIABLE 先修改磁盘值；RESTART 才会让插件重新读取它并同步 active extruder。不要只执行 SAVE_VARIABLE 后继续打印。

### 物理上已夹紧 Tn 时

只有在确认工具确实是 Tn、夹紧机构稳定、不会触发机械动作时执行：

~~~gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=2
RESTART
QUERY_TOOL_STATUS
~~~

把 2 换成实际工具编号。重启后插件会把当前工具重新同步到对应的 [extruderN]；如果该 section 不存在，Klipper 会报配置错误，需先按 [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders) 修复。

启动恢复不会自动应用 `[multitool_offsets]` 的 XYZ 偏移。若启用了该模块，在打印或依赖偏移的移动前，先确认物理工具和 `current_tool` 都是 T2；启用了耗材模块时还要用 `QUERY_FILAMENT_STATUS` 确认请求不会因无料而被续打组改写。随后发送一次 `T2`，让同工具早退分支应用偏移而不做机械换头，并在 Mainsail 或状态 API 中检查 `multitool_offsets.applied_tool` 与 `applied_*`。

如果无法可靠确认工具编号，不要尝试每个 Tn 直到“碰巧成功”。保持工具卸下/机器停止，查找机械标记或拆下工具后再修复为 -1。

## 修复 Spoolman 映射

工具状态恢复后，用命令修复料盘映射：

~~~gcode
SET_TOOL_SPOOL_ID TOOL=2 SPOOL_ID=<实际料盘ID>
SET_TOOL_SPOOL_ID TOOL=3 SPOOL_ID=0
SYNC_ORCA_LANE_DATA
~~~

SPOOL_ID=0 表示解除关联。不要直接改 myvariables.cfg 中的 tool_n_spool_id，除非 Klipper 已停止并且你有备份。详见 [Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman)。

## 修复自适应偏移状态

启用 [multitool_offsets] 且 z_offset_adaptive 为 True 时，插件会在打印开始清空 base_tool，并在首次工具应用偏移时重新建立基准。若上一次任务中断后 base_tool 明显过期，可以在确认没有打印任务时清除持久化值：

~~~gcode
SAVE_VARIABLE VARIABLE=base_tool VALUE=-1
RESTART
~~~

不要为了修复工具挂载状态而随意把 tN_offset_x/y/z 写成 0。偏移是校准结果；需要重新校准时按 [工具偏移](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Offsets) 和你的校准方案执行。

如果只想清除当前 G-code 偏移而不改校准数据：

~~~gcode
SET_GCODE_OFFSET X=0 Y=0 Z=0 MOVE=0
~~~

这不会删除 save_variables 中的校准值；下一次工具切换仍可能重新应用它们。

## Touch Z 状态

启用 [multitool_touch_z] 时：

~~~gcode
QUERY_TOUCH_Z
~~~

可查看最近一次探测和工具结果。CLEAR_TOUCH_Z 只清除 Touch Z 模块当前内存中的探测结果，不等同于删除 [save_variables] 中已保存的 tN_offset_z。不要把它当作偏移归零命令。

若确认某个持久化 Z 偏移需要归零，应先备份并确认工具编号，再在 Klipper 控制台执行：

~~~gcode
SAVE_VARIABLE VARIABLE=t2_offset_z VALUE=0
RESTART
~~~

把 2 换成实际工具编号。只有在明确知道校准数据不再适用时才这样做；更推荐重新运行 [Touch Z](https://github.com/null01024/klipper-toolchange-stats/wiki/Touch-Z) 校准。

## 恢复 myvariables.cfg

save_variables 的文件路径由 [save_variables] filename 决定，模板通常是：

~~~ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg
~~~

文件缺失、权限错误或内容被截断时，Klipper 可能无法加载持久化变量。安全处理步骤：

1. 停止 Klipper 服务，避免运行中的 SAVE_VARIABLE 覆盖文件；
2. 复制当前文件到一个明确的备份路径；
3. 从最近一次可信备份恢复；
4. 启动 Klipper，检查 QUERY_TOOL_STATUS、Spoolman ID 和偏移状态；
5. 若没有可用备份，创建一个空的 save_variables 文件并让插件从 -1/0 默认值启动，再逐项重新设置。

示例检查命令：

~~~bash
grep -nE 'current_tool|base_tool|tool_[0-9]+_spool_id|t[0-9]+_offset_' ~/printer_data/config/myvariables.cfg
~~~

不要公开分享包含个人配置、网络地址或其他插件持久化变量的完整文件。

## 换头异常后的内部恢复

主流程在换头前会保存 G-code 状态和加速度，并在成功或失败路径中尝试恢复；失败的换头不会提交换头统计。发生异常时，插件会把 active 标志清除，并按最后完成的内部状态重新同步软件对象。

这能避免配置状态长期卡在换头中，但不能判断机械钩子是否真的完成。钩子中途断电、失步或夹紧检测失效时，仍必须人工确认。

如果 Mainsail 或 Klipper 状态 API 中的 `multitool.active` 长时间仍为 `True`，先不要再次换头，保存 Klipper 日志并重启 Klipper。`QUERY_TOOL_STATUS` 的控制台文本本身不显示 `active` 字段。重启后重新查询状态，必要时按本页决策表修复。

## 归零和重新开始

状态修复后，按以下顺序恢复打印：

1. 重新归零所有需要的轴；
2. 确认当前工具和持久化工具一致；
3. 若当前已有工具且启用了偏移，按上面的条件发送一次同编号 `Tn` 并检查 `applied_*`；
4. 低速执行一次已知安全的工具切换，观察释放、抓取和夹紧；
5. 检查当前 G-code 偏移、温度和耗材状态；
6. 用小模型重新开始，不要直接恢复到发生故障的长任务；
7. 续打功能需要另行确认 PAUSE/RESUME、continuation_groups 和新旧工具的料线状态。

## 排错

### RESTART 后 current_tool 又变回旧值

检查实际加载的 [save_variables] filename、文件权限和是否有多个 printer.cfg include。确认 SAVE_VARIABLE 命令没有发送到另一台 Klipper 实例，并检查重启日志中的变量加载错误。

### 修复为 Tn 后启动报错

确认 n 在 0..tool_count-1 范围内，并且 [extruder]、[extruderN] section 名称符合编号规则。不要为了让插件启动而随意改 tool_count；这会改变已注册的工具命令。

### 软件显示无工具但物理上有工具

不要发送 Tn。Tn 在软件看来是从无工具状态抓取，会跳过旧工具释放路径。先按“物理上已夹紧 Tn 时”修复 current_tool，再重启、归零和低速验证。

### 物理上没有工具但软件显示 Tn

不要发送 UNTOOL。UNTOOL 会按软件状态调用释放钩子，可能把运动头带入空坞或错误位置。修复为 -1 后重启。

### 偏移看起来突然变化

检查是否进入了新的 printing 状态，z_offset_adaptive 是否自动换了 base_tool，以及 tN_offset_* 是否被最近一次校准写入。分别查询 QUERY_TOOL_STATUS、QUERY_TOUCH_Z 和前端 offset 状态，不要先清零所有偏移。

### 状态修复后 lane_data 仍旧

执行 SYNC_ORCA_LANE_DATA，再检查 Moonraker 的 lane_data API。lane_data 与 current_tool 修复是两个独立步骤，详见 [OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)。
