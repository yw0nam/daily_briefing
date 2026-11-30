---
source: "yui-repo"
date: "2026-12-01"
generated_at: "2026-12-01T08:00:20+09:00"
summary: "YUI repository: 19 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-11-30T23:00:20Z"}
---

# YUI repository: 19 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [User motions: how a user or their agent adds clips and assigns them to a reaction and a Band group](<https://github.com/yw0nam/YUI/issues/2197>)
   issue · 2026-11-30T08:51:44Z
   ## Question How does a user, or the user's agent, add motion clips and assign them to a reaction (head pat, tap, idle) and a Band group (closer, as today, distant)? Context: decided in [Relation growth: what the user sees and gets as the relation grows](https://github.com/yw0nam…
2. [Relation UI references: how otaku games and companions show a bond growing](<https://github.com/yw0nam/YUI/issues/2195>)
   issue · 2026-11-30T08:00:08Z
   ## Question How do games and companion apps that otaku use show a bond with a character growing, and what do they give at each step? Collect references (screens, what the player sees and does, how the moment of a step is staged) that the Relation growth mock can start from. Cont…
3. [\[bug\] Hermes cron jobs made outside a YUI conversation never reach her](<https://github.com/yw0nam/YUI/issues/2187>)
   issue · 2026-11-30T07:55:54Z
   ## Symptoms A Hermes Agent cron job created outside a YUI conversation (from Telegram, Discord or the CLI) never reaches the character. `deliver: yui` resolves to no target, and `deliver: origin` without an origin and `deliver: all` skip YUI. Only a job created inside a YUI conv…
4. [fix: Hermes cron jobs with deliver: yui reach her wherever they were made](<https://github.com/yw0nam/YUI/pull/2194>)
   pull_request · 2026-11-30T07:55:53Z
   ## Summary The YUI platform plugin now registers `cron_deliver_env_var="YUI_HOME_CHANNEL"` with Hermes, so Hermes treats `yui` as a cron delivery platform. ``` integrations/hermes/platform/yui/__init__.py ctx.register_platform(..., cron_deliver_env_var="YUI_HOME_CHANNEL") └─ Her…
5. [Relation growth: what the user sees and gets as the relation grows](<https://github.com/yw0nam/YUI/issues/2190>)
   issue · 2026-11-30T07:22:59Z
   Part of #2188 ## Question As a character's Relation toward the user grows, what does the user see and get? Context: - The Relation exists: one value per target, −20..20, five Bands, moved by the brain through `rate_relation`, editable by hand (`GLOSSARY.md` Relation; closed issu…
6. [chore: release.sh runs from an agent session too](<https://github.com/yw0nam/YUI/pull/2193>)
   pull_request · 2026-11-30T07:20:40Z
   ## Summary `scripts/release.sh` no longer refuses to run when `CLAUDECODE` is set, so an agent session can cut a release when the owner asks (owner, 2026-11-30). Its other guards stay: a clean working tree, branch `main`, synced with `origin/main`. `docs/agent-guide/build-run.md…
7. [OpenClaw: can a send-only YUI channel plugin deliver cron announcements to the character?](<https://github.com/yw0nam/YUI/issues/2189>)
   issue · 2026-11-30T07:15:23Z
   Part of #2188 ## Question Can a send-only YUI channel plugin for OpenClaw deliver cron announcements (`--announce --channel yui`) to the character through YUI's `POST /signals`, and what is the smallest plugin that does it? Context: - OpenClaw's cron webhook posts `{jobId, actio…
8. [chore: catalog herdr v0.2.0](<https://github.com/yw0nam/YUI/pull/2192>)
   pull_request · 2026-11-30T07:08:43Z
   ## Summary The checks do not start on a PR opened by GITHUB_TOKEN; before merging, run `gh pr close <n> && gh pr reopen <n>` once. Lists herdr 0.2.0 in the plugin catalog, from the release https://github.com/yw0nam/YUI/releases/tag/plugin-herdr-v0.2.0. ## Related issues N/A ## R…
9. [docs: the v0.7.0 notes carry everything since v0.6.0, and herdr moves to 0.2.0](<https://github.com/yw0nam/YUI/pull/2186>)
   pull_request · 2026-11-30T06:59:21Z
   ## Summary The v0.7.0 release notes (`docs/guide/whats-new.md`) carry everything merged since v0.6.0, and the herdr plugin moves to 0.2.0 for its release tag. - The v0.7.0 section written on 2026-11-29 (reviewed then) gains what merged after it: the Connection page's agent choic…
10. [Wayfinder: one way per concept — consistency rules, refactored on touch](<https://github.com/yw0nam/YUI/issues/2142>)
   issue · 2026-11-30T06:44:25Z
   ## Destination Each concept the code handles in more than one way gets one canonical way and a guard that fails new code taking another way. For every area below, the rule, where it is written, and its guard are decided, and the guards are filed as build issues. Existing code mo…
11. [refactor: every settings switch row is one SwitchRow component, and the descriptor table is gone](<https://github.com/yw0nam/YUI/pull/2185>)
   pull_request · 2026-11-30T06:44:24Z
   ## Summary The fourth and last #2142 follow-up: every settings on/off row is one component. ``` before switch-row.ts: a descriptor table (14 rows from 14 optional stores, tab + position hints) → quick-controls.ts filters by tab → DescriptorRow listening-page-view.tsx: its own Sw…
12. [refactor: every settings page speaks refresh, entered and close](<https://github.com/yw0nam/YUI/pull/2184>)
   pull_request · 2026-11-30T06:16:46Z
   ## Summary The third #2142 follow-up: every settings page speaks one lifecycle. ``` PageView (page-view.tsx) refresh?() reads the stored values when the window opens entered?() its tab shows close?() lands (commits) unsaved input and stops running work: the window closed renames…
13. [refactor: the settings panel reaches its children through React refs only](<https://github.com/yw0nam/YUI/pull/2183>)
   pull_request · 2026-11-30T06:07:33Z
   ## Summary The second #2142 follow-up: a parent in the settings panel reaches a child only through React refs. ``` before parent: const h: XHandle = { current: null } child: useLayoutEffect(() => { h.current = {...}; return () => { h.current = null } }) after parent: const h = c…
14. [chore: one CI check holds the one-way-per-concept rules, and the check lines become yui-check](<https://github.com/yw0nam/YUI/pull/2182>)
   pull_request · 2026-11-30T05:45:32Z
   ## Summary The first of the four #2142 follow-ups, and the check that keeps each of them done. ``` scripts/ci/concept-rules.mjs + concept-rules.json one check for one-way-per-concept rules rule = { id, concept, owner (file:symbol with a concept-owner marker, or a library), patte…
15. [chore: pnpm gates runs one at a time per machine](<https://github.com/yw0nam/YUI/pull/2180>)
   pull_request · 2026-11-30T04:41:34Z
   ## Summary `pnpm gates` (`scripts/ci/gates.sh`) takes a machine-wide lock, `/tmp/yui-gates-<uid>.lock` (a directory holding the holder's pid), so a second run on the same machine prints one `wait` line and starts when the first ends. A lock whose pid is no longer alive is taken …
16. [\[bug\] herdr chips stack one per event and run past the bottom of the character window](<https://github.com/yw0nam/YUI/issues/2179>)
   issue · 2026-11-30T04:40:24Z
   ## Symptoms With several coding agents in herdr, the character window shows one chip per herdr event: 11 rows of `herdr ibricks41 · claude …` stack down the chip column and run past the bottom of the window. In a narrow window the same rows show as dots and also run past the bot…
17. [fix!: herdr chips group by source, a spoken state clears its chip, and the chip column always fits the window](<https://github.com/yw0nam/YUI/pull/2181>)
   pull_request · 2026-11-30T04:40:23Z
   ## Summary Many herdr notifications no longer stack past the bottom of the character window. ``` plugins/herdr done → batched, blocked → urgent; event_id = <machine>:<pane>; label = title · agent · machine dispatcher a group removes its same-id group (same plugin) waiting in the…
18. [\[feature\] Each part of her is set up on its own page; the Connection page opens on the user's agent](<https://github.com/yw0nam/YUI/issues/2173>)
   issue · 2026-11-30T03:05:11Z
   ## Work description A user who already runs a personal agent gets from installing YUI to a talking character by handing the setup to an agent. Today the agent paths are a seven-step skill for OpenClaw (`integrations/openclaw/skills/yui-openclaw-setup/SKILL.md`) and a plugin inst…
19. [feat!: the Connection page opens on the user's agent, and voice and hearing are set on their own pages](<https://github.com/yw0nam/YUI/pull/2178>)
   pull_request · 2026-11-30T03:05:09Z
   ## Summary A user who already runs a personal agent connects it from the Connection page by handing one prompt to an agent, and each part of the character is set up on its own page. ``` Settings Connection her brain only not connected lead sentence → "Which agent?" OpenClaw | He…
