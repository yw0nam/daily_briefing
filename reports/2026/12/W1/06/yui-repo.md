---
source: "yui-repo"
date: "2026-12-06"
generated_at: "2026-12-06T08:00:18+09:00"
summary: "YUI repository: 13 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-12-05T23:00:18Z"}
---

# YUI repository: 13 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [docs: align guides, reference, and agent-guide docs with repo state](<https://github.com/yw0nam/YUI/pull/2376>)
   pull_request · 2026-12-05T08:15:03Z
   ## Summary Prose-only documentation drift cleanup across 13 markdown files (`+31 / -28`, zero code, config, test, or CI changes), verified against the current codebase and reviewed for accuracy and low-churn phrasing: - **User & contributor guides** - `plugins/README.md` (`L8`, …
2. [\[feature\] OpenAI custom voice upload](<https://github.com/yw0nam/YUI/issues/1215>)
   issue · 2026-12-05T07:48:35Z
   ## Work description Needs `POST /v1/audio/voice_consents` then `POST /v1/audio/voices`; eligible accounts only. Found during the Sprint 4 onboarding audit; deferred out of the sprint. ## Acceptance criteria - [ ] With the OpenAI TTS provider, importing a clip creates a custom vo…
3. [\[feature\] Move the OpenAI TTS default off gpt-4o-mini-tts before its 2027-01-06 shutdown](<https://github.com/yw0nam/YUI/issues/2369>)
   issue · 2026-12-05T07:48:32Z
   ## Work description OpenAI shuts down `tts-1`, `tts-1-hd` and `gpt-4o-mini-tts` (with its snapshots `gpt-4o-mini-tts-2025-03-20` and `gpt-4o-mini-tts-2025-12-15`) on **2027-01-06** ([deprecations](https://developers.openai.com/api/docs/deprecations), read 2026-12-05). `gpt-4o-mi…
4. [\[spike\] OpenAI speech models shut down on 2027-01-06: what the OpenAI TTS provider does after](<https://github.com/yw0nam/YUI/issues/2171>)
   issue · 2026-12-05T07:48:29Z
   ## Uncertainty / question OpenAI lists `tts-1`, `tts-1-hd` and `gpt-4o-mini-tts` (with its snapshots) for shutdown on 2027-01-06. The named replacement is `gpt-realtime-2.1-mini`, and the speech endpoint does not accept it. What does YUI's `openai` TTS provider do after that dat…
5. [\[feature\] Enter voice IDs for OpenAI-compatible TTS servers](<https://github.com/yw0nam/YUI/issues/2006>)
   issue · 2026-12-05T07:28:38Z
   ## Work description On stock YUI v0.6.0, open **Connection → Detailed settings**, choose **OpenAI** as the TTS provider, set the server URL to `http://127.0.0.1:12393` without `/v1`, and set **TTS model** to `qwen3-tts`. Use a compatible server that exposes `ono_anna` as its spe…
6. [feat!: accept pasted voice IDs per custom OpenAI-compatible TTS URL](<https://github.com/yw0nam/YUI/pull/2361>)
   pull_request · 2026-12-05T07:28:36Z
   ## Summary At a custom OpenAI-compatible TTS URL, the Voice page now takes pasted voice IDs, the same way it does for Fish Audio. The pasted list and the selected voice are kept for each URL. The official OpenAI URL still shows its 13 built-in voices and hides the field. ``` Tts…
7. [\[bug\] A user voice or model deleted in one window comes back from another window's next write](<https://github.com/yw0nam/YUI/issues/2371>)
   issue · 2026-12-05T07:18:24Z
   ## Symptoms A user option deleted in one window (an imported or pasted voice, or an imported VRM model) stays in every other window's in-memory list, and comes back into storage the next time that window writes its user list. Found in the spec review of #2361 (#2006). `createSel…
8. [fix: a user option deleted in one window stays deleted in the others](<https://github.com/yw0nam/YUI/pull/2372>)
   pull_request · 2026-12-05T07:18:23Z
   ## Summary A user option deleted in one window now stays deleted in the others. This covers an imported or pasted voice and an imported VRM model. Storage is the source of truth for the user list: ``` createSelectionStore (src/io/assets/selection-store.ts) loadUserOptions() was …
9. [Mood-driven behaviour: which Mood changes which behaviour, and may she touch other apps' windows?](<https://github.com/yw0nam/YUI/issues/2097>)
   issue · 2026-12-05T07:00:53Z
   Part of #2336 ## Question Which Mood changes which behaviour, and for how long? Examples from the owner: when angry she kicks a window or a website, when sad she cries, when happy or praised she giggles and stays close to the user. Decide the behaviour pools per Mood and everyda…
10. [One Mood model: what the brain owns, what the body receives, and which of today's models stay](<https://github.com/yw0nam/YUI/issues/2093>)
   issue · 2026-12-05T06:31:27Z
   Part of #2336 ## Question What is the one Mood model? Decide what the brain owns and judges, what the body receives (shape, vocabulary, how often, which transports carry it), how deterministic client-side rules (observed input counts and elapsed-time decay) combine with backend …
11. [\[feature\] Voice: TTS-independent generate_express and self-describing TtsProviderAdapter](<https://github.com/yw0nam/YUI/issues/2348>)
   issue · 2026-12-05T05:50:05Z
   ## Work description Make voice direction a property of the TTS provider rather than of one vendor, and stop `generate_express` from knowing anything about a TTS. The direction is settled in the closing comment of `#2093` (item 5). Ships in three PRs, see Stages. Today Irodori's …
12. [\[feature\] TTS provider adapters, stage 3: the voice contract replaces emotion_text and caption](<https://github.com/yw0nam/YUI/issues/2363>)
   issue · 2026-12-05T05:49:26Z
   ## Work description Stage 3 of #2348, the last one: the `voice` contract. Per-utterance voice direction becomes one `voice` object whose shape the active TTS adapter declares, and the Irodori-shaped fields `emotion_text` and `caption` (with `emotion_text_mode` and `emotion_text_…
13. [feat!: one voice object per cue, shaped by the TTS adapter](<https://github.com/yw0nam/YUI/pull/2368>)
   pull_request · 2026-12-05T05:49:24Z
   ## Summary Stage 3 of #2348: an Express cue carries one `voice` object in place of `emotion_text` and `caption`. The active TTS adapter declares the object's shape as a closed JSON Schema subset, the client publishes that schema to the backend, and the adapter is the one place a…
