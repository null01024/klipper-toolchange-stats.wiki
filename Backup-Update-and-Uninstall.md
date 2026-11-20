# 备份、更新与卸载

安装前请记录备份位置。`configure` 重装只补缺失配置；卸载脚本会删除整个 `config/multitool/`，其中也可能有自建文件。

相关页面：

- [QuickStart](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)
- [Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend)
- [恢复与状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair)

## 安装前备份

以下命令只备份明确的文件和目录。请按你的实际 CONFIG_PATH 调整路径，并确认备份目录位于可靠的位置：

~~~bash
backup_dir=~/ktc-backup-$(date +%Y%m%d-%H%M%S)
mkdir -p "$backup_dir"
cp -a ~/printer_data/config/printer.cfg "$backup_dir/"
cp -a ~/printer_data/config/moonraker.conf "$backup_dir/"
cp -a ~/printer_data/config/multitool "$backup_dir/" 2>/dev/null || true
cp -a ~/printer_data/config/myvariables.cfg "$backup_dir/" 2>/dev/null || true
cp -a ~/mainsail/config.json "$backup_dir/" 2>/dev/null || true
~~~

同时记录当前安装仓库的分支和本地改动：

~~~bash
git -C ~/klipper-toolchange-stats status --short --branch
git -C ~/klipper-toolchange-stats log -1 --oneline
~~~

不要只备份 Git 仓库。工具偏移、当前工具和 Spoolman 映射保存在 save_variables 文件中，通常是 myvariables.cfg，不一定属于仓库。

## install.sh 的前置条件

install.sh 必须由普通用户运行，不能以 root 运行。默认路径是：

| 变量 | 默认路径 |
| --- | --- |
| KLIPPER_PATH | ~/klipper |
| MOONRAKER_PATH | ~/moonraker |
| INSTALL_PATH | ~/klipper-toolchange-stats |
| CONFIG_PATH | ~/printer_data/config |

脚本会检查 git、sudo、systemctl、Klipper 服务和 Klipper 源码目录。路径不同则显式覆盖，例如：

~~~bash
KLIPPER_PATH=~/src/klipper MOONRAKER_PATH=~/src/moonraker CONFIG_PATH=~/printer_data/config bash install.sh
~~~

如果 INSTALL_PATH 已经存在，它必须是 Git 仓库、当前分支不能是 detached HEAD、工作区必须干净。脚本会 fetch 当前分支并执行 fast-forward-only merge；它不会替你 merge/rebase 本地分支，也不会覆盖未提交改动。

## 两种安装模式

### plugins 模式

~~~bash
INSTALL_MODE=plugins bash ~/klipper-toolchange-stats/install.sh
~~~

该模式会：

- 克隆或更新插件仓库；
- 把仓库中的 Klipper extras 创建为软链接；
- 如果找到 Moonraker components 目录，创建 lane_data 组件软链接；
- 按选择从配套 Mainsail 的 GitHub Release 更新已有的 `~/mainsail`；
- 清理指向本仓库、但源文件已经删除的孤儿软链接。

该模式不会读取 PCB 或换头 Profile，也不会修改 config/multitool、printer.cfg 或 moonraker.conf，或自动安装对刀 Python 插件。前端选择默认为不处理；要更新 Mainsail，应交互运行脚本并在前端选项中选择 Mainsail，详见 [Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend)。

### configure 模式

~~~bash
INSTALL_MODE=configure bash ~/klipper-toolchange-stats/install.sh
~~~

向导会询问扩展板、对刀、换头、工具数量、适用的硬件及风扇模式，随后询问 RGB 和配套前端。仓库同步后先校验板型与换头 Profile。

完成向导后，脚本会：

1. 链接插件；如果 Moonraker 组件已链接且找到配置文件，补上缺失的 `[multitool_lane_data]` 段。
2. 在现有 `config/multitool/` 中按文件补齐本次选择的配置。选择 RGB 才会补装缺失的 `multitool_rgb_effects.cfg`。已有空文件、自定义灯效和其他用户文件都保留。
3. 对新文件写入本次选择的工具数量、对刀参数和换头钩子，检查 `printer.cfg` 中的 `[include multitool/*.cfg]`，再重启 Klipper。
4. 修改了 Moonraker 配置，或启用 RGB 且组件已链接时，检测到服务后尝试重启 Moonraker。按前端选择完成可选更新，并列出新增及跳过的配置文件。

重选工具数量或换头方案时，已有文件中的参数需自行调整。选过 RGB 的机器再次选“跳过”会继续使用原来的灯柱配置。[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)

INSTALL_MODE 只跳过“选择安装模式”这一步；configure 的硬件和方案问题仍可能需要交互输入。不要把它直接当成无人值守升级命令。Profile 文件接口见 [Profile 配置格式](https://github.com/null01024/klipper-toolchange-stats/wiki/Profile-Format)。

## 手动更新流程

推荐在打印任务结束、工具已安全停靠后更新：

~~~bash
cd ~/klipper-toolchange-stats
git status --short --branch
git fetch origin
git branch --show-current
~~~

确认工作区干净且当前分支就是想要的分支后，再运行 install.sh。脚本会使用当前分支做 fast-forward-only 更新。若分支已经分叉，先制作备份并手动决定 merge/rebase；不要用强制重置掩盖本地配置或源码改动。

更新后检查：

~~~bash
sudo systemctl status klipper --no-pager
sudo systemctl status moonraker --no-pager
~~~

检查安装输出中的新增文件，填好其中的 `TODO_`，核对 `printer.cfg` 的 include，再重新加载 Klipper。在 Mainsail 控制台执行 `QUERY_TOOL_STATUS` 检查工具状态。

## 卸载前必须确认

uninstall.sh 没有 dry-run 模式。执行前：

1. 停止打印并让当前工具进入你确认过的安全状态；
2. 备份 printer.cfg、moonraker.conf、config/multitool 和 myvariables.cfg；
3. 确认 CONFIG_PATH 指向正确的打印机；
4. 检查 Klipper extras 中的 tools_calibrate.py 和 tool_eddy_calibration.py 是否还被其他功能使用；
5. 如果只想停用而不删除配置，先不要运行卸载脚本，直接移除 include 并按 [恢复与状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair) 操作。

## uninstall.sh 的实际行为

普通卸载：

~~~bash
bash ~/klipper-toolchange-stats/uninstall.sh
~~~

脚本会按以下顺序处理：

- 删除 Klipper extras 中解析目标位于 INSTALL_PATH/klipper/extras 下的本仓库软链接；
- 删除 Klipper extras 中名字恰为 tools_calibrate.py 或 tool_eddy_calibration.py 的文件/软链接；
- 删除 Moonraker components 中解析目标位于 INSTALL_PATH/moonraker/components 下的本仓库软链接；
- 从发现的 moonraker.conf 中删除整个 [multitool_lane_data] 配置段；
- 从 CONFIG_PATH/printer.cfg 删除内容完全等于 [include multitool/*.cfg] 的行；
- 删除 CONFIG_PATH/multitool 整个目录；
- 重启 Klipper；只有 moonraker.conf 确实被修改且检测到服务时才重启 Moonraker。

脚本默认查找 moonraker.conf 的顺序是 MOONRAKER_CONF（若指定且存在）、CONFIG_PATH/moonraker.conf、~/printer_data/config/moonraker.conf、~/moonraker.conf。路径不标准时先设置：

~~~bash
MOONRAKER_CONF=~/printer_data/config/moonraker.conf CONFIG_PATH=~/printer_data/config bash ~/klipper-toolchange-stats/uninstall.sh
~~~

### 特别危险的卸载细节

config/multitool 会被整体递归删除，其中可能包含你自己加入的宏和配置。脚本不会逐文件确认归属。

tools_calibrate.py 和 tool_eddy_calibration.py 的清理按固定文件名执行，不会验证文件是否由本仓库安装。如果你还需要其他项目提供的同名插件，必须在卸载前备份并准备恢复。

## 卸载不会做什么

uninstall.sh 不会：

- 删除 INSTALL_PATH 本身；
- 删除 ~/mainsail 或恢复 Mainsail 原版构建产物；
- 删除 Mainsail 的配置或前端 update_manager 段；
- 删除 Moonraker 中 [update_manager klipper-toolchange-stats] 或其他 update_manager 段；
- 删除 [spoolman]；
- 删除 myvariables.cfg；
- 清理 printer.cfg 中除固定 include 行之外的内容；
- 删除你保存在配置目录外的手工备份。

因此，“后端卸载完成”不等于所有仓库文件、前端文件和历史状态都被删除。不要把卸载脚本当作系统级清理命令。

## 跳过服务重启

在没有 systemd，或希望先检查文件再手动重启时：

~~~bash
SKIP_SERVICE_RESTART=1 bash ~/klipper-toolchange-stats/uninstall.sh
~~~

这仍然会修改和删除文件，只是跳过 sudo/systemctl 检查以及 Klipper/Moonraker 重启。完成后必须手动停止/启动相关服务，并确认配置加载成功。

## 验证和恢复

卸载后检查 Klipper extras 和 Moonraker components 中不再有指向旧仓库的软链接，检查 printer.cfg 不再包含固定 include，检查 moonraker.conf 不再有 [multitool_lane_data]。不要在插件配置已经删除后继续发送 T0、T1 或 UNTOOL。

若要恢复，先停止 Klipper，使用备份恢复 config/multitool、printer.cfg、moonraker.conf 和 myvariables.cfg，再重新运行安装流程。恢复目录时使用明确的备份路径，不要对整个 printer_data 或家目录执行递归删除/覆盖。

## 排错

### 更新因本地改动中止

这是脚本的保护行为。查看 git status，先把改动复制到备份目录，再由你决定提交、stash 或手动合并。不要直接删除工作区。

### configure 后 Klipper 无法启动

按日志定位第一个错误，对照安装输出区分新增和已有文件。需要回退时，使用“安装前备份”步骤创建并确认过的 `$backup_dir`。先停止 Klipper，把本次新增且需要撤回的文件移出加载范围，再从手工备份恢复相应配置。保留当前文件副本，并检查 include 后再启动 Klipper。[恢复与状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair)

### 卸载后 Moonraker 仍报告组件

确认脚本处理的是实际使用的 moonraker.conf 和 Moonraker components 路径。检查 MOONRAKER_CONF、MOONRAKER_PATH，手动重启 Moonraker 后再查看日志。不要删除整个 Moonraker components 目录。

### 卸载后前端仍显示工具

这是预期现象：脚本不会删除或回滚 Mainsail 构建产物。前端缓存和静态文件可以继续显示旧界面，但后端命令已经不存在；恢复或切换前端时按 [Mainsail 前端](https://github.com/null01024/klipper-toolchange-stats/wiki/Mainsail-Frontend) 操作。
