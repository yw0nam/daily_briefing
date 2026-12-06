---
source: "yui-repo"
date: "2026-12-07"
generated_at: "2026-12-07T08:00:19+09:00"
summary: "YUI repository: 19 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-06T23:00:19Z"}
---

# YUI repository: 19 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] Layout migration tracker: waves 1–3, renames, and composing files](<https://github.com/yw0nam/YUI/issues/2382>)
   issue · 2026-12-06T13:24:59Z
   ## Work description The one place that lists every remaining step of the feature-slice migration. Owner goal (2026-12-06): adopt the standard feature-slice layout for developer convenience, a sustainable structure and readability; run waves 1, 2, 3 in order; rename unclear names…
2. [\[feature\] Layout: composing files only route — move the logic in bootstrap and main.ts into modules](<https://github.com/yw0nam/YUI/issues/2379>)
   issue · 2026-12-06T13:24:31Z
   ## Work description Part of the feature-slice migration (#2377 and the waves after it). AGENTS.md says a composing file (`index.ts`, `bootstrap*`, `main.ts`, `create*`, `wire-*`) only imports modules and routes values between them. A read of the composing files on 2026-12-06 (or…
3. [refactor: main's bound checks move into each slice's entry](<https://github.com/yw0nam/YUI/pull/2395>)
   pull_request · 2026-12-06T13:24:30Z
   ## Summary This finishes #2379 item 3. #2385 moved main's Threads clients into `createMainThreads`, but three per-feature `bound` branches stayed in `windows/main.ts`. Each now lives in the slice that owns the feature, and `main.ts` passes `bound` as a value. ``` windows/main.ts…
4. [refactor: the configured bootstrap passes late dependencies by setter](<https://github.com/yw0nam/YUI/pull/2394>)
   pull_request · 2026-12-06T13:12:01Z
   ## Summary #2379 item 2: the configured bootstrap holds no late-bound `let`. Each consumer takes its late dependency through one named setter, the way `core.setPeek` and `setProactiveSource` already do. Bootstrap calls each setter where it used to assign the `let`, so the constr…
5. [docs: map the shared React hooks as their own parts](<https://github.com/yw0nam/YUI/pull/2393>)
   pull_request · 2026-12-06T12:41:05Z
   ## Summary This is the map-only follow-up filed on #2382 during #2387 PR 4's spec review. `src/ui/use-prepended` and `src/ui/use-snapshot` are base folders (`stay` in `feature-slices.json`), but the `ui/quick-controls` part claimed them. So five exchanges showed other windows an…
6. [\[feature\] Layout wave 3: unified, signals, character-menu and quick-controls slices](<https://github.com/yw0nam/YUI/issues/2387>)
   issue · 2026-12-06T12:34:23Z
   ## Work description Build the wave 3 feature-slice moves decided in #2381, in four PRs, until `scripts/ci/feature-slices.json` has an empty `legacy` list. Every move commit is move-only, with renames in separate commits. String literals do not change: stored keys, events, tools,…
7. [refactor: open the quick-controls slice](<https://github.com/yw0nam/YUI/pull/2392>)
   pull_request · 2026-12-06T12:34:22Z
   ## Summary Wave 3, PR 4 of the feature-slice migration (#2387), and the last move: the settings panel and its stage become one slice, `src/features/quick-controls/`. After this PR, `legacy` in `scripts/ci/feature-slices.json` is empty. ``` src/ui/quick-controls/ → src/features/q…
8. [refactor: open the character-menu slice](<https://github.com/yw0nam/YUI/pull/2391>)
   pull_request · 2026-12-06T12:15:05Z
   ## Summary Wave 3, PR 3 of the feature-slice migration (#2387): the Character menu becomes one slice, `src/features/character-menu/`. ``` C1 Character menu wiring takes ports instead of app types (in place) character-menu-ports.ts attitude ShownAttitude (relation-shift) → () => …
9. [refactor: the status label owns the turn tool-status mapping](<https://github.com/yw0nam/YUI/pull/2390>)
   pull_request · 2026-12-06T12:09:01Z
   ## Summary #2379 item 4: the turn tool-status mapping leaves the composing file and moves into the module that owns the status label. ``` src/app/turn/wire-dispatcher.ts inline applyToolStatus (status → showTool / finishTool / hideTool) → removed src/ui/chips/status-label.ts + e…
10. [refactor: open the unified and signals slices](<https://github.com/yw0nam/YUI/pull/2389>)
   pull_request · 2026-12-06T11:41:55Z
   ## Summary Wave 3, PR 2 of the feature-slice migration (#2387). It opens the `unified` and `signals` slices, and `ui/chips` becomes `stay`. ``` src/features/unified/ index.ts ← pet window + app/: createRoutedUserSource, createUserTurnDone, wireUnifiedWindow unified-window.ts ← u…
11. [refactor: move the wave 3 shared pieces to base](<https://github.com/yw0nam/YUI/pull/2388>)
   pull_request · 2026-12-06T11:15:32Z
   ## Summary Wave 3, PR 1 of the feature-slice migration (#2387): the prerequisites. After this PR, the unified, signals, character-menu and quick-controls slices (PRs 2–4) can move with nothing but `git mv` and path rewrites. The PR does three things: - It takes out of `ui/quick-…
12. [\[feature\] Layout wave 2: threads (with Terminal), ask (with request cards), devtools, and the base inversions](<https://github.com/yw0nam/YUI/issues/2380>)
   issue · 2026-12-06T10:30:44Z
   ## Work description Wave 2 of the feature-slice migration (rules and wave 1: #2377). It moves the features whose move needs an inversion first. Decisions settled with the owner's spec consultant on 2026-12-06 (consult brief: W1–W7): 1. **W1 — one `threads` slice, Terminal includ…
13. [\[spike\] Layout wave 3: slices for the character-window surfaces and the Quick Controls split](<https://github.com/yw0nam/YUI/issues/2381>)
   issue · 2026-12-06T10:30:41Z
   ## Uncertainty / question Wave 3 of the feature-slice migration: how do the character-window surfaces and the Quick Controls (settings pages) split into slices and base? 1. **The surfaces cluster.** `ui/surfaces`, `ui/chips`, `ui/notices`, `ui/signals`, `ui/commands`, `ui/messag…
14. [refactor: open the ask and plugins slices](<https://github.com/yw0nam/YUI/pull/2386>)
   pull_request · 2026-12-06T10:29:45Z
   ## Summary Wave 2, PR C of the feature-slice migration (#2380, items 2, 6 and 10). It opens the `plugins` and `ask` slices. That closes wave 2: every legacy folder wave 2 planned is now a slice or base. ``` src/features/ask/ index.ts ← pet window + app/: bridge, performance, pla…
15. [refactor: open the threads and devtools slices with per-window entries](<https://github.com/yw0nam/YUI/pull/2385>)
   pull_request · 2026-12-06T09:56:53Z
   ## Summary Wave 2, PR B of the feature-slice migration (#2380, items 1, 6 and 8; #2379, item 3). It opens the `devtools` and `threads` slices. Before that, it teaches the slice rule that one slice can serve more than one window. **Window entries (rule change).** A slice exposes …
16. [refactor: move the Threads and Ask shared pieces to base](<https://github.com/yw0nam/YUI/pull/2384>)
   pull_request · 2026-12-06T09:15:47Z
   ## Summary Wave 2, PR A of the feature-slice migration (#2380, items 3 and 4). It moves the pieces that the Threads and Ask slices share into base, so that PR B and PR C can move those features without one slice importing another. Every commit is a move, plus the path rewrites t…
17. [\[feature\] Layout: feature-slice rules and wave 1 moves](<https://github.com/yw0nam/YUI/issues/2377>)
   issue · 2026-12-06T08:54:39Z
   ## Work description Add the feature-slice layout rules decided in #2341, then move wave 1 of the features into slices. 1. **Layer order.** A new layer `src/features/<name>/` sits between `ui` and `app`: `contract, tauri-env, logger → config → renderer → settings → io → dispatche…
18. [refactor: feature-slice rule and wave 1 moves](<https://github.com/yw0nam/YUI/pull/2383>)
   pull_request · 2026-12-06T08:54:38Z
   ## Summary Adds the feature-slice layout rule and its check, then moves the first six features into slices. No behaviour changes. ``` src/features/ active-hours/ dispatcher/window-active-hours.ts wire/wire-focus-ended.ts index.ts addressed/ dispatcher/addressed-{producer,source}…
19. [Repository layout: target feature-slice structure and migrate-on-touch ratchet](<https://github.com/yw0nam/YUI/issues/2341>)
   issue · 2026-12-06T07:58:09Z
   Part of #2336 ## Question `src/` currently splits `1,722` tracked files (re-measured 2026-12-06) (`git ls-files src | wc -l`) across 12 horizontal technical layers (`AGENTS.md:35`), so a single feature routinely spans 5 top-level layers (`git show --name-only --format= 4c299234 …
