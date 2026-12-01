---
source: "yui-repo"
date: "2026-12-02"
generated_at: "2026-12-02T08:00:19+09:00"
summary: "YUI repository: 37 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-01T23:00:19Z"}
---

# YUI repository: 37 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [feat: plugin servers resolve commands through the login PATH, skills serve sibling documents, yui.info reports the OS](<https://github.com/yw0nam/YUI/pull/2234>)
   feature · 2026-12-01T15:08:29Z
   ## Summary Batch 1 of #2231: the parts of the agent-plugin path that work on their own today. Nothing here adds a way for an agent to install a plugin; that arrives with the Plugin request card in batch 2. ``` src-tauri/src/mcp_host/ ├── shell_path.rs (new) login-shell PATH read…
2. [\[bug\] OpenClaw: YUI's client tools are deferred behind Tool Search by default](<https://github.com/yw0nam/YUI/issues/2230>)
   issue · 2026-12-01T15:07:19Z
   ## Symptoms On OpenClaw 2026.11.12 the YUI channel plugin's client tools are not shown to the model as direct tool schemas. They sit in the Tool Search catalog and must be searched and described before use. Affected tools: `generate_express`, `body_action`, `address_character`, …
3. [fix: openclaw channel tools stay directly visible under Tool Search (#2230)](<https://github.com/yw0nam/YUI/pull/2233>)
   pull_request · 2026-12-01T15:07:17Z
   ## Summary OpenClaw 2026.11.12 turns structured Tool Search on for embedded runs when `tools.toolSearch` is unset, and puts every plugin tool that does not declare `catalogMode: "direct-only"` into its catalog. YUI's five client tools then reached the model only as catalog entri…
4. [Relation growth: Character menu row and the Relation shift moment, mock](<https://github.com/yw0nam/YUI/issues/2196>)
   issue · 2026-12-01T15:00:53Z
   ## Question What do the Character menu row and the Relation shift moment beside her look like? An interactive mock the owner operates, built from the references. Context: decisions in [Relation growth: what the user sees and gets as the relation grows](https://github.com/yw0nam/…
5. [\[feature\] Motion clips for the Settings stage: wave, cover_eyes, a yawn, a free thinking](<https://github.com/yw0nam/YUI/issues/2086>)
   issue · 2026-12-01T12:48:11Z
   ## Work description Add the motion clips the Settings stage reactions and entry families name but the shipped app lacks. Each clip goes into `public/motions/` (tracked) through the Mixamo → `.vrma` route (`.claude/skills/mixamo-to-vrma`) and gets a `configs/motions.json` entry. …
6. [She comes along: travel into the settings stage, dock, and come home](<https://github.com/yw0nam/YUI/issues/2046>)
   issue · 2026-12-01T12:48:08Z
   ## Question Build the come-along: opening settings brings her from her spot to the settings window's stage area, docked; closing sends her home. - `comeAlong({ stageRect, page })` returns `docked` or `stayed`; `goHome()`; docking through `window_dock_attach`; the two windows exc…
7. [\[spike\] Measure a monitor-sized transparent pet window on macOS and Windows](<https://github.com/yw0nam/YUI/issues/1971>)
   issue · 2026-12-01T12:46:43Z
   ## Uncertainty / question Can a transparent, always-on-top window the size of a 4K monitor render the VRM at idle at 30 fps, and do clicks on its transparent pixels reach the app underneath? Pass criteria: 1. Idle GPU and CPU use is no more than 2x that of the current 400x600 pe…
8. [\[feature\] Monitor crossing for the stage window](<https://github.com/yw0nam/YUI/issues/1975>)
   issue · 2026-12-01T12:46:40Z
   ## Work description Placeholder. Promote before work starts. Stage 3 of the roadmap in #1970. Goal: the character walks from one monitor to another while the stage window is in use. Known work (not yet scoped): - Re-cover the new monitor after a crossing. - Re-read the renderer …
9. [\[feature\] Stage window: always-on monitor-sized pet window](<https://github.com/yw0nam/YUI/issues/1974>)
   issue · 2026-12-01T12:46:37Z
   ## Work description Placeholder. Promote before work starts. Stage 2 of the roadmap in #1970. Goal: an always-on, monitor-sized, transparent, always-on-top stage window. The character moves inside it as a render offset, not by OS window moves. Known work (not yet scoped): - The …
10. [docs: the Hermes desire and smoke-test skills keep each rule once and end every step on a check](<https://github.com/yw0nam/YUI/pull/2228>)
   pull_request · 2026-12-01T11:58:50Z
   ## Summary Prunes the other three Hermes skills for their agent reader, the same pass as #2227. `yui-desire-install` - Step 3's check greps `DESIRE_STATE_DIR`, the one optional variable. It now checks the two required ones and `terminal.env_passthrough`. The `DESIRE_CHAT_PLATFOR…
11. [docs: the Hermes setup skill keeps each rule once and ends every step on a check](<https://github.com/yw0nam/YUI/pull/2227>)
   pull_request · 2026-12-01T11:50:09Z
   ## Summary Prunes the Hermes setup skill for its agent reader. No command inside a code block changes. - `python3` leaves `prerequisites.commands` and the Windows convention: the bash path creates the key with `openssl` (#2224); the PowerShell block keeps `py -3`. - The cmd form…
12. [docs: the OpenClaw setup skill has the user run the install and the key line, and its config writes wait for approval](<https://github.com/yw0nam/YUI/pull/2226>)
   pull_request · 2026-12-01T11:43:49Z
   ## Summary The OpenClaw setup skill now splits the work the way OpenClaw lets an agent do it: ``` step 1 install plugin agent -> User (own terminal) then agent: plugins list step 2 port set agent exec -> openclaw tool, user approves ("Allow once") key create agent -> User (own t…
13. [docs: the Hermes setup skill creates the key with openssl, which Hermes does not flag](<https://github.com/yw0nam/YUI/pull/2224>)
   pull_request · 2026-12-01T11:27:44Z
   ## Summary The Hermes setup skill's key line now uses `openssl rand -hex 16` in place of `python3 -c 'import secrets; …'`. ``` - key="yui-$(python3 -c 'import secrets; print(secrets.token_hex(16))')" && [ ${#key} -eq 36 ] && … + key="yui-$(openssl rand -hex 16)" && [ ${#key} -eq…
14. [\[feature\] Plain-word names: Settings visit, Stage spot, Status label, Instant reply, Entry set, Pronunciation list](<https://github.com/yw0nam/YUI/issues/2222>)
   issue · 2026-12-01T08:56:33Z
   ## Work description Owner decisions, 2026-12-01 (#2217), under the naming rule at the top of `GLOSSARY.md`. Six user-visible terms get plain-word names: | Old term | New term | Code forms | |---|---|---| | Come-along | Settings visit | `come-along` → `settings-visit`, `comeAlong…
15. [refactor!: plain-word names: Settings visit, Stage spot, Status label, Instant reply, Entry set, Pronunciation list](<https://github.com/yw0nam/YUI/pull/2223>)
   pull_request · 2026-12-01T08:56:31Z
   ## Summary Owner decisions (#2217, 2026-12-01), under the naming rule at the top of `GLOSSARY.md`: six terms for things the user sees get plain words. | Before | After | Code forms | |---|---|---| | Come-along | Settings visit | `ambient/come-along/` → `ambient/settings-visit/`,…
16. [Plain-word names for user-visible glossary terms](<https://github.com/yw0nam/YUI/issues/2217>)
   issue · 2026-12-01T08:23:18Z
   ## Uncertainty / question Which glossary terms for things the user sees or feels get plain-word names under the naming rule of #2216? The rule (owner, 2026-12-01): a term for something the user sees or feels is a plain word a reader, a non-native English reader too, understands …
17. [\[feature\] Stage clips for head pat, chest/hips tap and idle](<https://github.com/yw0nam/YUI/issues/2209>)
   issue · 2026-12-01T08:11:12Z
   Part of #2188 ## Work description Head pat, chest/hips tap and idle play a different clip (for idle, a different pool) at each relation stage: **closer** (bands warm, close), **neutral** (band neutral, today's clips) and **distant** (bands cold, hostile). The clips were picked b…
18. [feat: head pat, chest/hips tap and idle play clips per closeness](<https://github.com/yw0nam/YUI/pull/2221>)
   feature · 2026-12-01T08:11:10Z
   ## Summary Head pat, chest/hips tap and idle now play a clip, or for idle a pool, per **Closeness**: `closer` (attitude warm or close), `neutral`, `distant` (cold or hostile). The picks are the owner's, recorded in #2202 and #2209. **Head pat and tap clips** | Reaction | closer …
19. [\[feature\] Connect a push agent by approving a pairing code instead of pasting its key](<https://github.com/yw0nam/YUI/issues/2220>)
   issue · 2026-12-01T08:05:56Z
   ## Work description YUI connects to a push agent (OpenClaw, Hermes Agent) through that agent's own pairing instead of a pasted key. The decision and its facts are in #2214, in the conclusion comment. - **Client.** YUI makes its own key at random the first time a push connection …
20. [\[spike\] Connect a push agent without pasting its key](<https://github.com/yw0nam/YUI/issues/2214>)
   issue · 2026-12-01T07:33:17Z
   ## Uncertainty / question Can a user connect YUI to their agent without copying the key by hand? Today the user does this for both push agents, OpenClaw and Hermes Agent: 1. Copy the prompt for their agent. 2. The agent runs the setup skill. 3. The user runs the key command in t…
21. [\[feature\] Relation terms in people's words: Band becomes Attitude, Closeness added](<https://github.com/yw0nam/YUI/issues/2216>)
   issue · 2026-12-01T07:26:31Z
   ## Work description Owner decisions, 2026-12-01: 1. **Naming rule, set at the top of `GLOSSARY.md`.** A character's relation to the user, or to another character, is treated as a relationship between two people, and its terms are the words people use about a relationship. A term…
22. [refactor!: relation terms in people's words: Band becomes Attitude, Closeness added](<https://github.com/yw0nam/YUI/pull/2219>)
   pull_request · 2026-12-01T07:26:29Z
   ## Summary Owner decisions (#2216, 2026-12-01). **Naming rule.** `GLOSSARY.md` gets a naming rule. A character's relation is named in the words people use about a relationship between two people. Anything the user sees or feels gets a plain word a non-native reader understands. …
23. [\[feature\] Hermes platform plugin installs with hermes plugins install from the release tag](<https://github.com/yw0nam/YUI/issues/2211>)
   issue · 2026-12-01T07:24:51Z
   ## Work description The Hermes platform plugin `yui` is installed with Hermes Agent's own plugin installer instead of the setup skill's download-and-copy step. Today `integrations/hermes/platform/yui/skills/yui-platform-install/SKILL.md` step 1 downloads the plugin from the rele…
24. [docs: the Hermes platform plugin installs with hermes plugins install, pinned to the release commit](<https://github.com/yw0nam/YUI/pull/2218>)
   pull_request · 2026-12-01T07:24:49Z
   ## Summary The Hermes setup skill now installs the yui platform plugin with Hermes's own plugin installer. Before this change, a Python script downloaded the release zip and copied the plugin folder. ``` SKILL.md step 1 (before) save yui_copy_plugin.py -> python3 yui_copy_plugin…
25. [fix: the Connection page asks for the key and clears its done line on Change](<https://github.com/yw0nam/YUI/pull/2215>)
   pull_request · 2026-12-01T06:32:55Z
   ## Summary This PR follows up #2213 on the Connection page. Since #2213 OpenClaw takes the same socket path as Hermes Agent. A storyboard walk of that path found one misleading label and one stale line, and the #2173 mock still showed the removed token path. This PR fixes those …
26. [\[feature\] OpenClaw channel plugin: YUI's push transport on OpenClaw](<https://github.com/yw0nam/YUI/issues/2199>)
   issue · 2026-12-01T05:18:22Z
   ## Work description Build the OpenClaw channel plugin `yui` under `integrations/openclaw/channel/`, written in TypeScript. It serves YUI's push transport (`docs/reference/push-transport.md`) the same way the Hermes platform plugin does (`integrations/hermes/platform/yui/`). YUI …
27. [feat!: OpenClaw serves YUI's push transport through a channel plugin](<https://github.com/yw0nam/YUI/pull/2213>)
   pull_request · 2026-12-01T05:18:21Z
   ## Summary OpenClaw now serves YUI's push transport through a TypeScript OpenClaw channel plugin. The plugin follows the Hermes platform plugin's design. The OpenClaw Responses route and the token setup path it alone used are removed. ``` integrations/openclaw/channel/ npm packa…
28. [\[feature\] Motion rows show the motion id; wave and yawn clips renamed](<https://github.com/yw0nam/YUI/issues/2210>)
   issue · 2026-12-01T05:17:15Z
   ## Work description Owner decisions, 2026-12-01: 1. **Motion descriptions are removed.** The one-line descriptions of what each clip looks like did not match the clips on screen, so they all go: the description text in `docs/guide/motions.md`, and the names and subtitles of the …
29. [feat: motion rows show the motion id; wave and yawn clips renamed to hi and stretch](<https://github.com/yw0nam/YUI/pull/2212>)
   feature · 2026-12-01T05:17:14Z
   ## Summary Owner decisions (#2210, 2026-12-01). The per-motion descriptions did not match what the clips do on screen, so they are removed. Three clips are renamed to say what they show. - **Renames.** - `public/motions/{wave_01,wave_02,yawn}.vrma` → `{hi_01,hi_02,stretch}.vrma`…
30. [User motions: default clips for the closer and distant stages](<https://github.com/yw0nam/YUI/issues/2202>)
   issue · 2026-12-01T04:46:35Z
   Part of #2188 ## Question Which shipped clips play for head pat, chest/hips tap and idle at the closer stage (warm, close) and at the distant stage (cold, hostile)? Context: decided in [User motions: how a user or their agent adds clips and assigns them to a reaction and a Band …
