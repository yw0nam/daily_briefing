---
source: "yui-repo"
date: "2026-12-12"
generated_at: "2026-12-12T08:00:15+09:00"
summary: "YUI repository: 12 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-11T23:00:15Z"}
---

# YUI repository: 12 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] Tool panels: panels orbit her waist while tools run; she pulls one in front, taps it, and puts it back before she speaks](<https://github.com/yw0nam/YUI/issues/2513>)
   issue · 2026-12-11T15:06:17Z
   ## Work description While the backend runs a tool, nothing on screen says she is working: the status label shows a tool icon for a moment. This issue adds **tool panels**: small stylized 3D panels (a web page, a terminal, a file explorer) that live in her own scene in the charac…
2. [feat: tool panels orbit her waist while tools run, and she works on one until she speaks](<https://github.com/yw0nam/YUI/pull/2546>)
   feature · 2026-12-11T15:06:16Z
   ## Summary While a turn uses tools, stylized 3D panels (web, terminal, files) orbit her waist in the pet window's own scene. She pulls the panel of the newest call's kind in front of her, taps it until she speaks, the turn ends or a call of another kind swaps it, and puts it bac…
3. [\[feature\] Hermes plugin: its version follows the app, one function sets it up, and the Hermes catalog lists it](<https://github.com/yw0nam/YUI/issues/2535>)
   issue · 2026-12-11T12:42:18Z
   ## Work description The Hermes `yui` platform plugin (`integrations/hermes/platform/yui/`) becomes installable by name from the Hermes plugin catalog (`hermes plugins install yui`), and its setup stops being a list of hand-run `hermes config set` commands. Today the plugin insta…
4. [docs: release notes for v0.8.1](<https://github.com/yw0nam/YUI/pull/2542>)
   pull_request · 2026-12-11T05:57:49Z
   ## Summary The v0.8.1 section of `docs/guide/whats-new.md`: the Hermes `yui setup` and `yui key` commands, the plugin's version, the release check on connect, one breaking change and two smaller Hermes changes. Merge after #2541: one Highlights group describes its behaviour. ## …
5. [\[feature\] Push handshake: each side names its release, and the app says when they differ](<https://github.com/yw0nam/YUI/issues/2537>)
   issue · 2026-12-11T05:57:24Z
   ## Work description The push transport's handshake names the release on each side: the client's `hello` carries the app's version, and the backend's `ready` carries the version of its integration (the Hermes `yui` platform plugin, the OpenClaw `openclaw-yui` channel). When `read…
6. [feat: the push handshake names each side's release, and the app says when they differ](<https://github.com/yw0nam/YUI/pull/2541>)
   feature · 2026-12-11T05:57:23Z
   ## Summary Each side of the push handshake names its release, and the app says so when they differ. The connection stays up either way. ```diff client → backend { "type": "hello", + "version": "0.8.0", "key": …, "chat_id": … } backend → client { "type": "ready", "chat_id": …, + …
7. [docs: a change's test seams are settled without asking the owner](<https://github.com/yw0nam/YUI/pull/2540>)
   pull_request · 2026-12-11T05:16:43Z
   ## Summary Who settles the test seams of a change. ```diff docs/agent-guide/testing.md § Seams - The seams of a change are agreed with the owner before its first test. + The seams of a change are settled before its first test and named in its spec, + or in the PR body of a chang…
8. [feat!: one function configures the yui platform, and hermes yui key prints its key](<https://github.com/yw0nam/YUI/pull/2539>)
   pull_request · 2026-12-11T05:02:28Z
   ## Summary One function configures the `yui` platform on a Hermes profile. `hermes yui setup` calls it, and so does the YUI entry of `hermes gateway setup`. `hermes yui key` prints the gateway's key, and the app's Connection page shows that command. ```text hermes yui setup [--p…
9. [fix: the yui plugin reads its key through Hermes's secret route](<https://github.com/yw0nam/YUI/pull/2538>)
   pull_request · 2026-12-11T04:26:21Z
   ## Summary Three changes the Hermes plugin catalog's rules ask of the `yui` plugin before it can be listed (`plugin-catalog/README.md` in NousResearch/hermes-agent, rules 10, 11 and 13). ```diff YuiAdapter.__init__ / is_connected - key = extra.key or os.getenv("YUI_PLATFORM_KEY"…
10. [chore: release.sh gives the Hermes plugin the app's version](<https://github.com/yw0nam/YUI/pull/2536>)
   pull_request · 2026-12-11T04:00:35Z
   ## Summary The Hermes `yui` plugin carries the app's version, and `scripts/release.sh` keeps it there. It read `0.1.0` at the v0.6.0, v0.7.0 and v0.8.0 tags, so `hermes plugins list` could not show which release a host runs. ```diff scripts/release.sh <major|minor|patch> src-tau…
11. [chore: catalog herdr v0.3.0](<https://github.com/yw0nam/YUI/pull/2534>)
   pull_request · 2026-12-11T00:55:13Z
   ## Summary The checks do not start on a PR opened by GITHUB_TOKEN; before merging, run `gh pr close <n> && gh pr reopen <n>` once. Lists herdr 0.3.0 in the plugin catalog, from the release https://github.com/yw0nam/YUI/releases/tag/plugin-herdr-v0.3.0. ## Related issues N/A ## R…
12. [docs: v0.8.0 release notes](<https://github.com/yw0nam/YUI/pull/2531>)
   pull_request · 2026-12-11T00:39:54Z
   ## Summary The `## v0.8.0` section of `docs/guide/whats-new.md`, above `## v0.7.0` and in its format: Highlights in six groups, a Breaking changes table, Fixes and smaller changes, Known issues. ```text docs/guide/whats-new.md └─ ## v0.8.0 ├─ ### Highlights (deprecation line for…
