# 魂核汉化 v3.17

适用于 Microsoft Edge 的伊文泰特网页游戏汉化扩展。本版对应游戏构建 `20261126064248v53`，包含 2026 年 11 月 26 日的剧情和界面更新。需要通过原来的游戏入口登录。

## 下载与安装

1. 打开 [v3.17 发布页](https://github.com/zombiexd/soulcore-hanhua/releases/tag/v3.17)，在 **Assets** 中下载 **soulcore-hanhua-v3.17.zip**。
2. 把 ZIP 完整解压到一个固定目录。解压后进入 `soulcore-hanhua-v3.17`，确认该目录直接包含 `manifest.json` 和 `bundles`。
3. 关闭游戏标签页。在 Edge 地址栏打开 `edge://extensions/`，打开 **开发人员模式**。如果列表中已有旧版魂核汉化，先关闭旧版开关。
4. 点击 **加载解压缩的扩展**，选择包含 `manifest.json` 的目录。扩展加载后，请保留解压目录。
5. 重新打开游戏。点击工具栏的扩展图标，打开魂核汉化面板，确认出现「四个构建 URL 已匹配」和规则已启用的提示。若工具栏中没有显示该图标，可在 Edge 的扩展菜单中找到它。

安装步骤可参考 [Microsoft Edge 官方文档](https://learn.microsoft.com/zh-cn/microsoft-edge/extensions/getting-started/extension-sideloading)。

## 清理缓存

安装或换版后如果仍在显示旧文本、出现缺字或资源加载报错，按下面的顺序操作。

1. 关闭游戏标签页，确认扩展页只启用一个版本的魂核汉化。
2. 在 Edge 按 `Ctrl+Shift+Delete`，把时间范围选为 **所有时间**，仅勾选 **缓存的图像和文件**，然后点击 **立即清除**。保留 Cookie、密码和浏览记录可避免丢失登录状态及其他浏览数据。
3. 重新打开游戏。如果仍显示旧页面，按 `Ctrl+Shift+R` 强制刷新，并等待资源重新下载。
4. 如果普通缓存清理后仍有问题，可在游戏标签页按 `F12`，打开 **应用程序 → 存储**。在来源下拉菜单中选择游戏嵌入页 `https://iv-n-tight.saikyo.biz`（若已列出），再点击 **清除站点数据**。此操作会清除该站点的本地设置，可能需要重新登录。清理后关闭游戏标签页，再从游戏入口进入。

参考 [Microsoft Edge 浏览数据说明](https://support.microsoft.com/zh-cn/microsoft-edge/view-and-delete-browser-history-in-microsoft-edge-00cf7943-a9e1-975a-a33d-ac10ce454ca4)。

## 更新和排查

- 换版时，把新 ZIP 解压到新的固定目录，关闭旧版并按安装步骤加载新版。
- 如果面板提示构建版本不匹配，请使用对应游戏构建的插件版本。版本门控会在构建不匹配时停用汉化资源规则，清缓存后可重新检查游戏实际加载的构建。
- 如果构建已匹配但仍有漏译、空白或方框，请记录发生问题的界面或剧情位置，提供截图和扩展导出的诊断 JSON。分享前请检查文件中是否包含个人信息。

## 杂项
1107207697中文QQ群
汉化出现问题/反馈翻译相关问题可以提交issue或者群内联系；更新不一定是即时的，取决于作者个人空闲时间
