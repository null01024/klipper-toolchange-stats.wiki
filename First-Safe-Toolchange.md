# 首次安全换头

本页用于第一次让真实机构执行换头。目标是验证坐标、方向、夹紧检测和状态记录，不是验证打印质量。第一次测试必须空载、低速，并且随时可以急停。

## 测试前置条件

- Klipper 已能正常启动，XYZ 已完成归位，限位和急停已验证。
- 所有工具的 `[extruder]`、`[extruder1]` 等 section 已按 [工具编号与挤出机](https://github.com/null01024/klipper-toolchange-stats/wiki/Tool-Numbering-and-Extruders) 配置。
- `[save_variables]` 已配置，两个公开换头钩子已实现；默认 `action_raise_error` 不能用于测试。
- 机械路径已经按 [自定义换头钩子](https://github.com/null01024/klipper-toolchange-stats/wiki/Custom-Toolchange-Hooks) 或 [CxChanger 完整示例](https://github.com/null01024/klipper-toolchange-stats/wiki/CxChanger-Worked-Example) 写好。
- 打印区、工具路径和停靠坞内没有模型、松动零件或手指；操作者站在能立即按急停的位置。
- 第一次可以把 `extrude_compensation_length` 暂时设为 `0`，把热端目标温度设为 `0`，避免在几何尚未确认时发生挤出。
- `untool_safe_z` 已按本机验证；它是无工具起步时的绝对 Z 目标，当前 Z 更高时可能向下移动。`z_hop` 是相对抬升，靠近 Z 上限时必须留有余量。

## 先确认记录状态

```gcode
QUERY_TOOL_STATUS
M400
```

如果显示的 `current_tool` 与机器上实际挂载工具不一致，不要直接执行 `Tn`。先按 [状态与持久化](https://github.com/null01024/klipper-toolchange-stats/wiki/State-and-Persistence) 对齐；必要时在确认机械安全后使用：

```gcode
SAVE_VARIABLE VARIABLE=current_tool VALUE=-1
RESTART
```

这条命令只修改记录，不会移动机构。只有在物理上确实无工具时才能这样做。

## 分阶段调试

### 1. 准备低速和观察点

CxChanger 用户先把 `_multitool_cfg` 的 `feed_safe`、`feed_fast`、`feed_slow` 暂时改为低值；自定义钩子用户把靠近坞位的 `F` 值降到低速。不要依赖“速度快一点更容易冲过卡点”。

准备好以下观察点：

- 钩子开始前的安全入口。
- 摆臂或磁吸开始接触的位置。
- 工具完全释放/锁定的位置。
- 退出坞后的安全位置。
- 夹紧检测的实际开关状态。

### 2. 测试首次抓取

确保 `QUERY_TOOL_STATUS` 显示无工具后，执行：

```gcode
M400
T0
M400
QUERY_TOOL_STATUS
```

观察顺序：主流程抬 Z，移动到 T0 坞位，抓取钩子低速运行，钩子等待完成，夹紧检测确认，最后记录 `current_tool=T0`。如果任何一步方向错误，立即急停，不要等待流程“自己结束”。

### 3. 测试工具间切换

```gcode
M400
T1
M400
QUERY_TOOL_STATUS
```

确认先释放 T0，再抓取 T1；不能出现两个工具都被带走或 T0 留在半锁定位置。完成后检查 active extruder、共享 E 运动队列和夹紧状态。

### 4. 测试卸载

```gcode
M400
UNTOOL
M400
QUERY_TOOL_STATUS
```

预期 `current_tool=-1`，物理上没有工具挂载。之后可以重复 `UNTOOL`；当目标状态已经相同，插件会提示无需机械换头。

## 安全观察规则

- 任何靠近坞位的动作都以低速、空载执行；不要在首次测试时同时加热、挤出和打印。
- 手不要伸入机构试图“扶正”工具；用急停后再处理卡滞。
- 每一段运动后执行或等待 `M400`，确认队列清空再判断机构状态。
- 钩子不能调用 `Tn`、`CHANGE_TOOL`、`UNTOOL`；否则主流程会拒绝重入。
- 夹紧开关只报告状态，不能替代机械观察。开关显示正确但工具仍有间隙时，仍应停机检查。

## 通过标准

以下条件全部满足，才进入温度、偏移和实际打印验证：

- `T0`、`T0 -> T1`、`T1 -> UNTOOL` 各完成一次，路径无碰撞。
- 释放后工具确实脱离，抓取后工具确实锁定。
- `QUERY_TOOL_STATUS` 的内存值、持久化值和物理状态一致。
- 钩子返回后没有遗留运动；`M400` 能正常完成。
- 换头前后的 G-code 状态、加速度和后续普通 XY 运动正常。
- 重新启动 Klipper 后，状态恢复没有把机械动作误认为已经完成。

## 验证、预期结果与常见错误

| 验证 | 预期结果 | 常见错误 |
| --- | --- | --- |
| `T0`（无工具起步） | 只抓取 T0，状态写入 T0 | 初始状态记录错误、坞位占用、工具编号映射错 |
| `T1`（T0 已挂载） | 先释放 T0，再抓取 T1 | `dock_shift_x` 方向错、入口距离不足、钩子递归 |
| `UNTOOL`（T1 已挂载） | 释放 T1，状态为 -1 | 夹紧开关极性错、释放后仍卡在坞位 |
| `QUERY_TOOL_STATUS` | 内存和磁盘值一致 | 没有 `[save_variables]`、权限/路径错误 |
| 重启后查询 | 加载正确 current_tool | 记录与物理状态不一致，不应直接继续打印 |

## 安全恢复

发现异常时的恢复顺序：急停/暂停，等待 `M400` 能否完成，确认工具物理位置，再查看日志和状态。不要用重复 `Tn` 试图“撞回正确位置”。

相关页面：[换头完整生命周期](https://github.com/null01024/klipper-toolchange-stats/wiki/Toolchange-Lifecycle)、[G-code 命令参考](https://github.com/null01024/klipper-toolchange-stats/wiki/Basic-G-Code-Usage)、[状态与持久化](https://github.com/null01024/klipper-toolchange-stats/wiki/State-and-Persistence)。
