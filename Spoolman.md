# Spoolman 集成

Spoolman 是独立的耗材库存服务。klipper-toolchange-stats 不保存完整的耗材名称、颜色和温度资料，只保存“工具通道对应哪个 Spoolman 料盘”的 ID，并在换头时请求 Moonraker 同步当前料盘。

相关页面：

- [QuickStart](https://github.com/null01024/klipper-toolchange-stats/wiki/Quick-Start)
- [配置参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Configuration-Reference)
- [OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)
- [状态参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Status-Reference)

## 依赖关系

要让工具到料盘的映射跨重启保存，并完成完整的 Spoolman 同步链路，需要以下组件：

1. 可访问的 Spoolman 服务，并且其中已有料盘记录；
2. Moonraker 的 [spoolman] 配置段；
3. Klipper 中的 [multitool] 和 [save_variables]；
4. 运行中的 Moonraker webhook。

Spoolman 不是换头核心的硬性依赖。没有 Spoolman 时，T0、T1、UNTOOL 等机械流程仍可使用；插件只会在尝试同步时记录警告。`[save_variables]` 则是主换头流程的必需依赖，同时也负责让料盘映射跨重启保留，不能因为不使用 Spoolman 而删除。

## 配置 Moonraker

先在 Spoolman 服务端完成安装、登录和料盘创建。Mainsail 只能从已有料盘中选择，不能代替 Spoolman 创建或删除库存记录。

在运行该打印机的 moonraker.conf 中加入或确认：

~~~ini
[spoolman]
server: http://<spoolman-host>:7912
sync_rate: 5
~~~

server 的地址和端口必须从运行 Moonraker 的主机可访问。sync_rate 使用你的 Moonraker/Spoolman 配置要求；它不是 klipper-toolchange-stats 的采样参数。

在 Klipper 配置中确认：

~~~ini
[save_variables]
filename: ~/printer_data/config/myvariables.cfg

[multitool]
tool_count: <工具数量>
sync_active_spool: True
~~~

修改后重启 Moonraker 和 Klipper。若使用 install.sh 的 configure 模式，脚本会在找到 Moonraker 配置时尝试加入 [multitool_lane_data]，但 [spoolman] 服务地址仍应由用户按实际环境配置。

## 把工具通道关联到料盘

![在换头面板中选择 Spoolman 料盘](https://raw.githubusercontent.com/wiki/null01024/klipper-toolchange-stats/images/spoolman-tool-selection.png)

> 图片使用匿名演示料盘。真实名称、材料、颜色和余量来自你的 Spoolman 服务。

推荐直接在 Mainsail 中操作：

1. 打开“换头系统”面板，在目标工具编号上方点击料盘图形。
2. 在“选择料盘”窗口中通过名称、材料、厂商或 ID 搜索。
3. 点击所需料盘所在的整行完成关联。
4. 回到工具面板，确认该工具的料盘颜色、余量百分比和悬停信息已经更新。
5. 在开始打印前完成所有工具的绑定，避免打印途中误改映射。

选择后，前端会为目标工具发送 `SET_TOOL_SPOOL_ID`，插件同时更新内存值和 `[save_variables]` 中的持久化值。插件使用的键名是：

~~~text
tool_0_spool_id
tool_1_spool_id
...
~~~

前端目前不能清除关联。需要清空某个工具时，在 Klipper 控制台执行：

~~~gcode
SET_TOOL_SPOOL_ID TOOL=1 SPOOL_ID=0
~~~

<details>
<summary>前端窗口无法使用时：从控制台关联</summary>

记录 Spoolman 中的数字 ID，再逐个设置：

~~~gcode
SET_TOOL_SPOOL_ID TOOL=0 SPOOL_ID=<T0对应的料盘ID>
SET_TOOL_SPOOL_ID TOOL=1 SPOOL_ID=<T1对应的料盘ID>
~~~

</details>

不要为了修改映射而直接编辑 `myvariables.cfg`。Klipper 运行时可能重新写入该文件；确实需要修复文件时按[恢复与状态修复](https://github.com/null01024/klipper-toolchange-stats/wiki/Recovery-and-State-Repair)操作。

## 在热端灯柱上显示料盘颜色

开启 `[multitool_rgb]` 后，Moonraker 的 `[multitool_lane_data]` 组件按每个工具的料盘 ID 向 Spoolman 取色。更新组件后重启 Moonraker。可读取 `multitool_rgb.binding.spool_ids` 核对各路绑定，修改料盘颜色后通常约一分钟刷新。接线和只读查询步骤见[热端 RGB 状态灯](https://github.com/null01024/klipper-toolchange-stats/wiki/RGB-Status-Lights)。

## 换头时发生什么

启用 sync_active_spool 后，切换到 Tn 或卸下当前工具时，插件会通过 Klipper webhook 调用 Moonraker 的 spoolman_set_active_spool：

- Tn 有有效映射：发送该工具的料盘 ID；
- Tn 没有关联料盘：发送空值，表示当前没有可同步的料盘；
- UNTOOL：发送空值；
- webhook 不可用或 Moonraker 没有 [spoolman]：输出一次警告，但不因此取消机械换头。

这一步同步的是 Spoolman 的“当前活跃料盘”状态，不会自动创建料盘，也不会根据耗材颜色猜测料盘 ID。工具与料盘的实际对应关系必须由用户设置。

## 数据流

~~~mermaid
flowchart LR
    A[Mainsail 选择料盘<br/>或 SET_TOOL_SPOOL_ID] --> B[Klipper multitool]
    B --> C[save_variables]
    B -->|spoolman_set_active_spool| D[Moonraker]
    D --> E[Spoolman 服务]
    B -->|lane_data 更新请求| D
    D --> F[Moonraker lane_data 数据库]
~~~

Spoolman 只负责料盘资料和活跃料盘；工具切换的运动、挤出机同步、温度等待和安全检查仍在 Klipper 后端执行。

## 验证清单

1. 在 Spoolman 网页确认已有料盘，并且料盘关联了 filament 资料。
2. 点击 T0 上方的料盘图形，从窗口中选择一个料盘。
3. 确认 T0 的颜色、余量和悬停信息与所选料盘一致。
4. 重启 Klipper 并刷新页面，确认关联仍然存在。
5. 在已经归零、夹紧和低速验证的前提下，用工具按钮切换一次工具，查看 Spoolman 的活跃料盘是否变化。
6. 若还要给 OrcaSlicer 提供颜色和温度，再按 [OrcaSlicer lane_data](https://github.com/null01024/klipper-toolchange-stats/wiki/OrcaSlicer-Lane-Data)完成同步；这不是 Mainsail 料盘选择窗口的功能。

## 排错

### QUERY_TOOL_STATUS 的 ID 是 0

0 代表未关联。先在前端重新选择料盘；窗口不可用时再执行 `SET_TOOL_SPOOL_ID`，并确认 `TOOL` 在 0 到 `tool_count-1` 范围内、`SPOOL_ID` 是数字。

### 切换工具但 Spoolman 活跃料盘不变

检查 sync_active_spool 是否为 True、Moonraker 是否在线、moonraker.conf 中的 [spoolman] server 是否可访问。查看 Moonraker 日志和 Klipper 控制台的“无法同步 Spoolman 当前料盘”警告。确认切换到的工具确实有关联 ID。

### Spoolman 有料盘，但 lane_data 没有颜色或温度

检查 [multitool_lane_data] 是否启用，并确认 Moonraker 同时能找到 spoolman 组件。lane_data 只从 Spoolman 返回对象中的 filament.material/type、color_hex/color、nozzle_temperature/nozzle_temp/extruder_temp 和 bed_temperature/bed_temp 读取这些字段；缺少字段时对应值会保持为空。

### Spoolman 服务暂时不可用

不要为了恢复打印而反复执行换头命令。先确认工具是否已经物理夹紧，再在前端暂停或停止任务。核心换头可能已经完成，只是活跃料盘同步失败；恢复后可重新执行 SYNC_ORCA_LANE_DATA，并再次检查 QUERY_TOOL_STATUS。

### 不想使用 Spoolman

将 sync_active_spool 设为 False，或不配置 [spoolman]。核心换头不依赖该服务；如启用了 lane_data，则没有 Spoolman 时只能得到工具编号和空的耗材元数据。

## 注意事项

- Spoolman 的料盘 ID 不是工具编号，T0 不等于 Spoolman ID 0。
- 不要把 Spoolman 服务地址写进 printer.cfg；它属于 Moonraker 配置。
- 多台打印机可以使用同一个 Spoolman 服务，但每台机器的工具到料盘映射仍分别保存在各自的 myvariables.cfg。
- 更换料盘后应在前端重新选择对应料盘，再开始下一次打印。
