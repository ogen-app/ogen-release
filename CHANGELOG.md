# Changelog

## Ogen 9

### Features

- [CON-600](https://linear.app/ogen/issue/CON-600/feedback-api-in-app-form-attachments-your-feedback-prompts-and) Feedback API: in-app form, attachments, Your feedback, prompts and Assistant thumbs · river-service
- [CON-601](https://linear.app/ogen/issue/CON-601/feedback-admin-grpc-feedbackadminservice-for-harbor-triage-replies) Feedback admin gRPC: FeedbackAdminService for Harbor (triage, replies, notifications, Linear snapshot, Insights) · river-service
- [CON-621](https://linear.app/ogen/issue/CON-621/api-connect-links-owners-send-a-public-link-so-an-accounts-owner) API: connect links — owners send a public link so an account's owner connects or reconnects a social account without an Ogen login · river-service, api
- [CON-623](https://linear.app/ogen/issue/CON-623/ui-connect-links-send-a-link-in-connect-sent-links-card-ask-owner) UI: connect links — "send a link" in Connect, Sent links card, Ask owner, public /connect pages, notifications · ui
- [CON-628](https://linear.app/ogen/issue/CON-628/connect-links-api-the-platform-list-says-which-accounts-the-expiry) Connect links API: the platform list says which accounts the expiry sweep flags, so Ask owner shows on an expiring account · api
- [CON-629](https://linear.app/ogen/issue/CON-629/after-a-reconnect-an-accounts-connection-stage-stays-stale-until-the) After a reconnect, an account's connection stage stays stale until the next health sweep · river-service, api
- [CON-632](https://linear.app/ogen/issue/CON-632/api-sets-data-model-backfill-from-clone-chains-clone-can-link-set) API: sets — data model, backfill from clone chains, clone can link, set summary on every post read · api
- [CON-633](https://linear.app/ogen/issue/CON-633/api-sets-link-unlink-make-original-delete-hand-over-suggestions) API: sets — link, unlink, make original, delete hand-over, suggestions, adaptations filter, shift a set · api
- [CON-634](https://linear.app/ogen/issue/CON-634/api-adapt-to-several-platforms-at-once-and-keep-adaptations-in-step) API: adapt to several platforms at once, and keep adaptations in step with the original · api
- [CON-635](https://linear.app/ogen/issue/CON-635/api-analytics-by-set-totals-and-per-platform-comparison-performers-by) API: analytics by set — totals and per-platform comparison, performers by message, message × platform grid · api
- [CON-636](https://linear.app/ogen/issue/CON-636/api-the-post-assistant-works-on-the-whole-message-adapt-everywhere-how) API: the post assistant works on the whole message — adapt everywhere, how it did everywhere, carry an edit over · api
- [CON-637](https://linear.app/ogen/issue/CON-637/ui-the-calendar-keeps-an-original-and-its-adaptations-together-the) UI: the calendar keeps an original and its adaptations together (the Linear way) · ui
- [CON-638](https://linear.app/ogen/issue/CON-638/ui-move-an-original-and-its-adaptations-together-on-the-calendar) UI: move an original and its adaptations together on the calendar · ui
- [CON-639](https://linear.app/ogen/issue/CON-639/ui-post-screen-moves-between-the-versions-adapt-replaces-duplicate) UI: post screen moves between the versions; Adapt replaces Duplicate; adapt to several platforms; link a post · ui
- [CON-640](https://linear.app/ogen/issue/CON-640/ui-posts-list-folds-an-original-and-its-adaptations-into-one-row) UI: posts list folds an original and its adaptations into one row; Adaptations filter · ui
- [CON-641](https://linear.app/ogen/issue/CON-641/ui-analytics-measures-a-message-across-platforms) UI: analytics measures a message across platforms · ui
- [CON-642](https://linear.app/ogen/issue/CON-642/ui-the-post-assistant-shows-answers-and-proposals-for-the-whole) UI: the post assistant shows answers and proposals for the whole message · ui
- [CON-652](https://linear.app/ogen/issue/CON-652/ui-whats-new-in-the-help-menu-reading-releases-from-sanity-with-an) UI: "What's new" in the Help menu, reading releases from Sanity, with an unread dot · ui
- [CON-660](https://linear.app/ogen/issue/CON-660/api-audience-and-consent-contacts-topics-per-topic-unsubscribe-lists) API: audience and consent — contacts, topics, per-topic unsubscribe, lists, segments and CSV import · river-service, api
- [CON-662](https://linear.app/ogen/issue/CON-662/harbor-audience-contacts-topics-suppressions-lists-segments-and-csv) Harbor: Audience — contacts, topics, suppressions, lists, segments and CSV import · harbor
- [CON-663](https://linear.app/ogen/issue/CON-663/api-broadcasts-go-renderer-for-blocknote-content-scheduling-and) API: broadcasts — Go renderer for BlockNote content, scheduling and dispatch, report, Sent log and "New from release" · river-service, api
- [CON-664](https://linear.app/ogen/issue/CON-664/harbor-broadcasts-blocknote-composer-with-ogen-blocks-and-images) Harbor: Broadcasts — BlockNote composer with Ogen blocks and images, review and schedule, report and Sent log · harbor
- [CON-665](https://linear.app/ogen/issue/CON-665/api-journeys-onboarding-emails-as-data-chained-steps-with-skip-and) API: journeys — onboarding emails as data, chained steps with skip and exit rules, versions and pause · river-service, api
- [CON-666](https://linear.app/ogen/issue/CON-666/harbor-journeys-list-flow-editor-with-per-step-numbers-people-and) Harbor: Journeys — list, flow editor with per-step numbers, people and versions · harbor

### Improvements

- [CON-668](https://linear.app/ogen/issue/CON-668/api-who-changed-the-original-and-which-paragraph-for-the-behind-notice) API: who changed the original and which paragraph, for the behind notice on the post screen (from #377 review) · api
- [CON-669](https://linear.app/ogen/issue/CON-669/api-interactions-with-link-clicks-and-lone-message-accounts-for) API: interactions with link clicks and lone-message accounts for message analytics (from #378 review) · api
- [CON-670](https://linear.app/ogen/issue/CON-670/api-plan-limit-402-pinterest-image-skip-and-step-counts-for-assistant) API: plan-limit 402, Pinterest image skip and step counts for assistant adaptations (from #379 review) · api
- [CON-671](https://linear.app/ogen/issue/CON-671/ui-fixes-calendar-hover-card-peek-and-shortcut-keys-back-to-the) UI fixes: calendar hover card, peek and shortcut keys back to the mockups (from #374 review) · ui
- [CON-672](https://linear.app/ogen/issue/CON-672/ui-fixes-moving-an-original-with-its-adaptations-back-to-the-mockups) UI fixes: moving an original with its adaptations back to the mockups (from #375 review) · ui
- [CON-673](https://linear.app/ogen/issue/CON-673/ui-fixes-posts-list-folding-and-selection-bar-back-to-the-mockups-from) UI fixes: posts list folding and selection bar back to the mockups (from #376 review) · ui
- [CON-674](https://linear.app/ogen/issue/CON-674/ui-fixes-post-screen-strip-behind-notice-and-adapt-back-to-the-mockups) UI fixes: post screen strip, behind notice and Adapt back to the mockups (from #377 review) · ui
- [CON-675](https://linear.app/ogen/issue/CON-675/ui-fixes-message-analytics-across-platforms-back-to-the-mockups-from) UI fixes: message analytics across platforms back to the mockups (from #378 review) · ui
- [CON-676](https://linear.app/ogen/issue/CON-676/ui-fixes-assistant-adapt-stats-and-carry-over-back-to-the-mockups-from) UI fixes: assistant adapt, stats and carry-over back to the mockups (from #379 review) · ui

### Fixes

- [CON-617](https://linear.app/ogen/issue/CON-617/onboarding-saving-the-brand-fails-with-the-run-has-no-proposal-waiting) Onboarding: saving the brand fails with "the run has no proposal waiting" after the gap questions are answered · api
- [CON-618](https://linear.app/ogen/issue/CON-618/ui-setups-brand-step-keeps-following-its-read-through-a-refine-and) UI: setup's brand step keeps following its read through a refine, and never saves a superseded run · ui
- [CON-627](https://linear.app/ogen/issue/CON-627/connect-links-api-the-done-page-notifications-ask-owner-and-the-picker) Connect links API: the done page, notifications, Ask owner and the picker are missing the names the UI shows · api
- [CON-630](https://linear.app/ogen/issue/CON-630/connect-links-api-a-replace-names-the-link-it-replaces-so-a-race-cant) Connect links API: a replace names the link it replaces, so a race can't revoke a link the owner never saw · api

### Other

- [CON-657](https://linear.app/ogen/issue/CON-657/api-adapts-thread-too-long-rows-and-keep-on-a-post-in-step-dont-match) API: adapt's thread_too_long rows and keep on a post in step don't match the CON-639 contract · api
- [CON-658](https://linear.app/ogen/issue/CON-658/api-a-one-post-message-row-in-performersgroupmessage-carries-its) API: a one-post message row in performers?group=message carries its account and reach · api
- [CON-667](https://linear.app/ogen/issue/CON-667/api-carry-over-failures-as-codes-and-a-re-offered-card-keeps-what-it) API: carry-over failures as codes, and a re-offered card keeps what it skipped · api
- [`4985ec8`](https://github.com/ogen-app/ui/commit/4985ec8508a4730d1e5d57d8a675df3af71ab904) Post editor: nothing typed is lost, and no autosave undoes a move (#362) · ui
- [`c0fca1e`](https://github.com/ogen-app/ui/commit/c0fca1ed831ba63e12e8a1c3789b4aaa4f152660) Assets and ideas: one asset's text never lands on another (#363) · ui
- [`ea956e0`](https://github.com/ogen-app/ui/commit/ea956e065afa4d812552f63e15e1b06287c3461d) Settings and dialogs: ask before dropping edits, keep focus inside (#364) · ui
- [`b152115`](https://github.com/ogen-app/ui/commit/b15211556aef41ecb98207586cf83b33e8e273b7) Workspaces and accounts: nothing crosses from one to another (#367) · ui
- [`8503d29`](https://github.com/ogen-app/ui/commit/8503d29393f8bf171cda5c422e23b11dd90fc5a2) Calendar days: a date reads the same in every timezone (#365) · ui
- [`9026917`](https://github.com/ogen-app/ui/commit/9026917c17d0227c3aac49aeea322e0b3e32bfc0) Campaign screens: ticks, drawers and refused series (#366) · ui
- [`539dd88`](https://github.com/ogen-app/ui/commit/539dd883701e9b085676e4e93bf1ea33a958640c) Assistant and help: a reply no longer pulls the reader down (#368) · ui
- [`da1e9f1`](https://github.com/ogen-app/ui/commit/da1e9f1b2a947bb8ffab310850ad2fdf630f145a) Live updates, error toasts and onboarding (#369) · ui
- [`e662baa`](https://github.com/ogen-app/ui/commit/e662baadb8c6c2cde0173ea57dc585ac6992e79e) Every string from the catalogue, in three languages (#370) · ui

### Builds

| Service | Build |
| --- | --- |
| river-service | 43 → 52 |
| api | 1698 → 1785 |
| harbor | 263 → 281 |
| ui | 1110 → 1210 |

## Ogen 8

### Features

- [CON-589](https://linear.app/ogen/issue/CON-589/api-telegram-channels-and-groups-connect-through-the-bot-publish-edit) API: Telegram channels and groups — connect through the bot, publish, edit live posts, roll out by group · api
- [CON-590](https://linear.app/ogen/issue/CON-590/api-pinterest-publishing-connect-with-board-selection-boards-pin) API: Pinterest publishing — connect with board selection, boards, pin fields (board, link, cover, AI label), pin checks, 2:3 crop, account insights · api
- [CON-591](https://linear.app/ogen/issue/CON-591/ui-pinterest-connect-with-a-default-board-post-to-selector-with-board) UI: Pinterest — connect with a default board, “Post to” selector with board picker, pin editor (link, cover, AI label), checks, preview, 2:3 crop, pin analytics · ui
- [CON-592](https://linear.app/ogen/issue/CON-592/ui-telegram-channels-and-groups-connect-dialog-chat-selector-and) UI: Telegram channels and groups — connect dialog, chat selector and topics, Telegram editor and preview, live edit, no-stats analytics · ui
- [CON-593](https://linear.app/ogen/issue/CON-593/harbor-choose-which-workspaces-see-a-platform-group-allowlist-and-edit) Harbor: choose which workspaces see a platform (group allowlist) and edit Telegram's new catalog flags · harbor
- [CON-600](https://linear.app/ogen/issue/CON-600/feedback-api-in-app-form-attachments-your-feedback-prompts-and) Feedback API: in-app form, attachments, Your feedback, prompts and Assistant thumbs · api
- [CON-601](https://linear.app/ogen/issue/CON-601/feedback-admin-grpc-feedbackadminservice-for-harbor-triage-replies) Feedback admin gRPC: FeedbackAdminService for Harbor (triage, replies, notifications, Linear snapshot, Insights) · api
- [CON-602](https://linear.app/ogen/issue/CON-602/ui-send-feedback-sheet-attachments-your-feedback-prompts-and-assistant) ui: Send feedback sheet, attachments, Your feedback, prompts and Assistant thumbs · api, ui
- [CON-603](https://linear.app/ogen/issue/CON-603/harbor-api-feedback-inbox-endpoints-over-feedbackadminservice-reply) Harbor API: feedback inbox endpoints over FeedbackAdminService (+ reply templates) · harbor
- [CON-604](https://linear.app/ogen/issue/CON-604/harbor-ui-feedback-inbox-item-page-close-the-loop-dialogs-insights-and) Harbor UI: Feedback inbox, item page, close-the-loop dialogs, Insights and settings · harbor
- [CON-605](https://linear.app/ogen/issue/CON-605/harbor-linear-create-issues-in-a-chosen-project-link-feedback-track) Harbor ↔ Linear: create issues in a chosen project, link feedback, track issue status by webhook · harbor
- [CON-612](https://linear.app/ogen/issue/CON-612/api-campaign-language-supported-language-catalog-one-language-rule-in) API: campaign language — supported-language catalog, one language rule in every writing flow, language-change preview and per-request overrides · api
- [CON-613](https://linear.app/ogen/issue/CON-613/ui-campaign-language-card-with-a-searchable-language-picker-change) UI: Campaign language card with a searchable language picker, change preview and confirm, language tag and mismatch notice; hide budget and currency · ui

### Improvements

- [CON-531](https://linear.app/ogen/issue/CON-531/polar-billing-ogen-dev-plan-proto-adapter-core-plan-changes-admin) Polar billing — Ogen dev plan (proto, adapter + core, plan changes, admin + cutover, river-service, contract) · river-service, api
- [CON-582](https://linear.app/ogen/issue/CON-582/keyboard-shortcuts-one-table-and-one-rule-drop-b-jkx-on-every-list) Keyboard shortcuts: one table and one rule, drop ⌘B, j/k/x on every list, section icons in the cheat sheet · ui
- [CON-598](https://linear.app/ogen/issue/CON-598/api-the-plan-reads-return-each-tiers-display-name-so-a-rename-in) API: the plan reads return each tier's display name, so a rename in Harbor reaches the app · api
- [CON-615](https://linear.app/ogen/issue/CON-615/billing-fx-convert-weekend-and-ecb-holiday-payments-at-once-at-the) Billing FX: convert weekend and ECB-holiday payments at once, at the last business day's rate · api

### Fixes

- [CON-514](https://linear.app/ogen/issue/CON-514/a-campaign-cant-run-without-an-end-date-evergreen-needs-only-a-start) A campaign can't run without an end date — evergreen needs only a start date · api
- [CON-539](https://linear.app/ogen/issue/CON-539/theres-no-way-to-stop-idea-generation-for-something-i-upload) There's no way to stop idea generation for something I upload · api
- [CON-540](https://linear.app/ogen/issue/CON-540/an-evergreen-campaign-gets-complex-launch-style-phases) An evergreen campaign gets complex launch-style phases · api
- [CON-594](https://linear.app/ogen/issue/CON-594/api-assistant-shows-the-whole-post-as-a-strike-through-diff-after-a) API: assistant shows the whole post as a strike-through diff after a rewrite · api
- [CON-595](https://linear.app/ogen/issue/CON-595/ui-the-posts-what-happened-card-drifts-from-con-562-123percent) UI: the post's "What happened" card drifts from CON-562 — 123% engagement rate, an unexplained missing band, a body-text lead sentence, no y-axis · ui
- [CON-596](https://linear.app/ogen/issue/CON-596/api-engagement-rate-is-zernios-percentage-of-impressions-but-every) API: engagement_rate is Zernio's percentage of impressions, but every reader and the post's usual range treat it as a fraction of reach · api
- [CON-599](https://linear.app/ogen/issue/CON-599/api-the-calendar-check-reports-gaps-in-the-past-and-counts-published) API: the calendar check reports gaps in the past, and counts published posts as nothing planned · api
- [CON-608](https://linear.app/ogen/issue/CON-608/ui-turn-off-idea-generation-for-an-asset) UI: turn off idea generation for an asset · ui
- [CON-609](https://linear.app/ogen/issue/CON-609/the-overview-treats-a-campaign-with-no-end-date-as-unfinished-setup) The Overview treats a campaign with no end date as unfinished setup · ui
- [CON-610](https://linear.app/ogen/issue/CON-610/account-sync-can-rewrite-another-workspaces-social-account-when-zernio) Account sync can rewrite another workspace's social account when Zernio returns an ID that's already stored · api

### Other

- [`d3a80cb`](https://github.com/ogen-app/ogen/commit/d3a80cb7e8e6a93760140c7da0c1f8619fd90e3f) Add a write-prd agent skill: the PRD process without project specifics · api
- [`fa004aa`](https://github.com/ogen-app/ogen/commit/fa004aa0f85335427b8ab408f82166e96332e9c0) Address review: the template's scope section points at Out of scope (section 15) · api

### Builds

| Service | Build |
| --- | --- |
| river-service | 42 → 43 |
| api | 1626 → 1698 |
| harbor | 253 → 263 |
| ui | 1070 → 1110 |

## Ogen 7

### Features

- [CON-543](https://linear.app/ogen/issue/CON-543/plugin-api-serve-figma-plugin-storage-urls-from-assetsgetogencom) Plugin API: serve Figma plugin storage URLs from assets.getogen.com instead of R2's S3 host · api
- [CON-555](https://linear.app/ogen/issue/CON-555/api-split-a-long-post-into-a-thread-in-place-and-when-duplicating-to-x) API: split a long post into a thread, in place and when duplicating to X or Threads · api
- [CON-557](https://linear.app/ogen/issue/CON-557/ui-show-a-thread-as-a-thread-labelled-seams-in-the-editor-numbered-and) UI: show a thread as a thread — labelled seams in the editor, numbered and linked preview · ui
- [CON-558](https://linear.app/ogen/issue/CON-558/ui-split-into-a-thread-button-for-long-posts-on-x-and-threads) UI: "Split into a thread" button for long posts on X and Threads · ui
- [CON-584](https://linear.app/ogen/issue/CON-584/ui-thread-editor-b1-one-page-numbered-down-a-thread-line-replaces-the) UI: thread editor B1 — one page numbered down a thread line (replaces the CON-557 seams) · ui

### Improvements

- [CON-550](https://linear.app/ogen/issue/CON-550/social-account-avatars-are-never-shown-the-api-reads-zernios-avatarurl) Social account avatars are never shown: the API reads Zernio's `avatarUrl`, but Zernio sends `profilePicture` · api, ui
- [CON-553](https://linear.app/ogen/issue/CON-553/api-thread-preview-reports-each-posts-position-break-and-problems) API: thread preview reports each post's position, break and problems; rules expose the post cap; gate catches dividers in a single post · api
- [CON-554](https://linear.app/ogen/issue/CON-554/post-assistant-keep-a-threads-breaks-when-rewriting-and-rewrite-a-long) Post assistant: keep a thread's breaks when rewriting, and rewrite a long post as a thread · api
- [CON-556](https://linear.app/ogen/issue/CON-556/ui-thread-composer-hardening-for-beta-error-states-one-verdict-copy) UI: thread composer hardening for beta (error states, one verdict, copy, cap, dividers in Auto, count on cards) · ui
- [CON-585](https://linear.app/ogen/issue/CON-585/ui-thread-drift-fixes-for-beta-media-in-one-place-preview-states-split) UI: thread drift fixes for beta — media in one place, preview states, split offer, lock line · ui
- [CON-586](https://linear.app/ogen/issue/CON-586/api-thread-drift-fixes-for-beta-one-post-clone-merge-intent-explicit) API: thread drift fixes for beta — one-post clone, merge intent, explicit thread targets, planned posts, tests · api
- [CON-587](https://linear.app/ogen/issue/CON-587/social-account-avatars-still-dont-show-zernios-picture-links-expire) Social account avatars still don't show: Zernio's picture links expire and Zernio never refreshes them, so copy the picture to our storage · api

### Fixes

- [CON-537](https://linear.app/ogen/issue/CON-537/a-new-markdown-assets-summary-and-ideas-run-while-it-is-still-being) A new Markdown asset's Summary and Ideas run while it is still being written, and always fail · api
- [CON-541](https://linear.app/ogen/issue/CON-541/generated-threads-posts-arent-broken-into-readable-pieces) Generated Threads posts aren't broken into readable pieces · api
- [CON-561](https://linear.app/ogen/issue/CON-561/post-screen-shows-no-history-recorded-and-no-typical-yet-on-every-post) Post screen shows "No history recorded" and "no typical yet" on every post: it reads the CON-93 endpoint and hard-codes an empty series · ui
- [CON-583](https://linear.app/ogen/issue/CON-583/analytics-never-refresh-for-manually-published-posts-confirmed-with) Analytics never refresh for manually published posts confirmed with verify-external · api

### Other

- [CON-560](https://linear.app/ogen/issue/CON-560/dev-tooling-run-only-the-affected-go-packages-on-mac2-instead-of-the) Dev tooling: run only the affected Go packages on mac2 instead of the whole suite · api
- [CON-562](https://linear.app/ogen/issue/CON-562/post-analytics-redrawn-one-what-happened-card-instead-of-a-stack-of) Post analytics, redrawn: one "What happened" card instead of a stack of per-measure cards · ui
- [CON-563](https://linear.app/ogen/issue/CON-563/api-post-statistics-returns-the-usual-range-over-time-and-the-posts) API: post statistics returns the usual range over time and the post's half-life (typical_series, cards[].typical, lifespan) · api

### Builds

| Service | Build |
| --- | --- |
| api | 1597 → 1626 |
| ui | 1028 → 1070 |

## Ogen 6

### Features

- [CON-437](https://linear.app/ogen/issue/CON-437/harbor-tenant-lifecycle-tab-on-tenants-progress-stages-health-stuck) Harbor: Tenant lifecycle tab on /tenants (progress stages, health, stuck tenants) · harbor

### Improvements

- [CON-355](https://linear.app/ogen/issue/CON-355/harbor-edit-per-post-type-canvas-sizes-in-the-platform-catalog) Harbor — edit per-post-type canvas sizes in the platform catalog · api, harbor
- [CON-475](https://linear.app/ogen/issue/CON-475/posts-list-text-search-text-in-the-posts-filter) Posts list: text search (text=) in the posts filter · api
- [CON-530](https://linear.app/ogen/issue/CON-530/move-ogen-code-review-from-coderabbit-to-greptile) Move ogen code review from CodeRabbit to Greptile · api, harbor
- [CON-547](https://linear.app/ogen/issue/CON-547/post-image-attachments-smaller-display-copy-for-the-calendar-and-cards) Post image attachments: smaller display copy for the calendar and cards, and cacheable image URLs · river-service, api
- [CON-548](https://linear.app/ogen/issue/CON-548/ui-draw-post-images-from-the-small-display-copy-in-the-calendar-cards) UI: draw post images from the small display copy in the calendar, cards and editor · api

### Fixes

- [CON-537](https://linear.app/ogen/issue/CON-537/a-new-markdown-assets-summary-and-ideas-run-while-it-is-still-being) A new Markdown asset's Summary and Ideas run while it is still being written, and always fail · ui
- [CON-538](https://linear.app/ogen/issue/CON-538/a-new-post-starts-as-text-instead-of-auto-and-auto-hides-controls-such) A new post starts as "text" instead of "auto", and "auto" hides controls such as adding images · ui
- [CON-544](https://linear.app/ogen/issue/CON-544/asking-about-one-week-makes-the-assistant-list-problems-for-the-whole) Asking about one week makes the assistant list problems for the whole campaign · api
- [CON-546](https://linear.app/ogen/issue/CON-546/process-image-process-audio-retry-forever-when-the-asset-was-deleted) process_image / process_audio retry forever when the asset was deleted before the job ran · api
- [CON-549](https://linear.app/ogen/issue/CON-549/new-device-login-alert-fires-repeatedly-for-the-same-browser-on-the) New-device login alert fires repeatedly for the same browser on the same network · api

### Other

- [CON-531](https://linear.app/ogen/issue/CON-531/polar-billing-ogen-dev-plan-proto-adapter-core-plan-changes-admin) Polar billing — Ogen dev plan (proto, adapter + core, plan changes, admin + cutover, river-service, contract) · river-service, api
- [CON-532](https://linear.app/ogen/issue/CON-532/polar-billing-harbor-dev-plan-billingv1-renames-product-mapping) Polar billing — Harbor dev plan (billing.v1 renames, product mapping, cutover scope, Polar copy, P&L vendor + FX) · harbor
- [CON-534](https://linear.app/ogen/issue/CON-534/ui-text-search-on-the-posts-lists-and-the-calendar-text-in-the-posts) UI: text search on the posts lists and the calendar (text= in the posts filter) · ui
- [`00104c0`](https://github.com/ogen-app/ogen/commit/00104c01cd53ac80ae5705e6c8d8090061f6a145) Signed-in hint cookie for the marketing site · api
- [`40b63af`](https://github.com/ogen-app/ogen/commit/40b63afc27ac4b2b4c0996ebe2ff0cb2f98b1583) Signed-in hint: address review: the hint is always Secure, since it only exists on a real parent domain served over HTTPS, and its script-readable flag is marked as intended for Sonar · api
- [`fb66a91`](https://github.com/ogen-app/ogen/commit/fb66a9126d0b73d66b4a1fdb56836c77dc8186b8) Signed-in hint: address review: the logout test checks the hint's negative Max-Age, since a cleared hint is sent without Expires; the unused clear Expires is gone, and the docs say a server-side session end leaves the hint for the web app to clear · api
- [`3b59987`](https://github.com/ogen-app/harbor/commit/3b59987696373c4d3e424fba9f18b0af4cf1751f) make test-remote runs the Go suite on another Mac over SSH · harbor
- [`054c443`](https://github.com/ogen-app/harbor/commit/054c44348a0f871983c70348294f0a0da92e7529) address review: the remote dir is keyed by the checkout's full path and safe to pass unquoted · harbor
- [`cc4079e`](https://github.com/ogen-app/ui/commit/cc4079ea51ea071c93e9120ee6a535806fbd0186) Setup: a document that couldn't be read is uploaded again, and a retry keeps its card (#318) · ui
- [`5f3fb23`](https://github.com/ogen-app/ui/commit/5f3fb237a621e33250df068659ef96787d5bd9b6) Selections: one line in the list's head, never a floating bar (#321) · ui
- [`e556dce`](https://github.com/ogen-app/ui/commit/e556dce632e0b1d2a9b5b5af80734b8f28699059) One type scale, and every button on a shared primitive with one rule per Ogen action (#319) · ui
- [`d44d4cc`](https://github.com/ogen-app/ui/commit/d44d4ccf0f808e3eac905062884a4caeab6a892a) Series: a campaign's own stopped series can be added again (#324) · ui
- [`9b22030`](https://github.com/ogen-app/ui/commit/9b220300b34cac79506fd2448da675bb29aac54a) Previews: a feed image keeps its own shape, cropped only where the network crops it (#325) · ui
- [`7c674b0`](https://github.com/ogen-app/ui/commit/7c674b030aeace02da42b11df48b9893c2078f43) Post Overview: a long value truncates instead of scrolling the tab, and View post gets its own line (#327) · ui
- [`ac86dbf`](https://github.com/ogen-app/ui/commit/ac86dbf430261cf00d8b9b65c24ca3a553051e9e) A locked platform tile says what to do, and campaign settings lead to the workspace's (#326) · ui
- [`ea61921`](https://github.com/ogen-app/ui/commit/ea61921389e682a83210b990b4d5d87867698937) Posts list: a published post shows when it went out, not "Not scheduled" (#328) · ui
- [`51c2148`](https://github.com/ogen-app/ui/commit/51c21485137d738d236340bbb1d65a614d01afc9) chore(deps): Bump the tanstack group with 2 updates · ui
- [`046e184`](https://github.com/ogen-app/ui/commit/046e184284383293077b3d85442b6526edae0d3d) chore(deps-dev): Bump typescript-eslint · ui
- [`4710e88`](https://github.com/ogen-app/ui/commit/4710e887c85bd54ec60b6bac9b20c2badcfcd36f) chore(deps-dev): Bump the dev-minor-patch group with 3 updates · ui
- [`582d8ae`](https://github.com/ogen-app/ui/commit/582d8aeb6aaaf81d259a5b57e37f2e05a04304de) chore(deps-dev): Bump @sentry/vite-plugin from 5.4.0 to 11.19.0 · ui
- [`b2f0152`](https://github.com/ogen-app/ui/commit/b2f0152b3172985bc9269c2c4a93045cb4c9fce8) chore(deps): Bump @hookform/resolvers from 5.9.1 to 7.0.9 · ui
- [`9bf9ebe`](https://github.com/ogen-app/ui/commit/9bf9ebec3bed7c4639e136a723dc9924ed7a9d30) chore(ci): run Dependabot monthly instead of weekly (#334) · ui
- [`6d0a96f`](https://github.com/ogen-app/ui/commit/6d0a96f3cd7a341cc24d8233bb7627ba10855e54) fix(posts): keep one copy of prosemirror-model so pasting formatted text works (CON-545) (#335) · ui
- [`c0b18b9`](https://github.com/ogen-app/ui/commit/c0b18b9b0d1a4538a06f2a38e07ee4ca9ce73bd6) feat(i18n): add Ukrainian, released for the beta testers (#336) · ui
- [`b47c193`](https://github.com/ogen-app/ui/commit/b47c19395c3a4486a6ffd11f0f4cd8c6f8010fa6) chore(deps): Bump @hugeicons/core-free-icons from 4.3.5 to 4.4.0 · ui
- [`e442788`](https://github.com/ogen-app/ui/commit/e442788918e873798849c3f8df590da45c7ef7d9) chore(deps): Bump zod from 4.5.4 to 4.6.7 · ui
- [`f2d5005`](https://github.com/ogen-app/ui/commit/f2d500567530924d6ae411c484216b004fc1a778) chore(deps): Bump prosemirror-view from 1.42.6 to 1.44.0 · ui
- [`d421534`](https://github.com/ogen-app/ui/commit/d421534cddad6f82ff1576a9c96d6935fcd9a186) chore(deps-dev): Bump the dev-minor-patch group across 1 directory with 4 updates · ui
- [`6e30f8c`](https://github.com/ogen-app/ui/commit/6e30f8c6cf4bd9a92c78151e5111dc6427b44232) chore(posts): draw post images from the small display copy (CON-548) · ui
- [`7f4b8dd`](https://github.com/ogen-app/ui/commit/7f4b8dd5bf87a6cf10bd390f26711f0c7e2cb243) fix(posts): retry an image whose URL was refreshed, and only covers a list carries (CON-548) · ui

### Builds

| Service | Build |
| --- | --- |
| river-service | 37 → 42 |
| api | 1569 → 1597 |
| harbor | 242 → 253 |
| ui | 1001 → 1028 |

## Ogen 5

### Fixes

- [CON-527](https://linear.app/ogen/issue/CON-527/entitlement-counters-count-every-workspace-a-new-trial-workspace-is) Entitlement counters count every workspace: a new Trial workspace is told it has used all its campaigns · api
- [CON-528](https://linear.app/ogen/issue/CON-528/assistant-cant-draft-or-compile-ideas-for-a-named-platform-it-refuses) Assistant can't draft or compile ideas for a named platform: it refuses as "not one of the campaign's platforms" · api
- [CON-529](https://linear.app/ogen/issue/CON-529/assistant-cant-adapt-or-edit-a-post-selected-on-the-posts-list-the) Assistant can't adapt or edit a post selected on the Posts list: the post tools only work with the post open · api

### Other

- [`e500d74`](https://github.com/ogen-app/ui/commit/e500d742495bf3e2a3b41ffe986644a4db98e590) Brand cards: every entry a row with its own door, and the series run in two dialogs (#317) · ui

### Builds

| Service | Build |
| --- | --- |
| api | 1565 → 1569 |
| ui | 1000 → 1001 |

## Ogen 4

### Fixes

- [CON-525](https://linear.app/ogen/issue/CON-525/ui-setup-after-signup-on-the-real-api-a-read-per-source-setup-state) UI: setup after signup on the real API — a read per source, setup state from the workspace, site name and favicon, Zernio back to setup, positioning · ui
- [CON-526](https://linear.app/ogen/issue/CON-526/zernio-sync-worker-never-sweeps-connected-accounts-never-reach-ogen) Zernio sync worker never sweeps: connected accounts never reach Ogen · api

### Other

- [`1802352`](https://github.com/ogen-app/ui/commit/1802352f98a58cf92e56d9f8ecca47d7545827b4) Every button in sentence case, and one small heading (#309) · ui
- [`9865409`](https://github.com/ogen-app/ui/commit/9865409c40ac9772744edd6fc4d4aa1cc4980d61) Cards: the last misfits on ui/card, black content, and a clearer campaign Strategy (#315) · ui
- [`c2f7720`](https://github.com/ogen-app/ui/commit/c2f7720bba18cbf86cdbe95d3aead4a60485afc1) Workspace Settings: plan beside the cards, no time zone row, and Polar for Lemon Squeezy (#316) · ui

### Builds

| Service | Build |
| --- | --- |
| api | 1564 → 1565 |
| ui | 996 → 1000 |

## Ogen 3

### Fixes

- [CON-498](https://linear.app/ogen/issue/CON-498/assistant-a-campaigns-analytics-tab-sends-no-window-so-the-assistant) Assistant: a campaign's Analytics tab sends no window, so the assistant can't tell what it is looking at · api
- [CON-513](https://linear.app/ogen/issue/CON-513/api-for-setup-after-signup-a-read-per-source-an-onboarding-state-on) API for setup after signup: a read per source, an onboarding state on the workspace, the site's name and favicon · api
- [CON-522](https://linear.app/ogen/issue/CON-522/ui-set-window-from-a-campaigns-analytics-tab-lands-on-the-tab-not-the) UI: set_window from a campaign's Analytics tab lands on the tab, not the workspace dashboard · ui
- [CON-524](https://linear.app/ogen/issue/CON-524/connecting-linkedin-fails-on-production-with-we-couldnt-reach-the) Connecting LinkedIn fails on production with "We couldn't reach the platform" · api

### Builds

| Service | Build |
| --- | --- |
| api | 1553 → 1564 |
| ui | 995 → 996 |

## Ogen 2

### Fixes

- [CON-521](https://linear.app/ogen/issue/CON-521/new-account-opens-on-a-blank-screen-get-apicampaigns-answers-null-and) New account opens on a blank screen: GET /api/campaigns answers null and the campaign switcher reads its length · api, ui

### Builds

| Service | Build |
| --- | --- |
| api | 1552 → 1553 |
| ui | 994 → 995 |

## Ogen 1

First release.

| Service | Build |
| --- | --- |
| pdf-service | 18 |
| document-service | 10 |
| image-service | 12 |
| audio-service | 15 |
| video-service | 25 |
| river-service | 37 |
| api | 1552 |
| harbor | 242 |
| ui | 994 |
