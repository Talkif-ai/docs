# Changelog

Notable changes to docs.talkif.ai and the API/SDK definition in this repository.

## 2026-12-30

### Added
- Campaigns: what a held campaign is (`holdReason`, `heldUntil`), now also at the daily outbound call limit.

### Changed
- Limits, outbound calls per day: campaigns are held at the limit and dial again in their next calling window.

## 2026-12-25

### Added
- Product changelog page 2026-12-25: tool error bodies, provider refusals during a call, transfer announcements, interruptions.

## 2026-12-24

### Added
- API reference: `GET /billing/charge-types`, synced from the API, with its changelog page.
- API reference: 400 `validation_failed` for an unusable web call offer.

## 2026-12-23

### Added
- API reference: `skipReason` and `lastAttemptAt` on campaign contacts, `publishedByName` and `changeCount` on flow versions, `flowVersion` on a number's connected flow.
- Campaigns: the reasons a contact is skipped, as returned in `skipReason`.
- Test and publish: what each action in Version History does. It compares a version with the current one, not any two.
- Contacts: a section on changing a contact: one note text that is replaced, which values are kept, replaced or cleared.

### Fixed
- Cost breakdown, credits and pricing, how a call works: a call's language model is its own `llm_usage` charge, not a line of `call_usage`; added the `post_transfer_transcription` charge type; `totalCostUsd` is the sum of everything billed for the call.
- API reference: `GET /billing/charges` filters are `chargeType`, `startDate` and `endDate`.

### Changed
- Limits, outbound destinations: until the account's first payment, a call only goes to the country of the number it's made from (`destination_country_not_allowed`, `meta.reason` = `first_payment_required`).
- Webhooks: a new section says what the signature does not cover. Only the timestamp and body are signed, not the method, URL, path or query values, so functions that change something should take their arguments in the body. The allowlist page said the signature proves the whole request is intact.
- Call your backend: the function timeout is 100 ms to 30 s. One table said 35 s.
- API reference synced from backend 0.1.458: the action types that calls can't run (`play_audio`, `webhook`) are gone from the description, and `flow_not_published` is a `400`.
- Product changelog page 2026-12-23 published.

## 2026-12-20

### Added
- CI: a check that fails when an internal service name appears in a tracked file.
- Build: the **Wait** pre/post action (a 1–30 second pause on an agent, `{type: "wait", config: {durationMs}}`), next to Say, and its publish check.

### Changed
- Call your backend: URL `{placeholders}` are allowed in the path only; a function URL must be http/https with a host, no `user:password@`, at most 2,048 characters; a `.` or `..` path value is refused at call time.
- MCP server: the three OAuth scopes (`talkif`, `talkif:tasks`, `talkif:ring`); the person chooses the task and ring capabilities at consent and under Connected apps. The page previously said `talkif` was the only scope.
- API reference synced from backend 0.1.438: error codes `daily_budget_reached` and `mcp_tool_try_limited`, the call's carrier response (`CallCarrierResponse`), `speakBeforeTools` on agents, `gpt-5.6-sol` price, Soniox `stt-rt-v5` retired from the model list.
- Product changelog page 2026-12-14 published.

## 2026-12-14

### Changed
- Members and roles: invitations go to any email address — someone new signs up with it and the invitation waits for them once the address is verified; Admins invite Members and Agents, only the Owner also invites Admins; an invitation expires after 7 days and resending it starts a new 7 days.

## 2026-11-13

### Added
- New page Integrate → Use Talkif from Muse (`/integrate/muse`): connecting Muse to a Talkif account as a custom connector to the MCP server with an API key, the setup message to paste into Muse, choosing scopes and `?read_only=true`, keeping approval on for the tools that cost money or reach people, revoking access, and the errors Muse may report. Linked from the Integrate overview.

## 2026-11-11

### Added
- New page Account → Talkif for iPhone and Mac (`/account/iphone-and-mac-apps`): signing in and signing up in the apps, the AI services consent and how to withdraw it, buying credit and plans with In-App Purchase (monthly and yearly, Pro monthly only, managed and refunded by Apple, not cancelled by deleting the Talkif account), alerts on the iPhone, "Is this you calling?", and answering transferred calls.

## 2026-11-03

### Changed
- API reference synced with production API 0.1.368: `POST /calls/{callId}/end` is `end_active_call` and `GET /calls/webrtc/ice-servers` is `get_webrtc_ice_servers` (reference pages `calls/end-active-call`, `calls/get-webrtc-ice-servers`); the request-name overlay for the old duplicate is removed. Descriptions of phone numbers, public call status, `GET /calls` and `ring_target_required` updated; the unused `AgentRuntime` schema is gone.
- Choose models and voices, Test and publish: a retired model is switched to its replacement on save, validate, test call and publish, with a `model_upgraded` warning, instead of failing with `invalid_model`.
- Write prompts: `system.*` follows the caller's timezone; new `system.weekday` and `contact.recentCalls`. Contacts: the timezone also sets the time in `system.*`.
- Bring your own SIP trunk: the provider delete dialog no longer has a keep/release choice.
- Changelog: new entry for November 3, 2026; links in the November 2 entry and on Web calls point to the renamed reference pages.

## 2026-11-02

### Changed
- API reference synced with production API 0.1.367: 25 operations added (call history/active/details/end, the realtime events WebSocket, browser calls, published flows, flow duplicate/status/tags, account templates, campaign and phone cost breakdowns, campaign counts, contact import preview, default TTS voices, owned numbers, phone number usage); `GET /roles` and `GET /permissions` removed (API keys cannot call them).
- Error codes, models and voices tables follow the production catalog: GPT-6 Sol/Luna, Sonic 3.6 and Grok Voice Transcribe 2.0 added; retired OpenAI, Anthropic, Google, Rime, Sonic 3 and Nova 2 models removed.
- `generate-snippets.mjs` deletes generated tables for providers that left the catalog.

### Fixed
- Write prompts: no longer says `eleven_v3_conversational` performs delivery tags until 13 October 2026 — that model retired on that date; `eleven_v4_turbo` is the tag-capable voice.
- Choose models and voices: names the Deepgram model by its catalogue id (`nova-3-general`), and the suggested starting LLM is `gpt-5.6-luna` without a temperature setting, which it does not accept.
- Choose models and voices: no Rime or Google voice settings, no Google STT; Cartesia Emotion applies to every Cartesia model. Templates: the baseline LLM is `gpt-5.6-luna`.
- Changelog 2026-10-02: `GET /roles` and `GET /permissions` are no longer linked to API reference pages that were removed.
