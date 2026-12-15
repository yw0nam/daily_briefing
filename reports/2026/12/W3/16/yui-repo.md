---
source: "yui-repo"
date: "2026-12-16"
generated_at: "2026-12-16T08:00:17+09:00"
summary: "YUI repository: 9 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-15T23:00:17Z"}
---

# YUI repository: 9 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] User motions: add .vrma clips and use them in place of her built-in ones, per character](<https://github.com/yw0nam/YUI/issues/2620>)
   issue · 2026-12-15T09:01:16Z
   ## Work description Let a user add their own `.vrma` clips to an installed YUI, use them in place of her built-in clips per character, mix them into the clips she rotates through, and let the backend agent pick them through `generate_express`. Today this works only from a source…
2. [feat!: user motions: add .vrma clips and use them per character on Body > Motions](<https://github.com/yw0nam/YUI/pull/2628>)
   pull_request · 2026-12-15T09:01:14Z
   ## Summary Users can add their own `.vrma` clips and use them, per character, in place of her built-in clips, inside her clip rotations, and as motions the agent can pick. Every motion choice now lives in one section, Settings › Body › Motions. The Idle motion and Expression mot…
3. [Diary: storyboard and mock](<https://github.com/yw0nam/YUI/issues/2191>)
   issue · 2026-12-15T05:17:06Z
   Part of #2507 (Stage 2 map; moved from the Stage 1 map #2336, closed 2026-12-10) ## Question How does reading her diary look and feel, shown as a storyboard and a mock to react to? Context: - Decided: D-92 (the agent writes entries on its own schedule and hands them over through…
4. [chore(ci): pnpm gates runs ruff and pytest for each Python project the branch touches](<https://github.com/yw0nam/YUI/pull/2619>)
   pull_request · 2026-12-15T04:39:44Z
   ## Summary `pnpm gates` (`scripts/ci/gates.sh`) now runs CI's `python` and `python-lint` commands for each tracked Python project the branch touches, the way it already runs `cargo clippy` and `cargo test` only when the branch touches Rust: ``` for each folder of a tracked pypro…
5. [\[feature\] v0.9.0: rename the push chat transport to the standard term (websocket)](<https://github.com/yw0nam/YUI/issues/2617>)
   issue · 2026-12-15T04:06:32Z
   ## Work description Rename the `push` chat transport to the term established products use for the same connection, everywhere: the `chat_api` value, the settings label, code identifiers, folders, the reference doc, the architecture maps and the plugin docs. Breaking (`CONTRIBUTI…
6. [feat!: the push chat transport is named WebSocket](<https://github.com/yw0nam/YUI/pull/2618>)
   pull_request · 2026-12-15T04:06:31Z
   ## Summary The chat transport that keeps one persistent `/ws` connection to a backend agent was named "push", a word that names one property of it (the backend can speak first) and collides with `Array.push`, the event bus's `push`, the bridge's `push` op, `git push` and push no…
7. [docs: technical terms follow the names established products and specs use](<https://github.com/yw0nam/YUI/pull/2616>)
   pull_request · 2026-12-15T02:51:00Z
   ## Summary Technical concepts (a transport, a protocol, a config key or value, an API, a type) take the term established products and specs use for the same thing. Before such a term is added or renamed, a web search shows how comparable products and the relevant spec name it, a…
8. [\[feature\] v0.9.0: remove the plain LLM presets, the Gemini Quick start and the Responses transport](<https://github.com/yw0nam/YUI/issues/2499>)
   issue · 2026-12-15T02:28:09Z
   ## Work description Remove, in v0.9.0, what #2370 announced as deprecated in v0.8.0. Breaking: the old paths are deleted with no compat layer, fallback or migration (`CONTRIBUTING.md` § Breaking changes). `chat_completions` (typed by hand, for agents without a YUI adapter) and `…
9. [feat!: v0.9.0 removes the plain presets, the Gemini Quick start and the Responses transport](<https://github.com/yw0nam/YUI/pull/2615>)
   pull_request · 2026-12-15T02:28:08Z
   ## Summary v0.9.0 removes what v0.8.0 announced as deprecated. Chat now runs over two transports: `push` (OpenClaw, Hermes Agent) and `chat_completions` (a server typed by hand, for agents without a YUI adapter). ``` src/ contract/types.ts + CHAT_APIS, ChatApi, isChatApi, isPush…
