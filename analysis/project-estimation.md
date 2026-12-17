# Project Estimation (IFPUG-FPA)

TITLE: Development of an Android-based Crowdsourced Hyperlocal Utility, Commute, and Hazard Status Platform using Flutter and Supabase for Baybay City
TEAM: Studio402

## Estimate

```
# Project Estimation (Target)
Kaiser

## Data List
Data Group,Function Code,DET,RET
Google Identity,EIF,3,1
User Accounts,ILF,5,1
Zones,ILF,8,1
Baseline Nodes,ILF,7,1
Raw Signals,ILF,8,1
Status Aggregates,ILF,10,1
Guideline Strikes,ILF,7,1
Consent Records,ILF,6,1
Zone Alert Subscriptions,ILF,5,1
Sponsored Placements,ILF,7,1
System Configuration,ILF,5,1

## Process List
Process,Function Code,DET,FTR
Authenticate user,EI,4,2
Authenticate user: Browse as guest,EQ,2,1
Authenticate user: Show authentication error,EQ,2,1
Manage users and abuse records,EI,6,2
Manage users and abuse records: Manage user accounts,EI,5,1
Manage users and abuse records: Review abuse anomalies,EO,7,2
Manage users and abuse records: Apply silent cooldown,EI,6,2
View Baybay City map,EQ,8,3
View Baybay City map: View live status pins,EQ,8,2
View Baybay City map: View offline baseline info,EQ,7,2
Submit status report,EI,8,3
Submit status report: Snap GPS to zone,EO,4,1
Submit status report: Derive ephemeral actor hash,EO,3,2
Submit status report: Discard stale queued report,EI,4,2
Verify status report,EI,7,2
Verify status report: Evaluate consensus threshold,EO,7,3
Verify status report: Expire and delete signals,EI,5,3
Manage privacy consent,EI,6,1
Manage privacy consent: View privacy disclosures,EQ,3,1
Manage privacy consent: Update consent records,EI,6,1
Subscribe to zone alerts,EI,5,2
Manage sponsored placements,EI,7,2
Configure system settings,EI,9,3
Export partner feeds,EO,9,3
```
