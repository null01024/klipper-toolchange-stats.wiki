# 已安装文件与目录结构

安装器把“插件源码”“Klipper 软链接”“用户配置”和“持久化变量”分开放置。排查问题时先确认文件属于哪一层，再决定是更新仓库、检查软链接还是修改配置。

## 仓库目录

通过克隆或远程安装器得到的仓库默认位于 ~/klipper-toolchange-stats：

~~~text
~/klipper-toolchange-stats/
├── install.sh
├── install_klipper_plugins.sh
├── uninstall.sh
├── multitool_config.cfg
├── multitool_rgb_effects.cfg
├── calibration.cfg
├── profiles/
│   ├── FORMAT.txt
│   ├── boards/
│   │   ├── 00-generic.conf
│   │   ├── 20-zxz-can-12.conf
│   │   ├── 30-little-crab-hotend-expansion.conf
│   │   └── 40-zxz-ercf-8.conf
│   └── toolchange/
│       └── 10-cxchanger.conf
├── klipper/
│   └── extras/
│       ├── multitool.py
│       ├── multitool_clamp.py
│       ├── multitool_filament.py
│       ├── multitool_offsets.py
│       ├── multitool_rgb.py
│       ├── multitool_stats.py
│       ├── multitool_touch_z.py
│       └── lis2dw_hxy.py
└── moonraker/
    └── components/
        └── multitool_lane_data.py
~~~

仓库中的文件是更新来源，不建议直接修改 ~/klipper/klippy/extras 里的软链接目标。`profiles/` 中的文件负责生成 PCB 和换头方案菜单及配置，格式见 [Profile 配置格式](https://github.com/null01024/klipper-toolchange-stats/wiki/Profile-Format)。需要查看源码时直接打开仓库文件；需要更新时使用 [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation) 流程。

## Klipper extras 软链接

正常安装后，下面的目录中会出现指向仓库的软链接：

~~~text
~/klipper/klippy/extras/
├── multitool.py -> ~/klipper-toolchange-stats/klipper/extras/multitool.py
├── multitool_clamp.py -> ...
├── multitool_filament.py -> ...
├── multitool_rgb.py -> ...
├── multitool_offsets.py -> ...
├── multitool_stats.py -> ...
├── multitool_touch_z.py -> ...
└── lis2dw_hxy.py -> ...
~~~

主安装脚本和 install_klipper_plugins.sh 都会链接本仓库 klipper/extras/*.py，但会跳过以下文件：

- tools_calibrate.py
- tool_eddy_calibration.py
- closed_loop_motor*.py

选择微动或涡流对刀时，install.sh 会单独下载对应的第三方 Python 插件到 Klipper extras；这些文件不是本仓库的普通软链接。安装器还会清理“仍指向本仓库、但源文件已被删除”的孤儿软链接，不会主动删除其他来源的插件。

检查软链接目标：

~~~bash
readlink "$HOME/klipper/klippy/extras/multitool.py"
readlink "$HOME/klipper/klippy/extras/multitool_filament.py"
~~~

如果输出为空，目标可能是普通文件而不是软链接；如果路径指向旧仓库或其他目录，先停止服务并按 [故障排查：启动](https://github.com/null01024/klipper-toolchange-stats/wiki/Troubleshooting-Startup) 检查。

## Klipper 配置目录

configure 模式使用默认配置目录 $CONFIG_PATH=~/printer_data/config，最终布局通常是：

~~~text
~/printer_data/config/
├── printer.cfg
├── moonraker.conf
├── myvariables.cfg
└── multitool/
    ├── multitool_config.cfg
    ├── multihotend.cfg
    ├── multitool_rgb_effects.cfg    # 首次启用 RGB 时补装
    ├── change_tool.cfg             # 选择文件型换头方案时存在
    ├── calibration.cfg             # 选择微动对刀时存在
    └── calibration-eddy.cfg        # 选择涡流对刀时存在
~~~

实际文件由选择决定，不要因为缺少可选文件就手动复制全部模板。printer.cfg 中应有一行：

~~~ini
[include multitool/*.cfg]
~~~

安装器会在 printer.cfg 顶部插入这行（如果精确相同的行尚不存在）。手动安装或用户使用其他主配置文件时，需要自己把这一行加入最终会被 Klipper 加载的配置。

## 各文件职责

### multitool_config.cfg

基础配置包含：

- [save_variables]，默认把变量保存到 ~/printer_data/config/myvariables.cfg。
- [multitool] 主模块和工具数量、Z 抬升、加速度、活动挤出机同步等参数。
- multitool_release_tool / multitool_pickup_tool 两个用户钩子。
- M104 / M109 覆写宏及其内部 MULTITOOL_*_TEMPERATURE 调用。
- 可选的 [multitool_offsets] 和 [multitool_stats] section。

默认钩子是安全的报错实现，不能完成机械换头；必须按 [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration) 或具体方案页面修改。

### multihotend.cfg

这是 configure 模式按扩展板、热端数量和挤出硬件模式生成的文件，通常包括：

- [mcu multihotend] 和可选的 [board_pins multihotend]。
- 多热端风扇和扩展板温度传感器。
- 共享模式下的完整 [extruder] 与 heater-only [extruder1]、[extruder2] 等。
- 独立工具头模式下每个工具完整的 [extruderN] 和 TMC 驱动。

所有仍存在的 TODO_*、CAN UUID、传感器类型、风扇引脚和步进参数都必须由用户确认或替换。固定板卡 aliases 会直接写入；ZXZ-CAN_12 在每工具独立风扇模式下还会直接引用 `multihotend:FANn`。该文件不是通用的即插即用配置。

### change_tool.cfg

选择文件型换头方案时，安装器从对应 Profile 生成该文件。当前 CxChanger 使用 `profiles/toolchange/10-cxchanger.conf`；安装器按工具数量展开 dock 坐标变量，_multitool_cfg 宏集中保存速度、横移和避让距离，_release_tool 与 _pickup_tool 按 TOOL 查找变量并执行动作。坐标和速度必须实测，详见 [CxChanger 工作示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)。

### multitool_rgb_effects.cfg

在同一文件的 `[multitool_rgb]` 段填写接线与亮度，在 `[multitool_rgb effects]` 段调整状态灯效。新模板的引脚为 `TODO_RGB_PIN`。[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)

### 对刀配置

- calibration.cfg 是本仓库随附的 tools_calibrate 配置和宏；脚本同时下载 tools_calibrate.py。
- calibration-eddy.cfg 是涡流对刀第三方配置；脚本同时下载 tool_eddy_calibration.py。

这两个文件不应同时因为“想试试”而启用。选择一种对刀路径，并确认其上游插件与传感器配置后再加载。

### myvariables.cfg

这是 [save_variables] 的持久化文件，不是插件源码。主模块会保存 current_tool；如果使用 Spoolman 会保存 tool_0_spool_id 等工具料盘 ID；偏移、统计和自适应基准也可能写入这里。

不要把这个文件当成普通配置随意清空。删除或改写它会丢失当前工具、偏移、统计和料盘映射；恢复前应先备份，并用 [恢复与状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair) 的流程处理。

## Moonraker 文件

如果安装时能找到 $MOONRAKER_PATH/moonraker/components，安装器会链接：

~~~text
~/moonraker/moonraker/components/
└── multitool_lane_data.py ->
    ~/klipper-toolchange-stats/moonraker/components/multitool_lane_data.py
~~~

安装 configure 模式且能找到 moonraker.conf 时，脚本会追加：

~~~ini
[multitool_lane_data]
~~~

该组件向 Moonraker 的 `lane_data` 数据库发布工具通道状态，也为 RGB 灯柱查询绑定料盘的颜色。[OrcaSlicer lane data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data) · [Spoolman](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman)

## 重装时哪些文件会改变

`configure` 在原 `multitool/` 目录内补装缺失的文件。终端列出新增和跳过的文件，已有空文件和自建配置都会保留。需要回退时，以用户安装前保存的备份为准。[备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)

## 更新时的关系

更新仓库只改变源码；软链接会继续指向同一个仓库路径，因此下一次 Klipper 重启会加载新源码。更新脚本还会 fast-forward 当前分支，并清理本仓库的孤儿链接。

更新仓库后，已编辑的配置仍使用本机版本。需要新版模板中的选项时，打开仓库模板对照，手动加入目标配置。

## 结构验证清单

~~~bash
PLUGIN_ROOT="$HOME/klipper-toolchange-stats"
CONFIG_PATH="$HOME/printer_data/config"

test -f "$PLUGIN_ROOT/klipper/extras/multitool.py"
test -L "$HOME/klipper/klippy/extras/multitool.py"
test -f "$CONFIG_PATH/multitool/multitool_config.cfg"
rg -n '^\[include multitool/\*\.cfg\]$' "$CONFIG_PATH/printer.cfg"
~~~

启用了配置模式时再检查：

~~~bash
test -f "$CONFIG_PATH/multitool/multihotend.cfg"
rg -n '^\[multitool\]|^tool_count:' "$CONFIG_PATH/multitool/multitool_config.cfg"
~~~

## 相关页面

- [安装](https://github.com/null01024/klipper-toolchange-stats/wiki/Installation)
- [最小配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Minimal-Configuration)
- [工具编号与挤出机映射](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders)
- [备份、更新与卸载](https://github.com/null01024/klipper-toolchange-stats/wiki/Backup-Update-and-Uninstall)
- [配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)
- [状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)
