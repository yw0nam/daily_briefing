---
source: "yui-repo"
date: "2026-12-08"
generated_at: "2026-12-08T08:00:22+09:00"
summary: "YUI repository: 45 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-07T23:00:22Z"}
---

# YUI repository: 45 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] Settings panel: one way per concept across the quick-controls pages](<https://github.com/yw0nam/YUI/issues/2430>)
   issue · 2026-12-07T13:49:58Z
   ## Work description Unify the settings panel (`src/features/quick-controls/ui/`) so each concept is built one way, in one behaviour-free migration that moves every site at once and guards each concept in `scripts/ci/concept-rules.json` with baseline 0 (D-172, D-173). Follows #21…
2. [refactor: the settings panel builds each concept one way](<https://github.com/yw0nam/YUI/pull/2444>)
   pull_request · 2026-12-07T13:49:57Z
   ## Summary The settings panel (`src/features/quick-controls/ui/`) now builds each concept one way. Every site moves in this one PR, and a concept rule with baseline 0 guards each concept (D-172, D-173). The panel looks and behaves the same, apart from the two changes listed belo…
3. [\[bug\] The login-shell PATH read runs the user's rc side effects with no marker to skip them](<https://github.com/yw0nam/YUI/issues/2432>)
   issue · 2026-12-07T13:01:39Z
   ## Symptoms To find plugin server commands on macOS, YUI reads PATH by starting `$SHELL -l -i -c` (`src-tauri/src/mcp_host/shell_path.rs:105-117`, D-122). That interactive login shell runs every side effect in the user's rc files at each app boot, and the rc files have no way to…
4. [fix: the login-shell PATH read sets YUI_RESOLVING_ENVIRONMENT=1](<https://github.com/yw0nam/YUI/pull/2439>)
   pull_request · 2026-12-07T13:01:37Z
   ## Summary To find plugin server commands on macOS, YUI reads PATH by starting `$SHELL -l -i -c` (D-122). That shell ran every side effect in the user's rc files at each boot with no way to tell it from a terminal; on the owner's Mac it restarted an SSH tunnel and dropped the pu…
5. [fix: the Character menu logs where it placed its window](<https://github.com/yw0nam/YUI/pull/2438>)
   pull_request · 2026-12-07T13:01:18Z
   ## Summary Once, a right-click opened the Character menu above every display after she fell between displays (#2433), and the menu logs nothing on a successful open, so a field failure cannot be judged. This PR only adds the evidence; the fix waits for a deterministic repro. ```…
6. [\[bug\] A failed agent avatar command leaves her in mid-air when its cancel cut a climb or fall short](<https://github.com/yw0nam/YUI/issues/2431>)
   issue · 2026-12-07T12:55:22Z
   ## Symptoms An agent avatar command that fails after the agent-move cancel leaves her wherever the cancel stopped her. If the cancel cut a climb down or a fall short, she stays in mid-air. Same class as #2424 (fixed for `stand` in #2427). ## Steps to reproduce 1. Put her mid-air…
7. [fix: a failed agent avatar command drops her from where she stands](<https://github.com/yw0nam/YUI/pull/2435>)
   pull_request · 2026-12-07T12:55:21Z
   ## Summary An agent avatar command first cancels her motion (`noteAgentMove`), so a command that then fails could leave her where the cancel stopped her, mid-air included. Now a failed command starts the relocate fall from where she is, as a successful `move_to` or a `stand` alr…
8. [\[feature\] Push: suppress unsolicited backend-started playback during Do-not-disturb holds](<https://github.com/yw0nam/YUI/issues/2352>)
   issue · 2026-12-07T08:38:14Z
   Part of #2336. The playback boundary was settled in #2339, documented against the cost model measured in #2165, and scoped in owner review (2026-12-07) to wire the existing `Rest` / `Focus` / `Quiet` effective hold (`activeHours.dnd.get().enabled`) now while #2351 remains open t…
9. [feat!: drop unsolicited push playback during holds](<https://github.com/yw0nam/YUI/pull/2429>)
   pull_request · 2026-12-07T08:38:13Z
   ## Summary Drop unsolicited backend-started Push `render`, `speech`, `tool_status`, and `reasoning` frames at local playback whenever a hold (`Rest`, `Focus`, or Active hours `off` span `Quiet`) is active on the turn's first arriving frame, keeping client-opened replies, `tool_c…
10. [\[feature\] Practical help: everyday briefing, Thread follow-up, routine/reminder, and browser-context skills](<https://github.com/yw0nam/YUI/issues/2407>)
   issue · 2026-12-07T08:37:40Z
   Part of #2336. Settled in #2340 and refined in owner review (2026-12-07: Zero-Duplication Wiring Model). ## Work description Ship the first three everyday non-coding Practical Help workflows as backend-agnostic portable Skills (`skills/`) and concise integration wiring recipes (…
11. [docs: add zero-duplication routine, calendar-briefing, and local-help skills](<https://github.com/yw0nam/YUI/pull/2418>)
   pull_request · 2026-12-07T08:37:39Z
   ## Summary Add zero-duplication practical-help skills and reference recipes wiring a backend agent's existing scheduler, memory/notes tools, and calendar/mail integrations to YUI's Body surfaces (`pace.rest` Focus, `first_activity` + `briefing.py write`, `input-required` Threads…
12. [docs: lead guides and integration docs with Push agent backends](<https://github.com/yw0nam/YUI/pull/2428>)
   pull_request · 2026-12-07T08:34:58Z
   ## Summary Lead YUI's documentation with Push agent backends (`OpenClaw`, `Hermes Agent`) as the full-capability path while keeping the request transports (`responses`, and the shipped `configs/endpoints.json` default `chat_completions` including the free Gemini starter tier) ac…
13. [\[bug\] A stand sent during a climb down leaves her standing in mid-air](<https://github.com/yw0nam/YUI/issues/2424>)
   issue · 2026-12-07T07:56:37Z
   ## Symptoms An agent `stand` command that arrives while she climbs down between displays leaves her standing in mid-air. Nothing drops her to the floor. ## Steps to reproduce 1. Verify bundle of `main` at 1f2f93ca, with the built-in display below a scale-1 display. 2. Let her st…
14. [fix: a stand drops her from where she stands, so a cut-short climb leaves her on a floor](<https://github.com/yw0nam/YUI/pull/2427>)
   pull_request · 2026-12-07T07:56:36Z
   ## Summary An agent `stand` now starts her fall from where she is. Before this change, `noteAgentMove` cancelled the climber or faller ahead of every command, and `stand` only released a perch. A stand sent during a climb down therefore left her standing in mid-air (#2424). ``` …
15. [\[bug\] The monitor under her feet is lost when they sit a point below its floor](<https://github.com/yw0nam/YUI/issues/2423>)
   issue · 2026-12-07T07:43:08Z
   ## Symptoms `GET /avatar/state` reports `monitor: null` while she stands on a display's floor, if her feet sit a little more than 1 pt below that floor. `move_to` without a monitor then falls back to the display under the window's origin, and the screen tool does the same. ## St…
16. [fix: move_to, the avatar state and the screen tool find her floor within the walk's tolerance](<https://github.com/yw0nam/YUI/pull/2426>)
   pull_request · 2026-12-07T07:43:07Z
   ## Summary Three lookups now take the walk's floor tolerance (`walk.floor_tolerance_px`, 24) instead of the 1 pt floor-line constant: - `move_to` with no monitor named, - `GET /avatar/state`'s `position.monitor`, - `yui.look.screen` with no display given. The walker and the clim…
17. [\[bug\] Ctrl+wheel sinks her feet a fraction of a point per notch](<https://github.com/yw0nam/YUI/issues/2422>)
   issue · 2026-12-07T07:38:35Z
   ## Symptoms Ctrl+wheel moves her feet down by a fraction of a point on every notch, always in the same direction. Six notches (three up, three down) sank her feet by about 2.7 pt in one run; the drift keeps adding up with more notches. ## Steps to reproduce 1. Verify bundle of `…
18. [fix: ctrl+wheel writes whole-point bounds so her feet stop sinking](<https://github.com/yw0nam/YUI/pull/2425>)
   pull_request · 2026-12-07T07:38:34Z
   ## Summary Ctrl+wheel now writes whole-point bounds. Before this change the bounds were fractional, and macOS rounds a fractional frame's bottom edge and height up. Her feet sank a fraction of a point on every notch, and the sinking added up (#2422 has the measurements). ``` nex…
19. [\[spike\] Geometry: one unit, one renderer space and one footprint for her position](<https://github.com/yw0nam/YUI/issues/2378>)
   issue · 2026-12-07T07:00:34Z
   ## Uncertainty / question One quantity is computed several ways in YUI, and the results agree only in special cases. Three open questions cover it, and they depend on each other in this order: 1. [Screen coordinates: one unit and one place that converts](https://github.com/yw0na…
20. [\[feature\] Geometry: one footprint reader for where she is](<https://github.com/yw0nam/YUI/issues/2399>)
   issue · 2026-12-07T07:00:13Z
   Part of #2378. Decided in #2150. ## Work description One reader gives where she is: `{ feet, box }` in screen points, from the renderer's probes and her window's frame. It lives in `src/io/window/geometry/`. Today the pet window's frame stands in for her body in several places. …
21. [feat: her body, not her window, meets the screen edge](<https://github.com/yw0nam/YUI/pull/2421>)
   feature · 2026-12-07T07:00:12Z
   ## Summary Her body, not her window, now meets the screen edge. Every site that added a renderer probe to a window origin reads one footprint instead: `{ feet, box, seat }` in screen points. ``` renderer probes (pet window's client CSS px) getCharacterAnchor · getCharacterWidthP…
22. [\[feature\] Renderer: probes in her window's px, and one body box](<https://github.com/yw0nam/YUI/issues/2398>)
   issue · 2026-12-07T05:40:11Z
   Part of #2378. Decided in #2154. ## Work description Every screen coordinate that crosses the `Renderer` interface is in one space: CSS px from the top-left of her window. During a travel that is the virtual window the travel frame hands the movers, so the renderer subtracts the…
23. [fix: one px space across the renderer, one body box](<https://github.com/yw0nam/YUI/pull/2416>)
   pull_request · 2026-12-07T05:40:09Z
   ## Summary Every coordinate across the `Renderer` interface is the pet window's client CSS px, and her body has one box. A fall or a climb that starts during a travel now measures her feet where she is drawn, not one view offset away. ``` renderer/geometry/probe/screen-probes.ts…
24. [docs: route screen-position work to the screen geometry section](<https://github.com/yw0nam/YUI/pull/2419>)
   pull_request · 2026-12-07T05:38:51Z
   ## Summary `AGENTS.md`'s on-demand index gains one pointer, so an agent about to move a window or place something on screen reaches the screen-points rules before it writes code. ``` AGENTS.md On-demand index: + "Screen positions (moving or sizing a window, finding the monitor u…
25. [\[feature\] TTS mouth envelope: one ease per signal](<https://github.com/yw0nam/YUI/issues/2409>)
   issue · 2026-12-07T05:38:44Z
   ## Work description The TTS amplitude envelope eases the mouth-open value by a fixed factor on each animation frame: `value += (targetMouth - value) * SMOOTHING` with `SMOOTHING = 0.4` (`src/io/voice/tts/audio-player.ts:28, 46`), called once per `requestAnimationFrame` tick (`:1…
26. [fix: the TTS envelope leaves the one ease on the mouth to the lip-sync](<https://github.com/yw0nam/YUI/pull/2415>)
   pull_request · 2026-12-07T05:38:43Z
   ## Summary The TTS amplitude envelope stops easing. It scales raw RMS by the gain and clamps to 0..1; the renderer's lip-sync (time-based since #2400, `MOUTH_LAMBDA` 31) is the one ease on the mouth, so the mouth opens the same at 60 Hz and 120 Hz. ``` audio-player.ts createAmpl…
27. [\[feature\] Geometry: the movers compute in screen points](<https://github.com/yw0nam/YUI/issues/2397>)
   issue · 2026-12-07T05:24:00Z
   Part of #2378. Decided in #2151. ## Work description The movers compute in screen points through the adapter's points-only window interface: the walker, the percher, the jumper, the sitter, the climber, the faller, the window-drop sources and the travel frame. Today each mover r…
28. [\[feature\] Geometry: one Tauri adapter that speaks screen points, with its rule](<https://github.com/yw0nam/YUI/issues/2396>)
   issue · 2026-12-07T05:24:00Z
   Part of #2378. Decided in #2151; the pet-window size owner was decided in #2143. ## Work description Screen positions and sizes are global logical points ("screen points": top-left origin, y down) everywhere outside one adapter. `src/io/window/geometry/tauri-frame-window.ts` gro…
29. [refactor!: screen points everywhere, one Tauri geometry adapter](<https://github.com/yw0nam/YUI/pull/2414>)
   pull_request · 2026-12-07T05:23:58Z
   ## Summary Every screen position and size in the client is in **screen points** (global logical points, top-left origin, y down), read and written through one Tauri adapter. Mixed-scale layouts no longer pick the wrong monitor, divide a stored point by the wrong scale, or miss a…
30. [\[feature\] Renderer: time-based easing in place of per-frame factors](<https://github.com/yw0nam/YUI/issues/2400>)
   issue · 2026-12-07T05:23:30Z
   Decided in #2154. Not part of the geometry sequence of #2378: it shares no code with the unit, the space or the footprint. ## Work description Four easing sites apply a fixed factor each frame, so they converge twice as fast on a 120 Hz display as on a 60 Hz one. They become tim…
