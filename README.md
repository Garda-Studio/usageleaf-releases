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

## Supported services

UsageLeaf only reads your usage. It never spends your limits or credits, and the readings stay on your device.

| Service | How it connects | What it shows |
| --- | --- | --- |
| OpenAI API | Organization Admin API key (`sk-admin-…`) | Spending against a monthly budget you set |
| Qwen · Alibaba Coding Plan | Alibaba Cloud AccessKey and region | Request counts for the 5-hour, weekly and monthly windows, next recovery, plan |
| Codex | Official Codex CLI sign-in (`codex login`) | Rate-limit windows, credits, subscription details and billing when reported, local token history |
| Claude | Official Claude Code sign-in | Reported usage windows, reset credits and cloud session credits when the account has them, local token history |
| GitHub Copilot | GitHub CLI sign-in (`gh auth login`) or personal access token | Copilot quota, or personal AI credit use when quota is not reported |
| Cursor | Sign-in of the installed Cursor app | Subscription, Auto and API shares of the plan, billing period, on-demand spend |
| Grok | Official Grok Build CLI sign-in or SuperGrok access token | Personal credits and usage periods, on-demand spend, purchased balance |
| JetBrains AI (Junie) | Installed Junie CLI | Plan and credit balance; token history can be imported |
| Muse Code | Muse Code sign-in (`muse login`) | Allowance and subscription usage, token history |
| X Subscription | Grok Build CLI sign-in or login token | Shared usage pool and purchased USD credits |
| Antigravity | Antigravity CLI (`agy login`) | Weekly and 5-hour limits for each model group, with reset times |
| Kimi Code | Kimi Code CLI (`kimi login --region global`) or Kimi Code key | Five-hour and weekly limits when Kimi Code reports them |
| z.ai | GLM Coding Plan key | 5-hour, weekly and monthly MCP pools with reset times and plan |
| DeepSeek | DeepSeek Platform API key | Account balance for each currency |
| OpenRouter | API key or Management key | Key limit and use; account credits with a Management key |
| Hugging Face | Personal token with Billing read access | Current month inference charges, included credits and optional ZeroGPU quota |
| OpenCode Go | API key for a subscribed workspace | Usage percentages and reported reset times |
| GitHub Actions | Fine-grained personal access token | Billed minutes, plan, estimated share of included minutes |
| GitLab | `read_api` token | CI compute usage and quota for an account or group |
| Cloudflare | Your own scoped API token | Workers, D1 and R2 usage |

How each service connects and stays signed in: [PROVIDERS.md](PROVIDERS.md).

## Downloads and installation

<a href="https://apps.microsoft.com/detail/9NC76NNNB2G0"><img src="assets/microsoft-store-badge.svg" alt="Download from the Microsoft Store" width="161" height="44"></a>

- **Microsoft Store (Windows 11):** install from the [Microsoft Store](https://apps.microsoft.com/detail/9NC76NNNB2G0); updates arrive through the Store.
- **Installer (Windows 11 x64):** download `UsageLeaf_<version>_x64-setup.exe` from the [latest release](https://github.com/Garda-Studio/usageleaf-releases/releases/latest) and check it against `SHA256SUMS.txt`. Installed copies check `latest.json` from the latest release, back up your data and install only updates signed with the UsageLeaf key.
- **Linux x64:** download `UsageLeaf_<version>_amd64.AppImage` (make it executable with `chmod +x`) or the `.deb` package for Debian and Ubuntu (`sudo apt install ./UsageLeaf_<version>_amd64.deb`) from the [latest release](https://github.com/Garda-Studio/usageleaf-releases/releases/latest). Installed copies update themselves from this repository after you confirm.

The Store version keeps its data and connections separately from the installer version.

UsageLeaf is free for personal and commercial use under the Garda Studio Free Use License 1.0. **Application source code is private**; do not use GitHub's automatically generated source archives as installers.

## Feedback and security

Use the app's **Report a problem** action or the [support page](https://garda-studio.com/usageleaf/support). Remove tokens, account identifiers and billing details from logs and screenshots. Send sensitive reports to **support@garda-studio.com**, not public Issues.
