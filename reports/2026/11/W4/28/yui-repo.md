---
source: "yui-repo"
date: "2026-11-28"
generated_at: "2026-11-28T08:00:14+09:00"
summary: "YUI repository: 15 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-11-27T23:00:14Z"}
---

# YUI repository: 15 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [Proactive gap and hourly limits: device-wide or per character](<https://github.com/yw0nam/YUI/issues/2147>)
   issue · 2026-11-27T14:34:13Z
   ## Question Are the proactive gap and the hourly limits device-wide or per character? GLOSSARY.md calls the proactive gap "the device-wide wait after any turn starts", but each pet window builds its own pacer anchored by its own dispatcher (`wire-dispatcher.ts:246`, `dispatcher.…
2. [docs: the proactive gap and the hourly caps are per character](<https://github.com/yw0nam/YUI/pull/2170>)
   pull_request · 2026-11-27T14:34:12Z
   ## Summary The proactive gap and the hourly caps are per character. The code already works this way; the docs said "device-wide". Each pet window builds its own pacer and guardrails (`src/app/turn/wire-dispatcher.ts:253,256`), and both stores resolve to per-preset keys (`yui.pro…
3. [\[feature\] The characters' exchange ends when they have nothing more to say, under the cap the user sets](<https://github.com/yw0nam/YUI/issues/2167>)
   issue · 2026-11-27T13:46:16Z
   ## Work description The chain cap is already a user setting: the Together page row "Answers to another character, in a row" (`src/ui/quick-controls/together/chain-cap/chain-cap-row.tsx`), stored over the config default `rate_limit.addressed_chain_max` (2), and the `yui_run` row …
4. [feat: the backend sees how far the characters' exchange has gone, and a reply without address_character ends it](<https://github.com/yw0nam/YUI/pull/2169>)
   feature · 2026-11-27T13:46:14Z
   ## Summary The characters may trade more turns, up to the cap the user sets on the Together page. An exchange with nothing new in it still has to end early. Whether to go on stays the backend's judgment, so the backend is now told how far the exchange has gone and that a reply w…
5. [\[bug\] The character shakes sideways for a moment each time the Character menu opens](<https://github.com/yw0nam/YUI/issues/2098>)
   issue · 2026-11-27T13:07:56Z
   ## Symptoms Each time the Character menu opens (click on the character), her figure jumps sideways for a very short moment, then settles. The jump lasts a frame or two, but it is easy to notice and distracting. ## Steps to reproduce 1. Run the app on macOS. 2. Click the characte…
6. [\[feature\] Self-started lines that cannot speak now wait and go out together](<https://github.com/yw0nam/YUI/issues/2166>)
   issue · 2026-11-27T12:48:52Z
   ## Work description Self-started candidates that cannot speak now wait instead of being dropped, and go out together later (D-71, D-73). Split out of #2113 so it gets its own spec and review; it lands on #2113's integration branch (`feat/2113-rest-and-waiting`) and ships in the …
7. [\[feature\] Tell the backend when do-not-disturb is on](<https://github.com/yw0nam/YUI/issues/1964>)
   issue · 2026-11-27T12:48:50Z
   ## Work description <!-- What is being built. One issue = one unit of work. --> Do-not-disturb (#1961) holds only the turns the client fires on its own. The backend does not know DND is on, so it cannot choose silence. Tell the backend that DND is on. The backend decides what to…
8. [What the user sees and controls: one place for what will speak, for whom, until when](<https://github.com/yw0nam/YUI/issues/2113>)
   issue · 2026-11-27T12:48:48Z
   Part of #2108 ## Question What does the user see and control about self-started turns? From the #1978 flow walk, "make her quieter for the evening" crosses scopes: - The base pace (Less / Normal / More) is device-wide and applies all day. - Time-of-day control is per character, …
9. [feat!: Rest gets an end and Focus, the bubble says why she spoke, and her lines that cannot speak now wait and go out together](<https://github.com/yw0nam/YUI/pull/2168>)
   pull_request · 2026-11-27T12:48:46Z
   ## Summary Rest gets an end time and Focus, the bubble says why she spoke, and her own lines that cannot speak now wait in one list instead of being dropped (D-79, D-88, D-71, D-73, D-89). ``` Character menu › Rest (right column) tray "Do Not Disturb" yui_run pace.rest status ro…
10. [\[feature\] Architecture map: cap each exchange's carries and write one record per line](<https://github.com/yw0nam/YUI/issues/2161>)
   issue · 2026-11-27T05:00:38Z
   ## Work description Make `docs/agent-guide/architecture/map.js` cheaper to read and edit, keeping every exchange (D-81, #2156; graphify rejected in #2160 because it cannot carry bridge channels, Tauri commands and events, CSS couplings, or what an exchange carries). Measured on …
11. [feat: map:check caps carries at 200 characters and holds both architecture maps to one record per line](<https://github.com/yw0nam/YUI/pull/2164>)
   feature · 2026-11-27T05:00:36Z
   ## Summary The architecture maps get cheaper to read and edit, keeping every exchange (D-81; graphify rejected in #2160). - `carries` is capped at 200 characters for exchanges and window channels, like `role`: `checkMap` reports a longer one from the loop it already shares acros…
12. [chore: worktrees live in .worktrees/ inside the repo, and the dev server skips them](<https://github.com/yw0nam/YUI/pull/2163>)
   pull_request · 2026-11-27T04:06:10Z
   ## Summary Worktrees move from sibling folders (`../YUI-<topic>`) into `.worktrees/<topic>` inside the repo, which `.gitignore:55-56` already ignores (biome reads that file and skips them). - `CONTRIBUTING.md` § Workflow: the worktree example uses `.worktrees/my-topic`. - `vite.…
13. [\[feature\] Character menu draws in its own window, so opening it never resizes the pet window](<https://github.com/yw0nam/YUI/issues/2157>)
   issue · 2026-11-27T03:51:33Z
   ## Work description Fix [The character shakes sideways for a moment each time the Character menu opens](https://github.com/yw0nam/YUI/issues/2098) by drawing the Character menu in its own window, as decided in [Character menu: its own overlay window or growing to the right](http…
14. [feat!: the Character menu draws in its own window, so opening it never resizes the pet window](<https://github.com/yw0nam/YUI/pull/2162>)
   pull_request · 2026-11-27T03:51:31Z
   ## Summary The Character menu draws in its own window, so opening it never resizes the pet window (the cause of #2098: moving the pet window's left or top edge made macOS show the old frame at the new origin for 1–3 frames). ``` pet window (main / pet-<id>) character-menu window…
15. [\[spike\] Can graphify replace or slim the hand-kept architecture map?](<https://github.com/yw0nam/YUI/issues/2160>)
   issue · 2026-11-27T02:07:56Z
   ## Uncertainty / question Can graphify (Graphify-Labs/graphify, PyPI `graphifyy`), a tool that builds a queryable knowledge graph from the code, replace or slim the hand-kept architecture map (`docs/agent-guide/architecture/map.js`) for agents that look for the exchanges between…
