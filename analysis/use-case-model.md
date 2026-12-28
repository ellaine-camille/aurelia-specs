# Use Case Model

TITLE: Development of an Android and Web Multi-Center Barangay Health Services Management Platform using Kotlin, Web Technologies, and Supabase for Barangay Residents and Authorized Barangay Health Personnel
TEAM: Oliva

## Diagram

```
# Use case diagram
## Use cases
A. Authenticate account
    a. Sign up
    b. Sign in
    c. Sign out
    d. Show authentication error
B. Manage user accounts
    e. Manage accounts
    f. Assign roles and centers
C. Discover center services
    g. Search and filter centers
    h. View public center information
D. Request and track appointments
    i. Submit appointment request
    j. View request status
E. Participate in queues
    k. Join a supported queue
    l. View public queue status
F. Manage center operations
    m. Maintain center services and schedules
    n. Publish center announcements
    o. Review appointment requests
    p. Update queue status
G. Protect personal information
    q. Enforce role and center access
    r. Manage consent for separate data purposes
H. Review reports and audit information
    s. View aggregated reports
    t. Review restricted audit information
## Actors
1. Registered Resident
2. Guest
3. Health Worker
4. Administrator
5. Google Sign-In Service
## Generalizations
## Communications
1 -> {A, C, D, E, G}
2 -> {C, E}
3 -> {A, F}
4 -> A
B <- 4
G <- {3, 4}
H <- 4
A <- 5
## Relationships
A -> {a, b, c}
d <- A
B -> {e, f}
C -> {g, h}
D -> {i, j}
E -> {k, l}
F -> {m, n, o, p}
G -> {q, r}
H -> {s, t}
## Specifications
A:
- pre-condition: The user can open the Android app or Web client.
- post-condition: The requested sign-up, sign-in, or sign-out action is completed.
- exception: If Google Sign-In fails, then show an authentication error on the sign-in flow.
- exception: If the user cancels Google Sign-In, then leave the user signed out on the authentication screen.
B:
- pre-condition: The administrator is signed in with account-management permission.
- post-condition: Authorized account roles and center assignments are updated.
- exception: If the administrator lacks permission, then show access denied on the account management view.
C:
- pre-condition: A guest or resident opens center discovery.
- post-condition: Public information for matching participating centers is displayed.
- exception: If no centers match, then show that no matching centers were found on the discovery view.
D:
- pre-condition: The resident is signed in and has selected a participating center and service.
- post-condition: The appointment request and its status are available to the resident.
- exception: If the request cannot be submitted, then show a submission error on the appointment view.
E:
- pre-condition: A guest or resident opens a participating center's queue view, and a resident is signed in before joining.
- post-condition: Public queue status or the resident's queue participation status is displayed.
- exception: If queue information is stale or unavailable, then show that condition on the queue view.
F:
- pre-condition: The health worker is signed in and assigned to the selected center.
- post-condition: Authorized center information and operational updates are saved.
- exception: If the health worker is not assigned to the center, then show access denied on the center operations view.
- exception: If an update fails, then show an update error on the center operations view.
G:
- pre-condition: A user requests protected information or a separate data purpose.
- post-condition: Access follows the user's role and center assignment, and any approved separate use has recorded consent.
- exception: If the user lacks authorization, then show access denied on the protected information view.
- exception: If consent is not provided for a separate use, then show that the use was not authorized on the consent prompt.
H:
- pre-condition: The administrator is signed in and authorized to review center reports and audit information.
- post-condition: The administrator sees aggregated operational results and only authorized audit information.
- exception: If a report could expose an individual or small group, then show a privacy message and withhold the report on the report view.
## Basic flow
A:
1. The user selects sign up or sign in. -> The app opens Google Sign-In.
2. The user completes Google authentication. -> The app confirms the requested account action.
3. The signed-in user selects sign out. -> The app ends the session.
B:
1. The administrator opens account management. -> The app verifies the administrator's access.
2. The administrator selects an account, role, or center assignment. -> The app displays permitted account controls.
3. The administrator saves an authorized change. -> The app applies the account and access update.
C:
1. The guest or resident searches or filters centers. -> The app displays matching participating centers.
2. The user selects a center. -> The app displays its public services, address, contact information, hours, schedules, and announcements.
D:
1. The resident selects a participating center and service. -> The app presents the appointment request flow.
2. The resident submits the request. -> The app records the request and displays its status.
3. The resident opens the request status. -> The app displays the latest recorded status.
E:
1. The guest or resident opens a center's queue view. -> The app displays public queue status and identifies stale or unavailable information.
2. The signed-in resident joins a supported queue. -> The app records the resident's queue participation.
3. The resident checks queue participation. -> The app displays the resident's status without exposing identity publicly.
F:
1. The health worker opens an assigned center. -> The app displays that center's operations.
2. The health worker updates public details, schedules, or announcements. -> The app saves the updates for that center.
3. The health worker approves or declines an appointment request. -> The app records the decision and makes its status available to the resident.
4. The health worker updates queue status. -> The app displays the update and its freshness to users.
G:
1. The resident or health worker requests protected information. -> The app checks role and center assignment.
2. The resident requests a separate data purpose. -> The app asks for consent.
3. The resident provides consent. -> The app records consent for that purpose.
H:
1. The administrator opens reports or audit information. -> The app verifies the administrator's access.
2. The administrator selects an operational report or audit information. -> The app displays authorized information in aggregated or restricted form.
```
