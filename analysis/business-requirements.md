# Business Requirements

TITLE: Development of an Android-based Crowdsourced Hyperlocal Utility, Commute, and Hazard Status Platform using Flutter and Supabase for Baybay City
TEAM: Studio402

## Requirements

```
# Requirements Determination

## User Requirements
1. The users can sign up, sign in, and sign out securely using Google Sign-In, while guests can browse the map without signing in.
2. Administrators will be able to manage user accounts, assign roles, and review abuse enforcement records.
2.1. The app will automatically apply silent escalating cooldowns to accounts with impossible location jumps or repeatedly contradicted reports.
3. The users can view live crowdsourced utility, commute, ATM cash, and road hazard statuses and static baseline emergency and transit information on an interactive Baybay City map online or offline.
4. The users can submit 3-tap zone-snapped status reports without free text by selecting a category, status, and confirmed zone.
4.1. The app will snap raw GPS coordinates to the nearest zone on-device, derive a 24-hour rotating ephemeral actor hash, and discard stale queued offline reports on arrival.
5. The users can verify active nearby status reports with one tap to confirm or mark them back to normal.
5.1. The app will confirm public pins only after meeting density-aware consensus thresholds and automatically expire and hard-delete raw signals based on category time-to-live schedules.
6. The users can review privacy disclosures, data deletion schedules, and grant or revoke their consent records on the web compliance portal with data resale disabled by default.
7. The users can subscribe to priority zone status alerts for selected Baybay City zones.
8. Administrators will be able to manage sponsored local business placements on zone views.
9. Administrators will be able to manage baseline reference nodes, zone seeds, consensus thresholds, and rotating salt configurations.
10. Administrators will be able to generate anonymized aggregate status feeds and compliance reports for local government and utility partners.
---
-1. The app will support white-label deployment for neighboring Leyte local government units.
-2. The app will maintain a consistent, accessible, and deceptive-pattern-free look and feel across Android and web.
-3. The app will remain lightweight and responsive on budget Android devices and low-bandwidth rural connections.
-4. The app will provide in-app help and onboarding guides for map navigation and 3-tap reporting.
-5. The app will support Cebuano, Filipino, and English interface languages.

## Functional Requirements
1. Google Authentication: The system shall allow the users to sign up, sign in, and sign out securely with Google Sign-In.
1. Guest Map Access: The system shall allow the users to browse the map and baseline reference layer without signing in.
2. User Account Management: The system shall allow the administrators to add, edit, deactivate, and assign roles to user accounts.
2. Abuse Anomaly Review: The system shall allow the administrators to review internal guideline strike records and manage disputed incident states.
2.1. Silent Escalating Cooldowns: The system shall allow the users to be silently rate-limited with escalating cooldowns when impossible cross-city jumps or repeatedly contradicted reports are detected.
3. Interactive Baybay Map: The system shall allow the users to view live consensus status pins across Baybay City barangay hex cells, transit hubs, bank nodes, and road corridors.
3. Offline Baseline Reference Layer: The system shall allow the users to access pre-seeded emergency contacts, bank hours, and local transit routes from local storage without internet connectivity.
4. Three-Tap Status Reporting: The system shall allow the users to submit structured reports by selecting a category, status enum, and confirmed zone without free text.
4.1. On-Device Zone Snapping: The system shall allow the users to snap raw GPS coordinates to the nearest zone on-device before transmitting any report.
4.1. Ephemeral Actor Hashing: The system shall allow the users to submit reports under a 24-hour rotating salted hash so no per-user movement trail is stored.
4.1. Stale-Ping Guard: The system shall allow the users to queue reports offline while discarding any queued report whose creation time exceeds its category time-to-live upon arrival.
5. One-Tap Consensus Verification: The system shall allow the users to submit one confirmation or back-to-normal vote per active aggregate status nearby.
5.1. Density-Aware Consensus Thresholding: The system shall allow the users to see pins marked confirmed only after distinct actor reports meet urban or rural zone thresholds.
5.1. Automatic TTL Expiration: The system shall allow the users to rely on fresh statuses as raw signals and aggregates expire and hard-delete automatically or resolve early via back-to-normal consensus.
6. Privacy Disclosures and Consent Portal: The system shall allow the users to view RA 10173 privacy disclosures, deletion schedules, and grant or revoke their consent records with data resale disabled by default.
7. Priority Zone Alert Subscriptions: The system shall allow the users to subscribe to and receive priority status alerts for selected Baybay City zones.
8. Sponsored Zone Placements: The system shall allow the administrators to create, schedule, and manage sponsored local business listings on Baybay City zone views.
9. System and Baseline Configuration: The system shall allow the administrators to maintain baseline reference nodes, zone seeds, time-to-live rules, consensus thresholds, and rotating salt configurations.
10. Anonymized Partner Feeds: The system shall allow the administrators to export anonymized aggregate status feeds and generate compliance reports for local government and utility partners.
```
