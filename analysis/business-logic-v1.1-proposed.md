# Business Logic (v1.1 Proposed Revisions)

> Development of an Android-based Crowdsourced Hyperlocal Utility, Commute, and Hazard Status Platform using Flutter and Supabase for Baybay City

## Positioning & Subsection Strengthening

- **Project Details:** Frame **Zero-Ping Utility** as the primary day-one hook (offline Baybay emergency numbers, bank hours, transit hubs, and multicab routes work with zero active reporters, solving cold-start) paired with **RA 10173 privacy-by-design** (zone snapping, no raw GPS, no public karma).
- **User Levels:** Clarify that `Moderator` (C), `Administrator` (B), and `System Administrator` (A) operate through `kaiser-api` admin endpoints/SQL—no separate mobile moderation UI in MVP.

## Gaps Identified in v1.0 & Proposed MVP Additions

1. **Authentication vs. Ephemeral Actor Separation:**
   - **Gap:** `v1.0` specifies Google Sign-In and `ephemeral_actor_hash`, but does not define how `guideline_strike` and `consent_record` link to an account without exposing movement trails.
   - **Proposal:** Keep `account_uuid` (`auth.users` / Google Sign-In) strictly server-side for `consent_record` and `guideline_strike`, while `raw_signal` stores only `ephemeral_actor_hash = HMAC-SHA256(daily_rotating_salt, account_uuid)` so raw signals cannot be joined across days or exposed on public endpoints.

2. **Offline Queuing & Stale-Ping Guard:**
   - **Gap:** Offline-first clients can queue a 3-tap report while disconnected, then sync it hours later after the real-world condition or TTL window has already passed.
   - **Proposal:** Stamp `created_at` on-device at tap time; if `now() - created_at` exceeds the category TTL on push, `kaiser-api` acknowledges and discards the expired `raw_signal` without extending active consensus.

3. **Consensus State Machine & Hysteresis:**
   - **Gap:** `v1.0` defines `CONFIRMED` (`>= 3` urban/campus, `>= 2` rural) and "Back to Normal", but leaves `PENDING` visibility and conflicting votes undefined.
   - **Proposal:** Expose `PENDING` aggregates only as subtle low-confidence indicators (or hold until threshold), transition to `RESOLVED` early when `normal_count >= 2` (or `>= 50%` of `confirm_count`), and deduplicate votes per `(zone_uuid, category, status_enum, action_type, ephemeral_actor_hash)` while live.

4. **Impossible Cross-City Jump & Contradicted-Ping Rules:**
   - **Gap:** Silent cooldowns (15 min to 24 hr) need concrete trigger thresholds to avoid false-positive strikes.
   - **Proposal:** Trigger a `guideline_strike` only when (a) two reports from the same `account_uuid` in `< 5` minutes span zones `> 10` km apart, or (b) `>= 3` consecutive reports are overturned by `back_to_normal` consensus within 30 minutes.

5. **Zero-Ping Utility, Baseline Sync & Locked Status Enums:**
   - **Gap:** Pre-seeded 92 barangay hex cells, transit hubs, banks, and emergency numbers need offline updates without app-store releases, and `status_enum` values need a fixed MVP set.
   - **Proposal:** Sync `zone` and `baseline_node` tables via `updated_at` dirty pull and `archived_at` soft delete over a bundled first-install SQLite seed, and lock a small fixed `status_enum` catalog per category (`utilities`, `commute`, `atm_cash`, `road_hazard`) for fast MVP delivery.

6. **Out-of-Scope (Deferred to Post-MVP):**
   - Free-text comments, photo uploads, push notification alerts, in-app admin/moderation dashboards, public user profiles/leaderboards, and third-party data resale integrations (`data_resale_consent` remains `false` by default).
