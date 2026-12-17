# Project Estimation (COSMIC)

TITLE: Development of an Android-based Crowdsourced Hyperlocal Utility, Commute, and Hazard Status Platform using Flutter and Supabase for Baybay City
TEAM: Studio402

## Estimate

```
# Project Estimation (Target)
Kaiser

## Data List
Data Group
Google Identity
User Accounts
Zones
Baseline Nodes
Raw Signals
Status Aggregates
Guideline Strikes
Consent Records
Zone Alert Subscriptions
Sponsored Placements
System Configuration

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate user,Sign in and manage session,Back-end,User initiates Google Sign-In or sign-out,Contributor
Authenticate user: Browse as guest,Enter guest map session,Front-end (Android),Guest chooses to browse without signing in,Guest
Authenticate user: Show authentication error,Display authentication error,Front-end (Android),Google Sign-In fails or is cancelled,Contributor
Manage users and abuse records,Load users and abuse records,Back-end,Administrator opens management dashboard,Administrator
Manage users and abuse records: Manage user accounts,Update user account and role,Back-end,Administrator submits user account change,Administrator
Manage users and abuse records: Review abuse anomalies,Review strikes and update incident state,Back-end,Moderator reviews abuse anomaly log,Moderator
Manage users and abuse records: Apply silent cooldown,Record strike and apply cooldown,Back-end,Anomalous report pattern is detected,Contributor
View Baybay City map,Load Baybay City map,Front-end (Android),User opens interactive Baybay City map,Contributor
View Baybay City map: View live status pins,Display live status pins,Front-end (Android),User views live consensus pins on map,Contributor
View Baybay City map: View offline baseline info,Display offline baseline info,Front-end (Android),User opens baseline node details offline,Guest
Submit status report,Record 3-tap zone-snapped report,Back-end,Contributor submits 3-tap status report,Contributor
Submit status report: Snap GPS to zone,Snap GPS coordinates to nearest zone,Front-end (Android),Contributor selects report category and status,Contributor
Submit status report: Derive ephemeral actor hash,Derive 24-hour rotating actor hash,Back-end,Contributor confirms snapped zone,Contributor
Submit status report: Discard stale queued report,Discard expired queued offline report,Back-end,Queued offline report arrives at API,Contributor
Verify status report,Record 1-tap verification vote,Back-end,Contributor taps confirm or back to normal,Contributor
Verify status report: Evaluate consensus threshold,Evaluate density-aware consensus threshold,Back-end,Verification vote is recorded,Contributor
Verify status report: Expire and delete signals,Expire aggregates and hard-delete signals,Back-end,Category TTL schedule elapses,System Administrator
Manage privacy consent,Load privacy consent portal,Front-end (Web),Contributor opens web compliance portal,Contributor
Manage privacy consent: View privacy disclosures,Display privacy disclosures and deletion schedules,Front-end (Web),Contributor views RA 10173 disclosures,Contributor
Manage privacy consent: Update consent records,Save granted or revoked consent record,Front-end (Web),Contributor updates consent toggle,Contributor
Subscribe to zone alerts,Save priority zone alert subscription,Back-end,Contributor confirms selected alert zones,Contributor
Manage sponsored placements,Save and schedule sponsored placement,Back-end,Administrator submits sponsored placement form,Administrator
Configure system settings,Update baseline nodes and system config,Back-end,Administrator saves system settings,System Administrator
Export partner feeds,Generate anonymized feed and compliance report,Back-end,Administrator triggers partner export,Administrator

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate user,Sign in and manage session,Entry,Google Identity
Authenticate user,Sign in and manage session,Read,User Accounts
Authenticate user,Sign in and manage session,Write,User Accounts
Authenticate user,Sign in and manage session,Exit,User Accounts
Authenticate user: Browse as guest,Enter guest map session,Entry,Zones
Authenticate user: Browse as guest,Enter guest map session,Read,Zones
Authenticate user: Browse as guest,Enter guest map session,Exit,Zones
Authenticate user: Show authentication error,Display authentication error,Entry,Google Identity
Authenticate user: Show authentication error,Display authentication error,Exit,Google Identity
Manage users and abuse records,Load users and abuse records,Entry,User Accounts
Manage users and abuse records,Load users and abuse records,Read,User Accounts
Manage users and abuse records,Load users and abuse records,Read,Guideline Strikes
Manage users and abuse records,Load users and abuse records,Exit,User Accounts
Manage users and abuse records,Load users and abuse records,Exit,Guideline Strikes
Manage users and abuse records: Manage user accounts,Update user account and role,Entry,User Accounts
Manage users and abuse records: Manage user accounts,Update user account and role,Write,User Accounts
Manage users and abuse records: Manage user accounts,Update user account and role,Exit,User Accounts
Manage users and abuse records: Review abuse anomalies,Review strikes and update incident state,Entry,Guideline Strikes
Manage users and abuse records: Review abuse anomalies,Review strikes and update incident state,Read,Guideline Strikes
Manage users and abuse records: Review abuse anomalies,Review strikes and update incident state,Read,Status Aggregates
Manage users and abuse records: Review abuse anomalies,Review strikes and update incident state,Write,Status Aggregates
Manage users and abuse records: Review abuse anomalies,Review strikes and update incident state,Exit,Guideline Strikes
Manage users and abuse records: Apply silent cooldown,Record strike and apply cooldown,Entry,Raw Signals
Manage users and abuse records: Apply silent cooldown,Record strike and apply cooldown,Read,Raw Signals
Manage users and abuse records: Apply silent cooldown,Record strike and apply cooldown,Write,Guideline Strikes
View Baybay City map,Load Baybay City map,Entry,Zones
View Baybay City map,Load Baybay City map,Read,Zones
View Baybay City map,Load Baybay City map,Read,Status Aggregates
View Baybay City map,Load Baybay City map,Read,Baseline Nodes
View Baybay City map,Load Baybay City map,Exit,Zones
View Baybay City map: View live status pins,Display live status pins,Entry,Status Aggregates
View Baybay City map: View live status pins,Display live status pins,Read,Status Aggregates
View Baybay City map: View live status pins,Display live status pins,Read,Zones
View Baybay City map: View live status pins,Display live status pins,Exit,Status Aggregates
View Baybay City map: View offline baseline info,Display offline baseline info,Entry,Baseline Nodes
View Baybay City map: View offline baseline info,Display offline baseline info,Read,Baseline Nodes
View Baybay City map: View offline baseline info,Display offline baseline info,Read,Zones
View Baybay City map: View offline baseline info,Display offline baseline info,Exit,Baseline Nodes
Submit status report,Record 3-tap zone-snapped report,Entry,Raw Signals
Submit status report,Record 3-tap zone-snapped report,Read,Zones
Submit status report,Record 3-tap zone-snapped report,Write,Raw Signals
Submit status report,Record 3-tap zone-snapped report,Write,Status Aggregates
Submit status report,Record 3-tap zone-snapped report,Exit,Status Aggregates
Submit status report: Snap GPS to zone,Snap GPS coordinates to nearest zone,Entry,Zones
Submit status report: Snap GPS to zone,Snap GPS coordinates to nearest zone,Read,Zones
Submit status report: Snap GPS to zone,Snap GPS coordinates to nearest zone,Exit,Zones
Submit status report: Derive ephemeral actor hash,Derive 24-hour rotating actor hash,Entry,User Accounts
Submit status report: Derive ephemeral actor hash,Derive 24-hour rotating actor hash,Read,System Configuration
Submit status report: Derive ephemeral actor hash,Derive 24-hour rotating actor hash,Exit,Raw Signals
Submit status report: Discard stale queued report,Discard expired queued offline report,Entry,Raw Signals
Submit status report: Discard stale queued report,Discard expired queued offline report,Read,System Configuration
Submit status report: Discard stale queued report,Discard expired queued offline report,Exit,Raw Signals
Verify status report,Record 1-tap verification vote,Entry,Raw Signals
Verify status report,Record 1-tap verification vote,Read,Status Aggregates
Verify status report,Record 1-tap verification vote,Write,Raw Signals
Verify status report,Record 1-tap verification vote,Write,Status Aggregates
Verify status report,Record 1-tap verification vote,Exit,Status Aggregates
Verify status report: Evaluate consensus threshold,Evaluate density-aware consensus threshold,Entry,Status Aggregates
Verify status report: Evaluate consensus threshold,Evaluate density-aware consensus threshold,Read,Zones
Verify status report: Evaluate consensus threshold,Evaluate density-aware consensus threshold,Read,System Configuration
Verify status report: Evaluate consensus threshold,Evaluate density-aware consensus threshold,Write,Status Aggregates
Verify status report: Evaluate consensus threshold,Evaluate density-aware consensus threshold,Exit,Status Aggregates
Verify status report: Expire and delete signals,Expire aggregates and hard-delete signals,Entry,System Configuration
Verify status report: Expire and delete signals,Expire aggregates and hard-delete signals,Read,Raw Signals
Verify status report: Expire and delete signals,Expire aggregates and hard-delete signals,Read,Status Aggregates
Verify status report: Expire and delete signals,Expire aggregates and hard-delete signals,Write,Raw Signals
Verify status report: Expire and delete signals,Expire aggregates and hard-delete signals,Write,Status Aggregates
Manage privacy consent,Load privacy consent portal,Entry,Consent Records
Manage privacy consent,Load privacy consent portal,Read,Consent Records
Manage privacy consent,Load privacy consent portal,Exit,Consent Records
Manage privacy consent: View privacy disclosures,Display privacy disclosures and deletion schedules,Entry,System Configuration
Manage privacy consent: View privacy disclosures,Display privacy disclosures and deletion schedules,Read,System Configuration
Manage privacy consent: View privacy disclosures,Display privacy disclosures and deletion schedules,Exit,System Configuration
Manage privacy consent: Update consent records,Save granted or revoked consent record,Entry,Consent Records
Manage privacy consent: Update consent records,Save granted or revoked consent record,Write,Consent Records
Manage privacy consent: Update consent records,Save granted or revoked consent record,Exit,Consent Records
Subscribe to zone alerts,Save priority zone alert subscription,Entry,Zone Alert Subscriptions
Subscribe to zone alerts,Save priority zone alert subscription,Read,Zones
Subscribe to zone alerts,Save priority zone alert subscription,Write,Zone Alert Subscriptions
Subscribe to zone alerts,Save priority zone alert subscription,Exit,Zone Alert Subscriptions
Manage sponsored placements,Save and schedule sponsored placement,Entry,Sponsored Placements
Manage sponsored placements,Save and schedule sponsored placement,Read,Zones
Manage sponsored placements,Save and schedule sponsored placement,Write,Sponsored Placements
Manage sponsored placements,Save and schedule sponsored placement,Exit,Sponsored Placements
Configure system settings,Update baseline nodes and system config,Entry,System Configuration
Configure system settings,Update baseline nodes and system config,Write,System Configuration
Configure system settings,Update baseline nodes and system config,Write,Baseline Nodes
Configure system settings,Update baseline nodes and system config,Write,Zones
Configure system settings,Update baseline nodes and system config,Exit,System Configuration
Export partner feeds,Generate anonymized feed and compliance report,Entry,Status Aggregates
Export partner feeds,Generate anonymized feed and compliance report,Read,Status Aggregates
Export partner feeds,Generate anonymized feed and compliance report,Read,Zones
Export partner feeds,Generate anonymized feed and compliance report,Read,Consent Records
Export partner feeds,Generate anonymized feed and compliance report,Exit,Status Aggregates
```
