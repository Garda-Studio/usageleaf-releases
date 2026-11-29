# UsageLeaf

**AI usage limits and CI minutes on your Windows and Linux desktop**
By [Garda Studio](https://garda-studio.com)

[Download the latest release](https://github.com/Garda-Studio/usageleaf-releases/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9NC76NNNB2G0) · [Product page](https://garda-studio.com/products/usageleaf) · [Video](https://www.youtube.com/watch?v=2sMh_wNO14U) · [Support](https://garda-studio.com/usageleaf/support) · [Privacy](https://garda-studio.com/usageleaf/privacy)

[![Watch the UsageLeaf overview on YouTube](https://img.youtube.com/vi/2sMh_wNO14U/maxresdefault.jpg)](https://www.youtube.com/watch?v=2sMh_wNO14U)

*Watch the overview on YouTube.*

## About

UsageLeaf is a local desktop app for Windows 11 and Linux that shows how much of your AI subscriptions, credits and CI minutes you have used, and when the limits reset. Readings stay on your device; the app sends no telemetry to Garda Studio.

## Highlights

- Quota windows and reset times for supported AI accounts. A missing reading stays unknown, never shown as zero or as a full allowance.
- Subscription facts and credits only when the source actually reports them.
- Local token statistics from official client logs, with a separate API-equivalent price estimate.
- GitHub Actions billing with an included-minutes estimate, and GitLab compute usage for a selected namespace.
- Overview cards, a tray menu and an always-on-top mini panel, each with its own accounts and metrics.
- 27 interface languages and light, dark and system themes.

![UsageLeaf overview with sample accounts](assets/overview-en.jpg)

*Overview with sample accounts.*

## Downloads and installation

<a href="https://apps.microsoft.com/detail/9NC76NNNB2G0"><img src="assets/microsoft-store-badge.svg" alt="Download from the Microsoft Store" width="161" height="44"></a>

- **Microsoft Store (Windows 11):** install from the [Microsoft Store](https://apps.microsoft.com/detail/9NC76NNNB2G0); updates arrive through the Store.
- **Installer (Windows 11 x64):** download `UsageLeaf_<version>_x64-setup.exe` from the [latest release](https://github.com/Garda-Studio/usageleaf-releases/releases/latest) and check it against `SHA256SUMS.txt`. Installed copies check `latest.json` from the latest release, back up your data and install only updates signed with the UsageLeaf key.
- **Linux x64:** download `UsageLeaf_<version>_amd64.AppImage` (make it executable with `chmod +x`) or the `.deb` package for Debian and Ubuntu (`sudo apt install ./UsageLeaf_<version>_amd64.deb`) from the [latest release](https://github.com/Garda-Studio/usageleaf-releases/releases/latest). Installed copies update themselves from this repository after you confirm.

The Store version keeps its data and connections separately from the installer version.

UsageLeaf is free for personal and commercial use under the Garda Studio Free Use License 1.0. **Application source code is private**; do not use GitHub's automatically generated source archives as installers.

## Feedback and security

Use the app's **Report a problem** action or the [support page](https://garda-studio.com/usageleaf/support). Remove tokens, account identifiers and billing details from logs and screenshots. Send sensitive reports to **support@garda-studio.com**, not public Issues.
