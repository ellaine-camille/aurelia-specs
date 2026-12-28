# Business Requirements

TITLE: Development of an Android and Web Multi-Center Barangay Health Services Management Platform using Kotlin, Web Technologies, and Supabase for Barangay Residents and Authorized Barangay Health Personnel
TEAM: Oliva

## Requirements

```
# Requirements Determination
## User Requirements
1. The app will let residents and authorized personnel sign up, sign in, and sign out securely through Google Sign-In.
2. The app will let administrators manage user accounts, assign roles, and associate authorized personnel with participating centers.
3. The users can search and filter participating centers and view public services, addresses, contact information, operating hours, schedules, and announcements without signing in.
4. The app will let registered residents request appointments for center services, track request status, and receive an authorized decision without in-app payment.
5. The app will let guests view public queue status and registered residents join supported queues and see when information is stale or unavailable.
6. The app will let authorized personnel maintain their assigned center's public service details, operating information, schedules, appointment requests, queues, and announcements.
7. The app will protect personal information through role- and center-based access, limit location collection to essential needs, prohibit data sales, and require consent before separate secondary uses.
8. The app will let administrators review restricted audit information and aggregated operational reports without exposing residents or small groups.
---
-1. The app will support low-bandwidth access to essential public center information and assess offline access with residents before fixing its scope.
-2. The app will retain account, appointment, queue, and audit data only for approved periods and keep audit logs secure without unnecessary personal location or activity trails.
-3. The app will maintain a documented API contract shared by Android and Web clients and show the same source of truth on both platforms.
-4. The app will support protected system configuration, backups, restoration, account recovery, and incident response before public release.
-5. The app will defer advanced forecasting, external dashboards, and custom reports beyond aggregated operational reporting.
-6. The app will launch only after participating centers, accountable administrators, center owners, privacy and consent approvals, and staff assignments are confirmed.
-7. The app will not provide diagnosis, clinical decision support, teleconsultation, e-prescriptions, medical records, payment or insurance processing, real-time GPS tracking, resident heat maps, or individual-location alerts.
-8. The app will not include AI triage, chatbots, recommendation engines, third-party advertising, or personal-data resale.
## Functional Requirements
1. Authentication: The system shall allow the users to sign up, sign in, and sign out securely using Google Sign-In.
2. User Management: The system shall allow the users to manage user accounts, assign roles, and associate authorized personnel with participating centers through administrator controls.
3. Center Discovery: The system shall allow the users to search and filter participating centers and view their public services, contact information, operating hours, schedules, and announcements without signing in.
4. Appointment Requests: The system shall allow the users to submit appointment requests for services offered by a center and view request status without requiring an in-app payment.
4. Appointment Review: The system shall allow the users to approve or decline requests assigned to their authorized center.
5. Queue Participation: The system shall allow the users to join supported queues as registered residents and view public queue status without exposing personal identities.
5. Queue Operations: The system shall allow the users to update queue status for their assigned center and identify stale or unavailable status.
6. Center Operations: The system shall allow the users to maintain public service details, operating information, schedules, and announcements for centers to which they are assigned.
6. Request Operations: The system shall allow the users to manage appointment requests and queue updates for their assigned center.
7. Privacy and Access Controls: The system shall allow the users to access only information permitted by their role and center assignment, limit location data to essential needs, control consent before separate secondary uses, prevent unnecessary personal information from appearing in public views, and prohibit sale or secondary use without consent.
8. Administration and Audit: The system shall allow the users to review role-restricted audit information and aggregated operational reports only when the results do not reveal individuals or small groups.
```
