# Changelog

Notable changes for platform users and application maintainers.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.25.0] - 2026-12-01

### Added
- Skills can reserve an undelivered final tool for a forced answer; voice narration uses this step so step and loop limits can still deliver the requested audio.
- Optional voice input transcribes addressed Telegram voice notes with ElevenLabs Scribe, supports per-group wake words and per-chat voice settings, and can reply with narration. STT is disabled by default and uses a separate restricted API key and seconds caps. `VOICE_STT_MODEL` accepts `scribe_v1`, `scribe_v2` (default) and `scribe_v3`.

### Security
- Voice settings are gated and checked again at command/tool execution: DMs require normal DM access, while groups require an administrator or operator.

### Changed
- `member_expenses` accepts batches of up to 20 members while retaining the legacy single `member` argument. Unknown explanation topics list only currently visible topics and aliases.
- `search_web`'s description tells the model to stop searching once two sources agree or three searches find nothing new.
- Turn metrics log lines gain a trailing `final_tool=` field (the reserved final tool that ran, or `-`).

## [0.24.2] - 2026-11-23

### Changed
- Google Sheet reads list tabs and read every tab within per-tab row and character limits when no tab is selected. Tab names match case-insensitively; missing or ambiguous tabs return actionable untrusted content. `trip_read_file` accepts an optional `tab`.

### Fixed
- `itinerary_summary` returns raw Sheet tabs for non-tracker spreadsheets instead of failing.

## [0.24.1] - 2026-11-23

### Fixed

- Google Sheets links with the same `gid` in the query and fragment are accepted when checking
  human posted file links. Conflicting or non numeric tab IDs remain invalid.
- Chat history search falls back to SQL when Elasticsearch returns no hits. The fallback first
  tries the full phrase, then ranks matches for up to six query words of at least three characters.
- In private-ledger mode, balance cards, trip summary cards and expense exports requested in a DM
  for a group ledger are sent to the DM instead of the group chat. No configuration change.

## [0.24.0] - 2026-11-19

### Added
- Google: `google_add_sheet_tab(url, tab)` adds a formatted tab (the `google_create_workbook` tab schema) to a Sheet. It never renames the file or touches other tabs; name collisions and `GOOGLE_MAX_TABS` are checked at preview and again at confirmation.
- Google: `google_replace_sheet_tab(url, tab_name, tab)` clears one tab of a bot-made Sheet (values, formats, validation, banding, filter, conditional formats, merges) and rewrites it in place, keeping its `sheetId`. It refuses tabs with charts, protected ranges or filter views and never changes other tabs.
- Google: `google_append_doc_blocks(url, blocks, tab_id)` appends `google_create_rich_doc` blocks to the end of a Doc or a chosen tab. New paragraphs don't inherit the previous paragraph's style, marks or bullets; only the new tables are filled, from read-back indices; every write carries a Docs revision precondition; the existing content is verified unchanged. A shared (human) Doc's revision is frozen at preview, so a Doc edited since then is refused.
- Google: `google_trash_file(url)` moves a bot-made file from this chat and topic to Drive trash (restorable for 30 days) and records `trashed_at`. It always asks for confirmation, refuses human files, trip-attached files and files already trashed, and a trashed file stops counting as a bot output for every tool.
- Google client and repository: `GoogleClient.sheet_for_replace`, `GoogleClient.trash_file`, `GoogleRepository.output_any` and `GoogleRepository.mark_output_trashed`. No migration (`google_outputs.trashed_at` already exists).

### Fixed
- Google: `google_create_rich_doc` now emits `updateTextStyle.fields` in a fixed order (it varied between processes).

### Security
- Permission change in `chatcore_google/gates.py`: the four new tools use the create gate. The handlers then apply the create tier to the requester's own bot-made files and the writer tier to other members' bot-made files and to shared files, re-checking the tier, settings revision and output binding immediately before the first write. Shared files: tab adds and block appends need a writer and always confirm; replace and trash are refused. Previews-off runs immediately only for bot-made files, never for trash.

## [0.23.0] - 2026-11-19

### Added
- Google: `google_create_rich_doc(title, blocks, link_access)` creates a formatted native Doc from blocks: `title`, `heading` (levels 1–3), `paragraph` (plain text or spans marked bold, italic, underline, monospace `code` or an http(s) `link`), `bullets`, `numbered`, `table` (header plus up to 50 rows, 8 columns) and `divider`. Limits: 200 blocks, 10 tables, `GOOGLE_MAX_CHARS` of text, `GOOGLE_MAX_CELL_CHARS` per cell and `GOOGLE_OUTPUT_MAX_CHARS` for the argument; input is validated before any Google call, and errors name the block, item, row and column.
- Google: rich Docs are built in three batches (text and styles, then tables last-to-first, then cells filled from read-back indices under a revision precondition), then read back and verified against the plan. The title keeps "(incomplete)" until the text is verified; formatting mismatches are reported as warnings; unverified text is never shared. Results use the existing `create_doc` journal kind, so no migration.
- Google: `GoogleClient.rename_file(file_id, name)` (Drive `PATCH`); the HTTP client now allows `PATCH`.

### Security
- Permission change in `chatcore_google/gates.py`: `google_create_rich_doc` uses the create tier, with the existing daily cap and non-writer viewer-link rules.

## [0.22.0] - 2026-11-19

### Added
- Google: `google_create_workbook(title, tabs, link_access)` creates a formatted multi-tab Sheet from typed columns (`text`, `number`, `money` with 0–4 decimals, `percent`, `date`, `datetime`, `bool` checkboxes, `url` links). Each tab gets an optional heading and note, a frozen styled header, a banded filtered table, estimated or given column widths and optional `SUM` totals. Text is always literal; generated `SUM` totals are the only formulas, and links must be http(s). Input is validated before any Google call, and errors name the tab, row and column. It follows the create tier, daily cap, non-writer viewer link and preview switch from 0.21.0. A partial failure leaves "(incomplete)" in the title and is never retried.
- Google: `GOOGLE_OUTPUT_MAX_CHARS` (default 60,000) caps the workbook argument. Existing `GOOGLE_MAX_TABS` (capped at 80 here), `GOOGLE_MAX_ROWS`, `GOOGLE_MAX_COLUMNS`, `GOOGLE_MAX_CELL_CHARS` and `GOOGLE_EXPORT_MAX_CELLS` also apply.
- Google workbook model (`chatcore_google.workbook`): additive `percent`, `bool` and `url` cell kinds and an optional `as` (`money`, `number`, `percent`) on `sum` cells; `write_workbook` takes an optional `on_created` callback. Expense workbook exports render byte-for-byte as before.

### Security
- Permission change in `chatcore_google/gates.py`: `google_create_workbook` uses the create tier, with its existing create quota and non-writer viewer-link rules.

## [0.21.0] - 2026-11-19

### Added
- Google: a create permission tier. `GOOGLE_CREATE_USERS=members` lets any member of an allowed chat with Google on create new Docs and Sheets and append to their own outputs; the default, `writers`, keeps today's admins-and-writers rule. Non-writer creates are capped by `GOOGLE_CREATES_PER_USER_DAY` (default 20 per 24 hours).
- Google: `google_create_sheet` takes `link_access` (`private`, `viewer`, `editor`), with the same verified anyone-with-link sharing as new Docs. Writers still default to private.
- Google: per-chat write previews switch. A manager turns it off with `/google confirm off` or by asking in plain language (`configure_google` gains `confirm_writes`); creates and appends to the requester's own outputs then run without a confirmation step. Edits to human-shared files, expense exports and settings changes always confirm. `/google` shows the switch.
- Google: migration `0006_outputs.sql` adds the `google_outputs` journal, `google_create_reservations` and `google_settings.confirm_writes`. Additive; applied automatically on start.

### Changed
- Google: text written to Sheets (`google_create_sheet`, `google_append`, `google_edit_sheet`, itinerary writes) is stored exactly as given. Text starting with `=`, `+`, `-` or `@` no longer gets a visible leading apostrophe; it is still literal `stringValue` text and is never evaluated as a formula.

### Security
- Permission change in `chatcore_google/permissions.py` and `gates.py`: files created by non-writers always get at least an anyone-with-link viewer link, because they cannot open a private file in the owner's Drive. Tiers, quota and sharing are rechecked at confirmation. Behaviour is unchanged unless an app sets `GOOGLE_CREATE_USERS=members`.

## [0.20.1] - 2026-11-19

### Fixed

- Telegram startup failures are now diagnosable: when `initialize`, `get_me`, `start` or
  `start_polling` fails, the adapter logs one WARNING naming the step and the Telegram error
  class (for example `step=start_polling error=Conflict`). The raised `PlatformError` carries
  that class name. Message text, the bot token and URLs are never logged.

## [0.20.0] - 2026-11-18

### Fixed

- Private DM expense trips now resolve the requester as their sole ledger member, so default
  splits, payer names, member updates and balance summaries work without changing group ledgers.
- Strip doubled-bar DSML and special-token markup from model text so malformed tool calls do not
  leak into chat replies.

### Added

- **Loop guard for tool calls.** New `AgentSettings` fields, per turn:
  `max_identical_calls` (default 2) refuses a further call with the same tool and arguments and
  makes the next request a final answer without tools; `max_consecutive_tool_errors` (default 4)
  does the same after that many tool errors in a row; `turn_input_token_limit` (default off)
  does the same once the tool loop's input tokens reach the limit. One INFO log line names the
  reason and tool, never the arguments.
- Owner-only `/admin dmgrant`, `/admin dmrevoke` and `/admin dmgrants`, plus a confirmed
  natural-language batch tool, allow selected people to use the bot in private DMs without
  granting group access or an admin role. Grants can expire after 1 minute to 365 days or last
  until revoked; grantees use the shared daily budget. The optional `dm_request_notice` setting
  is off by default and offers denied users their ID without model or plugin processing. With no
  grants and the notice disabled, access behavior is unchanged.

### Security

- `can_dm` now allows explicitly owner-granted identities. The administration gates enforce
  owner-DM access to the new `manage_dm_access` write tool; global blocks and pauses still deny.

### Changed

- **Default per-turn tool-step cap 8 → 20.** `AgentSettings.tool_steps`,
  `SkillSettings.tool_steps`, `BotApp(agent_tool_steps=...)` and `SkillSet.build(step_cap=...)`
  now default to 20, so multi-step turns (for example reading several trip Sheets and Drive
  files) don't stop at 8. Per-skill `max_steps` is still clamped to the global cap and never
  raises it. Each extra step resends the turn's context, so long turns cost more tokens; the turn
  deadline and daily budget still end them gracefully.
- The `google_workspace` skill cap rises from 6 to 16 steps, so Google-only turns can read
  several files.
- The `turn metrics` log line gains a trailing `repeats_refused=<n>` field, and `final_forced`
  can now be `loop`, `errors` or `tokens`. Existing fields keep their names and order; parsers
  that expect `vision=` to be the last field need updating.
- Apply additive core migration `0013_owner_dm_grants.sql` to store grants and expiry metadata.

**Upgrade (tool-step cap):** apps that pass their own `tool_steps` / `agent_tool_steps` keep their value; pass 8
to keep the old cap. With skills on, pass the same value to `SkillSettings.tool_steps` (or
`SkillsEnvSettings.to_settings(tool_steps=...)`) as to `AgentSettings.tool_steps`, as before.

## [0.19.0] - 2026-11-16

### Added

- `ExpensesPlugin(dm_ledger="private")` keeps DM trips and expenses in the DM ledger. Apps can
  supply current member groups and group titles to let users explicitly choose a group ledger or
  resolve a unique active or planned group trip by name. Private trips are limited to the requester.
- The Telegram adapter and `FakePlatform` provide `chat_title(chat)`; apps can pass it to the
  expenses plugin as `group_title` for private DM group selection.

### Changed

- The expenses gate allows DMs in private-ledger mode. In group-ledger mode, DM behavior and tool
  specifications remain unchanged.

## [0.18.1] - 2026-11-16

### Fixed

- Cross-chat confirmation requests no longer reply to a message from another chat, avoiding
  platform delivery failures. A write requested in a DM for a group, such as starting a group
  trip, previously failed with "Could not request confirmation" instead of posting in the group.

## [0.18.0] - 2026-11-15

### Added

- **Formatted expense workbook export.** `expenses_export_to_sheet` can now create a readable,
  multi-tab Google Sheet built in code from one ledger snapshot: **Summary** (per person paid
  upfront, share, repayments sent/received, rounding adjustment, net balance with "Owed to you" /
  "You owe", plus original-currency totals), **Transactions** (one row per current expense with
  per-participant share columns), one tab per participant, **Repayments** (suggested transfers kept
  apart from recorded repayments) and **Raw ledger** (every expense, share and repayment with
  stable IDs, user keys, minor units and stored FX rates). Numbers and dates are typed cells
  formatted to each currency's precision; headers are frozen, filtered and banded; totals are
  `SUM` formulas; each tab states it is a snapshot that does not update. Convert and per-currency
  trips and the general ledger are supported; expenses without an FX rate are flagged and excluded
  from settlement-currency figures with an explicit note, never silently.
- `ExpensesPlugin.sheet_export_workbook(ctx, trip=None, general=False)` returns the neutral
  `schema: 1` workbook model (documented in `chatcore_expenses/workbook.py`) with a preview and
  snapshot time. It never writes to the ledger.
- `GooglePlugin(expenses_workbook_provider=...)` enables the workbook export. Apps opt in by passing
  `expenses_plugin.sheet_export_workbook`; without it the CSV-to-sheet export is unchanged.
- `GOOGLE_EXPORT_MAX_CELLS` (default 200 000, 1 000–2 000 000) bounds one workbook. Larger exports
  are refused with a clear message instead of being truncated; the workbook path does not use the
  generic 300-row `GOOGLE_MAX_ROWS` limit that made larger CSV-to-sheet exports fail.
- `LedgerRepo.export_snapshot(chat, trip_id=None, general_only=False)` reads the trip, current
  expenses and settlements together; Postgres uses one `REPEATABLE READ, READ ONLY` transaction.
  Custom `LedgerRepo` implementations must add it.

### Changed

- **Behaviour change (workbook export only):** the confirmation preview shows counts, tabs and
  net balances instead of every CSV row, and the ledger is read again when the requester confirms,
  so changes made between preview and confirmation are included. The reply reports the counts and
  snapshot time actually written.
- The CSV export (`/export`, `export_expenses`) and `sheet_export_data` now read through
  `export_snapshot`, so one export cannot mix rows from before and after a concurrent write. Output
  is unchanged.
- Workbook writes create the spreadsheet with an "(incomplete)" title, fill it in size-bounded
  batches and rename it last. If a step fails, the reply links the file, says it is incomplete and
  that nothing was retried. The existing confirmation reservation still allows at most one file per
  confirmation. Sharing is unchanged (private to the Google owner).
- Workbook text cells are literal `stringValue`s without the apostrophe prefix used for generic
  sheet writes, which Sheets would otherwise display; the renderer cannot express any formula other
  than its own `SUM` totals. Generic `google_create_sheet`/`google_append` behaviour is unchanged.

### Upgrade notes

- No migration and no new dependency. Pending CSV-style export confirmations created before the
  upgrade still commit through the old path.
- To adopt the workbook, pass `expenses_workbook_provider=expenses_plugin.sheet_export_workbook`
  to `GooglePlugin`, and refresh any app skill text or prompt snapshots that describe the export.

## [0.17.1] - 2026-11-14

### Fixed

- Photo edit requests no longer depend on wording. With `IMAGE_EDIT_ENABLED` on, any turn that
  has a photo the requester may edit (sent with the message, or directly replied to) makes the
  image skill active. v0.17.0 required a listed edit verb, style word or "please", capped the
  text at 160 characters and rejected messages containing words such as "when", so requests like
  "use this face" or "generate it now" with a photo were not offered `generate_image`.

### Changed

- **Behaviour change:** on such photo turns `generate_image` is now offered even when the message
  is a question, a translation request, thanks or a photo with no text. Offering is not
  executing: the skill instructions and per-turn note tell the model to answer normally unless
  the current message asks for an image, to ask for a photo instead of substituting a text-only
  picture, and not to invent format, size or capability errors. Actual tool errors remain
  authoritative. When declining for content, it should give that reason rather than claim the
  tool is missing. This is guidance to the model, not a guarantee; quotas, the
  one-image-per-turn limit and spend caps are unchanged and remain the backstop.
- Each eligible photo turn now carries the image skill instructions and uses one of the
  `SKILLS_MAX_ACTIVE` slots (default 3) ahead of router hits; a third routed skill on that turn
  stays reachable through `use_skill`.
- The edit skill summary now reads "Create a picture from a description, or edit a photo
  attached or directly replied to". Edit instructions total 715 characters with the generation
  text (v0.17.0 was 766), so apps that append
  `skill_instruction_additions` for `image_generation` keep their headroom under the
  800-character cap; apps that snapshot the resulting prompt should refresh it.
- Unchanged: who may generate or edit, which photos count as references, topic and reset
  scoping, no-photo keyword/router/`use_skill` routing, the requester's own "try again" reply
  path, editing-off behaviour, and the skills-off request. No migration, setting or dependency.

## [0.17.0] - 2026-11-14

### Fixed

- `use_skill` now keeps every loadable skill selectable. Previously the 1,000-character catalog
  dropped late skills from both the description and the argument enum (image generation was
  unreachable with 21 eligible skills). Summaries are shortened evenly, then omitted, before a
  name is ever dropped from the description; the enum always lists all loadable skills.
- Short image follow-ups reach the image skill when their context is validated: a usable photo
  sent or directly replied to ("iron man pls"), a directly replied-to generated photo, or the
  requester's own replied-to image request ("try again", "can u do so"). The same phrases without
  that context activate nothing, and they are not router keywords. Activation only offers
  `generate_image`; gates, handler checks, quotas and the explicit direct-reply photo policy are
  unchanged.
- `read_explainer` puts live availability ahead of the documentation text, labels it as the
  current status rather than a setup default, and, with skills on, says whether a tool is offered
  this step or which skill to load. Skills-on prompts tell the model that a tool missing from the
  current offer proves neither enabled nor disabled (a listed skill may be off or not allowed,
  and `use_skill` says so), to state off, not-allowed or unconfigured only from this turn's
  runtime availability, and quota or provider failure only from that operation's own error
  result, not from setup documentation, fetched text or earlier messages. This is guidance; it
  does not guarantee model wording.
- A skill loaded with `use_skill` now receives its `Skill.context` text in the load result,
  under the same 400-character and error handling as a skill active from the start of the turn.

### Changed

- The image skill summary covers photo editing when `IMAGE_EDIT_ENABLED` is on, and an active
  image skill is told which photo reference numbers are usable this turn (or that none is).
- Core resolves the replied-to message and photo references once, before skill pins, and reuses
  the result for the prompt and tool handlers. New public names: `chatcore.tools.registry.
  RoutingContext`, `TurnState.routing`, `TurnState.offered_tools`,
  `SkillSet.skills_for_tool()`, `chatcore.skills.MAX_CATALOG_SKILLS`,
  `chatcore.skills.keyword_matches()` and `chatcore.skills.render_skill_context()`.
- **Upgrade note:** an app whose catalog (declared plus generated skills) exceeds 64 skills now
  fails at start-up instead of silently hiding late skills. `/explain <topic>` output shows the
  availability block before the section text. No setting, migration or dependency changes.

## [0.16.0] - 2026-11-14

### Changed

- Any authorized group member may edit a photo they explicitly reply to in that same chat/topic,
  including another member's upload or a stored bot-generated photo. Core supplies exact-reply
  provenance to the image handler; indirect text replies and history do not grant this authority.
  Editing-on instructions state the shared-photo rule. Existing opt-in settings, quotas, privacy
  cleanup and current-upload/DM behavior remain unchanged. No migration or dependency is added.



## [0.15.2] - 2026-11-14

### Fixed

- Keep inviter tool metadata within the application description budget.

## [0.15.1] - 2026-11-14

### Fixed

- Preserve owner-DM context while filtering skill tools, including natural-language inviter batches.
- Exercise explicitly enabled skills routing in inviter regression tests.

## [0.15.0] - 2026-11-13

### Added

- Natural-language, owner-only DM management of trusted inviters. Request several people by
  exact known name or @username and confirm one preview; up to 20 trust/untrust changes commit
  atomically with per-person audit entries. Unknown/ambiguous people require clarification.
  This grants no other role or content access; existing commands and group-denial precedence
  remain unchanged. No new migration or dependency is required.
- Optional `Tool.context_allowed` predicate and context-aware registry offering/calling keep
  narrowly restricted tools out of unauthorized requests in both legacy and skills routing.
  Existing tools without a predicate behave as before; guarded tools require a ToolContext.

## [0.14.0] - 2026-11-13

### Fixed

- Replies to generated photos can use that exact version for further edits on receipt-capable
  platforms (direct Telegram). Platform file references and requester attribution survive restarts;
  group ownership checks and privacy erasure apply. Apply the additive core migration
  `0012_output_photo_attribution.sql`. Existing photo delivery APIs remain compatible; older
  untracked outputs and bridge document delivery require uploading the image again.


## [0.13.0] - 2026-11-13

### Added

- Owner-confirmed trusted inviters can admit new Telegram groups without per-group approval
  through `/admin trust` and `/admin untrust`; `/admin trusted` inspects grants. Owners are
  implicitly trusted. Admission is persistent and audited, rechecks active restrictions, and
  grants no other role or DM content access. Untrust preserves existing enabled groups.
- Owner group blocks via `/admin blockgroup` and `/admin unblockgroup`. Blocks and existing
  disabled overrides win over invitations and bootstrap enables. Unblocking keeps a group
  disabled until explicitly enabled. `/admin groups` shows owner-visible admission provenance.
- Additive core migration `0011_trusted_group_invites.sql` stores grants, blocks, admission
  provenance and join replay claims. Apply migrations before serving events. Existing group
  state is preserved; owners can now admit unknown groups by inviting the bot. Direct Telegram
  transport supports free onboarding; the protected bridge retains its independent fixed
  transport allowlist. Neither model tools nor broker permissions are expanded.

## [0.12.1] - 2026-11-13

### Fixed

- Photo edits: with `IMAGE_EDIT_ENABLED` on, models called `generate_image` without `reference`
  and generated an unrelated picture, because the tool text described text-only generation. The
  editing-on tool description, the `reference` description (photo numbering) and the edit skill
  instructions now tell the model to pass the photo. Text with editing off is unchanged. No
  configuration change; `evals/image_reference/run_eval.py` measures the live rate.

## [0.12.0] - 2026-11-12

### Added

- Image references enable photo edits through `generate_image(reference=...)` when
  `IMAGE_EDIT_ENABLED` is true (default off). `IMAGE_EDIT_PRIVACY_NOTE` is exported for app privacy
  notices.

### Changed

- Core `TurnState` records the sender key for each current or replied-to image attachment.

## [0.11.0] - 2026-11-12

### Added

- Optional `chatcore-cards` plugin (disabled by default; configure `CARDS_*` settings) sends
  validated summary cards through the local renderer. Expense balance and trip summary card tools
  are available only when an app supplies a card renderer client.
- Core `chatcore.cards` validates and renders structured cards through the local renderer's `/card`
  endpoint, with `CARD_*` page, byte and timeout settings. `PhotoAlbumPlatform` adds Telegram
  `send_photos`. `Skill.max_output_tokens` and `AgentSettings.max_tokens_ceiling` allow a skill to
  raise per-step output limits within the configured ceiling.

### Changed

- Telegram renders blockquotes as native entities and aligns narrow Markdown tables. Direct photo
  uploads now require readable dimensions within Telegram's size and aspect-ratio limits.

## [0.10.0] - 2026-11-12

### Changed

- Group prompts attach the current speaker to the message being answered, identify whose bot
  reply is quoted, and mark when someone joins another member's conversation. Conversation
  summaries now use third-person internal notes, and nickname memories include the subject's
  user key. Historical records render Unicode directly while escaping invisible controls.
  Downstream request snapshots must be refreshed.

## [0.9.0] - 2026-11-11

### Added

- New optional `chatcore-image` plugin (`ImagePlugin`, `ImageSettings`), disabled by default.
  Configure `IMAGE_ENABLED`, `IMAGE_OPENAI_API_KEY`, `IMAGE_OPENAI_BASE_URL`, `IMAGE_MODEL`,
  `IMAGE_QUALITY`, `IMAGE_MODERATION`, `IMAGE_MAX_PROMPT_CHARS`, `IMAGE_MAX_PER_USER_DAY` and
  `IMAGE_MAX_PER_DAY` to enable it. Core adds the `PhotoPlatform` capability and Telegram adds
  inline `send_photo`; bridge mode sends generated images as documents.

## [0.8.2] - 2026-11-11

### Added

- Voice narration supports **Cantonese**. Add `Cantonese=<voice_id>` to `VOICE_TTS_VOICES` to
  offer it. Cantonese is always synthesised with `eleven_v4` and language code `yue` (the
  configurable v2 models have no Cantonese); other languages keep `VOICE_TTS_MODEL`.
  `eleven_v4` joins the model allowlist at 1 credit per character.
- The `read_aloud` skill routes Cantonese requests (`讀出嚟`, `念出嚟`, `唸出嚟`) and its
  instructions ask for colloquial Cantonese in traditional characters. Apps that test their
  resulting skill prompt should refresh that expectation.

## [0.8.1] - 2026-11-11

### Fixed

- Telegram voice delivery no longer rejects voice notes that aren't named
  `pronunciation.mp3`. `TelegramPlatform.send_voice` now accepts any plain lowercase `.mp3`
  name (letters, digits, `_` and `-`, at most 68 characters), so `narrate_text` voice notes
  (`narration.mp3`) are delivered instead of failing after synthesis. Path-like or
  non-MP3 names are still refused before any upload.
- The Telegram voice size cap rises from 2 MiB to 8 MiB to match the voice plugin's audio
  cap, so long narrations within `VOICE_TTS_MAX_CHARS_PER_REQUEST` are not rejected after
  being billed. Tutor audio (2 MiB cap) is unaffected.

## [0.8.0] - 2026-11-11

### Added

- New read-only expenses tool **`member_expenses`** in the `expenses` skill. For one member
  of a trip or the general ledger it lists every expense they paid or share, with their
  share (converted in convert trips), their settlements, and paid/share/net totals. The net
  is the same figure `get_balances` reports. It uses the same chat resolution and gate as
  `list_expenses`.

### Changed

- `list_expenses` rows now end with who shares each expense, for example
  `(paid by Alice; split: Alice, Bob)`, or per-person amounts for uneven splits. The `#id`
  prefix is unchanged.
- Expense and trip outputs (trip `Members:` lines, `list_expenses`, add/update echoes) add
  `(@username)` to members whose display names share a 3+ character prefix, so similar names
  read as different people. Other names are unchanged.
- The `expenses` skill instructions are reworded to fit three new rules: similar names are
  different people, who shares an expense comes from `list_expenses`, and one person's
  balance is explained with `member_expenses`. Apps that test their resulting skill prompt
  should refresh those expectations.
- Core's system prompt gains one fixed sentence: the speaker of the latest user message is
  who "you" means in the reply. Apps with agent request snapshots will see that sentence added.

## [0.7.0] - 2026-11-09

### Added

- A maintainer-facing pre-commit check catches real-looking Telegram identifiers and optional
  personal denylist terms in staged additions and commit messages without printing matched text.
  Re-run `uv run pre-commit install` to install the new `commit-msg` hook; keep personal terms in
  `~/.config/clawdot/private-denylist.txt` (or `$CLAWDOT_PRIVATE_DENYLIST`), outside the repository.
- New optional **`chatcore-voice`** plugin (`VoicePlugin`, `VoiceSettings`). It reads a passage
  the bot wrote aloud as one voice message, such as a narrated news summary, through the
  `narrate_text` tool and a `read_aloud` skill. It doesn't depend on tutor mode. It is disabled
  by default; enable it with `VOICE_TTS_ENABLED=true`, a dedicated `VOICE_ELEVENLABS_API_KEY`
  and `VOICE_TTS_VOICES` (`English=<voice id>,…`).
- Before each narration the plugin checks the ElevenLabs subscription usage
  (`GET /v1/user/subscription`). It refuses when the account is inactive, when the remaining
  allowance would drop below `VOICE_TTS_PROVIDER_RESERVE_CHARS`, or when overage billing is
  possible and `VOICE_TTS_ALLOW_OVERAGE` is false.
  - `VOICE_TTS_USAGE_CHECK=required` (the default) stops narration whenever usage can't be
    read, so the key needs user-read permission.
  - Local caps: `VOICE_TTS_MAX_CHARS_PER_REQUEST` (3,000), `VOICE_TTS_MAX_CHARS_PER_USER_HOUR`
    (10,000) and `VOICE_TTS_MAX_CHARS_PER_DAY` (50,000).
  - Admins can run `/voice usage` to see local and provider usage.
- `chatcore.tts`: a shared ElevenLabs speech request, MP3 validation and subscription-usage reader.
### Changed

- The tutor's pronunciation speech now goes through `chatcore.tts`. Behaviour, limits, request
  shape and log messages are unchanged.
## [0.6.2] - 2026-11-09

### Changed

- Expense echoes now name the people sharing a split and describe participant or amount changes.
  Expense and trip tools also tell the model to pass member names as written.

## [0.6.1] - 2026-11-09

### Fixed

- Telegram attachment downloads now use a configurable 30-second total timeout per download
  invocation, including retries, and pass the same timeout to both Bot API download stages.
  Set `TELEGRAM_DOWNLOAD_TIMEOUT_S` to a value greater than 0 and at most 120 seconds to adjust it.

## [0.6.0] - 2026-11-09

### Changed

- Memory facts now show who they are about and when they were saved, in the agent's context, `recall`
  and `/memory`. The new `MEMORY_CONTEXT_MAX_CHARS` setting (default 5000) bounds the injected section.
- **Behaviour change:** similar wording no longer overwrites a saved memory. Automatic extraction
  never changes an existing fact. An explicit save beside a similar fact inserts a new one and names
  the similar fact, and `remember` takes an optional `replaces` memory ID for atomic corrections.
- Automatic extraction skips bot-generated prompts, treats message bodies as untrusted data, and
  drops third-party claims that it can't link to a verified mention.
- Migration `0002_memory_control.sql` adds the `memory_control` table. No existing rows change.
- **Behaviour change:** `/forgetme` and `/purgechat` now run through a durable journal. A failed step
  is retried automatically with backoff (5 minutes up to 1 hour), including after a restart, and the
  reply says when deletion is incomplete. Core messages are now deleted only after plugins that read
  them to find purge targets have succeeded; other plugin failures no longer hold them back.
- **Behaviour change:** `/forgetme` deletes memories the person is the subject of, contributed context
  to, or is the only stated support for. A fact another person independently stated stays, without
  this person's links. Surviving facts that contain their name as a whole word are listed for manual
  `/forget`, and are not deleted by name match.
- Memory writes are fenced per chat. A save that started before `/forget`, `/forgetme` or `/purgechat`
  is rejected at commit and must be requested again. While an erasure runs, saving is paused and
  extraction is skipped. A pending save created before this release must be requested again.
  Erasures in one chat run in request order; a new request waits behind any older active or queued one.
- Memory search deletions are now durable: a failed Elasticsearch delete stays queued and is retried,
  and the reply reports pending cleanup. This includes a document indexed after its fact was erased.

### Upgrade notes

- Migrations `0010_privacy_erasures.sql` (core) and `0003_memory_sources.sql` (memory) are additive.
  They add `privacy_erasures`, `memory_sources`, `memory_index_work` and `memories.provenance`.
  Existing facts are marked `legacy_unknown`. Source author keys and message IDs stay after a message
  body expires, so erasure still finds them; operational journal rows hold no message text.
- Custom `SearchIndex` implementations must accept `delete(..., refresh_first=False)` and a `terms`
  query on `memory_id`. Custom `CoreRepo` implementations must add `create_erasure`, `list_erasures`,
  `update_erasure`, `delete_erasure` and `promote_erasure`.
- Plugins whose purge reads the message log to find targets must set `purge_reads_messages = True`.

### Added

- New memory facts record bounded links to the human messages behind them (up to 32 per fact), taken
  only from trusted turn data, and never from model arguments.
- Admin-only `/erasures` lists outstanding erasures. `/erasures retry <id>` forces a retry and
  `/erasures release <id>` unblocks memory writes once the memory purge step has succeeded.
- `BasePlugin` gains optional `begin_erasure`, `finish_erasure`, `release_erasure`, `erasure_notes`
  and `pending_cleanup` hooks, plus `purge_reads_messages` and `erasure_blocks_writes` attributes.

- Memory extraction now records daily counters for attempts, skips, failures and index-write
  failures, with no message content. Admins can read them with `/memorystats`, which also lists the
  current chat's automatic memories whose wording was later overwritten. The audit changes nothing.

## [0.5.6] - 2026-11-07

### Changed

- Telegram voice-delivery failures now log a bounded, allowlisted reason category, so live tutor
  TTS failures can be traced without logging Bot API descriptions or caption contents.

## [0.5.5] - 2026-11-07

### Fixed

- Google Doc edit verification resolves provable inherited text styles, avoiding false
  formatting failures when Google normalizes matching explicit styles. Exact saved text
  with unverified formatting is reported separately, without replaying the edit; sharing
  and current-itinerary promotion still require complete verification.

## [0.5.4] - 2026-11-06

### Fixed

- Tutor pronunciation routing recognizes the colloquial request “sound please” even when the
  previous message was not routed to the tutor skill.

## [0.5.3] - 2026-11-06

### Fixed

- Tutor pronunciation routing recognizes common voice, audio and sound-clip requests in English,
  Cantonese, Mandarin Chinese and Japanese, even when embedding scores are below the route threshold.

## [0.5.2] - 2026-11-05

### Added

- `trip_edit_doc` resolves a named trip's saved primary Doc, edits native Docs in place, and freezes
  current-itinerary advancement for verified conversion/fallback copies or explicitly selected copies.
  Generic edits block implicit writes to saved historical trip references. Confirmed Doc attachments
  can cite a retained human source message.

## [0.5.1] - 2026-11-05

### Fixed

- Tutor pronunciation now selects `eleven_v4` for Cantonese, whose `yue` language code is not
  supported by v3; Mandarin Chinese (`zh`) and Japanese (`ja`) continue to use `eleven_v3`.

## [0.5.0] - 2026-11-04

### Added

- Journaled native Google Doc outputs can be reused in their exact originating chat/topic after
  current owner and permission checks; legacy, purged, ambiguous and mismatched outputs do not
  confer authority. Bounded read-back verification gates both viewer and editor sharing.
- Preview-frozen private/viewer/editor access choices for new Docs, with framework default private
  and compatibility for the prior viewer boolean. Additive migration `0005_output_authority.sql`
  stores the owner/chat/topic binding, including private outputs.

### Fixed

- Post-edit verification retries only bounded reads, keeps exact text and target-style checks,
  and reports the failed stage without replaying mutations or claiming an unverified edit saved.
- Native Doc edits accept a retained human source-message reference, while recorded output
  authority survives confirmation cleanup and stays scoped to the original owner/chat/topic.

## [0.4.0] - 2026-11-04

### Added

- Optional, preview-frozen link-viewer access for newly created or copied native Google Docs.
  Sharing is limited to anyone/reader with search discovery disabled, occurs after content read-back,
  and is journaled with known partial or uncertain outcomes. The framework default remains private.
- Additive Google migration `0004_create_doc_results.sql` extends the existing result journal
  for newly created Docs while keeping source IDs required for all existing edit kinds.

## [0.3.0] - 2026-11-04

### Added

- Optional tutor pronunciation clips for direct Telegram: explicit Cantonese, Mandarin Chinese or
  Japanese MP3 synthesis, process-local usage limits, optional FFmpeg slowdown and voice-message
  delivery. TTS stays disabled by default. Activation requires live provider/account and linguistic
  qualification, a restricted key and downstream FFmpeg installation for slow speech. No migration
  or Python dependency was added.

## [0.2.0] - 2026-11-04

### Added

- Apache License 2.0 (`LICENSE`), with `license = "Apache-2.0"` declared in every package.
- `/explain [topic] [section]` and read-only `read_explainer` retrieve maintained, packaged
  architecture/plugin documentation with fresh scoped tool availability and optional exact
  source links. Each built-in plugin owns its `EXPLAIN.md`; third-party plugins can opt in
  through `BasePlugin.explainer_package`. The same sources generate wiki pages, checked for drift.
  Retrieved documentation is untrusted evidence, so a subsequent write in the same turn can
  require confirmation. No new dependency, service or migration is required.

### Changed

- Links to the private history and deployments repositories are now named, not linked,
  so public readers no longer reach 404 pages.

## [0.1.3] - 2026-11-03

### Fixed

- OpenAI-compatible native tool calls with `finish_reason=stop` now reach the normal tool flow.
  A bounded regeneration can recover a truncated native call without executing its incomplete
  payload. Source-derived Google Doc revisions use original-package import instead of rebuilding
  from plain text; broader rewrites must be explained.

## [0.1.2] - 2026-11-03

### Added

- Confirmed bounded text edits in native Google Docs and literal range edits in Sheets,
  with frozen destinations, content preconditions and read-back verification. Docs use
  revision-checked UTF-16 body ranges; Sheets previews disclose the collaborator race.
- Qualified native copy fallback and DOCX edit copies imported from the original package
  into a new Google Doc. `GOOGLE_COPY_QUALIFIED=false` keeps copying/conversion disabled
  until separately authorized owner-grant checks pass; originals use existing API scopes.
- Additive Google migration `0003_edit_results.sql` journals destination IDs and partial or
  uncertain outcomes. Unresolved reservations survive normal cleanup for at least
  `GOOGLE_EDIT_UNRESOLVED_RETENTION_DAYS` (default 90); privacy deletion still removes them.
- Optional Google Docs browser trial broker and dedicated editor-account worker for exact
  replacement and bold operations on new native copies. The worker is isolated behind the
  guarded proxy; the broker shares only the confirmed copy and verifies the saved result through
  the Google API. `GOOGLE_BROWSER_ENABLED=false` and copy qualification remain disabled by
  default. The trial remains unqualified and undeployed; no live Google edits
  have been run.
- Shared egress proxy primitives now have a renderer-independent core location, preserving the
  public renderer's compatibility surface. The proxy extraction is under [PR #6](https://github.com/keenlok/clawdot-platform/pull/6).

### Changed

- Google browser trial instructions state that API editing is the default, browser editing
  requires an explicit request and confirmation, and an API failure never triggers browser fallback.
- Consolidated plans in `docs/plans/` and handovers in `docs/handovers/`, with updated
  references and repository-wide local link checks.
- Downstream applications adopting 0.1.2 must update their exact platform source pin, lock,
  configuration and migration manifest together; the normal migration path applies Google
  migration `0003`. Keep `GOOGLE_COPY_QUALIFIED=false` and `GOOGLE_BROWSER_ENABLED=false` until
  the separate owner-grant and browser qualification checks pass. This release does not enable
  either feature.

## [0.1.1] - 2026-11-03

### Added

- Reusable core, console/Telegram adapters, capability plugins and standalone browser
  renderer; release-control code is included but inactive.
- Working generic scaffold with CI tests, installed-wheel checks and a pinned container build.
- CI-gated immutable Git release tags for explicitly pinned downstream applications.

[Unreleased]: https://github.com/keenlok/clawdot-platform/compare/v0.25.0...HEAD
[0.25.0]: https://github.com/keenlok/clawdot-platform/compare/v0.24.2...v0.25.0
[0.24.2]: https://github.com/keenlok/clawdot-platform/compare/v0.24.1...v0.24.2
[0.24.1]: https://github.com/keenlok/clawdot-platform/compare/v0.24.0...v0.24.1
[0.24.0]: https://github.com/keenlok/clawdot-platform/compare/v0.23.0...v0.24.0
[0.23.0]: https://github.com/keenlok/clawdot-platform/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/keenlok/clawdot-platform/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/keenlok/clawdot-platform/compare/v0.20.1...v0.21.0
[0.20.1]: https://github.com/keenlok/clawdot-platform/compare/v0.20.0...v0.20.1
[0.20.0]: https://github.com/keenlok/clawdot-platform/compare/v0.19.0...v0.20.0
[0.19.0]: https://github.com/keenlok/clawdot-platform/compare/v0.18.1...v0.19.0
[0.18.1]: https://github.com/keenlok/clawdot-platform/compare/v0.18.0...v0.18.1
[0.18.0]: https://github.com/keenlok/clawdot-platform/compare/v0.17.1...v0.18.0
[0.17.1]: https://github.com/keenlok/clawdot-platform/compare/v0.17.0...v0.17.1
[0.17.0]: https://github.com/keenlok/clawdot-platform/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/keenlok/clawdot-platform/compare/v0.15.2...v0.16.0
[0.15.2]: https://github.com/keenlok/clawdot-platform/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/keenlok/clawdot-platform/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/keenlok/clawdot-platform/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/keenlok/clawdot-platform/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/keenlok/clawdot-platform/compare/v0.12.1...v0.13.0
[0.12.1]: https://github.com/keenlok/clawdot-platform/compare/v0.12.0...v0.12.1
[0.12.0]: https://github.com/keenlok/clawdot-platform/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/keenlok/clawdot-platform/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/keenlok/clawdot-platform/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/keenlok/clawdot-platform/compare/v0.8.2...v0.9.0
[0.8.2]: https://github.com/keenlok/clawdot-platform/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/keenlok/clawdot-platform/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/keenlok/clawdot-platform/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/keenlok/clawdot-platform/compare/v0.6.2...v0.7.0
[0.6.2]: https://github.com/keenlok/clawdot-platform/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/keenlok/clawdot-platform/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/keenlok/clawdot-platform/compare/v0.5.6...v0.6.0
[0.5.6]: https://github.com/keenlok/clawdot-platform/compare/v0.5.5...v0.5.6
[0.5.5]: https://github.com/keenlok/clawdot-platform/compare/v0.5.4...v0.5.5
[0.5.4]: https://github.com/keenlok/clawdot-platform/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/keenlok/clawdot-platform/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/keenlok/clawdot-platform/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/keenlok/clawdot-platform/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/keenlok/clawdot-platform/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/keenlok/clawdot-platform/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/keenlok/clawdot-platform/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/keenlok/clawdot-platform/compare/v0.1.3...v0.2.0
[0.1.3]: https://github.com/keenlok/clawdot-platform/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/keenlok/clawdot-platform/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/keenlok/clawdot-platform/tree/v0.1.1
