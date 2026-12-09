---
source: "yui-repo"
date: "2026-12-10"
generated_at: "2026-12-10T08:00:21+09:00"
summary: "YUI repository: 38 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-09T23:00:21Z"}
---

# YUI repository: 38 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [Windows: check the runtime child-window dock](<https://github.com/yw0nam/YUI/issues/2045>)
   issue · 2026-12-09T17:19:51Z
   ## Question On Windows, can the pet window become a native child of the settings window at runtime and be released again, as `window_dock_attach` does on macOS ([#2035](https://github.com/yw0nam/YUI/issues/2035))? tao sets owner and parent only at creation on Windows. - Measure …
2. [fix!: the Hermes yui plugin offers its tools only on the yui platform](<https://github.com/yw0nam/YUI/pull/2489>)
   pull_request · 2026-12-09T09:00:16Z
   ## Summary The Hermes yui plugin registered its tools (`generate_express` and every tool a YUI client declares) with no `default_platforms`, so Hermes v1.0.0 offered the `yui` toolset on every platform of the profile: telegram, discord and the CLI saw `generate_express` and the …
3. [\[spike\] Hermes v1.0.0 plugin API: the yui plugin imports 10 Hermes names outside the published list](<https://github.com/yw0nam/YUI/issues/2485>)
   issue · 2026-12-09T08:50:28Z
   ## Uncertainty / question Hermes Agent v1.0.0 (2026-12-08) publishes the list of Hermes names a plugin may import, `hermes_cli/data/plugin_api.json`; `hermes plugins validate` warns on any other Hermes import. The yui platform plugin (`integrations/hermes/platform/yui`) imports …
4. [ci: check the Hermes plugin's imports on a real Hermes host](<https://github.com/yw0nam/YUI/pull/2488>)
   pull_request · 2026-12-09T08:50:26Z
   ## Summary The yui Hermes plugin imports Hermes-internal names (10, none fully replaced by Hermes v1.0.0's published plugin API). A Hermes release that drops one stops the platform from registering, and the unit tests cannot see it because they import only stubs. This PR checks …
5. [docs: the Hermes yui plugin skills are checked on Hermes v1.0.0](<https://github.com/yw0nam/YUI/pull/2487>)
   pull_request · 2026-12-09T08:48:07Z
   ## Summary Hermes Agent v1.0.0 (stable, 2026-12-08) runs the yui platform plugin without a code change. The two Hermes skills now say which of their steps were checked on v1.0.0 and match what v1.0.0 writes into a new profile. ``` integrations/hermes/platform/yui/skills/ ├── yui…
6. [\[bug\] A push tool_call that arrives after its stopped turn's turn_end still runs](<https://github.com/yw0nam/YUI/issues/2474>)
   issue · 2026-12-09T07:36:02Z
   ## Symptoms On the push transport a client tool refuses a call for a turn the user stopped (`src/io/chat/push/tool-calls.ts:77` and `:119` answer `TURN_STOPPED` when `isTurnStopped(frame.turn_id)`). The stop marker is forgotten when the backend closes the turn: `ended(turnId)` i…
7. [fix: keep a stopped push turn stopped after its turn_end](<https://github.com/yw0nam/YUI/pull/2484>)
   pull_request · 2026-12-09T07:36:01Z
   ## Summary On the push transport a stopped turn now stays stopped after its `turn_end`. Before, `ended()` deleted the stop mark, so a `tool_call` naming the stopped turn that arrived after its `turn_end` ran its tool (a state write such as `rate_relation` or `set_mood`, or a loc…
8. [\[feature\] Motion coherence: composer summon, bubble glide, hold-to-fold ring, non-blocking Threads bounce, and press policy](<https://github.com/yw0nam/YUI/issues/2482>)
   issue · 2026-12-09T07:30:09Z
   ## Work description Apply the 7 owner-selected motion coherence decisions across the desktop character window, Threads window, and Settings/Ask controls: 1. **1A — Hotkey text input summon (Option A)**: Focus `field.focus()` synchronously when `formEl.hidden = false` (0ms typing…
9. [feat(ui): align motion coherence across pet surfaces, chips, threads, and controls](<https://github.com/yw0nam/YUI/pull/2483>)
   pull_request · 2026-12-09T07:30:08Z
   ## Summary Implements the owner-settled Batch 2 motion coherence decisions for the pet surfaces, hold-to-fold chips, Threads window bounce, Settings tab switch, and enclosed control press scale (stacked on #2481 `fix/motion-lifecycle-hygiene`): - **1A — Hotkey text input summon …
10. [fix: settle motion exits, align pulse curves, and preserve reduced-motion feedback](<https://github.com/yw0nam/YUI/pull/2481>)
   pull_request · 2026-12-09T07:23:58Z
   ## Summary Fixes motion lifecycle races, reduced-motion accessibility bugs, and documented `DESIGN.md` / Base UI compliance across pet overlays, settings controls, Threads terminal cards, and character landing: - **Lifecycle & exit-settle fixes**: - `src/ui/input/text-input.ts`:…
11. [\[feature\] Etiquette: Step aside pause, Click-through co-play toggle, and lock/presentation suspension](<https://github.com/yw0nam/YUI/issues/2351>)
   issue · 2026-12-09T06:59:19Z
   Part of #2336. The behaviour here was settled in #2339 and uses the OS probe findings from #2338. ## Work description ### 1. Manual `Step aside` / `Resume` Add a manual hold, `Step aside` (`자리 비우기`), with `Resume` (복귀) as its only release, in two places: - the Character menu (`s…
12. [feat: she steps aside, lets clicks through, and goes still while the screen is locked](<https://github.com/yw0nam/YUI/pull/2479>)
   feature · 2026-12-09T06:59:17Z
   ## Summary Etiquette for her windows: she can step aside, let clicks through, and goes still while the screen is locked or (on Windows) a presentation runs. ``` shell (Rust) pet window (TS) step_aside.rs manual | presentation ──event──▶ features/step-aside/ tray first item: Step…
13. [\[feature\] State: per-preset Mood and Together stores, set_mood tool, stage note, resting face, and glossary alignment](<https://github.com/yw0nam/YUI/issues/2347>)
   issue · 2026-12-09T06:45:49Z
   ## Work description Implement the revised Stage 1 Mood and Together state slice settled in [One Mood model: what the brain owns, what the body receives, and which of today's models stay](https://github.com/yw0nam/YUI/issues/2093) and [Body and Brain state seam: observable state …
14. [feat!: a character keeps a Mood her backend sets, shown on the stage and in her resting face](<https://github.com/yw0nam/YUI/pull/2478>)
   pull_request · 2026-12-09T06:45:48Z
   ## Summary Each character keeps a **Mood**: a lasting emotion with a short reason that her backend sets through a new `set_mood` client tool and that fades by itself. The Mood shows on the Settings stage foot, sets her resting face, and rides `<client_context>` with the days the…
15. [\[feature\] yui_run: a character edits her own Thinking interjection phrases](<https://github.com/yw0nam/YUI/issues/2463>)
   issue · 2026-12-09T03:23:09Z
   ## Work description A character's agent can switch Thinking interjections on or off and pick their language through `yui_run` (`voice.filler.enabled`, `voice.filler.language`), but it cannot edit the phrases themselves. Today only the user can, on the Voice page of Settings. The…
16. [feat: a character's agent writes her own filler phrases through yui_run](<https://github.com/yw0nam/YUI/pull/2477>)
   feature · 2026-12-09T03:23:08Z
   ## Summary A character's agent reads and writes her own filler phrase lists through `yui.settings`: nine `string[]` rows `voice.filler.phrases.<tier>` (direct, per character) for her current filler language. ``` src/settings/agent-access/ filler-phrase-rows.ts NEW FILLER_PHRASE_…
17. [\[feature\] End yui_exec commands when YUI crashes or is force-quit](<https://github.com/yw0nam/YUI/issues/2455>)
   issue · 2026-12-09T03:07:44Z
   ## Work description A `yui_exec` command, and anything it started in the background, keeps running after YUI crashes or is force-quit on macOS and Linux. On a normal quit, `RunEvent::Exit` calls `stop_all`, which kills the process group of every running command (`src-tauri/src/l…
18. [fix: run yui_exec commands under a guard that ends them when the app is killed](<https://github.com/yw0nam/YUI/pull/2476>)
   pull_request · 2026-12-09T03:07:43Z
   ## Summary On macOS and Linux a `yui_exec` command now runs under a guard: the app's own executable, started in a private mode before Tauri starts. When the app is gone without quitting (a crash, a force quit), the guard kills the command's process group. ``` local_exec (command…
19. [\[bug\] help("plugin:<name>") with an unknown name lists no skill names](<https://github.com/yw0nam/YUI/issues/2471>)
   issue · 2026-12-09T03:02:42Z
   ## Symptoms `help("plugin:<name>")` with a name that is not a skill answers `error: unknown plugin skill: <name>` and nothing else. A plugin's skill name need not match its id (`tidepool` can ship `tidepool-guide`), so an agent that guesses the plugin id gets no pointer to the r…
20. [fix: an unknown help topic lists the skills help() can read](<https://github.com/yw0nam/YUI/pull/2475>)
   pull_request · 2026-12-09T03:02:41Z
   ## Summary `help("plugin:<name>")` with a name that is not a skill now names the skills it can read. ``` before: error: unknown plugin skill: tidepool after: error: unknown plugin skill: tidepool; skills: tidepool-guide, add-plugin ``` `createPluginsApi(...).skill` appends `; sk…
21. [\[feature\] Plugin guide: summaries in the user's words, and errors that name the skill](<https://github.com/yw0nam/YUI/issues/2472>)
   issue · 2026-12-09T03:00:37Z
   ## Work description Two lines in `docs/guide/write-a-plugin.md` so plugin authors make their tools findable and their errors teach. 1. A tool's summary (`io.github.yw0nam.yui/summary` or the first sentence of its description) should name the thing the way a user says it (a produ…
22. [docs: plugin guide asks for summaries in the user's words and errors that name the skill](<https://github.com/yw0nam/YUI/pull/2473>)
   pull_request · 2026-12-09T03:00:36Z
   ## Summary Two sentences in `docs/guide/write-a-plugin.md`, beside the `io.github.yw0nam.yui/summary` row they qualify: - A tool's summary names its subject in the words a user says, because a backend agent's tool search matches those words. - A tool that rejects an input says s…
23. [\[feature\] Plugins: list() and describe() point to the plugin's skill so an agent finds its guide](<https://github.com/yw0nam/YUI/issues/2467>)
   issue · 2026-12-09T02:47:16Z
   ## Work description A character's agent that is asked "do you have the FM27 tools?" looks in its own tool list and in tool search, finds nothing, and answers no. The tools exist, but only behind `yui_run`, and nothing in the places an agent looks first says so. Aemeath hit this …
24. [feat: yui.plugins list and describe name the owning plugin's skills](<https://github.com/yw0nam/YUI/pull/2470>)
   feature · 2026-12-09T02:47:14Z
   ## Summary An agent that sees a plugin tool in `yui.plugins.list()` now also sees the skills of the plugin that owns it, so it can read `help("plugin:<name>")` before calling the tool. ``` yui.plugins.list() -> [{ name, summary, skills?: string[] }] yui.plugins.describe(t) -> { …
25. [\[bug\] qc-endpoints preset test times out under full-suite load and leaks into the next case](<https://github.com/yw0nam/YUI/issues/2465>)
   issue · 2026-12-09T02:23:31Z
   ## Symptoms `src/features/quick-controls/ui/connection/qc-endpoints.test.ts` fails two cases when the whole unit suite runs under load, and passes alone. - "selecting a provider preset fills the chat base URL field and commits the override" (`qc-endpoints.test.ts:828`) times out…
26. [test: give each chat preset its own case so a slow pick cannot time out the rest](<https://github.com/yw0nam/YUI/pull/2469>)
   pull_request · 2026-12-09T02:23:30Z
   ## Summary `qc-endpoints.test.ts` ran all five chat presets in one `it` with one 5000 ms budget. Under the full-suite load of `pnpm gates`, the loop took 5633 ms and timed out. It then kept picking presets after its test ended, so its leftover `groq` select broke the next case (…
27. [\[bug\] A TTS URL ending in /v1 sends every TTS request to /v1/v1](<https://github.com/yw0nam/YUI/issues/2466>)
   issue · 2026-12-09T02:23:25Z
   ## Symptoms A TTS server URL typed with a trailing `/v1` (for example `http://localhost:8091/v1`) sends every TTS request to `/v1/v1/...`, for every provider. The server answers 404, and the voice stays silent. The chat and STT URLs are entered *with* `/v1`. `stt-vad.ts` posts `…
28. [fix: drop a trailing /v1 from the TTS URL so a request never reaches /v1/v1](<https://github.com/yw0nam/YUI/pull/2468>)
   pull_request · 2026-12-09T02:23:24Z
   ## Summary A TTS URL typed with a trailing `/v1` sent every TTS request to `/v1/v1/...`, because every TTS path carries its own `/v1`. `mergeEndpoints` now drops that trailing `/v1`, along with any trailing slashes. ``` configs/endpoints.json tts_base_url ─┐ stored override tts_…
29. [\[feature\] One base-URL join helper for server requests in src/io](<https://github.com/yw0nam/YUI/issues/2458>)
   issue · 2026-12-09T02:03:25Z
   ## Work description Server request URLs in `src/io` are built by joining a configured base URL (chat, STT or TTS) with a path. Each call site does the join itself, in two different ways: - 9 sites strip trailing slashes from the base with their own regex (`git grep -nE 'replace\…
30. [fix: join server request URLs through one helper, so a trailing slash sends no //](<https://github.com/yw0nam/YUI/pull/2462>)
   pull_request · 2026-12-09T02:03:23Z
   ## Summary Every server request in `src/io` now joins its base URL and path through one helper, so a base typed with a trailing `/` no longer sends `//` in the request path. ``` src/config/server-url.ts (new, concept-owner: server-url-join) joinUrl(base, path) trailing / of base…
