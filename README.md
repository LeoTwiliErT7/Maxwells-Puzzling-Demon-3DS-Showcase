# 麦克斯韦解谜妖 · New Nintendo 3DS

**非官方移植 · 开发中 · 4.0.15**　｜　[English](README.en.md) · [更新日志](CHANGELOG.md) · [问题反馈](https://github.com/LeoTwiliErT7/Maxwells-Puzzling-Demon-3DS-Showcase/issues)

> [!IMPORTANT]
> **个人学习项目，仅展示开发进度。** 本项目由个人独立开展，与 muratsubo Games 及任天堂无隶属或合作关系，也不代表任何一方。请勿将本页视为官方授权、认可或发行公告。
>
> **本页不提供试玩版或下载入口。** 4.0.15 是内部测试编号。若想游玩，请通过 [Steam 原作页面](https://store.steampowered.com/app/2770160/Maxwells_puzzling_demon/) 支持开发者。

怎样把一块烫手的方块推过狭窄的走廊？有时要先把冷方块送到合适的位置，有时还要走进方块里的另一道谜题。

这是一个个人移植练习，目标是在 New Nintendo 3DS 上用十字键和双屏体验《麦克斯韦解谜妖》。上屏显示棋盘，下屏提供撤销、重置和返回操作。

## 目前能走多远？

**电脑端按键回放已走通 57 关**，覆盖两个世界的结算流程。测试从新存档开始，还检查了退出后重新读取进度的表现。

| 区域 | 已验证的内容 |
| --- | --- |
| 大厅与 W0 | 从大厅进入世界，返回并继续游戏 |
| W1 | 数字关 1–20，在地图中解锁并完成 A–G，重启后使用快捷入口 |
| W2 | 数字关 1–20，包括世界结算后返回补关。A–J 均已从地图解锁并通关 |

早期版本做过真机测试。4.0.15 仍需在 New 3DS 上复测，目前没有音频。

计划先完成 W1–W9 的数字关和字母关，再依次推进 W0 数字关和字母关、元关卡、WA 和 WB。

W3 电脑回放从世界地图连续完成第 1、2、3、10 关。第 4 关按回放主动退出。已从第 11 关进入第 12 关，正在排查移动差异。F 关仅验证了关内解法。

**下一步**继续验证 W3 的地图路线和快速入口。

## 参与反馈

欢迎在 [Issues](https://github.com/LeoTwiliErT7/Maxwells-Puzzling-Demon-3DS-Showcase/issues/new) 留言。报告问题时，请注明版本、关卡、操作步骤和实际结果。留言公开可见，请勿上传个人信息、存档或游戏资源。

## 作品归属与发布范围

- **原作与商标**　原作的关卡设计、美术、音乐、文字及相关标识归各自权利人所有。游戏名和主机名仅用于说明练习对象与目标平台。
- **本页公开的内容**　只有项目介绍、测试进度和更新记录。这里不出售游戏，不提供移植源码、CIA 或 3DSX 安装文件、原作地图、素材包、补丁或第三方下载链接。测试进度不代表发布计划。
- **使用与转载**　本仓库未附开源许可证，也不授予使用或再分发原作内容的许可。欢迎分享本页链接，请保留“非官方、仅展示”的说明。
- **下载安全**　请勿在 Issues 中索取或分享游戏文件、密钥或网盘链接。若有人以本项目名义收费或提供安装包，请勿据此付款或安装。

### 权利人反馈

如需更正署名或请求移除展示内容，请在 [Issues](https://github.com/LeoTwiliErT7/Maxwells-Puzzling-Demon-3DS-Showcase/issues/new) 标明相关页面、具体段落和希望采取的处理方式，方便维护者核对。**请勿公开提交身份证件、授权书或私人联系方式。** 正式版权移除请求可参阅 [GitHub 官方指南](https://docs.github.com/en/site-policy/content-removal-policies/guide-to-submitting-a-dmca-takedown-notice)。

## 致谢

感谢 **muratsubo Games** 制作并发行[原作](https://store.steampowered.com/app/2770160/Maxwells_puzzling_demon/)，感谢 [devkitPro](https://devkitpro.org/) 社区及 [WYXkk](https://github.com/WYXkk/Maxwell-s-TAS-demon) 提供的路线参考。
