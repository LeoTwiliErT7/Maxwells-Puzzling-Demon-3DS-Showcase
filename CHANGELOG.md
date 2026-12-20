# 更新日志 · Changelog

[中文](README.md) · [English](README.en.md)

## 开发中 · Unreleased

W3 电脑回放从世界地图连续完成第 1、2、3、10 关。第 4 关按回放主动退出。已从第 11 关进入第 12 关，正在排查移动差异。F 关仅验证了关内解法。

新增快速入口解锁、存档重载和重入时方块分离的自动检查。W1、W2 的 57 关电脑回归测试通过。稳定版仍为 4.0.15。

A desktop replay from the W3 map cleared stages 1, 2, 3 and 10. It exited stage 4 as planned and entered stage 12 through stage 11. A movement mismatch in stage 12 is under investigation. F has an in-room solution only.

New automated checks cover shortcut activation, save reloads and block splitting on re-entry. All 57 W1 and W2 stages passed desktop regression tests. The stable version remains 4.0.15.

## 4.0.15 · W2 字母关 / W2 extra stages

- 电脑端从新存档连续走通 W1、W2 共 57 关，包含 W2 的 A–J。重启后已检查快速入口。
- 小地图优先完整居中显示。已测试字母关退出和返回位置。
- W3 开发版已在电脑上从大厅进入并走通第 1、2 关。第 3 关和 F 关仅验证了关内解法，尚未验证完整解锁路线。

### English

- A fresh-save desktop replay cleared 57 stages across W1 and W2, including W2 A–J. Shortcuts were checked after restarting.
- Small maps now fit on screen when possible. Tests checked return positions after leaving extra stages.
- In the W3 development build, desktop tests reached and cleared stages 1 and 2 from the lobby. Stages 3 and F have in-room solutions only. Their unlock routes still need testing.

## 4.0.12 · 首次展示 / First progress report

- 电脑端回放覆盖 W1 的 27 关和 W2 的 20 个数字关，验证两个世界的结算和返回流程。
- 验证 W1 字母关的地图解锁、重启后的快捷入口和 W2 结算后的补关。
- 当前版本仍需真机复测，暂无安装包下载。

### English

- Host replays cover 27 W1 stages and 20 numbered W2 stages, including both world results and returns.
- Verified in-world unlocks for W1 letter stages, shortcuts after restart and W2 revisits after the world result.
- Hardware retesting is pending. No installer is distributed.
