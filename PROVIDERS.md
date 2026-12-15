# Supported services

To connect a service, open **Connections**, choose the service and give the account a friendly name. Every connected account has its own **Sign in again**, **Settings** and **Remove** actions.

For services that use an official command-line client, **Advanced: existing profile and subscription** lets you pick the profile folder (**Sign-in folder**) and the client program (**App path (optional)**). Leave both empty to use the default profile and the client UsageLeaf finds on its own.

**Remove** deletes the credentials that UsageLeaf stored. It does not sign you out of the official client and does not delete that client's profile folder. To erase a sign-in, sign out in the client and delete its profile folder yourself.

A missing reading stays unknown. UsageLeaf never shows zero or a full allowance by assumption.

## How UsageLeaf stays signed in

Many official clients keep a short-lived sign-in and renew it only while they run. UsageLeaf never refreshes another app's sign-in itself, because that could sign the app out.

For some clients, UsageLeaf runs a command of that client that sends no prompt and uses no limits. The client then renews its own sign-in.

| Service | Command | Notes |
| --- | --- | --- |
| Claude | `claude -p /usage …` | Requires Claude Code 2.1.341 or later. Tried at most once every 30 minutes. If Claude Code ever reports token use, UsageLeaf stops until you restart it |
| Grok, X Subscription | `grok models` | Sends no prompt and uses no credits. Tried at most once every 30 minutes |
| Kimi Code | `kimi provider list` | Makes no model request. Tried at most once every 5 minutes |
| Muse Code | `muse usage --json` | This is also the normal reading |
| Codex | `codex app-server` | This is also the normal reading |
| Antigravity (CLI connections) | `agy usage --json` | This is also the normal reading. It sends no prompt and uses no tokens |

For every other service, an expired sign-in is renewed by opening the client (Cursor, GitHub CLI) or by signing in again. A saved key or token does not renew itself. Replace it in the connection's settings when it expires or is revoked.

## OpenAI API

**Connect.**
1. Sign in to the [OpenAI Platform](https://platform.openai.com/) and select your organization. Creating an Admin API key needs organization owner rights.
2. In **Connections → Add AI connection**, choose **OpenAI API** and select **Get key**. This opens [Organization → Admin keys](https://platform.openai.com/settings/organization/admin-keys). Create a separate key for UsageLeaf that can read usage and costs. It must start with `sk-admin-`. A normal project key (`sk-proj-…`) does not work.
3. Paste the key. Set a monthly budget in USD and the day your period starts (1 for a calendar month). Organization and project IDs are optional.

**Shown.** Spending, budget, percentage used, overspend and the next period date. The card turns yellow from 80% and red from 100%. This does not stop requests and changes nothing in your OpenAI account. It is a spending counter, not your remaining credit, and OpenAI's report can lag.

**Sign-in.** The key does not expire by itself. If it is revoked, replace it in the connection's settings.

## Qwen · Alibaba Coding Plan

**Connect.** Enter an Alibaba Cloud AccessKey (ID and Secret) and choose the region, international or China. A Coding Plan key (`sk-sp-…`) can no longer be used. A connection saved with one asks you to reconnect with an AccessKey.

**Shown.** Request counts for the 5-hour, weekly and monthly windows, the next recovery time and the plan. These are request counts, not tokens. The 5-hour time is the next recovery, not a full reset.

**Sign-in.** The AccessKey does not expire. UsageLeaf asks Alibaba for a fresh short-lived access itself when needed. If Alibaba rejects the AccessKey, UsageLeaf says so. Connections saved earlier with a browser sign-in keep working. If that session expires, sign in again in the browser window.

## Codex

**Connect.** Choose an existing Codex profile or create a separate sign-in. A new sign-in needs the Codex CLI. UsageLeaf looks for it automatically, or you can set its path under **App path (optional)**. Your default browser opens for sign-in. The connection is saved only after sign-in succeeds and the account owner is verified.

**Shown.** Rate-limit windows, credits and, when available, subscription details and billing. Local token history is a separate source and is linked to the verified account automatically.

**Sign-in.** The Codex CLI manages its own sign-in. UsageLeaf never rewrites its files. If the Codex CLI cannot be found, UsageLeaf reads Codex over the web instead, and an expired sign-in is not renewed that way. Run `codex login` or choose **Sign in again**.

## Claude

**Connect.** Choose an existing Claude Code profile or create a separate sign-in with the official Claude Code. Your default browser opens for sign-in. UsageLeaf reads the profile's Claude Code sign-in and never rewrites it.

**Shown.** Only the usage windows Claude reports. A missing 5-hour limit is not invented. Reset credits and cloud session credits appear when the account has them.

**Sign-in.** Claude Code renews its sign-in only while it runs. With Claude Code 2.1.341 or later, when the sign-in has expired, UsageLeaf runs `claude -p /usage …` once. Claude Code answers it without a model request and renews itself. If your version is older, update Claude Code or sign in manually. If Claude Code is not installed or can no longer renew, choose **Sign in again** or open Claude Code.

**Optional: fresher data.** To get the freshest data while Claude Code runs, add this to the `settings.json` of the selected profile, with the real path to UsageLeaf, and start a new Claude Code session:

    {"statusLine": {"type": "command", "command": "\"C:/Program Files/UsageLeaf/usageleaf.exe\" --claude-statusline"}}

See the [Claude Code status line documentation](https://code.claude.com/docs/en/statusline). If you already have a status line script, it can pass the same JSON to UsageLeaf and keep its own output.

**Microsoft Store edition.** If sign-in finishes in the browser but UsageLeaf still asks you to connect, choose **Sign in again** on the Claude connection. You may select the same account again.

## GitHub Copilot

**Connect.** Sign in with the GitHub CLI (`gh auth login`); UsageLeaf uses that sign-in by default. Or save a personal access token for your GitHub account. A custom `gh` path can be set under Advanced.

**Shown.** Copilot quota for your plan. If no plan is reported, UsageLeaf shows your personal AI credit usage for the current month (UTC). That needs the `user` scope (`gh auth refresh -h github.com -s user`) or a fine-grained token with **Plan: read**. Seats paid by an organization need a report from an administrator. Unlimited or total-less credits are never shown as 100% remaining.

**Sign-in.** The GitHub CLI owns its token. Run `gh auth login` or `gh auth refresh` when it expires. Replace a saved personal access token when it expires.

## Cursor

**Connect.** Sign in to the Cursor app on this computer, then choose the Cursor profile. UsageLeaf reads Cursor's local sign-in read-only. A browser sign-in is also available if you need a different Cursor account.

**Shown.** The Subscription, Auto and API shares of your plan, the billing period and on-demand spend.

**Sign-in.** UsageLeaf does not refresh Cursor's sign-in. Cursor renews it while it runs. Open Cursor when the sign-in has expired.

## Grok

**Connect.** Sign in through the browser with the official Grok Build CLI, or choose an existing profile. Instead of the CLI, you can save a SuperGrok access token. An `xai-` API key belongs to a different service and is not used.

**Shown.** Personal credits and usage periods, on-demand spend with its cap, and your purchased balance. This is separate from the xAI API.

**Sign-in.** A Grok Build sign-in lasts about six hours and renews only while the CLI runs. When the browser sign-in has expired, UsageLeaf runs `grok models` in that profile. It sends no prompt and uses no credits. Without a browser sign-in, or with an API key entry, UsageLeaf does not start the CLI.

## JetBrains AI (Junie)

**Connect.**
1. Sign in to JetBrains AI with the Junie CLI. Balance reading supports the standard Windows and Linux install of version 26.12.1 (build 4289.3). For other locations, set `JUNIE_DATA` (installation folder) and `JUNIE_HOME` (profile) to absolute paths.
2. Open **Connections → Add AI connection → JetBrains AI (Junie)** and select the installed Junie CLI. No key is needed.
3. To import token history, open **Statistics → Additional history sources**, add the profile folder (`%USERPROFILE%\.junie` on Windows, `~/.junie` on Linux), choose the connection and period, then select **Add and import**.

**Shown.** Plan and credit balance. UsageLeaf checks it when you save the connection, at startup and on the refresh schedule. **Refresh** checks it now. The reset date and full limit are not reported. Junie may write a log and an empty session folder on each check.

**Sign-in.** UsageLeaf holds no Junie credential. If the balance reports a sign-in problem, sign in again with the Junie CLI. If the CLI reports token use, automatic checks pause. Check the CLI version under **Connections** before checking again.

## Muse Code

**Connect.** Sign in with `muse login`, then select its profile: the folder with `auth.json` (default `~/.config/muse`). Muse Code 1.4.13 or newer reports allowances directly. A sign-in kept only in the system keychain cannot be read. Sign in on this computer so it is saved in `auth.json`.

**Shown.** Allowance and subscription usage, plus token history for Statistics.

**Sign-in.** UsageLeaf runs `muse usage --json`. The CLI uses its own sign-in on every run. UsageLeaf never refreshes the sign-in or writes to `auth.json`. If the reading says you are signed out, run `muse login` again.

## X Subscription

**Connect.** Select the Grok Build CLI sign-in, or save a login token. It uses its own connection, separate from Grok. It needs an X plan that UsageLeaf recognizes.

**Shown.** The shared usage pool and purchased USD credits. An additional-spend cap is never shown as included quota. Grok and Cursor quotas stay separate.

**Sign-in.** Same as Grok. UsageLeaf runs `grok models` in the selected profile when its browser sign-in has expired.

## Antigravity

**Connect.** Install the [Antigravity CLI](https://antigravity.google/download) and sign in with `agy login`. New connections use this. Set a custom CLI path under **App path (optional)** if needed.

**Shown.** Weekly and 5-hour limits for each model group, with reset times. The CLI reports no account identity.

**Sign-in.** UsageLeaf runs `agy usage --json`. It sends no prompt and uses no quota, and it never reads or changes the CLI's sign-in. If the CLI reports that quota is unavailable, update the CLI and sign in again with `agy login`. Connections saved by earlier versions with a Google sign-in keep working. If Google says the client is not supported, sign in again in the browser.

## Kimi Code

**Connect.** Install the current Kimi Code CLI (npm package `@moonshot-ai/kimi-code`) and sign in with `kimi login --region global`. For a custom profile, select the current CLI folder with its managed provider in config.toml. The archived Python client is read only. Or save a Kimi Code key. The key is for Kimi Code, not the Moonshot Open Platform. UsageLeaf reads the CLI sign-in read-only.

**Shown.** Request and quota windows: the five-hour and weekly limits when Kimi Code reports them. Token history for Statistics comes from your local Kimi Code sessions.

**Sign-in.** A Kimi Code sign-in lasts only 15 minutes and renews only while the CLI runs. When it has expired, UsageLeaf runs `kimi provider list`, which makes no model request, and Kimi Code renews itself. Only the current npm CLI is renewed, not the older Python one. If renewal is not possible, run `kimi` to refresh.

## z.ai

**Connect.** Save a personal GLM Coding Plan key and choose the region, global or BigModel China. Organization selection is not supported.

**Shown.** The 5-hour pool, an optional weekly pool and the monthly MCP pool, with reset times and the plan name. A key without an active GLM Coding Plan is reported as such.

**Sign-in.** Keys do not expire by themselves. Replace the key in the connection's settings if it is revoked.

## DeepSeek

**Connect.** Save a DeepSeek Platform API key.

**Shown.** The account balance, including purchased and bonus funds, separately for each currency. USD and CNY are never added together.

**Sign-in.** Replace the key in the connection's settings if it is revoked.

## OpenRouter

**Connect.** Save an API key to see that key's limit and use. Save a Management key to also see the overall account credits.

**Shown.** Key limit and use. With a Management key, also the account credits.

**Sign-in.** Replace the key in the connection's settings if it is revoked.

## Hugging Face

**Connect.** Create a [personal token](https://huggingface.co/settings/tokens) with Billing read access. Select Hugging Face and save the token.

**Shown.** Inference charges after included credits for the current UTC month, gross usage and included credits. The spending limit, profile and ZeroGPU quota appear when available. Charges do not indicate your remaining wallet balance.

**Expired access.** Replace an expired or revoked token. Check Billing read permission if access is denied.

## OpenCode Go

**Connect.** Save the API key of a workspace with an active [OpenCode Go subscription](https://opencode.ai/go).

**Shown.** Go subscription usage percentages and reset times for the reported periods. Zen balances and other providers used through the OpenCode client are separate.

**Expired access.** Replace a revoked key in Connections and check the workspace subscription.

## GitHub Actions

**Connect.** Enter the personal or organization login. Create a fine-grained personal access token with **Account permissions → Plan: read** (for an organization, the matching billing permission). Paste it and select **Connect and check**. If GitHub asks for a repository when you create the token, any repository works. Repository permissions are needed only for the optional collection of job run times.

**Shown.** Usage and plan. For Free, Pro and Team plans the included maximum is filled in automatically. Runner minutes and the approximate share of included quota are shown separately, because runners of different systems have different rates. Usage is an estimate from the billing report. If the report is incomplete, the remaining quota stays unknown and the app says why.

**Sign-in.** Tokens do not renew by themselves. Create a new token and replace it in the connection's settings when it expires.

## GitLab

**Connect.** Enter an HTTPS server URL, create a `read_api` token and pick the account or group from the list. Compute usage of a group needs the Owner role. GitLab sign-in through the browser is not offered.

**Shown.** CI compute usage and quota for the account or group. Quotas and purchased units are never merged with another owner.

**Sign-in.** Tokens do not renew by themselves. Create a new token and replace it in the connection's settings when it expires.

## Cloudflare

**Connect.** Enter your own scoped Cloudflare API token, find the accessible accounts and connect them one by one. UsageLeaf does not request write or billing permissions.

**Shown.** Workers, D1 and R2 usage for each connected account.

**Sign-in.** The token does not renew by itself. Replace it by connecting the account again.
