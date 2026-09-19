# CxChanger 完整示例

本页说明安装器如何把 `profiles/toolchange/10-cxchanger.conf` 生成的 `change_tool.cfg` 接到插件主流程。Profile 中只有起始值，不包含任何机器专用校准结果；所有坞位坐标、方向和速度都必须在你的机器上重新测量。

CxChanger 方案来源于 [CxChanger 项目](https://github.com/cx330-TXY/CxChanger)。插件仓库中的 Profile 正文只负责 Klipper 宏路径，不替你判断机构是否能安全运动。

安装器的 CxChanger 自动配置固定使用共享物理 E 步进模式。若你的 CxChanger 改造为每个工具独立 E 步进，不要选择该自动方案；使用自定义换头方案，并手工接入本页路径和[独立挤出配置](https://github.com/null01024/klipper-toolchange-stats/wiki/Shared-and-Independent-Extrusion)。

## 文件关系

安装脚本选择 CxChanger 后，会从 Profile 正文生成：

```text
~/printer_data/config/multitool/change_tool.cfg
```

安装器会先按 `tool_count` 展开每工具坐标变量，再写入三个宏：

- `_multitool_cfg`：保存速度、横移、避让和各工具坞位变量。
- `_release_tool`：按照 CxChanger 的顺序把当前工具放回坞。
- `_pickup_tool`：按照 CxChanger 的顺序从坞中抓取目标工具。

主插件仍然只调用 `multitool_release_tool` 和 `multitool_pickup_tool`。`multitool_config.cfg` 已经包含这两个公开宏；自动配置会把它们的默认报错内容改写成以下转发。手工接入时必须**替换现有两个 section 的内容**，不能在另一个 include 文件中新增同名 section：

```ini
[gcode_macro multitool_release_tool]
gcode:
    _release_tool TOOL={params.TOOL}

[gcode_macro multitool_pickup_tool]
gcode:
    _pickup_tool TOOL={params.TOOL}
```

`TOOL` 会始终传给 Profile 声明的私有宏；当前 CxChanger Profile 中的 `_release_tool` 和 `_pickup_tool` 自己在运动末尾执行 `M400`。如果你直接修改安装生成的配置文件，请保留且只保留一组这两个公开宏；不要把 `Tn` 或 `CHANGE_TOOL` 写入 `_release_tool`、`_pickup_tool` 或转发宏。

## 参数容器

模板的参数结构如下。尖括号仅表示待替换占位符，不能原样提交给 Klipper：

```ini
[gcode_macro _multitool_cfg]
variable_feed_safe:        <安全区域速度>
variable_feed_fast:        <进出坞常规速度>
variable_feed_slow:        <摆臂/磁吸低速>
variable_dock_shift_x:     <开合摆臂的 X 横移，方向按实测>
variable_dock_dodge_y:     <分离/结合的 Y 避让距离>
variable_dock_safe_y:      <坞前安全入口距离>
variable_t0_dock_x:        <T0 坞 X>
variable_t0_dock_y:        <T0 坞 Y>
variable_t1_dock_x:        <T1 坞 X>
variable_t1_dock_y:        <T1 坞 Y>
variable_t2_dock_x:        <T2 坞 X>
variable_t2_dock_y:        <T2 坞 Y>
variable_t3_dock_x:        <T3 坞 X>
variable_t3_dock_y:        <T3 坞 Y>
gcode:
```

仓库模板中的初始值是 `feed_safe=15000`、`feed_fast=1200`、`feed_slow=400`、`dock_shift_x=-3.5`、`dock_dodge_y=14`、`dock_safe_y=25`，以及各坞位为 `0`。这些是模板默认值，不是可直接用于你的机构的校准结果；第一次调试必须改成低速并实测。

安装器会为 `t0` 到 `t{tool_count-1}` 生成且只生成对应坐标变量。不要手工漏掉已配置工具的坐标，也不要把不存在的工具号写进 OrcaSlicer 或配置。

## 释放路径

`_release_tool` 从 `TOOL` 拼出变量前缀 `t0`、`t1` 等，再读取相应的 `dock_x` 和 `dock_y`。模板动作顺序是：

```mermaid
flowchart TD
    A[到达 dock_y + dock_safe_y] --> B[沿 Y 进入 dock_y]
    B --> C[X 横移 dock_shift_x，打开/错开摆臂]
    C --> D[Y 移到 dock_y + dock_dodge_y，磁吸分离]
    D --> E[X 回到 dock_x，闭合摆臂]
    E --> F[沿 Y 回到安全入口]
    F --> G[M400]
```

对应的模板命令语义为：

```text
G90
G0 X=<dock_x> Y=<dock_y + dock_safe_y> F=<feed_safe>
G0 X=<dock_x> Y=<dock_y> F=<feed_fast>
G0 X=<dock_x + dock_shift_x> Y=<dock_y> F=<feed_slow>
G0 X=<dock_x + dock_shift_x> Y=<dock_y + dock_dodge_y> F=<feed_slow>
G0 X=<dock_x> Y=<dock_y + dock_dodge_y> F=<feed_slow>
G0 X=<dock_x> Y=<dock_y + dock_safe_y> F=<feed_fast>
M400
```

## 抓取路径

`_pickup_tool` 使用目标工具的坞位变量，模板动作顺序是：

```mermaid
flowchart TD
    A[到达 dock_y + dock_safe_y] --> B[沿 Y 到 dock_y + dock_dodge_y]
    B --> C[X 横移 dock_shift_x，打开/错开摆臂]
    C --> D[Y 前进到 dock_y，磁吸结合]
    D --> E[X 回到 dock_x，闭合并锁定]
    E --> F[带工具退出到安全入口]
    F --> G[M400]
```

对应的模板命令语义为：

```text
G90
G0 X=<dock_x> Y=<dock_y + dock_safe_y> F=<feed_safe>
G0 X=<dock_x> Y=<dock_y + dock_dodge_y> F=<feed_fast>
G0 X=<dock_x + dock_shift_x> Y=<dock_y + dock_dodge_y> F=<feed_slow>
G0 X=<dock_x + dock_shift_x> Y=<dock_y> F=<feed_slow>
G0 X=<dock_x> Y=<dock_y> F=<feed_slow>
G0 X=<dock_x> Y=<dock_y + dock_safe_y> F=<feed_fast>
M400
```

模板使用绝对坐标，并在主流程已经抬 Z 的前提下动作。不要把这些路径改成相对坐标后忘记恢复 `G90`。

## 接入步骤

1. 备份 `~/printer_data/config/multitool/` 和 `myvariables.cfg`。
2. 确认 `change_tool.cfg` 已被 `printer.cfg` include；确认 `multitool_config.cfg` 中的两个公开钩子没有继续使用默认报错实现。
3. 为每一个工具填写实测坞位和安全入口参数，不要泄露或复制另一台机器的坐标。
4. 在空载状态把 `feed_safe`、`feed_fast`、`feed_slow` 调到很小，逐段确认方向。`dock_shift_x` 方向错误时会把摆臂推向错误一侧。
5. 确认急停可用，手动观察释放和抓取路径；每一段完成后使用 `M400`。
6. 先测试 `T0`，再测试 `T0 -> T1`，最后测试 `T1 -> UNTOOL`。不要一开始直接跑整段打印。
7. 确认机械与夹紧开关结果一致后，再恢复合适速度并开启补偿挤出。

## 验证与预期结果

```gcode
M400
QUERY_TOOL_STATUS
T0
M400
QUERY_TOOL_STATUS
T1
M400
QUERY_TOOL_STATUS
UNTOOL
M400
QUERY_TOOL_STATUS
```

预期结果：

- 初始无工具时，`T0` 只执行抓取路径；不会先调用释放路径。
- `T0 -> T1` 先完成 T0 释放，再完成 T1 抓取；每一步都有 `M400`。
- `UNTOOL` 完成后物理上无工具，`QUERY_TOOL_STATUS` 显示 `current_tool=-1`。
- 夹紧模块启用时，释放后检测为 `released`，抓取后检测为 `clamped`。

## 常见错误与安全恢复

| 现象 | 原因 | 恢复 |
| --- | --- | --- |
| `_release_tool` 或 `_pickup_tool` 未知命令 | `change_tool.cfg` 未 include 或路径不对 | 检查 include 和 Klipper 日志，修复后重启 |
| 主流程提示公开钩子未配置 | 公开宏仍是默认报错实现，或没有改成转发 | 将现有 `multitool_release_tool` / `multitool_pickup_tool` 内容替换为转发；不要新增重复 section |
| 进入坞时撞击 | 坐标、`dock_safe_y`、`dock_dodge_y` 或方向错误 | 急停；清除运动队列后逐段低速重新测量 |
| 摆臂向相反方向开合 | `dock_shift_x` 符号相反 | 断电/急停后改符号，低速验证；不要提高速度掩盖方向问题 |
| 抓取完成但夹紧检查失败 | 工具未完全锁定或检测引脚极性错误 | 先现场确认工具是否挂载，再检查 `pin` 的电平修饰符 |
| 换头后下一次运动位置异常 | 钩子省略 `G90`、没有 `M400` 或路径结束位置不稳定 | 恢复安全状态，明确坐标模式和末尾等待，重新空载测试 |

相关页面：[自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks)、[换头完整生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)、[首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)。
