# 最小配置

本文给出只启用核心换头功能的起点配置。它能让 Klipper 注册工具命令、保存当前工具状态并调用用户钩子；它不会凭空产生安全的机械换头路径。没有真实的放回/抓取动作前，两个钩子会保持报错，不能执行 T0/T1。

第一次接入请先读 [前置条件与安全须知](https://github.com/null01024/klipper-toolchange-stats/wiki/Prerequisites-and-Safety)，再决定使用 [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion) 的哪一种结构。

## 配置文件布局

推荐把插件配置放在 Klipper 配置目录下的 multitool 子目录：

~~~text
~/printer_data/config/
├── printer.cfg
├── myvariables.cfg
└── multitool/
    └── multitool_config.cfg
~~~

在最终会被 Klipper 加载的主配置文件中加入一次：

~~~ini
[include multitool/*.cfg]
~~~

自动安装器会尝试把这行插入 printer.cfg 顶部。手动安装时必须自己加入。不要同时在 printer.cfg 和另一个被 include 的文件中重复定义相同 section。

## 核心配置

下面是核心 section 的示例。假设有两个工具、一个共享的物理 E 步进机；若你的结构是独立挤出机，请按 [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion) 修改同步选项。

~~~ini
# 只保留一个 [save_variables]；已有 section 时合并 filename，不要重复定义
[save_variables]
filename: ~/printer_data/config/myvariables.cfg

[multitool]
tool_count: 2
z_hop: 0.4
feed_z: 600
accel_swap: 8000
untool_safe_z: 10
untool_unhomed_prepare: True

# 共享物理 E 步进机时保持以下值
sync_active_extruder: True
sync_extruder_motion: True
extruder_motion_sync_stepper: extruder
default_pressure_advance_extruder: extruder

# 第一次验证可以保持 0，避免自动回抽/补偿
extrude_compensation_length: 0
extrude_compensation_speed: 1800

# 没有 Spoolman 时也可保持默认值；不用同步时可设 False
sync_active_spool: True
~~~

tool_count 必须是 1 到 16 的整数。它决定注册 T0 到 T1（本例）以及对应的工具范围；如果实际有四个工具，应改成 4，工具范围就是 T0 到 T3。

[save_variables] 是必需的核心依赖。插件启动时从它读取 current_tool；换头成功后写回当前工具。不要把 filename 改成未经确认的路径，也不要在不知道内容的情况下清空持久化文件。

## 安全的钩子占位

默认钩子必须存在。下面的版本可以安全启动，但任何换头命令都会报告“尚未实现”，用来防止误把占位配置当成真实机械路径：

~~~ini
[gcode_macro multitool_release_tool]
gcode:
    {% set tool = params.TOOL|int %}
    {action_raise_error("multitool_release_tool 尚未配置真实机械动作，拒绝放回 T%d" % tool)}

[gcode_macro multitool_pickup_tool]
gcode:
    {% set tool = params.TOOL|int %}
    {action_raise_error("multitool_pickup_tool 尚未配置真实机械动作，拒绝抓取 T%d" % tool)}
~~~

完成机械设计后，把两个宏的 action_raise_error 替换成真实动作。最小结构如下，注释里的位置和速度都是占位符，不能直接当作机器坐标：

~~~ini
[gcode_macro multitool_release_tool]
gcode:
    {% set tool = params.TOOL|int %}
    # 这里写把 T{tool} 放回坞中的动作
    # G90
    # G0 X=替换为实测值 Y=替换为实测值 F=替换为安全速度
    M400

[gcode_macro multitool_pickup_tool]
gcode:
    {% set tool = params.TOOL|int %}
    # 这里写从坞中抓取 T{tool} 的动作
    # G90
    # G0 X=替换为实测值 Y=替换为实测值 F=替换为安全速度
    M400
~~~

注释中的 X=替换为实测值 只是说明写法，不是有效 G-code。实际配置应使用真实数值、Jinja 分支或专用方案模板。使用 CxChanger 时，按 [CxChanger 工作示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example) 配置转发宏。

## 钩子接口约束

插件调用放回宏时传 TOOL=<整数>，整数范围为 0 到 tool_count - 1；抓取宏同样如此。钩子应遵守：

- 只执行当前工具的机械放回或抓取动作，不自行修改插件的 current_tool。
- 结束前执行 M400，等待运动队列清空。
- 路径中明确使用安全的坐标模式；通常以 G90 开始，避免被打印文件留下的 G91 影响。
- 不调用 T0、T1、CHANGE_TOOL 或 UNTOOL。钩子再次触发换头会被主模块拒绝重入。
- 不在未归位或未确认安全高度时把工具头移动到停靠坞。主模块的 z_hop 只负责换头流程中的相对抬升，不替你规划坞前安全路径。

主流程会在钩子前后保存/恢复 G-code 状态、切换临时加速度、检查夹紧状态（若启用）、激活对应挤出机、等待目标热端温度并持久化状态。钩子不要重复维护这些状态。

## 工具 section 必须存在

插件按固定名字查找工具热端：

~~~ini
# T0
[extruder]
# 这里放现有、已验证的 T0 挤出机/热端配置

# T1
[extruder1]
# 这里放现有、已验证的 T1 热端配置
~~~

如果 tool_count: 2 却没有 [extruder1]，抓取 T1、等待温度或激活挤出机时会失败。不要用 [heater_generic] 代替工具的 extruder section；插件和 Klipper 的活动挤出机接口需要上述名字。完整的编号规则见 [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)。

## 可选的温度宏

仓库默认 multitool_config.cfg 还包含 M104/M109 覆写宏：

- 不传 T 时，当前工具有效就使用 current_tool；没有工具时默认 T0。
- 传入 T 时，会把温度命令作用到对应的工具 section。
- M109 目标温度达到 50°C 及以上时等待目标温度上下 1.5°C；低于 50°C 时只设置温度，不等待冷却完成。

如果手动只写核心 section，可以暂时不覆写 M104/M109，使用自己现有的温度宏；需要统一工具温度和耗材续打解析时，再从仓库模板加入对应宏。细节见 [温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)。

## 冲突宏

插件在 Klipper 连接阶段会检查以下命令是否已被其他 section 注册：

~~~text
T0 .. T(tool_count-1)
UNTOOL
CHANGE_TOOL
QUERY_TOOL_STATUS
SET_TOOL_SPOOL_ID
SYNC_ORCA_LANE_DATA
MULTITOOL_SET_TEMPERATURE
MULTITOOL_WAIT_TEMPERATURE
~~~

旧的 gcode_macro T0、gcode_macro T1、gcode_macro UNTOOL 等必须删除、改名或停止 include。不要只在插件加载后再覆盖插件命令；启动时会直接报出冲突名称。

## 启动前检查

把实际热端 section、核心配置和钩子加入后，先只重载配置：

~~~text
RESTART
~~~

然后检查：

~~~text
QUERY_TOOL_STATUS
~~~

正常时可以看到当前内存工具（首次通常是“无热端”）、持久化值、工具数量和同步设置。也可以从 SSH 检查配置：

~~~bash
CONFIG_PATH="$HOME/printer_data/config"
rg -n '^\[include multitool/\*\.cfg\]$' "$CONFIG_PATH/printer.cfg"
rg -n '^\[save_variables\]|^\[multitool\]|^tool_count:|^sync_extruder_motion:' "$CONFIG_PATH/multitool"
~~~

如果 RESTART 失败，先查看 sudo systemctl status klipper --no-pager 和 journalctl -u klipper -n 100 --no-pager；不要在配置未加载时执行 T0。

## 第一次机械验证

只有在两个钩子使用真实、低速、已测量的动作后才做以下流程：

1. 让喷嘴远离床面、停靠坞和传感器，确认急停可用。
2. 先执行 G28，再执行 QUERY_TOOL_STATUS。
3. 如果当前显示无工具，先测试抓取 T0；如果显示已有工具，先执行 UNTOOL，观察放回路径。
4. 用 T0 或 T1 做一次单步换头，确认工具没有卡住且夹紧状态正确。
5. 再测试相反方向的换头，最后才测试连续换头和热端温度等待。

不要为了“先看看能不能动”而在冷态强行执行会挤出的补偿动作。完整顺序见 [首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)。

## 常见故障与恢复

### 启动时报 section 缺失

若日志提示找不到 [extruderN]，检查 tool_count 和 section 名称是否一一对应。不要把工具数量临时改小来掩盖漏配的热端；补齐配置后再重启。

### 启动时报命令冲突

按日志列出的名称搜索所有配置：

~~~bash
rg -n '^\[gcode_macro (T[0-9]+|UNTOOL|CHANGE_TOOL|QUERY_TOOL_STATUS|SET_TOOL_SPOOL_ID)\]' "$HOME/printer_data/config"
~~~

删除或改名旧宏，并确认 include 没有重复加载同一文件。

### 需要取消这次核心接入

先从 printer.cfg 移除本次新增的 [include multitool/*.cfg]，或暂时把该行注释；保留备份的 multitool 目录和 myvariables.cfg。重启确认基础 Klipper 恢复后，再按 [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall) 清理软链接。不要直接删除仍被 Klipper include 的文件。

## 下一步

- [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)
- [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)
- [首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)
- [自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks)
- [温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)
