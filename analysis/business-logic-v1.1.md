# Business Logic (v1.1)

> Development of an Android-based Crowdsourced Hyperlocal Utility, Commute, and Hazard Status Platform using Flutter and Supabase for Baybay City

- Allowed Platforms: Android (Flutter primary client), Web (`kaiser-web` Compliance & Consent Portal)

## Project Details

- Company/Startup/Team Name: `Studio402`
- Project Code Name: `kaiser`
- Project Short Code: `kaiser`
- Short Description: Crowdsourced hyperlocal utility, commute, ATM cash, and road hazard status platform for Baybay City with privacy-by-design zone snapping and consensus verification.
- Long Description: Kaiser is an Android-first, offline-capable crowdsourced civic status platform for Baybay City (92 barangay hex cells, VSU campus, transit hubs, bank nodes, and road corridors). Guests and authenticated users view live `status_aggregate` consensus statuses and static `baseline_node` emergency/transit info offline via local SQLite (`updated_at` dirty pull, `archived_at` soft delete). Authenticated users submit 3-tap zone-snapped `raw_signal` reports and 1-tap verifications protected by 24-hour rotating `ephemeral_actor_hash`, density-aware consensus thresholds, category TTL expiration, silent `guideline_strike` enforcement, `system_config` rules, and a Web Compliance & Consent Portal.

## User Levels

| User Level | Description |
| --- | --- |
| A. System Administrator | Maintains `system_config` rows (TTL/threshold rules, rotating HMAC salts), `zone` seeds, and backups. |
| B. Administrator | Manages `baseline_node` reference data, monitors aggregate platform health, and generates compliance reports. |
| C. Moderator | Reviews internal `guideline_strike` anomalies and manages disputed baseline/incident states. |
| D. Contributor | Authenticated Baybay City / VSU user who submits 3-tap zone-snapped `raw_signal` reports, 1-tap verifications, and manages `consent_record` settings. |
| E. Guest | Unauthenticated user who views the interactive Baybay map, `status_aggregate` consensus statuses, and static `baseline_node` reference info offline/online. |

## System Requirements

1. **Authentication:** The app shall authenticate contributors via Google Sign-In (Supabase Auth `account_uuid`) while allowing guests zero-login read access to the map and baseline layer.
2. **Interactive Map & Zero-Ping Baseline Layer:** The app shall bundle a first-install SQLite seed and sync `zone` (`density_tier`: `urban_campus` | `rural`, `hex_resolution` 8) and `baseline_node` (`node_type`: `transit_hub` | `bank_atm` | `road_corridor` | `emergency_contact`) via `updated_at` dirty pull and `archived_at` soft delete (no server FK constraints on offline-synced tables), covering 92 Baybay City barangay hex cells, transit hubs (VSU Upper Main Gate, VSU Lower Market Gate, Baybay Terminal), Poblacion/VSU bank nodes, road corridors, and CDRRMO/LEYECO IV/multicab info.
3. **3-Tap Zone-Snapped Reporting:** Authenticated users shall report via 3 taps — `category` (`utilities`, `commute`, `atm_cash`, `road_hazard`), `status_enum` (`power_out`, `no_water`, `scarce_rides`, `offline_no_cash`, `flooded`, etc.), and Confirmed `zone_uuid` (`action_type`: `report`) — with no free text, snapping raw GPS to the nearest `zone` center on-device before transmission.
4. **Ephemeral Identity & Stale-Ping Guard:** The API shall derive `ephemeral_actor_hash = HMAC-SHA256(daily_rotating_salt, account_uuid)` for `raw_signal` (storing zero `account_uuid` or raw GPS on `raw_signal`), keep `account_uuid` strictly on server-only `guideline_strike` and `consent_record` tables, and acknowledge-and-discard queued offline `raw_signal` rows whose `now() - created_at` already exceeds category TTL on push without extending active consensus.
5. **Consensus State Machine & 1-Tap Verification:** `status_aggregate` rows shall transition `PENDING` → `CONFIRMED` when `confirm_count >= zone.consensus_threshold` (`3` for `urban_campus`, `2` for `rural`), expose `PENDING` only as low-confidence indicators (or hold until confirmed), support 1-tap `action_type` (`confirm` / `back_to_normal`) deduplicated per `(zone_uuid, category, status_enum, action_type, ephemeral_actor_hash)` while live, and transition to `RESOLVED` (`resolved_at`) early when `normal_count >= 2` or `>= 50%` of `confirm_count`.
6. **Automatic TTL Expiration:** `raw_signal` (`expires_at`) and `status_aggregate` (`valid_until`) shall expire and hard-delete `raw_signal` records after 45 min (`commute`), 90 min (`atm_cash`), 4 hr (`utilities`), and 6–12 hr (`road_hazard`); fresh `confirm` signals extend `valid_until`, while `back_to_normal` consensus resolves early.
7. **Silent Abuse Enforcement & Web Compliance Portal:** Server-only `guideline_strike` logs shall apply silent escalating cooldowns (`cooldown_minutes` 15 min to 24 hr, `cooldown_until`) when two reports from the same `account_uuid` in `< 5` min span zones `> 10` km apart or `>= 3` consecutive reports are overturned by `back_to_normal` consensus within 30 min, while `kaiser-web` hosts RA 10173 disclosures, deletion schedules, and revocable `consent_record` rows (`data_resale_consent = false` by default).

## Required Solution Layers

1. Security and privacy by design: Philippine Data Privacy Act (RA 10173) compliance, on-device zone snapping (zero raw GPS storage), TTL hard-deletion of `raw_signal`, 24-hour rotating `ephemeral_actor_hash` (no per-user trails), `zone_density_tier` aggregation thresholds, silent `guideline_strike` enforcement (no public karma/rewards), offline-first `uuid`-native LWW sync (`updated_at`, `archived_at`), and revocable `consent_record` with `data_resale_consent` disabled by default.
2. Out-of-Scope (Deferred to Post-MVP): Free-text comments, photo uploads, public user profiles/leaderboards, and third-party data resale integrations.

## MVP Features and Access

| Feature | Access |
| --- | --- |
| 1. Interactive Baybay Map & `baseline_node` Layer (Zero-Ping SQLite Sync) | A,B,C,D,E |
| 2. 3-Tap Zone-Snapped `raw_signal` Reporting (No Free Text) | A,B,C,D |
| 3. 1-Tap `status_aggregate` Consensus Loop (`confirm` / `back_to_normal`) | A,B,C,D |
| 4. Compliance & Consent Web Portal (`kaiser-web` / `consent_record`) | A,B,C,D,E |
| 5. Hidden Abuse Enforcement (`guideline_strike` & Escalating Cooldowns) | A,B,C |
| 6. Automatic TTL Expiration & `raw_signal` Hard-Delete Scheduler | A,B |
| 7. `zone` Seed, Threshold & Rotating Salt Configuration (`system_config`) | A |
