---
source: "yui-repo"
date: "2026-12-15"
generated_at: "2026-12-15T08:00:15+09:00"
summary: "YUI repository: 13 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-14T23:00:15Z"}
---

# YUI repository: 13 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] Entrance: she climbs up from the bottom screen edge at app launch](<https://github.com/yw0nam/YUI/issues/1972>)
   issue · 2026-12-14T14:48:04Z
   ## Work description At app launch she climbs up from the bottom edge of the work area, pulls herself up, looks at the user, sinks back below the edge, then hops up and stands on the floor line. This is the Entrance. The term is added to `GLOSSARY.md` by this issue. Flow: | Step …
2. [feat(entrance): climb up from the bottom screen edge at app launch](<https://github.com/yw0nam/YUI/pull/2613>)
   pull_request · 2026-12-14T14:48:02Z
   ## Summary Implements the launch **Entrance** so the unbound `main` character climbs up from the bottom edge of the monitor her window sits on (`entrance_peek` under a world-Y floor clip on a widened, stage-framed canvas) and pops onto the floor line (`entrance_pop`), leaving `y…
3. [\[feature\] She breaks off at a sentence boundary to point at an Ask card, then resumes her speech](<https://github.com/yw0nam/YUI/issues/2608>)
   issue · 2026-12-14T12:53:06Z
   ## Work description An Ask card (Settings request, Plugin request, local access request, or Ask) that arrives while her speech is still owed opens the Ask window at once with no `guide` pointing and no ask line: `isInTurnReactionFree()` is false while `outstandingSpeech` is true…
4. [feat: she breaks off at a sentence boundary to point at an Ask card, then resumes her speech](<https://github.com/yw0nam/YUI/pull/2612>)
   feature · 2026-12-14T12:53:04Z
   ## Summary An Ask card that arrives while she is speaking no longer opens with no point and no line. She finishes the sentence playing, her speech waits, she points at the card, the Ask window opens as her hand reaches the point, and she says an interjection line. Once no answer…
5. [\[feature\] Entrance motion clips: entrance_peek and entrance_pop](<https://github.com/yw0nam/YUI/issues/1973>)
   issue · 2026-12-14T08:57:53Z
   ## Work description The assistant makes the two Entrance clips from the storyboard approved in #1972. The clips are based on the climb-up idea, but cuter than `climb_up_done`, which does not read as cute. | Clip | Covers | Boundary | |---|---|---| | `entrance_peek` | Storyboard …
6. [feat(motions): add entrance_peek and entrance_pop clips (#1973)](<https://github.com/yw0nam/YUI/pull/2611>)
   pull_request · 2026-12-14T08:57:52Z
   ## Summary Register the two owner-approved launch Entrance clips (`entrance_peek` and `entrance_pop`) in the motion catalog and add parity/GLB expression tests. ``` public/motions/ entrance_peek.vrma # 5.53 s @ 30 fps (sha256: 56bbdbdf37cbafe68e0ce71706d064729af49f4a85bda06488ab…
7. [docs: storyboards and mocks are for UI flows the user operates, not her performance](<https://github.com/yw0nam/YUI/pull/2610>)
   pull_request · 2026-12-14T07:52:43Z
   ## Summary `docs/agent-guide/design-context.md` makes the storyboard → mock workflow mandatory for every UI change. It now applies to a change in a UI/UX flow the user operates (a window, card, control, page or setting the user reads and acts on, or a new step the user takes). A…
8. [\[feature\] An emotion-only completed reply leaves the current motion as it is](<https://github.com/yw0nam/YUI/issues/2605>)
   issue · 2026-12-14T07:49:12Z
   ## Work description A completed-only reply whose envelope carries an emotion but no motion sends her back to idle. `settle-reply.ts:42-52` calls `renderer.applyDirective(envelope)` when the pipeline does not own cues and the envelope carries either channel. `routeDirective` (`sr…
9. [fix: an emotion-only completed reply leaves the current motion as it is](<https://github.com/yw0nam/YUI/pull/2609>)
   pull_request · 2026-12-14T07:49:10Z
   ## Summary A completed-only reply whose cue carries `emotion_id` but no `motion_id` no longer sends her back to idle. `routeDirective` now calls `playMotion` only when the envelope carries a `motion` key: an explicit `motion: null` still returns her to idle, and an absent motion…
10. [\[feature\] Keep working on the held tool panel while speaking to the user](<https://github.com/yw0nam/YUI/issues/2600>)
   issue · 2026-12-14T06:46:41Z
   ## Work description Today, `PanelState.speaking()` (`src/features/tool-panels/dispatcher/panel-state.ts`) clears `held` to `null` as soon as speech begins, returning the held panel to the ring before the turn finishes. The intended embodied experience is that when a user asks fo…
11. [feat: she keeps working on the held tool panel while speaking to the user](<https://github.com/yw0nam/YUI/pull/2607>)
   feature · 2026-12-14T06:46:40Z
   ## Summary She keeps working on the held tool panel while she speaks. Speech no longer puts the panel back. She keeps tapping it while her head and eyes turn to the user. When the turn ends while her speech is still playing, she pushes the panel back to the ring, and the ring fa…
12. [\[bug\] Developer Tools does not open from Settings > General](<https://github.com/yw0nam/YUI/issues/2603>)
   issue · 2026-12-14T06:01:18Z
   ## Symptoms Settings > General > Developer Tools > Open does nothing: no Developer Tools window appears, and no error is shown. ## Steps to reproduce 1. `pnpm tauri dev`. 2. Open Settings > General. 3. Click Open on the Developer Tools row. ## Expected behavior The Developer Too…
13. [fix: a bridge emit for a payload-less channel drops its arguments, so Developer Tools opens](<https://github.com/yw0nam/YUI/pull/2604>)
   pull_request · 2026-12-14T06:01:17Z
   ## Summary Developer Tools did not open from Settings > General. `DevtoolsRow` hands the bridge's `emitOpenDevtools` to `onClick`, React calls it with the click event, and `createChannelMethods` sent `args[0]` as the payload of every channel with no `encode`. The event object re…
