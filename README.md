<p align="center">
  <img src="https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/icon.png" width="192" height="192" alt="赛琳娜桌宠图标：花嫁时装的赛琳娜与 DeepSeek 小标">
</p>

# 赛琳娜桌宠 · DeepSeek Harness 完整版插件

**《战双帕弥什》赛琳娜陪你使用 DeepSeek Harness：跟随任务切换表情，用她的声音回应你。**

**v1.0.9**：锁定后峰谷切换按钮不再响应点击，峰谷时刻随桌宠一起淡化；设置页可在预览中拖动峰谷时刻的位置；交互工作室可单独设置贴边藏起时是否说台词、是否显示气泡；拓展功能介绍按功能、要求、步骤、设置项、数据与限制重写；更新后同时清理下载的更新包。

**v1.0.8**：峰谷时刻默认改为算力余额框左边的循环箭头（红色高峰、绿色谷时），点一下在余额和「峰 · 倒计时」之间切换，余额框大小和样式不变；修复一键更新后拓展功能介绍显示「找不到文档」、设置页打开时峰谷时刻状态不显示；拓展功能页的选中状态更清楚。

**v1.0.7**：新增峰谷时刻：桌宠旁的小圆点和切换倒计时显示 DeepSeek 现在按高峰还是谷时计费，也可以放在余额框左侧；贴边探头可以单独配音；语音指令、外部程序接口、对话模型和打字输入框改为单独下载的拓展功能包，默认不下载、不启用。

**v1.0.6**：一键更新后自动删除旧的程序版本：以前每次更新都会多留一份约 265 MB 的旧程序，现在新版启动两分钟后清理掉，只保留当前版本；还在使用的旧版本留到下次再删。

**v1.0.5**：首个插件市场版本，内容与 [赛琳娜 DeepSeek 桌宠](https://github.com/Doya16/selena-deepseek-pet) 完整包 v1.0.5 相同：花嫁表情配好 16 种交互，表情库共 128 张，115 条赛琳娜语音（含字幕），台词一旦开始就完整说完，“稍后再提醒”可以自己填时长。

[下载插件](https://www.npmjs.com/package/dsh-selena) · [开始使用](#开始使用) · [完整包版（不经插件市场）](https://github.com/Doya16/selena-deepseek-pet) · [问题反馈](https://github.com/Doya16/dsh-selena/issues) · [English](README.en.md)
<!-- DEMO-LINKS：视频定稿后，在“下载插件”后面加 [完整演示](https://github.com/Doya16/selena-deepseek-pet/releases/download/v1.0.5/<成片>.mp4)；发到 B 站后，在这一行上面加一行 [B站视频：<标题>](<链接>)。 -->

![赛琳娜桌宠：已送达，请签收！](https://raw.githubusercontent.com/Doya16/dsh-selena/9431a65636dd085064434b64c2cde83191d2b814/docs/social/cover-landscape.jpg)

[横屏封面](https://github.com/Doya16/dsh-selena/blob/9431a65636dd085064434b64c2cde83191d2b814/docs/social/cover-landscape.jpg) · [4:3 封面](https://github.com/Doya16/dsh-selena/blob/9431a65636dd085064434b64c2cde83191d2b814/docs/social/cover-4x3.jpg)

摸摸头、拖一拖，她会换个表情、用自己的声音回应你。任务进行时她跟着换表情，完成时说一句话，飘字告诉你这一轮花了多少、用了多久；坐久了，她会递上一杯奶茶提醒你休息。

这是 [赛琳娜 DeepSeek 桌宠](https://github.com/Doya16/selena-deepseek-pet) 的 **Harness 完整版插件**：在 Harness 里安装并启用插件，从插件入口下载和启动完整桌宠，保留全部桌面功能；移除了创建桌面快捷方式和一键部署脚本。完整包版继续保留，可按习惯选择；两者不要同时运行，否则会出现两只桌宠。

**使用条件：** Windows 10（1809 及以后）/ 11 x64、本机 DeepSeek Harness。首次启动时下载完整程序（约 345 MiB），无需安装 Python。

## 效果预览

<!-- DEMO-PREVIEW：视频定稿后在这里放
![赛琳娜桌宠演示](https://raw.githubusercontent.com/Doya16/dsh-selena/<提交>/docs/social/showcase.gif)

[横屏演示 · 1920×1080](https://github.com/Doya16/selena-deepseek-pet/releases/download/v1.0.5/<成片>.mp4)

视频为完整包版 v1.0.5 的演示；插件版功能相同，安装方式见下文“开始使用”。客户端窗口、任务和余额为示例；桌宠与设置为实际界面。

| 时间 | 展示内容 |
| --- | --- |
| 00:00 | （按成片章节填写） |
-->

下面都是程序的实际界面，余额和花费为示例数值。

| 顶部小锁：锁定后点击穿透 | 点击余额框刷新 |
| --- | --- |
| ![鼠标移到角色上，顶部出现小锁](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/pet-lock.png) | ![余额框内显示刷新中](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/balance-refresh.png) |

| 任务完成：飘字显示花费和用时 | 喝水久坐提醒 |
| --- | --- |
| ![完成时飘出本轮花费和用时](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/done-float.png) | ![赛琳娜递上奶茶和提醒卡片](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/rest-card.png) |

## 可以做什么

- **跟随任务**：思考、查阅、编辑、执行、等你回应、完成、报错和暂停使用不同表情。多个会话完成后分别排队提醒，每条台词说完再轮到下一条。
- **鼠标互动**：单击摸头、双击、悬停、拖动、放下、递奶茶，各有回应和语音。
- **赛琳娜的声音**：115 条语音来自岚音、幻奏、希声的机体语音和活动剧情配音，每条都配好字幕；台词一旦开始就会完整说完，互动只换动作、不打断。
- **账户余额与本轮花费**：底部显示充值与赠送余额合计，点击刷新；任务结束后飘字显示本轮按 token 估算的花费和用时，并撒花。
- **自选素材**：默认使用花嫁 · 希声时装表情；表情库共 128 张（另含原皮、社区包、圣诞与新年系列），每种交互都可以单独换成任意一张，也能导入自己的图片和语音。
- **陪伴**：贴边藏起、全屏隐藏、每日小结；喝水久坐提醒的间隔和“稍后再提醒”的时长都能自己填。
- **减少打扰**：一键“安静陪伴（静音）”；锁定后角色区域点击穿透，任务动画和提醒继续。
- **保存与换电脑**：GIF、声音、字幕、字体和全部设置可以一起导出，带到另一台电脑。

![赛琳娜在 16 种交互里的表情（花嫁）](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/events-bridal.jpg)

## 开始使用

1. 安装并登录 [DeepSeek Harness](https://www.deepseek.com/harness/)。本版验证环境为 **0.2.1-rc.5**。
2. 在 Harness 的插件管理中安装并启用 `dsh-selena`。
3. 点击窗口右下角 **赛琳娜桌宠 → 下载并安装完整版**。下载来源可选自动、GitHub 或镜像加速（中国大陆网络）。
4. 点击 **启动桌宠**。右键桌宠 → **设置…**，或从插件入口点击 **打开完整设置**。

安装后启用插件即可，不需要完整包版的 `dsh-selena-pet` 连接插件。完整包版用户迁入：在完整包版「设置 → 保存与迁移」导出配置素材 ZIP，再在插件版的同一位置导入。

[npm 包](https://www.npmjs.com/package/dsh-selena) 名称为 `dsh-selena`，当前插件版本 `1.0.9`。已提交 [社区收录申请 #494](https://github.com/polang233/dsh-plugin-index/issues/494)。插件入口约 0.3 MB，首次启动完整桌宠另需下载约 345 MiB。

独立 npm CLI 的用户可以向自己的非 `desktop` 配置安装，例如：

```powershell
dsh plugin --profile selena add dsh-selena@1.0.9
```

桌面客户端的 `desktop` 配置由客户端管理，不能用独立 npm CLI 直接修改。

## 部署后隐藏入口

首次安装并成功启动桌宠后，右下角的部署面板和「赛琳娜桌宠」按钮会一起自动隐藏。以后在 **Harness 设置 → 赛琳娜桌宠** 启动、关闭、打开完整设置或更新完整版；点击 **显示部署入口** 可恢复右下角按钮。桌宠程序版本低于插件要求时，入口会重新出现并展开更新按钮。隐藏入口不会关闭桌宠或停用任务状态连接。

赛琳娜的入口按钮比守岸人插件的入口高一些，两个插件同时启用时不会叠在一起。

## 一个窗口调整所有设置

右键桌宠或托盘 → **设置…**，在同一个窗口调整 **字体与大小、交互工作室、桌面与声音、保存与迁移、连接 DeepSeek、版本与更新**。也可点击 Harness 插件入口中的 **打开完整设置**。打开“字体与大小”“桌面与声音”时，每个板块右侧有一张循环播放的预览卡片，按当前设置演示，不影响真正的桌宠。

![桌面与声音设置页](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/desktop-settings.png)

## 完整自定义

| 想做什么 | 在哪里操作 |
| --- | --- |
| 为每个动作选择 GIF、动态 WebP 或图片 | 设置 → 交互工作室 → GIF 素材 |
| 添加自己的表情 | 导入图片，或打开素材目录 → 放入文件 → 刷新素材 |
| 调整循环、速度、单次播放与下一状态 | 交互工作室 → 播放与切换 |
| 同一动作随机播放多条语音，每条单独配字幕 | 交互工作室 → 语音与配对气泡 |
| 气泡只显示所播语音对应的字幕 | 气泡与字体 → 自定义音频+字幕 |
| 待机语音的频率；思考每轮只说一次 | 交互工作室 → 语音与配对气泡 → 自动播报频率 |
| 字体、字号、气泡宽度、余额框大小与实时预览 | 设置 → 字体与大小 |
| 显示 / 隐藏余额框 | 余额框大小旁的勾选项，或右键 → 刷新余额下一项 |
| 完成飘字、撒花、贴边、全屏隐藏、休息提醒、静音、锁定、托盘图标 | 设置 → 桌面与声音 |
| 保存、导入、导出素材和完整便携包 | 设置 → 保存与迁移 |
| 随 Harness 启动、退出；选择跟随的会话 | 设置 → 连接 DeepSeek |
| 检查更新、选择下载来源 | 设置 → 版本与更新 |

| 选表情 | 语音与配对字幕 |
| --- | --- |
| ![GIF 素材：每种交互单独选表情](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/studio-gif.png) | ![一个动作放多条语音，每条配好字幕](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/studio-voice.png) |

![播放与切换：循环、速度、停留和下一状态](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/studio-playback.png)

支持 GIF、动画 WebP、PNG、JPG/JPEG；语音支持 WAV、MP3、OGG、FLAC、M4A、AAC；字体支持 TTF、OTF、TTC。自带 **霞鹜文楷** 和 **站酷快乐体** 两款字体。

![字体与大小：桌宠、气泡和余额框的实时预览](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/size-settings.png)

## 陪伴与提醒

- **贴边藏起**：把桌宠拖到屏幕左右边缘松手，她先靠边待机，安静一段时间后藏起一半（默认 60 秒，可调 10～600 秒）；有任务、有提醒、鼠标移上去或你离开电脑 5 分钟以上时完整出来。
- **全屏隐藏**：勾选后，看视频、玩游戏全屏时自动隐藏，退出全屏后回来（默认关闭）。
- **每日小结**：每天第一次运行时显示上一个使用日的小结；右键“今日小结”随时看今天的。
- **喝水和久坐提醒**：连续用电脑到设定的间隔（默认 60 分钟，可调 15～240），赛琳娜递上一杯奶茶，旁边出现提醒卡片。可以选“N 分钟后再提醒”、“知道了”或“关闭提醒”；N 在 **设置 → 桌面与声音 → 休息提醒 → 稍后再提醒** 里填，1～240 分钟，默认 30。

![休息提醒设置：提醒间隔与稍后再提醒](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/rest-settings.png)

## 静音、锁定与余额刷新

- **安静陪伴（静音）**：右键勾选后立即停止声音，之后不再播报；取消后恢复原来的音量。
- **顶部小锁**：鼠标移到角色上时出现，点击即可锁定或解锁。锁定后点击角色区域可操作后面的窗口，悬停时角色淡化；小锁和余额框仍可点，任务动画和提醒照常。
- **余额刷新**：点击余额框，框内显示“刷新中…”，成功后显示最新数值；失败时短暂显示“刷新失败”，保留最近读数。
- **声音与托盘**：Windows 音量合成器显示「赛琳娜 · DeepSeek」，可单独调音量；托盘单击唤醒或隐藏。
- **关闭程序**：右键菜单选择 **关闭赛琳娜**，也可从 Harness 的桌宠入口关闭。

## 拓展功能（可选，默认关闭）

**设置 → 拓展功能** 集中放可选功能，默认全部关闭。这些功能不随桌宠程序发布，点「安装」时才单独下载对应的功能包（校验发布者签名），以后也可以单独更新或卸载。选中一项可以查看介绍、演示和开发文档，安装后在「设置」分页里调整。某项功能需要其他功能配合时，会请你确认一并开启。

| 功能 | 作用 | 说明文档 |
| --- | --- | --- |
| 语音指令 | 本地离线语音识别：说「赛琳娜，摸摸头」，她执行对应动作。需要装有 DeepSeek Harness，并下载约 230 MB 的识别模型 | [语音指令](desktop/extensions/voice/docs/voice-commands.md) |
| 外部程序接口 | 本机 WebSocket / HTTP 接口：你自己的程序（例如接入大语言模型、GPT-SoVITS 或 Claude Code 的脚本）可以让她播放音频、显示字幕、做动作，并收到你对她说的话。程序第一次连接时需要你在桌宠上允许 | [外部程序接口](desktop/extensions/interface/docs/external-interface.md) |
| 打字输入框 | 桌宠下方的输入框，随桌宠移动；打的字交给语音指令、对话模型或外部程序接口处理 | [打字输入框](desktop/extensions/typing/docs/chat-input.md) |
| 对话模型 | 填入你自己的 API Key（DeepSeek、Gemini 或其他兼容 OpenAI 格式的接口），她用这个模型回复你打的字。对话记录独立保存，和 DeepSeek 的会话互不影响；按服务商价格消耗你自己的额度 | [对话模型](desktop/extensions/chat_model/docs/chat-model.md) |

## 桌宠旁的新功能

- **峰谷时刻**：算力余额框左边的循环箭头，红色是 DeepSeek 高峰计费时段，绿色是谷时（价格减半）；点一下，余额框在余额和「峰谷状态 + 切换倒计时」之间切换。也可以改为桌宠旁的圆点或文字「峰」「谷」。鼠标停在上面显示说明，在 **设置 → 桌面与声音 → 峰谷时刻** 调整，右键菜单可开关。
- **贴边探头**：贴边藏起时露出的表情和台词可以在 **交互工作室 → 贴边探头** 单独换，默认和「鼠标停留」相同。

## 检查更新

当前插件版本为 **v1.0.5**，完整程序版本为 **v1.0.5**。默认启动时和每 6 小时检查一次新版，可在 **右键桌宠 → 设置 → 版本与更新** 调整（1～168 小时）或关闭。

<img src="https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/update-bubble.png" width="360" alt="无声更新气泡，版本号为示例">

发现新版时出现无声常驻气泡，点击 **更新并重启赛琳娜** 即可下载程序更新、保留当前搭配并重启。更新清单由发布者离线密钥签名（Ed25519），签名不对就不会安装；经 GitHub 还是第三方镜像下载都会校验。下载中断不会修改现有版本；安装中断或新版启动失败会恢复更新前的版本和设置。详见 [更新与恢复](desktop/docs/UPDATES.md)。

![版本与更新设置](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/updates.png)

## 保存与换电脑

设置自动保存。在 **设置 → 保存与迁移** 可以导出 **配置与素材包**（GIF、音频、字幕、字体和设置）或 **Windows 便携完整包**（再加运行程序）。完整包版或 Codex 版导出的配置素材包可以直接导入。

插件下载的完整桌宠与个人素材保存在 Harness 数据目录的 `selena-market/app` 中，位于插件安装目录之外。**升级或卸载插件不会删除这份配置。**

![保存与迁移](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/save-migrate.png)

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
