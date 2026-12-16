# Use Case Model

TITLE: Development of an Android-based Crowdsourced Hyperlocal Utility, Commute, and Hazard Status Platform using Flutter and Supabase for Baybay City
TEAM: Studio402

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate user: Sign up, sign in, and sign out with Google Sign-In
    a. Browse as guest
    b. Show authentication error
B. Manage users and abuse records
    c. Manage user accounts
    d. Review abuse anomalies
    e. Apply silent cooldown
C. View Baybay City map
    f. View live status pins
    g. View offline baseline info
D. Submit status report: Submit a 3-tap zone-snapped status report without free text
    h. Snap GPS to zone
    i. Derive ephemeral actor hash
    j. Discard stale queued report
E. Verify status report: Confirm or mark a nearby status report back to normal with one tap
    k. Evaluate consensus threshold
    l. Expire and delete signals
F. Manage privacy consent: Review disclosures and grant or revoke consent on the web portal
    m. View privacy disclosures
    n. Update consent records
G. Subscribe to zone alerts
H. Manage sponsored placements
I. Configure system settings: Maintain baseline nodes, zone seeds, thresholds, and rotating salts
J. Export partner feeds: Generate anonymized aggregate feeds and compliance reports

## Actors
1. Contributor
2. Guest
3. Administrator
4. System Administrator
5. Moderator
6. Google Sign-In

## Generalizations

## Communications
1 -> {A, C, D, E, F, G}
2 -> {A, C}
A <- 6
B <- {3, 5}
H <- 3
I <- {3, 4}
J <- 3

## Relationships
a <- A
b <- A
B -> {c, d}
e <- {D, E}
C -> {f, g}
D -> {h, i}
j <- D
E -> {k, l}
F -> {m, n}

## Specifications
A:
- pre-condition: The user opens the app or web compliance portal.
- post-condition: The contributor is signed in or signed out, or the guest enters map browsing.
- exception: If Google Sign-In fails or is cancelled, then show an authentication error on the sign-in screen.
B:
- pre-condition: The administrator or moderator is signed in with management permissions.
- post-condition: The user account, role assignment, or abuse anomaly record is updated.
- exception: If the target account or strike record is invalid, then show an error message on the management dashboard.
C:
- pre-condition: The contributor or guest opens the interactive Baybay City map.
- post-condition: The live consensus pins or offline baseline reference information is displayed.
- exception: If the device has no internet connection, then show cached baseline reference information on the map screen.
D:
- pre-condition: The contributor is signed in and has location access enabled.
- post-condition: The zone-snapped report is recorded under an ephemeral actor hash.
- exception: If a queued offline report exceeds its category time-to-live on arrival, then show a stale report notice on the reporting screen.
E:
- pre-condition: The contributor is signed in and views an active nearby status pin.
- post-condition: The verification vote is recorded and consensus or expiration state is updated.
- exception: If the contributor already voted on the active aggregate, then show a duplicate vote notice on the status card.
F:
- pre-condition: The contributor is signed in to the web compliance portal.
- post-condition: The privacy disclosures are viewed and consent records are saved with data resale disabled by default.
- exception: If the consent update fails to save, then show a save error on the consent portal.
G:
- pre-condition: The contributor is signed in and opens zone alert settings.
- post-condition: The contributor is subscribed to priority status alerts for the selected Baybay City zones.
- exception: If no zone is selected, then show a selection prompt on the alert subscription screen.
H:
- pre-condition: The administrator is signed in to the admin console.
- post-condition: The sponsored local business placement is saved and scheduled on the zone view.
- exception: If the placement details or schedule are incomplete, then show a validation error on the placement form.
I:
- pre-condition: The administrator or system administrator is signed in to the admin console.
- post-condition: The baseline reference nodes, zone seeds, thresholds, or rotating salt settings are updated.
- exception: If a configuration value is out of bounds, then show a configuration error on the settings screen.
J:
- pre-condition: The administrator is signed in to the admin console.
- post-condition: The anonymized aggregate status feed or compliance report is generated and exported.
- exception: If no aggregate data exists for the selected range, then show an empty export notice on the reporting screen.

## Basic flow
A:
1. The contributor taps Google Sign-In. -> The system opens the Google Sign-In prompt.
2. The contributor selects an account. -> {"Google Sign-In verifies the account.", "The system creates a session and loads the map."}
3. The contributor taps sign out. -> The system ends the session and returns to the sign-in screen.
B:
1. The administrator opens the user management panel. -> The system loads the list of user accounts and roles.
2. The administrator adds, edits, deactivates, or assigns a role to an account. -> The system saves the account changes.
3. The moderator opens the abuse anomaly log. -> The system displays internal guideline strike records and disputed incidents.
4. The moderator resolves a disputed incident state. -> The system updates the incident record.
C:
1. The user opens the map screen. -> The system loads the Baybay City barangay hex cells, transit hubs, bank nodes, and road corridors.
2. The user taps a status pin or baseline node. -> The system displays the live consensus status or offline baseline emergency and transit details.
D:
1. The contributor selects a report category and status. -> The system snaps raw GPS coordinates to the nearest zone on-device.
2. The contributor confirms the snapped zone. -> {"The system derives a 24-hour rotating ephemeral actor hash.", "The system records the report and updates the zone status."}
E:
1. The contributor taps an active nearby status pin. -> The system displays the confirmation and back-to-normal options.
2. The contributor taps confirm or back to normal. -> {"The system records one vote for the ephemeral actor.", "The system evaluates the density-aware consensus threshold and updates or expires the pin."}
F:
1. The contributor opens the web compliance portal. -> The system displays RA 10173 privacy disclosures and data deletion schedules.
2. The contributor grants or revokes a consent option. -> The system saves the consent record with data resale disabled by default.
G:
1. The contributor opens the zone alert settings. -> The system lists available Baybay City zones.
2. The contributor selects zones and confirms the subscription. -> The system saves the alert subscription and sends priority zone alerts.
H:
1. The administrator opens the sponsored placements manager. -> The system loads existing local business placements.
2. The administrator creates or edits a placement and sets its schedule. -> The system saves and publishes the placement on the target zone view.
I:
1. The administrator or system administrator opens system settings. -> The system displays baseline reference nodes, zone seeds, time-to-live rules, consensus thresholds, and salt settings.
2. The administrator or system administrator updates the values and saves. -> The system applies the updated configuration.
J:
1. The administrator opens the partner feeds and compliance reports page. -> The system displays export filters and report options.
2. The administrator selects a date range and triggers export. -> The system generates and downloads the anonymized aggregate feed or compliance report.
```
