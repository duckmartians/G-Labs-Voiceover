# G-Labs Voiceover: detailed guide

[Back to the README](../README.md) · [duckspace.net/en/voiceover](https://duckspace.net/en/voiceover/)

---

## Sign in (access comes with your G-Labs plan)

**Voiceover is not sold on its own.** It unlocks for **your account with any active paid plan**: G-Labs Studio, Auto Flow / Auto Vibes (Lite or higher), **G-Labs Voice Studio**, **Suno Downloader** or **Flow Music Automation**. The free Basic plan alone does not unlock it. See [plans & tools](https://duckmartians.info).

Click **Sign in with Google** and use the Google account linked to your G-Labs plan - the app opens your system browser to sign in. The license server confirms your plan each time the app opens and keeps re-checking it while the app runs; when the underlying plan expires, the app locks again. The voice-service configuration is delivered only to an entitled session, so **both engines (CapCut and Edge) need an eligible account**.

The app **updates itself** from GitHub Releases: on Windows it downloads the new installer and runs it; on macOS it downloads the new `.dmg` and opens it for you to drag into Applications.

---

## First run

1. **Open the app and sign in with Google** using your account on a paid plan.
2. **Open the Text to speech tab** and paste your script - or **Import file** to load a `.txt` or `.srt`.
3. **Choose how to split** (per sentence, per line, or smart-pack by character count), pick the **CapCut** or **Microsoft Edge** engine and a **voice**.
4. Press **Generate all**. Listen to each segment and regenerate any you don't like.
5. Adjust **speed** and the **pause** between segments if needed, then **Export audio** (MP3), **Export subtitles** (SRT) or **Export bundle** (ZIP with both).

---

## Features

![Main window](screenshots/en/cover.webp)

- **Two engines, one workflow** - switch between **CapCut** and **Microsoft Edge** without changing anything else: same segment table, same settings, same exports. Edge has no quota, so it also serves as the fallback when CapCut throttles.
- **Sentence-aware splitting** - one segment per sentence, per line, or **smart-pack** to a character budget; every segment generates, replays, regenerates and downloads on its own.
- **Import .txt / .srt** - an SRT import keeps each cue's timing, and **"fit to subtitle timing"** speeds up any line longer than its cue (speed-up only, capped at 1.8×) so the merged audio follows the subtitle timeline.
- **Dialogue mode** - write `<Name> line` per line, assign a voice per character, and the whole conversation generates in one run; the SRT keeps the speaker names.
- **Speed & pause without regenerating** - the speed and silence-gap sliders re-merge locally: no new service calls, no quota spent.
- **Exports** - merged MP3, SRT, or both in a ZIP. File names carry an index, the first words and a timestamp, so a new export never overwrites an earlier one.
- **Voice preview** - every voice has a bundled sample to hear before generating; multilingual voices have one per language.
- **Proxy pool** - paste proxies in many formats; CapCut/Edge requests rotate through them, with a re-check that detects the proxy type and flags dead ones.
- **Webhook API** (opt-in) - a local HTTP server that scripts and AI agents can drive (see below).
- **Remembers your work** - script draft, segment table, chosen voice, speed, pause, favourites, UI zoom, language and the open tab survive a relaunch.
- **Whole-UI zoom** (70-140%) in the title bar, with real reflow.
- **ffmpeg bundled** - nothing else to install, no GPU needed.
- **11 interface languages** - Tiếng Việt, English, हिन्दी, Türkçe, Português, 简体中文, اردو (right-to-left), বাংলা, Русский, Español, ไทย.

### Which engine should I use?

| | CapCut | Microsoft Edge |
|---|---|---|
| Voices | 121 | **322** across 142 languages/locales |
| Quota | limited per session | none |
| Best for | the signature CapCut sound | volume work, rare languages |

Some CapCut voices are one **multilingual** model rather than a native speaker - they carry a 🌐 marker because they read with a slight accent outside their primary language. Native voices sound natural; the marker lets you choose knowingly.

---

## Pages

### 🔊 Text to speech

![Text to speech](screenshots/en/main.webp)

The main workspace. Paste or import a script, choose the split mode, engine and voice, then **Generate all**. Each row of the segment table can be played, regenerated and downloaded on its own. With an imported SRT, turn on **fit to subtitle timing** to keep every line on its original cue. The **Play all & export** panel plays the merged result and exports MP3, SRT or a ZIP bundle.

### 💬 Dialogue

![Dialogue](screenshots/en/dialogue.webp)

Write a conversation as `<Name> line`, one per line, and assign a voice to each character. The whole dialogue is generated in one run with a different voice per block, and the exported SRT keeps each speaker's name.

### 🎙 Voices

![Voices](screenshots/en/voices.webp)

The voice catalog - 322 Edge voices and 121 CapCut voices. Preview each voice from its bundled sample and mark favourites; multilingual CapCut voices carry the 🌐 marker.

### 🕘 History

![History](screenshots/en/history.webp)

Every generation is saved automatically for the current session, searchable by content, and reloads into the tab it came from.

### ⚙️ Settings - proxy pool

![Proxy pool](screenshots/04-proxy.png)

Paste proxies in any format (`host:port:user:pass`, `user:pass@host:port`, `socks5://…`, IPv6) into a saved list; CapCut/Edge requests rotate through it round-robin. **Re-check** probes each proxy, auto-detects its type (HTTP / SOCKS4 / SOCKS5) and flags the dead ones so you can remove them in one click. Passwords are masked in the list.

### 🌐 Webhook API

![Webhook API](screenshots/en/webhook.webp)

Turn Voiceover into a local automation server. The tab has the same blocks as G-Labs Studio:

- **Server Control**: IP (`127.0.0.1` = this computer only, `0.0.0.0` or a LAN IP = other machines on your network), port (default `8788`), URL with a copy button, **Start Server** / **Stop Server**, and **Auto-start server when app launches**. IP and port are locked while the server runs.
- **API Key**: send it as the `X-API-Key` header (or `Authorization: Bearer`). **Generate** makes a new key and the old one stops working at once; **Copy** copies it.
- **Result storage**: audio made through the webhook is saved in its own folder (`<save folder>/audio`), with disk usage, auto-delete for files older than 1 / 3 / 7 / 14 / 30 days and a **Clean up** button that only touches that subfolder.
- **Quick Start Guide**: 5 steps from getting a key to downloading the result, plus an **Open the webhook documentation** button to hand to an AI agent.

Start the server, then call it from your own tools:

```bash
curl -X POST http://127.0.0.1:8788/api/tts \
  -H "X-API-Key: <key from the panel>" -H "Content-Type: application/json" \
  -d '{"provider":"edge","text":"Xin chào","voice":"vi-VN-HoaiMyNeural","srt":true}'
# → { "task_id": "…" }  → poll GET /api/status/{id}  → download from /api/files
```

Submit `text` or a `segments` array and get one merged `master.mp3` (plus per-segment files and an SRT on request). Auth is a per-install API key generated by the app; generation only runs while your account is entitled; the server binds to `127.0.0.1` unless you open it to your LAN. The complete reference - every endpoint, body field and response shape - is in **[WEBHOOK.md](../WEBHOOK.md)**, written so an AI agent can integrate from it directly.

### 🌍 Right-to-left interface

![Urdu interface](screenshots/06-rtl-urdu.png)

The interface switches between 11 languages; Urdu (اردو) uses a full right-to-left layout.
