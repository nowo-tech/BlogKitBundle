# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Table of contents

- [[Unreleased]](#unreleased)
- [[2.1.1] - 2026-12-13](#211---2026-12-13)
- [[2.1.0] - 2026-11-23](#210---2026-11-23)
- [[2.0.0] - 2026-11-23](#200---2026-11-23)
- [[1.12.2] - 2026-11-22](#1122---2026-11-22)
- [[1.12.1] - 2026-11-21](#1121---2026-11-21)
- [[1.12.0] - 2026-11-20](#1120---2026-11-20)
- [[1.11.0] - 2026-11-20](#1110---2026-11-20)
- [[1.10.0] - 2026-11-18](#1100---2026-11-18)
- [[1.9.0] - 2026-11-13](#190---2026-11-13)
- [[1.8.3] - 2026-11-10](#183---2026-11-10)
- [[1.8.2] - 2026-10-30](#182---2026-10-30)
- [[1.8.1] - 2026-10-30](#181---2026-10-30)
- [[1.8.0] - 2026-10-28](#180---2026-10-28)
- [[1.7.0] - 2026-10-27](#170---2026-10-27)
- [[1.6.3] - 2026-10-24](#163---2026-10-24)
- [[1.6.2] - 2026-10-21](#162---2026-10-21)
- [[1.6.1] - 2026-10-20](#161---2026-10-20)
- [[1.6.0] - 2026-10-19](#160---2026-10-19)
- [[1.5.3] - 2026-10-18](#153---2026-10-18)
- [[1.5.2] - 2026-10-13](#152---2026-10-13)
- [[1.5.1] - 2026-10-13](#151---2026-10-13)
- [[1.5.0] - 2026-10-13](#150---2026-10-13)
- [[1.4.5] - 2026-10-13](#145---2026-10-13)
- [[1.4.4] - 2026-10-13](#144---2026-10-13)
- [[1.4.3] - 2026-10-13](#143---2026-10-13)
- [[1.4.2] - 2026-10-09](#142---2026-10-09)
- [[1.4.1] - 2026-09-28](#141---2026-09-28)
- [[1.4.0] - 2026-09-28](#140---2026-09-28)
- [[1.3.1] - 2026-09-27](#131---2026-09-27)
- [[1.3.0] - 2026-09-24](#130---2026-09-24)
- [[1.2.0] - 2026-08-28](#120---2026-08-28)
- [[1.1.7] - 2026-08-24](#117---2026-08-24)
- [[1.1.6] - 2026-08-19](#116---2026-08-19)
- [[1.1.5] - 2026-08-19](#115---2026-08-19)
- [[1.1.3] - 2026-08-19](#113---2026-08-19)
- [[1.1.2] - 2026-08-19](#112---2026-08-19)
- [[1.1.1] - 2026-08-19](#111---2026-08-19)
- [[1.1.0] - 2026-08-18](#110---2026-08-18)
- [[1.0.0] - 2026-08-18](#100---2026-08-18)

## [Unreleased]

## [2.1.1] - 2026-12-13

### Changed

- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and `.github/workflows/forward-compat.yml` runs PHP 8.6 / Symfony 8.1 and PHP 8.5 / Symfony 8.2 cells.
- Demo: Symfony 8.2.

## [2.1.0] - 2026-11-23

### Added

- **Console**: `blog-kit.js` (and its legacy copy `blog-infinite-controller.js`) logs one line on load, `📦 [blog-kit] script loaded, build: 2026-11-23 14:05 UTC`, with the house `createBundleLogger`. The build time is read from the committed `build-info.json` (`{sourceHash, builtAt}`): it is reused while the sources are unchanged and renewed only when they change, so rebuilding unchanged sources never rewrites the committed assets (no wall-clock stamp, no user data). Quiet switch: `<html data-nowo-console="quiet">` or `globalThis.NOWO_CONSOLE = 'quiet'` prints nothing; the default is unchanged.

## [2.0.0] - 2026-11-23

### Removed

- **BREAKING:** the mode in which blog writes flushed your default entity manager (REQ-ARCH-001 rule 6). Without `doctrine.entity_manager` the bundle always writes through its private entity manager (see Changed). Removed with it: the two 1.12 notices and their constants `NowoBlogKitExtension::PRIVATE_ENTITY_MANAGER_UNSET_DEPRECATION` / `PRIVATE_ENTITY_MANAGER_FALSE_DEPRECATION`, the host-flush probe `Doctrine\BlogKitHostFlushReporter` and `Doctrine\BlogKitEntityManagerFactory` (both internal), and the 1.10 "your manager must be clean before a blog write" `LogicException`, which only applied to that mode.
- **BREAKING:** `doctrine.private_entity_manager: false` (deprecated since 1.12) fails the build: remove the key.
- **BREAKING:** the host port interfaces deprecated since 1.9 (runtime notices since 1.12): `Security\BlogKitResourceAccessCheckerInterface` (and its service alias), `Security\RateLimit\BlogCommentRateLimiterInterface`, `Security\Captcha\BlogCommentCaptchaStrategyInterface`. `security.object_access.service`, `comments.rate_limit.service` and `comments.captcha.service` take only `BlogKitResourcePolicyInterface`, `BlogCommentRateLimitPolicyInterface` and `BlogCommentCaptchaVerifierInterface`. A host service still tied to a removed interface (a class implementing it, an alias, `#[AsAlias]` or `#[AsDecorator]` of its id, also with `onInvalid: IGNORE`) fails the build instead of being dropped silently (`DependencyInjection\Compiler\BlogKitRemovedPortsPass`).
- **BREAKING:** `Event\BlogArticlePublishedEvent::getArticle()` (deprecated since 1.9): use `getArticleId()` / `getArticleSnapshot()`. The event no longer holds the entity.
- **BREAKING:** the 1.7 deprecations that 1.12's "Preparing for 2.0" did not list (owner decision Q-W4-1): `security.manage_roles` / `moderate_roles` / `configure_roles`, `web_ui.css_framework` / `icon_set` / `row_actions_display` (and their `nowo_blog_kit.web_ui.*` container parameters; nothing is copied to `nowo_ui_kit` any more), the Twig globals `nowo_blog_kit_layout`, `nowo_blog_kit_public_layout`, `nowo_blog_kit_css_framework`, `nowo_blog_kit_icon_set`, `nowo_blog_kit_row_actions_display`, and the 1.x layout bridges `admin/_legacy_layout.html.twig` / `public/_legacy_layout.html.twig` (`BlogKitPages::LEGACY_*_BRIDGE`, the `nowo_blog_kit_legacy_*` page variables). A leftover key fails the build naming its replacement; a layout without the UiKit canonical blocks fails before the page renders.

### Changed

- **BREAKING:** without `doctrine.entity_manager` (the zero-config default) the bundle reads and writes its entities through its private entity manager (transaction-doctrine's `PrivateManager` kit, opt-in since 1.12.0) on your default manager's connection, mapping, listeners and tables. A blog write never flushes, clears, closes or resets your manager: a change you left pending in it stays pending (it is saved by your own flush, no longer by the bundle). Find what relied on the bundle's flush with the 1.12 probe lines before upgrading (UPGRADING "To 2.0.0"). `doctrine.private_entity_manager: true` is a deprecated no-op (removed in 3.0); `doctrine.entity_manager` (the DDD option) is unchanged.
- `BlogCommentManager` re-loads by id, in the private manager, a comment your own manager loaded before it approves, rejects, deletes or answers it (it was changed where nobody saved it, or rejected by Doctrine); a comment whose row is gone fails with a `LogicException`.
- A user of yours with no identifier yet (persisted, not flushed) assigned to a blog row (author, moderator, AuditKit blame) fails the blog write with a clear `LogicException` before anything is written, instead of Doctrine's "A new entity was found through the relationship".
- The built-in object access checkers, comment rate limiters and captcha strategies implement the `@internal` `Security\Internal\*` interfaces (not extension points).
- `BlogKitTransactionRunner`'s `$hostFlushReporter` argument and the `BlogKitExtension` (Twig) arguments of the removed globals are deprecated and ignored (removed in 3.0).
- The development lock moves to `nowo-tech/audit-kit-bundle` 2.1 and `nowo-tech/transaction-doctrine` 1.9.3; the requirements are unchanged (`^1.1 || ^2.0`, `^1.9.1`).

### Security

- The 1.x line receives security fixes for 6 months after 2.0.0: Moderate and above are backported to the last 1.x minor; Low ones are fixed in 2.x only.

## [1.12.2] - 2026-11-22

### Fixed

- **Slug validation message:** the article and tag forms rejected an invalid slug with the raw text `admin.validation.slug`, and the public comment form showed `blog.comments.privacy_required` when the privacy box was left unticked, because constraint messages are translated in the `validators` domain and the bundle shipped no such catalogue. `validators.<locale>.yaml` now carries both messages in all seven locales (en, es, de, fr, it, nl, pt).

### Tests

- A regression test checks that every dotted constraint message used by a form type exists in the validators catalogue of every shipped locale.

## [1.12.1] - 2026-11-21

### Fixed

- **Article form in worker mode:** `/admin/blog/new` and `/admin/blog/{id}/edit` answered 500 ("Entity of type BlogTag passed to the choice field must be managed") in a kept-alive kernel (FrankenPHP worker mode, kernel reset false) once the blog's manager had been cleared or dropped after an earlier request (your manager cleared by your code, the bundle's own `doctrine.entity_manager`, or the private manager of `doctrine.private_entity_manager: true`). The tag field was an entity choice: Symfony's shared form choice-list cache kept the tags loaded by the first request and rendered those detached tags afterwards. With the private manager the entity choice also checked the tags against your default manager instead of the private one. The field (`BlogArticleType::tags`) now offers tag ids read through the tag repository each time the form is built, and a submit stores the tags that repository returns for the selected ids, so no tag entity outlives its request. A worker-mode test drives both pages twice in a row in each persistence mode with the manager cleared in between, then submits a tag change and checks memory stays flat.
- **Article form:** saving an article with an empty meta title in any locale answered 500 (the empty field was set as `null` on a non-nullable string). It is stored as an empty string again.

### Changed

- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.

## [1.12.0] - 2026-11-20

### Added

- **`doctrine.private_entity_manager: true`** (REQ-ARCH-001 rule 6, opt-in, zero-config): the bundle reads and writes its entities through a private entity manager of its own (transaction-doctrine 1.9 `PrivateManager\` kit), created on the connection, mapping and event listeners of your default entity manager. Same tables, no other configuration. A blog write never flushes, clears, closes or resets your manager, so your pending changes stay yours. The private manager is dropped at every request, Messenger message and console command boundary (FrankenPHP worker mode with the kernel reset off included) and at `kernel.reset`, and replaced when closed or after a rollback undid its rows. Your user entity assigned to a blog row (author, moderator, `user_reference: entity`) is stored as a reference of the private manager. The repositories, the transaction runner (409 `CONFLICT_001` / `CONFLICT_002` unchanged) and the entity value resolvers of the admin routes all go through it. It cannot be combined with `doctrine.entity_manager`, which stays the DDD option.
- **Host-flush probe:** while the bundle flushes your default manager (`private_entity_manager` unset or `false`), each entity class of yours with pending changes in it triggers one deprecation per unit of work before the flush: "Your pending changes to App\X were flushed by NowoBlogKitBundle; 2.0 no longer does." The deprecation log becomes your migration list. Read-only; a failing probe never breaks the write.

### Deprecated

- Not setting `doctrine.private_entity_manager` (without `doctrine.entity_manager`): a deprecation notice when the container is built. 2.0 always uses the private manager.
- `doctrine.private_entity_manager: false`: a deprecation notice; the value `false` is removed in 2.0.
- Runtime notices for what 2.0 removes (announced in 1.9.0): a host port service (`security.object_access.service`, `comments.rate_limit.service`, `comments.captcha.service`) that implements only `BlogKitResourceAccessCheckerInterface`, `BlogCommentRateLimiterInterface` or `BlogCommentCaptchaStrategyInterface` (once, when the service is built), and `BlogArticlePublishedEvent::getArticle()` (per call).

### Changed

- Requires `nowo-tech/transaction-doctrine` ^1.9.1 (1.8.1 fixed GHSA-9wh3-m3m5-jffx and GHSA-65w2-9r4h-848g; 1.9 adds the private-manager kit and the host-flush probe; 1.9.1 fixes it).
- Accepts `nowo-tech/audit-kit-bundle` `^1.1 || ^2.0`.
- `Worker\BlogKitOwnEntityManagerSubscriber` is registered in every mode: it also resets the private manager and the probe at the boundaries.

### Fixed

- **A refused blog write no longer closes your entity manager** (affects 1.9.0 to 1.11.x, `doctrine.user_reference: id`). When the signed-in user has no id that can be kept exactly, `Doctrine\BlogUserBlameListener` refuses the flush (403, unchanged). It used to close the flushing manager, which without `doctrine.entity_manager` is your default one: the rest of the request (or of a FrankenPHP worker request) could no longer use it. Now only the bundle's own manager (the private one of `private_entity_manager: true`, or the dedicated `doctrine.entity_manager`) is closed; on one of your managers the refused blog work is undone and the manager stays open and usable with your own pending changes: a managed blog entity of the flush gets its original values back and stays managed (its collections are read again from the database), so an untouched translation or an entity of yours pointing at it stays valid; a new blog entity is forgotten and unlinked from your entities (your to-one association gets its original value back, null on a new entity of yours, and your other changes to that entity are still written; it leaves your collections). No later flush writes the refused change. No GHSA.

## [1.11.0] - 2026-11-20

### Fixed

- **The settings table holds one row** (REQ-RUNTIME-003 rule 4). `content_blog_settings` gains `singleton_key` (always `main`) with a unique key, so two first requests on an empty table can no longer both insert a row. The loser's violation is the expected race: it is caught (in a savepoint inside a host transaction, so PostgreSQL does not abort it) and the winner's row is read. **Schema change:** see UPGRADING (delete extra settings rows first).
- Inside a host transaction on MySQL / MariaDB (REPEATABLE READ) the first read of the transaction fixes its snapshot, so a winner that committed afterwards was invisible to a plain re-read. The settings re-read after a refused insert, and the comment lookup of the replay (`BlogCommentRepository::findOneBySubmitKey($key, true)`; the first lookup stays a plain read, because a locking read of a missing key takes a gap lock), are now locking reads (`FOR SHARE`) when a transaction is open, and the replayed comment points at a reference of the article in the current unit of work (a detached article made the replay fail with `ORMInvalidArgumentException`).
- **A public comment submitted twice is stored once.** The comment form carries a one-time `submitToken`; the comment gets `submit_key`, a unique hash of the token, the article, the email and the text. The second submission (a double click, a retry, or a concurrent one that loses the unique key and replays) returns the stored comment and shows the same "pending" message. A cached page that hands the same token to two visitors still stores both comments (different email or text, different key). Comments without a token (a form rendered before the upgrade) are stored as before. **Schema change:** nullable `submit_key` with a unique index.

### Tests

- `tests/Database/SingletonAndSubmitRaceTest.php` (group `database`, MySQL, MariaDB, PostgreSQL, two connections): a first request losing the insert, the same inside a host transaction, a comment submitted twice, a concurrent insert of the same submission, and a double submit while the first is in flight (409 `CONFLICT_001`, then the stored comment).

## [1.10.0] - 2026-11-18

### Demo

- The demo is built on UiKit and FormKit (REQ-DEMO-014 / REQ-DEMO-015): `templates/base.html.twig` is UiKit's admin layout with its default theme and a UiKit masthead (active item, theme toggle) instead of the Bootstrap CDN shell, the host `layouts/admin.html.twig` / `guest.html.twig` bridges and `demo-blog.css` (token overrides) are gone, `nowo_ui_kit` uses `css_framework: custom` with `icon_set: svg_inline`, FormKit uses `css_framework: none` with the `demo` profile on UiKit's form theme, and no Bootstrap CSS/JS or icon font is loaded from a CDN. The demo requires `nowo-tech/ui-kit-bundle` `^2.52` and `nowo-tech/form-kit-bundle` `^2.23`. No bundle runtime change.

### Added

- Concurrency (REQ-RUNTIME-003): `Nowo\BlogKitBundle\Transaction\BlogKitTransactionRunner` (nowo-tech/transaction-contract `TransactionRunnerInterface` on nowo-tech/transaction-doctrine ^1.6): every write of the bundle is one transaction, savepoint aware inside yours, and never clears or resets your open entity manager.
- `conflict_response` option (`status`: null / 409 / 503, `error_page`) and `BlogKitConflictSubscriber`: a deadlock, lock wait timeout or serialization failure of a Blog Kit route answers **409** + `Retry-After` + `CONFLICT_001` (nothing committed) or **409** + `CONFLICT_002` without `Retry-After` (part of the request committed, transaction-doctrine's request commit mark), with the `X-Conflict-Code` header. Only the bundle's controllers; unique violations and connection loss are not mapped.
- `docs/CONCURRENCY.md`: write paths, codes, host options, residual risks.
- CI job `Databases` (MySQL 8.4, MariaDB 11.4, PostgreSQL 16; DBAL 4 and 3): two-connection race tests (`tests/Database`, group `database`); `docker-compose.yml` has the three servers and the image `pdo_mysql` / `pdo_pgsql`.
- Translations `admin.flash.slug_taken` and `admin.flash.save_conflict` (7 locales).

### Changed

- The admin staff reply saves the reply and the approval of a pending parent in one transaction (`BlogCommentManager::createStaffReply()` gains `$approvePendingParent`, default false).
- `nowo:blog:sync-hashtags` writes one transaction per article instead of one flush for the whole run (a conflict stops the run with an error; the articles before it stay saved).
- `BlogArticlePublishedEvent` of a bundle write is dispatched after the unit's commit (it was dispatched at `postFlush`, inside the transaction when the flush ran in one). A flush of yours outside a bundle unit dispatches at `postFlush` as before.
- Requires `nowo-tech/transaction-contract` `^1.0` and `nowo-tech/transaction-doctrine` `^1.6`.
- Spec Kit: `specs/001-baseline/code-inventory.md` maps the 1.9.0 files (host port twins, snapshots, user references, entity manager, worker boundaries, XML mappings) and lists every Twig view and translation catalogue on its own row (185/185 files); `spec.md` documents that existing behaviour as FR-ARC-001, FR-ORM-002…004 and FR-WORKER-006 (REQ-SPECKIT-001/003)
- CI: Dependabot npm updates for `demo/symfony8/e2e` (REQ-GH-002)

### Fixed

- A tag created at the same moment by two writers (`BlogTagRegistry::syncDefinitions()`, `nowo:blog:sync-hashtags`, the admin) no longer ends in a 500: the unique violation is caught, the registry and the command run the unit once more and use the winner's tag, the admin form shows "slug taken". The same for an article slug in the admin (it had no `UniqueEntity` check: a duplicate slug was always a 500).
- A lock conflict (deadlock, lock wait timeout) of a Blog Kit route answers 409 + `CONFLICT_001` instead of a 500.

## [1.9.0] - 2026-11-13

Target **1.9.0** (minor; REQ-ARCH-001 standard + DDD hosts, REQ-RUNTIME-002 kept-alive kernel, REQ-SEC-006 exact ids).
Without new configuration the behaviour is the 1.8.3 one. See [ARCHITECTURE](ARCHITECTURE.md) and UPGRADING "Unreleased".

### Added

- **Port twins without entities or framework types (REQ-ARCH-001 rules 1 and 3).**
  `Security\BlogKitResourcePolicyInterface` (snapshots), `Security\RateLimit\BlogCommentRateLimitPolicyInterface`
  (`BlogCommentRequestContext` + `BlogArticleSnapshot` → `BlogCommentRateLimitDecision`) and
  `Security\Captcha\BlogCommentCaptchaVerifierInterface` (`widget()` + `verify(BlogCommentRequestContext)`). The existing
  configuration keys take either interface (`Port\Ports` selection rule: the 1.x interface is asked as before, a
  twin-only service through its gate); `BlogKitPortsPass` fails the build for a service that implements neither.
  Equivalence tests run the literal 1.8.3 classes against the same policies written for the twins.
- Value objects `ValueObject\BlogArticleSnapshot`, `BlogTagSnapshot`, `BlogCommentSnapshot`, `BlogCommentRequestContext`,
  `BlogCommentRateLimitDecision`, `BlogCommentCaptchaWidget`, `BlogUserRef`.
- **Events carry ids (rule 4):** `BlogArticlePublishedEvent::getArticleId()` and `getArticleSnapshot()` (copied when the
  event is created).
- **User references by id (rule 2, opt-in `doctrine.user_reference: id`).** The four user fields become string columns
  (same names, indexed, no foreign key) holding the id of a host user that implements nothing of the bundle;
  `Doctrine\Type\BlogUserRefType`, `Doctrine\BlogUserReferenceMetadataListener`, `Doctrine\BlogUserBlameListener`
  (stamps `createdBy` / `updatedBy` of the articles written by the signed-in user), `User\BlogUsers`, optional
  `user_directory` (`User\BlogUserDirectoryInterface`) and the Twig function `nowo_blog_kit_user_label()`.
- **XML mapping (rule 2, opt-in `doctrine.mapping_type: xml`):** `src/Resources/config/doctrine-xml`, generated by
  `.scripts/generate-doctrine-xml.php`, identical metadata (`XmlMappingParityTest`).
- **Own entity manager (rule 6, opt-in `doctrine.entity_manager`).** The bundle maps its entities on a manager dedicated
  to it, writes only there, never flushes or clears the host's managers, makes its entities transient on every other
  manager (`Doctrine\ExcludedEntityNamespaceDriver`, DoctrineBundle 3.4 `auto_discover_entities` turned off on its own
  manager unless the host set it) and fails the build for the default manager, an unknown manager or a manager that
  maps other classes (`BlogKitEntityManagerPass`). Every bundle service now writes through `nowo_blog_kit.entity_manager`
  (by default the manager that maps the blog entities, i.e. the host's default one as before).
- **Kept-alive kernel (REQ-RUNTIME-002).** `Worker\UnitOfWorkBoundaries` (the outermost request / message / command
  tracker of PageBuilderKit 1.15.2 / DashboardMenu 2.21.1: per-worker stacks, request-stack heal including OB2-L1,
  weak-reference abort detection) and `Worker\BlogKitOwnEntityManagerSubscriber`, which clears the own manager at every
  outermost boundary and recreates it when a failed flush closed it.
- Docs: `docs/ARCHITECTURE.md` (both host kinds), USAGE "Standard Symfony host" / "DDD / hexagonal host".
- Tests: `tests/Integration/Worker/WorkerKeptAliveKernelTest.php` (one kernel driven through `http_kernel`, no services
  resetter, 1,000 requests alternating two users on a standard and a DDD host, flat memory within 4 MB),
  `IdModeUserReferenceTest`, `XmlMappingParityTest`, `BlogArticlePublishedAfterCommitTest`, the tracker suites, a MySQL
  CI job for the look-alike ids.

### Changed

- `BlogKitWorkerStateSubscriber` also empties the settings / tag memos and the publish buffer when a Messenger message is
  received, handled or failed and when the outermost console command starts and terminates (it used to wait for the
  next main request).
- The owner listing re-checks the owner id with `===` after the query, and the owner checker lists nothing for an id
  that cannot be matched exactly (REQ-SEC-006).
- `BlogUserIdResolver::isSame()` never matches a `BlogUserRef` by login identifier.
- Audit ON (pre-release fixes of the id mode): a stored user id the bundle cannot keep exactly reads back as
  `ValueObject\UnreadableBlogUserRef`, an owner nobody matches (denied by the owner access, the owner listing and
  `BlogArticleSnapshot::$createdByUnreadable`), never as "no owner" (ON-M1); a signed-in user whose id cannot be kept
  exactly gets 403 on every admin route that writes articles, tags or settings, before the form touches an entity, and
  as a backstop its article flushes are refused with the blog entities detached and the manager closed, so no later
  flush saves the refused write (ON-M1, ON-R1); the owner listing's id gate
  applies in the id mode only (ON-I1); the re-check-after-`LIMIT` limit of the entity mode, the build-time collation
  fallback and the event timing inside a host transaction are documented (ON-L1, ON-I2, ON-I3).
- Dev dependencies: `symfony/messenger` (tracker and worker tests); `doctrine/doctrine-bundle` 3.4.1 in the lock file.
- CI: new job "MySQL look-alike ids" (`phpunit --group mysql` on MySQL 8.4); the group is excluded from the default suite.

### Deprecated

- `BlogKitResourceAccessCheckerInterface`, `BlogCommentRateLimiterInterface`, `BlogCommentCaptchaStrategyInterface` (use
  the twins) and `BlogArticlePublishedEvent::getArticle()`; removed in 2.0. In 2.0 the own entity manager becomes the
  default.

## [1.8.3] - 2026-11-10

Reading the blog settings no longer flushes the host's entity manager. See [UPGRADING](https://github.com/nowo-tech/BlogKitBundle/blob/v1.8.3/docs/UPGRADING.md#to-183).

### Fixed

- `BlogSettingsRepository::getSingleton()` no longer flushes the entity manager when the settings row does not exist yet. It used to `persist()` + `flush()` on a read path (rendering the blog, the settings provider), which committed any pending, unrelated changes of the host's unit of work at that moment. The default row is now created with a single DBAL `INSERT` on the connection of the entity manager that manages `BlogSettings` (it joins an open host transaction), then loaded as before. Affected: 1.0.0–1.8.2.
- Worker mode without kernel reset (`FRANKENPHP_RESET_KERNEL=false`): a 2,200-request test on one `BlogSettingsRepository` (reset at each request boundary) keeps one row and flat memory and sees changes made between requests; `getSingleton()` keeps no state beyond the existing request-scoped memo.

## [1.8.2] - 2026-10-30

Security: bundle routes are opt-in again; controllers are no longer autoconfigured, so a host's routing.controllers import does not expose them (REQ-SF-004 rule 7). See [UPGRADING](UPGRADING.md#to-182).

### Security

- **Blog routes registered without being imported (REQ-SF-004 rule 7):** the controller services were autoconfigured, so on Symfony >= 7.3 their `#[Route]` tagged them `routing.controller` and a host's default `controllers: { resource: routing.controllers }` registered every blog route at its bare path — the public pages and the unauthenticated comment endpoint (`POST /blog/{slug}/comments`) included — even when the host never imported `@NowoBlogKitBundle/Resources/config/routing.yaml`, or a second time without the host prefix. (The admin routes stayed behind `BlogKitAdminAccessSubscriber`, which guards by route name.) The controllers are now registered with `autoconfigure: false` and explicit `controller.service_arguments` / `container.service_subscriber` tags: the routes exist only where the host imports `routing.yaml`. Regression test with a kernel whose routing is only `routing.controllers`.

## [1.8.1] - 2026-10-30

BlogKit: 1.x layout bridge wired (Twig autowired by type) See [UPGRADING](UPGRADING.md#to-181).

### Fixed

- **1.x layout bridge never used:** `BlogKitPages` received `null` instead of the Twig environment because
  `#[Autowire('@?twig')]` is not an optional reference (the attribute keeps `?` in the service id, `"?twig"`, and the
  nullable argument turned the missing service into `null`). A configured 1.x `web_ui.layout_template` /
  `web_ui.public_layout_template` was therefore extended directly instead of through the deprecated
  `admin/_legacy_layout.html.twig` / `public/_legacy_layout.html.twig` bridges. The argument is now autowired by type;
  a kernel test (`tests/Integration/LegacyLayoutBridgeWiringTest.php`) covers the wiring.

## [1.8.0] - 2026-10-28

Security: the admin UI refuses to compile without form CSRF protection (CsrfProtectionPass, fail closed). See [UPGRADING](UPGRADING.md#to-180).

### Security

- CSRF fails closed: new `CsrfProtectionPass` makes the container refuse to compile when form CSRF protection is unavailable (`security.csrf.token_manager` or `form.type_extension.csrf` missing, or `framework.form.csrf_protection: false`). Before, the admin delete / comment moderation actions (FormKit `CsrfOnlyType`) and the admin and public comment forms would accept tokenless cross-site POSTs in that configuration. Pairs with the FormKit CSRF fail-closed fix (`CsrfOnlyType` throws without the extension). See [UPGRADING](UPGRADING.md#unreleased) and [SECURITY](SECURITY.md#csrf).

## [1.7.0] - 2026-10-27

UiKit page contract (REQ-UI-003) + SEC-004 hardening: stored XSS fixes (sanitize last, DOM hashtag rewrite, escaped strip), empty role list denies, controller-class guard, prefixed native SQL See [UPGRADING](UPGRADING.md#to-170).

Admin and public pages on the UiKit page contract (REQ-UI-003, UiKit 2.15), and the SEC-004 security hardening. See [UPGRADING](UPGRADING.md#unreleased).

### Security

- **M1 — stored XSS past the default allowlist (affects 1.1.0–1.6.3):** the public article body was sanitized *before* the hashtag-link rewrite and the body enhancer, and the regex hashtag rewrite could cut a single-quoted attribute in half, turning editor text into live attributes (`autofocus onfocus=…`) for every visitor. The hashtag links are now rewritten on the DOM and the sanitizer runs **last**, after every rewrite. Regression test with the PoC payload.
- **M2 — XSS through the `strip` sanitizer (affects 1.1.0–1.6.3):** `strip` decoded entities into a body printed `|raw`, so `&lt;img onerror…&gt;` (or its double-encoded form after a persist + render pass) became live markup. It now outputs plain text escaped as HTML.
- **M3 — empty role lists granted everybody:** `security.roles.manage` / `moderate` / `configure` (or the deprecated `*_roles`) set to `[]` granted the capability to every visitor, anonymous included. An empty list now grants nothing (only `access_roles`); all lists empty fails at compile time.
- **L1:** the article LinkedIn URL is http(s) only (form constraint and render-time check): no `javascript:` links on the public article.
- **L2 / L3:** the admin guard picks the capability by controller class (comments → moderate, settings → configure, articles / tags → manage); the comment actions `admin_blog_comment_approve|reject|reply|delete` required only `canManage()`, and a routing `name_prefix` skipped the guard entirely.
- **L4:** the HTML sanitizer result on update is persisted (`PreUpdateEventArgs::setNewValue()`); edited bodies used to be stored unsanitized.
- **L5:** `comments.rate_limit`, `comments.captcha` or `html.sanitize` with strategy `service` and no service id now fail at compile time instead of silently disabling the protection.
- **L6:** `doctrine.table_prefix` applies to the `content_blog_article_tag` join table and to the repository native SQL (36 statements hard-coded `content_blog_*`).
- **L7:** the moderation queue is paginated (`web_ui.page_size`) and uses one CSRF token id per action instead of three per comment.
- Info: the inline CMS update redirects to the article (not to the `Referer`); public comments are refused when `show_comments` is off; page numbers capped (no float `OFFSET`) and search terms capped at 200 characters; article slugs validated (`[a-z0-9-]`); staff replies signed with `comments.staff_name` / `BlogStaffDisplayNameInterface` instead of the login identifier; the deprecated `nowo_blog_kit_can_*` Twig globals fail closed (`false`); IPv6 commenters rate-limited per /64; `privacy_url` escaped in the comment form label.

### Added

- **UiKit page contract (REQ-UI-003):** `Ui\BlogKitPageFactory` builds the UiKit view models (`ListPage`, `FormPage`, `SettingsPage`, `PageHeader`, `Action`, `Confirm`, `Pagination`, `EmptyState`) for every admin page; `Ui\BlogKitPages` resolves the layouts and the per-page overrides; `Ui\BlogKitAreaNav` publishes the blog navigation to the UiKit area-nav registry (`nowo_ui_area_nav('blog_kit')`, `'blog_kit_settings'`) for DashboardMenu.
- `web_ui.templates.<page>` per-page template overrides (`article_index`, `article_form`, `tag_index`, `tag_form`, `comment_index`, `settings`, `public_index`, `public_show`).
- `security.roles.{manage,moderate,configure}` (canonical REQ-UI-003 access keys).
- UiKit `PageContractTestCase` contract test (`tests/Integration/Contract/PageContractTest.php`: every admin page, both public pages, strict missing-translation rule) and a render test of the 1.x layout bridges.
- Translation key `admin.column.reply` (7 locales).
- `comments.staff_name` and `Model\BlogStaffDisplayNameInterface` (public name of staff replies).
- `BlogCommentRepository::findFilteredPaginated()`.
- Demo: UiKit host layouts (`templates/layouts/admin.html.twig` / `guest.html.twig` on `@NowoUiKit/layout/_bridge.html.twig`), Playwright e2e of the admin pages (lists, delete confirm dialog, settings, article form tabs) and refreshed WebP screenshots.

### Changed

- **Template contract:** the admin pages extend the UiKit scaffolds — `admin/index.html.twig`, `admin/tags/index.html.twig`, `admin/comments/index.html.twig` → `page/list` (data block `nowo_ui_list_row`), `admin/form.html.twig`, `admin/tags/form.html.twig` → `page/form` (`nowo_ui_form_body`), `admin/settings.html.twig` → `page/settings` (`nowo_ui_settings_section`); the public `public/index.html.twig` / `public/show.html.twig` are unique pages on the UiKit guest layout (`nowo_ui_page_header`, `nowo_ui_content`). Header actions, row actions, filters, pagination, empty states, delete confirms and the section tabs come from UiKit; the blog area nav is a page-header tab bar.
- `web_ui.layout_template` / `public_layout_template` default to `null` (`nowo_ui_kit.layouts.admin` / `guest`); the former defaults map to `null`; a 1.x layout without the UiKit canonical blocks keeps working through the deprecated bridges `admin/_legacy_layout.html.twig` / `public/_legacy_layout.html.twig`.
- The inline CMS editor (`admin/_modal_form.html.twig`) is the UiKit `dialog` partial (`#blog-kit-cms-modal`, tabs id `cms-locale` unchanged); its form body is the shared `admin/_form_body.html.twig`.
- Bundle markup carries no framework utility classes: buttons, muted text, badges and the comment form use UiKit theme slots (`nowo_ui_class()` / `nowo_ui_attrs()`); `sr-only` → `visually-hidden`; the prepended FormKit `blog_kit` profile no longer adds `form-control` / `mb-2` (the host form theme does).
- `nowo-tech/ui-kit-bundle` constraint raised to `^2.15.3`; `symfony/deprecation-contracts` required explicitly; `phpunit/phpunit` 13.4.5 (dev, advisory PKSA-qhjm-rpqc-qkn6).
- Demo: `nowo_blog_kit` config on `security.roles` and `nowo_ui_kit.layouts`; the stray Flex `compose.override.yaml` (published database port) removed.
- Flex recipe on the canonical keys (`security.roles.*`, layouts / CSS stack from `nowo_ui_kit`, `comments.staff_name`).
- `docs/SECURITY.md` threat model refreshed (roles, comment routes, `strip`, empty list = deny, backups / images).

### Deprecated

- `web_ui.css_framework`, `web_ui.icon_set`, `web_ui.row_actions_display` (default now `null`; inherited from `nowo_ui_kit`, still copied to UiKit when set) and `security.manage_roles` / `moderate_roles` / `configure_roles` (mapped to `security.roles.*`); removed in 2.0.
- Twig globals `nowo_blog_kit_layout`, `nowo_blog_kit_public_layout`, `nowo_blog_kit_css_framework`, `nowo_blog_kit_icon_set`, `nowo_blog_kit_row_actions_display` and the function `nowo_blog_kit_container_class()`.
- 1.x layouts (no UiKit canonical blocks) through `web_ui.layout_template` / `public_layout_template`.

### Removed

- Local chrome templates replaced by UiKit: `admin/layout.html.twig`, `admin/base.html.twig`, `public/layout.html.twig`, `public/base.html.twig`, `admin/_pagination.html.twig`, `admin/_delete_confirm.html.twig`, `admin/_csrf_action_form.html.twig`, `admin/_row_actions.html.twig`, `admin/_list_filters.html.twig`, `admin/_nav_tabs.html.twig`, `admin/_area_nav.html.twig`, `admin/_settings_section_tabs.html.twig`, `admin/_audit_table_heads.html.twig`, `admin/_audit_table_cells.html.twig` (→ `admin/_audit_cells.html.twig`), `admin/_form.html.twig` (→ `admin/_form_body.html.twig`).

### Documentation

- `docs/TEMPLATES.md` rewritten (pages → scaffolds, data blocks, view models, unique pages, per-page overrides, navigation, layout bridges); REQ-TWIG-001 freeze rule, upgrade-safe alternatives, recovery procedure and `<subpath>` table in `docs/TEMPLATES.md` and `docs/USAGE.md`; CONFIGURATION / INSTALLATION / README / SECURITY on `nowo_ui_kit.layouts` and `security.roles`.

## [1.6.3] - 2026-10-24

Bundle views render form bodies through the child loop (REQ-TWIG-003). See [UPGRADING](UPGRADING.md#to-163).

### Changed

- **Twig (REQ-TWIG-003):** `admin/settings.html.twig` renders each settings tab through the child loop (`{% for child in form %}` + `form_row(child)`) instead of one `form_row(form.x)` per field (the form already builds only the tab's fields); section headings and the article sub-headings are kept, `form_end` no longer passes `render_rest: false`.

## [1.6.2] - 2026-10-21

Dependency refresh (bundle and demos). See [UPGRADING](UPGRADING.md#to-162).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19); shipped assets rebuilt.

## [1.6.1] - 2026-10-20

Documentation: wave-1 REQ compliance (README, CONTRIBUTING, issue templates, Spec Kit inventory). See [UPGRADING](UPGRADING.md#to-161).

### Changed

- Documentation: wave-1 REQ compliance — README documentation list order, CONTRIBUTING Cursor Agent queue settings and post-commit co-author check, canonical issue templates, TOCs for long docs, spec-driven ↔ Engram relationship, tailored Spec Kit constitution, baseline success criteria and inventory refresh (153/153).
- `AbstractBlogFormType` receives the optional `BlogLocales` through its constructor (third argument) instead of the
  `#[Required]` setter `setBlogLocales()`, so form types hold no mutable state under FrankenPHP workers (Igor clean,
  REQ-CS-008). See [UPGRADING](UPGRADING.md#to-161).
- `BlogCommentManager` takes moderation timestamps from the injected PSR-20 clock and logs approve / reject / delete
  (comment id only) through PSR-3; `StreamCaptchaHttpClient` logs siteverify outcomes (provider host only, never
  secrets or tokens) (REQ-DI-001, REQ-OBS-001, REQ-CS-007: PSR-3 adopted).
- Demo: PHP `max_execution_time` 30 s and FrankenPHP `max_wait_time` 30 s complete the timeout hierarchy above the 5 s
  CAPTCHA deadline (REQ-RUNTIME-001), documented in CONFIGURATION, DEMO-FRANKENPHP and SECURITY (new Logging and
  Timeouts sections).
- Tooling: CI runs PHPStan, Rector (dry run) and Igor; Rector targets the PHP 8.4 floor; php-cs-fixer is capped at 2
  parallel workers; `make help` follows the standard block order; the co-author check accepts git worktrees.

### Fixed

- CI coverage gate is back at 100% (tests for the CAPTCHA client timeout and logging, clock-driven moderation).

## [1.6.0] - 2026-10-19

Admin translation tabs now use FormKit 2.13 locale_tabs through the UiKit 2.5 partial (default locale first, keyboard navigation, invalid tabs opened); requires FormKit ^2.13 and UiKit ^2.5.1. See [UPGRADING](UPGRADING.md#to-160).

### Changed

- **Admin translation tabs** (article new/edit, tag new/edit, inline CMS modal) render through FormKit 2.13 `locale_tabs`
  (mode `entries`) and UiKit 2.5's `locale_tabs` partial instead of the bundle's own `admin/_locale_tabs.html.twig`:
  default locale (`nowo_blog_kit.default_locale`) listed first and marked `★` / `*`, the locale child a hidden input,
  WAI-ARIA tabs with roving `tabindex` and arrow / Home / End keys (fixes keyboard users being unable to reach the
  other tabs: every inactive tab had `tabindex="-1"` and nothing moved focus), invalid tabs marked `!` and opened
  first, `aria-invalid` on the invalid widgets, stacked fieldsets without JavaScript, theme slots
  `tabs` / `tab` / `tab_active` / `tab_panel`. Translation entries use `error_bubbling: false`, so entry errors show
  inside their tab.
- The default-locale panel no longer forces `required` on optional fields (meta title, meta description, excerpt,
  body); each field keeps its own `required` (server-side validation unchanged).
- `admin/base.html.twig` loads the UiKit runtimes through UiKit's `scripts` partial instead of listing
  `nowo-ui-tabs.js`, `nowo-ui-confirm.js` and `nowo-ui-modal.js` by hand.
- Requires `nowo-tech/form-kit-bundle ^2.13` and `nowo-tech/ui-kit-bundle ^2.5.1` (UiKit 1.x is no longer
  supported).

### Removed

- `@NowoBlogKitBundle/admin/_locale_tabs.html.twig` and its `admin.locale_tabs.label` translation key.

## [1.5.3] - 2026-10-18

Allows nowo-tech/ui-kit-bundle 2.x (^1.4 || ^2.2) so hosts can move to UiKit 2.2. See [UPGRADING](UPGRADING.md#to-153).

### Changed

- Allows nowo-tech/ui-kit-bundle 2.x (`^1.5 || ^2.2`); the dev lock and the demo lock use UiKit 2.2.0 (with RoutingKit 1.9.x, whose 1.7 line still capped UiKit at 1.x). Templates are unchanged (compatibility release). With UiKit 2.x `nowo-ui.css` ships in `@layer nowo-ui`, so unlayered host/framework CSS wins equal-specificity conflicts with kit rules; to keep the 1.x cascade, override the public/admin `stylesheets` block and link `css/nowo-ui.unlayered.css` (UiKit 2.x only).

## [1.5.2] - 2026-10-13

### Changed

- **Twig coding standard**: `make twig-lint` (twig-cs-fixer) now passes with 0 errors. `admin/_delete_confirm.html.twig` and `admin/_row_actions.html.twig` use the `include()` function (with `with_context = false`, equivalent to the former `{% include … only %}`) and `admin/settings.html.twig` drops hash-literal padding; rendered output is byte-identical (`-}}` keeps the trailing newline trimmed as the tag did). CI runs `composer twig:lint` in a new **Twig lint** job.

## [1.5.1] - 2026-10-13

### Fixed

- **English copies in the fr/de/it/nl/pt catalogues**: about 150–160 messages per locale (admin lists, filters, flashes, settings labels/help, public comment form, e.g. `blog.comments.privacy_required`) were shipped in English. They are now translated into French, German, Italian, Dutch and (European) Portuguese; placeholders and HTML are unchanged. A new `CatalogueTranslationTest` checks key parity, placeholder/HTML parity and flags any message identical to English unless it is on an allowlist of legitimately identical strings (brand and technical names such as Blog, Slug, LinkedIn, reCAPTCHA, plus per-locale words like fr "Actions"/"Date" or de "Name"/"Status").

## [1.5.0] - 2026-10-13

### Fixed

- **Translations:** raw translation keys no longer leak into the UI. The admin list filters get real placeholders (`admin_blog_article_filter.{title,slug,published}.placeholder`, comment and tag filter equivalents); the audit column headers (`admin.audit.updated_at` / `updated_by`) and the locale tabs now translate in the `NowoBlogKitBundle` domain (both partials lacked `trans_default_domain`; locale tabs fall back to the bare code when no `locale.<code>` name exists); the public comment form gets real name / email / comment placeholders and the missing `public_blog_comment.author_email.label`; the staff reply textarea gets a placeholder. All keys added to the seven shipped locales.
- **Forms:** blog kit form types (`AbstractBlogFormType`) no longer render FormKit's convention `{form}.{field}.help` / `.placeholder` keys unless the field passes them explicitly (they were shown verbatim in the article, tag, settings and comment forms). Settings fields that ship help copy pass it explicitly. New regression tests render every bundle form and check that every label / help / placeholder / choice key exists in every catalogue, and that every translating template declares the bundle domain.
- **Article form:** the tag choices (`BlogArticleType::tags`) were always labelled with the Spanish tag name (`getName('es')`). They now use the current request locale when it is one of `nowo_blog_kit.locales`, falling back to `nowo_blog_kit.default_locale` (also when the tag has no translation in the request locale).
- **Translations:** the admin pagination showed a bare "Page" (the `admin.pagination.page` messages dropped `%page%` / `%total%`), and the public comment privacy checkbox lost its link to `web_ui.privacy_url` (`blog.comments.privacy_accept` dropped `%url%`). All seven catalogues now keep the parameters (real translations for these two messages); a regression test checks that every parameter a template passes appears in every catalogue.

## [1.4.5] - 2026-10-13

### Changed

- **Assets:** removed `src/Resources/public/blog.scss`, a byte-identical copy of `blog.css` that `assets:install` published to `public/bundles/nowoblogkit/` without any use (no build step reads it). `blog.css` stays the stylesheet source.
- **Dev:** Vitest 4 (`vitest` / `@vitest/coverage-v8` `^4.1.11`).

## [1.4.4] - 2026-10-13

### Security

- **HTML allowlist:** an `<iframe>` is now kept only when its `src` is an absolute `https://` URL on the YouTube/Vimeo list. Previously only the host was checked, so `<iframe src="javascript://www.youtube.com/%0Aalert(document.cookie)">` survived and ran on the public article page. Protocol-relative, `http`, userinfo (`user@host`) and backslash forms are rejected as well.
- **Remote CAPTCHA (`recaptcha_v2`, `recaptcha_v3`, `hcaptcha`, `turnstile`):** a token is rejected when siteverify reports a `hostname` other than the current request host, and reCAPTCHA v3 tokens whose `action` is not `blog_comment` are rejected too (a token solved on another site that uses the same keys is no longer accepted).

## [1.4.3] - 2026-10-13

### Changed

- Development: `composer.json` pins `config.platform.php` to 8.4.1 so the committed lock stays installable on the minimum PHP; CI overrides the platform per matrix cell.
- Repository: `.twig-cs-fixer.cache` is now git-ignored.

### Dependencies

- `happy-dom` 20.14.5 → 20.14.6 (frontend tooling; #25).
- `vite` 8.3.3 → 8.3.4 (frontend tooling; #26).
- `doctrine/orm` 3.7.4 → 3.7.5 (development lock; #28).
- `nowo-tech/form-kit-bundle` 2.6.2 → 2.7.1 (development lock; #29).
- `nowo-tech/ui-kit-bundle` 1.9.2 → 1.11.0 (development lock; #30).
- `@types/node` 26.6.4 → 26.6.5 (frontend tooling; #27).

## [1.4.2] - 2026-10-09

### Security

- `AllowlistBlogHtmlSanitizer`: children of an unwrapped (disallowed) element are now sanitized — they were hoisted after the walk had moved past them, so `<section><script>…</script><img onerror>…</section>` survived unchanged.
- Executable / raw-text elements (`script`, `style`, `template`, `svg`, `math`, `object`, `embed`, `meta`, `link`, `base`, …) are removed with their content instead of being unwrapped.
- `href` / `src` starting with `/\` (read as `//host` by browsers) are rejected like protocol-relative URLs; ASCII tab / LF / CR are stripped before the check (`/<TAB>/host` is `//host`).

### Dependencies

- Bundle lockfile: `nowo-tech/audit-kit-bundle` 1.1.18, `nowo-tech/form-kit-bundle` 2.6.0, `nowo-tech/ui-kit-bundle` 1.9.1; dev `phpstan/phpstan` 2.3.1, `rector/rector` 2.7.0.
- Already on `main`: Symfony group bumps, Vite 8.3.2 / `@types/node` 26.6.4 with `pnpm-lock.yaml` sync, PHP CS Fixer bot fixes.
- Demo (`demo/symfony8`): Symfony 8.1.8, `doctrine/dbal` 4.5.0, `doctrine/orm` 3.7.4, `twig/twig` 3.30.0, `nowo-tech/routing-kit-bundle` 1.5.0; regenerated `config/reference.php`.

## [1.4.1] - 2026-09-28

### Changed

- Dev dependencies: bump `@types/node` / Vite and sync `pnpm-lock.yaml` so CI `pnpm install --frozen-lockfile` succeeds.

## [1.4.0] - 2026-09-28

### Security

- Default `html.sanitize.strategy` is **`allowlist`** (was `none`). Flex recipe ships allowlist; `when@prod` still forces allowlist. Set `none` only for fully trusted editors.

### Added

- **REQ-DEMO-013:** Playwright e2e under `demo/symfony8/e2e/` (`make test-e2e`), `demo-screenshots` target, and README gallery with full demo context (masthead + public index / article / admin; `docs/images/demo/overview.png`, `article.png`, `admin.png`).

### Changed

- **Doctrine ORM SortDirection:** replace string `'ASC'`/`'DESC'` in `#[ORM\OrderBy]` and QueryBuilder `orderBy`/`addOrderBy` with `SortDirection::Ascending`/`Descending` (doctrine/orm deprecation, https://github.com/doctrine/orm/issues/11313); require `doctrine/orm` `^3.7` where applicable.

## [1.3.1] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[1.4.0]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.4.0
[1.3.1]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.3.1

## [1.3.0] - 2026-09-24

FrankenPHP worker mode with kernel **not** reset between requests (scenario B / `reset_kernel=false`): bundle-owned state is request-scoped without relying on `services_resetter`. Full write-up: [`docs/FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md).

### Added

- **`BlogKitWorkerStateSubscriber`:** clears the bundle memos (settings, settings provider, tag caches, publish-event buffer) at the start of every main request and resets the blog entity manager when a previous request closed it.
- **Twig functions** `nowo_blog_kit_can_manage()`, `nowo_blog_kit_can_moderate()`, `nowo_blog_kit_can_configure()` evaluated per call.
- **`comments.captcha.timeout_seconds`** (default `5.0`) for the default `StreamCaptchaHttpClient`.

### Changed

- **Admin templates** use the new access functions instead of the per-user Twig globals.
- **`BlogSettingsRepository::findSingleton()`** refreshes the settings row from the database (`HINT_REFRESH`) when loading it, so a long-lived identity map cannot serve stale comment protection settings.

### Deprecated

- Twig globals `nowo_blog_kit_can_manage`, `nowo_blog_kit_can_moderate`, `nowo_blog_kit_can_configure` (frozen per Twig environment in worker mode without reset).

### Fixed

- **`BlogArticlePublishedDoctrineSubscriber`:** a failed flush no longer leaks its pending articles into the next flush (buffer cleared per top-level flush; implements `ResetInterface`).

[1.3.0]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.3.0

## [1.2.0] - 2026-08-28

### Changed

- **Admin blog settings:** split into section routes (`/admin/blog/settings/{listing|cards|index-aside|article|comments}`); `/admin/blog/settings` redirects to listing.
- **`BlogSettingsType`:** optional `section` form option; `listingMode`, `masonryStrategy`, and `heroImageMode` render as `<select>` (`expanded: false`).
- **`BlogKitAdminAccessSubscriber`:** authorize all `admin_blog_settings*` routes via `canConfigure`.
- **Templates:** portable area nav, section tabs, and sectioned settings UI (`_area_nav`, `_settings_section_tabs`, `_nav_tabs`).

### Fixed

- **Demo (symfony8):** install `pdo_mysql` so Compose MySQL `DATABASE_URL` works (REQ-DEMO-011).

### Notes

- Hosts that overrode settings with a custom controller/form for section tabs can remove those overrides and use the bundle routes/form.
- Override Twig templates if you need host-specific admin chrome; form fields come from `BlogSettingsType`.

[1.2.0]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.2.0

## [1.1.7] - 2026-08-24

### Changed

- **Demos:** MySQL env policy in FrankenPHP stack (REQ-DEMO-011).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).
- **Style:** PHP CS Fixer alignment.

### Notes

- **No API or configuration changes** for integrators unless noted above.

[1.1.7]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.1.7

## [1.1.6] - 2026-08-19

Restore **100%** PHP line coverage after the v1.1.5 query-memoization changes.

### Fixed

- **`BlogCatalog`:** cover sidebar tag resolution when no search/tag filters are active (published tag summaries path).

## [1.1.5] - 2026-08-19

Reduce duplicate Doctrine queries on public blog index and detail pages.

### Fixed

- **`BlogArticleRepository`:** memoize tags-by-article lookups per request (`ResetInterface`) so paginated lists and sidebars reuse cached tag rows instead of re-querying overlapping article ids.
- **`BlogTagRepository`:** memoize `findPublishedTagSummaries()` per locale per request.
- **`BlogCatalog`:** sidebar without search/tag filters reuses published tag summaries instead of a heavier filtered SQL query.

## [1.1.3] - 2026-08-19

Restore 100% PHP coverage for `BlogProtection` when no settings row exists yet.

### Fixed

- Test coverage for YAML fallback rate-limit limits when the settings singleton is absent

## [1.1.2] - 2026-08-19

Patch release fixing demo seeding on fresh databases (CI demo smoke).

### Fixed

- `BlogProtection` resolves comment/HTML strategies from YAML when no settings row exists yet, avoiding a nested Doctrine flush while seeding demo articles (`app:load-demo-blog`) with `html.sanitize.strategy: allowlist`

## [1.1.1] - 2026-08-19

Patch release restoring Symfony 7.4 CI matrix compatibility and hardening demo smoke on GitHub Actions.

### Fixed

- Test support user implements `UserInterface::eraseCredentials()` so PHPUnit runs on Symfony 7.4 (the method was removed from the interface in Symfony 8)
- Demo smoke retries longer and falls back to in-container HTTP checks when host port mapping is slow on CI runners

## [1.1.0] - 2026-08-18

Comment protection strategies, object-level publication access, listing YAML defaults, and a Bootstrap-ready FrankenPHP admin chrome.

### Added

- Configurable public-comment **rate-limit strategies**: `none`, `fixed_window` (per IP), `per_ip_article`, `sliding_window`, or a host `service`
- Configurable comment **CAPTCHA strategies**: `none`, `honeypot` (default), `recaptcha_v2`, `recaptcha_v3`, `hcaptcha`, `turnstile`, or a host `service`
- Optional article **HTML sanitizer**: `none` (default), `strip`, `allowlist`, or a host `service` — applied on persist and public render
- Admin settings can override YAML strategies (`inherit` keeps YAML). CAPTCHA secrets stay in YAML only
- YAML `listing.mode` (`paginated` / `infinite`) with admin `inherit` override for the public index
- YAML `listing.masonry` (`strategy`: `masonry` / `grid` / `list`, plus column counts) with admin `inherit` / `0` override
- Object-level admin access for publications: `security.object_access.strategy` `none` / `owner` / host `service`, enforced by `BlogKitAccessDenied` (not Symfony voters)
- FormKit `type_map.entity` prepend so admin article tags (`EntityType`) resolve without a host type map

### Changed

- Demo FrankenPHP admin uses host `admin/layout.html.twig` (Bootstrap 5 + Icons, UiKit flashes) with FormKit Bootstrap profiles and `twig.form_themes` (`bootstrap_5_layout`)
- Admin list tables compose UiKit `card` / `table_wrap` macros so Bootstrap `table-responsive` applies without forking pages

### Security

- Default comment protection: 5 posts / 60s per IP plus a honeypot field
- Public staff replies now require `canModerate()` (not only an authenticated `BlogUserInterface`)
- Optional `owner` object access so editors cannot mutate another author's publications (configure roles still see all)

## [1.0.0] - 2026-08-18

Initial public release of **Blog Kit Bundle** (`nowo-tech/blog-kit-bundle`).

### Added

- Reusable Symfony blog domain: multilingual articles, tags, comments, resources, and settings
- Public index and article pages at `/blog` and `/blog/{slug}`
- Moderated public comments and staff replies
- Admin CRUD for articles, tags, comments, and singleton settings
- Paginated or infinite-scroll listing with configurable asides
- `nowo:blog:sync-hashtags` for LinkedIn-style trailing hashtags
- `BlogArticlePublishedEvent` after an article becomes published
- Canonical `security.access_roles` plus manage / moderate / configure roles, custom checker, and `allow_unauthenticated`
- Admin and public shells: `layout_template`, `public_layout_template`, `css_framework`, `icon_set`, `row_actions_display`
- Semantic public `blog-*` markup and UiKit composition so hosts pick Bootstrap, Tailwind, Foundation, or `custom` without forking pages
- Admin/public `base.html.twig` wrappers that stack CSS/JS with `{{ parent() }}` and nested `nowo_ui_styles` / `nowo_ui_scripts` (REQ-UI-001)
- Native `<dialog>` delete confirms (UiKit `_confirm` + CSRF in the footer) and inline CMS editor
- Vite + pnpm asset pipeline (`blog-kit.js`) for infinite scroll and CollectionType add/remove
- Named Symfony asset package `nowo_blog_kit` (`asset('blog.css', 'nowo_blog_kit')`)
- Optional Doctrine `table_prefix`
- Symfony Flex recipe (including `assets:install` post-install) and FrankenPHP demo (`demo/symfony8`, port `8105`)
- Demo seed command `app:load-demo-blog` and host chrome via `public_layout_template`
- Integrator documentation and Spec Kit baseline

### Security

- Default role guards: `ROLE_ADMIN` (`access_roles` / `configure_roles`), `ROLE_EDITOR` (`manage_roles`), `ROLE_MODERATOR` (`moderate_roles`)
- Symfony Security required by default when `allow_unauthenticated` is `false`
- CSRF-protected admin mutations and public comment forms; deletes go through native confirm dialogs
- Comment bodies escaped in Twig; article HTML documented as trusted-editor `|raw`

[Unreleased]: https://github.com/nowo-tech/BlogKitBundle/compare/v2.1.1...HEAD
[2.1.1]: https://github.com/nowo-tech/BlogKitBundle/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.12.2...v2.0.0
[1.12.2]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.12.1...v1.12.2
[1.12.1]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.12.0...v1.12.1
[1.12.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.8.3...v1.9.0
[1.8.3]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.6.3...v1.7.0
[1.6.3]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.5.3...v1.6.0
[1.5.3]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.4.5...v1.5.0
[1.4.5]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.4.4...v1.4.5
[1.4.4]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.4.3...v1.4.4
[1.4.3]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.4.2...v1.4.3
[1.4.2]: https://github.com/nowo-tech/BlogKitBundle/compare/v1.4.1...v1.4.2
[1.1.3]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.1.3
[1.1.2]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.1.2
[1.1.1]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.1.1
[1.1.0]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.1.0
[1.0.0]: https://github.com/nowo-tech/BlogKitBundle/releases/tag/v1.0.0
