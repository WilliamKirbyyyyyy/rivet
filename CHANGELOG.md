# Changelog

User-facing changes to RIVET, newest first. Dates are when each version reached the Microsoft Store. RIVET updates through the [Microsoft Store](https://apps.microsoft.com/detail/9nvh0c7jzk0m).

## 3.8.0 (18 December 2026)

- The Pro trial is 5 days from first launch (was 14). It applies to existing installs too, with a one-time notice.
- After the trial, Free gets 3 AI-written Ask RIVET and Spark answers a day, resetting at local midnight. Pro is unlimited.
- Checkup says exactly what can be undone: settings and startup changes, not deleted files.
- Apps from the Microsoft Store, such as Teams, show their own icon instead of a blank one.
- Steam, Claude, Discord, Spotify, WhatsApp, Epic Games, Roblox and Zoom are now recognised.
- RIVET lists itself as RIVET by Kirby Systems, not as an unknown publisher.
- Ask RIVET quotes the same cleanup figure as the Cleanup card.
- New taskbar icons.

## 3.7.8 (9 December 2026)

- Processes and services won't end Windows' own processes and services, RIVET itself, or anything RIVET's library marks as do-not-touch, and RIVET says why.
- If you skipped the welcome tour, your first checkup asks once whether you'd like cleanup reminders.
- A one-time banner offers reminders again if you had turned them off.
- The feedback prompt now waits until your next launch instead of appearing beside your first checkup.
- Importing a profile only turns off Windows services RIVET lists as safe to stop; anything else needs its own tick.
- Windows Update leftovers are left alone while an update is waiting for a restart.
- The tray icon comes back if Windows Explorer restarts.
- Fixes from a code audit.

## 3.7.7 (24 November 2026)

- Skipping the welcome tour now takes you straight to your first checkup.
- Settings shows when cleanup reminders last checked and what they decided.
- If Windows notifications are off for RIVET, Settings says so and opens the right Windows setting for you.
- One notification two days before a Pro trial ends (only if reminders are on), and the trial card and end-of-trial dialog list what stays free.
- A cleanup that needs a restore point now stops, deleting nothing, if Windows can't make one.

## 3.7.6 (31 October 2026)

- History's "What changed on this PC" list shows RIVET's own changes by name again instead of raw text.
- Ask RIVET and Spark no longer say the processor is at 0% while the CPU tile shows it busy.

## 3.7.5 (27 October 2026)

- Your first checkup ends on one card: space you can recover, startup apps worth changing and your last boot time, with a free Fix all on that first run.
- Cleanup reminders that check when you sign in and every two days, and tell you at most once a week, never during games or full-screen apps. Nothing leaves your PC.
- Windows Update leftovers can be cleaned, with Admin mode on, through Windows' own permission prompt.
- A cleanup that freed nothing no longer shows a free-space change it didn't make.
- The startup entry in Task Manager is now simply called RIVET.

## 3.7.0 (October 2026)

- Spark, Ask RIVET's character, comes up over any app with Ctrl+Alt+Space.
- Answers carry the readings behind them, and fixes are previewed first.
- A model picker that recommends a size for your PC (0.48 GB to 5.03 GB) or uses a GGUF file you already have.
- Fixes, checkups and rollbacks are measured before and after.
- A one-minute "Build your RIVET" first-run tour, with a detail level and hover explanations.
- Saved history records now follow your language.
- About ten times lighter while idle on the overview (24.4% to 2.3% of one CPU core on the developer's test PC).
- Ask RIVET is now part of Pro.

## 3.6.0 (6 October 2026)

- RIVET in ten languages, following your Windows display language: English, German, French, Spanish, Portuguese (Brazil), Italian, Polish, Japanese, Chinese (Simplified) and Korean.
- Four new themes with layouts of their own: Fluent with Windows 11 Mica, Swiss, Brutalist and Liquid Glass. All meet WCAG AA contrast and respect Reduce motion.
- Windows High Contrast is followed automatically.

## 3.5.0 (September 2026)

- Checkup, with the evidence behind every finding.
- What the last Windows update changed, with a Restore per item.
- Windows AI feature switches: Recall, Click to Do and Copilot.
- Guard and roll back to a date (Pro).
- Profiles.
- Undo after a restart for startup apps and service start types.
- Optional Admin mode through Windows' own permission prompt.
- The focus timer, tasks and XP features were removed.

## 3.4.0 (September 2026)

- Undo that survives a restart for Windows-settings tweaks, with a conflict check before anything is put back.
- Clearer navigation: Overview, Processes and services, History, Settings.
- Ask RIVET and the model controls on one screen.

## 3.3.2 (12 August 2026)

- Fixed History closing the app on PCs with a duplicated startup entry.

## 3.3.0 (12 August 2026)

- A built-in assistant that no longer depends on third-party software.
- An AI screen listing every AI feature, what it costs and where it runs.
- "What is this?": a plain-English paragraph on any process, service or startup entry.
- "What changed on this PC": a timeline of installs and startup entries.
- Explanations at every confirmation step.
- The Chrome appearance became the default.

## 3.2.x (8 to 11 August 2026)

- Pro can be bought from inside RIVET, at the price for your own market.
- Two tiers instead of three: Free and Pro.
- Fixed tweaks that did nothing in the Store build, and Pro features that were not enforced.
- Minimum Windows version raised to Windows 10 build 19041 (version 2004).

## 3.1.0 (31 July 2026)

- Ask RIVET can see your hardware and network readings.
- Ask RIVET answers on-topic questions more reliably.

## 3.0.0 (29 July 2026)

- First release of RIVET 3 on the Microsoft Store: live overview, Ask RIVET, startup manager with delays, cleanup, tweaks, processes and services with signature checks, a history with undo, and a 14-day Pro trial.

## Earlier

RIVET 2.1 was a portable PowerShell system manager released on itch.io in May 2026. It is retired and receives no fixes.
