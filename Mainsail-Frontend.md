# Mainsail 前端

本页说明仓库内置的 Mainsail 构建产物如何与 Klipper 后端配合，以及 install.sh 实际怎样部署它。前端只负责显示状态和发出请求，真正的换头、耗材检查、偏移和统计逻辑仍由 Klipper 中的 klipper-toolchange-stats 执行。

相关页面：

- [QuickStart](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)
- [Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman)
- [OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)

## 组件边界

| 组件 | 作用 | 本仓库安装脚本的行为 |
| --- | --- | --- |
| Klipper 后端 | 注册 T0..Tn、UNTOOL、换头流程和状态对象 | 链接仓库中的 Klipper extras |
| Moonraker lane_data 组件 | 把工具/料盘信息写入 Moonraker 数据库 | 找到 Moonraker 源码目录时链接组件 |
| 仓库内置 Mainsail 构建产物 | 提供工具头、耗材和统计界面 | 可选地部署到已经存在的 ~/mainsail |

本页只覆盖仓库内置的 Mainsail 前端。没有 Mainsail 也不影响从 Klipper 控制台发送 G-code；没有 Klipper 后端时，网页不会提供可用的换头控制。

## 仓库内置构建产物

仓库的 mainsail/ 目录是随仓库提交的静态构建产物，不是 Mainsail 源码目录。install.sh 不通过包管理器下载 Mainsail，也不负责首次安装 Mainsail。

脚本的前端菜单只有两个选项：

1. 0：不安装/更新前端；
2. 1：使用当前插件仓库的 mainsail/ 更新已经存在的 ~/mainsail。

选择 1 前，脚本会检查：

- 源目录 INSTALL_PATH/mainsail 存在且可读；
- 源目录包含 index.html；
- 目标目录 ~/mainsail 已存在且包含 index.html；
- 源目录和目标目录不是同一个真实目录；
- 当前用户可以写入目标目录的父目录。

因此，第一次部署前应先按 Mainsail 自己的安装方式把原版 Mainsail 放到 ~/mainsail，再运行本仓库脚本更新为带插件界面的构建产物。

## 安装或更新

先备份 Mainsail 的配置文件和当前目录，然后运行：

~~~
cd ~/klipper-toolchange-stats
bash install.sh
~~~

交互时选择任一后端安装模式，再在前端选择中选择 Mainsail。只想处理插件软链接、不改 Klipper 配置时可选择 plugins 模式；需要生成多热端配置时选择 configure 模式，详见 [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)。

脚本的实际部署顺序是：

1. 从仓库克隆或更新 INSTALL_PATH；
2. 验证本地 mainsail/ 和目标 ~/mainsail；
3. 将构建产物复制到临时目录；
4. 如果目标目录已有 config.json，把它复制到临时目录中保留；
5. 将旧 ~/mainsail 移到临时备份目录；
6. 将临时目录改名为 ~/mainsail；
7. 成功后删除临时备份目录。

替换失败时脚本会尝试把旧目录移回原位置。成功更新后，config.json 会被保留，其他前端文件以仓库中的构建产物为准。自定义 Web 服务器配置、额外文件和不在 config.json 中的本地改动不属于插件保证范围，更新前应单独备份。

该前端选项不会修改 printer.cfg、moonraker.conf 或 multitool/ 配置。它也不会自动创建 Mainsail 的 Moonraker update_manager 条目。

## 前端能显示哪些数据

前端读取的是 Klipper/Moonraker 当前状态，显示内容取决于配置的后端模块：

- [multitool] 提供 current_tool、tool_count、tools、spool_ids 和换头过程状态；
- [multitool_filament] 提供 loaded 和 runout 状态；
- [multitool_clamp] 提供夹具状态；
- [multitool_stats] 提供换头统计；
- [multitool_offsets] 提供最近应用的偏移状态。

![Mainsail 前端预览](https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/img/web_preview.png)

网页只是状态展示和命令入口。工具坞坐标、夹紧传感器、耗材传感器和校准值仍必须在后端配置并在真实机器上验证。

## 哪些可以直接操作

| 面板内容 | 能否操作 | 说明 |
| --- | --- | --- |
| 工具编号按钮 | 可以 | 仅在确认打印机空闲时使用：点击非当前工具发送 `Tn`；再次点击当前绿色工具发送 `UNTOOL`。必须先归零并确认机械路径安全。 |
| 工具上方的料盘图形 | 可以 | 配置 Spoolman 后可打开已有料盘选择窗口；不能创建料盘或清除绑定。 |
| 耗材状态与续打组 | 只读 | 显示已装载、空、未知和组顺序；引脚与组成员仍在 Klipper 配置中修改。 |
| 断料与换头横幅 | 只读 | 只在流程进行期间显示路线、阶段和进度，结束后不会保留成历史记录。 |
| 夹具、统计和偏移 | 只读 | 用于快速查看后端状态，不能代替开关验证、偏移校准或持久化数据检查。 |
| Touch Z、lane data、状态修复 | 不在此面板操作 | 按各自 Wiki 页面完成，必要时使用控制台命令。 |

![耗材与夹具状态](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/filament-clamp-status.png)

![Spoolman 料盘选择窗口](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/spoolman-tool-selection.png)

两张图片均使用匿名演示数据。未配置 `[multitool_filament]` 时，工具会按有料绘制，不能据此判断传感器正常；偏移表默认按 `tN_offset_*` 显示并把 T0 标为校准基准，自适应运行基准或自定义 `save_prefix` 场景仍以后端和实际校准为准。

不要用按钮是否变灰来判断能否安全换头：正常打印时按钮通常会禁用，但暂停状态下仍可能可用。打印或暂停期间都不要手动点击工具按钮，除非正在执行经过验证的专用恢复流程。

## 手动检查前端是否接通

1. 打开“换头系统”面板，确认工具数量与 `tool_count` 一致。
2. 启用了耗材模块时逐个插拔耗材，确认对应工具在百分比或 `--`、`空` 和启动阶段的 `?` 之间正确变化。
3. 在已经归零且工具路径经过低速空载验证后，点击一个工具编号，确认完成后只有实际挂载工具的编号变绿。
4. 配置 Spoolman 后点击料盘图形，确认选择窗口能加载已有料盘。
5. 刷新浏览器并重新打开 Mainsail，确认状态仍能恢复，并核对当前连接的是正确打印机。

如果面板缺失、界面不刷新或状态与实物不一致，再使用 `QUERY_TOOL_STATUS`、`QUERY_FILAMENT_STATUS` 和对应故障排查页面区分前端缓存、后端配置与传感器问题。

## 排错

### install.sh 提示目标目录不存在

~/mainsail 必须先有原版 Mainsail 安装。检查运行脚本的用户、HOME 和 Web 服务器实际使用的路径是否一致。不要把仓库的 mainsail/ 目录直接改名覆盖目标目录，先完成原版安装和备份。

### install.sh 提示源目录缺少 index.html

仓库克隆不完整、分支内容不匹配或本地 INSTALL_PATH 被覆盖为错误目录都会导致该错误。检查：

~~~
ls -l ~/klipper-toolchange-stats/mainsail/index.html
git -C ~/klipper-toolchange-stats status --short --branch
~~~

确认分支和工作区后再更新；不要用强制重置覆盖尚未备份的本地改动。

### 更新后 Mainsail 设置丢失

脚本只保留更新前 ~/mainsail/config.json。若该文件原本不存在，脚本不会替用户创建自定义设置；其他本地文件也可能被新构建产物替换。恢复时使用更新前的备份，并确认其中的 Moonraker 地址。

### 页面能打开但工具状态为空

先在控制台执行 QUERY_TOOL_STATUS 并查看 Klipper 日志。如果命令本身不存在或 Klipper 启动失败，问题在后端安装/配置，不在前端。检查是否缺少 [include multitool/*.cfg]、[save_variables] 或 [multitool]，并按 [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders) 清理旧的 T0/T1 宏冲突。

### 页面显示旧版本

先确认 ~/mainsail 中的 index.html 已被替换，再使用浏览器强制刷新或清理该站点缓存。不要仅凭浏览器标题判断构建版本；后端状态和日志更可靠。

### lane_data 为空

确认 Moonraker 已启用 [multitool_lane_data]，然后执行 SYNC_ORCA_LANE_DATA。lane_data 是 Moonraker 数据库数据，不是 Mainsail 的本地缓存；按 [OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data) 查询 API 后再判断前端问题。

## 卸载边界

uninstall.sh 卸载的是后端软链接和配置，不会删除 ~/mainsail，也不会撤销 Mainsail 构建产物。需要恢复原版 Mainsail 时，应使用你在更新前制作的目录/config.json 备份，详见 [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)。

## 安全提示

Mainsail 中的工具切换按钮可能触发运动、加热和 UNTOOL。第一次测试前必须完成归零、工具坞碰撞检查和低速空载检查；界面状态卡片不能替代机械限位、夹紧检测或人工确认。
