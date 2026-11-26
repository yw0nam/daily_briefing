---
source: "yui-repo"
date: "2026-11-27"
generated_at: "2026-11-27T08:16:28+09:00"
summary: "YUI repository: 24 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-11-26T23:16:28Z"}
---

# YUI repository: 24 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [fix!: Chat Completions frames client_context, delegation history per preset, unified chat turns re-anchor idle check-ins](<https://github.com/yw0nam/YUI/pull/2159>)
   pull_request · 2026-11-26T08:54:49Z
   ## Summary Three small consistency fixes from the consistency map, each on its own task branch merged into this integration branch, plus one `.gitignore` line. ``` A1 Chat Completions client_context framing (breaking) src/io/chat/stream/client-context-frame.ts new: tag, header l…
2. [docs: the architecture map keeps one short sentence per part, and map:check caps it](<https://github.com/yw0nam/YUI/pull/2158>)
   pull_request · 2026-11-26T08:54:06Z
   ## Summary The architecture map keeps one short sentence per part, and `map:check` stops the prose from growing back. ``` scripts/ci/architecture-map.mjs + a part role over 200 characters is a map:check problem tests/ci/architecture-map.test.ts + case: a 201-character part role …
3. [\[spike\] Is the architecture map worth its upkeep](<https://github.com/yw0nam/YUI/issues/2156>)
   issue · 2026-11-26T08:13:13Z
   ## Uncertainty / question Is the architecture map (`docs/agent-guide/architecture/map.js`, viewer `index.html`) worth its upkeep: keep it as is, cut it to what agents use, or drop it? ## Why verify now It is a large standing cost. Measured on main 70bbe5de: 7,213 lines; 92 of 21…
4. [Character menu: its own overlay window or growing to the right](<https://github.com/yw0nam/YUI/issues/2145>)
   issue · 2026-11-26T08:08:14Z
   ## Question How does the Character menu stop moving the pet window's left edge: (B) the menu draws in its own transparent window that exists only while the menu is open, around her as today; or (C) the pet window grows to the right only and the menu sits on her right? Decide fro…
5. [ci: the VRT jobs give up on a stalled Playwright install](<https://github.com/yw0nam/YUI/pull/2155>)
   pull_request · 2026-11-26T08:06:48Z
   ## Summary The VRT jobs stop waiting on a stalled Playwright install. - `ci.yml` job `vrt`: `timeout-minutes: 15` on the job, `timeout-minutes: 10` on `pnpm exec playwright install --with-deps webkit`. - `vrt-update.yml` job `update`: the same two limits. Why these values: a nor…
6. [Refactor on touch: where the rules live and how a guard ratchets](<https://github.com/yw0nam/YUI/issues/2149>)
   issue · 2026-11-26T08:02:39Z
   ## Question Code moves to each consistency rule when a change touches it, not in one sweep. Where does each rule live so an implementer and a reviewer meet it at the moment they touch the code (`CONTRIBUTING.md`, `docs/agent-guide/`, a code comment at the canonical helper), and …
7. [\[feature\] yui_run: the backend reads and changes YUI by code through one self-documented API](<https://github.com/yw0nam/YUI/issues/2123>)
   issue · 2026-11-26T07:50:46Z
   ## Work description The backend agent gets one way to read and change YUI by code: a declared client tool, `yui_run`, runs a short script against a small, self-documented `yui` API and returns the result. It replaces the bridge tools and gathers every on-demand read and action b…
8. [feat!: the backend reaches look, Threads, terminals, plugins and the guides through yui_run](<https://github.com/yw0nam/YUI/pull/2148>)
   pull_request · 2026-11-26T07:50:45Z
   ## Summary PR B of #2123: `yui_run` becomes the one way the backend reaches look, Threads, terminals, plugin tools and skills, and the guides. PR A (#2133) moved settings, state and info. ``` before after declared: look yui.look.body() / perch_targets() / screen() (main only) on…
9. [TS and Rust: one source for shared names and limits](<https://github.com/yw0nam/YUI/issues/2152>)
   issue · 2026-11-26T07:49:56Z
   ## Question How can TS and Rust share one source for the names and limits both sides must agree on, without hand-copying? Today they agree by comment only: card-import error strings matched by spelling (`card-io.ts` vs `card_import.rs`), event and window names as bare strings on…
10. [Ctrl+wheel resize: fix the jump or accept it](<https://github.com/yw0nam/YUI/issues/2146>)
   issue · 2026-11-26T07:45:55Z
   ## Question Does Ctrl+wheel resize need a fix, and which? It keeps her feet in place by anchoring at the bottom centre, so the left edge moves, and it writes size and position in two calls (`wire-window-sources.ts:179-180`) where `set_frame_logical` writes one. Decide from the m…
11. [Measure: an overlay window's first frames and a Ctrl+wheel resize](<https://github.com/yw0nam/YUI/issues/2144>)
   issue · 2026-11-26T07:44:58Z
   ## Question Do (a) a transparent always-on-top overlay window shown beside her, and (b) a Ctrl+wheel resize of her pet window, show her displaced or blank for any frame? Measure on macOS with the method in the [#2098 measurement comment](https://github.com/yw0nam/YUI/issues/2098…
12. [Scope and recurrence guards for pet-window resizes and several open characters](<https://github.com/yw0nam/YUI/issues/2143>)
   issue · 2026-11-26T07:22:50Z
   ## Question Which defects does each area fix, and what guard stops each kind from coming back? (Settled while charting the map.)
13. [Drops as a first-class record: persist them, and who reads them?](<https://github.com/yw0nam/YUI/issues/2112>)
   issue · 2026-11-26T04:18:01Z
   Part of #2108 ## Question Should the drops be a first-class record? Today: - Only `global_gap` drops and screen skips become skip records. - Every other drop reason lives in a 50-entry memory ring (`recordDrop`). It is read only by the dev console and is lost on restart. - Bus o…
14. [Where does "worth speaking" live: client firing rules or a backend pick over candidates?](<https://github.com/yw0nam/YUI/issues/2111>)
   issue · 2026-11-26T03:48:54Z
   Part of #2108 ## Question Where does "worth speaking" live? The client's firing rules decide today: idle minutes, active hours, pace, caps. The alternative is a backend judgment over candidates: the client hands over what is pending and the backend picks one or stays silent. Fir…
15. [\[bug\] yui_run: the model gets null from help(), and the Settings request card takes two clicks](<https://github.com/yw0nam/YUI/issues/2134>)
   issue · 2026-11-26T02:47:10Z
   ## Symptoms Found by the runtime evidence for #2133 (verify bundle, real model GPT-OSS-120B over Chat Completions). 1. **The model never sees the API.** In all four runs, its first `yui_run` call was `help()` without `return`, so it received `{"status":"completed","result":null}…
16. [fix!: yui_run shows the model its API and the user's answers, and the Settings request card answers on one click](<https://github.com/yw0nam/YUI/pull/2141>)
   pull_request · 2026-11-26T02:47:08Z
   ## Summary The #2133 real-model turn failed: the model called `help()` without `return`, got `null`, and never saw the API, and the Settings request card took two clicks. This PR fixes both and gives the Settings request its own card. ``` yui_run ├─ description: "Start with retu…
17. [One attention budget or a rule per source for self-started turns?](<https://github.com/yw0nam/YUI/issues/2110>)
   issue · 2026-11-26T02:20:46Z
   Part of #2108 ## Question Should the client admit self-started turns through one attention budget, or keep a rule per source? Today each source latches its own "already fired" state: - the schedule source marks a cue fired at push time; - proactive cues re-anchor `lastFired` at …
18. [\[spike\] herdr support: the character reads coding-agent sessions and relays instructions through herdr](<https://github.com/yw0nam/YUI/issues/2072>)
   issue · 2026-11-26T02:20:23Z
   ## Uncertainty / question Should YUI support [herdr](https://github.com/herdrdev/herdr), a terminal workspace manager for coding agents, so the character can tell the user what each session is doing and pass the user's instructions to a session? herdr runs agents (Claude Code, C…
19. [\[bug\] The chip details sheet keeps its old fit when the chip column moves](<https://github.com/yw0nam/YUI/issues/2135>)
   issue · 2026-11-26T01:18:13Z
   ## Symptoms In the character window, a signal's details sheet keeps the fit it was given at open when the chip column moves. Since #2131 the column moves up with an inline `translateY` while a speech bubble or an Ask card shows, and back down when it goes (`src/ui/surfaces/chip-…
20. [fix: the chip details sheet is fitted again when the chip column moves](<https://github.com/yw0nam/YUI/pull/2140>)
   pull_request · 2026-11-26T01:18:11Z
   ## Summary The chip details sheet is fitted again when the chip column moves, and follows the column's slide without a jump. ``` chip-column.ts:144 column.style.transform = translateY(-shift) (bubble / Ask card shows or hides) │ MutationObserver on the column's `style` signal-ch…
21. [\[bug\] A long character name widens the settings rail](<https://github.com/yw0nam/YUI/issues/2138>)
   issue · 2026-11-26T01:17:58Z
   ## Symptoms The settings rail widens to fit the edited character's name. The rail's character heading `.yui-tabs__group` (`src/ui/quick-controls/settings-panel.tsx:50`) has `white-space: nowrap; overflow: hidden; text-overflow: ellipsis` (`src/ui/quick-controls/quick-controls.cs…
22. [fix: a long character name ellipsizes in the settings rail instead of widening it](<https://github.com/yw0nam/YUI/pull/2139>)
   pull_request · 2026-11-26T01:17:57Z
   ## Summary The settings rail's group heading `.yui-tabs__group` gets `contain: inline-size` (`src/ui/quick-controls/quick-controls.css:107`), so the edited character's name no longer sets the rail's min-content width. The heading already had `white-space: nowrap; overflow: hidde…
23. [\[feature\] The settings panel keeps the icon rail until its labelled rail leaves the body as wide](<https://github.com/yw0nam/YUI/issues/2136>)
   issue · 2026-11-26T01:17:40Z
   ## Work description The settings panel switches between its wide layout (a labelled tab rail) and its narrow layout (an icon-only rail) on one container breakpoint, `@container (width <= 30rem)`, repeated in five rules (`src/ui/quick-controls/quick-controls.css:384`, `controls.c…
24. [feat: the settings panel keeps the icon rail until the labelled rail leaves the body as wide](<https://github.com/yw0nam/YUI/pull/2137>)
   feature · 2026-11-26T01:17:39Z
   ## Summary The settings panel's "narrow panel" breakpoint moves from `30rem` to `39rem` in the five rules that share it: ``` src/ui/quick-controls/quick-controls.css:384 rail drops to icons src/ui/quick-controls/controls.css:457 wrapped controls span the row src/ui/quick-control…
