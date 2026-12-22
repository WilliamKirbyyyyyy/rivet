<p align="center"><img src="docs/rivet-icon.png" width="96" height="96" alt="RIVET logo"></p>

# RIVET

**Free Windows system manager with an on-device AI assistant: startup manager, PC cleanup, Recall and Copilot switches, no telemetry.**

RIVET is a Windows 10 and 11 app by Kirby Systems. It shows what your PC is doing, explains it in plain English, and lets you change it safely: every change is previewed before it runs and written to a history, and most changes can be undone, even after a restart.

- Get it: [Microsoft Store](https://apps.microsoft.com/detail/9nvh0c7jzk0m) (the only official download)
- Website: [get-rivet.com](https://get-rivet.com/)
- Current version: 3.8.0, released 18 December 2026

This repository holds RIVET's public documentation, changelog, privacy notes and issue tracker. RIVET itself is closed source, so there is no source code here and no download other than the Store link.

## Screenshots

All screenshots are taken in RIVET's demo mode, which shows a made-up PC, in the default Chrome theme.

| Overview | Checkup |
| --- | --- |
| ![RIVET overview: processor, memory, graphics, disk, network and uptime](docs/screenshots/01-overview.png) | ![RIVET checkup results: space to recover, startup apps flagged, last boot time](docs/screenshots/02-checkup.png) |
| **Startup manager** | **Ask RIVET** |
| ![RIVET startup manager listing startup apps with their measured impact](docs/screenshots/03-startup.png) | ![Ask RIVET answering "Why is my PC slow?" with the readings behind the answer](docs/screenshots/04-ask-rivet.png) |
| **Tweaks: Windows AI features** | |
| ![RIVET Tweaks with the Windows AI feature switches for Recall, Click to Do and Paint](docs/screenshots/05-tweaks-windows-ai.png) | |

## Features

**See what your PC is doing**
- A live overview of processor, memory, graphics, disk and network.
- Processes and services grouped by app and explained in plain English, with a safety rating and a signature check, so you know what is safe to stop before you touch it.
- RIVET will not end Windows' own processes and services, RIVET itself, or anything its library marks as do-not-touch, and it says why.

**Startup manager**
- Turn startup apps off, or delay them so Windows signs in faster.
- Each startup app shows its measured boot impact.

**Cleanup**
- Free up space from an itemised list of temporary files and caches, with the size of every row shown before anything is deleted.
- Cleanup works from a fixed list of locations. It never touches your documents.

**Checkup**
- A 30-second checkup that shows what is slowing your PC, with the evidence behind every finding.

**Tweaks, including Windows AI switches**
- Buried Windows settings in one panel, in plain English.
- Switches for Windows AI features: Recall, Recall snapshots, Click to Do, the Microsoft Copilot app, the legacy Copilot pane, and Paint's Image Creator, Cocreator and generative fill.
- Each switch shows whether the feature is on, off, managed by your organisation, or not on this PC.

**After a Windows update**
- RIVET lists what the last Windows update changed among the settings, startup entries, services, scheduled tasks and Store apps it watches, including the Windows AI switches, and lets you put changes back.
- Guard (Pro) re-applies the choices you protect when an update resets them.

**History and undo**
- Every change is previewed first and written to History.
- Windows settings, startup apps and service start types can be undone even after a restart. Before putting a value back, RIVET checks it is still what RIVET left.
- Cleanup and ending a process cannot be undone, and RIVET says so before you confirm.

**Ask RIVET and Spark**
- Ask about your PC in plain language. Answers are built from readings RIVET takes itself, and any fix is shown as a preview first. After the trial, Free gets 3 answers a day, resetting at local midnight. Pro is unlimited.
- Spark, Ask RIVET's character, comes up over any app with Ctrl+Alt+Space.
- The model (Qwen3 on llama.cpp) runs on your own PC: no account, no cloud. RIVET recommends a size for your PC, from 0.48 GB to 5.03 GB, downloaded once and only when you choose, or you can use a GGUF model file you already have. If Ollama or Foundry Local already runs on your PC, RIVET can use it instead, over loopback only.

**Your language, your look**
- 10 languages, following your Windows display language: English, German, French, Spanish, Portuguese (Brazil), Italian, Polish, Japanese, Chinese (Simplified) and Korean.
- 8 themes, including Fluent with Windows 11 Mica, Swiss, Brutalist and Liquid Glass. Windows High Contrast is followed automatically.

## Free vs Pro

Every install starts with a 5-day trial of everything, once per PC. After that, Free keeps working with no time limit. Pro is a one-time in-app purchase of $4.99 through the Microsoft Store (the Store shows the price in your local currency) and tied to your Microsoft account. There is no subscription.

| | Free | Pro |
| --- | :---: | :---: |
| Overview, processes and services | Yes | Yes |
| Turn startup apps off | Yes | Yes |
| Delay startup apps | Up to 2 | Unlimited |
| Clean up temporary files and caches | Yes | Yes |
| Advanced cleanup | | Yes |
| Checkup | One free Fix all per install, available until it's used, then one fix per checkup | Every fix, applied in stages |
| Privacy, context-menu and visual-effects settings | Yes | Yes |
| Windows AI switches (Recall, Click to Do, Copilot) | Yes | Yes |
| Full settings catalogue | | Yes |
| What the last Windows update changed | Yes | Yes |
| History, undo one change at a time | Yes | Yes |
| Roll back to a date | | Yes |
| Guard (re-apply protected choices after updates) | | Yes |
| Import a profile | Yes | Yes |
| Export a profile | | Yes |
| Ask RIVET and Spark | 3 answers a day | Unlimited |

## System requirements

- Windows 10 version 2004 (build 19041) or newer, or Windows 11
- x64 PC
- 4 GB of memory minimum (as listed on the Microsoft Store)
- About 88 MB for the app
- Ask RIVET needs an extra 0.48 GB to 5.03 GB for the model you choose. The smallest model suits PCs with little memory; the default suits 8 GB PCs; the largest wants a 32 GB PC.
- RIVET always runs as a standard user. A few machine-wide changes need administrator rights: with Admin mode turned on, Windows shows its own permission prompt for each one.

## Privacy

RIVET has no telemetry, no analytics, no crash reporting and no account. The only internet connection RIVET's own code makes is the optional AI model download, and only after you agree to it. Everything else stays on your PC.

The full, exact list of network activity is in [PRIVACY.md](PRIVACY.md).

## FAQ

**Is RIVET free?**
Yes. Installing is free and everything is unlocked for 5 days. After that, Free keeps working with no time limit, including 3 Ask RIVET answers a day. Pro is an optional one-time purchase of $4.99.

**Does RIVET send my data anywhere?**
No. There is no telemetry, no analytics, no crash reporting and no account. See [PRIVACY.md](PRIVACY.md) for every network connection and when it happens.

**Does the AI assistant run locally?**
Yes. Ask RIVET runs a Qwen3 model through llama.cpp on your own PC. The model is downloaded once, only if you choose to, and after that Ask RIVET works offline. Ask RIVET is unlimited in Pro and the 5-day trial; after the trial, Free gets 3 answers a day.

**Can RIVET turn off Recall and Copilot?**
RIVET has switches for Recall, Recall snapshots, Click to Do, the Copilot app and the legacy Copilot pane. Recall and Click to Do only exist on Copilot+ PCs, and RIVET shows "Not on this PC" elsewhere. Microsoft documents the Recall policies for Pro, Enterprise and Education; Windows Home may ignore them. Most of these switches are Windows policies that need administrator rights: with Admin mode on, Windows asks you each time; without it, RIVET opens the right place in Windows.

**Will RIVET notice if a Windows update turns them back on?**
After a Windows update, RIVET shows what the update changed among the things it watches, which include the Windows AI switches and installed Store apps such as Copilot, and you can put changes back. With Guard (Pro), the choices you protect are re-applied automatically. The check runs at sign-in if you turned that on, or the next time you open RIVET.

**Is RIVET a Task Manager replacement?**
It works alongside Task Manager. For deep process debugging, such as finding which program has a file or DLL open, Process Explorer or System Informer are better tools. RIVET is for understanding and safely changing startup apps, services, cleanup and Windows settings, with a preview and a history.

**Why is it only on the Microsoft Store?**
The Store installs, updates and signs RIVET, and handles the Pro purchase. There is no separate installer.

**Is RIVET open source?**
No. This repository contains documentation only.

**Can I undo a change?**
Windows settings, startup apps and service start types can be undone from History, even after a restart. Cleanup and ending a process cannot be undone, and RIVET tells you before you confirm.

## Support

- Bugs and feature requests: [open an issue](../../issues/new/choose)
- Email: support@get-rivet.com
- Security reports: see [SECURITY.md](SECURITY.md)

## Also by Kirby Systems

RIVET XP is a separate, free Windows XP style task manager with performance graphs, a live process list and focus timers. It has no AI and no AI model. See [get-rivet.com/xp](https://get-rivet.com/xp/).

---

RIVET is made by William Edward Kirby, trading as Kirby Systems, in the United Kingdom. Not affiliated with Microsoft.
