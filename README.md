<p align="center">
  <img src="https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/icon.png" width="192" height="192" alt="赛琳娜桌宠图标：花嫁时装的赛琳娜与 DeepSeek 小标">
</p>

# 赛琳娜桌宠 · DeepSeek Harness 完整版插件

**《战双帕弥什》赛琳娜陪你使用 DeepSeek Harness：跟随任务切换表情，用她的声音回应你。**

**v1.0.5**：首个插件市场版本，内容与 [赛琳娜 DeepSeek 桌宠](https://github.com/Doya16/selena-deepseek-pet) 完整包 v1.0.5 相同：花嫁表情配好 16 种交互，115 条赛琳娜语音（含字幕），台词一旦开始就完整说完，“稍后再提醒”可以自己填时长。

[下载插件](https://www.npmjs.com/package/dsh-selena) · [开始使用](#开始使用) · [完整包版（不经插件市场）](https://github.com/Doya16/selena-deepseek-pet) · [问题反馈](https://github.com/Doya16/dsh-selena/issues)

![赛琳娜在 16 种交互里的表情（花嫁）](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/events-bridal.jpg)

这是 [赛琳娜 DeepSeek 桌宠](https://github.com/Doya16/selena-deepseek-pet) 的 **Harness 完整版插件**：在 Harness 里安装并启用插件，从插件入口下载和启动完整桌宠，保留全部桌面功能；移除了创建桌面快捷方式和一键部署脚本。完整包版继续保留，可按习惯选择；两者不要同时运行，否则会出现两只桌宠。

**使用条件：** Windows 10（1809 及以后）/ 11 x64、本机 DeepSeek Harness。首次启动时下载完整程序（约 SIZE_MIB MiB），无需安装 Python。

## 可以做什么

- **跟随任务**：思考、查阅、编辑、执行、等你回应、完成、报错和暂停使用不同表情。多个会话完成后分别排队提醒。
- **鼠标互动**：单击摸头、双击、悬停、拖动、放下、递奶茶，各有回应和语音。
- **赛琳娜的声音**：115 条语音来自岚音、幻奏、希声的机体语音和活动剧情配音，每条都配好字幕；台词一旦开始就会完整说完，互动只换动作、不打断。
- **账户余额与本轮花费**：底部显示充值与赠送余额合计；任务结束后飘字显示本轮按 token 估算的花费和用时，并撒花。
- **自选素材**：默认使用花嫁 · 希声时装表情；表情库共 128 张（另含原皮、社区包、圣诞与新年系列），每种交互都可以单独换成任意一张，也能导入自己的图片和语音。
- **陪伴**：贴边藏起、全屏隐藏、每日小结；喝水久坐提醒的间隔和“稍后再提醒”的时长都能自己填。
- **减少打扰**：一键“安静陪伴（静音）”；锁定后角色区域点击穿透，任务动画和提醒继续。
- **保存与换电脑**：GIF、声音、字幕、字体和全部设置可以一起导出，带到另一台电脑。

![交互工作室：为每种动作选择 GIF、播放、气泡和语音](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/studio.png)

## 开始使用

1. 安装并登录 [DeepSeek Harness](https://www.deepseek.com/harness/)。
2. 在 Harness 的插件管理中安装并启用 `dsh-selena`。
3. 点击窗口右下角 **赛琳娜桌宠 → 下载并安装完整版**。下载来源可选自动、GitHub 或镜像加速（中国大陆网络）。
4. 点击 **启动桌宠**。右键桌宠 → **设置…**，或从插件入口点击 **打开完整设置**。

安装后启用插件即可，不需要完整包版的 `dsh-selena-pet` 连接插件。完整包版用户迁入：在完整包版「设置 → 保存与迁移」导出配置素材 ZIP，再在插件版的同一位置导入。

独立 npm CLI 的用户可以向自己的非 `desktop` 配置安装，例如：

```powershell
dsh plugin --profile selena add dsh-selena@1.0.5
```

桌面客户端的 `desktop` 配置由客户端管理，不能用独立 npm CLI 直接修改。

## 部署后隐藏入口

首次安装并成功启动桌宠后，右下角的部署面板和「赛琳娜桌宠」按钮会一起自动隐藏。以后在 **Harness 设置 → 赛琳娜桌宠** 启动、关闭、打开完整设置或更新完整版；点击 **显示部署入口** 可恢复右下角按钮。桌宠程序版本低于插件要求时，入口会重新出现并展开更新按钮。隐藏入口不会关闭桌宠或停用任务状态连接。

赛琳娜的入口按钮比守岸人插件的入口高一些，两个插件同时启用时不会叠在一起。

## 检查更新

当前插件版本为 **v1.0.5**，完整程序版本为 **v1.0.5**。默认启动时和每 6 小时检查一次新版，可在 **右键桌宠 → 设置 → 版本与更新** 调整或关闭。

发现新版时出现无声常驻气泡，点击 **更新并重启赛琳娜** 即可下载程序更新、保留当前搭配并重启。更新清单由发布者离线密钥签名（Ed25519），签名不对就不会安装；经 GitHub 还是第三方镜像下载都会校验。下载中断不会修改现有版本；安装中断或新版启动失败会恢复更新前的版本和设置。详见 [更新与恢复](desktop/docs/UPDATES.md)。

![版本与更新设置](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/updates.png)

## 保存与换电脑

设置自动保存。在 **设置 → 保存与迁移** 可以导出 **配置与素材包**（GIF、音频、字幕、字体和设置）或 **Windows 便携完整包**（再加运行程序）。

插件下载的完整桌宠与个人素材保存在 Harness 数据目录的 `selena-market/app` 中，位于插件安装目录之外。**升级或卸载插件不会删除这份配置。**

## 适用范围与说明

- 面向 **Windows 10/11 x64 本机 DeepSeek Harness**；普通 DeepSeek 聊天网页、macOS、Linux 和远程服务器不在支持范围。
- 插件读取了哪些数据、下载和运行了什么，见 [数据与运行说明](docs/SECURITY.md)；本版的测试范围见 [验证记录](docs/VALIDATION.md)。
- 首次下载完整程序后校验固定的 SHA-256；npm 包只有连接、下载和启动入口，约 0.3 MB。

## 素材来源与致谢

表情包素材来源：**赛琳娜厨子 QQ 群 978621218**。感谢赛琳娜厨子们制作并分享这些表情包（原皮、花嫁、DLC、社区包、圣诞与新年系列）。

角色语音来自《战双帕弥什》赛琳娜（岚音、幻奏、希声）的机体语音与活动剧情配音。角色、表情包图片与原版语音的权利归各自权利人所有（《战双帕弥什》© 库洛游戏）。本项目为同人作品，与官方无关；表情包仅供个人、非商业使用，请勿倒卖或用于付费分发。

程序代码采用 [MIT](LICENSE)；角色、表情包、语音与字体遵循各自的许可，详见 [素材说明](CREDITS.txt) 和 [第三方说明](desktop/THIRD_PARTY.txt)。

## 开发与验证

完整环境、源码提交记录、打包产物及发布校验见 [构建说明](docs/BUILD.md)。

```powershell
npm test
python -m pip install -r desktop/tools/requirements-build.txt
cd desktop
python -m unittest discover -s tests
cd ..
python desktop/tools/build_portable.py
python tools/package-runtime.py
npm pack
```

`desktop/` 是完整版源代码和默认素材；`lib/` 是 Harness 连接与启动入口。上游版本记录在 [UPSTREAM.json](desktop/UPSTREAM.json)。构建出的程序和 ZIP 不提交到 Git，发布为 Release 附件。
