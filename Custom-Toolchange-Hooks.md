# 自定义换头钩子

插件不猜测你的停靠坞、磁吸机构或锁扣几何。你必须提供两个 Klipper 宏，把抽象的“释放工具”和“抓取工具”变成实际运动：

```ini
[gcode_macro multitool_release_tool]
gcode:
    # 将 params.TOOL 指定的工具放回停靠坞

[gcode_macro multitool_pickup_tool]
gcode:
    # 从停靠坞抓取 params.TOOL 指定的工具
```

模板中的默认实现会使用 `action_raise_error` 报错，不能直接完成换头。宏名可以按配置写成小写；插件调用时使用同名的大写 G-code 命令。

## 钩子契约

主流程调用钩子时已经完成以下工作：

- 保存了名为 `_tc_change_tool` 的 G-code 状态。
- 将换头期间的加速度切换为 `accel_swap`。
- 使用绝对坐标模式，并在机械动作前抬升 `z_hop`；从无工具状态开始时还会处理 `untool_safe_z`。
- 如果启用了偏移模块，暂时清除 G-code 偏移。
- 如果启用了夹紧模块，已经执行入口状态检查。
- 将工具编号作为整数参数传入：`TOOL=0` 到 `TOOL=tool_count-1`。

钩子必须做到：

1. 使用 `TOOL` 选择正确的停靠坞或工具通道。
2. 所有靠近机械结构的位移先以低速验证，方向和终点都不能依赖隐含的相对坐标模式。
3. 动作结束执行 `M400`。
4. 只返回“动作已完成”的状态，不在钩子内部维护 `current_tool`。

钩子严禁：

- 调用 `T0`、`T1`、任意 `Tn`、`CHANGE_TOOL` 或 `UNTOOL`。
- 调用会间接执行这些命令的切换宏，形成递归。
- 使用 `_tc_change_tool` 这个名字再次 `SAVE_GCODE_STATE`，覆盖主流程的保存状态。
- 在未验证温度、工具仍在路径内时执行高速挤出或运动。

插件会把钩子抛出的错误传回主流程。清理逻辑会恢复 G-code 状态和原加速度，但不会自动反向机械动作。

## 推荐的编写结构

下面是结构示意，不是可直接复制的坐标。请把尖括号占位符替换成你通过空载实测得到的值，并先将进给速度降到很小：

```text
multitool_release_tool TOOL=<tool>:
    G90
    移动到 TOOL 对应停靠坞前方的安全入口（低速）
    进入停靠坞（低速）
    执行解锁、横移或磁吸分离动作（更低速）
    退出到安全入口
    M400

multitool_pickup_tool TOOL=<tool>:
    G90
    移动到 TOOL 对应停靠坞前方的安全入口（低速）
    进入抓取准备位置
    执行结合、横移或锁定动作（更低速）
    带着工具退出到安全入口
    M400
```

如果钩子需要按工具编号分支，使用 Klipper Jinja 的 `params.TOOL|int`，并为每个编号提供明确分支。未知编号应主动报错，而不是移动到默认坞位。

## `M400` 的位置

`M400` 应放在钩子所有运动命令之后。它让主流程在夹紧检测、写入 `current_tool` 或等温之前等待运动队列完成。不能只依赖最后一个 `G0` 的排队顺序，也不能在动作中途返回。

如果机构包含舵机、输出引脚或等待时间，仍需在机械最终位置后执行 `M400`；必要的 `G4` 延时应放在 `M400` 之后或按机构要求放在对应动作之后。

## 调试顺序

1. 备份 `printer.cfg` 和 `multitool/` 配置。
2. 移除打印任务、模型和松散工具，准备急停。
3. 暂时把所有路径速度设置为低速，确认每一个方向；不要一次验证整段高速路径。
4. 只测试释放钩子使用的路径，再只测试抓取钩子使用的路径。若需要手动执行，使用不触发主换头流程的内部宏，并在低速下执行。
5. 完成一轮 `T0`、`T0 -> T1`、`T1 -> UNTOOL`，每次动作后执行 `M400` 和 `QUERY_TOOL_STATUS`。
6. 确认夹紧开关（若启用）与物理状态一致，再开启温度和补偿挤出。

完整的空载流程见 [首次安全换头](https://github.com/null01024/klipper-toolchange-stats/wiki/First-Safe-Toolchange)。如果使用 CxChanger，不要重复实现路径，直接参考 [CxChanger 完整示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)。

## 验证与预期结果

```gcode
QUERY_TOOL_STATUS
T0
M400
QUERY_TOOL_STATUS
T1
M400
QUERY_TOOL_STATUS
UNTOOL
M400
```

预期结果：

- 每个钩子收到正确的 `TOOL` 参数，并只移动到相应工具的坞位。
- 钩子结束时机械件已经停止，夹紧检测与动作结果一致。
- 成功抓取后 `current_tool` 更新；释放后先短暂记录无工具，再在抓取成功后记录新工具。
- 主流程结束后加速度、坐标模式和偏移状态恢复到换头前的语义。

## 常见错误与安全恢复

| 现象 | 原因 | 恢复 |
| --- | --- | --- |
| `用户钩子 ... 未定义` | 宏未写入配置、include 顺序错误或命名拼写错误 | 确认宏名和 include，重启后再测试 |
| `当前正在换头中，禁止重入` | 钩子调用了 `Tn`、`CHANGE_TOOL` 或 `UNTOOL` | 立即停止动作，移除递归调用；不要通过改名绕过保护 |
| 只执行第一段运动就报错 | 钩子中仍保留模板的 `action_raise_error` | 删除默认报错并保留你自己的动作 |
| 释放成功但抓取失败 | 抓取路径、工具编号分支或入口位置不对 | 急停并现场确认工具实际位置；低速拆分验证抓取路径 |
| 夹紧检查总是失败 | 引脚电平修饰符或去抖时间不匹配 | 先单独验证开关原始状态，再改 `pin` 的 `!`、`^`、`~` |
| 下一个动作从错误坐标开始 | 钩子未使用 `G90`，或中途改变了坐标模式 | 每个钩子开头明确 `G90`，末尾 `M400`；重新检查坐标基准 |

相关页面：[换头完整生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)、[CxChanger 完整示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example)、[温度与挤出](https://github.com/null01024/klipper-toolchange-stats/wiki/Temperature-and-Extrusion)。
