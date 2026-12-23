# NOTES

## What changed and why

**The feature:** each campaign now defines a maximum number of vouchers a single user may redeem within it (`max_redemptions_per_user`, default `2` for all existing campaigns). A redemption beyond that limit is rejected with a clear reason, the same way every other redemption failure in this service already works.

The full implementation plan — including the alternatives considered and why each was rejected — lives in [`voucher-service/docs/PER_USER_REDEMPTION_LIMIT_PLAN.md`](voucher-service/docs/PER_USER_REDEMPTION_LIMIT_PLAN.md). Summary of the actual changes, commit by commit:

- **`Add max_redemptions_per_user to campaign`** — added the limit as a plain `int` column on `campaign` (`schema.sql`, `data.sql`, `Campaign.java`), seeded to `2` for all three existing campaigns. Modeled as a property of the campaign, the same way `total_stock` already is — no new table needed for a single integer.

- **`Add RedemptionRepository.countByCampaignIdAndUserId`** — one new Spring Data derived-query method. The existing `redemption` table already stores `campaign_id` + `user_id` per redemption, so counting a user's redemptions in a campaign is just a `COUNT` query away — no new tracking mechanism, no new invariant to keep in sync.

- **`Enforce per-user redemption limit in VoucherService.redeem`** — one guard clause added to the existing chain of checks in `redeem()`, right after the stock check and before any state mutation. Follows the method's own established pattern exactly (`RedeemResponse.fail("short, no-period reason")`), so the new failure mode looks identical to every existing one from the caller's point of view.

- **`Add tests for per-user redemption limit`** — two tests added to `VoucherServiceTest`, reusing existing seed data rather than introducing new fixtures: `user-99` already has 2 redemption records on campaign 1 in the seed data, which conveniently sits right at the default limit — a free "already over the limit" test case with zero setup. A second test uses a fresh user against campaign 2 to confirm the happy path (redeeming up to the limit still works).

- **`Expose maxRedemptionsPerUser in campaign stats`** — added the limit to the `CampaignStats` DTO/`CampaignStatsService`, so a client can discover a campaign's limit via `GET /campaigns/{id}/stats` instead of needing to read source or hit the limit to find out what it is. Purely additive, no existing field changed.

**Two deliberate decisions worth calling out explicitly:**

1. **A voided voucher's redemption still counts toward the user's limit.** The `redemption` table is treated as an immutable historical ledger (count rows, no join to `voucher.status`). This also matches the seed data as shipped: `user-99`'s second redemption (`RAYA-0005`) was later voided, and the data still reads as "2 redemptions" either way.
2. **No `@Transactional` was added to `redeem()`.** The method has never had one — not even around the existing stock decrement — so adding it now for just the new check would be unrelated hardening bundled into a feature change. The new check shares the exact same pre-existing check-then-act race as the stock check. See "Noticed but did not change" below, and the "Known gaps & bugs" section of the plan doc for the full list.

## Noticed but did not change

1. VoucherService.redeem() has no transaction boundary or locking mechanism. Two simultaneous requests could both pass the stock or per-user limit checks before either request updates the database. I left this unchanged to follow the existing implementation pattern, but it should be addressed before relying on the service under concurrent production traffic.

2. The existing schema does not enforce foreign key relationships or uniqueness on voucher codes. These constraints would help protect data integrity and prevent inconsistent records. I left the schema's existing design unchanged because they are not directly required for this feature.

## What I'd do next with another day

Replace the in-memory H2 database with a shared relational database and introduce a proper schema migration strategy for managing changes across environments.

## Reflection

**What did I get wrong first, and how did I notice?**
My initial thinking was to determine a user's redemption count through the voucher records, using the voucher's redeemedBy and status fields.

After tracing the existing data model, I realised the Redemption entity already stores both campaignId and userId. This made it a more direct and reliable source for counting redemptions within a specific campaign.

I changed the approach to use a Spring Data derived query (countByCampaignIdAndUserId), avoiding unnecessary filtering logic and keeping the implementation consistent with the existing repository structure.

**Which AI suggestion did I reject, and why?**
One suggestion was to introduce @Transactional to the redemption method to improve transaction safety.

I decided not to include it in this change because the existing redemption method already performs stock validation and state updates without a transaction boundary.

Adding transaction handling only for the new per-user check would leave the existing stock handling with the same underlying concurrency concerns while expanding the scope of this feature.

I chose to keep the implementation consistent with the existing codebase, document the limitation, and identify transaction and concurrency handling as a separate improvement.

I would still consider this necessary before using the service in a concurrent production environment.

**What took the longest?**
Understanding the existing redemption flow and deciding where to enforce the new business rule took the longest.

I spent time tracing how campaigns, vouchers and redemption records relate to each other, particularly determining which existing entity should be used as the source of truth for counting a user's redemptions.


