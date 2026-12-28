# Project Estimation (IFPUG-FPA)

TITLE: Development of an Android and Web Multi-Center Barangay Health Services Management Platform using Kotlin, Web Technologies, and Supabase for Barangay Residents and Authorized Barangay Health Personnel
TEAM: Oliva

## Estimate

```
# Project Estimation (Aurelia)
Aurelia

## Data List
Data Group,Function Code,DET,RET
User Accounts and Assignments,ILF,4,2
Center Information,ILF,7,4
Appointment Requests,ILF,6,2
Queue Information,ILF,5,2
Consent Records,ILF,3,1
Audit Information,ILF,3,1
Google Sign-In Identity,EIF,1,1

## Process List
Process,Function Code,DET,FTR
Authenticate account,EI,3,2
  Authenticate account: Sign up,EI,2,2
  Authenticate account: Sign in,EI,2,2
  Authenticate account: Sign out,EI,1,1
  Authenticate account: Show authentication error,EO,1,0
Manage user accounts,EI,4,1
  Manage user accounts: Manage accounts,EI,2,1
  Manage user accounts: Assign roles and centers,EI,3,1
Discover center services,EQ,7,1
  Discover center services: Search and filter centers,EQ,2,1
  Discover center services: View public center information,EQ,7,1
Request and track appointments,EI,6,3
  Request and track appointments: Submit appointment request,EI,4,3
  Request and track appointments: View request status,EQ,3,2
Participate in queues,EI,5,3
  Participate in queues: Join a supported queue,EI,3,3
  Participate in queues: View public queue status,EQ,3,2
Manage center operations,EI,7,4
  Manage center operations: Maintain center services and schedules,EI,4,2
  Manage center operations: Publish center announcements,EI,3,2
  Manage center operations: Review appointment requests,EI,4,3
  Manage center operations: Update queue status,EI,3,3
Protect personal information,EI,4,4
  Protect personal information: Enforce role and center access,EI,3,2
  Protect personal information: Manage consent for separate data purposes,EI,3,2
Review reports and audit information,EO,5,5
  Review reports and audit information: View aggregated reports,EO,4,3
  Review reports and audit information: Review restricted audit information,EQ,3,2
```
