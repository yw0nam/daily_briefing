---
source: "yui-repo"
date: "2026-12-04"
generated_at: "2026-12-04T08:00:16+09:00"
summary: "YUI repository: 69 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-03T23:00:16Z"}
---

# YUI repository: 69 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] Adjust the wording of the context lines YUI sends the backend from Settings](<https://github.com/yw0nam/YUI/issues/2311>)
   issue · 2026-12-03T14:37:44Z
   ## Work description The lines YUI sends the backend in `client_context` describe each turn in fixed English wording: the trigger headline (why she has a turn now), the do-not-disturb line, the screenshot line, and others. The wording is in code (`src/dispatcher/backend/client-co…
2. [feat: adjust client_context line wording overrides from Developer Tools](<https://github.com/yw0nam/YUI/pull/2322>)
   feature · 2026-12-03T14:37:42Z
   ## Summary - Add a device-wide sparse override store (`yui.context-wording`, `"broadcast"` sync) under `src/settings/backend/context-wording-settings.ts` with 12 editable `<client_context>` line definitions whose parser prefixes (`trigger: <kind>`, `cue note `, `do not disturb: …
3. [\[feature\] One name per character, and the settings window in the user's words](<https://github.com/yw0nam/YUI/issues/2008>)
   issue · 2026-12-03T14:26:40Z
   ## Work description The settings window speaks the code's words, one character has two names (`"default"` vs card name `"Yui"`), and the system tray menu is hardcoded in English. ### Storyboard (owner-approved mock: `mocks/settings/character-name-and-copy.html`) 1. **One name ev…
4. [feat(settings): unify character naming, localize tray, and clean settings copy](<https://github.com/yw0nam/YUI/pull/2320>)
   pull_request · 2026-12-03T14:26:38Z
   ## Summary Give every character one canonical display name (her card name, with localized `character.unnamed` fallback only at UI boundaries), remove transport & header relation clutter from Settings headers/stage foot while keeping relation editing on Body › Relations, rewrite …
5. [\[feature\] An Ask carries several questions, answered together in one send](<https://github.com/yw0nam/YUI/issues/2246>)
   issue · 2026-12-03T14:21:49Z
   ## Work description Today a push Ask carries one question: one `prompt`, up to 6 `choices`, `multiple`, `text` and an optional `expires_at` (`docs/reference/push-transport.md:653-663`). The client answers it with one `answer` frame (`push-transport.md:685-705`). An agent that ne…
6. [feat!: an Ask carries several questions, answered together in one send](<https://github.com/yw0nam/YUI/pull/2321>)
   pull_request · 2026-12-03T14:21:47Z
   ## Summary - Allow a push `ask` frame to carry 1 to 4 questions (`ask_id`, optional `title`, `questions: AskQuestion[]` with unique `id`) and answer all of them together in one `answer` frame (`{ type: "answer", ask_id, answers: Record<string, QuestionAnswer> }`). - Keep single-…
7. [\[feature\] Screen watch has no on-screen indicator](<https://github.com/yw0nam/YUI/issues/1967>)
   issue · 2026-12-03T14:17:44Z
   ## Work description While screen watch (`screenSettings`, `yui.screen`) is on, the character window shows nothing that says so. The status label's capture segment reads `screenshotSettings` (pixel capture per turn), not `screenSettings`, so it cannot show screen watch. ### Story…
8. [feat(chips): add static screen-watch indicator to status label](<https://github.com/yw0nam/YUI/pull/2318>)
   pull_request · 2026-12-03T14:17:42Z
   ## Summary Show a static eye indicator (`.yui-status__screen`) inside the pet window status label whenever Screen watch (`screenSettings`, `yui.screen`) is enabled, without altering `.yui-status__capture` (`screenshotSettings`) or adding pulse animations (`One-Pulse Rule`): ``` …
9. [\[feature\] The text input and her speech bubble read as one style](<https://github.com/yw0nam/YUI/issues/2288>)
   issue · 2026-12-03T14:08:59Z
   ## Work description The speech bubble became a scalloped cloud in #2239 (D-134) using `--yui-cloud-plate` and `--yui-cloud-line`, while the text input kept its 12 px rectangle with `--yui-scrim-strong` and neutral `--yui-edge`. Side by side they read as two different styles. ###…
10. [feat(surfaces): unify text input styling with speech bubble](<https://github.com/yw0nam/YUI/pull/2317>)
   pull_request · 2026-12-03T14:08:57Z
   ## Summary Align `.yui-input` (`.yui-ui` character, message, and unified composer) with the speech bubble's warm cloud-family visual language (Direction A from `mocks/character-window/input-bubble-style.html`): ``` src/ui/tokens.css └─ + --yui-radius-composer: 20px (keeps --yui-…
11. [\[feature\] Quick start tells the user it turned proactive speech off](<https://github.com/yw0nam/YUI/issues/2009>)
   issue · 2026-12-03T13:55:13Z
   ## Work description Quick start turns proactive speech and the scheduled greeting off when it connects (`src/ui/quick-controls/connection/quick-start/quick-start.ts:193-194`) and says nothing about it. The product's headline, a companion that speaks up on her own, never happens …
12. [feat: tell free-key users proactive speech starts off with one toggle (#2009)](<https://github.com/yw0nam/YUI/pull/2319>)
   feature · 2026-12-03T13:55:11Z
   ## Summary - Rework the `No agent yet` section in Connection (`en`, `ko`, `ja`) to strongly recommend OpenClaw or Hermes Agent first and fold the free Gemini key setup behind `"If you don't want an agent, start with a free Gemini key"`. - Keep proactive check-ins and scheduled g…
13. [\[feature\] Focus session: one end-of-focus turn to the backend](<https://github.com/yw0nam/YUI/issues/1963>)
   issue · 2026-12-03T12:51:58Z
   ## Work description When a Focus choice (25 or 50 minutes) ends—either because the timer ran out or the user ended it early—send **one** backend turn so the character can speak to it (the remaining scope of `#1963` after `#2168` shipped the Focus controls, status label, tray, an…
14. [feat: send one end-of-focus turn with held signals riding (#1963)](<https://github.com/yw0nam/YUI/pull/2316>)
   feature · 2026-12-03T12:51:57Z
   ## Summary - Emit one `focus.ended` turn from `main` pet windows when Focus finishes (`focus_25` / `focus_50` natural expiry or early `End now`) and bundle `main`'s admissible waiting entries plus deliverable batched and urgent signals (`signals.batch` + `signals.urgent_catchup`…
15. [\[feature\] Each character has her own chat colours](<https://github.com/yw0nam/YUI/issues/2289>)
   issue · 2026-12-03T12:19:54Z
   ## Work description The owner asked that each character can have its own chat colours: the background and colour of her speech bubble, her text input and her Ask window. Today every character shares one look. The theme is device-wide (Dawn or Hearth), and the bubble, input and A…
16. [\[bug\] Missing macOS Screen Recording permission fails silently](<https://github.com/yw0nam/YUI/issues/2125>)
   issue · 2026-12-03T08:46:05Z
   ## Symptoms When screen capture is on but macOS has not granted Screen Recording permission to YUI, capture fails silently. The user sees no notice and gets no way to fix it; the backend receives a screenshot block without an image, and the screen request answers `error: screen …
17. [fix!: without the macOS Screen Recording permission, capture is refused and said so](<https://github.com/yw0nam/YUI/pull/2313>)
   pull_request · 2026-12-03T08:46:03Z
   ## Summary Without the macOS Screen Recording permission, screen capture no longer hands the backend a wallpaper-only image as if it worked. Capture is refused before it runs. The backend is told why, and the status label tells the user and opens the Screen Recording pane. ```te…
18. [docs: testing.md asks for a red test, not a commit order](<https://github.com/yw0nam/YUI/pull/2312>)
   pull_request · 2026-12-03T08:45:28Z
   ## Summary `docs/agent-guide/testing.md` rule 7 asked every contributor for a commit order: a `test:` commit that fails on its own, then a `feat:` or `fix:` commit. With the lighter `CONTRIBUTING.md` (#2310), an outside contributor needs a test that fails without the change, not…
19. [docs: a lighter CONTRIBUTING.md for outside contributors, and a shorter PR template](<https://github.com/yw0nam/YUI/pull/2310>)
   pull_request · 2026-12-03T08:05:04Z
   ## Summary `CONTRIBUTING.md` was one 293-line guide that mixed what an outside contributor needs with the maintainers' own agent workflow. A one-line fix still read as needing a worktree, test-first commits, a storyboard and mock, the architecture map procedure, `pnpm gates`, an…
20. [\[bug\] The settings panel pads 28px for a title bar that sits above the webview](<https://github.com/yw0nam/YUI/issues/2089>)
   issue · 2026-12-03T08:05:00Z
   ## Symptoms The settings window's character header starts about 28px below the top of its webview, which leaves an empty band under the native title bar. The CSS assumes the title bar overlays the content, but in the app the title bar sits above the webview. ## Steps to reproduc…
21. [fix: the settings panel drops the 28px it padded for a title bar above the webview](<https://github.com/yw0nam/YUI/pull/2309>)
   pull_request · 2026-12-03T08:04:58Z
   ## Summary The settings panel no longer pads 28px for a macOS title bar. The title bar sits above the webview, not over it, so the padding was an empty band above the character header. ```diff .yui-preset { - padding: calc(28px + 0.5rem) 0.55rem 0.5rem 0.7rem; + padding: 0.5rem …
22. [\[bug\] The message window's dock button never reaches full opacity on hover](<https://github.com/yw0nam/YUI/issues/2307>)
   issue · 2026-12-03T07:36:37Z
   ## Symptoms In the popped-out message window, the plate's dock button stays at half opacity while the pointer is on it. The "full opacity on hover or keyboard focus" rule never applies while the plate itself is hovered. `src/ui/message/message-plate.css:121` `.yui-plate:hover .y…
23. [fix: the message window's dock button reaches full opacity on its own hover and focus](<https://github.com/yw0nam/YUI/pull/2308>)
   pull_request · 2026-12-03T07:36:35Z
   Closes #2307 ## Summary ```diff .yui-plate:hover .yui-plate__dock { opacity: 0.5 } (0,3,0) -.yui-plate__dock:hover, .yui-plate__dock:focus-visible (0,2,0): always lost while the plate is hovered +.yui-plate .yui-plate__dock:hover, … :focus-visible (0,3,0), declared later: wins -…
24. [\[feature\] Bare toThrow() and toBeDefined/toBeTruthy assertions name the exact error or value](<https://github.com/yw0nam/YUI/issues/2249>)
   issue · 2026-12-03T07:33:54Z
   ## Work description Loose assertions pass for values the test did not mean: `.toThrow()` with no expected error passes on any throw, and `.toBeDefined()` / `.toBeTruthy()` pass for any non-empty value. Each is replaced with the exact error or value the behaviour produces. Measur…
25. [test: src/ui tests name the exact error or value (#2249)](<https://github.com/yw0nam/YUI/pull/2306>)
   pull_request · 2026-12-03T07:33:52Z
   ## Summary The last layer of #2249: every bare `toThrow()` and `toBeDefined()` / `toBeTruthy()` in `src/ui` test files now names the exact error or value. Tests only; no production code changes. Before: 26 hits in 12 files (`git grep -nE '\.toThrow\(\)|\.(toBeDefined|toBeTruthy)…
26. [Wayfinder: frontend direction after the 2026-11-19 structure review](<https://github.com/yw0nam/YUI/issues/1982>)
   issue · 2026-12-03T07:22:58Z
   ## Destination The frontend direction from the 2026-11-19 structure review is settled. React for the form-heavy windows is either adopted, with its rollout split into build slices, or rejected with its measurements. Every other candidate from that review has a merged build slice…
27. [\[feature\] One definition per line glyph after the React rollout](<https://github.com/yw0nam/YUI/issues/2301>)
   issue · 2026-12-03T07:21:29Z
   ## Work description The React rollout (#1982) left the same 24px line glyphs defined in several places, each with its own attribute object or markup string. The cross alone has five copies: `src/ui/commands/command-reply-view.tsx:46` (inline JSX), `src/ui/message/speech-bubble-v…
28. [refactor: one definition per line glyph](<https://github.com/yw0nam/YUI/pull/2305>)
   pull_request · 2026-12-03T07:21:27Z
   Closes #2301 ## Summary The React rollout (#1982) left the same 24px line glyphs (a cross, the input's smaller cross, a chevron) and their SVG attribute objects copied across about twenty views and three markup strings in `ui/quick-controls/constants.ts`. They now have one defin…
29. [\[bug\] A reply right after answering a request snaps her upper body at the idle swap](<https://github.com/yw0nam/YUI/issues/2290>)
   issue · 2026-12-03T07:14:07Z
   ## Symptoms She holds the guide point while a request waits. Release her with an answer (Allow or Deny) and get a reply within about 0.2 s. Her upper body and head then step by up to about 10° in one frame when the idle motion starts. A reply after 3.5 s shows no step, and neith…
30. [fix: a motion started mid-crossfade blends from the pose on screen](<https://github.com/yw0nam/YUI/pull/2304>)
   pull_request · 2026-12-03T07:14:05Z
   ## Summary When a motion starts while an earlier crossfade is still running, her upper body no longer snaps. Every motion still on screen fades out from the weight it is drawn at, and the new motion never reuses an action that is still drawn. ```diff startMotion(next) - clip = c…
