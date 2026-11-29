---
source: "yui-repo"
date: "2026-11-30"
generated_at: "2026-11-30T08:00:18+09:00"
summary: "YUI repository: 6 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo."
sources:
  - {name: "github.com/yw0nam/YUI", status: "ok", last_ok: "2026-11-29T23:00:17Z"}
---

# YUI repository: 6 updates in the last 24 hours, including closed issues, merged pull requests, features, and review requests for Youngwoo.

1. [\[feature\] The project structure and design documents shrink to what stays true: folders and principles, with details beside the code](<https://github.com/yw0nam/YUI/issues/2176>)
   issue · 2026-11-29T14:25:07Z
   ## Work description Two foundation documents have grown to the point where they cost more than they give, measured on main at 9badb404: - `docs/agent-guide/project-structure.md` is 15,737 words: 245 folder lines and 912 file lines, each file with a one-line description. 664 of t…
2. [docs: the project structure lists folders and DESIGN.md keeps a card per component, with details beside the code](<https://github.com/yw0nam/YUI/pull/2177>)
   pull_request · 2026-11-29T14:25:05Z
   ## Summary Two foundation documents shrink to what stays true when code moves, and the detail goes beside the code. No behaviour changes. ``` docs/agent-guide/project-structure.md 1,175 lines -> 312 folders only; a file's description is its first-line comment DESIGN.md 14,496 wo…
3. [docs: license notices for the bundled voice-activity detection files](<https://github.com/yw0nam/YUI/pull/2172>)
   pull_request · 2026-11-29T10:41:59Z
   ## Summary `public/vad/` ships four third-party files for voice-activity detection, and the repository carried no notice for them. ``` public/vad/ vad.worklet.bundle.min.js @ricky0123/vad-web 0.0.30 ISC silero_vad_legacy.onnx Silero VAD MIT ort-wasm-simd-threaded.wasm ONNX Runti…
4. [\[bug\] The Rest "tonight" case of the agent-access document test fails before 08:00 on the runner clock](<https://github.com/yw0nam/YUI/issues/2174>)
   issue · 2026-11-29T10:33:37Z
   ## Symptoms The `web (tsc + vitest)` CI job fails on any pull request whose run starts between 00:00 and 07:59 UTC, whatever the pull request changes: ``` FAIL src/settings/agent-access/document.test.ts > pace.rest > asks to start tonight, and the allowed write reads it back Ass…
5. [test: the Rest "tonight" case of the agent-access document test pins its clock](<https://github.com/yw0nam/YUI/pull/2175>)
   pull_request · 2026-11-29T10:33:35Z
   ## Summary One parameterised test read the real clock, so the `web` job failed for every pull request that ran between 00:00 and 07:59 UTC. ``` src/settings/agent-access/document.test.ts describe("pace.rest") it.each(...)("asks to start %s, and the allowed write reads it back") …
6. [\[feature\] Tidy the chip column so chips beside her do not pile up](<https://github.com/yw0nam/YUI/issues/2120>)
   issue · 2026-11-29T05:10:44Z
   ## Work description The chip column beside the character holds every chip in one stack: signal chips, then the Threads chip, then the delegation chip (`.yui-chip-column`, `src/ui/surfaces/surfaces.ts:158`; mounts: signal chips `src/app/bootstrap-configured.ts:282`, Threads chip …
