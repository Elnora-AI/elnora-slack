# Changelog

## [0.4.4](https://github.com/Elnora-AI/elnora-slack/compare/v0.4.3...v0.4.4) (2026-12-30)


### Bug Fixes

* **deps:** update axios to 1.23.0 ([#211](https://github.com/Elnora-AI/elnora-slack/issues/211)) ([2dc78d4](https://github.com/Elnora-AI/elnora-slack/commit/2dc78d4f3a180edb06b1c2be04434a5b454ae05e))

## [0.4.3](https://github.com/Elnora-AI/elnora-slack/compare/v0.4.2...v0.4.3) (2026-11-29)


### Bug Fixes

* **bot:** a big request runs to the end instead of stopping at the 15-step cap ([#188](https://github.com/Elnora-AI/elnora-slack/issues/188)) ([1ff7160](https://github.com/Elnora-AI/elnora-slack/commit/1ff7160ccc1da85be4c3f25dc1a614764708f09d))
* **bot:** a long agent run replies instead of dying silently, and a DM sent meanwhile is not dropped ([#184](https://github.com/Elnora-AI/elnora-slack/issues/184)) ([09f9625](https://github.com/Elnora-AI/elnora-slack/commit/09f962516efa0aa9144e8e4b7a35324cead09193))
* **bot:** a run cut short by the step cap says so instead of "(done — no message)" ([#187](https://github.com/Elnora-AI/elnora-slack/issues/187)) ([fd02d98](https://github.com/Elnora-AI/elnora-slack/commit/fd02d98661b794a7c712e0d31510484144f3aeac))
* **bot:** ideas filed from a paper or post go to Backlog, not To Do ([#190](https://github.com/Elnora-AI/elnora-slack/issues/190)) ([c933fe7](https://github.com/Elnora-AI/elnora-slack/commit/c933fe782eb1242a49bbd980bfc60180c8d718e3))
* **bot:** issues filed from a paper or post cover every idea and say what to do ([#189](https://github.com/Elnora-AI/elnora-slack/issues/189)) ([b815708](https://github.com/Elnora-AI/elnora-slack/commit/b8157086cd35c0ea1c721ceba660da3b19bcfd03))

## [0.4.2](https://github.com/Elnora-AI/elnora-slack/compare/v0.4.1...v0.4.2) (2026-10-13)


### Bug Fixes

* the plugin no longer lists packages Claude Code cannot install ([#148](https://github.com/Elnora-AI/elnora-slack/issues/148)) ([00d64ed](https://github.com/Elnora-AI/elnora-slack/commit/00d64ed5eb8d85da5aaccd285546fc4fe91ffa81))

## [0.4.1](https://github.com/Elnora-AI/elnora-slack/compare/v0.4.0...v0.4.1) (2026-09-24)


### Features

* **bot:** the bot runs on whichever LLM key it finds, from any provider ([#131](https://github.com/Elnora-AI/elnora-slack/issues/131)) ([ff8ab3c](https://github.com/Elnora-AI/elnora-slack/commit/ff8ab3ceee4546c53f95612f9784882f1da74d0e))

## [0.4.0](https://github.com/Elnora-AI/elnora-slack/compare/v0.3.7...v0.4.0) (2026-09-24)


### Features

* **bot:** OpenRouter is one provider choice among four, and Anthropic stays the default ([#130](https://github.com/Elnora-AI/elnora-slack/issues/130)) ([b9d74ce](https://github.com/Elnora-AI/elnora-slack/commit/b9d74ce235ac990776106ca4790f733a8d1db5b5))
* **bot:** the bot runs on OpenRouter with automatic model routing by default ([#128](https://github.com/Elnora-AI/elnora-slack/issues/128)) ([0f90802](https://github.com/Elnora-AI/elnora-slack/commit/0f9080233973774c7f680377976bc1a0c1f20882))

## [0.3.7](https://github.com/Elnora-AI/elnora-slack/compare/v0.3.6...v0.3.7) (2026-09-14)


### Bug Fixes

* **deps:** raise the sharp override floor to 0.35.4 ([7e7205f](https://github.com/Elnora-AI/elnora-slack/commit/7e7205f2ea9fa12f981508615ccc949ae23ce6cf))
* **deps:** raise the sharp override floor to 0.35.4 ([5cf81e2](https://github.com/Elnora-AI/elnora-slack/commit/5cf81e20f98dbded90e0d3b573c99ed52f73c537))

## [0.3.6](https://github.com/Elnora-AI/elnora-slack/compare/v0.3.5...v0.3.6) (2026-09-08)


### Features

* **bot:** let the /new-blog run answer in the conversation it came from ([#110](https://github.com/Elnora-AI/elnora-slack/issues/110)) ([6418cf4](https://github.com/Elnora-AI/elnora-slack/commit/6418cf4ebfcea173d9b608d70f88ca328bc4118b))

## [0.3.5](https://github.com/Elnora-AI/elnora-slack/compare/v0.3.4...v0.3.5) (2026-09-08)


### Bug Fixes

* **deps:** bump qs to 6.16.0 to clear two moderate advisories ([#102](https://github.com/Elnora-AI/elnora-slack/issues/102)) ([da81a9e](https://github.com/Elnora-AI/elnora-slack/commit/da81a9e043ca2fd6c75c2cdc1437085c9ab34c1d))

## [0.3.4](https://github.com/Elnora-AI/elnora-slack/compare/v0.3.3...v0.3.4) (2026-09-07)


### Features

* **bot:** add /new-blog, starting a drafting workflow from an idea ([#91](https://github.com/Elnora-AI/elnora-slack/issues/91)) ([4843d3f](https://github.com/Elnora-AI/elnora-slack/commit/4843d3f354daadde37e7ce6995126a8e5c268944))

## [0.3.3](https://github.com/Elnora-AI/elnora-slack/compare/v0.3.2...v0.3.3) (2026-09-01)


### Bug Fixes

* **deps:** bump next to 16.3.4 in the bot template ([#90](https://github.com/Elnora-AI/elnora-slack/issues/90)) ([c8205c3](https://github.com/Elnora-AI/elnora-slack/commit/c8205c3d72bc918da79c542a50b4da8b0c79506a))
* **deps:** raise the postcss override to &gt;=8.5.26 to close GHSA-2v37-7h3g-55p8 ([#88](https://github.com/Elnora-AI/elnora-slack/issues/88)) ([4aeccea](https://github.com/Elnora-AI/elnora-slack/commit/4aeccea5b1c11e760685a7cefcc55976b80c0bcc))

## [0.3.2](https://github.com/Elnora-AI/elnora-slack/compare/v0.3.1...v0.3.2) (2026-07-28)


### Bug Fixes

* **deps:** ship @slack/web-api v8 in the published CLI ([#64](https://github.com/Elnora-AI/elnora-slack/issues/64)) ([682e1b1](https://github.com/Elnora-AI/elnora-slack/commit/682e1b1abe6eec647526a2270b08440b29fc155c))

## [0.3.1](https://github.com/Elnora-AI/elnora-slack/compare/v0.3.0...v0.3.1) (2026-07-28)


### Bug Fixes

* **deps:** bump the chat SDK family to 4.35.0 in lockstep ([#56](https://github.com/Elnora-AI/elnora-slack/issues/56)) ([26d323a](https://github.com/Elnora-AI/elnora-slack/commit/26d323af581511bf58d2e144afa94deb788b86af))

## [0.3.0](https://github.com/Elnora-AI/elnora-slack/compare/v0.2.0...v0.3.0) (2026-07-27)


### ⚠ BREAKING CHANGES

* **bot:** knowledge base is read and write for every deployment ([#50](https://github.com/Elnora-AI/elnora-slack/issues/50))

### Features

* **bot:** knowledge base is read and write for every deployment ([#50](https://github.com/Elnora-AI/elnora-slack/issues/50)) ([a049649](https://github.com/Elnora-AI/elnora-slack/commit/a0496491eece0a71625194860257adc1fc8f54fd))
* **bot:** let the agent edit knowledge-base files and create files anywhere ([#49](https://github.com/Elnora-AI/elnora-slack/issues/49)) ([4c98ca7](https://github.com/Elnora-AI/elnora-slack/commit/4c98ca72440fe16fe2870c5da23af34bab02e433))


### Bug Fixes

* **deps:** resolve both open Dependabot alerts (sharp libvips CVEs, brace-expansion DoS) ([#47](https://github.com/Elnora-AI/elnora-slack/issues/47)) ([11ac58d](https://github.com/Elnora-AI/elnora-slack/commit/11ac58d2b62a47b6a6a581c0d1377fec82f83cdd))

## [0.2.0](https://github.com/Elnora-AI/elnora-slack/compare/v0.1.5...v0.2.0) (2026-07-26)


### ⚠ BREAKING CHANGES

* **deps:** bump ai to 7, p-retry to 8, setup-node to v7; raise bot Node floor to 22 ([#45](https://github.com/Elnora-AI/elnora-slack/issues/45))

### Miscellaneous Chores

* **deps:** bump ai to 7, p-retry to 8, setup-node to v7; raise bot Node floor to 22 ([#45](https://github.com/Elnora-AI/elnora-slack/issues/45)) ([80a8032](https://github.com/Elnora-AI/elnora-slack/commit/80a803215e2e32e7affce0855e4f004b81f3f1e9))

## [0.1.5](https://github.com/Elnora-AI/elnora-slack/compare/v0.1.4...v0.1.5) (2026-07-15)


### Features

* **bot:** reliable thread memory + recency/date search ([#30](https://github.com/Elnora-AI/elnora-slack/issues/30)) ([780bb0e](https://github.com/Elnora-AI/elnora-slack/commit/780bb0e937bd3a31ffec93020bcfb850e37d9b15))


### Bug Fixes

* **bot:** strip slack: prefix from resolved channel id ([#31](https://github.com/Elnora-AI/elnora-slack/issues/31)) ([c869afb](https://github.com/Elnora-AI/elnora-slack/commit/c869afb678010e6de28a82d4930a725d32409ba5))

## [0.1.4](https://github.com/Elnora-AI/elnora-slack/compare/v0.1.3...v0.1.4) (2026-07-15)


### Features

* **bot:** add linearRecentIssues tool for recency-sorted issue queries ([#27](https://github.com/Elnora-AI/elnora-slack/issues/27)) ([4769a20](https://github.com/Elnora-AI/elnora-slack/commit/4769a20ba56d5056b9e9db955ad1faa7e14002e8))
* **bot:** emoji-reaction actions, per-user attribution, branding setup step ([#24](https://github.com/Elnora-AI/elnora-slack/issues/24)) ([cb4d22f](https://github.com/Elnora-AI/elnora-slack/commit/cb4d22fd456216ba0283c329faabe6a9a227bced))


### Bug Fixes

* **bot:** bump @ai-sdk/openai and @ai-sdk/google to v3 line ([#22](https://github.com/Elnora-AI/elnora-slack/issues/22)) ([8008bb9](https://github.com/Elnora-AI/elnora-slack/commit/8008bb99b40de5d5f4affbb4f3d234549c64ad2e))
* **bot:** produce full-quality notes and stop duplicate writes ([#26](https://github.com/Elnora-AI/elnora-slack/issues/26)) ([fc64f2c](https://github.com/Elnora-AI/elnora-slack/commit/fc64f2cf5cec524d390191bed52733137057ab4e))
* **bot:** rename reserved slash commands + make knowledge base the default install ([#25](https://github.com/Elnora-AI/elnora-slack/issues/25)) ([fb4f53a](https://github.com/Elnora-AI/elnora-slack/commit/fb4f53a3e0c294eeb17bbe259cfcc92507977088))

## [0.1.3](https://github.com/Elnora-AI/elnora-slack/compare/v0.1.2...v0.1.3) (2026-07-14)


### Features

* **bot:** any-LLM provider + Exa/Perplexity/Valyu search ([#19](https://github.com/Elnora-AI/elnora-slack/issues/19)) ([4211a67](https://github.com/Elnora-AI/elnora-slack/commit/4211a677d30a239303ac20486699f0f4bb241273))
* **bot:** slash commands (/ask /note /search /status) ([#20](https://github.com/Elnora-AI/elnora-slack/issues/20)) ([022f5c6](https://github.com/Elnora-AI/elnora-slack/commit/022f5c6a3b2007f43b6ece7481a458efab998279))


### Bug Fixes

* **bot:** correctness — no double-reply + live conversation memory ([#18](https://github.com/Elnora-AI/elnora-slack/issues/18)) ([2905c92](https://github.com/Elnora-AI/elnora-slack/commit/2905c92a0da5c7723614c1d4bbfb639986726ad1))
* **bot:** log only error type in /api/send (js/log-injection [#2](https://github.com/Elnora-AI/elnora-slack/issues/2)) ([#17](https://github.com/Elnora-AI/elnora-slack/issues/17)) ([20ec6a0](https://github.com/Elnora-AI/elnora-slack/commit/20ec6a06a2c8cfaa7c2b3c295362d03f139f1445))
* **bot:** pin chat SDK to 4.32.0 — 4.34.0 breaks Slack signature verify ([#16](https://github.com/Elnora-AI/elnora-slack/issues/16)) ([d0bb350](https://github.com/Elnora-AI/elnora-slack/commit/d0bb3507c507ed2e8f0473f7e567874e15a5947b))
* **bot:** sanitize error detail before logging in /api/send ([#14](https://github.com/Elnora-AI/elnora-slack/issues/14)) ([97650ea](https://github.com/Elnora-AI/elnora-slack/commit/97650ea5c52719b02ec0847a269cc7f05cffa852))
* **bot:** sanitize error detail before logging in /api/send ([#21](https://github.com/Elnora-AI/elnora-slack/issues/21)) ([fdd6cd8](https://github.com/Elnora-AI/elnora-slack/commit/fdd6cd893bf6bcf60c6f34a2780aa391848af7d1))

## [0.1.2](https://github.com/Elnora-AI/elnora-slack/compare/v0.1.1...v0.1.2) (2026-07-14)


### Bug Fixes

* **ci:** build before test in the release workflow ([#11](https://github.com/Elnora-AI/elnora-slack/issues/11)) ([f905c46](https://github.com/Elnora-AI/elnora-slack/commit/f905c4637d42de93d8baee25f761f9eab32eeaab))

## [0.1.1](https://github.com/Elnora-AI/elnora-slack/compare/v0.1.0...v0.1.1) (2026-07-14)


### Features

* **bot:** deployable two-way Slack AI agent template ([#8](https://github.com/Elnora-AI/elnora-slack/issues/8)) ([ce15bf8](https://github.com/Elnora-AI/elnora-slack/commit/ce15bf81ce9ebea834506d75889a335e7d87c4b3))


### Bug Fixes

* **deps:** force postcss &gt;=8.5.10 (CVE-2026-41305) ([#9](https://github.com/Elnora-AI/elnora-slack/issues/9)) ([7b6b0d0](https://github.com/Elnora-AI/elnora-slack/commit/7b6b0d0cbffa337d53cfdc302a28e9d1ed3acc58))

## 0.1.0

Initial release.

### Features

* Complete Slack Web API CLI — 201 methods across 29 command groups, generated from the official OpenAPI spec plus hand-authored coverage for canvases, lists, bookmarks, and functions on `@slack/web-api`.
* Dual-token auth with fail-fast user-token enforcement for `search.*`, format validation, and a strict 3-key `.env` loader (`~/.config/elnora-slack/.env`).
* Agent-friendly output: JSON by default, `--compact`, `--output table|csv`, `--fields`, typed exit codes, and secret redaction on every error path.
* Client-side token-bucket rate limiting with `Retry-After` backoff, cursor pagination, and an SSRF host allow-list.
* Claude Code plugin `slack-workspace`: the `slack-cli` and `slack-messages` skills (draft-and-approve gate before any send), the `/slack-sync` command, and a SessionStart staleness hook for the workspace reference cache.
* `app-manifest.json` to bootstrap your own Slack app, scheduled-job templates (launchd + cron), and a publication guard that keeps tokens, concrete Slack IDs, and populated references out of the repo.
