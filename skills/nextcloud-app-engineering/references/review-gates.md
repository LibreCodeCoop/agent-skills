<!-- SPDX-FileCopyrightText: 2026 LibreCode Coop and contributors -->
<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->

# Engineering gates and negative test scenarios

Apply relevant gates and explain omissions. Run unit and real integration checks; neither replaces the other. The cases below generalize recurrent failure patterns without requiring a private project or transplanting its business logic.

## Foundation and native conventions

- Verify app ID, namespace, Nextcloud and derived PHP range, build/install path, license, auth/public surfaces and supported database engines.
- Check every new commentable source for SPDX metadata; JSON/generated/binary exceptions use narrow REUSE annotations. Run `reuse lint`.
- Verify native attributes on supported versions, no duplicate route definitions, OCS API contract, official extraction and generated-type drift check. A generated file alone is not proof; regenerate and test HTTP.
- Verify source Vue/TypeScript, generated JS/CSS, native UI components/icons, styles, indentation, l10n extraction and alternate locale. Run source lint, typecheck, build and browser smoke.
- Inspect root, development-tool and isolated production dependency manifests/locks, scoped namespace and release contents. Test conflicting versions and both load orders. Check PHP range against the actual Nextcloud matrix; no redundant compatibility restrictions.
- Establish independent PHP lint/static/test, frontend lint/type/test/build, DB migration, browser and dependency checks. Apply the [shared CI contract](compatibility-and-ci.md): compare registered templates/patches and actual commands, prove the declared server/runtime and DB matrix, verify optional app versions and mandatory job execution. Test install on existing Nextcloud without new runtime services unless approved.

## Database and scalability

- Install and migrate on SQLite, MariaDB, MySQL and PostgreSQL where supported. MySQL and MariaDB share a Nextcloud driver but are distinct server engines; prove the actual engine, not merely a mysql driver label. Oracle is conditional on an explicit support scope and available enterprise environment. Distinguish legitimate engine-specific types/defaults from missing columns, indexes, nullability or constraints. Test upgrades from the oldest supported schema, not only fresh installs.
- Check 0, 1, 100, 101, 250, 501 and realistic larger datasets. A batch size must not silently truncate a complete result; use bounded keyset/continuation scans with explicit product limits.
- Filter by authorization before counting/searching/paginating. Use aggregate queries instead of fetching entire tables for counts; measure query count and memory, including N+1 risk.

## Concurrency and background work

- Race two submissions with the same idempotency key; prevent duplicates without swallowing unrelated uniqueness errors. Test distinct authorized actors do not block each other.
- Test accepted and rejected requests before/at/after rate-limit boundaries. Enforce check-then-insert/rate limiting atomically with server or database enforcement.
- Simulate a worker crash after an external side effect but before checkpoint. Define at-least-once versus at-most-once, stable event IDs and idempotent consumers; do not promise exactly-once across a crash window.
- Test interrupted uploads, retry and cancellation without duplicate persisted data.

## Browser and security

- Start request A, then B; finish B first and A last: B must remain selected. Navigate away during a request and verify stale responses cannot overwrite the new view. Remove timers, overlays and listeners.
- Test anonymous vs authenticated, administrator vs delegated reviewer, included/excluded groups, disabled app and absent optional integrations. Public client calls must not reveal private content, user lists or admin settings.
- Deny tampered IDs, invalid states, oversized attachments, disallowed destinations and abuse server-side. Where relevant, test HMAC validity, replay/time window, per-actor rate limits, token scope and cross-user isolation.
- Verify secrets, raw paths, private names and document contents are absent from metadata, logs and outbound drafts; require consent and redaction before external screenshot transmission. Never treat hidden UI as authorization.
- Prefer documented OCP; isolate internal APIs if unavoidable and pin a real test against each supported version. Exercise the real page template, route and event lifecycle, not a moving upstream mock.

## CI and release

- Inspect actual results on the combined SHA; missing, failed, cancelled or unauthorized skipped mandatory jobs block a pass. Require nonempty coverage artifacts and confirm publishing, if required, is not a false-green upload.
- Select meaningful mutation targets based on permission, state, concurrency and validation risks, not only a trivial sanitizer. Do not invent coverage targets; establish a measured baseline.
- Verify redacted UI evidence, installation, user/admin/integration documentation, privacy and licenses. Mark untested checks explicitly; distinguish review-ready, merge-ready and blocked.
