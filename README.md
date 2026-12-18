<p align="center">
  <a href="media/hero.png"><img src="media/hero.png" alt="Pixel Banban, a cat who turns everyday moments into little stories. Calico Banban and her little toys." width="610"></a>
</p>

<p align="center">
  <a href="https://github.com/yuzhang-zhong/banban-desktop-releases/releases/latest"><img src="https://img.shields.io/github/v/release/yuzhang-zhong/banban-desktop-releases?style=flat-square&label=release&color=ad7045" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-6b7e67?style=flat-square" alt="Windows 10 and Windows 11">
  <img src="https://img.shields.io/badge/architecture-x64-847264?style=flat-square" alt="64-bit x64 installer">
</p>

<a id="像素斑斑--windows-桌宠"></a>
<h1 align="center">Pixel Banban · 像素斑斑</h1>

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
<strong>Make a little room on your desktop. Banban would like to move in.</strong><br>
A pixel-art calico cat for Windows 10 and 11 who walks along the bottom of your screen, naps, grooms, climbs window edges, and plays with toys.<br>
Most of the time she goes about her day; now and then a small everyday story finds her and invites you to choose what happens next.
</p>

<p align="center">
  <a href="https://github.com/yuzhang-zhong/banban-desktop-releases/releases/latest"><strong>Download the Windows installer →</strong></a>
  &nbsp; · &nbsp;
  <a href="docs/USER-GUIDE.md">Start playing with her</a>
  &nbsp; · &nbsp;
  <a href="docs/FAQ.md">FAQ</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/yuzhang-zhong/banban-desktop-releases/issues/new/choose">Report a problem</a>
</p>

<p align="center">
  <a href="#下载安装">Download and install</a> ·
  <a href="#日常陪伴">Everyday company</a> ·
  <a href="#玩具互动">Playing with toys</a> ·
  <a href="#故事与回忆">Stories and memories</a> ·
  <a href="#更新与存档">Updates and saves</a> ·
  <a href="#隐私与安全">Privacy and safety</a> ·
  <a href="#文档与反馈">Guides and feedback</a>
</p>

This repository hosts Pixel Banban's Windows installers, update metadata, guides, and preview media. The app source code and personal save files live elsewhere. Menu labels below keep the app's Chinese names with English translations in parentheses.

[Meet Pixel Banban](https://yuzhang-zhong.github.io/banban-desktop-releases/#exhibit) · [Choose the Windows installer](https://yuzhang-zhong.github.io/banban-desktop-releases/#start)

[How is yarn different from a ball?](https://yuzhang-zhong.github.io/banban-desktop-releases/#yarn) Right-click the pixel calico and open the play menu. Drag the yarn along the floor. For the soft ball, flick and release. A small change of direction gives you a better view of Banban tracking the toy.

<a id="下载安装"></a>

## Download and install

| Download | Details |
| --- | --- |
| **[Download Banban-Setup-0.7.42.exe](https://github.com/yuzhang-zhong/banban-desktop-releases/releases/download/v0.7.42/Banban-Setup-0.7.42.exe)** | Windows 10 / 11 · x64 (64-bit) installer |
| [Latest release](https://github.com/yuzhang-zhong/banban-desktop-releases/releases/latest) | Newer installers, release assets, and notes |
| [What's new in 0.7.42](https://github.com/yuzhang-zhong/banban-desktop-releases/releases/tag/v0.7.42) · [All releases](https://github.com/yuzhang-zhong/banban-desktop-releases/releases) | Changelog and past versions |

<a id="三步把斑斑接到桌面"></a>

### Bring Banban home in three steps

1. Download the `.exe` installer above, or look for `Banban-Setup-版本.exe` under assets on the latest release page (`版本` is the version number). `.blockmap` and `latest.yml` are strictly for auto-updates, and GitHub's auto-generated "Source code" zips are not installers.
2. Run the setup wizard and launch Banban. Supports Windows 10 / 11 on x64; there are no official macOS, Linux, or mobile packages yet.
3. Right-click Banban to open `陪她玩` (Play with her) or `小设置` (Small settings). If she wanders out of sight, click her system-tray icon (check the hidden-icons overflow if needed) or pick `回到角落` (Return to the corner) in `小设置`.

> **Before installing:** The installer does not have a Windows code-signing certificate yet, so SmartScreen may show `Windows 已保护你的电脑` (Windows protected your PC). Confirm the file came from an official Release in this repo before choosing to run it; leave your antivirus on. Auto-updates do not imply Windows code signing.

<a id="第一次见面先试这几个动作"></a>

### A few things to try when you first meet

| What you want to do | Where to start |
| --- | --- |
| Move Banban / give her a pat | Drag her body or tap her head. Move slowly if she is asleep. |
| Play with a toy | Right-click → `陪她玩` (Play with her), then handle the toy that appears at the desktop edge. |
| Let her rest or stay quiet | Right-click → `小睡一会儿` (Nap for a while). For continuous sleep, enable it from the tray icon's right-click menu. |
| End continuous sleep | Right-click Banban → **`关闭持续睡觉`** (Turn off continuous sleep) to resume her routine. |
| Change size or story pace | Right-click → `小设置` (Small settings) → `大小 / 剧情节奏` (Size / Story pace). |
| Read memories and endings | Double-click her body, or right-click → `小设置` (Small settings) → `口袋回忆册` (Pocket memory book). |
| Quit | Right-click → `退出斑斑` (Quit Banban). |

<a id="日常陪伴"></a>

## Everyday company

<a id="小小一只也有自己的生活"></a>

### A little cat with a life of her own

Banban strolls along the bottom of your screen, pauses to look around or groom herself, and curls up for a nap. Move her aside whenever you need the space, or pull out a toy to see if she feels like playing. Small thought bubbles stay right beside her, with no big window hanging open between stories.

<p align="center"><a href="media/daily-motion.gif"><img src="media/daily-motion.gif" alt="Actual running demo: Banban moves from her everyday actions into a walk along the desktop's edge." width="350"></a></p>

| Company at your own pace | A cat's little moods | Stories that take their time |
| --- | --- | --- |
| Transparent pet with no taskbar button; menus open beside her. | She may watch, hesitate, give chase, or only glance over. | New encounters arrive every 3 hours by default, adjustable to 1 hour or 30 minutes. |
| Turn on continuous sleep whenever you need quiet focus. | Energy, sleepiness, closeness, and recent play shape her mood. | Tuck a story away and pick it up later; memories stay on your PC. |

<p align="center"><a href="media/sprite-gallery.png"><img src="media/sprite-gallery.png" alt="Actual 0.7.38 character assets: calico Banban walking, watching, stretching, grooming, playing, and sleeping." width="512"></a></p>

> The GIFs and story frames come from an isolated demo with no personal desktop or save files. Cover, sprite gallery, and toy guide use real **0.7.38** assets; check the [release history](https://github.com/yuzhang-zhong/banban-desktop-releases/releases) for newer fixes. The preview backgrounds and callout labels are not part of the app.

Window edges can be little adventures too. Turn on `小设置 → 爬前台窗口边` (Small settings → Climb foreground window edges) and she may walk over and climb the border of an eligible foreground window. Position, timing, and a safe landing all count, so not every app window is climbable. That toggle controls foreground windows only; exploring the left and right edges of your monitor is a separate routine.

<a id="玩具互动"></a>

## Playing with toys

<a id="各有玩法回应也不只有一种"></a>

### Different toys, different ways to play

Select a toy and it lands at the desktop edge ready for you to handle. You can jump in while Banban is playing on her own, and picking a new toy puts the last one away first.

<table>
  <tr>
    <td width="50%"><a href="media/toy-motion.gif"><img src="media/toy-motion.gif" alt="Actual running demo: after a toy is moved, Banban watches and comes closer to respond." width="350"></a></td>
    <td width="50%"><a href="media/sleep-motion.gif"><img src="media/sleep-motion.gif" alt="Actual running demo: sleeping Banban keeps breathing gently as she is moved with care." width="350"></a></td>
  </tr>
  <tr>
    <td><strong>Play for a little while</strong><br>She spots the toy first, then walks over, makes contact, and reacts. No promise she brings it back every time.</td>
    <td><strong>Gently, she is asleep</strong><br>Drag slowly and she keeps dozing; hasty moves jostle her, and a sudden yank wakes her up.</td>
  </tr>
</table>

<p align="center"><a href="media/toy-guide.png"><img src="media/toy-guide.png" alt="Seven toys and four kinds of interaction: toss the soft ball, paper ball, or cloth mouse; drag yarn along the ground; gently shake the feather or bell; set the snuffle mat nearby." width="474"></a></p>

| Toy | What you do | How she might respond |
| --- | --- | --- |
| Soft ball | Hold, flick, and release to toss gently; hold still before releasing to set it down. | Bring it back, keep batting it around, knock it away, or ignore it for now. |
| Paper ball | Flick to toss gently, or pause before releasing to set it down. | Give it a short roll, tap it lightly, or just watch. |
| Cloth mouse | Toss gently, set it down, or drag it along the floor in short stops and starts. | Crouch low, wait for an opening, then creep closer and pounce. |
| Ball of yarn | Hold and draw it slowly across the bottom edge instead of throwing it. | Follow the loose thread, reach a paw out, or guard the strand. |
| Feather wand | Hold and sway softly side to side. | Track it with her eyes before deciding to bat; when held high, she watches first. |
| Little bell | Hold and give a few gentle shakes. | Tilt an ear toward the chime, then decide whether to walk over. |
| Snuffle mat | Set it down nearby and give her a quiet moment. | Walk over and sniff out three treats one by one, making real contact for each. |

Moving the snuffle mat mid-search interrupts her, and picking it up does not auto-refill it; refill an empty mat from the toy menu. Each toy tracks familiarity and short-term boredom, so spamming a toy does not make her keener, and bringing out a toy will not force her awake.

For example, suppose you toss the soft ball right after Banban wakes up. The ball lands, she tracks it, and then decides whether to head over. When rested, she may pounce and carry it back; when groggy, she may only stare. Tossing it over and over rarely helps. Cats need downtime too.

[Read the full guide to toys, dragging, and sleep →](docs/USER-GUIDE.md)

<a id="故事与回忆"></a>

## Stories and memories

<a id="留给一起待过的时间"></a>

### Time spent together

Encounters pace themselves with real waiting time: **3 hours** by default, or **1 hour / 30 minutes** in `小设置` (Small settings). If an encounter comes due while she is sleeping, playing, or you are still reading the previous one, it waits until you are both free.

Right-click to open a due encounter or resume a story you set aside. That never skips the cooldown for a brand-new encounter, while choices within the same story continue immediately.

<p align="center"><a href="media/story-preview.png"><img src="media/story-preview.png" alt="Four choices in the ginkgo-leaf story demo: press gently and let go, follow the leaf in circles, sniff the leaf and its stem, or turn to look elsewhere." width="415"></a></p>

Suppose a ginkgo leaf settles by her paw. Pick `轻按一下，再松开` (Press gently, then let go), and she studies it, taps lightly, and pulls her paw back:

> The leaf stops beneath her paw pad. Banban lets go, waits for the wind to nudge it away a little, then tilts her head to see whether it is still moving.

After that choice, you can even wave that same leaf to keep playing together. Little keepsakes from stories sometimes stay right on your desk as props.

```mermaid
flowchart TD
    A["Walk · watch · nap"] --> B("Wait over · free right now?")
    B -- "Not yet / busy" --> A
    B -- "Ready for a story" --> C["Encounter → choice → memory"]
    C --> D("Experiences and prerequisites met?")
    D -- "Still on the way" --> A
    D -- "Reached naturally" --> E["Ending window · keep exploring"]
    E --> A
    classDef warm fill:#FAF7EF,stroke:#C7AF91,color:#44372D;
    class A,B,C,D,E warm;
```

Endings unlock naturally from your shared experiences and prerequisites. Each opens in its own ending window and lets you keep exploring afterward, while **`口袋回忆册`** (Pocket memory book) stores your 30 latest experiences and collected endings.

Curious why she skipped the ball, why right-click still shows a wait, or how gently you have to drag her while sleeping? See [behavior and story examples](docs/BEHAVIOR.md) (spoiler-free on endings).

<a id="更新与存档"></a>

## Updates and saves

Installed builds have supported GitHub auto-updates since **0.7.38**. Older versions, portable builds, and extracted zips need one manual install of a newer `.exe` first.

Banban checks for updates roughly 45 seconds after launch, then every 6 hours, downloading new releases quietly in the background. When ready, pick `小设置 → 重启更新` (Small settings → Restart to update) to save her memories and install:

```text
Check ~45s after launch → Check every 6 hours → Download update in background
                                                       ↓
                   Small settings: Restart to update → Save memories → Install
```

- Check manually anytime via **right-click → `小设置 → 检查更新`** (Small settings → Check for updates).
- A small prompt appears once the download completes, letting you decide when to restart; quitting normally never forces an install.
- Memories save before installation starts, and updates abort if saving or download verification fails.
- Progress and memories live locally in `%APPDATA%\banban-desktop-pet` with local backups. **Local saves do not cloud-sync across PCs.**
- To back up or migrate PCs, quit normally and copy the entire save folder (never overwrite while Banban is running). Copying only the installer starts a fresh save.
- Daily play needs no account or continuous internet; if GitHub is unreachable, keep playing and check for updates later.

[Installation, moving saves, and common questions →](docs/FAQ.md) · [Versions and release notes →](https://github.com/yuzhang-zhong/banban-desktop-releases/releases)

<a id="隐私与安全"></a>

## Privacy and safety

- Memories stay on your computer, with no account login and no cloud sync. Save files hold your play history, and you do not need to attach the full file when reporting bugs.
- Window climbing reads only window position, size, visibility, and a window ID, never window titles, screen pixels, keystrokes, or document contents, and can be switched off in `小设置`.
- Bubbles and encounters run locally from built-in content and state rules; network access is only for GitHub update checks and downloads.
- The installer is not Windows code-signed yet. If antivirus software flags a specific threat name or blocks installation, open an Issue with the message text, version, and download link instead of turning protection off.

<a id="文档与反馈"></a>

## Guides and feedback

| What you want to know | Where to look |
| --- | --- |
| Toys, dragging, sleep, menus, and keyboard controls | [User guide](docs/USER-GUIDE.md) |
| Why she does not chase a ball, or why a story is still waiting | [Behavior and story examples](docs/BEHAVIOR.md) |
| Downloads, SmartScreen, failed updates, and moving saves | [FAQ](docs/FAQ.md) |
| Changes and installation assets for each version | [Release history](https://github.com/yuzhang-zhong/banban-desktop-releases/releases) |
| Problems while playing, or ideas for little everyday moments | [Choose a feedback template](https://github.com/yuzhang-zhong/banban-desktop-releases/issues/new/choose) |

> **Documentation version:** The three guides reflect **0.7.38**. **Starting in 0.7.39, the `同步记忆` (Sync memories) menu item was removed** while automatic local saves and backups remain active. Follow the live interface and release notes where menus differ; `同步记忆` in older docs never meant cloud sync.

Spot a glitchy animation, odd toy reaction, or story bug? Please [open an issue](https://github.com/yuzhang-zhong/banban-desktop-releases/issues/new/choose) with your Banban version, Windows version, what you did right before, what happened instead, and whether it repeats reliably (plus a cropped screenshot or short clip with personal info hidden if helpful).

<a id="关于展示素材"></a>

### About the presentation media

The cover and gallery use real sprites and toy art (see version stamps on each image), and GIFs capture live runs. Demo backgrounds exist only so the transparent pet stays visible; installing the app never changes your desktop wallpaper.

<p align="center"><sub>You do not have to keep her busy. One more cat at the edge of your desk can simply mean a little more everyday company.</sub></p>

## FAQ

**Is this the app's source code?**
No. This repository hosts the Windows installers, auto-update metadata, guides, and preview media. The app source code and personal save files are not stored here.

**Which file do I download, and does it run on macOS?**
Download `Banban-Setup-<version>.exe` from the latest release; it is a Windows 10 / 11 x64 installer. The `.blockmap` and `latest.yml` files are only for auto-updates, and there are no macOS, Linux, or mobile packages yet.

**Why does Windows SmartScreen warn me?**
The installer is not Windows code-signed yet, so SmartScreen may show `Windows 已保护你的电脑` (Windows protected your PC). Confirm the file came from an official Release in this repository before running it, and leave your antivirus on.

**Will she get in the way while I work or record my screen?**
She has no taskbar button and her bubbles stay beside her. Turn on continuous sleep from the tray icon's right-click menu to keep her asleep, and right-click her → `关闭持续睡觉` (Turn off continuous sleep) to wake her.

**Does window climbing read my screen?**
No. It reads only window position, size, visibility, and a window ID, never window titles, screen pixels, keystrokes, or document contents. You can switch it off in `小设置` (Small settings).

**Where are my saves, and do they sync to the cloud?**
Progress and memories live in `%APPDATA%\banban-desktop-pet` with local backups, and they do not sync between PCs. To move to a new PC, quit Banban normally and copy the whole folder.

The [full FAQ](docs/FAQ.md) (in Chinese) covers updates, failed installs, and more.

## Related projects

- [FriesCraft](https://github.com/yuzhang-zhong/mcd-fries-architect): Stack French fries and nuggets in a 3D physics browser game and try to hold a tower in the wind.
- [Dream of the Red Chamber Emotional Landscape](https://github.com/yuzhang-zhong/Dream-of-the-Red-Chamber-Emotional-Map): Reread *Dream of the Red Chamber* through Grand View Garden's spaces, moods, and character paths across all 120 chapters.
- [Passage of Meaning (词渡)](https://github.com/yuzhang-zhong/passage-of-meaning): Trace how Chinese words shifted across centuries through dated citations and textbook essays.
- [MovieCompanion.skill](https://github.com/yuzhang-zhong/MovieCompanion.skill): Spoiler-free movie watch-along assistant synced to subtitle timestamps.
