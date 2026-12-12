---
source: "yui-repo"
date: "2026-12-13"
generated_at: "2026-12-13T08:00:16+09:00"
summary: "YUI repository: 57 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-12T23:00:16Z"}
---

# YUI repository: 57 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] Tool panel failed mark flashes briefly like the done mark instead of lingering](<https://github.com/yw0nam/YUI/issues/2599>)
   issue · 2026-12-12T15:50:22Z
   ## Work description Tool panels are embodied staging of working on tools, not a persistent success/failure dashboard. Today (#2549 / #2598), the done check fades in over 140 ms, holds 700 ms, and fades out over 300 ms, whereas the failed cross (`X`) stays pinned on the panel—and…
2. [refactor: flash failed tool panel mark briefly like the done mark](<https://github.com/yw0nam/YUI/pull/2601>)
   pull_request · 2026-12-12T15:50:21Z
   ## Summary - Make failed tool-call marks (`X`) ephemeral one-shot flashes (`140 ms` fade-in via `surfaceEase`, `700 ms` hold, `300 ms` fade-out) symmetric with done checks (`✓`), so neither stays pinned on a panel after moving back to the orbiting ring. - Replace persistent `Too…
3. [\[feature\] A tool panel shows a done mark each time a call of its kind completes](<https://github.com/yw0nam/YUI/issues/2549>)
   issue · 2026-12-12T14:39:18Z
   ## Work description While tool panels show (#2513), a call that completes without error marks its kind's panel once with a done mark, so the user sees each piece of work land. Today only a failed call marks its panel (dimmed, with a cross badge); a successful call leaves no trac…
4. [feat: show enlarged centered done mark on tool panel completion](<https://github.com/yw0nam/YUI/pull/2598>)
   feature · 2026-12-12T14:39:16Z
   ## Summary - Deliver successful tool-call completions as a one-shot event `markToolPanelDone(kind)` (`Renderer` / `ToolPanelsParticipant.markDone(kind)`), emitted by `createPanelState` (`src/features/tool-panels/dispatcher/panel-state.ts`) right after `present()` whenever `shown…
5. [\[bug\] red-run reports a nested package's test cases as unmatched because the root vitest never runs them](<https://github.com/yw0nam/YUI/issues/2596>)
   issue · 2026-12-12T14:19:02Z
   ## Symptoms `scripts/red-run.sh` reports every case of a test file in a package with its own `package.json` (`integrations/openclaw/channel`) as `unmatched` and exits 1, even when the cases fail on an assertion. Measured on 2026-12-12: `bash scripts/red-run.sh ea374967` (the Ope…
6. [fix: red-run runs a nested package's test file with that package's vitest under its Node](<https://github.com/yw0nam/YUI/pull/2597>)
   pull_request · 2026-12-12T14:19:01Z
   ## Summary `scripts/red-run.sh` now runs a test file that sits in a package with its own `package.json` (`integrations/openclaw/channel`) with that package's vitest, under its Node, instead of the root vitest whose config never includes it. ``` for each added/changed .test.ts pk…
7. [\[feature\] The OpenClaw channel's Node version lives in one .nvmrc, and one script runs its commands under it](<https://github.com/yw0nam/YUI/issues/2594>)
   issue · 2026-12-12T14:13:45Z
   ## Work description The OpenClaw channel package (`integrations/openclaw/channel`) keeps its own `package-lock.json` and needs Node 24 (openclaw's preinstall refuses Node 22). Nothing a local agent reads names that version: there is no `.nvmrc` and no `engines` field, and the on…
8. [feat: the OpenClaw channel's Node version lives in its .nvmrc, and pkg-run runs its commands under it](<https://github.com/yw0nam/YUI/pull/2595>)
   feature · 2026-12-12T14:13:44Z
   ## Summary The OpenClaw channel's Node version now lives in one file, and one script runs the channel's commands under it. ``` integrations/openclaw/channel/.nvmrc 24 <- read by ci.yml (openclaw-channel) and release.yml (openclaw-yui-npm) via node-version-file scripts/pkg-run.sh…
9. [\[feature\] Add face-leases and motion-claims concept rules with empty baselines](<https://github.com/yw0nam/YUI/issues/2572>)
   issue · 2026-12-12T13:43:18Z
   ## Work description Once the face lease (`#2561`) and motion claim / per-signal mirror builds land, add the `face-leases` and `motion-claims` entries to `scripts/ci/concept-rules.json` with `baseline: []` and their `// concept-owner:` markers so CI `pnpm rules:check` rejects any…
10. [chore: add the motion-claims concept rule with an empty baseline](<https://github.com/yw0nam/YUI/pull/2593>)
   pull_request · 2026-12-12T13:43:17Z
   ## Summary - Add the `motion-claims` concept rule (`baseline: []`, owner `src/renderer/motion/playback/motion-playback.ts:createMotionPlayback`) to `scripts/ci/concept-rules.json` and the matching `// concept-owner: motion-claims` marker to `src/renderer/motion/playback/motion-p…
11. [\[bug\] A push backend with no key accepts a hello from any local client and does not check the browser Origin](<https://github.com/yw0nam/YUI/issues/2545>)
   issue · 2026-12-12T13:31:37Z
   ## Symptoms With no key configured, both push backends accept a `hello` from any client that can reach the loopback listener, and neither looks at the `Origin` header of the WebSocket upgrade. A browser sends `Origin` on every WebSocket it opens and WebSocket connections are not…
12. [fix!: push backends refuse a browser Origin outside the YUI allowlist](<https://github.com/yw0nam/YUI/pull/2592>)
   pull_request · 2026-12-12T13:31:36Z
   ## Summary Both push backends now check the `Origin` of every `/ws` upgrade, with or without a key, and answer HTTP 403 before the socket opens when it fails. A web page the user opens could reach a keyless loopback listener and chat with the agent; it can no longer. ``` upgrade…
13. [\[bug\] A later push frame's trailing silent cue renders before that frame's own speech](<https://github.com/yw0nam/YUI/issues/2583>)
   issue · 2026-12-12T13:29:17Z
   ## Symptoms On the push transport, a later frame's trailing silent cue (emotion or motion with no speech) can render before that frame's own speech plays. Two frames A ("a" + trailing cue X) and B ("b" + trailing cue Y): her face or motion changes to Y while "a" has just ended a…
14. [fix: a frame's trailing silent cue renders after its own frame's speech](<https://github.com/yw0nam/YUI/pull/2589>)
   pull_request · 2026-12-12T13:29:16Z
   ## Summary On the push transport a frame's trailing silent cue now renders after that frame's own speech. Before, every waiting silent cue sat in one list that fired at the next playback boundary, so frame B's cue landed at frame A's boundary, before B was heard. ``` speech-play…
15. [\[bug\] herdr plugin tests can fail with "Text file busy" when a fake ssh script is run right after it is written](<https://github.com/yw0nam/YUI/issues/2543>)
   issue · 2026-12-12T13:29:06Z
   ## Symptoms The `plugins-rust` CI job failed once on `main` at `ded566bb`, a docs-only commit, and passed on a rerun of the same commit. One herdr test failed: ``` test watch::forward::tests::forward_refuses_a_socket_path_over_100_bytes ... FAILED err: ssh: Text file busy (os er…
16. [fix: herdr test scripts are written by a child process, so running one never meets ETXTBSY](<https://github.com/yw0nam/YUI/pull/2588>)
   pull_request · 2026-12-12T13:29:05Z
   ## Summary `TempDir::script` (the herdr test helper that writes the fake `ssh` and `herdr` scripts) now writes the file through a child `sh`, so the test process never holds a write descriptor of the script. ``` TempDir::script(name, body) before: std::fs::write(bin, body); chmo…
17. [\[feature\] Central admission drops self-started falls under do-not-disturb instead of wire-fall](<https://github.com/yw0nam/YUI/issues/2571>)
   issue · 2026-12-12T13:28:41Z
   ## Work description `src/ambient/locomotion/fall/wire-fall.ts:95` enforces its own `if (!byUser && deps.isDndOn()) return;` check before `bus.push`, while `src/dispatcher/core/classify.ts` classifies every `os_event_watcher` `proactive.*` event as an unheld `now` gesture. Move t…
18. [refactor: drop self-started falls under do-not-disturb in central admission](<https://github.com/yw0nam/YUI/pull/2591>)
   pull_request · 2026-12-12T13:28:39Z
   ## Summary - Move the do-not-disturb drop rule for self-started falls out of `wireFaller` (`src/ambient/locomotion/fall/wire-fall.ts`) into central dispatcher admission (`src/dispatcher/core/admission.ts` and `src/dispatcher/dispatcher.ts`). - Replace `FamilyRules.dndHeld: boole…
19. [\[feature\] Motions mirror per signal only, removing global setMotionMirror](<https://github.com/yw0nam/YUI/issues/2570>)
   issue · 2026-12-12T13:04:15Z
   ## Work description Clips currently mirror through two mechanisms: a mutable global flag `ClipLibrary.setMirror` (`renderer.setMotionMirror`, toggled in `src/dispatcher/tier1/render.ts:199,211`, `src/features/ask/ambient/ask-performance.ts:125,127`, and `src/features/settings-vi…
20. [refactor: mirror motions per signal only and remove setMotionMirror](<https://github.com/yw0nam/YUI/pull/2590>)
   pull_request · 2026-12-12T13:04:14Z
   ## Summary Mirror motion clips exclusively via per-signal `RenderMotionSignal.mirror`, removing the mutable global `ClipLibrary.setMirror` (`motionMirror`) and `Renderer.setMotionMirror`. - **Delete global mirror state (`src/renderer/motion/clip/clip-library.ts`, `src/renderer/t…
21. [\[feature\] playMotion returns a generation-scoped MotionClaim and getCurrentMotion carries kind](<https://github.com/yw0nam/YUI/issues/2569>)
   issue · 2026-12-12T12:31:46Z
   ## Work description Locomotion, stagings, tool panels, and speech currently duplicate `"is this clip still mine"` `getCurrentMotion()?.id === id` checks before calling `playMotion(null)`, post-play claim verifications, and four copies of a `currentMotionKind` closure (`wire-walk…
22. [refactor: return generation-scoped MotionClaim from playMotion and include kind on getCurrentMotion](<https://github.com/yw0nam/YUI/pull/2587>)
   pull_request · 2026-12-12T12:31:44Z
   ## Summary Return a generation-scoped `MotionClaim` handle from `playMotion`, include `kind: MotionKind` on `getCurrentMotion()`, delete all duplicated `getMotionKind` / `currentMotionKind` closures, and split face vs motion ownership in `speech-playback` so cue-less sentences l…
23. [chore: add the face-leases concept rule with an empty baseline](<https://github.com/yw0nam/YUI/pull/2586>)
   pull_request · 2026-12-12T12:27:35Z
   ## Summary Adds the `face-leases` concept rule, so CI rejects any new direct write to her face outside the face owner. The face owner is `src/renderer/expression/face-leases.ts:createFaceLeases`, merged in #2575. ``` scripts/ci/concept-rules.json + face-leases: \.(?:setEmotion|e…
24. [\[feature\] The tool panels' puzzled reaction starts only when she is free for an in-turn reaction](<https://github.com/yw0nam/YUI/issues/2584>)
   issue · 2026-12-12T12:27:20Z
   ## Work description The tool panels' puzzled reaction starts only when she is free for an in-turn reaction. Today `src/features/tool-panels/dispatcher/panel-state.ts` turns her puzzled when a held call fails (`:142`) or runs past `LONG_CALL_MS` (`:123`), checking only that the p…
25. [feat: the tool panels' puzzled reaction starts only when she is free for an in-turn reaction](<https://github.com/yw0nam/YUI/pull/2585>)
   feature · 2026-12-12T12:27:19Z
   ## Summary The tool panels' puzzled reaction now starts only when she is free for an in-turn reaction. A failed or 10 s held call used to turn her puzzled whenever the panels showed, even while she was away, moved by the avatar executor, held by locomotion, or still owed speech.…
26. [\[bug\] A queued utterance's completion fires after the next utterance starts](<https://github.com/yw0nam/YUI/issues/2562>)
   issue · 2026-12-12T12:27:03Z
   ## Symptoms When a second utterance is queued behind one that is still playing, the first utterance's completion fires only after the second has started playing, and in practice after the pipeline stops pumping. The first utterance's bubble release (`surfaces.finishSpeech`, `src…
27. [fix: a queued utterance's completion fires when its own audio ends](<https://github.com/yw0nam/YUI/pull/2580>)
   pull_request · 2026-12-12T12:27:02Z
   ## Summary When a second utterance is queued behind one that is still playing, the first utterance now completes when its own audio ends. That happens before the second utterance's first sentence starts. Before this change, its completion waited until the pump went idle. So its …
28. [\[feature\] Dispatcher resolves one producer-aware Tier2TriggerFamily across policy, projection, marker, and trigger line](<https://github.com/yw0nam/YUI/issues/2568>)
   issue · 2026-12-12T11:41:55Z
   ## Work description Adding or modifying a proactive/tier-2 trigger source currently touches separate prefix chains and switches across `src/dispatcher/core/classify.ts`, `waiting-list.ts`, `src/dispatcher/backend/context-builder.ts`, `client-context-text.ts`, `background-marker.…
29. [refactor: resolve one producer-aware Tier2TriggerFamily across dispatcher](<https://github.com/yw0nam/YUI/pull/2581>)
   pull_request · 2026-12-12T11:41:54Z
   ## Summary Introduce one producer-aware `Tier2TriggerFamily` resolution across the dispatcher so pacing, do-not-disturb holding, presence waiting, waiting-list rank/expiry, context projection, prompt markers, trigger lines, instant-reply skip, and stroll cancellation all read th…
30. [chore: link .agents in worktree-setup and add PR rule/slice check scripts](<https://github.com/yw0nam/YUI/pull/2582>)
   pull_request · 2026-12-12T11:39:56Z
   ## Summary Apply three small agent-harness improvements identified during a session retrospective: - **`scripts/worktree-setup.sh` + `.gitignore` + `docs/agent-guide/harness-enforcement.md`:** Link `$MAIN/.agents` into new worktrees alongside `$MAIN/.claude` (and ignore `/.agent…
