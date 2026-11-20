# 前置条件与安全须知

本文是安装前的检查清单。第一次配置请按 [Quick Start](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start) 的顺序进行；不要把本插件当成普通的单热端宏直接套用。它会调用真实的 XY/Z 运动、加热和挤出动作，机械路径、温度保护和工具状态必须先在机器上验证。

## 适用范围

本插件用于 Klipper 的多热端或多工具头机器。它管理工具编号、换头状态、用户提供的放回/抓取动作，并可选地接入夹紧检测、耗材检测、偏移、统计、Spoolman 和 OrcaSlicer lane data。

它不负责替你设计停靠坞、校准步进机、修复错误的热敏器件配置，也不保证任意机器的换头路径安全。插件提供的是换头流程和状态管理；机械动作仍由你在两个 G-code 钩子中实现。参见 [选择硬件模式](https://github.com/null01024/klipper-toolchange-stats/wiki/Choose-Your-Hardware-Mode) 和 [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)。

## 软件前置条件

### Klipper 和 Moonraker

- Klipper 已安装，且机器已经可以正常启动、归位、移动和控制温度。
- `printer.cfg` 中已经有可工作的工具热端 section。工具 `T0` 对应 `[extruder]`，`T1` 对应 `[extruder1]`，后续依次类推；详见 [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders) 。
- 核心插件需要 Klipper 的 `[save_variables]` 来保存当前工具。若启用 OrcaSlicer lane data，需要 Moonraker；Spoolman 也需要单独在 Moonraker 中配置。
- 自动安装脚本会检查 `klipper.service`、`systemctl`、`sudo`、`git` 和 Klipper 源码目录。默认目录是：

  ```text
  Klipper 源码：~/klipper
  Moonraker 源码：~/moonraker
  Klipper 配置：~/printer_data/config
  插件仓库：~/klipper-toolchange-stats
  ```

  如果你的目录不同，安装时用 `KLIPPER_PATH`、`MOONRAKER_PATH`、`CONFIG_PATH` 或 `INSTALL_PATH` 覆盖。目录覆盖示例见 [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)。

### 运行用户和网络

- 安装脚本必须由普通用户运行，不能使用 `root`。脚本需要时通过 `sudo` 重启服务和写入目标目录。
- 运行用户需要能够写入插件安装目录、Klipper `klippy/extras` 目录，以及在 `configure` 模式下写入配置目录。
- 自动克隆或更新需要能够访问 GitHub，并安装 `git`。远程安装命令还需要 `curl` 或 `wget`；网络受限时可以为脚本设置 `GH_PROXY`。
- 不要用一个带有自己修改的脏工作区运行自动更新。脚本检测到插件仓库有未提交改动时会中止，以避免覆盖本地修改。

### 硬件和配置

在开始安装前，确认以下内容已经单独工作：

- 每个工具的热敏输入能够正确读温度，温度上下限和加热功率已按实际硬件设置。
- 每个工具的加热棒、热端散热风扇和停靠坞风扇接线正确。不要用尚未核实的引脚启动多热端配置。
- 机械停靠坞能重复地放回和抓取工具，且不会碰撞门架、床面、限位开关或传感器。
- 共享挤出机或独立挤出机的实际结构已经确认。错误选择会导致挤出运动队列被同步到错误的步进机；见 [共享与独立挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)。
- 所有工具的 `rotation_distance`、挤出方向、`min_extrude_temp` 和压力提前设置已经有可靠的基础值。插件不会替你完成挤出机标定。

## 安全警告

### 先备份，再运行安装器

安装前至少备份主配置、Moonraker 配置和当前插件配置目录。下面的路径是默认路径；请把占位符替换成你的实际路径，文件不存在时不要盲目执行对应命令。

```bash
CONFIG_PATH="$HOME/printer_data/config"
BACKUP_DIR="$HOME/klipper-toolchange-stats-backup-YYYYMMDD"
mkdir -p "$BACKUP_DIR"
cp -a "$CONFIG_PATH/printer.cfg" "$BACKUP_DIR/"
cp -a "$CONFIG_PATH/moonraker.conf" "$BACKUP_DIR/"
cp -a "$CONFIG_PATH/multitool" "$BACKUP_DIR/"
```

将 `YYYYMMDD` 换成实际日期，确认备份可读并记下 `BACKUP_DIR`。配置向导只补缺失文件。若要回退，请使用这里手工创建的备份。

### 不要在未验证钩子前执行换头

默认 `multitool_config.cfg` 中的 `multitool_release_tool` 和 `multitool_pickup_tool` 会主动报错。必须先把它们替换为本机真实动作，并逐段低速验证。钩子有以下约束：

- 宏名必须精确为 `multitool_release_tool` 和 `multitool_pickup_tool`。
- 接收 `TOOL=<整数>`；工具编号范围是 `0` 到 `tool_count - 1`。
- 钩子开始和结束时使用正确的绝对/相对坐标模式，动作结束执行 `M400`。
- 钩子内部不能调用 `T0`、`T1`、`CHANGE_TOOL` 或 `UNTOOL`，否则会触发换头重入保护。
- 在喷嘴、工具或停靠坞附近第一次测试时，手放在急停或断电开关附近，使用低速、空载和冷态测试。确认路径后再进行加热和挤出测试。

插件主流程会在换头前抬升 Z、保存 G-code 状态、临时调整加速度，完成后恢复状态；如果钩子中的运动路径或坐标错误，这些保护不能阻止机械碰撞。

### 热端和挤出安全

- 先确认每个热敏器件的温度变化方向和对应工具，不要只根据线缆颜色判断。
- `min_extrude_temp` 会阻止补偿挤出和回抽动作在冷态执行。不要为了绕过错误而随意把它改成 `0`。
- 任何涉及 `M104`、`M109`、补偿挤出或断料续打的测试，都应确认目标热端和耗材路径。目标温度低于 50°C 时，插件的 `M109` 覆写会设温但跳过等待；这不等同于热端已经安全冷却。
- 关闭或修改夹紧检测、耗材检测前，要先建立手动检查流程。传感器误报可能导致工具松脱、干挤出或错误续打。

### 不要公开私有机器信息

Wiki 示例只能使用占位符，例如 `TODO_CANBUS_UUID`、`TODO_T0_HEATER_PIN`、`TODO_DOCK_X`。不要把真实 CAN UUID、MCU 引脚、停靠坐标、网络地址或机器配置原样粘贴到公共文档、Issue 或截图中。

## 安装前预检

在插件仓库目录之外执行以下只读检查。`id -u` 必须不是 `0`；最后一项如果不是默认路径，请在安装命令中覆盖路径。

```bash
test "$(id -u)" -ne 0
command -v git
command -v sudo
command -v systemctl
test -d "$HOME/klipper/klippy/extras"
test -d "$HOME/printer_data/config"
sudo systemctl status klipper --no-pager
```

检查当前 Klipper 配置是否已经有冲突的工具宏：

```bash
rg -n '^\[gcode_macro (T[0-9]+|UNTOOL|CHANGE_TOOL|QUERY_TOOL_STATUS|SET_TOOL_SPOOL_ID)\]' \
  "$HOME/printer_data/config"
```

输出不一定代表错误，但这些宏与插件命令重名时必须删除或改名。插件在 Klipper 连接阶段会直接拒绝启动并列出冲突名称。

## 失败时先停在哪里

- 安装脚本在预检阶段失败：先修复普通用户、权限、服务名或目录路径，不要用 `sudo bash install.sh` 绕过检查。
- Klipper 重启失败：先查看 `sudo systemctl status klipper --no-pager` 和 `journalctl -u klipper -n 100 --no-pager`，不要反复重启加热设备。
- 配置模式结束后 Klipper 无法加载配置：按日志检查新增文件中的占位项。若需回退，先停止 Klipper，保留当前副本，再从自己的安装前备份恢复对应文件并核对 include。[备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)
- 机器已经发生异常运动：立即急停/断电，记录最后执行的命令和位置，先做机械检查，再恢复配置。不要通过降低保护阈值来“试一次”。

## 下一步

- [选择硬件模式](https://github.com/null01024/klipper-toolchange-stats/wiki/Choose-Your-Hardware-Mode)：决定自定义/CxChanger、共享/独立挤出和扩展板分支。
- [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)：执行安装脚本并了解两种安装模式。
- [已安装文件与目录结构](https://github.com/null01024/klipper-toolchange-stats/wiki/Installed-Files-and-Directory-Layout)：核对软链接和生成文件。
- [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)：从最少配置开始接入插件。
- [故障排查：启动](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup)：处理配置解析和命令冲突。
