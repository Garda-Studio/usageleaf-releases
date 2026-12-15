# UsageLeaf releases

## UsageLeaf 0.12.34

- Already on 0.12.34? Run the new Windows installer, replace the AppImage or reinstall the Debian package manually. Automatic updates require a higher version.
- Connect Hugging Face to track monthly inference charges and ZeroGPU quota. Connect OpenCode Go with a workspace key to see subscription limits. Remove these connections before returning to an earlier build.
- Claude and Codex clear old limits when the service confirms there are none. A confirmed switch to a free plan no longer carries over paid limits. If Claude cannot confirm a plan while a retry is pending, the card explains why current limits are unavailable.
- A refresh limit on one identified AI account no longer delays unrelated accounts. Shared GitHub limits still apply. Restarting respects recent Claude readings. Cards show when you can retry, preserve sign-in and access errors, and show reset notices only once.
- Connect Antigravity CLI to see limits. Existing Google connections still work. Remove CLI connections before returning to UsageLeaf 0.12.31 or earlier.
- Use Claude Code 2.1.341 or later for automatic sign-in renewal without a model request. Grok Build and Kimi Code can also renew expired sign-ins.
- UsageLeaf finds Codex installed through npm and Grok Build in its default folder. Saving connection settings no longer waits for slow CLI detection. Quota graphs have a cleaner layout.

## UsageLeaf 0.12.31

- **Already installed the first 0.12.31 build?** Download and run the updated Windows installer, replace the AppImage or reinstall the Debian package manually. The updater only offers higher versions.
- JetBrains AI (Junie) on Windows and Linux now checks your plan and credit balance at startup and on your refresh schedule. UsageLeaf runs the built-in `/stats` command in Junie CLI 26.12.1 (4289.3) with zero agent steps. Automatic checks pause if the CLI does not confirm zero token usage.
- The overview, tray and mini-panel show the reported balance. An outdated Junie balance has a refresh button on the overview card. Local token history is an optional import from the selected profile.
- Linux builds now restart the application after installing an in-place update.

## UsageLeaf 0.12.30

- Error messages say, in the interface language, what failed and what to do next, with a hint to send a problem report when the cause is unknown.
- Limit, balance and period names no longer appear in Russian for other languages: the app now writes stable English names and translates them in all 27 languages, including the tray. Readings saved by older versions still display correctly until the next refresh.
- Default history source names ("Local history") follow the interface language.
- Overview cards fill the gaps between them and can be reordered by dragging or with Alt+arrow keys.
- GitHub and GitLab: last month's CI minutes are not shown as the new month's reading after a failed refresh at the start of the month.
- History is kept when a source is removed and added again; unreadable identity files are skipped, and source date bounds use local days.
- Claude web subscription readings show when they were observed and are marked stale only by age.
- Problem reports also hide user names that contain spaces or other path characters.
- Linux (for the coming Linux builds): locked keyrings no longer prompt repeatedly, the autostart entry is maintained at launch, startup failures are shown in a dialog, the Antigravity sign-in is read from Linux installs, and the Wayland always-on-top limit is explained.
- Quit and the other tray menu items work even when a reading finishes while the menu is open: the menu is no longer replaced on every update.
- Adding a Claude connection no longer turns off sign-in renewal. Existing Claude connections get renewal back once.
- Claude sign-in renewal no longer stops after Claude Code updates itself and starts slowly the first time.
- The mini panel shows a short dash when a reset time has passed, with the explanation on the line below.

This release contains the Windows x64 installer; Linux packages will follow.

## UsageLeaf 0.12.29

- Antigravity shows real limits instead of 100% placeholders: it asks the same daily endpoint the official client uses, and reads the 5-hour and weekly windows from the model list when the summary has none.
- z.ai shows hourly, weekly and monthly windows with the right length and hides items it does not recognise.
- Alibaba reads the Coding Plan quota through the console gateway with an AccessKey. Connections made with an `sk-sp-` key are asked to reconnect.
- Cursor reads usage from the dashboard service the Cursor app uses.
- Grok prefers the accounts.x.ai sign-in; the unofficial fallback route was removed.
- Muse falls back to its key request when the CLI reports no allowance, and keys no longer need the `dca:` prefix.
- Kimi uses api.kimi.com and can read the kimi CLI sign-in. Saved z.ai and Kimi window choices move to the new names automatically.

This release contains the Windows x64 installer.
