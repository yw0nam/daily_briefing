---
source: "yui-repo"
date: "2026-12-03"
generated_at: "2026-12-03T08:00:17+09:00"
summary: "YUI repository: 28 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-02T23:00:17Z"}
---

# YUI repository: 28 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] React rollout: the character menu renders with React on Base UI Menu](<https://github.com/yw0nam/YUI/issues/2263>)
   issue · 2026-12-02T15:09:06Z
   ## Work description D-143. `src/ui/character-menu` (755 lines in DOM-touching files; 488 DOM-free: items, layout, keys, glyphs) renders with React in its own window (`src/windows/character-menu-main.ts`), on Base UI Menu / Context Menu where they fit. The window placement (`plan…
2. [refactor: the Character menu renders with React](<https://github.com/yw0nam/YUI/pull/2275>)
   pull_request · 2026-12-02T15:09:04Z
   ## Summary The Character menu now renders with React, inside its own root, and looks and behaves as before. Before the port, `createCharacterMenu` built every node by hand. Now it keeps its controller and draws through one snapshot store: ``` createCharacterMenu (facade: phase m…
3. [\[feature\] Each React root renders inside an error boundary](<https://github.com/yw0nam/YUI/issues/2256>)
   issue · 2026-12-02T13:45:40Z
   ## Work description #1984 decided one error boundary per React root, but `src` has none (`git grep -nE 'ErrorBoundary|componentDidCatch|getDerivedStateFromError' -- src` returns 0 on main 071bbcff7). The roots today: `src/ui/quick-controls/quick-controls.ts:698`, `src/ui/setting…
4. [feat: each React root renders inside an error boundary](<https://github.com/yw0nam/YUI/pull/2274>)
   feature · 2026-12-02T13:45:39Z
   ## Summary Every React root mounts through one helper, `mountReactRoot`, which renders it inside one `react-error-boundary` boundary. A render error shows a fallback in that root and logs `render_failed`; the rest of the window keeps working. ``` src/ui/react-root/ mount-react-r…
5. [docs: React conventions for components, hooks and facades](<https://github.com/yw0nam/YUI/pull/2273>)
   pull_request · 2026-12-02T12:44:25Z
   ## Summary Written React conventions for the rest of the React rollout, centred on component separation and reuse, plus the CI checks that hold them. ``` docs/agent-guide/react.md new: 13 sections (separation, reuse, layout, shape, facade, state, effects, refs, styling, islands,…
6. [\[feature\] Composing-file tests pass YUI modules through deps instead of vi.mock (windows/*-main, wire-locomotion, wire-voice-pipeline)](<https://github.com/yw0nam/YUI/issues/2247>)
   issue · 2026-12-02T08:57:23Z
   ## Work description Tests of the composing files mock the repo's own modules with `vi.mock` instead of passing them in through `deps`. `docs/agent-guide/testing.md:40` (rule 10) limits `vi.mock` to modules a test cannot pass in (`@tauri-apps/*`, `openai`, browser audio, WebGL), …
7. [test: composing-file tests run real modules instead of mocking them](<https://github.com/yw0nam/YUI/pull/2270>)
   pull_request · 2026-12-02T08:57:22Z
   ## Summary Tests of seven composing files stop mocking the repo's own modules. They run the real collaborators and observe the DOM, the Tauri and network boundaries, and the handle (`docs/agent-guide/testing.md` § Seams, rule 10). No production line changes. ```diff src/windows/…
8. [\[feature\] The five call-heavy test files assert observable state, keeping call checks at boundaries](<https://github.com/yw0nam/YUI/issues/2248>)
   issue · 2026-12-02T08:47:58Z
   ## Work description The largest call-heavy test files assert how a module works (which injected function it called, how often, with what) more than what the user or a caller observes. The tdd standard prefers observable results; a call assertion is right only at a true boundary …
9. [test: surfaces-router routes through a per-side op log](<https://github.com/yw0nam/YUI/pull/2269>)
   pull_request · 2026-12-02T08:47:42Z
   ## Summary `surfaces-router.test.ts` records one ordered op log per side and routes through `it.each` tables, instead of spying each method (`docs/agent-guide/testing.md` § Seams). The three sides (pet `local`, popped `remote`, unified `stream`) are the router's boundaries, so t…
10. [test: climber asserts where she goes and what she plays](<https://github.com/yw0nam/YUI/pull/2268>)
   pull_request · 2026-12-02T08:47:29Z
   ## Summary `climber.test.ts` asserts where she goes and what she plays (harness state and the ordered start/sit/end list) instead of which injected function was called (`docs/agent-guide/testing.md` § Seams). ```diff createClimber(deps) - expect(deps.onStart).toHaveBeenCalledWit…
11. [test: backend-caller stream tests assert ordered output and the outcome](<https://github.com/yw0nam/YUI/pull/2267>)
   pull_request · 2026-12-02T08:41:54Z
   ## Summary `backend-caller.stream.test.ts` asserts the turn's ordered output and its outcome instead of per-call spies (`docs/agent-guide/testing.md` § Seams). ```diff createBackendCaller(deps).call(turn) - expect(turnOutput.cue).toHaveBeenCalledWith(…) # 105 call assertions - e…
12. [test: percher asserts its ordered trace instead of each call](<https://github.com/yw0nam/YUI/pull/2266>)
   pull_request · 2026-12-02T08:41:41Z
   ## Summary `percher.test.ts` asserts the percher's ordered port output once per scenario instead of one spy per call (`docs/agent-guide/testing.md` § Seams). The percher exposes no state, so its output is its ports. ```diff createPercher(deps) - expect(walker.walkTo).toHaveBeenC…
13. [test: speech-playback runs the real pipeline over a fake synth and sink](<https://github.com/yw0nam/YUI/pull/2265>)
   pull_request · 2026-12-02T08:37:39Z
   ## Summary `speech-playback.test.ts` drives the real `tts-pipeline` over a fake synth (network) and a fake `AudioSink` (speakers) instead of a stubbed pipeline, and reads state fakes instead of spies (`docs/agent-guide/testing.md` § Seams). ```diff createSpeechPlayback(options) …
14. [\[spike\] React rollout for the remaining imperative UI: shared surfaces, pet and message windows, unified window, character menu](<https://github.com/yw0nam/YUI/issues/2252>)
   issue · 2026-12-02T08:29:41Z
   ## Uncertainty / question The React rollout (#1995, #2002) moved the form-heavy windows (settings, Threads, devtools) and stopped there. #2031 left the unified window vanilla (D-22), and #1995 kept "the pet window, `renderer`, `ambient`, `dispatcher` and `io` imperative". The ow…
15. [\[feature\] Nine tests compare against literals instead of production constants](<https://github.com/yw0nam/YUI/issues/2251>)
   issue · 2026-12-02T08:20:07Z
   ## Work description `docs/agent-guide/testing.md` rule 5 says an expected value is a literal; a value read from a production constant moves with that code. Measured on main at 80f67c877, nine test files compare against an exported production constant (`toBe`/`toEqual`/`toBeClose…
16. [test: expected values are literals, not production constants](<https://github.com/yw0nam/YUI/pull/2254>)
   pull_request · 2026-12-02T08:20:05Z
   ## Summary Expected values in nine test files are literals instead of the production constants they pin (`docs/agent-guide/testing.md` rule 5). Calls under test are unchanged; inputs built from a constant stay. ```diff -expect(stepFactor(-100)).toBeCloseTo(RESIZE_STEP, 9); +expe…
17. [\[feature\] testing.md states the tdd seams, and a concept rule stops new internal vi.mock](<https://github.com/yw0nam/YUI/issues/2250>)
   issue · 2026-12-02T08:18:48Z
   ## Work description `docs/agent-guide/testing.md` states most of the tdd standard, but four parts are missing, and nothing stops a new test from mocking a YUI module with `vi.mock`. Measured on main at 80f67c877: 57 test files hold 163 `vi.mock`/`vi.doMock` calls on a relative r…
18. [docs: testing.md states the tdd seams, and a concept rule stops new internal vi.mock](<https://github.com/yw0nam/YUI/pull/2253>)
   pull_request · 2026-12-02T08:18:46Z
   ## Summary `testing.md` states the tdd seams, and a new `test-deps` concept rule stops new internal `vi.mock` calls. ```diff docs/agent-guide/testing.md + ## Seams # agreed seams; observe return values, exposed state, boundary-fake state; + # one ordered list per scenario; compo…
19. [\[feature\] Relation shift: heart-count attitude icon, the Character menu row, and a staging per transition](<https://github.com/yw0nam/YUI/issues/2235>)
   issue · 2026-12-02T02:59:42Z
   Part of #2188 ## Work description Make a change in her Relation toward the user visible and felt, as decided in #2196 (resolution comment there), on top of #2190: - a heart-count attitude icon that replaces the 5-segment bar glyph everywhere; - one line under her name plate in t…
20. [feat: a relation shift toward the user shows as a heart-count icon, a menu line and a staging per transition](<https://github.com/yw0nam/YUI/pull/2237>)
   feature · 2026-12-02T02:59:40Z
   ## Summary A Relation shift toward the user is now something she shows: - The attitude is a heart-count icon everywhere, replacing the bar glyph. - The Character menu shows a line under her name. - Her pet window plays one effects-only staging per transition. - A shift the backe…
21. [\[feature\] OpenClaw channel: YUI's speaking rules reach every agent through the channel's formatting hints](<https://github.com/yw0nam/YUI/issues/2243>)
   issue · 2026-12-02T02:52:13Z
   ## Work description An OpenClaw agent with no YUI persona gets no YUI speaking rules. On 2026-12-02 a bare OpenClaw agent on Sonnet 5.5 (Claude CLI runtime, with #2242's channel) had `generate_express` available. It never searched for or called it, so every speech segment carrie…
22. [feat: the OpenClaw channel gives agent turns into a YUI chat YUI's speaking rules (#2243)](<https://github.com/yw0nam/YUI/pull/2244>)
   feature · 2026-12-02T02:52:11Z
   ## Summary An OpenClaw agent with no YUI persona got no YUI speaking rules, so it never used `generate_express`. The Hermes plugin covers that case with `_PLATFORM_HINT`; the OpenClaw channel had nothing. The channel now declares `agentPrompt.inboundFormattingHints`, and OpenCla…
23. [\[bug\] OpenClaw Claude CLI runtime: YUI's tools never reach the model (nativeChannelId missing on the CLI path)](<https://github.com/yw0nam/YUI/issues/2241>)
   issue · 2026-12-02T02:51:46Z
   ## Symptoms On OpenClaw's Claude CLI runtime, none of YUI's client tools reach the model: `generate_express`, `rate_relation`, `yui_run`, `address_character` and `body_action`. She replies as text only. Her expressions and motions never play, she never rates a relation, and the …
24. [fix: OpenClaw's Claude CLI runtime gets YUI's tools, by finding a run's chat through its own session (#2241)](<https://github.com/yw0nam/YUI/pull/2242>)
   pull_request · 2026-12-02T02:51:44Z
   ## Summary On OpenClaw's Claude CLI runtime, YUI's tools never reached the model. OpenClaw calls the channel's tool factory without `nativeChannelId` on that path (openclaw/openclaw#200186), and the factory returned no tools without it. With this change, a YUI run that carries n…
25. [fix: relation_rated logs a lowered rating with a negative delta](<https://github.com/yw0nam/YUI/pull/2240>)
   pull_request · 2026-12-02T02:51:27Z
   ## Summary `relation_rated` logged the size of the change, never its direction, so a `rate_relation` call that lowered a relation by 2 logged `delta: 2`. ```diff - log.info("relation_rated", { target: id, delta: applied, attitude, clamped }); + log.info("relation_rated", { targe…
26. [\[feature\] Skill commands: the user runs a plugin skill by typing /<plugin>:<skill>](<https://github.com/yw0nam/YUI/issues/2232>)
   issue · 2026-12-02T01:30:22Z
   ## Work description The user runs a plugin skill by typing `/<plugin>:<skill>` in the text input. Not breaking. Lands on the same integration branch as #2231. Decided (owner, 2026-12-01): - The `/` list in the text input shows plugin skills next to Backend commands, in two group…
27. [\[feature\] Plugins: a character's agent adds, updates and removes a plugin through yui_run, behind one Allow card](<https://github.com/yw0nam/YUI/issues/2231>)
   issue · 2026-12-02T01:30:20Z
   ## Work description A character's agent adds, updates and removes a plugin through `yui_run`. Every add, update and remove raises one Allow card, and the user decides on that card. Not breaking. Decided (owner, 2026-12-01): - The agent asks the user before any install. It also a…
28. [feat: a character's agent adds plugins behind one Allow, and skill commands run plugin skills](<https://github.com/yw0nam/YUI/pull/2238>)
   feature · 2026-12-02T01:30:18Z
   ## Summary A character's agent adds, updates and removes an MCP plugin through `yui_run`, behind one Plugin request card; the user runs any plugin skill (and the built-in `add-plugin` skill) by typing `/<plugin>:<skill>`. ```mermaid sequenceDiagram participant M as Backend model…
