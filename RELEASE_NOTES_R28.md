## 适用版本与下载

Windows Steam 版 FM 27.2.1（Build 27314995）。请下载 [FM27_Grok_27314995_R28_UI_Test.zip](https://github.com/Rankf/FM27-Grok-R2/releases/download/r2.8-test/FM27_Grok_27314995_R28_UI_Test.zip)，无需安装旧版。GitHub 自动生成的 Source code 不含完整资源。

**实时 CA 仍未恢复。** R2.8 不修改游戏 DLL。菜单 5、6、7 只控制 CA / PA 栏位。实测存档使用菜单 5 后 PA 已隐藏，CA 仍为空。

## 本次更新

- 合并 27.2.1 的旧存档加载提示框更新，为固定和浮动侧栏重建资源目录与校验值。
- 保留 Grok 的球员大头像、雷达图、战术板头像和教练属性分档颜色。
- 延续 R2.7.3 的通用人物头像与搜索结果修复，解决头像控件引用缺失。

## 安装或升级

保存并退出 FM，完整解压 ZIP，双击 `Install.bat`。先选 4 检查，再运行安装器选择 1 或 2 和分辨率。即使已经安装 R2.7.3，也需要重新安装侧栏。启动游戏后选择 `FM27_grok`。如需卸载，退出游戏后使用菜单 3。

## 验证范围

两种侧栏均通过资源校验，完整包通过解压、模拟升级、切换显示模式、卸载还原及未知资源拦截测试。固定侧栏在 2560×1440 下实测了球员页、战术板和教练页。游戏正常退出，未复现此前两处头像控件缺失报错。浮动侧栏未在游戏内实测，尚未完成长时间稳定性测试。

[SHA-256 校验值](https://github.com/Rankf/FM27-Grok-R2/releases/download/r2.8-test/SHA256SUMS_R28_FULL.txt) · [安装与排查说明](https://github.com/Rankf/FM27-Grok-R2/blob/r2.8-test/README.md)
