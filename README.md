# Simoji desktop downloads

[Mac](https://simoji.ai/download#mac-download) · [Windows](https://simoji.ai/#windows)

## Windows

[Download Simoji for Windows](https://downloads.simoji.ai/windows-1.0.32/Simoji-Windows-Setup-1.0.32.exe) · [Setup and requirements](https://simoji.ai/#windows) · [Release and checksums](https://github.com/robotsimguy/simoji-downloads/releases/tag/windows-1.0.32)

Windows desktop preview **1.0.32** uses upstream Newton and Warp, native GL rendering, and optional RTX on compatible hardware. The **unsigned** installer is 271,536,426 bytes (271.5 MB). SHA-256: `f26daf2a4e1384c3c9d86db6d771bbe3bd57577934f7fd4f4a7c03eb46e14ff4`.

The local terminal and connected SDK job controls remain available before sign-in, across account changes and after simulator access expires. Multiple terminal sessions preserve each shell and its work when switching. Premium activates Playground; Save in Cloud requires sign-in. After online verification, a protected cached simulator grant can work offline until its actual expiry; sign-out and reported server revocation remove that grant.

Version 1.0.32 removes fixed movement and batch caps, adds paginated catalogue searches, and connects compatible custom Isaac Lab environments through capability checks. Python 3.10 or later, external virtual environments and Conda can be selected with `--python` or `--environment`. Source and installed dependencies are preserved; compatibility depends on the required SDK APIs and packages. For shared environments use the full installed Simoji `isaaclab.exe` launcher; an activated environment's own bare command can bypass the connection. The Python control client is available inside the connected SDK process.

The bundled Windows SDK remains available through normal setup. **More → Isaac Lab** opens its folder. Supported training and playback workflows use terminal commands; Clear scene ends the selected connected run. The release retains the matte studio-floor lighting fix and simpler interface. [Sanitized verification](windows/1.0.32/windows-verification.json) records the tested installation and feature scope.

Requires Windows 11 x64, a supported NVIDIA GPU and current drivers for CUDA workflows, and internet for initial setup, account activation and uncached assets. New eligible Premium accounts receive seven days free, then US$49/year; a payment method is required and AI provider usage is separate.

For updates, save your work, finish active jobs, close Simoji and run the newer website installer. Windows does not currently have the Mac in-app update flow.

## Mac

[Download Simoji for Mac](https://simoji.ai/download) · [Current release and checksums](https://github.com/robotsimguy/simoji-downloads/releases/tag/mac-1.0.28)

Version **1.0.28** improves terminal I/O and resizing, direct local imports, script-preserving Mac downloads and concurrent independent agent operations. Includes **Save in Cloud**, project import/export, and the **Newton Physics Engine** launch screen.

Requires Apple silicon and macOS 15 or later. The signed and notarized installer sets up Simoji and its paired Isaac Lab environment. Internet access is needed for initial setup and account activation.

New eligible accounts can try Isaac Lab + Newton Premium free for seven days, then US$49/year, renewing annually until canceled. A payment method is required. Cancel before the trial ends to avoid the first annual charge. AI provider usage is billed separately.

Beginner is coming soon at a planned US$29.99 one-time price. It is not available to purchase or activate yet.

Use **More → Check for Updates** in Playground (also available in About). If your version has no working updater, run the current installer once over your existing app. No manual deletion is needed. Build 24 installs the paired Isaac Lab dev7 environment and preserves your account, settings, and previous editable SDK folder. The terminal commands switch to dev7; custom tasks remain in the previous SDK folder. Ordinary training and playback commands now open live tasks in Simoji even when started by a coding agent without an interactive input terminal.

Known issue: the downloaded installer cache may remain after an update. The installed app and Isaac Lab environment work normally.

[Manage or cancel your subscription](https://account.simoji.ai/desktop/account) · [Support](https://simoji.ai/support) · [Terms](https://simoji.ai/terms) · [Privacy](https://simoji.ai/privacy)

Release files are hosted at downloads.simoji.ai. This repository records release information, checksums, and verification records. Credentials and private source code are not stored here. Third-party software remains under its respective licenses, included with the app and Isaac Lab archive.

Contact: mustafa@simoji.ai

The terminal also supports native paste (⌘V, Edit → Paste, or Paste), quoted paths for copied Finder files, and local session logs. The terminal Log menu controls output capture and opens its log folder. Logs are not uploaded by Simoji.
