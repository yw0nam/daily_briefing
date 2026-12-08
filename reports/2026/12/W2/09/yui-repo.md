---
source: "yui-repo"
date: "2026-12-09"
generated_at: "2026-12-09T08:00:20+09:00"
summary: "YUI repository: 15 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-08T23:00:20Z"}
---

# YUI repository: 15 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [docs: match the command row sub-line in the Permissions mock to the shipped copy](<https://github.com/yw0nam/YUI/pull/2457>)
   pull_request · 2026-12-08T14:40:03Z
   ## Summary The Permissions mock now shows the command row sub-line as it shipped in #2456: `<preset> · this exact command in <folder>`. Before, it showed `<preset> · <folder> · this exact command`. The `i18n-wording` test allows one middle dot per string, so the shipped copy cha…
2. [feat: run local commands behind a Run once / session allowance Ask](<https://github.com/yw0nam/YUI/pull/2456>)
   feature · 2026-12-08T14:33:16Z
   ## Summary The character can run a non-interactive shell command in a local folder. The user answers each new command on the Ask card with **Deny**, **Run once**, or **Allow this command here for this session**. Rust holds every answer and runs every command. ``` yui_exec { comm…
3. [feat: write and edit local files under a Read & edit folder grant](<https://github.com/yw0nam/YUI/pull/2452>)
   feature · 2026-12-08T12:57:55Z
   ## Summary The character can write a new file or edit one exact substring in a local file. The user grants this per folder for the session on the same Ask card as reads, now named `Read & edit`. Rust holds the grant and does every write. ``` yui_write_file { path, content, why? …
4. [feat: drop files onto a character window and attach them on send](<https://github.com/yw0nam/YUI/pull/2451>)
   feature · 2026-12-08T12:13:33Z
   ## Summary Files and folders dropped onto a character window become `File · name` / `Folder · name` pills in the composer; read access to them activates only when the message is sent, and the turn tells the backend which files came with it. ``` OS drop on main / pet-* Rust dropp…
5. [\[bug\] The Character menu opened above every display after she fell between displays](<https://github.com/yw0nam/YUI/issues/2433>)
   issue · 2026-12-08T10:55:55Z
   ## Symptoms Once, a right-click on her did not show the Character menu. Rung 3 on a verify bundle of 262b8ea2 (400x600) caught the menu window at (2036,-1521) on a scale-1 display, above every display, so it was invisible. Not reproduced since. ## Steps to reproduce 1. Owner's l…
6. [fix: read a macOS window frame in one native read](<https://github.com/yw0nam/YUI/pull/2450>)
   pull_request · 2026-12-08T10:55:54Z
   ## Summary On macOS a window's frame is now read in one native read, so a read during a move between displays of different scale can no longer come out 2x or 0.5x. ``` screenWindow(win).frame() / contentFrame() / onMoved macOS: invoke("window_frame_logical", { label }) ← new, on…
7. [feat: read and search local files with Ask window consent](<https://github.com/yw0nam/YUI/pull/2448>)
   feature · 2026-12-08T06:52:27Z
   ## Summary A character in `main` or a bound pet window (under Tauri) can read a local text file, list a directory, read a PNG or JPEG, and search file names and lines under a folder, through two new client tools, `yui_read_file` and `yui_search_files`. The first call under a fol…
8. [\[bug\] Her windows disappear when another macOS app goes fullscreen](<https://github.com/yw0nam/YUI/issues/2437>)
   issue · 2026-12-08T05:01:22Z
   ## Symptoms On macOS, when another app enters native fullscreen (Football Manager 27 here), the character window and the windows beside her disappear. #2339 decided that ordinary fullscreen games must not hide her, so the user can play with her beside the game. ## Steps to repro…
9. [fix: her floating windows join every macOS Space, fullscreen apps included](<https://github.com/yw0nam/YUI/pull/2443>)
   pull_request · 2026-12-08T05:01:20Z
   ## Summary When another app enters native macOS fullscreen (FM27 here), it gets its own Space, and her windows stayed behind on the desktop. Her floating windows now set `NSWindowCollectionBehavior` `CanJoinAllSpaces | FullScreenAuxiliary`. That is the pair Electron's `setVisibl…
10. [feat(openclaw): advertise 4 MiB max_turn_bytes and forward turn.images](<https://github.com/yw0nam/YUI/pull/2441>)
   pull_request · 2026-12-08T04:52:28Z
   ## Summary Enables user-attached images (`turn.images`) and large image tool results (`tool_result.images` up to 4 MiB) on the OpenClaw Push channel, matching Hermes: ``` YUI client ──WS (maxPayload: 4 MiB)──► server.ts ◄── ready { chat_id, max_turn_bytes: 4 MiB } (chats.ts) ──►…
11. [feat!: add yui_look_screen builtin tool and remove yui.look.screen()](<https://github.com/yw0nam/YUI/pull/2440>)
   pull_request · 2026-12-08T04:46:43Z
   ## Summary Declares `yui_look_screen` (`{ monitor?: integer }`) as a first-class builtin client tool on `main` under Tauri (reusing `queryScreen` in `src/io/chat/tools/screen-query.ts`) and removes `yui.look.screen()` from `yui_run` (`yui.look.body()` and `yui.look.perch_targets…
12. [\[feature\] Ecosystem: official plugin vs skill selection bar and GitHub Discussions community sharing hub](<https://github.com/yw0nam/YUI/issues/2408>)
   issue · 2026-12-08T04:45:21Z
   Part of #2336. Settled in #2340 (owner decisions, 2026-12-07). ## Work description Document the official Plugin vs Skill vs Backend-attached MCP selection bar and open the zero-backend GitHub community sharing hub for Plugins, Skills, and Profiles (`.yui` presets): 1. **Four-tie…
13. [docs: document plugin selection bar and Discussions sharing hub](<https://github.com/yw0nam/YUI/pull/2417>)
   pull_request · 2026-12-08T04:45:20Z
   ## Summary Documents the four-tier plugin selection bar and the GitHub Discussions sharing hub settled in #2340. The full hub text lives once, in `docs/guide/contribute-a-plugin.md`; the other pages keep what their own reader needs and link it. ``` docs/guide/contribute-a-plugin…
14. [\[bug\] Hermes yui plugin loses the client tools after a plugin install into a running gateway](<https://github.com/yw0nam/YUI/issues/2436>)
   issue · 2026-12-08T04:29:46Z
   ## Symptoms After `hermes plugins install --force` of the yui platform plugin into a Hermes Agent v0.23.2 gateway that is running, the backend model loses every client-declared tool (`yui_run`, `body_action`, `rate_relation`, `address_character`) and `generate_express` falls bac…
15. [fix: the Hermes yui plugin registers its tools at every turn start](<https://github.com/yw0nam/YUI/pull/2442>)
   pull_request · 2026-12-08T04:29:45Z
   ## Summary After `hermes plugins install --force` into a running Hermes v0.23.2 gateway, Hermes drops the yui plugin's tool registrations and re-imports its modules. The connected client keeps the old modules, and their `_declared` fingerprint caches skipped `ctx.register_tool`.…
