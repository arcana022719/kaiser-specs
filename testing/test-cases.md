# Kaiser Test Cases (`TC-001` – `TC-056`)

## TS-01: Authentication & Access Control

### Google Sign-In & Session Lifecycle (UC-A)
- **TC-001:** Valid Google Sign-In creates authenticated session (`account_uuid`) and loads Baybay City map.
- **TC-002:** Returning contributor retains valid session across app restart.
- **TC-003:** Sign-out clears local session token and returns user to sign-in screen.
- **TC-004:** Role-based access restricts Contributor from Admin/Moderator endpoints (HTTP 403).

### Guest Zero-Login Map Access (UC-a)
- **TC-005:** Guest taps "Continue as Guest" and views Baybay City map and baseline layer without signing in.
- **TC-006:** Guest attempting 3-tap reporting or 1-tap verification is prompted to sign in with Google.

### Authentication Error Handling (UC-b)
- **TC-007:** Cancelled Google Sign-In prompt displays clear authentication error without crashing.
- **TC-008:** Network failure during Google Sign-In displays retryable error message.

## TS-02: Interactive Map & Offline Baseline

### Live Consensus Status Pins (UC-C, UC-f)
- **TC-009:** Map renders all 92 Baybay City barangay hex cells (resolution 8), transit hubs, bank nodes, and road corridors.
- **TC-010:** Tapping a `CONFIRMED` status pin displays category, status enum, zone, and freshness timestamp.
- **TC-011:** `PENDING` aggregate pins display only as low-confidence indicators (or held per config) until threshold is met.
- **TC-012:** Dirty pull sync (`updated_at`) updates changed pins and respects `archived_at` soft deletes.

### Offline SQLite Baseline Reference Layer (UC-g)
- **TC-013:** First-install SQLite seed loads offline without internet connectivity.
- **TC-014:** Airplane-mode map displays VSU Upper Main Gate, VSU Lower Market Gate, and Baybay Terminal transit info.
- **TC-015:** Airplane-mode map displays Poblacion/VSU bank ATM nodes and CDRRMO/LEYECO IV emergency contacts.
- **TC-016:** Offline indicator banner appears when device loses connectivity without blocking map panning.

## TS-03: Three-Tap Status Reporting & Privacy

### Structured 3-Tap Submission (UC-D)
- **TC-017:** Contributor submits `utilities` (`power_out` / `no_water`) report in 3 taps with zero free-text input.
- **TC-018:** Contributor submits `commute` (`scarce_rides`) report in 3 taps.
- **TC-019:** Contributor submits `atm_cash` (`offline_no_cash`) report in 3 taps.
- **TC-020:** Contributor submits `road_hazard` (`flooded`) report in 3 taps.

### On-Device GPS Zone Snapping (UC-h)
- **TC-021:** Raw GPS coordinates inside Baybay City snap to nearest zone center on-device before API call.
- **TC-022:** Inspected outbound HTTPS payload contains only `zone_uuid` and zero raw latitude/longitude coordinates.
- **TC-023:** Location permission denied prompts user cleanly without transmitting fallback coordinates.

### 24-Hour Rotating Ephemeral Actor Hashing (UC-i)
- **TC-024:** API derives `ephemeral_actor_hash = HMAC-SHA256(daily_rotating_salt, account_uuid)` and stores zero `account_uuid` on `raw_signal`.
- **TC-025:** Same contributor produces identical hash within a 24-hour salt window for deduplication.
- **TC-026:** Salt rotation after 24 hours produces a new unlinkable hash for the same contributor.

### Offline Queue & Stale-Ping Guard (UC-j)
- **TC-027:** Report created offline is queued in local SQLite with client-minted UUID and `created_at`.
- **TC-028:** Queued report synced within category TTL is accepted and counted toward consensus.
- **TC-029:** Queued `commute` report arriving > 45 min after `created_at` is acknowledged-and-discarded without extending consensus.
- **TC-030:** Stale report notice is shown on reporting screen when queued report exceeds TTL on arrival.

## TS-04: Consensus Verification & TTL Lifecycle

### One-Tap Verification & Deduplication (UC-E)
- **TC-031:** Contributor confirms an active nearby status pin with one tap (`action_type = confirm`).
- **TC-032:** Contributor marks an active nearby status pin back to normal (`action_type = back_to_normal`).
- **TC-033:** Duplicate vote from same `(zone_uuid, category, status_enum, action_type, ephemeral_actor_hash)` is blocked with notice.
- **TC-034:** Verification updates `status_aggregate` counts atomically.

### Density-Aware Consensus Thresholding (UC-k)
- **TC-035:** `urban_campus` zone transitions `PENDING` → `CONFIRMED` at `confirm_count >= 3` distinct actors.
- **TC-036:** `rural` zone transitions `PENDING` → `CONFIRMED` at `confirm_count >= 2` distinct actors.
- **TC-037:** Early resolution transitions `CONFIRMED` → `RESOLVED` when `normal_count >= 2` or `>= 50%` of `confirm_count`.

### Automatic TTL Expiration & Hard Deletion (UC-l)
- **TC-038:** `commute` raw signals expire and hard-delete after 45 minutes.
- **TC-039:** `atm_cash` raw signals expire and hard-delete after 90 minutes.
- **TC-040:** `utilities` raw signals expire and hard-delete after 4 hours.
- **TC-041:** `road_hazard` raw signals expire and hard-delete after 6–12 hours; fresh `confirm` extends `valid_until`.

## TS-05: Privacy Compliance & Consent Portal

### RA 10173 Privacy Disclosures & Schedules (UC-F, UC-m)
- **TC-042:** Web compliance portal renders RA 10173 privacy disclosures and category TTL deletion schedules clearly.
- **TC-043:** Consent UI contains no pre-checked boxes or deceptive design patterns per NPC Advisory 2023-01.

### Revocable Consent Management (UC-n)
- **TC-044:** New contributor `consent_record` defaults to `data_resale_consent = false`.
- **TC-045:** Contributor grants or revokes consent option and server persists updated `consent_record`.
- **TC-046:** Failed consent save displays error message without altering prior persisted state.

## TS-06: Alerts, Administration & Abuse Enforcement

### Priority Zone Alert Subscriptions (UC-G)
- **TC-047:** Contributor selects Baybay City zones and saves priority alert subscription.
- **TC-048:** Submitting alert subscription with zero zones selected displays validation prompt.

### User Accounts, Abuse Review & Silent Cooldowns (UC-B, UC-c, UC-d, UC-e)
- **TC-049:** Administrator adds, edits, deactivates, or updates roles on user accounts.
- **TC-050:** Moderator views server-only `guideline_strike` anomalies and resolves disputed incident states.
- **TC-051:** Two reports from same `account_uuid` within < 5 min across zones > 10 km apart trigger silent escalating cooldown (15 min to 24 hr).
- **TC-052:** Three or more consecutive reports overturned by `back_to_normal` within 30 min trigger silent cooldown without exposing strike UI to contributor.

### Sponsored Placements, System Config & Partner Exports (UC-H, UC-I, UC-J)
- **TC-053:** Administrator creates and schedules a sponsored local business placement; incomplete form shows validation error.
- **TC-054:** System Administrator updates baseline nodes, zone seeds, TTL rules, consensus thresholds, and rotating salt settings; out-of-bounds values rejected.
- **TC-055:** Administrator exports anonymized aggregate status feed and compliance report for selected date range.
- **TC-056:** Exporting a date range with zero aggregate data shows empty export notice.
