<p align="center">
  <img src="https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/icon.png" width="192" height="192" alt="Selena pet icon: Selena in her bridal outfit with the DeepSeek badge">
</p>

# Selena Desktop Pet · Full Plugin for DeepSeek Harness

**Selena from *Punishing: Gray Raven* keeps you company in DeepSeek Harness. Her expressions follow your tasks, and she answers in her own voice.**

**v1.0.5**: The first plugin-market release. It matches the [Selena DeepSeek Desktop Pet](https://github.com/Doya16/selena-deepseek-pet) full package v1.0.5: bridal expressions for all 16 interactions, a library of 128 stickers, 115 Selena voice lines with subtitles, lines that always play to the end, and a "remind me later" time you choose.

[Get the plugin](https://www.npmjs.com/package/dsh-selena) · [Get started](#get-started) · [Full package (without the plugin market)](https://github.com/Doya16/selena-deepseek-pet) · [Report an issue](https://github.com/Doya16/dsh-selena/issues) · [中文](README.md)
<!-- DEMO-LINKS: when the video is final, add [Watch the demo](https://github.com/Doya16/selena-deepseek-pet/releases/download/v1.0.5/<video>.mp4) after "Get the plugin"; add the Bilibili link if it is published there. -->

![Selena desktop pet: delivered, please sign for her!](https://raw.githubusercontent.com/Doya16/dsh-selena/9431a65636dd085064434b64c2cde83191d2b814/docs/social/cover-landscape.jpg)

[Landscape cover](https://github.com/Doya16/dsh-selena/blob/9431a65636dd085064434b64c2cde83191d2b814/docs/social/cover-landscape.jpg) · [4:3 cover](https://github.com/Doya16/dsh-selena/blob/9431a65636dd085064434b64c2cde83191d2b814/docs/social/cover-4x3.jpg)

Pat her or drag her and she answers with a new expression and her own voice. While a task runs her expression follows it; when it finishes she says a line, and floating text shows what the turn cost and how long it took. Sit too long and she hands you a cup of milk tea to remind you to take a break.

This is the **full Harness plugin** of the [Selena DeepSeek Desktop Pet](https://github.com/Doya16/selena-deepseek-pet). Install and enable it in Harness, then download and start the full pet from the plugin's entry. Every desktop feature is kept; only the desktop-shortcut creation and the one-click setup script are left out. The full package stays available if you prefer it. Don't run both at once, or you will get two Selenas.

**Requirements:** Windows 10 (1809 or later) / 11 x64 and a local DeepSeek Harness. The first launch downloads the full program (about 345 MiB). No Python needed.

## Preview

<!-- DEMO-PREVIEW: when the video is final, put here
![Selena desktop pet demo](https://raw.githubusercontent.com/Doya16/dsh-selena/<commit>/docs/social/showcase.gif)

[Landscape · 1920×1080](https://github.com/Doya16/selena-deepseek-pet/releases/download/v1.0.5/<video>.mp4)

The video shows the full package v1.0.5; the plugin has the same features, and installing it is described under "Get started". The client window, tasks and balance are examples; the pet and settings are the real interface.

| Time | What it shows |
| --- | --- |
| 00:00 | (fill in from the final cut's chapters) |
-->

These are the real program's windows; balances and costs are example values.

| Top lock: click-through when locked | Click the balance box to refresh |
| --- | --- |
| ![The lock appears at the top when the pointer is over her](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/pet-lock.png) | ![The balance box reads "refreshing…"](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/balance-refresh.png) |

| Task done: cost and time float up | Water and stretch reminder |
| --- | --- |
| ![The turn's cost and time float up on completion](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/done-float.png) | ![Selena hands you milk tea with the reminder card](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/rest-card.png) |

## What she does

- **Follows your tasks**: thinking, reading, editing, running tools, waiting for you, done, error and paused each have their own expression. When several conversations finish, their notices queue up and each line finishes before the next.
- **Mouse interactions**: pat, double-click, hover, drag, drop and milk tea each get a reaction and a voice line.
- **Selena's voice**: 115 lines from the Tempest, Capriccio and Pianissimo frame voices and event-story voice acting, each with a subtitle. Once a line starts it plays to the end; interactions change her expression without cutting her off.
- **Balance and per-turn cost**: the bar under her shows your topped-up and granted balance combined; click to refresh. When a task finishes, floating text shows the turn's cost (estimated from tokens) and time, with confetti.
- **Your own stickers**: the default is the bridal (Pianissimo) set. The library has 128 stickers (plus the original-outfit, community, Christmas and New Year sets), and any interaction can use any of them. You can import your own images and voices too.
- **Companion**: edge docking, hiding in full screen, a daily recap, and a water-and-stretch reminder whose interval and "remind me later" time you choose.
- **Fewer interruptions**: one-click "quiet companion" (mute); when locked, clicks pass through her while task animations and reminders carry on.
- **Take it with you**: export GIFs, voices, subtitles, fonts and all settings together and bring them to another computer.

![Selena's expressions for the 16 interactions (bridal outfit)](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/events-bridal.jpg)

## Get started

1. Install and sign in to [DeepSeek Harness](https://www.deepseek.com/harness/). This version was checked on **0.2.1-rc.5**.
2. In Harness's plugin manager, install and enable `dsh-selena`.
3. Click **赛琳娜桌宠 → 下载并安装完整版** (Selena pet → download and install the full version) at the bottom right of the window. Choose Automatic, GitHub or the mirror (for mainland China networks) as the download source.
4. Click **启动桌宠** (start the pet). Right-click the pet → **Settings…**, or click **打开完整设置** (open full settings) in the plugin entry.

Enabling the plugin is all you need; the full package's `dsh-selena-pet` connection plugin is not required. Coming from the full package: export a settings and media ZIP in its "Settings → Save & Migrate", then import it in the same place in the plugin edition.

The [npm package](https://www.npmjs.com/package/dsh-selena) is `dsh-selena`, currently version `1.0.5`. A [community listing request (#494)](https://github.com/polang233/dsh-plugin-index/issues/494) has been submitted. The plugin itself is about 0.3 MB; the first launch downloads about 345 MiB more for the full pet.

Users of the standalone npm CLI can install it into their own non-`desktop` profile, for example:

```powershell
dsh plugin --profile selena add dsh-selena@1.0.7
```

The desktop client manages its `desktop` profile, which the standalone npm CLI cannot change.

## Hiding the setup entry

After the first successful install and launch, the setup panel and the 赛琳娜桌宠 button at the bottom right hide themselves. From then on, start, close, open full settings or update from **Harness Settings → 赛琳娜桌宠**; click **显示部署入口** (show setup entry) to bring the button back. If the pet program is older than the plugin needs, the entry reappears with the update button open. Hiding the entry doesn't close the pet or stop the task-state connection.

Selena's entry button sits a little higher than the Shorekeeper plugin's, so the two don't overlap when both are enabled.

## One window for every setting

Right-click the pet or the tray icon → **Settings…**. One window holds **Font & Size, Interaction Studio, Desktop & Sound, Save & Migrate, Connect DeepSeek, Version & Updates**. You can also click **打开完整设置** in the Harness plugin entry. On Font & Size and Desktop & Sound, each section has a looping preview card that acts out your current settings without touching the real pet.

![Desktop & Sound settings](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/desktop-settings.png)

## Customize everything

| What to do | Where |
| --- | --- |
| Choose a GIF, animated WebP or image for each action | Settings → Interaction Studio → GIF assets |
| Add your own stickers | Import images, or open the asset folder → drop files in → refresh |
| Loop, speed, play once and next state | Interaction Studio → Playback & switching |
| Several voice lines per action at random, each with its own subtitle | Interaction Studio → Voice & paired bubbles |
| Bubble shows only the subtitle of the line playing | Bubble & font → Custom audio + subtitles |
| How often idle lines play; thinking speaks once per task | Interaction Studio → Voice & paired bubbles → Automatic line frequency |
| Fonts, font sizes, bubble width, balance box size, live preview | Settings → Font & Size |
| Show / hide the balance box | The tick box next to the balance box size, or right-click → the item below Refresh balance |
| Completion float, confetti, docking, full-screen hiding, rest reminder, mute, lock, tray icon | Settings → Desktop & Sound |
| Save, import and export media and the portable package | Settings → Save & Migrate |
| Start and quit with Harness; which conversation to follow | Settings → Connect DeepSeek |
| Check for updates, choose the download source | Settings → Version & Updates |

| Choose stickers | Voice lines with paired subtitles |
| --- | --- |
| ![GIF assets: a sticker for each interaction](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/studio-gif.png) | ![Several voice lines per action, each with its subtitle](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/studio-voice.png) |

![Playback & switching: loop, speed, hold and next state](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/studio-playback.png)

Supported: GIF, animated WebP, PNG, JPG/JPEG; audio in WAV, MP3, OGG, FLAC, M4A, AAC; fonts in TTF, OTF, TTC. Two fonts are included: **LXGW WenKai** and **ZCOOL KuaiLe**.

![Font & Size: live preview of the pet, bubble and balance box](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/size-settings.png)

## Companion and reminders

- **Edge docking**: drop her at the left or right edge of the screen. She waits there, then tucks half out of sight after a quiet spell (60 seconds by default, 10–600 adjustable). She comes back out for tasks, reminders, when the pointer reaches her, or when you return after 5+ minutes away.
- **Hide in full screen**: when ticked, she hides during full-screen videos and games and comes back afterwards (off by default).
- **Daily recap**: the first launch each day shows a recap of your last day of use; right-click → 今日小结 (today's recap) shows today's at any time.
- **Water and stretch reminder**: after the set time at the computer (60 minutes by default, 15–240), Selena hands you a cup of milk tea and a reminder card appears. Choose "remind me in N minutes", "got it" or "turn reminders off". Set N in **Settings → Desktop & Sound → Rest reminder → Remind me later**: 1–240 minutes, 30 by default.

![Rest reminder settings: interval and remind-me-later](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/rest-settings.png)

## Mute, lock and balance refresh

- **Quiet companion (mute)**: tick it in the right-click menu to stop the sound at once; untick to get your old volume back.
- **Top lock**: appears when the pointer is over her; click to lock or unlock. Locked, clicks reach the window behind her and she fades while hovered. The lock and the balance box still respond, and task animations and reminders carry on.
- **Balance refresh**: click the balance box and it reads "刷新中…" (refreshing), then the new value. If it fails, it briefly reads "刷新失败" (refresh failed) and keeps the last reading.
- **Sound and tray**: the Windows volume mixer lists her as "赛琳娜 · DeepSeek", so she has her own volume. Click the tray icon to show or hide her.
- **Closing**: right-click → **关闭赛琳娜** (close Selena), or close her from the Harness pet entry.

## Optional features (off by default)

**Settings → 拓展功能** lists the optional features, all off by default. They are not part of the program: each is a separate package, downloaded (and checked against the publisher's signature) only when you install it, and updated or removed on its own. Pick one to read its introduction, demo and developer document (in Chinese), install it, and adjust it on its 设置 tab. When a feature needs another one (the chat model needs the typing bar or voice commands), installing or switching it on asks before turning that one on too.

| Feature | What it does | Document |
| --- | --- | --- |
| 语音指令 (voice commands) | Offline speech recognition on this computer: say 「赛琳娜，摸摸头」 and she reacts. Needs DeepSeek Harness installed and a 230 MB model download | [voice-commands.md](desktop/extensions/voice/docs/voice-commands.md) |
| 外部程序接口 (external program interface) | A local WebSocket / HTTP API on 127.0.0.1: your own program (an LLM chat, GPT-SoVITS, a Claude Code hook…) can make her play audio, show subtitles and act, and receives what you say to her. Each program needs your approval on the pet the first time | [external-interface.md](desktop/extensions/interface/docs/external-interface.md) |
| 打字输入框 (typing bar) | A text box under her that moves with her; what you type goes to the voice command table, the chat model or the external program interface | [chat-input.md](desktop/extensions/typing/docs/chat-input.md) |
| 对话模型 (chat model) | With your own API key (DeepSeek, Gemini or any OpenAI-compatible endpoint) she answers what you type. The conversation is kept on this computer, separate from DeepSeek Harness sessions; usage is billed to your own account | [chat-model.md](desktop/extensions/chat_model/docs/chat-model.md) |

## New beside her

- **峰谷时刻 (peak hours)**: a small dot beside her with a countdown to the next price switch, red while DeepSeek bills peak prices and green off-peak (half price); it can show 峰 / 谷 instead, or sit at the left of the balance box (a click there switches the box between balance and countdown). Hover it for an explanation; set it up in Settings → 桌面与声音 → 峰谷时刻 (on/off in the right-click menu).
- **贴边探头**: the tucked pose at a screen edge has its own picture and line in the interaction studio; by default the mouse-hover ones.

## Updates

The plugin is at **v1.0.5** and so is the full program. By default it checks for new versions at launch and every 6 hours. Change the interval (1–168 hours) or turn it off in **right-click the pet → Settings → Version & Updates**.

<img src="https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/update-bubble.png" width="360" alt="Silent update bubble; the version is an example">

When there is a new version, a silent bubble stays beside her. Click **更新并重启赛琳娜** (update and restart Selena) to download the program update, keep your setup and restart. The update manifest is signed with the publisher's offline key (Ed25519), and nothing installs if the signature is wrong, whether the download comes from GitHub or a third-party mirror. An interrupted download leaves the current version untouched; if installing is interrupted or the new version fails to start, the previous version and settings are restored. See [Updates and recovery (Chinese)](desktop/docs/UPDATES.md).

![Version & Updates settings](https://raw.githubusercontent.com/Doya16/dsh-selena/v1.0.5/desktop/docs/images/updates.png)

## Saving and moving to another computer

Settings save automatically. In **Settings → Save & Migrate**, export a **settings and media pack** (GIFs, audio, subtitles, fonts and settings) or a **portable Windows package** (all of that plus the program). Packs exported by the full package or the Codex edition import directly.

The full pet and your media live in `selena-market/app` in the Harness data folder, outside the plugin's install folder. **Upgrading or uninstalling the plugin doesn't delete them.**

![Save & Migrate](https://raw.githubusercontent.com/Doya16/dsh-selena/07f5438a5e8b9af91aa42aea016895cc85ef5b78/docs/images/save-migrate.png)

## Scope

- For **a local DeepSeek Harness on Windows 10/11 x64**. DeepSeek chat in a web browser, macOS, Linux and remote servers are not supported.
- What the plugin reads, downloads and runs is described in [data and runtime notes (Chinese)](docs/SECURITY.md); what this version was tested on is in the [validation record (Chinese)](docs/VALIDATION.md).
- The full program's download is checked against a pinned SHA-256. The npm package holds only the connection, download and launch entry, about 0.3 MB.

## Credits

Stickers: shared by the **Selena fan QQ group 978621218** (赛琳娜厨子). Thanks to everyone there who made and shared them (original outfit, bridal, DLC, community, Christmas and New Year sets).

Voice lines: Selena (Tempest, Capriccio, Pianissimo) frame voices and event-story voice acting from *Punishing: Gray Raven*. Character art, stickers and original voices belong to their respective rights holders (*Punishing: Gray Raven* © KURO GAMES). This is a fan project and is not affiliated with the official game. The stickers are for personal, non-commercial use only; please don't resell them or distribute them for a fee.

The program code is [MIT](LICENSE). Characters, stickers, voices and fonts follow their own licenses; see [asset credits](CREDITS.txt) and [third-party notes](desktop/THIRD_PARTY.txt).

## Development and checks

The full environment, source commits, build outputs and release checks are in the [build notes (Chinese)](docs/BUILD.md).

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

`desktop/` holds the full program's source and default media; `lib/` is the Harness connection and launch entry. The upstream version is recorded in [UPSTREAM.json](desktop/UPSTREAM.json). Built programs and ZIPs are not committed to Git; they are published as release assets.
