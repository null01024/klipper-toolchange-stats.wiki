# 安装

本文说明如何从零安装或更新插件。第一次使用建议先读 [前置条件与安全须知](https://github.com/null01024/klipper-toolchange-stats/wiki/Prerequisites-and-Safety)，再根据 [选择硬件模式](https://github.com/null01024/klipper-toolchange-stats/wiki/Choose-Your-Hardware-Mode) 决定安装器选项。

安装器有两种模式：

- **plugins**：只安装或更新 Klipper 插件软链接、可选 Moonraker 组件和可选 Mainsail 产物，不修改 printer.cfg、moonraker.conf 或 multitool 配置目录。
- **configure**：安装插件并补齐 `multitool/` 中缺失的热端、换头、校准及可选 RGB 配置，检查 `printer.cfg` 中的 `[include multitool/*.cfg]`。现有配置和自建文件原样保留。

## 安装前备份

默认配置目录为 ~/printer_data/config。先确认路径，然后备份存在的文件和目录：

~~~bash
CONFIG_PATH="$HOME/printer_data/config"
BACKUP_DIR="$HOME/klipper-toolchange-stats-backup-YYYYMMDD"
mkdir -p "$BACKUP_DIR"
cp -a "$CONFIG_PATH/printer.cfg" "$BACKUP_DIR/"
cp -a "$CONFIG_PATH/moonraker.conf" "$BACKUP_DIR/"
cp -a "$CONFIG_PATH/multitool" "$BACKUP_DIR/"
~~~

将 `YYYYMMDD` 换成本次备份的日期，记录 `BACKUP_DIR` 的实际位置，缺少的源文件可跳过。后文的恢复步骤使用这份手工备份。

确认脚本前置条件：

~~~bash
test "$(id -u)" -ne 0
command -v git
command -v sudo
command -v systemctl
test -d "$HOME/klipper/klippy/extras"
test -d "$HOME/printer_data/config"
sudo systemctl status klipper --no-pager
~~~

脚本明确拒绝 root 用户，并要求发现名为 klipper.service 的 systemd 服务。如果你的 Klipper 服务名称不同，先不要绕过检查；应手动安装插件并按自己的服务管理方式重启，或调整服务命名。

## 方法 A：远程运行安装器

先下载并检查脚本，再执行。检查 URL 的分支是公开仓库当前默认的 main：

~~~bash
curl -fsSL https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/install.sh -o /tmp/klipper-toolchange-stats-install.sh
less /tmp/klipper-toolchange-stats-install.sh
bash /tmp/klipper-toolchange-stats-install.sh
~~~

如果只有 wget：

~~~bash
wget -O /tmp/klipper-toolchange-stats-install.sh https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/install.sh
less /tmp/klipper-toolchange-stats-install.sh
bash /tmp/klipper-toolchange-stats-install.sh
~~~

网络受限时，可给下载和脚本分别设置 GH_PROXY。代理地址是环境相关的示例，必须替换成你信任且可用的代理：

~~~bash
GH_PROXY=https://YOUR_TRUSTED_PROXY/ curl -fsSL https://YOUR_TRUSTED_PROXY/https://raw.githubusercontent.com/null01024/klipper-toolchange-stats/main/install.sh -o /tmp/klipper-toolchange-stats-install.sh
GH_PROXY=https://YOUR_TRUSTED_PROXY/ bash /tmp/klipper-toolchange-stats-install.sh
~~~

不要把不明来源的代理地址或未经检查的远程脚本直接通过管道交给 shell。

## 方法 B：先克隆，再本地运行

这种方式方便查看版本、重复安装和核对修改：

~~~bash
git clone https://github.com/null01024/klipper-toolchange-stats.git "$HOME/klipper-toolchange-stats"
bash "$HOME/klipper-toolchange-stats/install.sh"
~~~

如果仓库目录已经存在，安装器会：

1. 要求该目录是 Git 仓库，并且当前处于普通分支而不是 detached HEAD。
2. 要求工作区没有未提交修改。
3. 获取当前分支对应的远端分支并执行 fast-forward 更新。

工作区有自己的修改时，先使用 Git 的提交或 stash 管理它们；不要让安装器替你删除。若目录不是 Git 仓库，换一个 INSTALL_PATH 或手动检查后再运行。

路径不在默认位置时：

~~~bash
KLIPPER_PATH=/替换为真实/klipper MOONRAKER_PATH=/替换为真实/moonraker CONFIG_PATH=/替换为真实/config INSTALL_PATH=/替换为真实/klipper-toolchange-stats bash /替换为真实/klipper-toolchange-stats/install.sh
~~~

上例中的路径只是占位符，请按实际目录替换。INSTALL_PATH 应指向本仓库根目录，不要指向 klipper/extras 子目录。

## 选择安装模式

### 交互模式

直接运行脚本后，第一项会要求选择：

~~~text
1. 仅安装/更新插件及可选网页（不修改 Klipper/Moonraker 配置）
2. 自动完成换热端配置
~~~

选择 1 后不会生成 multihotend.cfg、change_tool.cfg 或校准配置，也不会注入 printer.cfg include。选择 2 后，脚本会继续询问：

1. PCB Profile（`1` 通用自定义多热端板、`2` ZXZ-CAN_12、`3` 小螃蟹换热端扩展板、`4` ZXZ-ERCF_8，默认 `1`）。
2. 无对刀、微动对刀或涡流对刀。
3. 换头方案（`0` 内置自定义且为默认；当前 `1` 为 CxChanger Profile）。
4. 热端数量。
5. 共享挤出机或独立挤出机（CxChanger 会固定为共享挤出机）。
6. dock_fan 共享或每工具一个（独立工具头模式固定为每工具一个）。
7. 是否启用热端 RGB（默认 `0`，选 `1` 补装缺失的灯柱模板）。[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)
8. 是否从配套 Mainsail 的 GitHub Release 更新已有前端。

安装器的 INSTALL_MODE 只跳过第一项模式选择；其余配置问题仍然会交互询问。例如 INSTALL_MODE=configure 不是完整的无人值守安装：

~~~bash
INSTALL_MODE=plugins bash "$HOME/klipper-toolchange-stats/install.sh"
INSTALL_MODE=configure bash "$HOME/klipper-toolchange-stats/install.sh"
~~~

`configure` 会在仓库同步完成后读取 `profiles/boards/*.conf` 和 `profiles/toolchange/*.conf`。所有 Profile 都会在插件链接、下载和用户配置修改前完成校验；即使坏文件没有被选中，安装也会立即停止。`plugins` 模式不读取 Profile。文件顺序、字段和校验规则见 [Profile 配置格式](https://github.com/null01024/klipper-toolchange-stats/wiki/Profile-Format)。

选择每工具独立停靠坞风扇时，通用板和小螃蟹换热端扩展板需逐个填写 `TODO_DOCK_FAN_Tn_PIN`。ZXZ-CAN_12 和 ZXZ-ERCF_8 分别使用板上固定的 `FAN0..FAN11` 和 `FAN0..FAN7`。四种板型选择共享风扇时都要填写 `TODO_DOCK_FAN_PIN`。

### plugins 模式会做什么

该模式会：

- 将仓库 klipper/extras/*.py 中的插件链接到 KLIPPER_PATH/klippy/extras/。
- 将可用的 moonraker/components/*.py 链接到 MOONRAKER_PATH/moonraker/components/；找不到 Moonraker 目录时跳过 lane data 组件。
- 清理指向本仓库、但源文件已经不存在的孤儿软链接。
- 按选择从配套 Mainsail 的 GitHub Release 更新已有前端。
- 重启 Klipper。plugins 模式不修改 moonraker.conf，也不会因为配置修改而重启 Moonraker。

手工配置热端可按[最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)接入。若使用灯柱，另行复制 RGB 模板、填写引脚并重新加载 Klipper。更新料盘颜色组件后，手动重启对应的 Moonraker 服务。[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)

### configure 模式会做什么

在 `CONFIG_PATH/multitool/` 下，安装器逐个检查本次选中的文件。默认复制 `multitool_config.cfg`、生成 `multihotend.cfg`，并按选择补上换头、对刀和 RGB 文件。工具数量、校准数量和钩子只写入本次新建的相应文件。重装前已经存在的文件（包括空文件）都会跳过，自建文件继续保留。安装输出列出“新增文件”和“已有文件，跳过”。

安装器检查 `printer.cfg` 中的 `[include multitool/*.cfg]`。成功链接 Moonraker 组件且找到其配置时，也会补上缺失的 `[multitool_lane_data]` 段。脚本重启 Klipper；修改了 Moonraker 配置，或本次启用 RGB 且组件已链接时，还会在检测到服务后尝试重启 Moonraker。

## 安装器完成后的必做工作

即使脚本提示完成，也不能立即执行换头：

1. 打开 CONFIG_PATH/multitool/multihotend.cfg，替换仍存在的 TODO_*，并确认 CAN UUID、传感器类型、风扇引脚、步进引脚和实际挤出机参数。ZXZ-CAN_12 在独立停靠坞风扇模式下会自动引用 FANn，但其他硬件参数仍需检查。
2. 打开 multitool_config.cfg，确认 tool_count、共享/独立挤出设置，以及两个钩子宏。
3. 自定义方案实现真实钩子；CxChanger 方案修改 change_tool.cfg 的停靠坞坐标和速度。
4. 检查 printer.cfg 顶部只出现一次 [include multitool/*.cfg]。
5. 检查是否仍有旧的 T0、T1、UNTOOL、CHANGE_TOOL 等宏定义。
6. 若新增了 `multitool_rgb_effects.cfg`，填好实际 RGB 引脚或灯带名称。保存配置，在空闲时执行 `RESTART`，从日志确认 Klipper 已成功加载。

生成的占位值不能启动。若安装器已经重启了 Klipper，先在前端或日志中确认服务状态，不要直接执行 T0。

## 手动只安装插件

不需要自动生成配置时，也可以使用仓库内的专用脚本：

~~~bash
INSTALL_PATH="$HOME/klipper-toolchange-stats" KLIPPER_PATH="$HOME/klipper" bash "$HOME/klipper-toolchange-stats/install_klipper_plugins.sh"
sudo systemctl restart klipper
~~~

该脚本只链接本仓库的 Klipper extras，并清理本仓库遗留的孤儿链接；它不复制配置、不注入 include、不安装对刀插件、不改 Moonraker，也不主动重启服务。

## 验证安装

### 文件和软链接

~~~bash
find "$HOME/klipper/klippy/extras" -maxdepth 1 -type l -lname "$HOME/klipper-toolchange-stats/klipper/extras/*" -print
readlink "$HOME/klipper/klippy/extras/multitool.py"
test -f "$HOME/printer_data/config/multitool/multitool_config.cfg"
~~~

readlink 应指向本仓库中的 klipper/extras/multitool.py。配置模式还应有 multihotend.cfg；使用 CxChanger 或对刀时分别检查 change_tool.cfg、calibration.cfg 或 calibration-eddy.cfg。

### Klipper 服务和命令

~~~bash
sudo systemctl status klipper --no-pager
QUERY_TOOL_STATUS
~~~

QUERY_TOOL_STATUS 能输出当前内存工具、myvariables.cfg 中的持久化工具、工具数量和同步设置。确认配置无误并已归位后，再按 [首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange) 做低速测试。

## 安装失败与恢复

### 预检失败

常见原因是 root 用户、缺少 git/sudo/systemctl、未找到 klipper.service、Klipper 路径错误、目录不可写，或仓库中的 Profile 格式无效。Profile 错误发生在配置激活前；按错误信息修复后重新运行：

~~~bash
KLIPPER_PATH=/替换为真实/klipper CONFIG_PATH=/替换为真实/config bash "$HOME/klipper-toolchange-stats/install.sh"
~~~

不要用 root 运行来绕过权限检查。

### Klipper 重启失败

~~~bash
sudo systemctl status klipper --no-pager
journalctl -u klipper -n 100 --no-pager
~~~

优先修复日志中的第一条配置错误。若错误指向 `TODO_RGB_PIN`，在新增的 `multitool_rgb_effects.cfg` 中填写实际接线后重新加载。只想撤回本次新装的灯柱时，可将该文件移出所有生效的 include，保留其他工具配置。

需要恢复整套配置时，先停止 Klipper，核对本页安装前备份的 `BACKUP_DIR`、备份内容和时间。保留当前配置的副本，再从该备份恢复当时已有的文件或目录。本次新增的文件另存到 include 范围外。若安装前没有 `multitool/`，可按备份复原本次改动的 `printer.cfg` 和 `moonraker.conf`。具体步骤见[备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)。

### 更新被中止

如果脚本报告插件仓库有未提交修改、分支分叉或 detached HEAD：

~~~bash
git -C "$HOME/klipper-toolchange-stats" status --short --branch
git -C "$HOME/klipper-toolchange-stats" branch --show-current
~~~

先保存或处理本地修改，再重新运行。不要删除仓库目录来“解决”问题，除非已经确认其中没有需要保留的内容。

## 相关页面

- [前置条件与安全须知](https://github.com/null01024/klipper-toolchange-stats/wiki/Prerequisites-and-Safety)
- [选择硬件模式](https://github.com/null01024/klipper-toolchange-stats/wiki/Choose-Your-Hardware-Mode)
- [已安装文件与目录结构](https://github.com/null01024/klipper-toolchange-stats/wiki/Installed-Files-and-Directory-Layout)
- [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)
- [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)
- [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)
- [故障排查：启动](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup)
