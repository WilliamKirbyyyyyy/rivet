# RIVET privacy and network activity

This page lists every network connection the RIVET app (version 3.8.0) can cause, what is sent, and when. It was written from an audit of the app's code on 16 December 2026 and checked against the 3.8.0 changes on 22 December 2026. The legal privacy policy is at [get-rivet.com/privacy](https://get-rivet.com/privacy/); this page is the technical detail behind it.

## The short version

- No telemetry, no analytics, no crash reporting, no advertising IDs and no account.
- RIVET's own code makes one kind of internet connection: downloading the AI model, once, after you agree to it.
- Licensing, the Pro price and purchase, and the occasional rating dialog go through the Microsoft Store service built into Windows. RIVET does not send anything of its own to them.
- If you have Ollama or Foundry Local running, RIVET talks to it on this PC only (127.0.0.1), never over the network.
- If you never use Ask RIVET, RIVET's own code never contacts the internet.

## Every network path

| # | What | Where it goes | When it happens | What is sent |
| --- | --- | --- | --- | --- |
| 1 | AI model download | `huggingface.co`, which redirects to Hugging Face's download servers | Only after you accept a prompt that shows the model name and size, the first time you use an AI feature or when you pick a different model size. Never in the background. | One HTTPS GET for a fixed file URL from RIVET's built-in catalogue. A `Range` header is added when resuming a partial download. No query string, no identifiers, nothing uploaded. |
| 2 | Pro licence check | Microsoft Store service in Windows (`StoreContext.GetAppLicenseAsync`) | When RIVET starts, in the Store build. Windows answers from its cached licence, so this works offline. | RIVET sends nothing of its own. Any traffic belongs to Windows. |
| 3 | Pro price | Microsoft Store service in Windows (`GetAssociatedStoreProductsAsync`) | Once per session, when you open Settings, reach the startup-delay limit or see the Pro card, and only if you don't own Pro. | RIVET sends nothing of its own. The Store returns the price in your local currency. |
| 4 | Buying Pro | Microsoft Store purchase dialog (`RequestPurchaseAsync`) | Only when you press Buy. | The purchase is handled entirely by the Store. |
| 5 | Rating dialog | Microsoft Store's own rating dialog (`RequestRateAndReviewAppAsync`) | At most once, ever, and only after something RIVET did worked. | Nothing, unless you choose to leave a rating, which the Store sends. |
| 6 | Ollama (optional) | `127.0.0.1:11434` on this PC | Only if Ollama is already running and Ask RIVET is used. | Your question and the readings RIVET took, to the model on your own PC. |
| 7 | Foundry Local (optional) | `127.0.0.1:5273` on this PC | Only if Foundry Local is already running and Ask RIVET is used. | As above, on your own PC. |

### Notes on the table

- **Model files and sizes.** The catalogue holds four files, all Qwen3 GGUF files published by `bartowski` on Hugging Face: Qwen3 0.6B (0.48 GB), Qwen3 1.7B (1.28 GB, the default), Qwen3 4B (2.50 GB) and Qwen3 8B (5.03 GB). The URL cannot be set by you or by model output. Each file's SHA-256 hash is known in advance and checked before the file is used; a file that doesn't match is deleted.
- **Loopback only.** `OLLAMA_HOST` and `FOUNDRY_LOCAL_ENDPOINT` are honoured for the port only. Any host that isn't this machine is replaced with 127.0.0.1. The local clients have proxy support switched off and do not follow redirects, so traffic can't be sent elsewhere.
- **Your own model file.** If you point RIVET at a GGUF file you already have, nothing is downloaded.
- **Once downloaded,** Ask RIVET runs inside RIVET on your PC. The built-in model opens no port and makes no connection.

## Things that open another app, not a network connection

- **Feedback.** From the second launch, RIVET may ask two optional questions, once. If you answer and press Send, your own mail app opens a draft email to support@get-rivet.com with your answers, RIVET's version and your plan (Free, trial or Pro). Nothing is sent unless you send that email yourself.
- **Windows Settings and tools.** Some buttons open a page in Windows Settings (`ms-settings:`), Registry Editor, Services or Task Scheduler.

## What RIVET reads, and keeps on your PC

To show you what your PC is doing, RIVET reads system information locally: processes, services, startup entries, scheduled tasks, installed Store apps, registry settings it manages, performance counters, and network adapter status (for example whether Wi-Fi is connected). None of this leaves your PC.

RIVET stores its settings, history, snapshots, startup measurements, trial marker, a daily count of free Ask RIVET answers, a local crash log and any downloaded model in `%LOCALAPPDATA%\KirbySystems\RIVET`. The crash log is a file on your PC; it is never uploaded.

So that the 5-day trial runs once per PC and doesn't restart after a reinstall, RIVET asks Windows for its publisher-specific device ID (`SystemIdentification.GetSystemIdForPublisher`), which is different for every publisher, and keeps the trial marker on your PC. It is never sent anywhere.

## The sign-in agent

If you turn on Guard at sign-in or cleanup reminders, a small program (`rivet-agent.exe`) runs when you sign in, and every two days through RIVET's own scheduled task. It checks your PC, may show one Windows notification, and exits. It makes no network connections of its own; like the app, it reads the Pro licence from the Microsoft Store service in Windows (row 2 above). You can turn it off in RIVET's settings or in Task Manager under Startup apps.

## What is not collected

RIVET does not collect usage statistics, crash reports, device identifiers, your files, your questions to Ask RIVET, or anything you type. There is no server for it to send them to.

## Data held by others

- **Microsoft** handles the Store listing, installs, updates, purchases and ratings, and shows the developer anonymous Store statistics such as install counts. That data is covered by Microsoft's privacy statement.
- **The get-rivet.com website** is a separate thing from the app and has its own [privacy policy](https://get-rivet.com/privacy/).

## Checking this yourself

You can watch RIVET's connections with Windows' own Resource Monitor (Network tab) or any firewall. Without Ask RIVET in use, RIVET itself should show no internet connections. If you see one that this page doesn't explain, please report it: support@get-rivet.com.
