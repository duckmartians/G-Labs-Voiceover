<h1 align="center">G-Labs Voiceover: Scripts to MP3 voiceovers with SRT subtitles</h1>

<p align="center"><b>Paste a script, pick a CapCut or Microsoft Edge voice, and get one merged MP3 with a timing-accurate SRT.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/G-Labs-Voiceover/releases/latest/download/G-Labs-Voiceover-setup.exe"><img alt="G-Labs Voiceover: Download Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/G-Labs-Voiceover/releases/latest/download/G-Labs-Voiceover-mac-arm64.dmg"><img alt="G-Labs Voiceover: Download Mac Apple Silicon" src="https://img.shields.io/badge/Download-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/voiceover/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/voiceover/"><img alt="G-Labs Voiceover - Scripts to MP3 voiceovers with SRT subtitles" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Turn scripts into MP3 voiceovers with 121 CapCut and 322 Microsoft Edge voices: auto sentence splitting, SRT export, fit to existing subtitles, multi-voice dialogue, Webhook API.

**Full guide, screenshots and videos: [duckspace.net/en/voiceover](https://duckspace.net/en/voiceover/)**

---

## Get started

### Download

Download the latest version from **[Releases](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest)** and pick the file for your machine:

| Your machine | Download file | Note |
|---|---|---|
| 🪟 **Windows (64-bit)** | [`G-Labs-Voiceover-setup.exe`](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest/download/G-Labs-Voiceover-setup.exe) | Installer |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4)** | [`G-Labs-Voiceover-mac-arm64.dmg`](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest/download/G-Labs-Voiceover-mac-arm64.dmg) | Apple Silicon only |

> There is **no Intel Mac build** - the `arm64` file will not open on an Intel Mac.

### Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Open the **`G-Labs-Voiceover-setup.exe`** file you downloaded.
2. The installer is digitally signed by **DUCKMARTIANS**. If **"Windows protected your PC"** (SmartScreen) still appears for a brand-new version, check that the publisher shows DUCKMARTIANS, then click **More info** → **Run anyway**.
3. The installer runs on its own (no admin rights, no folder to pick): it installs for your user account, creates **Start Menu** and **Desktop** shortcuts and opens the app when it finishes.
4. Open **G-Labs Voiceover** from the Start Menu or the Desktop shortcut.

</details>

<details open>
<summary><b>🍎 On macOS</b></summary>

1. Open the **`.dmg`** you downloaded, then **drag the G-Labs Voiceover icon onto the Applications folder**.
2. In **Applications**, **right-click** (or Control-click) **G-Labs Voiceover** → **Open** → click **Open** again in the confirmation box. *(The app is not signed by Apple, so you must open it this way the **first time**; after that it opens like any other app.)*
3. If macOS says the app **"is damaged / can't be opened"** or there is no Open button, open **Terminal**, paste this and press Enter:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Voiceover.app"
   ```
   Then open the app again.

</details>

### First steps

1. **Sign in** - Sign in with Google using your account on a paid plan - the app opens your system browser to sign in.
2. **Paste the script** - Paste text or import `.txt` / `.srt`, choose how to split sentences and the CapCut or Edge engine, then pick a voice.
3. **Generate &amp; export** - Hit generate, listen to each segment, redo the ones you don’t like, then Export voiceover, Export subtitles or Export all.

---

## Features

The pictures show the Vietnamese interface; the app has 11 interface languages.

### Text to speech - two engines, one workflow

Switch CapCut ↔ Edge with one click, keeping the same segment table and settings. Split by sentence, by line or smart-merge by character count; every segment can be generated, played, redone and downloaded on its own. Import an SRT and turn on "fit to subtitle timing", and any line longer than its cue is sped up just enough (speed-up only, max 1.8×). Changing the speed or pauses re-merges locally - no new service calls, no quota used.

<img alt="G-Labs Voiceover: Text to speech - two engines, one workflow" src="docs/screenshots/en/main.webp" width="760">

### Multi-voice dialogue

Write each line as `&lt;Name&gt; line`, assign one voice per character, and the whole dialogue is generated in one run; the SRT keeps the character names.

<img alt="G-Labs Voiceover: Multi-voice dialogue" src="docs/screenshots/en/dialogue.webp" width="760">

### Voice library

322 Edge voices and 121 CapCut voices, with samples to preview before spending quota, plus favorites. Multilingual CapCut voices carry a 🌐 tag so you know they sound slightly accented outside their native language.

<img alt="G-Labs Voiceover: Voice library" src="docs/screenshots/en/voices.webp" width="760">

### Generation history

Every run is saved automatically, searchable by content, and reloads into the tab it came from. Your script, chosen voice, speed, pauses and zoom level all survive an app restart.

<img alt="G-Labs Voiceover: Generation history" src="docs/screenshots/en/history.webp" width="760">

### Webhook API

A local HTTP server (default `127.0.0.1:8788`) with an auto-generated API key, so scripts, automation tools or AI agents can submit text or a whole multi-segment script and download the merged `master.mp3`, plus SRT if requested. [Story Machine](https://duckspace.net/en/story-machine/) uses it for narration.

<img alt="G-Labs Voiceover: Webhook API" src="docs/screenshots/en/webhook.webp" width="760">

---

## Included with any paid plan

Voiceover is not sold on its own. It opens for an account with **any active paid plan**: Plus / Max of G-Labs Studio, Lite or higher of the Auto Flow / Auto Vibes extensions, **G-Labs Voice Studio**, **Suno Downloader** or **Flow Music Automation**. The free Basic plan alone does not unlock it.

- Sign in with Google using your own account
- The license server re-checks access each time the app opens
- No GPU, no model downloads
- The app only locks once every paid plan on your account has expired

---

## Requirements and details

| | |
|---|---|
| **Operating system** | Windows x64 · macOS Apple Silicon |
| **Network** | Internet required - voices are generated on CapCut / Microsoft servers |
| **Bundled** | FFmpeg - nothing extra to install |
| **Interface languages** | 11 languages, including English and Vietnamese; UI zoom 70-140% |
| **Version** | [See the latest release on GitHub](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest) · the app updates itself |
| **Install note** | On Windows the installer is digitally signed by DUCKMARTIANS (if SmartScreen still appears for a new version, click *More info → Run anyway*); on macOS right-click → *Open*, or run `xattr -dr com.apple.quarantine "/Applications/G-Labs Voiceover.app"`. |

---

## Where your data lives

| What | macOS | Windows |
|---|---|---|
| Settings, script draft, proxy list, webhook key (`prefs.json`), sign-in session and device ID | `~/Library/Application Support/G-Labs Voiceover` | `%APPDATA%\G-Labs Voiceover` |
| Webhook output files (change it in the Webhook API tab, **Result storage**) | `~/Documents/G-Labs Voiceover/output/webhook/audio` | `%USERPROFILE%\Documents\G-Labs Voiceover\output\webhook\audio` |

Your text is sent to the CapCut or Microsoft Edge voice service (through your proxies if configured) to be spoken. The G-Labs license server is used only to sign in and check access.

---

## Troubleshooting

**"Account not eligible" after signing in** - the account has no active paid plan of any kind. Buy or renew a plan, then press **Try again**.

**"Can't reach the server"** - the app could not contact the license server. Check your connection and press **Try again**.

**"Device limit reached for this account"** - the account has reached the number of devices the license server allows.

**CapCut stops generating or says the quota is used up** - CapCut limits requests per session. Switch the engine to **Microsoft Edge** (no quota), or add proxies in **Settings**.

**Windows shows "Windows protected your PC"** - the installer is digitally signed by DUCKMARTIANS, but SmartScreen can still warn about a version that was just released. Check that the publisher is DUCKMARTIANS, then click **More info → Run anyway**.

**macOS says the app is damaged / can't be opened** - it is not signed by Apple. Right-click → **Open** the first time, or run `xattr -dr com.apple.quarantine "/Applications/G-Labs Voiceover.app"`.

**An update didn't install** - download the latest version manually from [Releases](https://github.com/duckmartians/G-Labs-Voiceover/releases/latest).

---

## FAQ

**How do I get Voiceover?**<br>
It is not sold separately. Buy any paid plan ([G-Labs Studio](https://duckspace.net/en/g-labs-studio/), Auto Flow / Auto Vibes, [G-Labs Voice Studio](https://duckspace.net/en/voice-studio/), [Suno Downloader](https://duckspace.net/en/suno-downloader/) or [Flow Music Automation](https://duckspace.net/en/flow-music-automation/)), then sign in to Voiceover with the same Google account.

**Should I use CapCut or Edge?**<br>
Edge: 322 voices, 142 languages/locales, no usage limit - best for volume and rare languages. CapCut: 121 voices with the signature CapCut sound, but a per-session quota.

**Will the subtitles match my video?**<br>
Import your original SRT and turn on "fit to subtitle timing": each line keeps its timestamp, and any line longer than its cue is sped up just enough (max 1.8×) so the merged MP3 follows the subtitle timeline.

**Do I have to regenerate to change speed?**<br>
No. Speed and the pause between segments are re-merged locally, without calling the voice service again.

**Do I need a graphics card?**<br>
No. The app runs no AI model locally; you only need Internet.

**Where does my text go?**<br>
To the CapCut or Microsoft Edge voice service. Settings, scripts and history stay on your computer; the G-Labs license server is only used to sign in and check access. See the [Privacy Policy](https://duckspace.net/privacy.html#en).

**Is the webhook exposed to the network?**<br>
By default it listens on `127.0.0.1` only and requires the API key; it only runs while your account has access. Opening it to your LAN is up to you.

**Can I get a refund?**<br>
Voiceover comes with the plan you bought, so refunds apply to that plan: within the first 24 hours after payment. Details in the [Refund Policy](https://duckspace.net/refunds.html#en) and [Terms](https://duckspace.net/terms.html#en).

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip
- [Webhook API reference](WEBHOOK.md)

---

## More tools

- [G-Labs Studio](https://duckspace.net/en/g-labs-studio/)
- [G-Labs Voice Studio](https://duckspace.net/en/voice-studio/)
- [G-Labs Story Machine](https://duckspace.net/en/story-machine/)
- [Auto Flow](https://duckspace.net/en/auto-flow/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>G-Labs Voiceover is an independent tool, not affiliated with, sponsored or endorsed by ByteDance (CapCut) or Microsoft. CapCut, Microsoft and Edge are trademarks of their respective owners. Third-party voice services may change or limit access at any time; you are responsible for complying with each service’s terms.</sub>
