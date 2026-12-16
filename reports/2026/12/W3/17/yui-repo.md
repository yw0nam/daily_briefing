---
source: "yui-repo"
date: "2026-12-17"
generated_at: "2026-12-17T08:00:18+09:00"
summary: "YUI repository: 8 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-16T23:00:18Z"}
---

# YUI repository: 8 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] Settings: the context window is set on the Connection page](<https://github.com/yw0nam/YUI/issues/2626>)
   issue · 2026-12-16T02:18:36Z
   ## Work description `chat_model_context_window` (default `200000`, `configs/endpoints.json:4`) is the token size the Chat Completions transcript is trimmed to (`src/dispatcher/backend/backend-caller.ts:246-249`) and the denominator of the usage readout on both transports (`src/a…
2. [feat: the context window is set on the Connection page](<https://github.com/yw0nam/YUI/pull/2631>)
   feature · 2026-12-16T02:18:35Z
   ## Summary ```text before Developer Tools › Advanced › Limits › Context window (tokens) the only control after Settings › Connection › Set it by hand › chat section API · provider · address · model · Context window [ 200000 ] tokens · key · Reset Chat Developer Tools › Advanced:…
3. [\[feature\] Settings: a row that another page's setting controls links to that page](<https://github.com/yw0nam/YUI/issues/2623>)
   issue · 2026-12-16T02:18:30Z
   ## Work description Two settings rows depend on a setting on another page and do not point to it. - **Voice › Separate message window.** While the unified chat window shows, the row is locked: its switch is off and disabled, and its sub line reads "Off while the unified chat win…
4. [feat: a settings row that another page's setting controls links to that page](<https://github.com/yw0nam/YUI/pull/2630>)
   feature · 2026-12-16T02:18:29Z
   ## Summary ```text Settings › Voice, while the unified chat window shows Separate message window [ off, disabled ] Off while the unified chat window shows Together › Unified chat └ selects the Together page Settings › Persona, Active hours …foot text… For every character: Proact…
5. [\[feature\] Status label: the screen-watch and screen-capture icons answer in place](<https://github.com/yw0nam/YUI/issues/2624>)
   issue · 2026-12-16T02:18:24Z
   ## Work description On the status label, a click on the screen-watch icon or the screen-capture icon opens the settings window (`src/ui/chips/status-segments.ts:213`, `:224`). Every other segment without a toggle reveals its detail in place on click (`src/ui/chips/status-label-v…
6. [feat: the status label's screen-watch and screen-capture icons answer in place](<https://github.com/yw0nam/YUI/pull/2629>)
   feature · 2026-12-16T02:18:23Z
   ## Summary ```text status label: the eye (screen watch) and the lens (screen capture) before click on the icon -> onOpenSettings("react") / onOpenSettings() the settings window opens after hover, focus or click -> detail in place: "Watching screen changes" [Open Proactive] "Watc…
7. [\[feature\] Tray: the Do Not Disturb item is named Rest](<https://github.com/yw0nam/YUI/issues/2625>)
   issue · 2026-12-16T02:17:57Z
   ## Work description The tray item "Do Not Disturb" (`tray.dnd`, `src/ui/i18n/en.ts:1394`) and the Character menu's "Rest" write one record, `yui.dnd`: a tray click starts "Until I turn it off" or ends the running Rest or Focus (`src/app/dnd/wire-tray-dnd.ts:46-52`). The status l…
8. [feat: the tray's Do Not Disturb item is named Rest](<https://github.com/yw0nam/YUI/pull/2627>)
   feature · 2026-12-16T02:17:55Z
   ## Summary ```text tray menu Character menu before [ ] Do Not Disturb Rest › after [ ] Rest Rest › one record, yui.dnd, one name ``` The tray check and the Character menu's Rest write the same record (`src/app/dnd/wire-tray-dnd.ts:46-52`), and the status label already reads "Res…
