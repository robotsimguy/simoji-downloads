# Simoji desktop downloads

[Mac](https://simoji.ai/download#mac-download) · [Windows](https://simoji.ai/windows)

## Windows

[Download Simoji for Windows](https://downloads.simoji.ai/windows-1.0.29/Simoji-Windows-Setup-1.0.29.exe) · [Setup and requirements](https://simoji.ai/windows) · [Release and checksums](https://github.com/robotsimguy/simoji-downloads/releases/tag/windows-1.0.29)

Windows desktop preview **1.0.29** uses original upstream Newton and Warp, native GL rendering, and an optional RTX renderer on compatible hardware. It includes an embedded local terminal and a connector for a prepared official Isaac Lab 3.0.0 checkout. The bundled Windows SDK works without connecting an existing checkout.

Requires Windows 11 x64, a supported NVIDIA GPU and current drivers for CUDA workflows, and internet for initial setup and account activation. The Windows preview installer is unsigned. New eligible Premium accounts receive seven days free, then US$49/year; a payment method is required and AI provider usage is separate.

Version 1.0.29 restores **Lighting** presets and Randomize, removes the studio distance fog and camera-relative spotlight that washed out scenes when zooming out, and moves full diagnostic logs into an explicit Diagnostics window. Installed checks covered the retained shop at near/far zoom, all installed files, Lighting controls, AI light selection and the existing official SDK connector refresh. Separate native GL fixtures checked opaque and transparent materials at 8, 80 and 260 metres on Newton 1.8 and 1.6.1. Training, inference and RTX were not re-tested for this rendering fix. [Sanitized verification](windows/1.0.29/windows-verification.json).

For updates, save your work, finish active jobs, close Simoji and run the newer website installer. Windows does not currently have the Mac in-app update flow.

## Mac

[Download Simoji for Mac](https://simoji.ai/download) · [Current release and checksums](https://github.com/robotsimguy/simoji-downloads/releases/tag/mac-1.0.25)

Build 24 adds **Save in Cloud**, native project import/export dialogs, and a built-in local terminal (⌘J). The launch screen now says **Newton Physics Engine**.

Requires Apple silicon and macOS 15 or later. The signed and notarized installer sets up Simoji and its paired Isaac Lab environment. Internet access is needed for initial setup and account activation.

New eligible accounts can try Isaac Lab + Newton Premium free for seven days, then US$49/year, renewing annually until canceled. A payment method is required. Cancel before the trial ends to avoid the first annual charge. AI provider usage is billed separately.

Beginner is coming soon at a planned US$29.99 one-time price. It is not available to purchase or activate yet.

Use **More → Check for Updates** in Playground (also available in About). If your version has no working updater, run the current installer once over your existing app. No manual deletion is needed. Build 24 installs the paired Isaac Lab dev7 environment and preserves your account, settings, and previous editable SDK folder. The terminal commands switch to dev7; custom tasks remain in the previous SDK folder. Ordinary training and playback commands now open live tasks in Simoji even when started by a coding agent without an interactive input terminal.

Known issue: the downloaded installer cache may remain after an update. The installed app and Isaac Lab environment work normally.

[Manage or cancel your subscription](https://account.simoji.ai/desktop/account) · [Support](https://simoji.ai/support) · [Terms](https://simoji.ai/terms) · [Privacy](https://simoji.ai/privacy)

Release files are hosted at downloads.simoji.ai. This repository records release information, checksums, and verification records. Credentials and private source code are not stored here. Third-party software remains under its respective licenses, included with the app and Isaac Lab archive.

Contact: mustafa@simoji.ai

Version 1.0.25 adds native terminal paste (⌘V, Edit → Paste, or Paste), quoted paths for copied Finder files, and local session logs. The terminal Log menu controls output capture and opens its log folder. Logs are not uploaded by Simoji.
