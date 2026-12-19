# LEGO MindCub3r

用 LEGO MINDSTORMS EV3 搭一台能自动扫描并还原三阶魔方的机器人。本仓库整理了构建说明、程序文件和中文语音版，基于 David Gilday 的 MindCub3r。

## 它能做什么

机器人会扫描魔方六个面，计算还原步骤，再自己转动魔方完成还原。中文版会用中文语音和屏幕提示引导放置魔方。

- **适合**：已经有 EV3 套件，想做一台解魔方机器人的人
- **需要**：EV3 主机、电机、颜色传感器，以及一个颜色清晰的三阶魔方
- **第一次成功**：程序启动后按提示放上魔方，机器人完成扫描并开始还原

它不会教你手拧公式。它做的是机械扫描和自动还原。

## 你需要准备什么

任选一套：

- 单个 LEGO MINDSTORMS EV3 家庭版套件（31313）
- EV3 教育核心套件 + 扩展套件（45544 和 45560）

先打开 [构建指南](docs/build_guide/README.md) 确认套件，再按仓库里的 [MindCub3r-v1p0.pdf](MindCub3r-v1p0.pdf) 逐步拼装。家庭版和教育版结构不同，不要混用步骤。

## 从搭建到第一次还原

1. 按构建指南组装机器人。家庭版和教育版的接线相同：端口 A 转盘电机，端口 B 翻转电机，端口 C 或 D 扫描臂电机，端口 1 颜色传感器，端口 4 红外传感器。
2. 用 USB、蓝牙或 SD 卡把程序传到 EV3 主机。电脑端可用 [EV3 Lab](https://education.lego.com/en-us/downloads/mindstorms-ev3/software) 或 [EV3 Classroom](https://education.lego.com/en-us/downloads/mindstorms-ev3/software) 打开并下载程序：
   - 英文提示：`MindCub3r-v2p2.ev3`
   - 中文提示：`cn/MindCub3r-v2p2-CN.ev3`
3. 在 EV3 主机上打开刚传入的程序并运行。
4. 按屏幕或语音提示放置魔方。
5. 等待扫描完成。机器人会计算步骤并还原魔方，结束后把魔方送回。

原版说明也可参考 [MindCub3r 官网](http://mindcuber.com/mindcub3r/mindcub3r.html)。

## 中文版和英文版怎么选

| 版本 | 程序文件 | 适合 |
| --- | --- | --- |
| 英文版 | `MindCub3r-v2p2.ev3` | 按原版英文提示操作 |
| 中文版 | `cn/MindCub3r-v2p2-CN.ev3` | 需要中文界面和中文语音 |

两个版本都支持扫描、求解、自动还原和可选的打乱模式。中文版说明见 [cn/README.md](cn/README.md)。

## 使用时注意

- 魔方颜色要清楚，环境光线不要过暗或反光太强。
- 扫描不准时，先检查机械结构是否松动，再按程序提示校准颜色传感器。
- 电机或传感器报错时，核对接线端口后重启 EV3。

更多问题见 [FAQ](docs/FAQ.md) 和 [安全指南](docs/SAFETY_GUIDE.md)。

## 文档

- [构建指南](docs/build_guide/README.md)
- [常见问题](docs/FAQ.md)
- [安全指南](docs/SAFETY_GUIDE.md)
- [开发指南](docs/DEVELOPMENT.md)
- [项目结构](docs/PROJECT_STRUCTURE.md)
- [版本历史](CHANGELOG.md)
- [中文说明](cn/README.md)

## 许可证与致谢

本仓库文档按 MIT 许可证发布，详见 [LICENSE](LICENSE)。原始 MindCub3r 由 David Gilday 开发。使用 LEGO 套件时请同时遵守乐高官方说明。

## 联系方式

- 维护者：Yan
- 项目主页：https://github.com/yan-istart/LEGO-MindCub3r
- QQ：410561938
- 邮箱：410561938@qq.com

## 支持与交流

如果这个项目帮到了你，欢迎自愿请我喝杯咖啡。打赏完全自愿。

<table>
  <tr>
    <th align="center">微信</th>
    <th align="center">支付宝</th>
  </tr>
  <tr>
    <td align="center"><img src="./docs/sponsor/wechat.png" alt="微信" width="180" /></td>
    <td align="center"><img src="./docs/sponsor/alipay.png" alt="支付宝" width="180" /></td>
  </tr>
</table>

更多说明见 [SUPPORT.md](./SUPPORT.md)。
