# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 2.1.1](#to-211)
- [To 2.1.0](#to-210)
- [To 2.0.0](#to-200)
  - [Before you upgrade](#before-you-upgrade)
  - [The private entity manager is the only mode](#the-private-entity-manager-is-the-only-mode)
  - [Removed](#removed)
  - [Private manager only](#private-manager-only)
  - [1.x support](#1x-support)
- [To 1.12.2](#to-1122)
- [To 1.12.1](#to-1121)
  - [The article form tag field is a choice of tag ids](#the-article-form-tag-field-is-a-choice-of-tag-ids)
- [To 1.12.0](#to-1120)
  - [Opt in to the private entity manager now](#opt-in-to-the-private-entity-manager-now)
  - [Reading the probe output as a migration list](#reading-the-probe-output-as-a-migration-list)
  - [Other deprecation notices](#other-deprecation-notices)
  - [Preparing for 2.0](#preparing-for-20)
- [To 1.11.0](#to-1110)
- [To 1.10.0](#to-1100)
  - [Lock conflicts answer 409 with CONFLICT codes](#lock-conflicts-answer-409-with-conflict-codes)
  - [The host entity manager must be clean before a blog write](#the-host-entity-manager-must-be-clean-before-a-blog-write)
  - [Other behaviour changes](#other-behaviour-changes)
- [To 1.9.0](#to-190)
  - [Nothing to do for a standard host](#nothing-to-do-for-a-standard-host)
  - [Deprecations (removed in 2.0)](#deprecations-removed-in-20)
  - [Opting in to the DDD path](#opting-in-to-the-ddd-path)
  - [Moving existing rows to `user_reference: id`](#moving-existing-rows-to-user_reference-id)
  - [Worker mode](#worker-mode)
- [To 1.8.3](#to-183)
- [To 1.8.2](#to-182)
- [To 1.8.1](#to-181)
- [To 1.8.0](#to-180)
  - [CSRF protection is now required at compile time](#csrf-protection-is-now-required-at-compile-time)
- [To 1.7.0](#to-170)
  - [Template contract](#template-contract)
  - [Upgrade steps to the page contract](#upgrade-steps-to-the-page-contract)
  - [Security hardening — behaviour changes](#security-hardening--behaviour-changes)
- [To 1.6.3](#to-163)
- [To 1.6.2](#to-162)
- [To 1.6.1](#to-161)
- [To 1.6.0](#to-160)
- [To 1.5.3](#to-153)
- [To 1.5.2](#to-152)
- [To 1.5.1](#to-151)
- [To 1.5.0](#to-150)
- [To 1.4.5](#to-145)
- [To 1.4.4](#to-144)
- [To 1.4.3](#to-143)
- [To 1.4.2](#to-142)
- [To 1.4.1](#to-141)
- [To 1.4.0](#to-140)
- [To 1.3.1](#to-131)
- [From 1.2.0 to 1.3.0](#from-120-to-130)
- [From 1.1.7 to 1.2.0](#from-117-to-120)
  - [Breaking / behaviour changes](#breaking--behaviour-changes)
  - [Upgrade steps](#upgrade-steps)
- [From 1.1.6 to 1.1.7](#from-116-to-117)
- [1.1.6](#116)
- [1.1.5](#115)
- [1.1.3](#113)
- [1.1.2](#112)
- [1.1.1](#111)
- [1.1.0](#110)
- [1.0.0](#100)
- [Future releases](#future-releases)

## Unreleased

## To 2.1.1

From **2.1.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

## To 2.1.0

From **2.0.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

## To 2.0.0

From **1.12.x**:

```bash
composer require nowo-tech/blog-kit-bundle:^2.0 -W
```

2.0 contains only changes that 1.x announced through deprecation notices: an application that runs the last 1.x
minor without deprecation notices from this bundle upgrades without code changes. After 2.0.0 is released, the 1.x
line receives security fixes for 6 months: fixes rated Moderate and above are backported to the last 1.x minor;
Low ones are fixed in 2.x only.

This section corrects the "Preparing for 2.0" list of 1.12.0 in two places:

- 1.12.0 spoke of "the **four** deprecated port interfaces". There are **three** port interfaces
  (`BlogKitResourceAccessCheckerInterface`, `BlogCommentRateLimiterInterface`, `BlogCommentCaptchaStrategyInterface`),
  plus the event accessor `BlogArticlePublishedEvent::getArticle()`: four removals in all, three of them interfaces.
- 1.12.0 said "nothing else breaks". 2.0 also removes what 1.7 deprecated, with runtime notices and in "To 1.7.0", but
  1.12.0 did not list: the role keys `security.manage_roles` / `moderate_roles` / `configure_roles`, the keys
  `web_ui.css_framework` / `icon_set` / `row_actions_display`, five Twig globals and the two 1.x layout bridges.

There is no schema change and no Composer change: same PHP, Symfony, Doctrine and database ranges;
`nowo-tech/audit-kit-bundle` `^1.1 || ^2.0` and `nowo-tech/transaction-doctrine` `^1.9.1` as in 1.12.

### Before you upgrade

On 1.12, with deprecations logged (Symfony's `php` / `deprecation` log channel, the profiler, PHPUnit's deprecation
report), clear every notice of this bundle. Step 1 is the one that protects your data.

1. **Find the changes of yours that only a blog write saved.** In 1.x without `doctrine.entity_manager`, Blog Kit
   flushed your default entity manager, including every change your application had left pending in it. 2.0 never
   does: such a change is **no longer saved, and nothing fails** — it simply stays pending until your code flushes,
   or is lost at the end of the request. The 1.12 host-flush probe tells you where that happens. While
   `private_entity_manager` is unset (or `false`), right before each flush of your manager by the bundle it triggers,
   once per entity class and per request (or Messenger message, or console command):

   > Your pending changes to App\Entity\Invoice were flushed by NowoBlogKitBundle; 2.0 no longer does.

   Run your test suite and at least one deploy cycle on 1.12 with deprecations logged, then collect the classes:

   ```bash
   grep -ho 'Your pending changes to [^ ]* were flushed by NowoBlogKitBundle' var/log/*.log | sort | uniq -c
   ```

   **Each class named is a change of yours that reached the database only because a blog write flushed your
   manager.** Typical places: a listener of `BlogArticlePublishedEvent`, a port of yours (access policy, rate limiter,
   captcha verifier, user directory), or code that changes one of your entities and then saves a blog admin form, a
   comment or a tag. Make that code `flush()` its own manager (or stop leaving the change pending). **No probe line
   at all** (with the probe running: option unset or `false`) means nothing of yours depended on the bundle's flush.
   Then set `private_entity_manager: true` on 1.12 (the exact 2.0 behaviour) and run your application once more. In
   2.0 that key is a deprecated no-op: remove it after the upgrade.

   The probe cannot see the reverse case, see [Private manager only](#private-manager-only).
2. The 1.12 notices of the option itself: `Not setting "nowo_blog_kit.doctrine.private_entity_manager" is deprecated:
   blog writes flush your default entity manager, including your own pending changes. [...]` and `Setting
   "nowo_blog_kit.doctrine.private_entity_manager" to false is deprecated: the value false is removed in 2.0, [...]`.
   Both disappear once step 1 is done and the key is `true`.
3. The port notices, `The service "App\..." of "nowo_blog_kit.security.object_access.service" implements the
   deprecated Nowo\BlogKitBundle\Security\BlogKitResourceAccessCheckerInterface, removed in 2.0. Implement
   Nowo\BlogKitBundle\Security\BlogKitResourcePolicyInterface instead [...]` (and the same for
   `comments.rate_limit.service` / `BlogCommentRateLimiterInterface` and `comments.captcha.service` /
   `BlogCommentCaptchaStrategyInterface`): implement the 1.9 interface (table in [To 1.9.0](#to-190)); the same key
   takes it. Also move any decorator of the 1.x object access checker (the service id
   `Nowo\BlogKitBundle\Security\BlogKitResourceAccessCheckerInterface`) into your own `BlogKitResourcePolicyInterface`
   service (`security.object_access: { strategy: service, service: <id> }`): 2.0 has no other hook for it, and a
   decorator of the removed id fails the build.
4. `Calling "Nowo\BlogKitBundle\Event\BlogArticlePublishedEvent::getArticle()" is deprecated and the method is removed
   in 2.0 [...]`: read `getArticleId()` / `getArticleSnapshot()`.
5. The 1.7 key notices, `The "manage_roles" option at "nowo_blog_kit.security.manage_roles" is deprecated, use
   "security.roles.manage" instead.` (likewise `moderate_roles`, `configure_roles`) and `The "css_framework" option at
   "nowo_blog_kit.web_ui.css_framework" is deprecated, set "nowo_ui_kit.css_framework" instead.` (likewise `icon_set`,
   `row_actions_display`): move the values to `security.roles.*` and `nowo_ui_kit.*`.
6. The 1.7 layout notice, `The layout "..." does not render the UiKit canonical blocks (nowo_ui_page_header,
   nowo_ui_content, ...); it is wrapped in a deprecated bridge. [...]`: render the canonical blocks in your
   `web_ui.layout_template` / `public_layout_template` (UiKit's one-file `_bridge`, see
   [CONFIGURATION](CONFIGURATION.md)), or set them to `null` to use `nowo_ui_kit.layouts`.
7. Templates of yours that read the Twig globals `nowo_blog_kit_layout`, `nowo_blog_kit_public_layout`,
   `nowo_blog_kit_css_framework`, `nowo_blog_kit_icon_set` or `nowo_blog_kit_row_actions_display` (no runtime notice
   is possible for a global): read `nowo_ui_layout` and `nowo_ui_kit.*` instead.

### The private entity manager is the only mode

| 1.12 setting | 2.0 |
|---|---|
| neither `doctrine.private_entity_manager` nor `doctrine.entity_manager` (the bundle flushed your default manager) | the private entity manager on your default manager's connection, mapping and listeners; same tables; your manager is never flushed, cleared or closed by the bundle |
| `private_entity_manager: true` | the same; the key is a deprecated no-op (notice `The "private_entity_manager" option at "nowo_blog_kit.doctrine" has no effect since 2.0 [...]`): remove it; removed in 3.0 |
| `private_entity_manager: false` | **container build error**: remove the key |
| `entity_manager: <a dedicated manager>` (the DDD option) | unchanged: the bundle uses that manager, no notice |
| `entity_manager: <your default manager's name>` | build error, as in 1.x (the option names a manager the bundle owns): remove it to get the private manager |
| `private_entity_manager: true` + `entity_manager: <name>` | build error, as in 1.12 |

There is no option to keep the 1.x behaviour: no 2.0 setting lets a blog write flush your manager.

### Removed

| Removed | Deprecated since | Replacement |
|---|---|---|
| the mode in which the bundle flushed your entity manager, its two notices (`NowoBlogKitExtension::PRIVATE_ENTITY_MANAGER_UNSET_DEPRECATION` / `_FALSE_DEPRECATION`), the host-flush probe `Doctrine\BlogKitHostFlushReporter` and `Doctrine\BlogKitEntityManagerFactory` (both internal) | 1.12 | the private entity manager (above). `BlogKitTransactionRunner`'s `$hostFlushReporter` argument stays, ignored, until 3.0 |
| the 1.10 `LogicException` "your manager must be clean before a blog write" ([To 1.10.0](#the-host-entity-manager-must-be-clean-before-a-blog-write)) | with the mode above | nothing: the bundle no longer writes through your manager, so your pending changes may stay pending |
| `doctrine.private_entity_manager: false` | 1.12 | remove the key (`true` is a deprecated no-op until 3.0) |
| `Security\BlogKitResourceAccessCheckerInterface` and its service alias | 1.9 | `Security\BlogKitResourcePolicyInterface` (`security.object_access.service`) |
| `Security\RateLimit\BlogCommentRateLimiterInterface` | 1.9 | `Security\RateLimit\BlogCommentRateLimitPolicyInterface` (`comments.rate_limit.service`) |
| `Security\Captcha\BlogCommentCaptchaStrategyInterface` | 1.9 | `Security\Captcha\BlogCommentCaptchaVerifierInterface` (`comments.captcha.service`) |
| `Event\BlogArticlePublishedEvent::getArticle()` | 1.9 | `getArticleId()`, `getArticleSnapshot()` |
| `security.manage_roles`, `security.moderate_roles`, `security.configure_roles` | 1.7 | `security.roles.manage` / `moderate` / `configure` |
| `web_ui.css_framework`, `web_ui.icon_set`, `web_ui.row_actions_display` and their container parameters `nowo_blog_kit.web_ui.*` | 1.7 | `nowo_ui_kit.css_framework` / `icon_set` / `row_actions_display` |
| Twig globals `nowo_blog_kit_layout`, `nowo_blog_kit_public_layout`, `nowo_blog_kit_css_framework`, `nowo_blog_kit_icon_set`, `nowo_blog_kit_row_actions_display` | 1.7 | `nowo_ui_layout`, `nowo_ui_kit.*` |
| layout bridges `@NowoBlogKitBundle/admin/_legacy_layout.html.twig`, `@NowoBlogKitBundle/public/_legacy_layout.html.twig`, `BlogKitPages::LEGACY_ADMIN_BRIDGE` / `LEGACY_PUBLIC_BRIDGE` and the page variables `nowo_blog_kit_legacy_layout`, `nowo_blog_kit_legacy_public_layout`, `nowo_blog_kit_legacy_blocks` | 1.7 | a layout with the UiKit canonical blocks, or `null` |

How the removals fail (never silently):

- A leftover removed key fails the container build and names what to set instead.
- A removed port fails the build, also where Symfony would drop it without a word: a class of yours that still
  implements a removed interface (it can no longer be loaded), an alias or `#[AsAlias]` of a removed id, and an
  `#[AsDecorator]` of one (also with `onInvalid: IGNORE`). A decorator that restricted the 1.x object access checker
  would otherwise silently stop running, which would widen access to the blog administration. The message names the
  service, the removed interface and its replacement.
- A configured layout without the UiKit canonical blocks fails before the first admin or public page renders
  (`LogicException` naming the layout and the option).
- Inside the bundle the built-in checkers, limiters and captcha strategies now implement `@internal` interfaces
  (`Security\Internal\*`); they are not extension points.

Kept (deprecated, no removal announced): the Twig function `nowo_blog_kit_container_class()` (it now always returns
`blog-container`, since its `web_ui.css_framework` input is gone), the always-`false` globals `nowo_blog_kit_can_*`,
and the `BlogKitExtension` constructor arguments of the removed globals (ignored, a non-null
value triggers a notice; removed in 3.0).

### Private manager only

What 1.12's [Opt in to the private entity manager now](#opt-in-to-the-private-entity-manager-now) listed now applies to
every host without a dedicated `doctrine.entity_manager`:

- **Your pending changes are no longer flushed by the bundle.** A change of yours that was only stored because a blog
  write flushed your manager is no longer stored: typically in a listener of `BlogArticlePublishedEvent`, a port of
  yours, or code that changes an entity and then saves a blog admin form, a comment or a tag. That code must flush
  (commit) its own change. The 1.12 probe lines (step 1 above) are the list of such classes. A port of yours whose
  correctness depended on the bundle's flush (one that only changed a managed row) must commit its own change.
- **The reverse is not reported by any probe:** host code that loads a blog row through the bundle's repository
  services (`BlogArticleRepository`, `$yourManager->getRepository(BlogArticle::class)`, which read through the private
  manager), changes it and flushes its own manager saves nothing: the private manager drops it at the end of the
  request, message or command with only a warning. Change blog rows through the bundle's services, or through
  `nowo_blog_kit.entity_manager` and flush that.
- Do not `persist()` or `flush()` blog entities through your manager. A comment your manager loaded
  (`$yourManager->find(BlogComment::class, $id)`) and handed to `BlogCommentManager` (approve, reject, delete, staff
  reply) is re-loaded by id in the private manager, never inserted again; one whose row is gone fails with a
  `LogicException`. Your manager's copy is not updated: read the row again if you need its new state.
- An entity of yours with a to-one association to a blog entity (for example `Page::$article`) must point at an object
  of your manager: `$yourManager->getReference(BlogArticle::class, $id)` (or an entity your manager loaded), never one
  returned by the bundle's repositories or services ("A new entity was found through the relationship").
- Your user entity assigned to a blog row (author, moderator, AuditKit's blame) is stored as a reference to the same
  row; a user that has no identifier yet (persisted but not flushed) fails the blog write with a `LogicException`
  ("save (flush) your user before the blog writes for it"), before anything is written.
- Listeners of `BlogArticlePublishedEvent` and of Doctrine events receive blog entities of the private manager: read
  them, do not persist, remove or flush them through your manager.
- The connection is shared: a transaction you open around a blog write includes it (savepoint), and your rollback
  undoes it.
- A failed blog write closes only the private manager (replaced on the next use); your manager stays open. The private
  manager is dropped at every request, Messenger message and console command boundary and at `kernel.reset`
  (FrankenPHP worker mode with the kernel reset off included).

### 1.x support

The 1.x line receives security fixes for 6 months after 2.0.0: Moderate and above are backported to the last 1.x
minor (1.12) as a patch release; Low ones are fixed in 2.x only, with the advice to upgrade. Advisories name both
lines ([SECURITY](../.github/SECURITY.md)).

## To 1.12.2

From **1.12.1**:

```bash
composer update nowo-tech/blog-kit-bundle
```

## To 1.12.1

From **1.12.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

### The article form tag field is a choice of tag ids

`BlogArticleType::tags` is a `ChoiceType` of tag ids (labels `Name (slug)`) instead of an `EntityType`, so it works in a
kept-alive kernel with the blog's manager cleared between requests. The submitted values (tag ids), the rendered
`<select multiple>` and the stored tags are unchanged. Only a host customisation aimed at `EntityType` no longer reaches
this field: a form type extension for `EntityType`, a FormKit `field_types.entity` override, or code reading the
field's `class` / `query_builder` options. Target `ChoiceType`, or the `tags` field by name, instead. The FormKit
`type_map.entity` prepend is kept.

## To 1.12.0

From **1.11.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

No schema change, nothing to do to keep the current behaviour. This is the last 1.x minor before 2.0: it tells you at
runtime about every default that 2.0 changes, and lets you switch to the 2.0 behaviour now.

### Opt in to the private entity manager now

Without `doctrine.entity_manager`, Blog Kit writes through your default entity manager: an admin save, a comment or the
hashtag command flushes it, **including the changes your application left pending in it**. 2.0 always writes through a
private entity manager instead. While the option is unset, the container build triggers:

> Since nowo-tech/blog-kit-bundle 1.12.0: Not setting "nowo_blog_kit.doctrine.private_entity_manager" is deprecated: blog writes flush your default entity manager, including your own pending changes. 2.0 always writes through a private entity manager on the same connection and tables, which never flushes them. Opt in now with "nowo_blog_kit: { doctrine: { private_entity_manager: true } }" (see UPGRADING.md "To 1.12.0").

Opt in:

```yaml
nowo_blog_kit:
    doctrine:
        private_entity_manager: true
```

That is all: the private manager is created on your default manager's connection, mapping and event listeners, so the
tables, the migrations and your Doctrine listeners stay as they are. Blog writes then never flush, clear, close or reset
your manager, and a failed blog write closes only the private one (it is replaced on the next use). In a FrankenPHP worker
with the kernel reset off it is dropped at every request, Messenger message and console command. Your user entity stays
the author of articles and comments (`user_reference: entity`): the bundle stores a reference to the same row.

What changes for you once you opt in:

- a change you make to one of your entities and expected a blog write to save is no longer saved by it: flush your
  manager yourself (the probe below lists these cases);
- a blog entity you load through your own manager (`$yourManager->find(BlogArticle::class, $id)`) is not the instance
  the bundle writes; use the bundle's repositories (also returned by `$yourManager->getRepository(BlogArticle::class)`).
- change blog entities only through the bundle's services, or through the `nowo_blog_kit.entity_manager` service (and
  flush that one): a blog entity loaded from the bundle's repositories belongs to the private manager, so editing it and
  calling `$yourManager->flush()` saves nothing (only a warning is logged);
- an entity of yours pointing at a blog entity (a to-one association such as `Page::$article`) must hold a reference of
  your own manager, `$yourManager->getReference(BlogArticle::class, $id)`, not the instance the bundle's repositories
  return: your manager does not know that instance and would take it for a new entity ("A new entity was found through
  the relationship").

`private_entity_manager: false` keeps the 1.x behaviour, with its own notice: the value `false` is **removed in 2.0**.
`doctrine.entity_manager: <name>` (a manager dedicated to the blog, see "To 1.9.0") stays the DDD option in 2.0, triggers
no notice and cannot be combined with `private_entity_manager: true`.

### Reading the probe output as a migration list

While the bundle still flushes your manager (option unset or `false`), it inspects it right before each of its flushes.
For each of your entity classes with pending changes it triggers, once per class and per request (or message, or
command):

> Your pending changes to App\Entity\Invoice were flushed by NowoBlogKitBundle; 2.0 no longer does.

Run your test suite and a deploy cycle with deprecations logged, then collect these lines: each class named is a place
where your code relies on a blog write to save its own changes. Add your own `flush()` there (or stop leaving the change
pending), then opt in. No line at all means you can opt in without other changes. The probe only reads: it never
flushes, clears or resets anything, and a failure inside it is logged and never breaks the write.

### Other deprecation notices

What 1.9.0 announced for 2.0 now also triggers a runtime notice:

- a host port service implementing only `Security\BlogKitResourceAccessCheckerInterface`,
  `Security\RateLimit\BlogCommentRateLimiterInterface` or `Security\Captcha\BlogCommentCaptchaStrategyInterface`
  (once, when the service is built): implement its twin (table in "To 1.9.0"), the same key takes it;
- `BlogArticlePublishedEvent::getArticle()` (per call): use `getArticleId()` or `getArticleSnapshot()`.

### Preparing for 2.0

2.0 contains only the deprecations announced in 1.x: the private entity manager becomes the only mode without
`doctrine.entity_manager` (`private_entity_manager: false` is removed), and the four deprecated port interfaces and
`BlogArticlePublishedEvent::getArticle()` are removed. Nothing else breaks. A host with no 1.12 deprecation left upgrades
without changes. After 2.0 is tagged, the 1.x line gets 6 months of security support: Moderate and higher fixes are
backported to the last 1.x minor.

This amends "To 1.9.0": the 2.0 default is the zero-config private manager on your default connection, not
`doctrine.entity_manager` (which needs a second manager in your Doctrine configuration).

## To 1.11.0

From **1.10.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

Two schema changes (REQ-RUNTIME-003 rule 4). **Deploy order: run the migration first, then deploy the code.** Both
columns are backward compatible (a column with a default, a nullable column, unique indexes that allow NULLs), so the old
code keeps working on the migrated schema; the new code selects the new columns, so on an unmigrated database every
blog page that reads the settings or the comments fails. Generate and run a migration (`doctrine:migrations:diff`, then `migrate`), or
`doctrine:schema:update --force` in development:

- `content_blog_settings.singleton_key VARCHAR(16) NOT NULL DEFAULT 'main'` with the unique index
  `uniq_blog_settings_singleton`. **Delete the extra settings rows first** (before 1.11 two first requests could each
  insert one; every read used the lowest id), or the unique index cannot be created:

  ```sql
  -- MySQL / MariaDB
  DELETE s FROM content_blog_settings s JOIN (SELECT MIN(id) AS keep_id FROM content_blog_settings) k ON s.id > k.keep_id;
  -- PostgreSQL / SQLite
  DELETE FROM content_blog_settings WHERE id > (SELECT MIN(id) FROM content_blog_settings);
  ```

  (With a table prefix, use your table name.) The kept row is the one the bundle already read.
- `content_blog_comment.submit_key VARCHAR(64) NULL` with the unique index `uniq_blog_comment_submit_key`. Existing
  comments keep `NULL` (no guard).

`doctrine.mapping_type: xml` hosts get the same columns from the shipped XML mapping. No configuration change. The public
comment form gets a hidden `submitToken` field: if you render the form field by field, render the rest of the form too
(the default template does), or double submits are not detected (the comment is still stored).

## To 1.10.0

From **1.9.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

From **1.9.0**:

```bash
composer update nowo-tech/blog-kit-bundle nowo-tech/transaction-doctrine
```

No configuration change is required. See [CONCURRENCY](CONCURRENCY.md).

### Lock conflicts answer 409 with CONFLICT codes

A deadlock, lock wait timeout or serialization failure of a Blog Kit route was a 500. It now answers **409** +
`Retry-After` + `CONFLICT_001` (nothing committed) or **409** without `Retry-After` + `CONFLICT_002` (part of the request
committed), with `X-Conflict-Code`. The body is nowo-tech/transaction-doctrine's conflict answer (JSON with `code` for
JSON / XHR requests, else the "try again" page). Only the bundle's own controllers are answered; your routes are not.

- A load balancer that retries on 503 only: `nowo_blog_kit.conflict_response.status: 503`.
- Your error page instead of the platform page: `conflict_response.error_page: true`.
- Unique violations are not conflicts: the admin forms show "slug taken" (or "changed meanwhile") instead of a 500.

### The host entity manager must be clean before a blog write

On your default entity manager (no `doctrine.entity_manager`), the bundle's services now write through
`DoctrineTransactionRunner::forHostEntityManager()`. It throws **`LogicException`** when your manager has pending
changes (a `persist()`, a `remove()`, an edited entity not flushed yet) when `BlogCommentManager` (create, reply,
approve, reject, delete), `BlogTagRegistry::syncDefinitions()` or `nowo:blog:sync-hashtags` starts a write: a failed
unit would otherwise discard your work. Flush (or clear) your own changes before you call them. The bundle's controllers
and the admin forms are not affected (the admin forms save what they bound in one transaction of the connection).

### Other behaviour changes

- `BlogArticlePublishedEvent` of a bundle write is dispatched after the unit commits (before: at `postFlush`).
- `nowo:blog:sync-hashtags` commits per article; the admin staff reply and the approval of its pending parent are one
  transaction (`createStaffReply(..., approvePendingParent: true)`).
- The services and the admin controllers gain an optional last constructor argument
  `?BlogKitTransactionRunner $transactionRunner`; without it (direct instantiation) they flush as in 1.9.

## To 1.9.0

From **1.8.3**:

```bash
composer update nowo-tech/blog-kit-bundle
```

Target **1.9.0** (minor; REQ-ARCH-001 and REQ-RUNTIME-002). Every change is additive: without new configuration the
bundle behaves as in 1.8.3. See [ARCHITECTURE](ARCHITECTURE.md).

### Nothing to do for a standard host

Attribute mapping, the relation to `user_class`, your default entity manager and the 1.x ports keep working unchanged.
The admin "updated by" column now renders through `nowo_blog_kit_user_label(item.updatedBy)` (same output: the user
identifier); a template override that prints `item.updatedBy.userIdentifier` keeps working in the entity mode.

### Deprecations (removed in 2.0)

| Deprecated | Replacement |
|---|---|
| `Security\BlogKitResourceAccessCheckerInterface` (entities) | `Security\BlogKitResourcePolicyInterface` (snapshots) |
| `Security\RateLimit\BlogCommentRateLimiterInterface` (`Request`, entity) | `Security\RateLimit\BlogCommentRateLimitPolicyInterface` (`BlogCommentRequestContext`, `BlogArticleSnapshot` → `BlogCommentRateLimitDecision`) |
| `Security\Captcha\BlogCommentCaptchaStrategyInterface` (`FormBuilderInterface`) | `Security\Captcha\BlogCommentCaptchaVerifierInterface` (`widget()`, `verify(BlogCommentRequestContext)`) |
| `BlogArticlePublishedEvent::getArticle()` | `getArticleId()`, `getArticleSnapshot()` |

The same configuration keys (`security.object_access.service`, `comments.rate_limit.service`, `comments.captcha.service`)
take either interface; a service that implements neither now fails the container build. In 2.0 the private entity
manager (`doctrine.entity_manager`) becomes the default (the bundle will no longer flush your manager).

### Opting in to the DDD path

```yaml
doctrine:
    orm:
        entity_managers:
            default: { mappings: { App: { type: xml, dir: '%kernel.project_dir%/config/doctrine', prefix: App\Domain } } }
            blog: { connection: default }   # no mappings: the bundle maps its entities there

nowo_blog_kit:
    user_directory: App\Infrastructure\Blog\BlogUserLabels   # optional
    doctrine:
        entity_manager: blog
        mapping_type: xml
        user_reference: id
```

- `doctrine.entity_manager` must name a manager that is not your default one and maps nothing else; the bundle maps its
  entities there, flushes only it and clears it between requests, messages and commands. It needs
  `user_reference: id`.
- `mapping_type: xml` uses `src/Resources/config/doctrine-xml` (identical metadata).
- `user_reference: id` stores user ids in `created_by_id`, `updated_by_id`, `staff_author_id` and `moderated_by_id`
  (string, 128, indexed, no foreign key, binary NO PAD collation on MySQL / MariaDB). Generate a migration after
  switching.

### Moving existing rows to `user_reference: id`

Switching an existing database from the entity mode changes the column type of the four user columns from your user
primary key to a string. A numeric or UUID primary key converts as is. Before the `ALTER`, check that no two users
would collide once compared as bytes, and that no value has edge spaces or invisible characters (REQ-SEC-006 item 9;
`TRIM`, `DISTINCT`, `LOWER` and `COLLATE …_ai_ci` fold too, so compare with `HEX()` / `CAST(… AS BINARY)`):

```sql
-- MySQL / MariaDB: ids that differ only by case, accents or trailing spaces under the old collation
SELECT CAST(created_by_id AS BINARY) AS id_bytes, COUNT(*) FROM content_blog_article
 WHERE created_by_id IS NOT NULL GROUP BY CAST(created_by_id AS BINARY);
SELECT created_by_id, HEX(created_by_id) FROM content_blog_article
 WHERE created_by_id <> TRIM(created_by_id) OR created_by_id REGEXP '[[:cntrl:]]';
-- repeat for updated_by_id, and content_blog_comment.staff_author_id / moderated_by_id
```

Then drop the foreign keys of those columns and change them (the migration Doctrine generates does it; MySQL 8.0.17+):

```sql
ALTER TABLE content_blog_article
  MODIFY created_by_id VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin DEFAULT NULL,
  MODIFY updated_by_id VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin DEFAULT NULL;
ALTER TABLE content_blog_comment
  MODIFY staff_author_id VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin DEFAULT NULL,
  MODIFY moderated_by_id VARCHAR(128) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin DEFAULT NULL;
```

Use `utf8mb4_nopad_bin` on MariaDB. A value the bundle cannot keep exactly (edge spaces, invisible characters, more
than 128 characters) reads back as an `UnreadableBlogUserRef`: the article keeps an owner that nobody matches, so only
users with the configure role can edit it (audit ON-M1). Fix such values before switching.

The collation is chosen from the version the live server reports when the Doctrine metadata is built; the configured
`server_version` only selects the DBAL platform, so a value without a patch number (`8`, `8.0`) is harmless. When the
metadata is built with no database reachable (for example `cache:warmup` during an image build), the server version
cannot be read: the bundle falls back to `utf8mb4_bin` (PAD SPACE), logs a warning, and that mapping stays in the
metadata cache. Warm the cache with the database reachable, or clear the metadata cache before generating the
migration, so the columns get `utf8mb4_0900_bin`.

**Owner access (all modes).** In the id mode a signed-in user whose id cannot be kept exactly now gets HTTP 403 on
every admin route that writes articles, tags or settings, and any article flush made as that user is refused (the
manager is then closed, as after any failed flush), instead of saving an article without owner.
The `owner` listing gate that refuses such ids applies in the id mode only; the entity mode lists by your user's
primary key exactly as in 1.8.

### Worker mode

No action. The bundle now also empties its memos at Messenger and console boundaries, and (with
`doctrine.entity_manager`) clears its own manager at every outermost boundary. Your own managers are still yours to
clear in a kept-alive worker without the services resetter (REQ-RUNTIME-002 rule 7); see
[FRANKENPHP-WORKER-AUDIT](FRANKENPHP-WORKER-AUDIT.md).

## To 1.8.3

From **1.8.2**:

```bash
composer update nowo-tech/blog-kit-bundle
```

- No configuration change. Reading the blog settings for the first time (empty `content_blog_settings` table) no longer flushes your entity manager: pending changes of your own entities stay pending until your code flushes them. If your code relied on a blog page render to flush them, flush explicitly.

## To 1.8.2

From **1.8.1**:

```bash
composer update nowo-tech/blog-kit-bundle
```

From **1.8.1**: no action if your `config/routes` imports `@NowoBlogKitBundle/Resources/config/routing.yaml` (see [INSTALLATION](INSTALLATION.md)). If the blog pages appeared on Symfony >= 7.3 without that import (only through `controllers: { resource: routing.controllers }`), add the import now: the bundle routes are opt-in and no longer registered by `routing.controllers`.

## To 1.8.1

From **1.8.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

## To 1.8.0

From **1.7.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

### CSRF protection is now required at compile time

The container no longer compiles when NowoBlogKitBundle is enabled without form CSRF protection: you get a `LogicException` ("require CSRF protection"). Standard Flex hosts (`symfony/security-csrf` installed, `framework.csrf_protection` enabled, `framework.form.csrf_protection` not disabled) need no change. Otherwise run `composer require symfony/security-csrf` and enable `framework.csrf_protection: true` — also in the `test` environment of functional suites that boot the bundle.

## To 1.7.0

From **1.6.3**:

```bash
composer update nowo-tech/blog-kit-bundle
```

From **1.6.3**:

```bash
composer update nowo-tech/blog-kit-bundle nowo-tech/ui-kit-bundle
```

The admin and public pages move to the UiKit page contract (REQ-UI-003); UiKit **2.15.3** or later is required.

### Template contract

| 1.6 | Now |
| --- | --- |
| Pages extend `admin/base.html.twig` → `web_ui.layout_template` (block `admin`) | Admin pages extend `@NowoUiKit/page/list`, `page/form` or `page/settings` → `nowo_ui_kit.layouts.admin` (or `web_ui.layout_template`) |
| Public pages extend `public/base.html.twig` → `web_ui.public_layout_template` (block `body`) | Unique pages on `nowo_ui_kit.layouts.guest` (or `web_ui.public_layout_template`): `nowo_ui_page_header`, `nowo_ui_content` |
| Content block `admin` / `body`, `title`, `stylesheets`, `javascripts` | Canonical blocks `nowo_ui_document_title`, `nowo_ui_head`, `nowo_ui_styles`, `nowo_ui_navigation`, `nowo_ui_page_header`, `nowo_ui_flashes`, `nowo_ui_content`, `nowo_ui_modals`, `nowo_ui_scripts` |
| Bundle data in page markup | Data blocks `nowo_ui_list_row` (lists), `nowo_ui_form_body` (forms), `nowo_ui_settings_section` (settings); view model `page` |
| `admin/_pagination`, `_delete_confirm`, `_csrf_action_form`, `_row_actions`, `_list_filters`, `_nav_tabs`, `_area_nav`, `_settings_section_tabs`, `_audit_table_*`, `admin/_form` | Removed: UiKit partials (`pagination`, `confirm`, `action`, `list_filters`, `tabs`), `admin/_audit_cells.html.twig`, `admin/_form_body.html.twig` |
| `admin/_modal_form.html.twig`: `<dialog class="nowo-ui-modal">` | UiKit `dialog` partial, same `#blog-kit-cms-modal` id, `cms-locale` tabs and form id |

1.x variables stay in the page context (`page_title`, `items`, `pagination`, `filters`, `filter_form`, `delete_forms`,
`action_forms`, `reply_forms`, `form`, `edit_section`, …) for host templates.

### Upgrade steps to the page contract

1. **Layouts.** Point `nowo_ui_kit.layouts.admin` / `guest` at layouts that render the UiKit canonical blocks (the
   `@NowoUiKit/layout/_bridge.html.twig` one-file bridge on top of your base layout, see
   [CONFIGURATION](CONFIGURATION.md#examples)) and drop `web_ui.layout_template` / `public_layout_template` (or point
   them at those layouts). Until then a 1.x layout still works through a deprecated bridge (`admin` / `body` block),
   and the former defaults `@NowoBlogKitBundle/admin/layout.html.twig` / `public/layout.html.twig` mean the UiKit layouts.
2. **CSS stack.** Move `web_ui.css_framework` / `icon_set` / `row_actions_display` to `nowo_ui_kit` (deprecated; still
   copied when UiKit has no value).
3. **Roles.** Rename `security.manage_roles` / `moderate_roles` / `configure_roles` to
   `security.roles.manage` / `moderate` / `configure` (the old keys are mapped, deprecated).
4. **Overrides.** Delete application copies of the removed partials and of `admin/*` pages under
   `templates/bundles/NowoBlogKitBundle/`; theme UiKit once (`nowo_ui_kit.theme`, scaffold overrides under
   `templates/bundles/NowoUiKitBundle/`) or use `web_ui.templates.<page>` with a data-block override
   ([TEMPLATES](TEMPLATES.md#per-page-overrides)).
5. **Form classes.** The prepended FormKit `blog_kit` profile no longer adds `form-control` / `mb-2`: Bootstrap hosts
   get them from `bootstrap_5_layout.html.twig` in `twig.form_themes` (or set them in `nowo_form_kit.profiles.blog_kit`).
6. **Twig globals.** Stop reading `nowo_blog_kit_layout`, `nowo_blog_kit_public_layout`,
   `nowo_blog_kit_css_framework`, `nowo_blog_kit_icon_set`, `nowo_blog_kit_row_actions_display` and
   `nowo_blog_kit_container_class()` (deprecated; the CSS / icon globals are `null` unless the deprecated keys are set).
7. `php bin/console cache:clear` and `assets:install`.

### Security hardening — behaviour changes

1. **Empty role lists deny.** `security.roles.manage` / `moderate` / `configure: []` (or `*_roles: []`) used to grant
   that capability to **everyone, anonymous included**. They now grant nothing (only `access_roles` then). If you
   relied on an empty list, list the roles explicitly. With `access_roles` and every `roles.*` empty the container
   no longer compiles (use `allow_unauthenticated: true` only for a trusted demo).
2. **`html.sanitize.strategy: strip` outputs escaped text.** Entities are no longer decoded into the `|raw` body: a
   body like `a &lt; b` renders as the text `a < b`. Stored bodies are re-escaped on render; no migration needed.
3. **`service` strategies need a service id.** `comments.rate_limit`, `comments.captcha` or `html.sanitize` with
   `strategy: service` and no `service` now fail at compile time (they used to disable the protection).
4. **`doctrine.table_prefix` now also prefixes the join table and the native SQL.** With a prefix configured, the
   article / tag join table becomes `<prefix>content_blog_article_tag` and the public listings read the prefixed
   tables (they used to read the unprefixed ones). **Migration:** generate a migration
   (`doctrine:migrations:diff`) and rename the join table instead of letting Doctrine drop / recreate it, e.g.
   `ALTER TABLE content_blog_article_tag RENAME TO tenant_a_content_blog_article_tag;` (MySQL / SQLite /
   PostgreSQL). Without a prefix nothing changes.
5. **Moderation queue paginated** (`web_ui.page_size`, `?page=`); comment action forms use one CSRF token id per
   action (`blog_comment_approve|reject|delete`) — host templates that build these forms themselves must use them.
6. **Admin guard by controller class.** The comment action routes now require `canModerate()` (they required
   `canManage()`); routes of the bundle controllers are guarded whatever their name.
7. **Smaller changes:** the inline CMS update redirects to the article page (not to the `Referer`); public comments
   answer 404 when `show_comments` is off; staff replies are signed with `comments.staff_name` (default `Team`) or
   `BlogStaffDisplayNameInterface::getBlogDisplayName()` instead of the e-mail local part; article slugs must match
   `[a-z0-9]+(-[a-z0-9]+)*` and the LinkedIn URL must be http(s); the deprecated `nowo_blog_kit_can_*` Twig globals
   are always `false` (use the `nowo_blog_kit_can_*()` functions); IPv6 commenters share the rate limit of their /64.

## To 1.6.3

From **1.6.2**:

```bash
composer update nowo-tech/blog-kit-bundle
```

## To 1.6.2

From **1.6.1**:

```bash
composer update nowo-tech/blog-kit-bundle
```

## To 1.6.1

From **1.6.0**:

```bash
composer update nowo-tech/blog-kit-bundle
```

Only if your application **extends `AbstractBlogFormType`** with its own constructor: `setBlogLocales()` was removed;
pass the optional `BlogLocales` as the third constructor argument instead:

```php
public function __construct(FormOptionsMerger $merger, FormTypeMap $map, ?BlogLocales $blogLocales = null)
{
    parent::__construct($merger, $map, $blogLocales);
}
```

Autowired subclasses without a constructor need no change. Optionally route the bundle logs (channel `app`, context
`bundle: blog_kit`) — see [SECURITY.md](SECURITY.md#logging).

## To 1.6.0

From **1.5.3**:

```bash
composer update nowo-tech/blog-kit-bundle
```

From **1.5.3**:

```bash
composer update nowo-tech/blog-kit-bundle nowo-tech/form-kit-bundle nowo-tech/ui-kit-bundle -W
```

Requires **FormKit ^2.13** and **UiKit ^2.5.1** (UiKit 1.x dropped). The admin translation tabs now come from FormKit
`locale_tabs` rendered through UiKit's `locale_tabs` partial.

What hosts may notice:

- **Removed partial:** `@NowoBlogKitBundle/admin/_locale_tabs.html.twig`. Delete any override in
  `templates/bundles/NowoBlogKitBundle/admin/_locale_tabs.html.twig`; customise the tabs with UiKit theme slots
  (`tabs`, `tab`, `tab_active`, `tab_panel`) or `theme.partials.locale_tabs` instead. Overrides of `admin/_form.html.twig`
  / `admin/_modal_form.html.twig` that include the old partial must include
  `@NowoFormKitBundle/form/_locale_tabs.html.twig` (see [TEMPLATES](TEMPLATES.md)).
- **Changed DOM ids / classes:** tab buttons `locale-tab-<locale>` → `tab-locale-<locale>`, panels
  `locale-panel-<locale>` → `tab-locale-<locale>-panel` (modal: `cms-locale-tab-<locale>` → `tab-cms-locale-<locale>`,
  `cms-locale-panel-<locale>` → `tab-cms-locale-<locale>-panel`); the root is `#locale` / `#cms-locale`
  (`[data-nowo-ui-locale-tabs]`). The `admin-locale-tabs*` classes and the `is-active` class are gone: style
  `.nowo-ui-locale-tabs*` or the theme slots, select the open tab with `[aria-selected="true"]`. `data-nowo-ui-tab-id`
  values are now `<tabs id>-<locale>` (were the bare locale). E2E selectors based on the old ids must be updated.
- **JavaScript:** nothing to add or remove. `nowo-ui-tabs.js` still drives the tabs (now loaded via UiKit's `scripts`
  partial from `admin/base.html.twig`); hosts that mount editors in the panels listen to `nowo-ui:tabs:change`
  (`event.detail.panel`). Without JavaScript every locale renders as a stacked fieldset.
- **Translation key removed:** `admin.locale_tabs.label` (the tab list label now comes from FormKit / UiKit
  `locale_tabs.label`).
- The default-locale panel no longer adds `required` to optional fields.

## To 1.5.3

From **1.5.2**:

```bash
composer update nowo-tech/blog-kit-bundle
```

## To 1.5.2

From **1.5.1** — Twig coding-standard cleanup; twig-lint in CI

```bash
composer update nowo-tech/blog-kit-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.5.1

From **1.5.0** — real fr/de/it/nl/pt translations

```bash
composer update nowo-tech/blog-kit-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.5.0

From **1.4.5** — no raw translation keys in admin and public forms, localized tag labels

```bash
composer update nowo-tech/blog-kit-bundle
```

- Blog kit form types no longer render FormKit's convention `{form}.{field}.help` / `.placeholder` keys implicitly (they were untranslated and appeared verbatim). If your app translated any of those keys in its own `NowoBlogKitBundle` catalogue and wants them back, override the form type (or use a form type extension) to pass `help` / `placeholder` explicitly. No action needed otherwise.

## To 1.4.5

From **1.4.4** — duplicate blog.scss removed from public assets; vitest 4.

```bash
composer update nowo-tech/blog-kit-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.4.4

From **1.4.3** — security - https-only embed iframes, CAPTCHA hostname/action checks.

```bash
composer update nowo-tech/blog-kit-bundle
```

- **Embeds:** stored article iframes with `http://`, protocol-relative (`//…`) or otherwise non-`https` YouTube/Vimeo URLs are now dropped by the `allowlist` sanitizer. Switch them to `https://`.
- **Remote CAPTCHA:** the siteverify `hostname` must match the request host. Behind a reverse proxy, configure `framework.trusted_proxies` / `trusted_headers` so `Request::getHost()` is the public host. Provider test keys that report a fixed hostname (e.g. reCAPTCHA `testkey.google.com`) now fail verification. reCAPTCHA v3 tokens must use the `blog_comment` action (the bundled script already does).

## To 1.4.3

From **1.4.2** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/blog-kit-bundle
```

- No breaking changes. No application upgrade steps.

## To 1.4.2

From **1.4.1** — `allowlist` HTML sanitizer security fix and dependency updates.

```bash
composer update nowo-tech/blog-kit-bundle
```

- No breaking changes. **No application upgrade steps.**
- With `html.sanitize.strategy: allowlist`, `script` / `style` / `template` / `svg` / `math` / `object` / `embed` / `meta` / `link` / `base` (and other raw-text elements) are now removed together with their content, and children of other disallowed wrappers are sanitized. Article bodies saved before this release are re-sanitized on public render; re-save them if you also want the stored HTML cleaned.

## To 1.4.1

From **1.4.0** — maintainers npm lockfile only. **No application upgrade steps.**

```bash
composer update nowo-tech/blog-kit-bundle
```

## To 1.4.0

From **1.3.1** — default HTML sanitize allowlist; Doctrine `SortDirection`; demo e2e.

```bash
composer update nowo-tech/blog-kit-bundle
php bin/console cache:clear
```

- Default `html.sanitize.strategy` is **`allowlist`** (was `none`). Hosts that need unsanitized editor HTML must set `strategy: none` explicitly (trusted editors only).
- Ensure `doctrine/orm` is `^3.7` (SortDirection).

## To 1.3.1

From **1.3.0** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/blog-kit-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

This document describes how to upgrade **Blog Kit Bundle** between released versions.

## From 1.2.0 to 1.3.0

No breaking changes.

```bash
composer update nowo-tech/blog-kit-bundle
```

1. **Twig globals `nowo_blog_kit_can_manage`, `nowo_blog_kit_can_moderate`, `nowo_blog_kit_can_configure` are deprecated.** In template overrides, replace `{% if nowo_blog_kit_can_moderate %}` with `{% if nowo_blog_kit_can_moderate() %}` (same for `_manage` / `_configure`). The globals keep the first user's value for the lifetime of a FrankenPHP/RoadRunner worker when `services_resetter` does not run.
2. **Optional:** tune `nowo_blog_kit.comments.captcha.timeout_seconds` (default `5.0`, previous hard-coded value).
3. Host listeners of `BlogArticlePublishedEvent` no longer receive events for articles whose flush failed earlier in the same worker.
4. Under FrankenPHP worker with kernel not reset between requests, clear the Doctrine identity map between requests in the host app if you need stale-entity safety beyond the bundle's closed-manager recovery (see [`FRANKENPHP-WORKER-AUDIT.md`](FRANKENPHP-WORKER-AUDIT.md)).

## From 1.1.7 to 1.2.0

### Breaking / behaviour changes

- **`admin_blog_settings` (GET)** redirects to `admin_blog_settings_listing`. There is no longer a single-page POST on `/admin/blog/settings`.
- New routes: `admin_blog_settings_listing`, `_cards`, `_index_aside`, `_article`, `_comments`.
- **`BlogSettingsType`:** `listingMode`, `masonryStrategy`, and `heroImageMode` are selects (not radio groups). Pass `section` (`listing`|`cards`|`index-aside`|`article`|`comments`) to build one tab; omit for the full form (BC for tests/API).

### Upgrade steps

```bash
composer update nowo-tech/blog-kit-bundle
```

1. Remove host overrides that duplicated sectioned settings (`HostBlogSettingsController`, custom section form) if present.
2. Clear router/Twig cache and smoke-test `/admin/blog/settings`.
3. If you styled radio lists for listing/masonry choices, switch CSS to select widgets.

## From 1.1.6 to 1.1.7

No breaking changes. **No application upgrade steps.**

```bash
composer update nowo-tech/blog-kit-bundle
```

## 1.1.6

Patch release restoring CI coverage gate. **No integrator upgrade steps.**

```bash
composer update nowo-tech/blog-kit-bundle
```

## 1.1.5

Patch release reducing duplicate Doctrine queries on public blog pages. **No integrator upgrade steps.**

```bash
composer update nowo-tech/blog-kit-bundle
```

## 1.1.3

Patch release with no schema, configuration, or API changes. Upgrade with:

```bash
composer update nowo-tech/blog-kit-bundle
```

## 1.1.2

Patch release with no schema, configuration, or API changes. Upgrade with:

```bash
composer update nowo-tech/blog-kit-bundle
```

## 1.1.1

Patch release with no schema, configuration, or API changes. Upgrade with:

```bash
composer update nowo-tech/blog-kit-bundle
```

## 1.1.0

Schema: `content_blog_settings` gains `comment_rate_limit_strategy`, `comment_rate_limit_limit`, `comment_rate_limit_interval_seconds`, `comment_captcha_strategy`, `html_sanitize_strategy`, and `masonry_strategy` (defaults `inherit` / `0`). Column defaults for `masonry_columns_*` become `0` (YAML inherit). `listing_mode` default becomes `inherit` (YAML `listing.mode`). Run Doctrine schema update.

New YAML keys:

```yaml
nowo_blog_kit:
    security:
        object_access:
            strategy: none           # none | owner | service
            service: null
    listing:
        mode: paginated          # paginated | infinite
        masonry:
            strategy: masonry    # masonry | grid | list
            columns_mobile: 1    # 1–2
            columns_tablet: 2    # 1–2
            columns_desktop: 2   # 1–3
    comments:
        rate_limit:
            strategy: fixed_window   # none | fixed_window | per_ip_article | sliding_window | service
            limit: 5                 # 0 disables
            interval_seconds: 60
            service: null
        captcha:
            strategy: honeypot       # none | honeypot | recaptcha_v2 | recaptcha_v3 | hcaptcha | turnstile | service
            site_key: ''
            secret_key: ''
            min_score: 0.5
            honeypot_field: website
            service: null
    html:
        sanitize:
            strategy: none           # none | strip | allowlist | service
            service: null
```

Defaults enable a honeypot and a per-IP fixed window (5 / 60s). Set `comments.rate_limit.strategy: none` and `comments.captcha.strategy: none` to restore the previous open form. CAPTCHA provider keys must stay in YAML, not in the settings admin.

New settings rows inherit `listing.mode` and `listing.masonry` from YAML (`paginated` + `masonry` by default). Existing `listing_mode=paginated` rows keep numbered pages until changed in admin. Existing masonry column values (`1`/`2`/`2`) keep overriding YAML until set to `0`.

Staff replies on the public article now require `canModerate()`.

New YAML `security.object_access` (`none` default). Set `strategy: owner` so editors only manage publications they created (`createdBy`). `canConfigure()` still sees every row. For custom rules implement `BlogKitResourceAccessCheckerInterface` and set `strategy: service`. This is the bundle access layer (`BlogKitAccessDenied`), not a Symfony Security voter. Roles are unchanged.

The extension prepends FormKit `type_map.entity` → `Symfony\Bridge\Doctrine\Form\Type\EntityType` so article tag fields resolve. You can still override `nowo_form_kit.type_map` in the host. Bootstrap 5 hosts should register `twig.form_themes` (`@NowoFormKitBundle/form/static_blocks.html.twig` then `bootstrap_5_layout.html.twig`) and load framework CSS / Bootstrap Icons in `web_ui.layout_template`. See the FrankenPHP demo under `demo/symfony8/`.

## 1.0.0

This is the first public release of `nowo-tech/blog-kit-bundle`. There is no earlier tagged upgrade path.

Install it with:

```bash
composer require nowo-tech/blog-kit-bundle
composer require twig/extra-bundle twig/string-extra
```

Then:

1. Register the bundle and its dependencies if Flex does not do it for you. Require `nowo-tech/ui-kit-bundle` **^1.5**.
2. Import `config/routes/nowo_blog_kit.yaml`.
3. Set `user_class` to your host user entity that implements `BlogUserInterface`.
4. Apply the Doctrine schema changes.
5. Configure Security for `/admin/blog` (`access_control` plus bundle `security.*` roles).
6. Run `php bin/console assets:install` and load files with `asset('…', 'nowo_blog_kit')`.
7. Point `web_ui.layout_template` / `public_layout_template` at the project layouts. Keep `stylesheets` / `javascripts` blocks so `{{ parent() }}` stacking works. Prefer nested `nowo_ui_styles` / `nowo_ui_scripts` for extra assets.
8. Set `web_ui.css_framework` to match the host (`bootstrap5` default), plus `icon_set` and `row_actions_display` if needed.
9. Do not restore raw `<form>` / `<input>` or `window.confirm` in template overrides. Deletes use native `<dialog>` confirms with POST + CSRF.

If you ran an untagged snapshot that defaulted `css_framework` to `tailwind`, set `web_ui.css_framework` explicitly or accept the `bootstrap5` default.

See [INSTALLATION.md](INSTALLATION.md), [CONFIGURATION.md](CONFIGURATION.md), and [USAGE.md](USAGE.md).

## Future releases

Breaking changes and migration notes will be listed here under a new version heading.
