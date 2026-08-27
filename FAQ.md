# 常见问题

## 这是多热端还是多工具头插件？

两种结构都可以。主模块只要求工具编号和对应的 `[extruderN]` section。多热端共用物理 E 步进时通常保持 `sync_extruder_motion: True`；每个工具头有独立 E 步进、且不需要共享运动队列时，设置为 `False`。机构的放回/抓取动作必须由用户钩子实现。

## 工具编号为什么从 T0 开始？

这是源码固定的映射：`T0 -> [extruder]`，`T1 -> [extruder1]`，之后以此类推。`tool_count: N` 只会注册 `T0` 到 `T{N-1}`，不会注册 `TN`。

## 一定要配置 `[save_variables]` 吗？

必须配置。主模块在释放确认后和抓取确认后都会执行 `SAVE_VARIABLE`；缺少它时，机械动作可能已经发生，换头才因命令不存在而中止。它还保存偏移、料盘映射和统计历史。系统中只能有一个 `[save_variables]` section；仓库模板的文件是 `~/printer_data/config/myvariables.cfg`。

## 为什么安装后执行 T0 还会报错？

仓库模板的 `multitool_release_tool` 和 `multitool_pickup_tool` 默认会主动 `action_raise_error`。它们只是安全占位，必须替换成当前机器的放回/抓取动作，并在动作结束使用 `M400`。参见[自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks)。

## 我可以继续保留旧的 `[gcode_macro T0]` 吗？

不能与插件同时注册同名命令。插件在连接阶段会检测 `Tn`、`UNTOOL`、`CHANGE_TOOL`、几个查询/辅助命令的冲突并拒绝启动。请删除或重命名旧换头宏；模板的 `M104`/`M109` 是另一层包装，原始命令保留为 `M99104`/`M99109`。

## `CHANGE_TOOL T=-1` 和 `UNTOOL` 有什么区别？

两者都会请求卸下当前工具。`UNTOOL` 额外支持未归位准备：当启用 `untool_unhomed_prepare`、当前有工具且 XYZ 未全归位时，先归位缺失 X/Y，临时设置 Z=0 并抬升 10 mm，然后进入标准卸载流程。`CHANGE_TOOL T=-1` 不经过这个命令入口的准备分支。

## 为什么执行 `T0` 没有机械动作？

如果 `T0` 已经是 `current_tool`，插件会输出“目标状态与当前一致”，跳过机械释放/抓取。这仍会应用偏移、同步活动挤出机并刷新集成状态。若软件记录和实际工具不一致，应停止并人工确认，不要重复发送同一命令。

## 是否可以只设温度，不安装工具？

可以使用 `MULTITOOL_SET_TEMPERATURE` 或 `MULTITOOL_WAIT_TEMPERATURE`，但 `TOOL` 仍必须在范围内。维护时要绕过续打组耗材解析，可加 `BYPASS_FILAMENT=1`；这不会绕过真正 `Tn` 换头的机构、夹紧或耗材检查。

## 为什么 `M109 S0` 不等待冷却？

源码把低于 `50` °C 的目标视为关闭/冷却目标，模板 `M109` 和辅助等待命令都只设置温度而不进入 `TEMPERATURE_WAIT`。正常加热目标会等待目标 ±1.5 °C。

## 不配置 `[multitool_filament]` 会怎样？

主模块探测不到耗材对象时会把工具视为不受耗材检查阻塞；基础换头仍可运行，但不会有耗材状态、打印前检查或自动续打。配置该 section 后，每个 `tool_count` 对应的 `pin_N` 都必须存在。

## 不配置 `continuation_groups`，耗材传感器还有用吗？

有用。状态仍会更新，`QUERY_FILAMENT_STATUS` 和 `CHECK_PRINT_FILAMENT` 仍可用，换头前明确无料也会被阻止；只是打印中断料不会自动暂停/续打，只会提示状态。

## `runout_continue_length` 应该填什么？

填从传感器触发位置到喷嘴之间需要消耗的剩余耗材长度，单位 mm。默认 `0` 表示断料立即处理。启用后按 toolhead E 轴的净送料增量计数，回抽会抵消；手动暂停、补料、换头、当前工具改变或打印结束会取消延后计时。

## 续打组如何选择替代工具？

组是有序的，例如 `[0,1,2]`。当前工具断料时，从它之后按环绕顺序寻找明确 `loaded=True` 的成员；当前工具不在组内、组只有它自己或没有有料成员时，保持暂停。普通换头请求的目标无料时，组内有料工具还可能被重定向。

## 为什么耗材状态是未知？

`buttons` helper 只在电平变化时回调。启动宽限期（默认 5 秒）内没有回调的通道最终会定为未装载；在宽限期或刚启动时仍可能是 `None`。`CHECK_PRINT_FILAMENT` 对未知状态只警告并按有料处理，关键打印前应先修好接线和电平。

## `[multitool_offsets]` 会自动测量偏移吗？

不会。它只从 `save_variables` 读取 `tN_offset_x/y/z` 并在换头后应用。仓库的 `calibration.cfg` 可调用外部 `tools_calibrate` 测量 XYZ；`multitool_touch_z` 是本项目独立的接触式 Z 测量模块。校准边界见[偏移与校准故障排查](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Offsets-and-Calibration)。

## `z_offset_adaptive` 会改变保存的 Z 值吗？

不会改写每个工具的 `tN_offset_z`。每次真正进入 `printing` 时清空内存中的基准；首次应用的工具成为基准，并实际应用 `tool_z - base_z`。基准工具编号另存为 `base_tool`。`paused -> printing` 不会重置，以便断料续打。

## `CLEAR_TOUCH_Z` 为什么清不掉换头后的偏移？

它只清除 Touch Z 对象当前运行中的结果和样本，不删除 `save_variables` 中的 `tN_offset_z`。要改变换头后使用的偏移，需要重新校准覆盖，或备份后用 `SAVE_VARIABLE` 写入明确值。

## 统计模块有查询命令吗？

没有。启用 `[multitool_stats]` 后自动统计 `release`、`pickup`、`heat_wait`，通过状态对象提供数据，并在打印结束输出报告。只有成功换头计入次数；钩子异常或夹紧失败会丢弃本次计时。状态字段见[状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)。

## 为什么统计历史只保留七天？

源码固定使用最近 7 个日期生成 `tc_daily` 窗口，过期日期会被丢弃。总次数和总耗时仍会通过持久化键累计。

## Spoolman 和 Orca 是必需的吗？

不是。Spoolman 关联和 Orca `lane_data` 同步属于集成功能。无 Moonraker webhook 时基础换头不应因此失败，只会把同步状态记为不可用并给出警告。使用 `SET_TOOL_SPOOL_ID` 关联料盘，使用 `SYNC_ORCA_LANE_DATA` 手动刷新。

## Mainsail 页面从哪里来？

仓库包含编译好的 Mainsail 产物目录。安装脚本可将本地产物部署/更新到 `~/mainsail`，并保留现有 `config.json`。页面数据仍依赖 Klipper 对象和 Moonraker；前端打不开时先用 `QUERY_TOOL_STATUS` 验证后端。

## 如何安全更新或卸载？

更新前备份 `printer.cfg`、`multitool/` 和 `myvariables.cfg`。更新脚本会维护插件软链接；卸载脚本会移除本仓库后端软链接、对刀插件、`[multitool_lane_data]` 和 `multitool` include，并删除 `multitool/` 配置目录，但不会修改前端目录。完整步骤见[备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)。

## 可以把 Wiki 当作版本固定的 API 文档吗？

页面描述以当前仓库源码为准。升级插件后应重新核对[命令参考](https://github.com/null01024/klipper-toolchange-stats/wiki/G-Code-Reference)、[配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)和[状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)，尤其是外部 Klipper、Moonraker 和校准插件的兼容变化。
