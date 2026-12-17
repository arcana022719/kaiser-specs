# Kaiser Test Case Management

**Project:** Development of an Android-based Crowdsourced Hyperlocal Utility, Commute, and Hazard Status Platform using Flutter and Supabase for Baybay City  
**Team:** Studio402  
**Specification Basis:** Business Requirements, Business Logic (v1.1), Use Case Model (A–J, a–n), and Offline-First Database Design Choices  

All detailed test cases (IDs `TC-001` through `TC-056`) are documented in [`test-cases.md`](./test-cases.md).

## Test Suite Summary

| Test Suite | Sub-Test Suite | Number of Test Cases |
| --- | --- | ---: |
| TS-01: Authentication & Access Control | Google Sign-In & Session Lifecycle (UC-A) | 4 |
| TS-01: Authentication & Access Control | Guest Zero-Login Map Access (UC-a) | 2 |
| TS-01: Authentication & Access Control | Authentication Error Handling (UC-b) | 2 |
| TS-02: Interactive Map & Offline Baseline | Live Consensus Status Pins (UC-C, UC-f) | 4 |
| TS-02: Interactive Map & Offline Baseline | Offline SQLite Baseline Reference Layer (UC-g) | 4 |
| TS-03: Three-Tap Status Reporting & Privacy | Structured 3-Tap Submission (UC-D) | 4 |
| TS-03: Three-Tap Status Reporting & Privacy | On-Device GPS Zone Snapping (UC-h) | 3 |
| TS-03: Three-Tap Status Reporting & Privacy | 24-Hour Rotating Ephemeral Actor Hashing (UC-i) | 3 |
| TS-03: Three-Tap Status Reporting & Privacy | Offline Queue & Stale-Ping Guard (UC-j) | 4 |
| TS-04: Consensus Verification & TTL Lifecycle | One-Tap Verification & Deduplication (UC-E) | 4 |
| TS-04: Consensus Verification & TTL Lifecycle | Density-Aware Consensus Thresholding (UC-k) | 3 |
| TS-04: Consensus Verification & TTL Lifecycle | Automatic TTL Expiration & Hard Deletion (UC-l) | 4 |
| TS-05: Privacy Compliance & Consent Portal | RA 10173 Privacy Disclosures & Schedules (UC-F, UC-m) | 2 |
| TS-05: Privacy Compliance & Consent Portal | Revocable Consent Management (UC-n) | 3 |
| TS-06: Alerts, Administration & Abuse Enforcement | Priority Zone Alert Subscriptions (UC-G) | 2 |
| TS-06: Alerts, Administration & Abuse Enforcement | User Accounts, Abuse Review & Silent Cooldowns (UC-B, UC-c, UC-d, UC-e) | 4 |
| TS-06: Alerts, Administration & Abuse Enforcement | Sponsored Placements, System Config & Partner Exports (UC-H, UC-I, UC-J) | 4 |
| **Total** | **17 Sub-Test Suites** | **56** |
