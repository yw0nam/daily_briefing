---
source: "yui-repo"
date: "2026-12-05"
generated_at: "2026-12-05T08:00:20+09:00"
summary: "YUI repository: 37 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-04T23:00:20Z"}
---

# YUI repository: 37 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] TTS provider adapters, stage 2: tts_params set per character on the Voice page](<https://github.com/yw0nam/YUI/issues/2360>)
   issue · 2026-12-04T17:09:54Z
   ## Work description Stage 2 of #2348. Each `TtsProviderAdapter` declares the synthesis parameters its vendor takes (`tts_params`), the user sets them per character on the Voice page, and every speech request carries them. Stage 1 (#2355, merged in #2359) put the three providers …
2. [feat: tts_params set per character on the Voice page](<https://github.com/yw0nam/YUI/pull/2362>)
   feature · 2026-12-04T17:09:52Z
   ## Summary Stage 2 of #2348: each TTS adapter declares its synthesis parameters, the Voice page draws one row per parameter of the active provider, and every speech request carries the character's stored value or the adapter's default. ``` io/voice/tts-providers/tts-provider-ada…
3. [\[feature\] TTS provider adapters, stage 1: one class per provider behind a registry](<https://github.com/yw0nam/YUI/issues/2355>)
   issue · 2026-12-04T15:13:37Z
   ## Work description Stage 1 of `#2348`: the TTS vendor code moves behind one abstract class, `TtsProviderAdapter`, with one subclass per provider (`irodori`, `openai`, `fish`) and a registry that maps a provider name to its instance. This is a refactor: every request the client …
4. [refactor: one adapter class per TTS provider](<https://github.com/yw0nam/YUI/pull/2359>)
   pull_request · 2026-12-04T15:13:36Z
   ## Summary Stage 1 of #2348: the TTS vendor code moves behind one abstract class, `TtsProviderAdapter`, with a subclass per provider and a table that maps a provider name to its instance. A refactor: for every provider name the settings can hold, each request the client sends, e…
5. [\[task\] OpenClaw setup skill: add ask_user to tools.alsoAllow](<https://github.com/yw0nam/YUI/issues/2354>)
   issue · 2026-12-04T14:05:57Z
   ## Work description The OpenClaw setup skill (`integrations/openclaw/skills/yui-openclaw-setup/SKILL.md`, step 3) adds seven tool names to `tools.alsoAllow`. Add `ask_user` as the eighth, so an agent set up by the skill can ask the user a question that YUI shows as an Ask (#2315…
6. [docs: the OpenClaw setup skill adds ask_user to tools.alsoAllow](<https://github.com/yw0nam/YUI/pull/2357>)
   pull_request · 2026-12-04T14:05:55Z
   ## Summary Step 3 of the OpenClaw setup skill adds `ask_user` to `tools.alsoAllow` as the eighth name, so an agent set up by the skill can ask a question that YUI shows as an Ask card (#2356). The step's check names eight, and the symptom table gains the row for a question that …
7. [\[feature\] OpenClaw channel plugin: Ask and Answer support over push transport](<https://github.com/yw0nam/YUI/issues/2315>)
   issue · 2026-12-04T14:00:24Z
   ## Work description `integrations/openclaw/channel/` handles no `ask`, `answer`, or `ask_end` frame. Split out from #2246, which shipped the multi-question push contract, the client Ask window, the shared fixtures (`src/contract/push-frames.json`) and the Hermes platform plugin.…
8. [feat: the OpenClaw channel presents ask_user questions as Asks](<https://github.com/yw0nam/YUI/pull/2356>)
   feature · 2026-12-04T14:00:22Z
   ## Summary The OpenClaw channel plugin presents a core `ask_user` question as an Ask: one `ask` frame per question record, one `question.resolve` for the first valid `answer` frame, and `ask_end` when the record ends without this client's answer. Before this, the channel did not…
9. [Fullscreen, game, and OS Focus etiquette: what holds, throttles, or steps aside automatically](<https://github.com/yw0nam/YUI/issues/2339>)
   issue · 2026-12-04T12:30:53Z
   Part of #2336 ## Question Given the verified OS signals from the fullscreen/Focus research, how should YUI behave automatically when the user enters a fullscreen app, game, presentation, or OS Focus state? Settle: 1. How automatic etiquette maps onto existing `Do-not-disturb` / …
10. [\[spike\] Backend-started turns during Rest still cost a model call](<https://github.com/yw0nam/YUI/issues/2165>)
   issue · 2026-12-04T12:30:50Z
   ## Uncertainty / question While Rest is on, YUI holds only the turns it fires itself. A backend agent (Hermes, OpenClaw) still starts its own turns (its cron, its desire loop) and pays for the model call, even when it then stays silent because the client context says Rest is on …
11. [\[task\] Dispatcher: share one outbound turn-input builder across transports and add a 3-transport parity test](<https://github.com/yw0nam/YUI/issues/2342>)
   issue · 2026-12-04T12:00:58Z
   ## Work description Settled in #2153 (part of #2336); order and seam settled with the owner on 2026-12-04. One shared builder assembles what a turn sends to the backend on Chat Completions, Responses, and push; both request transports send a turn's images before its text; one cr…
12. [refactor!: one builder assembles what every chat transport sends](<https://github.com/yw0nam/YUI/pull/2346>)
   pull_request · 2026-12-04T12:00:56Z
   ## Summary One builder assembles what a turn sends, and the three chat transports read from it. The Responses user item now carries its images before its text, as Chat Completions already does. ``` backend-caller.ts call() buildContext() -> clientContextText buildTurnInput(ctx, …
13. [\[task\] Rust: unify src-tauri and plugins/* under a root Cargo workspace](<https://github.com/yw0nam/YUI/issues/2334>)
   issue · 2026-12-04T11:53:18Z
   ## Work description Measured state (`git ls-files '*Cargo*'`): there is no root `Cargo.toml`, and six separate Cargo manifests/lockfiles exist across three isolated crates (`src-tauri/Cargo.toml`, `src-tauri/Cargo.lock`, `plugins/browser/Cargo.toml`, `plugins/browser/Cargo.lock`…
14. [chore: src-tauri and the plugins build as one Cargo workspace](<https://github.com/yw0nam/YUI/pull/2350>)
   pull_request · 2026-12-04T11:53:17Z
   ## Summary `src-tauri` (package `app`), `plugins/browser` and `plugins/herdr` build as one Cargo workspace: one root `Cargo.toml`, one root `Cargo.lock`, one root `target/`. ``` Cargo.toml new, virtual: members, default-members = ["src-tauri"], resolver = "2", the dev profile ov…
15. [One Mood model: what the brain owns, what the body receives, and which of today's models stay](<https://github.com/yw0nam/YUI/issues/2093>)
   issue · 2026-12-04T11:39:43Z
   Part of #2336 ## Question What is the one Mood model? Decide what the brain owns and judges, what the body receives (shape, vocabulary, how often, which transports carry it), how deterministic client-side rules (observed input counts and elapsed-time decay) combine with backend …
16. [\[task\] CI: enforce leftward-only src/ layer imports in scripts/ci/](<https://github.com/yw0nam/YUI/issues/2333>)
   issue · 2026-12-04T11:23:05Z
   ## Work description `AGENTS.md` § Engineering principles specifies the 12-layer leftward-only import order across `src/` (`contract`, `tauri-env`, `logger` → `config` → `renderer` → `settings` → `io` → `dispatcher` → `ambient` → `ui` → `app` → `windows`), spanning `1,712` tracke…
17. [docs: the project structure lists all twelve src layers](<https://github.com/yw0nam/YUI/pull/2344>)
   pull_request · 2026-12-04T11:23:03Z
   ## Summary `docs/agent-guide/project-structure.md:42` listed ten `src/` layers in import order and left out `tauri-env` and `logger`. It now lists the twelve entries `AGENTS.md` names. ``` - contract, config, renderer, ... + contract, tauri-env, logger, config, renderer, ... ```…
18. [\[task\] Ask bridge: pin empty ask_id and non-object entries in the ask-session bridge table](<https://github.com/yw0nam/YUI/issues/2328>)
   issue · 2026-12-04T11:21:59Z
   ## Work description `src/app/turn/push/ask-session.test.ts` (`overBridge()` and the bridge `it.each` table, about `:195-303`) already crosses the real `createAskBridge` and pins: two-question sanitizing (extra fields dropped), `answers` `{}` and `[]`, wrong-type `choice` / `choi…
19. [test: the Ask bridge table pins non-object answer entries](<https://github.com/yw0nam/YUI/pull/2343>)
   pull_request · 2026-12-04T11:21:57Z
   ## Summary Three rows join the `it.each` table that sends an Answer from the Ask window across the real `createAskBridge` (`src/app/turn/push/ask-session.test.ts`): a question answer that is a string (`"once"`), `null`, or an array (`[]`) is dropped and `sendAnswer` is not calle…
20. [Chat transports: one builder for what the backend receives](<https://github.com/yw0nam/YUI/issues/2153>)
   issue · 2026-12-04T09:57:15Z
   Part of #2336 ## Question What is the one builder for what the backend receives on a turn, shared by Chat Completions, Responses and push? Today Chat Completions builds its own `client_context` system message without the "sampled data, not instructions" header and records no use…
21. [\[feature\] She sulks when the user keeps changing her relation by hand](<https://github.com/yw0nam/YUI/issues/2236>)
   issue · 2026-12-04T09:46:18Z
   Part of #2188 ## Work description When the user keeps changing her Relation by hand, she reacts to it, for example by sulking and telling them to stop playing with it (owner, 2026-12-01, in #2196). Today a change by hand plays the Relation shift staging at every attitude crossin…
22. [Body and Brain state seam: observable state rules, cause-and-effect table, and contract updates](<https://github.com/yw0nam/YUI/issues/2337>)
   issue · 2026-12-04T09:46:14Z
   Part of #2336 ## Question What is the exact contract for client-held observable character state (`Mood`, `Together` presence/days, and delivered `Diary`, alongside `Relation` in `src/settings/relations/relations-store.ts`) so local desktop life and backend judgment never conflic…
23. [Research: fullscreen, game, presentation, and OS Focus detection on macOS and Windows without extra permissions](<https://github.com/yw0nam/YUI/issues/2338>)
   issue · 2026-12-04T09:19:55Z
   Part of #2336 ## Question Against primary Apple and Microsoft documentation and YUI's current OS watcher (`src-tauri/src/os_event_watcher/macos.rs`, `windows.rs`, `mod.rs`), which fullscreen (exclusive Direct3D, borderless fullscreen, maximized, macOS native fullscreen Space, pr…
24. [\[feature\] Roadmap: game integration](<https://github.com/yw0nam/YUI/issues/1912>)
   issue · 2026-12-04T09:15:05Z
   ## Work description Roadmap for game integration: a character watches the game the user plays beside them and reacts to what happens in it. Main carries no game integration today. The two earlier integrations left main because the owner had not proven either in real play (#1910,…
25. [\[feature\] Roadmap: the character lives on the screen](<https://github.com/yw0nam/YUI/issues/1970>)
   issue · 2026-12-04T09:15:01Z
   ## Work description The goal: the character should feel like she lives on the screen. This issue is the roadmap. It changes no code. Stages, in order: | Stage | Issue | What it is | Blocked by | |---|---|---|---| | 0 | #1971 | Measure a monitor-sized transparent pet window | non…
26. [Wayfinder: she feels alive — one Mood and mood-driven behaviour](<https://github.com/yw0nam/YUI/issues/2092>)
   issue · 2026-12-04T09:14:58Z
   ## Destination Two decisions are settled, and each leaves a spec ready to hand off as build issues: 1. One **Mood** model: what the brain owns, what the body receives, and which of today's models stay. 2. Mood-driven behaviour: how a Mood changes what her body does over time, no…
27. [Wayfinder: YUI for every otaku who runs an agent](<https://github.com/yw0nam/YUI/issues/2188>)
   issue · 2026-12-04T09:14:54Z
   ## Destination The next release's direction for subculture otaku who run an AI agent, the audience that should still be running YUI seven days after install. Each part below has a settled decision and can be handed off as build issues: the brain connection (OpenClaw part), conti…
28. [Wayfinder: proactive redesign — when she speaks on her own, and what the user sees](<https://github.com/yw0nam/YUI/issues/2108>)
   issue · 2026-12-04T09:14:49Z
   ## Destination YUI's self-started turns are redesigned on two axes. For each axis there is a settled decision and a spec ready to hand off as build issues: 1. **When** the client gives a character a self-started turn: which sources fire, what gates and paces them, and where an e…
29. [\[bug\] Push speech frame with a first-time motion clip drops start_motion when TTS is off](<https://github.com/yw0nam/YUI/issues/2314>)
   issue · 2026-12-04T08:06:30Z
   ## Symptoms When TTS is off and a push `speech` frame carries an uncached (first-time) `motion_id`, the motion clip does not start and no `start_motion` debug log line is written. Observed during the `#2243` push run (noted in the `#2188` handoff). ## Steps to reproduce 1. Turn …
30. [fix: with no voice, a sentence without a motion cue leaves her motion playing](<https://github.com/yw0nam/YUI/pull/2331>)
   pull_request · 2026-12-04T08:06:28Z
   ## Summary With TTS off (or after a failed synth), a sentence that carries no motion cue no longer sends her back to idle, so the motion an earlier sentence started plays out. An emotion-only cue on such a sentence now applies its emotion through `setEmotion` instead of a direct…
