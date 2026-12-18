<!-- markdownlint-disable-file MD004 MD024 MD033 MD034 MD036 -->
# CHANGE LOG

<p align="center">
  <a href="CHANGELOG.md">中文</a> |
  <a href="CHANGELOG_EN.md">English</a>
</p>

## v1.13.0(main)

- feat: |auth| A valid admin password now also passes the site-password check: when `x-admin-auth` is valid, the `x-custom-auth` check is skipped, so admin APIs can be called with a single header (for vault/script single-header mail reads)

- feat: |Statistics| Optionally connect a read-only Cloudflare Analytics token from the admin page to see actual account D1 usage separately from protection budgets

- fix: |Cleanup budget| Conservatively include candidate probes, deletion subqueries and primary-key lookups in read reservations
- fix: |Mailbox polling| Use absolute retry deadlines for backoff and Retry-After so time spent in hidden tabs counts toward the wait
- fix: |Manual cleanup| Return deleted counts and completion state on success and partial failure, with remaining-work feedback in the web UI
- fix: |Scheduled cleanup| Record each completed batch attempt after isolated rule failures so successful rules are not rerun before the configured interval
- fix: |Mail cleanup| Skip deletion-budget reservations for empty expiration queues and size small batches to their candidate count
- fix: |Notifications and login| Send singleton Telegram attachments as documents and time out native uploads; back off mailbox polling with jitter, Retry-After and auth pauses without repeated error toasts; sequence site/admin unlock prompts and avoid background auth errors during normal login
- fix: |Reliability| Skip scheduled cleanup when configuration reads or parsing fail, isolate cleanup tasks and record only successful completion; purge raw mail in budgeted resumable batches and update extraction metadata only on the inserted mail
- fix: |Telegram| Detach framing restrictions only for Mini App mail routes and locale aliases, restoring Telegram Web embedding while retaining same-origin protection elsewhere

- fix: |Security| Split optional authentication limits into login (20/minute) and password-header (600/minute) bindings keyed by IP and scope, keeping normal API polling out of login allowances

- fix: |Security| Fail closed on missing Telegram webhook secrets, share admin mail-read policy and exclude disabled bots; add optional native authentication limits, constant-time secret comparisons, uniform login errors and generic 500 responses, reject placeholder JWT keys; require an explicit Pages backend, restrict framing and require HTTPS for Bark saves while preserving existing mailboxes, JWTs and notification settings

- refactor: |Cleanup| Remove unreferenced frontend locale utilities, internal exports and icon devDependencies; narrow Worker helper/type exports and normalize admin-send naming, retaining Pages middleware and caller-specific address creation policies
- fix: |Date locale| Read date formatting locales from the locale registry, fix pt-BR falling back to Chinese, and test every locale plus empty/invalid values without changing other locale formats

- fix: |Tests| Restore Docker E2E entrypoint permissions, align browser selectors and historical-mail fixtures, move sender matching coverage to Worker units, and remove obsolete automatic-forwarding tests
- fix: |Backend| Import the boolean helper used by admin address-password resets and cover successful, disabled, empty and failed writes
- feat: |CI| Check Worker lint/tests/build, frontend tests/build and bridge tests on PRs and main pushes with Node 24, pnpm 10, frozen installs and optional typechecks; document separate Docker E2E and external SMTP tests

- fix: |Backend| Fix the missing boolean-config helper in admin mailbox password resets; cover enabled/disabled settings, empty passwords and failed writes
- refactor: |Type checking| Pin TypeScript 5.4.5 and add frontend/worker typecheck scripts; type D1 results, environment variables, translations and state, support Worker .ts imports, and skip code extraction when MIME parsing fails
- feat: |Statistics| Retain seven-day counts independently of mail cleanup; atomic triggers keep only local mailbox, UTC date and counts, expose activation/unknown history, and budget counter writes and bounded expiry
- perf: |Statistics| Read compact summaries instead of mail tables, remove full-mail count scans and unused active-mailbox copy, and align totals/rankings to the same seven-day window
- refactor: |Backend| Remove unreferenced retired mail-Webhook models and stale scheduler comments; retain active Telegram commands and KV/D1 data reads
- feat: |statistics| Add seven-day received/sent trends, zero-inclusive mailbox rankings and paged send counts; show two-day D1 guard reservations and today's remaining budget on demand, distinct from actual account usage
- docs: |settings| Explain incoming block scopes, send balances and API access rules with examples, entry/save steps and recovery behavior
- fix: |frontend| Preserve Chinese reader guidance when no message is selected
- fix: |frontend| Clarify cleanup units and save scopes, constrain mobile snapshot-table scrolling, show filter match counts, and use searchable plain-text HTML previews
- feat: |Mail list| Show original sender and recipient addresses in message summaries, copy the original recipient directly, and reveal full addresses on hover
- feat: |Abuse protection| Add editable inbound and snapshot limits, defaulting to ten messages per sender/mailbox in ten minutes; enforce temporary bans in receive-only mode without counter or budget writes on banned retries
- fix: |Telegram| Support the registered default-bot /env callback and align new callback registration with its verification secret; expose webhook status and removal in advanced settings while keeping mail push independent
- docs: |Settings| Explain access controls, mailbox rules, snapshots and push settings in Chinese and English, distinguishing estimated budgets from metered usage

- fix: |frontend| Retire the offline service worker that traps old pages; upgrade controlled tabs and clear only app caches while preserving login/drafts, prevent worker-script caching, and show the build ID

- perf: |frontend| Load inbox code with the workspace instead of waiting for site settings; load the message reader only when opening a message

- fix: |frontend| Use a folder-neutral empty state in the shared mail list so Sent never says the inbox is empty; update all six languages

- fix: |Mail| Keep MIME and Sent plain text separate from HTML so quotes preserve literal angle brackets and line breaks; hide HTML/image controls for text-only mail to prevent blank alternate views

- fix: |Mail| Reuse the private reader in Telegram; repair reply/forward navigation and shared drafts, unnamed sender reply addresses, and settings access before a bot is configured
- refactor: |Cleanup| Move dependency-free verification rules into shared; remove broken auto-login, obsolete appearance state, generic config endpoints and stale tests while retaining historical mail, credential APIs and unfinished KV/D1 migration paths
- test: |Regression| Run code-extraction regressions in the regular Worker suite, restore admin read-status controls, and align test fixtures with the current layout and admin workspace
- test: |Docker| Correct the email mock alias in each fixture configuration and verify containerized Worker dry-run and frontend builds

- feat: |frontend| Replace ten selected non-daily pages with a dark-only mail workspace and mobile layout, always open the mail list, watermark the version and simplify statistics to three totals
- feat: |design| Redraw action icons, buttons, tables and rule forms, share the inbox/sent split reader, collapse notification creation and batch binding forms, lazy-load rich-text editing and remove retired locale resources
- refactor: |mail| Receive and list domain mailboxes without creation, remove unknown-recipient classification, AI and mail Webhook runtime code, and extract verification codes locally while preserving notifications, three blocking levels and sending APIs
- refactor: |operations| Remove database/Worker configuration pages while retaining D1 initialization, migration and quota-protection operations; preserve existing data and settings

- fix: |frontend| Give mobile workspace navigation groups stable unique keys to prevent repeated or reordered headings while scrolling or filtering
- fix: |i18n| Translate workspace groups and original-address labels in German, Spanish, Portuguese and Japanese instead of falling back to Chinese
- perf: |frontend| Load challenge scripts and extra locales on demand, share startup settings requests and fingerprint work, precache only the shell and parse ordinary mail without downloading WASM
- feat: |reader| Open each message as text with codes and original addresses, derive text for HTML-only mail, show images only on click, and group tools by daily mail, mailboxes, rules, notifications and system
- feat: |frontend| Introduce a responsive grouped workspace, consolidate duplicate setup links and remove obsolete appearance options while preserving all admin tools, verification codes and original addresses
- fix: |privacy| Require per-message image consent, reset it when switching messages, sanitize previews and sandbox mail iframes
- perf: |mail| Reuse unchanged parsed messages, preserve selection on refresh, pause polling in hidden tabs, release attachment/download URLs and fix empty counts and duplicate refreshes

- fix: |mail| Normalize internationalized domain blacklist rules and sender domains to Punycode for matching

- fix: |mail| Reject disabled mailboxes on the admin binding send endpoint too

- fix: |mail| Check mailbox blacklist rules before reserving the daily D1 budget so rejected mail does not consume shared budget

- feat: |mail| Add mailbox-specific sender domain blocks (including subdomains) and disabled mailboxes that reject all inbound and outbound mail, preserving the global sender blacklist

- perf: |mail| Parse inbound MIME only when needed, reuse the stored mail ID for notifications, and remove redundant send-limit and admin balance reads
- perf: |mail| Cache D1 blacklist reads during budget prechecks, skipping only unpromoted legacy KV values to avoid duplicate queries
- perf: |mail| Check the sender blacklist before reserving daily D1 usage so rejected mail is not charged; promote legacy KV blacklists only after budget admission
- fix: |Worker| Keep receiving mail before the new D1 tables are created and keep legacy D1-only snapshot bindings and HTML readable after KV import
- perf: |Worker| Move remaining KV data to D1 with a resumable import, add daily budgets that prioritize inbound mail, and use a five-minute cron cadence and minimum cleanup interval
- fix: |statistics| Fix the admin Statistics tab returning 500 (`no such table: users`) and showing all counters as 0: the `users` table no longer exists in the schema or migrations since the multi-user system was removed, but the statistics API still queried it, failing the whole batch; drop the `userCount` query, the "User Count" card and its i18n strings
- perf: |Worker| Move inbound mail, daily IP and webhook rate limits and scheduled-task run state to D1 to reduce free-tier KV usage; transient rate-limit state resets at rollout, while existing snapshots, Telegram data and other KV settings are unchanged
- fix: |deps| Repair the broken `app/worker/pnpm-lock.yaml`: add the missing `@sindresorhus/is@7.2.0` entry and drop orphaned entries so `pnpm install --frozen-lockfile` works again (`package.json` and resolved versions are unchanged)
- feat: |mail| Show the original receiving address in the mail detail view with one-click copy: the original recipient is extracted from the raw mail's To header while parsing, and the detail header gains an "Original To" tag with a copy button (same definition as the backend's forwarded-mail original recipient)
- fix: |deps| Upgrade worker `hono` 4.13.7 → 4.13.18 (patch-level upgrade within the same minor) to fix the 5 hono advisories reported by `pnpm audit` (patched in 4.13.11 / 4.13.16)
- feat: |mail| Mail list items also show the original recipient: each list row gains an "Original To" tag after TO, using the same definition as the detail view
- feat: |snapshot| Out-of-allowlist domains now warn instead of blocking snapshot bindings: the create/batch-replace binding APIs accept an `ignoreDomainWarning` flag (requests without it are still rejected); the single bind, batch bind, replace link and batch replace flows warn first and continue binding after confirmation
- fix: |snapshot| Duration picker ignored for single bindings (always 7 days): refs inside the plain object returned by `useDurationPicker` are not unwrapped by template `v-model`, so picker assignments overwrote the ref itself and the computed duration never saw the new choice (backend fell back to the 168h default); wrap the picker state in `reactive` and update the three read sites (`.value.value` -> `.value`)
- fix: |snapshot| Add the missing edge-cache option (cacheTtl 30s) to three snapshot-binding KV reads, matching the established prompt-refresh discipline; fixes one pre-existing failure in the full test suite
- fix: |snapshot| Fix bound snapshots held by the original recipient never refreshing: incoming-mail refresh only looked up the binding by envelope address, so bindings for forwarded mail (e.g. iCloud Hide My Email) stayed on the placeholder page forever; refresh now runs for both the envelope address and the original recipient
- fix: |snapshot| Fix the same class of issue in adjacent paths: notification snapshot-link selection (TG/Bark) now also falls back to the original recipient binding so forwarded mail pushes use the fixed bound link (already refreshed on receive); the two KV reads before admin single/batch binding deletion now pass cacheTtl 30s, consistent with the prompt-refresh discipline
- fix: |deploy| Unify domains to ciaooo55.de5.net: Pages proxy `functions/_middleware.js` backend URL now reads env var `BACKEND_URL` (default https://api.ciaooo55.de5.net) instead of hardcoded m.ciaooo55.us.ci; worker default Bark push URL updated to https://bark.ciaooo55.de5.net/push
- fix: |push| Worker-internal Bark pushes now use the workers.dev endpoint: fetching the public same-zone domain from inside a worker is blocked by Cloudflare (522); default push URL changed to https://bark-worker.18715260182.workers.dev/push
- perf: |frontend| Enable PWA precache and cache-first for static assets (~80 files, 2.8MB); navigations stay network-first and API data is never cached, speeding up page refreshes
- fix: |deploy| `SNAPSHOT_BASE_URL` default in `wrangler.toml.template` updated from retired m.ciaooo55.us.ci to https://api.ciaooo55.de5.net
- docs: |docs| `AGENTS.md` and `CLAUDE.md` structure, build commands and paths aligned with the current `app/` layout (removed references to removed vitepress-docs, smtp_proxy_server, mail-parser-wasm dirs)
- feat: |mail| Show original recipient for forwarded emails: extract from To header on receipt, display in snapshot page and TG/Bark pushes
- fix: |snapshot| Batch bind "cyclic object value" error: `useDurationPicker` returns an object, `batchDur.value` was the ref itself; fixed three `.value.value` usages

- feat: |Snapshots| One-click copy for binding info: per-row "Copy info" button, "Copy selected" in the batch toolbar, and "Copy all" at the top-right of the binding list; one line per binding (email / view-mail URL / expiry as YYYY年MM月DD日HH时mm分, permanent shows "Permanent"); list paginated at 10 per page with cross-page select-all

- feat: |Snapshots| Batch operations for bindings: multi-select in the binding list with batch replace-links, batch extend-expiry (keeps the URL), and batch delete; single and batch binding now offer a "Permanent" duration option (no KV expiration, never auto-expires)
- refactor: |Cleanup| Removed dead code: never-called duplicate `parseJsonLenient` in `ai_extract.ts` (the real one lives in `custom_ai.ts`), and 4 unused naive-ui imports in `AccountSettings.vue`

- refactor: |Cleanup| Deduplicated webhook test-send logic: admin and user `testWebhookSettings` now share the new `utils/webhook.sendTestWebhook`, removing ~30 lines of duplication
- refactor: |Cleanup| Paid off yesterday's tech debt: added `address?` to the `ParsedEmailContext` type and removed two `as any` casts in `mail_snapshot.ts` (`parsed?.sender` was already in the type)
- refactor: |Cleanup| Removed a redundant D1 query when creating addresses: `insertAddressRecord` now returns `meta.last_row_id` directly instead of SELECT-ing the id afterwards
- refactor: |Cleanup| Deduplicated Turnstile checks: new shared `utils.requireTurnstile` helper replaces 3 identical inline blocks in `address_auth.ts` and `open_api/auth.ts`
- refactor: |Cleanup| Snapshot KV key prefix `mailhtml:` extracted into the `SNAPSHOT_HTML_KV_PREFIX` constant (was hardcoded in 5 places)
- feat: |Receiving| Anti mail-bomb: 30/min per sender+recipient pair, 99/min per sender across all recipients; graduated bans on violation (10 min -> 1 hour -> 24 hours) with the offense counter resetting after 24h clean; counted by SMTP envelope sender
- refactor: |Cleanup| Removed duplicated secure-hex generation: new shared `utils.generateSecureHexToken` helper replaces 5 inline copies (Telegram webhook secret x2, snapshot token x2, ID generation x1); removed unused `hashPassword` import in `address_auth.ts`; removed leftover webhook debug log in `telegram_api/index.ts`
- refactor: |Cleanup| Fixed three typos: `commom_api.ts` -> `common_api.ts`, `MailsUnknow.vue` -> `MailsUnknown.vue`, `getMessagesbyContext` -> `getMessagesByContext` (52 call sites updated project-wide)
- feat: |Snapshots| Bound-snapshot edge cache is now configurable in the admin panel: the snapshot settings tab has a toggle (default OFF = real-time reads) and duration presets (10s / 30s / 1min / 5min). With the toggle off, edge caching is skipped entirely: new mail shows in seconds and replaced links 404 in seconds (KV writes invalidate each PoP's KV edge cache directly). With it on, responses are cached for the chosen duration. Settings live in D1 and take effect immediately
- fix: |Snapshots| Snapshot admin tab blank page: Vue I18n parsed unescaped `@` in message texts (e.g. `address@example.com`, `@BotFather`) as linked-message syntax, throwing `SyntaxError: 10` at runtime message compilation and crashing component render; all `@` in messages across locales are now escaped as `{'@'}` literals
- fix: |Snapshots| Binding list API response is validated as an array; a non-array response keeps the empty list so the template's `bindings.length` never throws (blank page)

- fix: |Receiving| Reject and abort immediately when mail storage fails: previously a failed store would still trigger AI parsing, snapshots, and Telegram/Bark/webhook pushes ("ghost pushes"); now a failed store rejects the message with no further actions
- fix: |Receiving| Mail list API returns 400 for `offset=NaN` (malformed pagination parameter behavior was previously undefined)
- fix: |Webhook| Webhook custom headers must be a JSON object when saved; invalid configs are no longer written, and a runtime parse failure degrades to empty headers instead of throwing
- fix: |Telegram| Webhook default route and botId route merged; missing token or malformed JSON returns 400; `/admin/telegram/init` and `status` guard against a missing default token
- fix: |Telegram| Mail pagination callback now parses the page number from the last underscore, so addresses containing underscores no longer break parsing
- fix: |Telegram| Mini App signature verification tries the default token and every web-configured bot token (previously only the default token, so opening from another bot was wrongly rejected); falls back to the default token when bot config can't be read
- fix: |Bark| Push checks the HTTP status — 4xx/5xx are no longer misreported as success; fixed devices being wrongly deleted on save after multi-key devices were split into rows
- fix: |Snapshot| Snapshot binding domain check now uses the union of the 22 historical receiving domains plus Worker-configured DOMAINS (subdomains supported), so old domains stay bindable after config narrowing
- fix: |Snapshot| Snapshot key generation unified through a helper so bind/unbind/read use identical key spelling
- fix: |API| Malformed-JSON guards added to several public JSON endpoints (new_address, open_api/auth, address_auth, s3_attachment, miniapp) — invalid bodies no longer throw 500
- fix: |Frontend| Date/time now localized to the UI language: Chinese shows "2026/9/30 14:00:00" (24-hour), other languages use their own conventions
- fix: |Frontend| Top nav tabs no longer wrap or squeeze; they scroll horizontally when overflowing, avoiding truncated labels on narrow screens
- fix: |Frontend| Worker config page no longer renders numeric `1` as boolean "Yes"; only real booleans show Yes/No, and `HAS_*` counts are treated as "whether set"
- fix: |Frontend| Send-mail quota inputs show empty with a "not enabled" note when disabled, and refill defaults when re-enabled, avoiding empty submissions
- fix: |Frontend| Multi-select input hints moved from the dropdown empty state to persistent helper text; webhook/Telegram allowlists handled the same way
- fix: |Frontend| Telegram bot table and snapshot table gain horizontal scroll and min-widths; long addresses no longer wrap-truncate
- fix: |Frontend| Telegram `getUpdates` debug URL gets a one-click copy button
- docs: |docs| Fix dead links in README (zh/en/ja): the Agent skill link now points to the real path `skills-test/skills/cf-temp-mail-agent-mail/SKILL.md`, and the link into the no-longer-existing `vitepress-docs/` directory is removed
- fix: |Frontend| Global mailbox settings form gains a save button at the bottom — no more scrolling back to the top
- fix: |Frontend| Mail "HTML" view mode renamed "HTML source" to distinguish it from rich text
- fix: |Frontend| Appearance page notes that changes apply instantly and are saved in the current browser; Admin page explains the current login method and where to change the password
- fix: |Frontend| Telegram "Initialize" button now asks for confirmation, stating it re-registers the default bot webhook and rotates the verification secret
- fix: |Copy| Admin copy de-jargoned: "Worker environment variables" → "service deployment settings", "ENABLE_WEBHOOK env var" → "enable in service deployment settings"; webhook-disabled guidance now points to the admin UI instead of "contact the administrator"; custom SQL examples and schedule tips synced across all four languages
- fix: |Cleanup| Maintenance page: instant cleanups (normal + raw mails) now ask for "irreversible" confirmation; all 6 cleanup day inputs have min 1 with a "minimum 1 day" hint (no more "0 days means delete everything" ambiguity)
- test: |Tests| New snapshot-binding domain regression tests: `looo.cloud` still bindable when absent from current DOMAINS, dynamically added DOMAINS bindable, invalid domains return 400
- refactor: |Simplify| Added `.ts` extensions to 228 Node ESM relative imports across 51 Worker files so unit-test imports no longer fail; removed unreferenced imports; fixed `qucickSetup` → `quickSetup` spelling (with automatic migration of the old sessionStorage value)
- fix: |Security| Snapshot HTML is now sanitized at serve time too: `/m/` applies the latest sanitizer rules when reading, so existing snapshots (created with the older sanitizer) are equally protected; defense in depth, verified live that bypass payloads are neutralized on read while normal content is preserved
- fix: |Copy| Fixed missing Chinese labels on the Worker config page: nested i18n label groups (`labels`) were silently skipped by the message builder; config items now show proper labels like "站点访问密码（是否已设置）" and "可用域名"
- fix: |Copy| Renamed the inner tab under "维护" to "清理维护" to avoid confusion with the top-level "维护" tab
- fix: |Security| Telegram webhook now returns 400 instead of 500 on malformed JSON (previously an uncaught parse exception)
- fix: |Security| Hardened XSS sanitization on the email snapshot page: covers `<svg/onload>` slash-separated event handlers, unclosed `<script>`/`<iframe>` tags, and entity-obfuscated `javascript:` URLs; 12 adversarial test cases pass, normal email content (codes, links, images) unaffected
- perf: |Performance| 20 admin tab views switched to lazy loading (`defineAsyncComponent`): first-screen JS drops from ~1.6MB to ~1MB (Admin chunk 477KB → 45KB); each tab's code is downloaded only when first opened
- perf: |Performance| Statistics API now runs its 6 `count(*)` queries in parallel via D1 `batch()` instead of sequentially — statistics page loads faster
- perf: |Performance| Removed the redundant second mail-parse call in the receiving pipeline; the already-cached parse result is reused
- refactor: |Simplify| Deleted ~2600 lines of dead code: 27 legacy i18n scopes from the multi-user/OAuth2/redeem-code/old-frontend era (plus their dead keys in all four languages), `AdminContact.vue`, `frontend/src/models/index.ts`, worker `UserInfo`/`UserOauth2Settings` types, and the commented-out WASM parse block; `hideObjectFields` was verified to still hide the password field in the address list API and is kept
- fix: |Cleanup| `cleanup()` SQL unified to parameterized style; the `mails_unknow` cleanup branch now deletes in `LIMIT` batches like the other branches (avoids one oversized delete when unknown-address mail piles up)
- fix: |Copy| Admin \"Worker Config\" page now shows human-readable labeled rows instead of raw internal config keys like `HAS_PASSWORD`; \"verified address list\" copy no longer mentions internal sending APIs; the About page shows \"No announcement yet.\" instead of a blank page when there is no announcement
- perf: |Anti-abuse| Snapshot access now uses edge caching (Cache API): repeated visits to the same snapshot are preferentially served from edge cache, reducing KV reads and page regeneration (requests still hit the Worker and count normally); cache purge is attempted on new mail arrival or binding delete/replace for timely refresh, and old links stop working once the cache expires
- perf: |Performance| Admin "global mailbox settings" API now reads 8 KV keys in parallel instead of sequentially — cold-start load drops from 15s to under 1s
- fix: |Security| AI-extracted verification codes/links must actually appear in the email body, otherwise treated as hallucination and discarded with fallback to local regex (fixes AI returning 482913 when the mail contains 123456)
- fix: |Security| Webhook SSRF hardening: manual redirect following (each hop re-validated, max 3 hops), 10s timeout, 30 req/min per-address rate limit, complete IPv6 private ranges plus decimal/hex IP obfuscation blocking, credentials in URL blocked
- fix: |Copy| Admin UI "D1 Storage Capacity" renamed to "Database Storage Capacity" — no technical jargon for users
- fix: |Confirm dialogs| Replaced native `confirm()` on snapshot "replace link"/"invalidate" and Bark/Telegram delete buttons with Naive UI dialogs (plus missing `n-dialog-provider`) — native confirm was unresponsive in some browsers
- remove: |Simplify| Removed the multi-user system in favor of a single admin account: `/` now redirects to `/admin`; deleted the public mailbox page, user center, registration/login, OAuth2 third-party login, Passkeys, user roles, address binding, redeem codes, address-credential web login (`/open_api/credential_login`) and all `/user_api/*` and `/redeem_api/*` backend endpoints; the admin console keeps admin-password login only and can view/manage mails, addresses and attachments plus configure Telegram, Bark, snapshots, AI and webhooks; removed the `ENABLE_REDEEM_CODE`, `REDEEM_CODE_URL`, `DISABLE_SHOW_GITHUB_FOR_USER`, `ENABLE_INDEX_ABOUT`, `ADMIN_USER_ROLE`, `USER_ROLES` and `USER_DEFAULT_ROLE` env vars and their admin UI entries; legacy multi-user tables (users, users_address, user_roles, user_passkeys, redeem_codes) in existing databases are no longer used and need manual cleanup; multi-user-only E2E tests were removed accordingly
- test: |tests| new backend admin API integration tests (Telegram bot CRUD/enable/test/webhook, Bark multi-device config and tests, snapshot TTL, fixed snapshot binding lifecycle, AI settings and custom endpoint tests), covering token/key masking, old snapshot invalidation, and web-settings-over-env priority; 43 unit tests pass (3 files fail at import stage due to Node ESM not resolving extensionless imports, a pre-existing test-chain issue)
- feat: |Cleanup| Merged the standalone dinshi scheduled cleanup worker into the main worker: `scheduled` deletes D1 `raw_mails` older than 10 minutes every 3 minutes (`wrangler.toml.template [triggers] crons = ["*/3 * * * *"]`), with logic identical to the original dinshi and unaffected by auto-cleanup settings; the dinshi worker can be deleted after deploying (intervals and retention are now web-configurable)
- feat: |Scheduled Tasks| All scheduled deletions/tasks are now quickly configurable from the web UI: the worker cron now fires every minute (`crons = ["* * * * *"]`) and each task runs on its own interval from the admin "Maintenance" page "Scheduled Tasks" tab — raw_mails cleanup (replacing the standalone dinshi worker) supports enable / run every N minutes / delete data older than M minutes (defaults: run every 10 min, delete data older than 10 min), and the auto cleanup batch supports a configurable check interval (default 60 minutes, custom SQL included); changes take effect right after saving with no redeploy. Last run time and deleted row counts are shown in the UI, and raw_mails can be cleaned immediately on demand; new admin endpoints `GET /admin/scheduled_status` and `POST /admin/cleanup_raw_mails`
- remove: |Simplify| Removed mail forwarding: deleted `worker/src/email/forward.ts` and the forwarding step from the mail-receiving pipeline, plus all forwarding configuration on both ends (`FORWARD_ADDRESS_LIST` / `SUBDOMAIN_FORWARD_ADDRESS_LIST` env vars and the `emailForwardingList` rules UI); `EmailRuleSettings` now only keeps `blockReceiveUnknowAddressEmail`
- remove: |Simplify| Removed auto-reply: deleted the auto-reply call from the mail-receiving pipeline (`worker/src/email/auto_reply.ts`), the `/api/auto_reply` rules API (`worker/src/mails_api/auto_reply.ts`), the `auto_reply_mails` table and its schema, the `ENABLE_AUTO_REPLY` env var, and the auto-reply settings UI on both ends; deleting an address no longer cascades to auto-reply data, blacklists and other receiving logic are untouched
### Features

- feat: |Send| New `SEND_ROUTES` unified config: each domain gets its own ordered send channel chain (all three channels kept: Cloudflare `send_email` binding, Resend, SMTP), each channel supports multiple named credentials (e.g. `RESEND_TOKEN_1/2`, `SMTP_1/2`, `TELEGRAM_BOT_TOKEN_2`, `BARK_DEVICE_KEYS_2`); channels are tried in order with automatic fallback to the next one on failure; legacy priority logic is unchanged when `SEND_ROUTES` is absent
- feat: |Push| Telegram and Bark are now peer concurrent pushes (`Promise.allSettled`, never block each other, one failing does not affect the other); multiple Telegram bot tokens and multiple Bark device key sets are supported and can be assigned per domain; the mail snapshot is still created once and shared
- feat: |AI Extract| New `AI_EXTRACT_MODE=custom` using any OpenAI-compatible endpoint via `AI_EXTRACT_API_URL` / `AI_EXTRACT_API_KEY` / `AI_EXTRACT_MODEL`; a usable AI result is used directly without running local rules, and failures (network errors, HTTP 402/403/429, unusable responses) automatically fall back to local regex rules
- feat: |Notify| Add multiple Telegram bots from the Admin console with enable/disable/delete, `getMe` validation, test messages and independent webhooks; web-added bots are merged with env token variables and deduplicated before pushing
- feat: |Notify| Configure multiple Bark devices from the Admin console (enable/disable/delete per device), custom push server URL, per-device/all-device tests; Telegram and Bark push concurrently as peers, one failing does not affect the other
- feat: |Snapshot| Regular mail snapshot auto-delete duration is configurable from the web page, default 24 hours
- feat: |Snapshot| Pinned snapshot bindings: bind a fixed snapshot URL to a mailbox address; new mail overwrites the old content while the URL stays the same; bind/update/set expiry/invalidate early from the web page with automatic unbind on expiry; re-binding deletes the old binding record and old snapshot content immediately, and the old URL stops serving stale content across edge caches within ~30 seconds
- feat: |AI Extract| Configure extract mode, custom API URL/key/model and test the endpoint from the Admin console; web settings take precedence over environment variables and the saved API key is never echoed back
- feat: |User| Search bound mailboxes by email address in address management with accurate pagination (issue #1156)
- feat: |AI Extract| Add `AI_EXTRACT_MODE` to explicitly choose local rules only (`local`) or prefer Workers AI (`ai`); defaults to local rules when unset so mail content is never sent to AI. **Upgrade note**: deployments that relied on the Workers AI binding to enable AI extraction automatically must set `AI_EXTRACT_MODE = "ai"`

### Bug Fixes

- fix: |Mail| Check the SMTP envelope sender and every From email address against sender blacklists; parse addresses independently so body parsing failures or multiple From addresses cannot skip matching; preserve envelope checks on address parsing errors
- fix: |AI Extract| In `ai` mode, an address allowlist miss now skips only the Workers AI call and still falls back to local verification-code extraction
- fix: |Snapshot| Pinned snapshot placeholder HTML now lives for the binding duration instead of being capped by the regular snapshot TTL; re-binding the same address removes the old binding, reverse index and old snapshot, so the old URL's stored content is deleted immediately and edge caches converge within ~30 seconds

### Improvements

- feat: |AI Extract| Improve local verification-code rules: also read the mail subject; support codes before keywords (e.g. `116352（动态验证码）`, `ABC123 is your code`), `G-123456` prefixes, grouped / spaced / zero-width-split / full-width codes, and Russian, Spanish, Portuguese, French, German, Italian, Turkish and Hebrew keywords; reject numbers longer than 8 digits, decimals and amounts, times, digits in URLs and email addresses, tracking / order / voucher codes and letters-only words; only accept keyword-less numbers in stricter positions; bound input length and remove regex backtracking risks
- fix: |test| Fix worker unit tests and lint: type-only imports now use `import type` (`Next`, `LocaleMessages`, `RawMailRow`, ...), which previously made 3 test files fail to load under Node so 32 cases never ran; remove a hard-coded local absolute path from the test loader; drop 2 useless regex escapes in `email/index.ts` (`pnpm lint` errors); add a `pnpm test` script. No runtime behavior change

## v1.12.0

### Features

- feat: |Webhook| Support random or specified email IDs in the test dialog, with request-body validation, mailbox ownership checks, existing UI languages and Chinese/English errors
- feat: |Webhook| Support signed attachment URLs without S3, plain URL and Markdown link lists, with case-insensitive signatures bound to the inserted email and original download filenames; deny attachment downloads when Webhook is disabled (issue #1142)
- feat: |Worker| Add `DISABLE_ADDRESS_UPDATED_AT` to disable individual and user-wide address activity keep-alive updates and built-in manual/scheduled inactive-address cleanup, reducing D1 writes
- feat: |Frontend| Add the `VITE_DEFAULT_LANG` build variable and support overriding frontend settings through runtime configuration in `index.html`
- feat: |Redemption Codes| Add role, sending-credit and custom-mailbox redemption with Admin management, concurrency protection and form validation
- feat: |Mail| Add optional read/unread status with click-to-read and manual status switching
- feat: |Admin| Add D1 storage capacity details to the database page, with persistent Free and Workers Paid plan selection and a comparison between the current database size and capacity limit
- feat: |Admin| Add one-click random email-name generation to the address creation page (issue #1126)
- feat: |Admin API| Add `ADMIN_API_IP_WHITELIST` to restrict all admin endpoints by source IP
- feat: |User| Add mail composition, inbox-style sent-item filtering by bound address, and the shared address-credentials dialog to the user center, backed by User JWT APIs for address settings, send-access requests, sending, and sent-item management

### Bug Fixes

- fix: |Mailbox Auth| Fix stale mailbox credentials retaining API access, unauthorized Telegram unbinding, ineffective rebinding and credential storage in external sent mail; distinguish authentication errors to prompt for site and Admin login correctly; move E2E test endpoints out of production code
- fix: |Frontend| Remove unsupported `data-onload` and `data-onerror` attributes from the AdSense script
- fix: |Admin| Avoid briefly showing the Admin password dialog before access settings finish loading
- fix: |Admin| Fix secondary tabs occasionally losing their active item, hiding content, and leaving the indicator offset after switching primary tabs
- fix: |Send Mail| Use a consistent address/name field order and align the empty content editor caret with its placeholder
- fix: |User Send Mail| Apply role-based unlimited sending to user-address APIs

### Improvements

- fix: |Frontend| Unify core mailbox, email-address, user-account, and Admin Console terminology, and fill missing additional-locale strings for mail status and remote images (issue #1129)
- feat: |Send Mail| Improve the information hierarchy and responsive layout of the user and Admin composers, with a content-format toolbar, draft status, bottom send-action area, and isolated HTML preview

### Testing

- test: |E2E| Cover the D1 database-size response, config-key isolation, and persistence of the database-page plan selection across reloads
- fix: |E2E| Cover draft editing, content-format switching, and HTML preview in the send-mail composer
- fix: |E2E| Cover address ownership, balance decrement, delivery, and sent-item operations through the User JWT API, plus user-center credential display, sender switching, and sent-item filtering by address

## v1.11.0

### Features

- feat: |Frontend| Add Normal, Random, and Custom subdomain mode selection within the random-subdomain scope (issue #1108)

### Bug Fixes

- fix: |Frontend| Relabel mailbox settings and deletion actions as email-address operations, and clarify that send permission and balance are managed independently for the current email address

### Improvements

- docs: |Send Mail| Document the differences between user accounts, email addresses, and send permission, including how to request permission for the currently selected address

- fix: |Worker| Throttle address-activity touches to one write per day so user settings and mailbox access do not repeatedly update recently active addresses, reducing D1 writes (issue #1103)

- feat: |User| Add server-side pagination for bound addresses, with totals queried only on the first page; validate user-mail list ownership with a JOIN and delete ownership with `EXISTS` instead of loading every bound address for large users (issue #1103)

- feat: |Worker| Process mail, sent-mail, and creation/activity-based address cleanup in batches of 3000 by default, configurable through `CLEANUP_BATCH_SIZE` up to 5000, reducing per-run scans and deletes (issue #1103)

### Testing

- fix: |E2E| Add regression coverage ensuring user settings do not rewrite recent address activity timestamps
- fix: |E2E| Cover cleanup batch limits, continuation on later runs, preservation of recent data, and address-related data cleanup

## v1.10.0

### Features

- feat: |Admin| Add `GET /admin/mails/:id` for administrators to fetch a single mail by ID across mailboxes, including gzip-compressed storage support (issue #1096)
- feat: |Frontend| Add a "Full-width mailbox list view" toggle in Appearance settings. When enabled, the mailbox shows a full-width list of subjects and body previews by default; clicking a mail expands it into the two-pane split view, clicking the same mail again returns to the list view; in multi-select mode, clicking a mail updates both its checked state and the right-side preview while disabling same-mail collapse, and the split width still follows the "Left list width in two-column mailbox view" setting. Defaults to off, preserving the original two-pane behavior
- feat: |Frontend| Add "Body Preview Lines" in Appearance settings for the full-width mailbox list view, allowing runtime control over the body-preview clamp. It defaults to 2 lines, and 0 disables previews
- feat: |Frontend| Add an "Automatically load external images in mail body" toggle in Appearance settings. When disabled, the mail body (including fullscreen view) is run through DOMPurify and an allowlist policy: only references that can be *proven* local are kept (`cid:`, `data:image/`, `blob:` and same-origin relative paths), everything else is blocked. Elements that fetch on their own or change how relative URLs resolve — `base`, `meta`, `script`, `link`, `iframe`, `object`, `embed`, `noscript` — are removed in this mode, while `<style>` is kept with remote `url()`, `image-set()` and `@import` references substituted. A banner above the body reports how many resources were blocked and loads them for that mail on demand; defaults to on, preserving the previous behavior (issue #1073)

### Bug Fixes

- fix: |Frontend| Preserve external navigation links on `<a>` and `<area>` elements when automatic remote-image loading is disabled, and block remote CSS resources hidden behind escaped function or at-rule names
- fix: |Frontend| Sanitize HTML announcements in both the About page and startup notification through a shared DOMPurify helper, preventing executable tags or event attributes in `ANNOUNCEMENT` from causing XSS
- fix: |Worker| Align junk-mail checking with authentication standards: treat SPF, DKIM, and DMARC `none` plus SPF/DKIM `neutral` as absent, and ignore unregistered results and unsupported method versions; `JUNK_MAIL_FORCE_PASS_LIST` still requires an explicit supported `pass`
- fix: |Admin| When deleting an address from the admin panel, delete its mails, sender records, sendbox and auto-reply entries before removing the address row itself; previously the address row was deleted first, so the name-based subqueries matched nothing and the mails were left orphaned in the database
- fix: |AI Extract| Strengthen the prompt to keep original link domains from the email, preventing small models from rewriting verification-link domains (issue #1072)
- fix: |AI Extract| Convert HTML-only mail bodies into compact readable text before sending them to Workers AI, preventing long templates from pushing verification codes past the 4000-character truncation window
- fix: |Frontend| Add mobile Header page padding so the title and menu button no longer sit too close to the screen edge
- fix: |IMAP Proxy| Fix IMAP `STORE` not actually marking mail as read: messages are no longer hardcoded to `\Seen`, and `SimpleMailbox` flag changes are now persisted to a local SQLite file (new `imap_flag_db_path` setting) so the read/unread state survives a client disconnect and reconnect (e.g. Thunderbird polling) instead of resetting on every new connection (issue #1074)
- fix: |IMAP Proxy| Fix `SEARCH UNSEEN` returning every message: `SimpleMailbox.search()` now evaluates `SEEN`/`UNSEEN`/`FLAGGED`/`DELETED`/`ANSWERED`/`DRAFT` and their negations against the persisted flags, combining multiple keys with AND; search keys it cannot evaluate keep the previous behaviour of matching everything
- fix: |IMAP Proxy| Fix fetches never marking mail as read: `BODY[...]`, `RFC822` and `RFC822.TEXT` fetches now set `\Seen` per RFC 3501, while `BODY.PEEK[...]`, `RFC822.HEADER` and metadata-only fetches (e.g. `FLAGS`) do not

### Testing

- test: |Worker| Add junk_mail_policy regression tests (issue #1084): `none`/`neutral` results for SPF/DKIM/DMARC are treated as the method being absent, explicit `fail` results are still rejected, and `JUNK_MAIL_FORCE_PASS_LIST` only accepts an explicit `pass`

### Improvements

- docs: |README| Add a complete Japanese README and Japanese navigation links to the Chinese and English READMEs
- feat: |Frontend| Lower the "Left list width in two-column mailbox view" minimum from 0.25 to 0 so the left list pane can fully collapse for a near-fullscreen content view, with a 0 mark added; applies to both the inbox and send-box two-pane splits, and clarifies the Appearance setting label so it is clear the value controls the left mail list width

## v1.9.0

### Features

- feat: |AI Extract| Fall back to a built-in regex verification-code extractor (English / Chinese / Japanese / Korean, with year and `YYYYMMDD` date rejection) when no Workers AI binding is configured, so self-hosted deployments without Workers AI still surface codes in Telegram pushes and webhooks
- feat: |Telegram| Show AI extraction results in Telegram new-mail notifications and `/mails` history views, including verification codes, auth links, service links, and subscription links
- feat: |Webhook| Support AI extraction placeholders in mail webhook templates, including `aiExtractType`, `aiExtractResult`, and `aiExtractResultText`
- feat: |Frontend| Add `DISABLE_SHOW_GITHUB_FOR_USER` to hide the Header GitHub/version entry from normal users while keeping it visible to admin users (issue #1041)
- feat: |Frontend| Upgrade the address credential dialog to "Address Credentials & Connection Methods" and reuse it for both normal users and admin-created addresses; support showing AI Agent access via `ENABLE_AGENT_EMAIL_INFO` and SMTP/IMAP client settings via `SMTP_IMAP_PROXY_CONFIG`
- docs: |Random Subdomain| Clarify in the "Use Random Subdomain" frontend tip and the `subdomain` / `worker-vars` docs (zh & en) that receiving mail on `name@<random>.abc.com` requires a wildcard `*` MX record under the base domain in DNS, because Cloudflare Email Routing does not inherit the apex configuration onto subdomains (issue #1035)

### Bug Fixes

- fix: |Admin| Hash address passwords in the frontend before admin reset requests, and make the backend accept and store only the hash instead of plaintext
- fix: |Address| Stop returning stored address password hashes from the admin address list and user bound-address list APIs to avoid exposing sensitive fields
- fix: |Address| Normalize whitespace and casing for configured domains, inbound recipient domains, and prefixes across `DOMAINS`, `DEFAULT_DOMAINS`, `USER_ROLES.domains`, random subdomains, forwarding rules, SMTP, and `SEND_MAIL` domain matching, preserve blank-domain catch-all forwarding rules, and clarify that empty `DEFAULT_DOMAINS` / role domains fall back to `DOMAINS`, to avoid create, receive, forward, or send failures caused by mixed-case configuration or inbound recipient domains (issue #926)
- fix: |AI Extract| Switch the default Workers AI model for AI email recognition to the JSON Mode-compatible, non-deprecated `@cf/meta/llama-3.1-8b-instruct-fast`, and document structured-output compatibility guidance for `@cf/zai-org/glm-4.7-flash` (issue #1029)
- fix: |CI| Upgrade GitHub Actions and e2e Docker images to Node.js 24 to satisfy Wrangler 4.90.0 runtime requirements
- fix: |Frontend| Prevent iOS Safari from auto-zooming the page when focusing mobile form controls with small font sizes

### Improvements

## v1.8.0

### Features

- feat: |Frontend| Add six-language frontend support (`zh` / `en` / `es` / `pt-BR` / `ja` / `de`), keep `zh` as the default locale; locale-unprefixed routes (for example `/` and `/user`) render in Chinese by default while still recording browser language as the stored preference. Explicit locale switches are persisted, and the current route, query string, and canonical locale URL stay in sync during switching
- feat: |API| Add server-side parsed-mail endpoints `/api/parsed_mails` and `/api/parsed_mail/:id` that return `sender` / `subject` / `text` / `html` / `attachments` metadata directly (reuses `commonParseMail`), so AI agents no longer need a client-side MIME parser
- feat: |Skill| Bundle a read-only skill `cf-temp-mail-agent-mail` (`skills/cf-temp-mail-agent-mail/`) so AI agents like OpenClaw / Codex / Cursor can consume a mailbox with a user-supplied Address JWT + API base URL — list mails, poll verification codes, etc. — sidestepping the Turnstile challenge required to create a mailbox. Install via `npx degit dreamhunter2333/cloudflare_temp_email/skills/cf-temp-mail-agent-mail`
- docs: |Docs| Add "AI Agent Mailbox Usage" doc (`guide/feature/agent-email`) covering the `parsed_mail` API and a local-parse fallback using `mail-parser-wasm` + `postal-mime` (mirrors the frontend) when parsed endpoints are unavailable
- docs: |Docs| Make "a domain is a hard prerequisite" explicit at the top of `quick-start`, `worker-vars`, and `email-routing` (zh + en), spelling out that Cloudflare Email Routing must be enabled with email DNS records provisioned before deployment, the Catch-all rule must be bound after the Worker is deployed, and subdomains do not inherit the parent domain's Email Routing — so users no longer start deploying without a usable domain and end up unable to receive mail (issue #1004)
- docs: |Deployment troubleshooting| Improve docs for recent UI-deployment and upgrade issues: document `nodejs_compat`, the required uppercase `DB` D1 binding, `/open_api/settings` verification, backend API URL entry, Cloudflare security challenges causing `Network Error`, D1 size limits and Cron Trigger cleanup, GitHub OAuth public email requirements, the difference between admin passwords and user accounts, and the `enableRandomSubdomain` API flag; move the Help/FAQ menu directly after Core Configuration so it is easier to find
- docs: |Docs| Document how to handle the "address already exists" case when recreating an old mailbox, and clarify the GitHub Actions workflow for automatic updates with Page Functions forwarding backend requests (issues #947 #654)
- docs: |OAuth2| Document GitHub private-email login configuration using `https://api.github.com/user/emails`, a JSONPath email field, and the `user:email` scope to read the primary email (issue #655)

### Bug Fixes

- fix: |Frontend| Narrow address-management modal widths and keep address tables horizontally scrollable inside the modal to prevent multi-address lists from stretching the dialog
- fix: |Frontend| Fix the frontend settings bootstrap throwing an `undefined` error when `/open_api/settings` does not return a `domains` array by normalizing the field to an empty array before mapping it
- fix: |Frontend| Fix every API call crashing client-side with `Invalid character in header content ["Authorization"]` when stale localStorage credentials (`jwt` / `auth` / `adminAuth` / `userJwt` / `access_token`) are empty, the literal string `"undefined"`, or contain a stray newline or other control character (issue #1000). Adds `safeHeaderValue` / `safeBearerHeader` helpers that validate every auth header against RFC 7230 and omit the header entirely when unsafe, so the worker returns a clean 401 instead of the request being rejected by axios/undici
- fix: |Frontend| Fix the multilingual header on mobile by keeping only the menu button in the top bar and moving language/version actions into the drawer to avoid horizontal crowding or overflow

### Improvements

- refactor: |Worker| Split `mails_api/index.ts` and `admin_api/index.ts` so the index files only wire routes. Business logic moved into dedicated `*_api.ts` files (`mails_crud.ts` / `new_address.ts` / `parsed_mail_api.ts` / `address_api.ts` / `address_sender_api.ts` / `sendbox_api.ts` / `statistics_api.ts` / `account_settings_api.ts`). Paths and behavior unchanged

## v1.7.0

### Breaking Changes

- breaking: |send mail| `SEND_MAIL` semantics changed from a verified-address-only compatibility path to a normal fallback send channel. If an instance already binds `SEND_MAIL` and does not configure Resend/SMTP, recipients outside `verifiedAddressList` will now also be sent through the Cloudflare binding after upgrade, changing runtime behavior and cost routing

### Features

- feat: |send mail| Recommend Cloudflare `send_email` binding as the default send channel. Domains onboarded to Email Routing without Resend/SMTP now automatically use the binding to send to arbitrary addresses (Workers Paid includes 3,000 msgs/month, $0.35/1000 beyond); existing `verifiedAddressList` / Resend / SMTP configurations remain fully compatible (#964)

### Bug Fixes

- fix: |Send Mail| Auto-initialize the default send balance for addresses that have no `address_sender` row yet when `DEFAULT_SEND_BALANCE > 0`, on the first send-settings read or send API call (`ON CONFLICT DO NOTHING`). Existing rows — including admin-disabled or admin-edited ones — are never overwritten by the runtime path, so users no longer need to manually request send permission first (#925 #985)
- fix: |User Mailbox| Fix an issue where the user center still showed delete actions and could still delete mail via `/user_api/mails/:id` when `ENABLE_USER_DELETE_EMAIL` was disabled (#978)
- fix: |Address| Lowercase configured prefixes when creating addresses to avoid generating mixed-case mailbox names; existing data must be migrated to lowercase manually by the user (#930)

### Improvements

## v1.6.0

### Features

- feat: |Admin| Add **IP Whitelist (strict mode)** to IP blacklist settings: when enabled, ONLY whitelisted IPs can access rate-limited APIs (create address, send mail, external send mail, user register, verify code); all other IPs are denied (#920)
- feat: |Address| Support setting max address count to `0` for unlimited (#968)

### Bug Fixes

- fix: |Admin| Fix `D1_ERROR: LIKE or GLOB pattern too complex` on `/admin/address` and `/admin/users` when searching by full email address (query length pushes the LIKE pattern over D1's 50-byte limit). Long queries now fall back to `instr()` to bypass the LIKE pattern length cap (#956)

### Improvements

- docs: |Send Mail API| Clarify authentication differences between `/api/send_mail` and `/external/api/send_mail`, add "Address JWT" concept explanation (#922)
- docs: |Worker Variables| Add generation instructions for `JWT_SECRET` (`openssl rand -hex 32`) (#932)
- docs: |CLI Deployment| Add usage explanation for `routes` custom domain configuration (#932)
- docs: |Admin API| Add `address_id` field to `/admin/new_address` response documentation (#912)
- docs: |Admin| Add account list sorting feature documentation (#918)
- docs: |Pages Deployment| Add SPA mode instructions to avoid 404 when refreshing or accessing sub-paths directly (#813)
- docs: |Sidebar| Restructure documentation sidebar into "Core Configuration", "Notifications & Integrations", "Advanced Features", "Admin Console" groups
- docs: |FAQ| Significantly expand FAQ with SPA 404, send balance, SMTP_CONFIG, mail client login and more (#919, #925, #839, #715, #921, #609)
- docs: |Email Sending| Enhance SMTP_CONFIG field reference and multi-domain examples, add send balance mechanism documentation
- docs: |Email Routing| Note that subdomains require Email Routing to be enabled separately; enabling it only on the apex domain does not cover subdomains (#969)

## v1.5.0

### Features

- feat: |Admin| Admin account list now supports column sorting (ID, name, created at, updated at, mail count, send count), search automatically resets pagination to page 1 (#918)
- feat: |Admin API| `/admin/new_address` endpoint now returns `address_id` field, avoiding additional query after address creation (#912)
- feat: |Create Address| Add `ENABLE_CREATE_ADDRESS_SUBDOMAIN_MATCH` switch and an admin-panel toggle for suffix-based subdomain matching in create-address APIs; when enabled, `foo.example.com` can match base domain `example.com`
- feat: |Auto Reply| Add regex matching support for sender filter using `/pattern/` syntax (e.g. `/@example\.com$/`), backward compatible with prefix matching
- feat: |Turnstile| Add global Turnstile CAPTCHA for all login forms via `ENABLE_GLOBAL_TURNSTILE_CHECK` env var (#767)
- feat: |Telegram| Support sending email attachments in Telegram push (50MB per file limit), multiple attachments sent via `sendMediaGroup`, controlled by `ENABLE_TG_PUSH_ATTACHMENT` env var (#894)
- feat: |Mail Storage| Support enabling gzip-compressed email storage via `ENABLE_MAIL_GZIP` variable (#823)
  - Run database migration before enabling it: `Admin -> Quick Setup -> Database -> Migrate Database`, or call `POST /admin/db_migration`
  - New emails are stored in `raw_blob` and reads stay compatible with `raw` / `raw_blob`; compression and decompression add CPU overhead, so a paid Worker plan is recommended

### Bug Fixes

- fix: |Auto Reply| Fix auto-reply not triggering when `source_prefix` is empty string (#459), empty value now correctly matches all senders
- fix: |OAuth2| Fix OAuth2 login callback failure on Android via browser and other mobile browsers due to sessionStorage loss during redirect, add localStorage fallback (#900)
- fix: |IMAP| Fix nested reply email mojibake, Gmail empty Content-Type header parsing failure, missing Date header, and locale-dependent date formatting issues

### Testing

- test: |E2E| Add create-address subdomain matching tests covering default exact-match behavior, admin-enabled matching, and env=false hard-disable precedence
- test: |E2E| Add auto-reply trigger E2E tests covering empty prefix, prefix matching, regex matching, and disabled state

### Docs

- docs: |Create Address| Update create-address API, worker variables, and subdomain docs to clarify the difference between explicitly specified subdomains and random subdomains
- docs: |API| Add clarification between Address JWT and User JWT to avoid confusion; reorganize documentation menu structure with dedicated API Endpoints section (#910)
- docs: |Telegram| Add per-user mail push and global push documentation (#769)
- docs: |Webhook| Add webhook template examples for Telegram Bot, WeChat Work, Discord and other common push platforms
- feat: |Webhook| Add Telegram Bot, WeChat Work, Discord preset templates to frontend webhook settings

### Improvements

## v1.4.0

### Features

- feat: |User Registration| Add email regex validation for user registration, admins can configure email format validation rules
- feat: |Frontend| Add configurable Status menu button via `STATUS_URL` environment variable for status monitoring page link
- feat: |SMTP| Add STARTTLS support for SMTP proxy server via `smtp_tls_cert` and `smtp_tls_key` environment variables
- feat: |Webhook| Add preset templates dropdown to Webhook settings page, supporting one-click fill for Message Pusher, Bark, and ntfy

### Bug Fixes

- fix: |Telegram| Fix admin users unable to view emails via Telegram MiniApp due to `Auth date expired` error, support admin password auth for viewing emails
- fix: |Admin API| Fix `/admin/account_settings` throwing `Cannot read properties of undefined (reading 'put')` when KV is not configured and `fromBlockList` is empty
- fix: |Database| Fix missing `idx_raw_mails_message_id` index in `DB_INIT_QUERIES` causing full table scan on `UPDATE raw_mails ... WHERE message_id = ?`, sync `schema.sql` with init code, add v0.0.6 migration
- fix: |Docs| Fix User Mail API documentation incorrectly using `x-admin-auth`, changed to correct `x-user-token`
- fix: |Frontend| Fix email content text being unreadable in dark theme, improve dark mode styles for plain text mail and Shadow DOM rendering
- docs: |Docs| Add Admin API documentation for delete mail, delete address, clear inbox, and clear sent items
- fix: |Frontend| Fix reply to HTML email losing original HTML content, prefer HTML message over plain text
- fix: |Security| Fix XSS vulnerability in reply/forward mail content, sanitize HTML with DOMPurify whitelist and escape plain text
- fix: |API| Fix typo in `requset_send_mail_access` API path, renamed to `request_send_mail_access`

### Testing

- test: |E2E| Add Dockerized E2E test environment (Playwright + Mailpit), run with `cd e2e && npm test`
- test: |E2E| Cover API health check, address lifecycle, SMTP send, inbox UI, HTML reply & XSS sanitization
- test: |Worker| Add `/admin/test/seed_mail` test endpoint

### Improvements

- style: |Mail List| Improve empty state display for inbox and sent box, show different messages based on mail count, add semantic icons
- feat: |Admin| Add ip.im lookup link for source IP in address list, click to quickly view IP information
- docs: |Docs| Fix VitePress i18n language switch path error, use dual-prefix locale configuration
- feat: |IMAP Proxy| Refactor IMAP server into separate modules (HTTP client, mailbox, message), use `deferToThread` for async HTTP to avoid blocking Twisted reactor, use backend `id` as stable UID, add STARTTLS support, LRU message cache, session-local flags management, SEARCH command support, JWT credential and address+password dual login methods, and comprehensive test suite
- fix: |IMAP Proxy| Fix `getHeaders()` filtering and `store()` crash
- fix: |Email Parser| Fix `parse_email.py` using private `_payload` attribute causing encoding errors, use `get_payload(decode=True)` for proper email body decoding

## v1.3.0

### Features

- feat: |OAuth2| Add email format transformation support for OAuth2, allowing regex-based email format conversion from third-party login providers (e.g., transform `user@domain` to `user@custom.domain`)
- feat: |OAuth2| Add SVG icon support for OAuth2 providers, admins can configure custom icons for login buttons, preset icons for GitHub, Linux Do, Authentik templates
- feat: |Send Mail| Auto-hide sendmail tab, sendbox tab, and reply button when send mail is not configured

### Bug Fixes

- fix: |User Address| Fix address count limit check failure when anonymous creation is disabled for logged-in users, add public function `isAddressCountLimitReached` to unify address count limit logic

### Improvements

- refactor: |Code Refactoring| Extract address count limit check as a public function to improve code reusability
- perf: |Performance| Change address activity time update in GET requests to async execution using `waitUntil`, non-blocking response

## v1.2.1

### Bug Fixes

- fix: |Scheduled Tasks| Fix scheduled task cleanup error `e.get is not a function`, use optional chaining for safe access to Context methods

### Improvements

- style: |AI Extraction| Use softer blue color (#A8C7FA) for AI extraction info in dark mode to reduce eye strain

## v1.2.0

### Breaking Changes

- |Database| Add `source_meta` field, need to execute `db/2025-12-27-source-meta.sql` to update database or click database update button on admin maintenance page

### Features

- feat: |Admin| Add admin account page, display current login method and support logout (password login only)
- fix: |GitHub Actions| Fix container image name must be lowercase
- feat: |Email Forwarding| Add source address regex forwarding, filter by sender address, fully backward compatible
- feat: |Address Source| Add address source tracking feature, record address creation source (Web records IP, Telegram records user ID, Admin panel marked)
- feat: |Email Filtering| Remove backend keyword parameter, switch to frontend filtering of current page emails, optimize query performance
- feat: |Frontend| Unify address switching into a dropdown component, support switching in simple mode, add address management entry on the homepage
- feat: |Database| Add index for `message_id` field to optimize email update operations, need to execute `db/2025-12-15-message-id-index.sql` to update database
- feat: |Admin| Add custom SQL cleanup feature to maintenance page, support scheduled task execution of custom cleanup statements
- feat: |i18n| Backend API error messages now fully support Chinese and English internationalization
- feat: |Telegram| Bot supports Chinese/English switching, add `/lang` command to set language preference

## v1.1.0

- feat: |AI Extraction| Add AI email recognition feature, use Cloudflare Workers AI to automatically extract verification codes, authentication links, service links and other important information from emails
  - Support priority extraction: verification codes > authentication links > service links > subscription links > other links
  - Admin can configure address whitelist (supports wildcards, e.g. `*@example.com`)
  - Frontend list and detail pages display extraction results
  - Need to configure `ENABLE_AI_EMAIL_EXTRACT` environment variable and AI binding
  - Need to execute SQL in `db/2025-12-06-metadata.sql` file to update `D1` database or click database update button on admin maintenance page
- feat: |Admin| Add feature to cleanup addresses with empty mailboxes older than n days on maintenance page
- fix: Fix custom authentication password function issue (frontend property name error & /open_api interface blocked)

## v1.0.7

- feat: |Admin| Add IP blacklist feature for limiting high-frequency API access
- feat: |Admin| Add ASN organization blacklist feature, support filtering requests based on ASN organization name (supports text matching and regex)
- feat: |Admin| Add browser fingerprint blacklist feature, support filtering requests based on browser fingerprint (supports exact matching and regex)

## v1.0.6

- feat: |DB| Update db schema add index
- feat: |Address Password| Add address password login feature, enabled via `ENABLE_ADDRESS_PASSWORD` configuration, need to execute SQL in `db/2025-09-23-patch.sql` file to update `D1` database
- fix: |GitHub Actions| Fix debug mode configuration, only enable debug mode when DEBUG_MODE is 'true'
- feat: |Admin| Account management page adds multi-select batch operations (batch delete, batch clear inbox, batch clear outbox)
- feat: |Admin| Maintenance page adds feature to cleanup unbound user addresses
- feat: Support configuring different bound address quantity limits for different roles, configurable in admin page

## v1.0.5

- feat: Add `DISABLE_CUSTOM_ADDRESS_NAME` configuration: disable custom email address name feature
- feat: Add `CREATE_ADDRESS_DEFAULT_DOMAIN_FIRST` configuration: prioritize first domain when creating addresses
- feat: |UI| Add button to enter minimalist mode on homepage
- feat: |Webhook| Add whitelist switch feature, support flexible access control

## v1.0.4

- feat: |UI| Optimize minimalist mode homepage, add all emails page functionality (delete/download/attachments/...), switchable in `Appearance`
- feat: Admin account settings page adds `Email Forwarding Rules` configuration
- feat: Admin account settings page adds `Reject Unknown Address Emails` configuration
- feat: Email page adds Previous/Next buttons

## v1.0.3

- fix: Fix github actions deployment issue
- feat: telegram /new when domain not specified, use random address

## v1.0.2

- fix: Fix oauth2 login failure issue

## v1.0.1

- feat: |UI| Add minimalist mode homepage, switchable in `Appearance`
- fix: Fix oauth2 login default role not taking effect issue

## v1.0.0

- fix: |UI| Fix User inbox viewing, when address not selected, keyword query not working
- fix: Fix auto cleanup task, time 0 not taking effect issue
- feat: Cleanup feature adds cleanup of addresses created n days ago, cleanup of addresses inactive for n days
- fix: |IMAP Proxy| Fix IMAP Proxy server unable to view new emails issue

## v0.10.0

- feat: Support User inbox viewing, `/user_api/mails` interface, support `address` and `keyword` filtering
- fix: Fix Oauth2 login token retrieval, some Oauth2 require `redirect_uri` parameter issue
- feat: When user accesses webpage, if `user token` expires within 7 days, auto refresh
- feat: Add db initialization feature to admin portal
- feat: Add `ALWAYS_SHOW_ANNOUNCEMENT` variable to configure whether to always show announcements

## v0.9.1

- feat: |UI| Support google ads
- feat: |UI| Use shadow DOM to prevent style pollution
- feat: |UI| Support URL jwt parameter auto-login to mailbox, jwt parameter overrides browser jwt
- fix: |CleanUP| Fix cleanup emails when cleanup time exceeds 30 days error bug
- feat: Admin user management page: add user address viewing feature
- feat: | S3 Attachments| Add S3 attachment deletion feature
- feat: | Admin API| Add admin bind user and address api
- feat: | Oauth2 | When Oauth2 gets user info, support `JSONPATH` expressions

## v0.9.0

- feat: | Worker | Support multi-language
- feat: | Worker | `NO_LIMIT_SEND_ROLE` configuration supports multiple roles, comma separated
- feat: | Actions | Add `worker-with-wasm-mail-parser.zip` in build to support UI deployment with `wasm` worker

## v0.8.7

- fix: |UI| Fix mobile device date display issue
- feat: |Worker| Support sending emails via `SMTP`, using [zou-yu/worker-mailer](https://github.com/zou-yu/worker-mailer/blob/main/README_zh-CN.md)

## v0.8.6

- feat: |UI| Announcements support html format
- feat: |UI| `COPYRIGHT` supports html format
- feat: |Doc| Optimize deployment documentation, supplement `Github Actions Deployment Documentation`, add `Worker Variable Description`

## v0.8.5

- feat: |mail-parser-wasm-worker| Fix `deprecated` parameter warning when calling `initSync` function
- feat: rpc headers convert & typo (#559)
- fix: telegram mail page use iframe show email (#561)
- feat: |Worker| Add `REMOVE_ALL_ATTACHMENT` and `REMOVE_EXCEED_SIZE_ATTACHMENT` for removing email attachments, due to parsing emails some information will be lost, such as images.

## v0.8.4

- fix: |UI| Fix admin portal delete call api error when no recipient email
- feat: |Telegram Bot| Add telegram bot cleanup invalid address credentials command
- feat: Add worker configuration `DISABLE_ANONYMOUS_USER_CREATE_EMAIL` to disable anonymous user email creation, only allow logged-in users to create email addresses
- feat: Add worker configuration `ENABLE_ANOTHER_WORKER` and `ANOTHER_WORKER_LIST`, for calling other worker rpc interfaces (#547)
- feat: |UI| Auto refresh configuration saved to browser, configurable refresh interval
- feat: Spam detection adds check-when-exists list `JUNK_MAIL_CHECK_LIST` configuration
- feat: | Worker | Add `ParsedEmailContext` class for caching parsed email content, reduce parsing times
- feat: |Github Action| Worker deployment adds `DEBUG_MODE` output logging, `BACKEND_USE_MAIL_WASM_PARSER` configuration for whether to use wasm to parse emails

## v0.8.3

- feat: |Github Action| Add auto update and deploy feature
- feat: |UI| Admin user settings, support oauth2 configuration deletion
- feat: Add spam detection must-pass list `JUNK_MAIL_FORCE_PASS_LIST` configuration

## v0.8.2

- fix: |Doc| Fix some documentation errors
- fix: |Github Action| Fix frontend deployment branch error issue
- feat: Admin send email feature
- feat: Admin backend, account configuration page adds unlimited send email address list

## v0.8.1

- feat: |Doc| Update UI installation documentation
- feat: |UI| Hide mailbox account ID from users
- feat: |UI| Add `Forward` button to email detail page

## v0.8.0

- feat: |UI| Random address generation doesn't exceed max length
- feat: |UI| Email time display in browser timezone, can switch to display UTC time in settings
- feat: Support transferring emails to other users

## v0.7.6

### Breaking Changes

UI deployment worker needs to click Settings -> Runtime, modify Compatibility flags, add `nodejs_compat`

![worker-runtime](vitepress-docs/docs/public/ui_install/worker-runtime.png)

### Changes

- feat: Support pre-setting bot info to reduce telegram callback latency (#441)
- feat: Add telegram mini app build archive
- feat: Add whether to enable spam check `ENABLE_CHECK_JUNK_MAIL` configuration

## v0.7.5

- fix: Fix `name` validation check

## v0.7.4

- feat: UI list page adds minimum width
- fix: Fix `name` validation check
- fix: Fix `DEFAULT_DOMAINS` configuration empty not taking effect issue

## v0.7.3

- feat: Worker adds `ADDRESS_CHECK_REGEX`, address name regex, only for checking, matching will pass check
- fix: UI fix login page tab active icon misalignment
- fix: UI fix admin page refresh popup password input issue
- feat: Support `OAuth2` login, can login via `Github` `Authentik` and other third parties, see details [OAuth2 Third-party Login](https://temp-mail-docs.awsl.uk/en/guide/feature/user-oauth2.html)

## v0.7.2

### Breaking Changes

`webhook` structure adds `enabled` field, existing configurations need to be re-enabled and saved on the page.

### Changes

- fix: Worker adds `NO_LIMIT_SEND_ROLE` configuration, loading failure issue
- feat: Worker adds `# ADDRESS_REGEX = "[^a-z.0-9]"` configuration, regex for replacing illegal symbols, if not set, defaults to [^a-z0-9], use with caution, some symbols may cause receiving issues
- feat: Worker optimizes webhook logic, supports admin configuring global webhook, adds `message pusher` integration example

## v0.7.1

- fix: Fix user role loading failure issue
- feat: Admin account settings adds source email address blacklist configuration

## v0.7.0

### Breaking Changes

DB changes: Add user `passkey` table, need to execute `db/2024-08-10-patch.sql` to update `D1` database

### Changes

- Docs: Update new-address-api.md (#360)
- feat: Worker adds `ADMIN_USER_ROLE` configuration, for configuring admin user role, users with this role can access admin management page (#363)
- feat: Worker adds `DISABLE_SHOW_GITHUB` configuration, for configuring whether to show github link
- feat: Worker adds `NO_LIMIT_SEND_ROLE` configuration, for configuring roles that can send unlimited emails
- feat: User adds `passkey` login method, for user login, no password required
- feat: Worker adds `DISABLE_ADMIN_PASSWORD_CHECK` configuration, for configuring whether to disable admin console password check, if your site is only privately accessible, you can disable the check

## v0.6.1

- pages github actions && fix cleanup emails days 0 not taking effect by @tqjason (#355)
- fix: imap proxy server doesn't support password by @dreamhunter2333 (#356)
- worker adds `ANNOUNCEMENT` configuration, for configuring announcement info by @dreamhunter2333 (#357)
- fix: telegram bot create new address defaults to first domain by @dreamhunter2333 (#358)

## v0.6.0

### Breaking Changes

DB changes: Add user role table, need to execute `db/2024-07-14-patch.sql` to update `D1` database

### Changes

Worker configuration file adds `DEFAULT_DOMAINS`, `USER_ROLES`, `USER_DEFAULT_ROLE`, see documentation [worker configuration](https://temp-mail-docs.awsl.uk/en/guide/cli/worker.html)

- Remove `apiV1` related code and related database tables
- Update `admin/statistics` api, add user statistics info
- Update address rules, only allow lowercase+numbers, for historical addresses `lowercase` processing will be performed when querying emails
- Add user role feature, `admin` can set user roles (currently can configure domain and prefix for each role)
- Admin page search optimization, enter key auto search, input content auto trim

## v0.5.4

- Click logo 5 times to enter admin page
- Fix 401 cannot redirect to login page (admin and site authentication)

## v0.5.3

- Fix some bugs in smtp imap proxy server
- Improve user/admin delete inbox/outbox functionality
- Admin can delete send permission records
- Add Chinese email alias configuration `DOMAIN_LABELS` [documentation](https://temp-mail-docs.awsl.uk/en/guide/cli/worker.html)
- Remove `mail channels` related code
- github actions adds `FRONTEND_BRANCH` variable to specify deployment branch (#324)

## v0.5.1

- Add `mail-parser-wasm-worker` for worker email parsing, [documentation](https://temp-mail-docs.awsl.uk/en/guide/feature/mail_parser_wasm_worker.html)
- Add user email length validation configuration `MIN_ADDRESS_LEN` and `MAX_ADDRESS_LEN`
- Fix `pages function` not forwarding `telegram` api issue

## v0.5.0

- UI: Add local cache for address management
- worker: Add `FORWARD_ADDRESS_LIST` global email forwarding address (equivalent to `catch all`)
- UI: Multi-language uses routing for switching
- Add save attachments to S3 feature
- UI: Add received email list `batch delete` and `batch download`

## v0.4.6

- Worker configuration file adds `TITLE = "Custom Title"`, can customize website title
- Fix KV not bound unable to delete address issue

## v0.4.5

- UI lazy load
- telegram bot adds user global push feature (admin users)
- Add support for cloudflare verified user sending emails
- Add using `resend` to send emails, `resend` provides http and smtp api, easier to use, documentation: https://temp-mail-docs.awsl.uk/en/guide/config-send-mail.html

## v0.4.4

- Add telegram mini app
- telegram bot adds `unbind`, `delete` commands
- Fix webhook multiline text issue

## v0.4.3

### Breaking Changes

Configuration file `main = "src/worker.js"` changed to `main = "src/worker.ts"`

### Changes

- `telegram bot` whitelist configuration
- `ENABLE_WEBHOOK` add webhook
- UI: admin page uses two-level tabs
- UI: can directly switch addresses on homepage after login
- UI: outbox also uses split view display (similar to inbox)
- `SMTP IMAP Proxy` add outbox viewing

* feat: telegram bot TelegramSettings && webhook by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/244
* fix build by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/245
* feat: UI changes by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/247
* feat: SMTP IMAP Proxy: add sendbox && UI: sendbox use split view by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/248

## v0.4.2

- Fix some bugs in smtp imap proxy server
- Fix UI interface text errors, interface adds version number
- Add telegram bot documentation https://temp-mail-docs.awsl.uk/en/guide/feature/telegram.html

* fix: imap server by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/227
* fix: Maintenance wrong label by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/229
* feat: add version for frontend && backend by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/230
* feat: add page functions proxy to make response faster by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/234
* feat: add about page by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/235
* feat: remove mailV1Alert && fix mobile showSideMargin by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/236
* feat: telegram bot by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/238
* fix: remove cleanup address due to many table need to be clean by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/240
* feat: docs: Telegram Bot by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/241
* fix: smtp_proxy: cannot decode 8bit && tg bot new random address by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/242
* fix: smtp_proxy: update raise imap4.NoSuchMailbox by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/243

### v0.4.1

- Username limited to max 30 characters
- Fix `/external/api/send_mail` not returning bug (#222)
- Add `IMAP proxy` service, support `IMAP` viewing emails
- UI interface adds version number display

* feat: use common function handleListQuery when query by page by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/220
* fix: typos by @lwd-temp in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/221
* fix: name max 30 && /external/api/send_mail not return result by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/222
* fix: smtp_proxy_server support decode from mail charset by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/223
* feat: add imap proxy server by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/225
* feat: UI show version by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/226

### New Contributors

* @lwd-temp made their first contribution in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/221

## v0.4.0

### DB Changes/Breaking changes

Added user related tables for storing user information

- `db/2024-05-08-patch.sql`

### config changes

Enable user registration email verification requires `KV`

```toml
# kv config for send email verification code
# [[kv_namespaces]]
# binding = "KV"
# id = "xxxx"
```

### function changes

- Add user registration feature, can bind email addresses, automatically obtain email JWT credentials after binding
- Add default text display for emails, text and HTML email display mode switch button
- Fix `BUG` randomly generated email names are invalid #211
- `admin` email page supports email content search #210
- Fix bug where emails weren't deleted when deleting addresses #213
- UI adds global tab position configuration, side margin configuration

* feat: update docs by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/204
* feat: add Deploy to Cloudflare Workers button by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/205
* feat: add Deploy to Cloudflare Workers docs by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/206
* feat: add UserLogin by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/209
* feat: admin search mailbox && fix generateName multi dot && user jwt exp in 30 days && UI globalTabplacement && useSideMargin by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/214
* feat: UI check openSettings in Login page by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/215
* feat: UI move AdminContact to common by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/217
* feat: docs by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/218

## v0.3.3

- Fix Admin delete email error
- UI: Reply email button, quote original email text #186
- Add send email address blacklist
- Add `CF Turnstile` CAPTCHA configuration
- Add `/external/api/send_mail` send email api, use body verification #194

## v0.3.2

## What's Changed

- UI: Add reply email button
- Add scheduled cleanup feature, configurable in admin page (need to enable scheduled task in config file)
- Fix delete account no response issue

* feat: UI: MailBox add reply button by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/187
* feat: add cron auto clean up by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/189
* fix: delete account by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/190

## v0.3.1

### DB Changes

Added `settings` table for storing general configuration information

- `db/2024-05-01-patch.sql`

### Changes

- `ENABLE_USER_CREATE_EMAIL` whether to allow users to create emails
- Allow admin to create emails without prefix
- Add `SMTP proxy server`, support SMTP sending emails
- Fix some cases where browsers can't load `wasm` use js to parse emails
- Footer adds `COPYRIGHT`
- UI allows users to switch email display mode `v-html` / `iframe`
- Add `admin` account configuration page, support configuring user registration name blacklist

* feat: support admin create address && add ENABLE_USER_CREATE_EMAIL co… by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/175
* feat: add SMTP proxy server by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/177
* fix: cf ui var is string by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/178
* fix: UI mailbox 100vh to 80vh by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/179
* fix: smtp_proxy_server hostname && add docker image for linux/arm64 by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/180
* fix: some browser do not support wasm by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/182
* feat: add COPYRIGHT by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/183
* feat: UI: add user page: useIframeShowMail && mailboxSplitSize by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/184
* feat: add address_block_list for new address by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/185

## v0.3.0

### Breaking Changes

The prefix of the `address` table will migrate from code to db, please replace `tmp` in the sql below with your prefix, then execute.
If your data is important, please backup your database first.

**Note: Replace prefix**

```sql
update
    address
set
    name = 'tmp' || name;
```

### Changes

- Migrate the prefix of the `address` table from code to db
- `admin` account page adds send/receive email counts
- `admin` outbox page defaults to show all
- `admin` send permission page supports search by address
- `admin` email page uses split view UI

* feat: remove PREFIX logic in db by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/171
* feat: admin page add account mail count && sendbox default all && sen… by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/172
* feat: all mail use MailBox Component by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/173

**Full Changelog**: https://github.com/dreamhunter2333/cloudflare_temp_email/compare/0.2.10...v0.3.0

## v0.2.10

- `ENABLE_USER_DELETE_EMAIL` whether to allow users to delete account and emails
- `ENABLE_AUTO_REPLY` whether to enable auto reply
- fetchAddressError prompt improvement
- Auto refresh shows countdown

* feat: docs update by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/165
* feat: add ENABLE_USER_DELETE_EMAIL && ENABLE_AUTO_REPLY && modify fetchAddressError i18n && UI: show autoRefreshInterval by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/169

## v0.2.9

- Add rich text editor
- Admin contact info, won't show if not configured, can configure any string `ADMIN_CONTACT = "xx@xx.xxx"`
- Default send email balance, if not set, will be 0 `DEFAULT_SEND_BALANCE = 1`

## v0.2.8

- Allow users to delete emails
- Admin notifies user by email when modifying send permissions
- Send permission defaults to 1
- Add RATE_LIMITER rate limiting for sending emails and creating new addresses
- Some bug fixes

- feat: allow user delete mail && notify when send access changed by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/132
- feat: request_send_mail_access default 1 balance by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/143
- fix: RATE_LIMITER not call jwt by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/146
- fix: delete_address not delete address_sender by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/153
- fix: send_balance not update when click sendmail by @dreamhunter2333 in https://github.com/dreamhunter2333/cloudflare_temp_email/pull/155

## v0.2.7

- Added user interface installation documentation
- Support email DKIM
- Rate limiting configuration for `/api/new_address`

## v0.2.6

- Added admin query outbox page
- Add admin data cleaning page

## 2024-04-12 v0.2.5

- Support send email

DB changes:

- `db/2024-04-12-patch.sql`

## 2024-04-10 v0.2.0

### Breaking Changes

- remove `ENABLE_ATTACHMENT` config
- use rust wasm to parse email in frontend
- deprecated api moved to `/api/v1`

### Rust Mail Parser

Due to some problems with nodejs' email parsing library, this version switches to using rust wasm to call rust's mail parsing library.

- Faster speed, good attachment support, can display attachment images of emails
- Parsing supports more rfc specifications

### DB changes

The `mails` table will be discarded, and the `raw` text of the new `mail` will be directly stored in the `raw_mails` table

## Upgrade Step

```bash
git checkout v0.2.0
cd worker
wrangler d1 execute dev  --file=../db/2024-04-09-patch.sql --remote
pnpm run deploy
cd ../frontend
pnpm run deploy
```

Note: For historical messages, use the Deploy New web page to view old data.

```bash
git checkout feature/backup
cd frontend
# Create a new pages for accessing old data
pnpm run deploy --project-name temp-email-v1
```

## 2024-04-09 v0.0.0

release v0.0.0

## 2024-04-03

DB changes

- `db/2024-04-03-patch.sql`

Changes:

- add delete account
- add admin panel search

## 2024-01-13

DB changes

- `db/2024-01-13-patch.sql`
