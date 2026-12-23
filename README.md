<h1 align="center">声境</h1>
<p align="center">把音乐、电台、播客、小说与影音，放进同一个 Android 应用。</p>
<p align="center"><a href="https://github.com/kevins9527/shengjing/releases">版本与下载</a> · <a href="docs/GETTING_STARTED.md">开始使用</a> · <a href="docs/FAQ.md">常见问题</a> · <a href="https://github.com/kevins9527/shengjing/issues/new/choose">提交反馈</a></p>

> 本仓库是声境的公开发布与用户反馈入口，不包含应用工程源码。当前 3.0.0 已收到维护者验收确认，发布材料仍在整理；出现公开 Release 和 APK 附件后才代表可下载，请勿将仓库自动生成的 Source code 压缩包当作安装包。

## 声境能做什么

- **音乐**：播放、歌词、收藏与播放队列，配合实际可用的来源使用。
- **电台与播客**：收听节目与电台；网络、节目和流地址变化可能影响可用性。
- **小说与影音**：阅读／朗读、影音和直播播放；不同内容类型的能力并不完全相同。
- **日常使用**：主题设置、桌面播放组件、个人备份与完整迁移。备份范围不同，导入前应查看预览。

声境不是内容托管站，也不承诺任意来源始终可用。**当前没有投屏功能**。这里不把规划中的功能列为已实现能力。

## 安装与更新

支持 **Android 8.0 及以上**，包名 `cn.shengjing.music`。

唯一由本仓库维护的发布入口是 [GitHub Releases](https://github.com/kevins9527/shengjing/releases)。版本旁的 Pre-release 表示测试版；Draft 为维护者草稿，不是正式发布。

已有用户请使用相同签名的新版 APK **直接覆盖安装**。升级前建议导出备份；不要为了升级卸载或清除数据。安装前可用 Release 中的 `SHA256SUMS.txt` 核对文件完整性。

## 文档与反馈

- [开始使用与更新](docs/GETTING_STARTED.md)
- [常见问题](docs/FAQ.md)
- [版本变化](CHANGELOG.md)
- [反馈与协作方式](CONTRIBUTING.md)
- [隐私提醒](docs/PRIVACY.md)
- [第三方组件与许可说明](THIRD_PARTY_NOTICES.md)

反馈时请写清版本、设备和复现步骤。私人地址、账号、Cookie、Token、备份包和完整迁移包请留在自己手中，不要贴到公开 Issue。

## 发布范围

公开仓库仅保存整理后的用户文档、反馈模板和发布说明。自有应用工程、签名私钥、混淆映射、内部构建和审计记录不在此仓库发布；第三方组件按各自适用许可证处理，仓库不公开自有工程不改变这些义务。

仓库结构参考了 [LX Music](https://github.com/lyswhut/lx-music-desktop) 将下载、文档、更新日志与反馈分开的组织方式；声境是独立的 Android 项目，不是该项目官方版本或桌面移植。本次没有复制其代码、品牌素材或协议文字。
