---
source: "yui-repo"
date: "2026-12-11"
generated_at: "2026-12-11T08:00:18+09:00"
summary: "YUI repository: 50 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-10T23:00:18Z"}
---

# YUI repository: 50 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] Profile-build skill: a character card becomes a Hermes or OpenClaw agent profile, with a router skill and a speaking skill](<https://github.com/yw0nam/YUI/issues/1958>)
   issue · 2026-12-10T16:00:43Z
   ## Work description Add one skill that turns a character card (chara_card_v2) into a backend-agent profile, for Hermes and for OpenClaw, so a character written as a YUI card also runs on the push transport, where the client sends no card and the backend carries the persona itsel…
2. [feat: the profile-build skill places a profile on OpenClaw](<https://github.com/yw0nam/YUI/pull/2533>)
   feature · 2026-12-10T16:00:41Z
   ## Summary The page that places an agent profile on OpenClaw, an example built for it, and the OpenClaw row in the builder's placement table. With it the profile-build skill covers both backend agents that have an adapter here. ```text integrations/openclaw/persona/ ├─ place.md …
3. [feat: a profile-build skill turns a character card into an agent profile, with Hermes as the first target](<https://github.com/yw0nam/YUI/pull/2532>)
   feature · 2026-12-10T15:31:52Z
   ## Summary On the push transport YUI sends no card, so the backend agent carries the persona. This adds the skill that turns one character card into an **agent profile** (a persona file `SOUL.md` and one tastes skill), the page that places such a profile on Hermes Agent, and an …
4. [\[feature\] Every self-started candidate leaves a record line in the 14-day turn log, read through yui.waiting.ended](<https://github.com/yw0nam/YUI/issues/2332>)
   issue · 2026-12-10T15:09:59Z
   ## Work description Every self-started candidate leaves one line in the 14-day turn log, and the backend reads those lines on demand through `yui_run`, so "why didn't she speak?" has an answer. This builds the second half of [Drops as a first-class record: persist them, and who …
5. [feat!: every self-started candidate leaves a record line, read through yui.waiting.ended](<https://github.com/yw0nam/YUI/pull/2530>)
   pull_request · 2026-12-10T15:09:57Z
   ## Summary Every turn a character considered starting on her own now leaves one line in the day's turn record file when it ends, saying what kept it waiting and how it ended. She reads those lines with `yui.waiting.ended(hours?)`, so she can answer "why didn't you say anything a…
6. [chore: herdr 0.3.0](<https://github.com/yw0nam/YUI/pull/2523>)
   pull_request · 2026-12-10T14:46:21Z
   ## Summary The herdr plugin's version moves from 0.2.0 to 0.3.0, so the 30 s settle of #2517 can be released. ``` plugins/herdr/Cargo.toml version = "0.3.0" plugins/herdr/.claude-plugin/plugin.json "version": "0.3.0" Cargo.lock herdr 0.3.0 (one line) ``` `plugins/catalog.json` s…
7. [docs: a router skill and a speaking skill for the agent behind a character](<https://github.com/yw0nam/YUI/pull/2529>)
   pull_request · 2026-12-10T14:36:56Z
   ## Summary Two skills for the agent behind a character: a router it reads first, and a skill on how to speak through YUI. ``` skills/yui/SKILL.md the router: what YUI is to the agent, then one line per job with the skill to read and the moment to read it skills/yui-speaking/SKIL…
8. [\[spike\] Extensibility and contributor DX: plugin author toolkit, manifest/motion schema gates, and contributor guides](<https://github.com/yw0nam/YUI/issues/2374>)
   issue · 2026-12-10T14:23:33Z
   ## Uncertainty / question An audit of YUI's customization and contribution paths (2026-12-05) found strong runtime foundations — language-agnostic MCP stdio plugins with a first-enable consent gate, checksummed `plugins/catalog.json`, registry-driven `TtsProviderAdapter`s, and `…
9. [\[chore\] Docs: a walkthrough for backend authors and a smallest plugin to copy](<https://github.com/yw0nam/YUI/issues/2522>)
   issue · 2026-12-10T14:23:02Z
   ## Work description An author of a new backend is pointed straight at the wire reference (`README.md:92` → `docs/reference/push-transport.md`), and a plugin author has no complete example to copy. - `docs/guide/write-a-backend.md`: a walkthrough in the order transport and handsh…
10. [docs: a walkthrough for backend authors and a smallest plugin to copy](<https://github.com/yw0nam/YUI/pull/2528>)
   pull_request · 2026-12-10T14:23:00Z
   ## Summary Two guides for people who extend YUI: a walkthrough of the push contract for a backend author, and a smallest plugin to copy. ``` docs/guide/write-a-backend.md new: eight sections, each a summary of one part of docs/reference/push-transport.md with a link to the secti…
11. [feat: the default character card is the v3 Yui persona, and a card field holds 8000 characters](<https://github.com/yw0nam/YUI/pull/2527>)
   feature · 2026-12-10T14:12:08Z
   ## Summary The default character cards in `configs/persona.json` (`ja`, `ko`, `en`) become the v3 Yui persona, and a card field holds 8000 characters instead of 4000, because the English description is 6,712 characters long. ``` configs/persona.json cards.ja / cards.ko / cards.e…
12. [\[bug\] A pet window's webview can create a window under another preset's label](<https://github.com/yw0nam/YUI/issues/2505>)
   issue · 2026-12-10T13:59:30Z
   ## Symptoms A pet window's webview can create a window under another preset's label. `src-tauri/capabilities/default.json:21` grants `core:webview:allow-create-webview-window` to `main` and every `pet-*` window, and Tauri's command builds the window from the caller's options wit…
13. [fix: a pet window can no longer create a window under another preset's label](<https://github.com/yw0nam/YUI/pull/2526>)
   pull_request · 2026-12-10T13:59:29Z
   ## Summary Every pet window held Tauri's `core:webview:allow-create-webview-window`, so the webview of one character could create a window under another preset's label and inherit that label's capabilities. That grant is gone. One Rust command now creates every window, and it de…
14. [\[chore\] A test checks the motion registry, its clip files and the catalog page against each other, with an add-a-motion guide](<https://github.com/yw0nam/YUI/issues/2520>)
   issue · 2026-12-10T13:53:55Z
   ## Work description Adding a bundled motion touches three places with no check that they agree: the entry in `configs/motions.json`, the clip under `public/motions/`, and the row in the catalog table of `docs/guide/motions.md`. `src/config/validators/motions.ts` does not look at…
15. [test: the motion registry, its clip files and the catalog page are checked against each other](<https://github.com/yw0nam/YUI/pull/2525>)
   pull_request · 2026-12-10T13:53:54Z
   ## Summary Nothing checked that `configs/motions.json`, the clip files under `public/motions/` and the catalog table of `docs/guide/motions.md` agree. One block in `src/config/configs.test.ts` now does, and a guide lists the steps for adding a motion. ``` src/config/configs.test…
16. [\[chore\] The checked-in plugins/catalog.json is parsed by the app's catalog parser in CI](<https://github.com/yw0nam/YUI/issues/2521>)
   issue · 2026-12-10T13:45:53Z
   ## Work description `plugins/catalog.json` is parsed only at runtime, from the URL a release serves (`src-tauri/src/mcp_host/catalog.rs:228-240`). A malformed entry merged into the file is found by users, not by CI. A catalog-only PR, such as the one the plugin release workflow …
17. [test: plugins/catalog.json is parsed by the app's own catalog parser](<https://github.com/yw0nam/YUI/pull/2524>)
   pull_request · 2026-12-10T13:45:52Z
   ## Summary `plugins/catalog.json` was parsed only at runtime, from the URL a release serves. A test now feeds the checked-in file to the app's own parser, and a catalog-only PR runs the Rust tests. ``` src-tauri/src/mcp_host/catalog.rs fetch() ──calls──▶ pub(crate) fn parse(byte…
18. [\[feature\] Character window: a smaller speech bubble that recedes, a Bubble display setting, and a status label of icons](<https://github.com/yw0nam/YUI/issues/2512>)
   issue · 2026-12-10T11:45:57Z
   ## Work description The owner finds the character window cluttered: the speech bubble covers most of her body at 0.93 opacity, so the desktop behind it cannot be seen, and the status label above her head carries words (Resting · until 08:00, Click-through · Off in tray, the runn…
19. [feat!: declutter the character window: a receding bubble, Bubble display, and a status label of icons (#2512)](<https://github.com/yw0nam/YUI/pull/2518>)
   pull_request · 2026-12-10T11:45:56Z
   ## Summary The character window shows less over her. The speech bubble is smaller and recedes after she has spoken. A Bubble display setting replaces "keep bubble until dismissed" and adds a Voice only mode. The status label rests as icons and shows each detail in place. ``` cha…
20. [\[bug\] herdr plugin signals pane states the user resolves at the terminal within seconds](<https://github.com/yw0nam/YUI/issues/2516>)
   issue · 2026-12-10T08:55:28Z
   ## Symptoms The herdr plugin signals every transition of a pane into `done` or `blocked` at once. A pane whose agent asks a permission prompt per command, answered at the terminal by the user, flips `blocked` → `working` → `blocked`, and each re-entry is one `urgent` signal, whi…
21. [fix: herdr signals a pane state only after it holds for 30 s](<https://github.com/yw0nam/YUI/pull/2517>)
   pull_request · 2026-12-10T08:55:27Z
   ## Summary The herdr watcher signals a pane state only after the pane has stayed in it for 30 s. A move into `done` or `blocked` starts a settle for that pane, and any other move of the pane within the settle cancels it. A `blocked` the user answers at the terminal, or a `done` …
22. [chore: list the fm27 community plugin in the catalog](<https://github.com/yw0nam/YUI/pull/2515>)
   pull_request · 2026-12-10T08:41:59Z
   ## Summary Lists the first community plugin: `fm27` (https://github.com/yw0nam/fm27-bridge), the Football Manager 27 bridge's MCP server and skill, kept in that repo's `plugin/` folder. ```json { "id": "fm27", "repo": "yw0nam/fm27-bridge", "path": "plugin", "platforms": ["darwin…
23. [feat: a community catalog entry names the plugin's folder in its repo](<https://github.com/yw0nam/YUI/pull/2514>)
   feature · 2026-12-10T08:34:57Z
   ## Summary A community catalog entry can name the folder that holds the plugin in its repo, for repos that keep the plugin beside other code (fm27-bridge keeps it in `plugin/`). ``` plugins/catalog.json community entry { "id", "repo", "path"?, "platforms" } path: repo-relative f…
24. [\[feature\] Allow all commands: a session-wide yui_exec allowance per character, behind a warning](<https://github.com/yw0nam/YUI/issues/2497>)
   issue · 2026-12-10T06:17:20Z
   ## Work description Add an "Allow all commands" mode for `yui_exec`, decided by the owner on 2026-12-10 in place of an auto-approval judge (#2446). - **Scope.** One character, the current app session. While it is on, every `yui_exec` call from that character runs without the Ask…
25. [feat: allow all commands for a character until YUI quits](<https://github.com/yw0nam/YUI/pull/2511>)
   feature · 2026-12-10T06:17:19Z
   ## Summary "Allow all commands": per character, for the app session, every `yui_exec` call runs without the Ask card. It turns on only from the yui_exec Ask card behind a warning, and ends on the status label's Turn off, Take back in Settings › Permissions, Start fresh, or quit.…
26. [docs: send feature ideas to the Discussions Ideas category through one form](<https://github.com/yw0nam/YUI/pull/2508>)
   pull_request · 2026-12-10T04:55:49Z
   ## Summary One path for feature requests: Discussions › Ideas, with a short form. Issues stay for bugs and agreed build work. ``` .github/DISCUSSION_TEMPLATE/ideas.yml new form for the Ideas category: what, when you would use it (and how often), setup (optional) .github/ISSUE_TE…
27. [Wayfinder: Stage 1 foundation — body state seam, desktop etiquette, daily help, diary, and feature-slice layout](<https://github.com/yw0nam/YUI/issues/2336>)
   issue · 2026-12-10T04:48:40Z
   ## Destination Settle the Stage 1 design and boundary decisions across YUI's three pillars and incremental repository layout — the Body/Brain observable-state seam, one cross-transport turn builder, the one Mood model and mood/context-driven desktop behaviour, automatic fullscre…
28. [chore: make the openclaw-yui package publishable on ClawHub](<https://github.com/yw0nam/YUI/issues/2495>)
   issue · 2026-12-10T04:48:30Z
   ## Work description The owner decided on 2026-12-10 (D-213) to list the `openclaw-yui` channel plugin on ClawHub, the OpenClaw plugin registry. ClawHub refuses an external code plugin that lacks `openclaw.build.openclawVersion` in `package.json`: - openclaw/clawhub `docs/cli.md`…
29. [chore: make the openclaw-yui package publishable on ClawHub](<https://github.com/yw0nam/YUI/pull/2496>)
   pull_request · 2026-12-10T04:48:29Z
   ## Summary Adds the one field ClawHub requires of an external code plugin, plus a listing icon, to `integrations/openclaw/channel/package.json`. ``` package.json ├─ openclaw.build.openclawVersion = "2026.11.12" (new) └─ files += "assets" (new) assets/icon.png (new, copy of src-t…
30. [\[spike\] Retire plain chat backends: YUI connects to agent backends and runs backend-less features without one](<https://github.com/yw0nam/YUI/issues/2370>)
   issue · 2026-12-10T04:48:17Z
   ## Uncertainty / question **Owner direction (2026-12-05):** YUI retires plain chat backends step by step. A backend is an agent: Hermes Agent, OpenClaw, or another agent backend. With no agent connected, YUI offers only the features that work without a backend. This continues D-…
