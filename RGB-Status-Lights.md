# 热端 RGB 状态灯

每个热端可以用一根可寻址的 NeoPixel / WS2812 灯柱显示耗材颜色。接好灯带、填好数据引脚后，Klipper 自带的 NeoPixel 驱动就能常亮显示颜色。想用呼吸或闪烁区分升温、换头和断料，再安装 LED Effect。

## 启用并填写引脚

1. 运行安装向导，选择模式 `2` 自动配置。在停靠坞风扇选项之后，选择 `1` 启用热端 RGB（默认 `0` 跳过）。首次启用会补装 `multitool/multitool_rgb_effects.cfg`。重装保留已有文件，包括空文件；选择跳过也会保留已启用的灯。
2. 在 Mainsail 或 Fluidd 的配置文件中打开这个文件。上半部 `[multitool_rgb]` 管接线、亮度和冷却温度，下半部 `[multitool_rgb effects]` 管各状态的灯效。根据下文选择一种接法，编辑**已有的**接线段，将 `TODO_RGB_PIN` 换成实际引脚，或改用已有灯带名称。
3. 确认 `printer.cfg` 已加载该文件。向导使用 `[include multitool/*.cfg]`；若你单独管理 include，可以只添加 `[include multitool/multitool_rgb_effects.cfg]`。在打印机空闲时保存配置并执行 `RESTART`。

**只安装了插件的用户**可在 Mainsail 或 Fluidd 的配置目录打开或创建 `multitool/`，将发布版模板保存为 `multitool_rgb_effects.cfg`。默认完整路径是 `~/printer_data/config/multitool/multitool_rgb_effects.cfg`。若目标文件已经存在，打开原文件对照模板修改。需要动态灯效时，按上游说明安装 `klipper-led_effect` 并重启 Klipper，模块会根据灯效段创建动画。[公开版配置模板](https://github.com/null01024/klipper-toolchange-stats/blob/2813c47f17893dec5a241fa4d591cf2d8cd05b98/multitool_rgb_effects.cfg) · [LED Effect 安装说明](https://github.com/julianschill/klipper-led_effect#installation)

## 按接线选择一种配置

**一条灯带串联多个热端。** 例如 3 个热端、每柱 4 颗灯，数据从 T2 一端进入。下例从 DIN 端数，第 1～4 颗属于 T2，第 5～8 颗属于 T1，最后 4 颗属于 T0。若从 T0 一端进入，使用默认的正向顺序。

```ini
[multitool_rgb]
pins: multihotend:RGB
pixels_per_tool: 4
reverse: True
```

**每个热端各接一路数据引脚。** 例如 3 个热端分别接在 ZXZ-CAN_12 的三个输出上。按 T0、T1、T2 的顺序列出引脚。模块向每路发送 32 颗灯的数据；要让追逐动画与实际灯柱长度吻合，或每柱超过 32 颗，可用下一种接法设置实际长度。

```ini
[multitool_rgb]
pins: multihotend:RGB0, multihotend:RGB1, multihotend:RGB2
```

**引用已配置的灯带。** 假设 T0、T1 已分别配置为 `[neopixel dock_a]` 和 `[neopixel dock_b]`，保留原有的引脚、`chain_count` 和色序配置，在 RGB 接线段注释掉模板的 `pins`，直接填名称。若共用一路，只填一个名称，并确保灯珠总数能按热端数等分。同一灯带应只由一个模块控制。

```ini
[multitool_rgb]
leds: dock_a, dock_b
```

### 板上哪个引脚可填

下表适用于已加载对应 `multihotend` MCU 和板型别名的配置。选择板型会生成别名，RGB 模板仍保留 `TODO_RGB_PIN`，请按灯带 **DIN 的实际接线** 填写。

| 向导板型 | 在 `pins` 中可用的数据引脚 |
| --- | --- |
| 1 通用自定义多热端板 | 按自己的接线填写。主 MCU 可直接写引脚名，其他 MCU 用 `MCU名称:引脚名`。 |
| 2 ZXZ-CAN_12 | `multihotend:RGB0` 到 `multihotend:RGB3`，依次对应 PD8、PD9、PD10、PD11。 |
| 3 小螃蟹换热端扩展板 | `multihotend:RGB`，对应 PC12。 |
| 4 ZXZ-ERCF_8 | `multihotend:RGB`，对应 PD8。 |

### 接线段的全部配置项

| 参数 | 默认或模板值 | 何时使用 |
| --- | --- | --- |
| `pins` | 模板为 `TODO_RGB_PIN`，须替换 | 直接驱动数据引脚。填 1 路表示串联，独立接线须填与热端数相同的路数。 |
| `leds` | 未设置 | 引用一个或多个已有的 NeoPixel 名称，与 `pins` 二选一。 |
| `color_order` | `GRB` | 直接填引脚时使用，按灯珠规格填写 RGB 或 RGBW 的通道顺序。引用已有灯带时在各自的 NeoPixel 段中设置。 |
| `pixels_per_tool` | 单引脚默认 `1`；引用单条灯带时默认等分 | 共用一路时每柱的灯珠数，填正整数。引用已有灯带时，显式设置的每柱颗数乘以热端数须等于 `chain_count`。 |
| `reverse` | `False` | 共用一路时决定工具顺序。`True` 表示从 DIN 端数第一组属于最后一个热端。独立接线时将此项和 `pixels_per_tool` 保持注释，通过引脚或灯带名称的排列调整顺序。 |
| `max_brightness` | `0.30` | 常亮及动画的亮度上限，范围 0～1。设为 `0` 可保持熄灯。 |
| `cool_temp` | `50` °C | 关闭加热后，温度达到或高于此值仍判定为冷却，低于此值结束冷却。须大于零。 |

## 看懂灯色和节奏

下表是安装 LED Effect 并使用默认模板时的表现。同时满足多个状态时，断料优先，其次是换头、升温或冷却、打印、保温和空闲。

| 状态 | 默认表现 | 观察对象 |
| --- | --- | --- |
| 空闲 `idle` | 耗材色常亮 | 每个热端各自取色，当前挂载的灯柱比停靠的亮。 |
| 升温 `heating` | 橙色呼吸，约 1.5 秒一轮 | 正在预热的热端，包括停靠中的热端。 |
| 冷却 `cooling` | 蓝色呼吸，约 4 秒一轮 | 温度高于目标而正在冷却，或关热后尚未降到冷却阈值以下的热端。 |
| 保温 `holding` | 金黄色，每 4 秒亮约 3.5 秒 | 温度已稳定在加热目标附近的热端。 |
| 打印 `printing` | 绿色脉动，约 2 秒一轮 | 打印中当前挂载、温度已稳定的热端。 |
| 换头 `changing` | 紫色明灭，亮灭各约 0.4 秒 | 本次换出的灯柱与换入的灯柱。 |
| 断料 `runout` | 红色急闪，亮灭各约 0.25 秒 | 打印中检测到无料的当前工具，断料暂停后仍可报警。 |

要自定义某个状态，只改 `[multitool_rgb effects]` 里该状态下的图层。例如把 `changing:` 下方缩进的图层改为 `static 0 0 top (0.65,0,1)`，换头时会亮固定紫色。清空 `heating:` 下面的图层并保留其他状态，升温就会显示该工具的耗材色，其他动画继续生效。也可以清空所有状态的图层并保留接线段。保存后在打印机空闲时执行 `RESTART`。

## 耗材色来自哪个料盘

在 Moonraker 配置里启用 `[spoolman]` 和 `[multitool_lane_data]`，确认 Spoolman 服务地址可访问。更新 Moonraker 组件后重启运行这台打印机的 Moonraker 服务，再给每个工具绑定自己的料盘。例如在 G-code 控制台输入 `SET_TOOL_SPOOL_ID TOOL=0 SPOOL_ID=123`，其中 `123` 要换成实际料盘 ID。`SPOOL_ID=0` 用于解除该工具的绑定。[Spoolman 配置与绑定](https://github.com/null01024/klipper-toolchange-stats/wiki/Spoolman)

灯柱按逐工具绑定取色。只选全局活动料盘不足以确定各个停靠工具的颜色。在线修改已绑定料盘的颜色后，通常约一分钟刷新。暂时查不到 Spoolman 时，同一绑定会保留本次运行中最近取得的颜色；改绑立即清除旧颜色。缺少有效颜色时，有料显示柔绿、无料显示琥珀色、状态未知显示白色。纯黑会显示为灰色，以便与熄灯区分。

## 在静止状态下排查

在打印机主机的 **Shell** 中执行下面的只读查询。若 Moonraker 使用了其他地址、端口或鉴权，请使用该实例的连接方式。[Moonraker 对象查询](https://moonraker.readthedocs.io/en/latest/external_api/printer/#query-printer-object-status)

```bash
curl -fsS 'http://127.0.0.1:7125/printer/objects/query?multitool_rgb=backend,states,binding'
```

查看返回的 `result.status.multitool_rgb`。例如两路机器的 `states: ["idle", "idle"]` 表示 T0、T1 均空闲，`binding.spool_ids: [123, 0]` 表示 T0 绑定料盘 123，T1 尚未绑定。查询本身不会触发加热、换头或灯光测试。

| 现象 | 查看什么 | 怎么处理 |
| --- | --- | --- |
| 查不到 `multitool_rgb` | Klipper 是否 Ready、通配 include 是否加载了模板、日志中是否仍有 `TODO_RGB_PIN` | 确认配置文件位置和接线，若文件已清空则手动补回配置。保存后重新加载。 |
| 灯只常亮 | `backend: "static"` 表示使用原生常亮输出；`"led_effect"` 表示动画引擎已加载。两种模式均报告各工具的实际 `states`。 | 需要动画时安装 LED Effect 并重启 Klipper。若已是 `led_effect`，空闲时常亮属正常；查看当前状态是否配置了图层。 |
| 料盘颜色不对 | 先核对 `binding.spool_ids` 与各工具实际料盘，再检查 Spoolman 中该料盘的耗材颜色 | 修正对应工具的绑定。若绑定正确但一直是兜底色，检查 Moonraker 的两个配置段和组件重启状态。若红绿蓝通道互换，检查灯带色序。 |
| T0 和最后一个工具的灯柱对调 | 从 DIN 端数灯珠，对照工具顺序和每柱颗数 | 共用一路时检查 `pixels_per_tool` 和 `reverse`；独立接线时按 T0 起重新排列 `pins` 或 `leds`。 |
