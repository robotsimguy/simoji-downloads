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
Mac37 isolates checkpoint selection by robot instance and measures grouped drive durations in simulation time.

Mac36 improves imported-robot collisions and USD loading, makes held camera drags more reliable, and adds coordinated robot motion with timing measured on physics control periods.

Mac35 adds shared environment catalog support, improved robot controls and camera panning, clearer Sync access, and lower-cost AI model choices.

Mac33 adds one-tap Open for installed robots and fixes terminal launchers when apps are moved or SDK Python is unavailable.


[Download Newton + Isaac Lab for Mac](https://simoji.ai/#mac) · [Current release and checksums](https://github.com/robotsimguy/simoji-downloads/releases/tag/mac-1.0.37)

Mac32 adds robot and checkpoint catalog updates, Mac checkpoint import, and private checkpoint sync with compatible iPhone and iPad builds. Accepted robot layouts survive scene rebuilds. The AI agent retains follow-up task context through native SDK sessions while the app remains running.

Version **1.0.37** uses a compact **•••** menu for agent settings, AI credit, and API-key options. Model selection, usage rates, and the balance appear in credit settings. The Playground window is titled **Newton**.

Local simulation and local project saves are **free**. No simulator subscription or payment card is required. Optional **Sync and Storage** is purchased separately on the website at **US$4.99/month for 100 GB**. Signing in alone does not start a subscription. **Auto-Sync saved projects** can be paused while keeping manual Sync now available.

AI credit is a one-time website top-up, shared across compatible signed-in devices. Usage is charged at the model provider’s standard cost plus 10%; this is separate from a ChatGPT subscription or OpenAI API account. Compatible iPhone/iPad TestFlight builds can use the same account balance. You can also use your own provider API key.

Requires Apple silicon and macOS 15 or later. The Developer ID signed, Apple-notarized combined installer includes the app and matching Isaac Lab dev8 environment. Initial installation and uncached assets need internet. Normal interactive Isaac Lab training and playback open in the app’s existing Playground.

Use **More → Check for Updates**, or run the current installer over the existing app. Save edits and finish training first. Your projects, settings and existing editable SDK folders are preserved. Terminal sessions preserve the launch environment and login-shell profiles. New Session creates an independent shell; switching and closing one preserves the others. Native paste and local terminal logs remain available. Log capture is controlled in the terminal Log menu and stays on your Mac.

Isaac Lab dev8 supports larger native viewer updates, more efficient rough-terrain rendering and corrected Metal heightfield contacts. Finished jobs retain their ended status. The current release notes link the exact artifact checksums and verification results. Testing scope and remaining limits are recorded in release-verification.json.

[Account and billing](https://account.simoji.ai/desktop/account) · [Support](https://simoji.ai/support) · [Terms](https://simoji.ai/terms) · [Privacy](https://simoji.ai/privacy)

Release files are hosted at downloads.simoji.ai. This repository records release information, checksums and verification. Private credentials and source code are not stored here. Third-party licenses are included with the downloads.

Contact: mustafa@simoji.ai
