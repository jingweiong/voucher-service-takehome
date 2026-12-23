# Plan: Per-User Redemption Limit

## Context

`BRIEF.md` asks for one feature: each campaign must define a max number of vouchers a single user may redeem within it, and redemption attempts beyond that limit must be rejected with a clear reason. Default for existing campaigns is `2`.

The codebase is a small layered Spring Boot app:
`VoucherController` → `VoucherService` → `{Voucher,Campaign,Redemption}Repository` (Spring Data JPA, H2, seeded via `schema.sql`/`data.sql`).

Key existing facts that shape the design:
- `Redemption` (`model/Redemption.java`) already stores `campaignId` + `userId` per redemption — it's the natural source of truth for "how many times has this user redeemed in this campaign," no new table needed.
- `VoucherService.redeem()` (`service/VoucherService.java:34`) is a straight chain of guard clauses, each returning `RedeemResponse.fail("...")` with a short, no-period message — e.g. `"Voucher already redeemed"`, `"Campaign out of stock"`. The new check must follow this exact pattern.
- Repositories use Spring Data derived query methods only (e.g. `findByCampaignId`), no `@Query` or custom impls anywhere — stay consistent.
- There is currently **no `@Transactional` anywhere** in the service layer, including around the existing stock decrement (a pre-existing read-then-write race). **Decision: leave this untouched.** Do not add `@Transactional` as part of this change — match the existing code exactly, and let the new check share the same pre-existing race characteristics as the stock check. This is a known limitation to call out in NOTES.md / the screen recording, not fixed here.
- **Decision: a voided voucher's redemption still counts** toward the user's limit. The `redemption` table is treated as an immutable historical ledger — counting rows only, no join to `voucher.status`. This also matches the seed data as-is: `user-99` already has 2 `redemption` rows on campaign 1 (one later voided), so with the default limit of 2, `user-99` is already at the limit on campaign 1 — a useful, zero-setup test fixture.

## Recommended approach & why it fits this codebase

**The approach, in one sentence:** store the limit as a plain `int` column on `campaign` (default `2`), count existing `Redemption` rows for `(campaignId, userId)` via one new derived-query repository method, and add a single guard clause to `VoucherService.redeem()` — no new table, no new framework, no transaction changes.

**Why this shape, over the alternatives considered:**

| Option | Verdict | Reasoning |
|---|---|---|
| Add `max_redemptions_per_user` to `campaign` | **Chosen** | The limit is a property of the campaign, exactly like `total_stock`. One column, one entity field — mirrors how `totalStock`/`remainingStock` already live on `Campaign`. A separate "campaign rules" or "campaign config" table would be over-engineering for a single int. |
| Count via `RedemptionRepository` (new `countByCampaignIdAndUserId`) | **Chosen** | `Redemption` already has exactly the two columns needed (`campaignId`, `userId`) and the repo already exposes derived-query methods in this exact shape (`findByCampaignId`, `findByVoucherId`). Adding one more `countBy...` method is zero new concepts. |
| Count via `Voucher.redeemedBy` instead | Rejected | Would require filtering by `campaignId` *and* `status = REDEEMED` *and* `redeemedBy`, i.e. a derived query with 3 conditions, or a custom `@Query` — the codebase has neither pattern today. `Redemption` is simpler and already the audit trail `CampaignStatsService` leans on. |
| Enforce via a DB constraint (e.g. trigger/check) | Rejected | H2 + JPA here has zero DB-side business logic today (`schema.sql` is structure only). Introducing a trigger would be the first of its kind in the codebase and disproportionate to a take-home-sized feature. |
| New `UserRedemptionCount` summary/counter table, incremented on redeem | Rejected | Would need to be kept in sync with `Redemption` on every write (and on void, if void ever becomes "give the slot back") — two sources of truth for one fact. `Redemption` rows are already written on every successful redemption, so counting them is free correctness, not a new invariant to maintain. |
| Add `@Transactional` to `redeem()` now | Rejected (user decision) | Matches "add per-user limit" scope only — the method has never been transactional, not even for the stock decrement, so adding it now would be an unrelated hardening change bundled into a feature PR. Left as a called-out, pre-existing limitation instead (see Phase 3). |
| Exclude voided redemptions from the count | Rejected (user decision) | Would require joining to `voucher.status` inside the count query, adding a condition the repo pattern doesn't otherwise use, and it silently changes what the existing seed data means. Treating `Redemption` as an append-only ledger is simpler and leaves the seed data's existing meaning intact. |

**Why this suits *this* codebase specifically:**
- It's purely additive: one new column, one new repository method, one new `if` block. Every existing file keeps its current shape; no file changes its layering role (controllers stay thin, services stay the only place with business rules, repositories stay derived-query-only).
- It follows the file's own precedent for fail messages (`RedeemResponse.fail("short, no-period reason")`) instead of introducing a new error-handling mechanism (e.g. exceptions, `ResponseEntity` status codes) that nothing else in the controller layer uses.
- It doesn't touch `AuditClient`, `CampaignStatsService`, or either controller — the feature is fully expressible inside the one service method that already owns all redemption business rules.
- It keeps the project's existing, known rough edges (no transactions, field-injection in `VoucherService`, mixed constructor/field injection across the codebase) exactly as they are, rather than fixing unrelated things opportunistically — appropriate for a scoped, reviewable, "add one feature" change.

## Phase 0 — Save this plan into the repo

**Objective:** Keep this plan as a durable, reviewable reference alongside the code it describes, since `BRIEF.md` itself already lives in the repo root.

**Tasks:**
- Write this document as `voucher-service/docs/PER_USER_REDEMPTION_LIMIT_PLAN.md` (create the `docs/` folder).

**Files:**
- `voucher-service/docs/PER_USER_REDEMPTION_LIMIT_PLAN.md` (new)

**Expected outcome:** The plan, including the rationale/tradeoffs table above, is committed as part of the feature's history — useful for `NOTES.md` later and for anyone reviewing the diff to see *why*, not just *what*.

---

## Phase 1 — Schema & model: add the per-campaign limit field

**Objective:** Campaigns can define a max redemptions-per-user value, defaulting to 2 for existing data.

**Tasks:**
- `schema.sql`: add `max_redemptions_per_user INT NOT NULL DEFAULT 2` to the `campaign` table definition.
- `data.sql`: explicitly add the column value (`2`) to all 3 existing campaign insert rows, matching the file's existing style of listing every column explicitly rather than relying on the DB default.
- `model/Campaign.java`: add `private int maxRedemptionsPerUser;` with `@Column(name = "max_redemptions_per_user")`, plus getter/setter, following the exact style of the other fields in this class.

**Files:**
- `voucher-service/src/main/resources/schema.sql`
- `voucher-service/src/main/resources/data.sql`
- `voucher-service/src/main/java/com/prizm/campaign/model/Campaign.java`

**Technical decisions already made:** default value `2` lives both as a SQL `DEFAULT` (safety net) and is spelled out explicitly in `data.sql` (consistency with existing seed style).

**Expected outcome:** App boots with every seeded campaign carrying `maxRedemptionsPerUser = 2`; no behavior change yet (field unused).

**Things you might miss:**
- H2 reloads `schema.sql`/`data.sql` fresh on every boot (per README), so no migration tooling is needed — don't reach for Flyway/Liquibase, it'd be disproportionate.
- If you add any other seed campaigns later, remember the new column is required in the INSERT.

---

## Phase 2 — Repository: count a user's redemptions in a campaign

**Objective:** A single, idiomatic query to get how many times a given user has redeemed in a given campaign.

**Tasks:**
- Add `long countByCampaignIdAndUserId(Long campaignId, String userId);` to `RedemptionRepository`, as a Spring Data derived method — same style as the existing `findByVoucherId`/`findByCampaignId`.

**Files:**
- `voucher-service/src/main/java/com/prizm/campaign/repository/RedemptionRepository.java`

**Technical decision already made:** query `Redemption` (not `Voucher.redeemedBy`), since it's already scoped by both `campaignId` and `userId` and is the pattern `CampaignStatsService` already leans on for redemption history.

**Expected outcome:** A compilable, unused-so-far repository method, no runtime behavior change.

**Things you might miss:** Spring Data derived query naming is strict — `CampaignIdAndUserId` must match the entity's field names (`campaignId`, `userId`) exactly or it fails at startup, not at call time.

---

## Phase 3 — Service: enforce the limit in `redeem()`

**Objective:** Reject redemption attempts once a user has hit their campaign's limit, with a clear failure reason.

**Tasks:**
- In `VoucherService.redeem()`, after the existing `"Campaign out of stock"` check and before mutating voucher/campaign state, add:
  ```java
  long userRedemptions = redemptionRepository.countByCampaignIdAndUserId(campaign.getId(), userId);
  if (userRedemptions >= campaign.getMaxRedemptionsPerUser()) {
      return RedeemResponse.fail("User has reached the redemption limit for this campaign");
  }
  ```
- No controller change needed — `VoucherController.redeem()` already passes `userId` through unchanged.

**Files:**
- `voucher-service/src/main/java/com/prizm/campaign/service/VoucherService.java`

**Technical decision already made:** check ordering — voucher existence/status → campaign active → stock available → **user limit** → perform redemption. This is a read-only check with no side effects, so ordering only affects which message a borderline caller sees first; placing it last (right before mutation) keeps all the "can this redemption happen at all" resource checks grouped before the new user-specific check.

**Expected outcome:** `redeem()` rejects with a clear message once a user's count reaches the campaign's limit; all existing failure paths unchanged.

**Things you might miss:**
- This check reads `Redemption` rows that only exist *after* a successful past redemption — so it only prevents future over-redemption, it doesn't retroactively fix any already-over-limit state in the data (there isn't any here, but worth knowing).
- Because there's no `@Transactional` (by decision), two concurrent requests from the same user at `count == limit - 1` could both pass the check and both succeed, pushing the user one over the limit — same class of race as the existing stock check. Don't silently fix this; it's intentionally left as a known, pre-existing-pattern limitation to discuss in NOTES.md / the screen recording (ties directly into the brief's "3 instances behind a load balancer" question).

---

## Phase 4 — Tests

**Objective:** Prove the limit is enforced, using the existing test's style and the seed data's built-in fixture.

**Tasks:** Add to `VoucherServiceTest` (same `@SpringBootTest` + `assertEquals` style, no mocking):
1. `redeemBeyondPerUserLimitFails` — `user-99` redeeming a fresh active voucher in campaign 1 (e.g. `RAYA-0001`) fails, since `user-99` already has 2 `redemption` rows on campaign 1 and the default limit is 2. Assert `"FAILED"` and check the message.
2. `redeemUpToPerUserLimitSucceedsThenFails` — a fresh user id (e.g. `user-5`) redeeming twice in campaign 2 (`MRDK-0001`, `MRDK-0002`, limit 2) succeeds both times, and (if stock allowed a third) a third would fail — campaign 2 only has 2 vouchers total so this doubles as a natural boundary test.

**Files:**
- `voucher-service/src/test/java/com/prizm/campaign/VoucherServiceTest.java`

**Technical decision:** reuse existing seed data/users rather than inserting new fixtures — keeps tests consistent with the current file's approach (no `@BeforeEach` setup, no test-specific data).

**Expected outcome:** `./gradlew test` passes, covering both the "already over limit" and "fresh user within limit" cases.

**Things you might miss:**
- Each `@Test` method in a `@SpringBootTest` here shares the same H2 instance/state across the test run (no visible transactional rollback annotation in the existing test) — pick voucher codes/users per test carefully so tests don't interfere with each other (e.g. don't reuse `user-99` across two tests, and don't redeem the same voucher code twice across tests).
- Campaign 3 is inactive with 0 stock — not useful for this feature's tests, campaigns 1 and 2 are the only viable fixtures.

---

## Execution style

Implement one phase at a time. After each phase: show the exact diff for that phase, then run the relevant checks before moving to the next phase (`./gradlew test` once Phase 4 exists; for Phases 1–3, at minimum a compile/boot check since there's no test coverage yet). Do not proceed to the next phase until the current one's changes have been shown.

## Verification

1. `./gradlew test` — run the full suite including the two new cases.
2. `./gradlew bootRun`, then manually:
   - `POST /vouchers/RAYA-0001/redeem?userId=user-99` → expect `FAILED`, limit message (user-99 already at 2/2 on campaign 1).
   - `POST /vouchers/MRDK-0001/redeem?userId=user-5` → `OK`; `POST /vouchers/MRDK-0002/redeem?userId=user-5` → `OK` (now 2/2 on campaign 2).
   - `GET /campaigns/2/stats` → confirm `remainingStock` dropped accordingly, nothing else broke.

---

## Known gaps & bugs

Found while implementing this feature. None of the pre-existing ones were introduced by this change; they're listed here to carry into `NOTES.md` ("noticed but deliberately did not change") and the screen recording.

### Critical — correctness / data-integrity

1. **Multi-instance deployment would use separate, unshared databases.** `application.yml:7` — `jdbc:h2:mem:campaigndb` is an in-memory DB, one per JVM. Behind a load balancer with 3 instances, each instance has its own copy of campaigns/vouchers/redemptions. The same voucher code could be redeemed successfully on all 3 instances independently — stock, redemption history, and the per-user limit would all diverge per instance. This is the headline answer to "what would break with 3 instances behind a load balancer" — bigger than any in-process race, since there's no shared state at all.

2. **Double-redemption race on the same voucher (pre-existing).** `VoucherService.java:36-67` — no `@Transactional`, no optimistic locking (`@Version`), no `SELECT ... FOR UPDATE`. Two concurrent requests for the *same* voucher code can both read `status == ACTIVE` before either writes, both pass every check, both save `REDEEMED`, both decrement stock, both insert a `Redemption` row. One voucher redeemed twice, stock double-decremented (can go negative). Worse than the per-user-limit race this feature adds, and predates it.

3. **Orphaned-voucher crash path.** `VoucherService.java:49` and `CampaignStatsService.java:30` — `campaignRepository.findById(...).get()` throws unchecked `NoSuchElementException` if a voucher references a campaign ID with no matching row. Nothing in `schema.sql` enforces that FK, so it's reachable with bad data. Unlike every other failure path, this bypasses the `RedeemResponse.fail(...)` contract and surfaces as a raw 500.

### High — schema gaps

4. **No foreign key constraints.** `schema.sql` — `voucher.campaign_id`, `redemption.voucher_id`, `redemption.campaign_id` are plain `BIGINT`, nothing enforces referential integrity at the DB level. Feeds directly into #3.

5. **No uniqueness constraint on `voucher.code`.** `schema.sql:14-21` — `VoucherRepository.findByCode` (a single-result derived query) would throw `IncorrectResultSizeDataAccessException` if duplicate codes ever existed, since nothing prevents inserting two rows with the same code.

### Medium — security / operational

6. **Hardcoded secret and internal URL in source.** `AuditClient.java:16-17` — `API_KEY` and `AUDIT_URL` are compiled into the jar, not externalized to config/secrets manager.

7. **`RestTemplate` has no timeout configured.** `AuditClient.java:19` — `new RestTemplate()` with defaults means a slow/hung audit endpoint can block the request thread indefinitely. The try/catch around the call only guards against a thrown exception, not a hang.

8. **No auth/authorization on `userId`.** `VoucherController.java:16-19` — `userId` is a caller-supplied query param with zero validation (not even non-blank), and no normalization (case-sensitive match), so the per-user limit is trivially bypassable by varying the string.

9. **Audit failures are logged with no context.** `VoucherService.java:76-80` — `log.error("audit call failed")` drops the voucher code, user, and the exception itself (`e` is caught but never logged).

### Lower — performance / code quality

10. **N+1 query pattern.** `CampaignStatsService.java:37-40` — one `findByVoucherId` query per voucher in the campaign, inside a loop.

11. **Status as magic strings, not an enum.** `"ACTIVE"`/`"REDEEMED"`/`"VOID"` repeated across `VoucherService`, `CampaignStatsService`, and `Voucher.java`'s own comment. Typo-prone.

12. **Inconsistent DI style.** Field `@Autowired` in `VoucherService`/`VoucherController`, constructor injection in `CampaignStatsService`/`CampaignController`. Not a bug — this plan followed each file's existing local style rather than unifying it.

### Specific to this feature

13. **No `@Transactional` on `redeem()` (by decision)** — the new per-user check shares bug #2's class of race: two concurrent requests from the same user at `count == limit - 1` can both pass and both succeed, pushing the user one over. Left unfixed to match the existing code exactly (see Phase 3).

14. **Voided redemptions still count toward the limit (by decision)** — a user can't "get back" a slot by having a voucher voided. Simple and consistent with treating `Redemption` as an immutable ledger, but worth confirming it matches the intended business rule.

15. **The limit isn't exposed anywhere in the API** — `CampaignStats` doesn't include `maxRedemptionsPerUser`, so a caller can't discover the limit short of reading source or hitting it. Not required by the brief; a natural "what I'd do next."
