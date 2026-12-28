# Project Estimation (COSMIC)

TITLE: Development of an Android and Web Multi-Center Barangay Health Services Management Platform using Kotlin, Web Technologies, and Supabase for Barangay Residents and Authorized Barangay Health Personnel
TEAM: Oliva

## Estimate

```
# Project Estimation (Aurelia)
Aurelia

## Data List
Data Group
User Accounts and Assignments
Center Information
Appointment Requests
Queue Information
Consent Records
Audit Information
Google Sign-In Identity

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate account,,,,
  Authenticate account: Sign up,Sign up,,Google Sign-In returns identity for sign-up,Google Sign-In Service
  Authenticate account: Sign in,Sign in,,Google Sign-In returns identity for sign-in,Google Sign-In Service
  Authenticate account: Sign out,Sign out,,Signed-in user selects sign out,"Registered Resident, Health Worker, Administrator"
  Authenticate account: Show authentication error,,,,
Manage user accounts,,,,
  Manage user accounts: Manage accounts,Manage accounts,,Administrator saves an account management change,Administrator
  Manage user accounts: Assign roles and centers,Assign roles and centers,,Administrator saves a role or center assignment,Administrator
Discover center services,,,,
  Discover center services: Search and filter centers,Search and filter centers,,Guest or resident submits a center search or filter,"Guest, Registered Resident"
  Discover center services: View public center information,View public center information,,Guest or resident selects a participating center,"Guest, Registered Resident"
Request and track appointments,,,,
  Request and track appointments: Submit appointment request,Submit appointment request,,Resident submits an appointment request,Registered Resident
  Request and track appointments: View request status,View request status,,Resident requests appointment status,Registered Resident
Participate in queues,View queue participation status,,Resident checks queue participation status,Registered Resident
  Participate in queues: Join a supported queue,Join a supported queue,,Resident joins a supported queue,Registered Resident
  Participate in queues: View public queue status,View public queue status,,Guest or resident opens a center's queue view,"Guest, Registered Resident"
Manage center operations,,,,
  Manage center operations: Maintain center services and schedules,Maintain center services and schedules,,Health worker saves assigned center service or schedule information,Health Worker
  Manage center operations: Publish center announcements,Publish center announcements,,Health worker publishes an assigned center announcement,Health Worker
  Manage center operations: Review appointment requests,Review appointment requests,,Health worker approves or declines an appointment request,Health Worker
  Manage center operations: Update queue status,Update queue status,,Health worker updates an assigned center's queue status,Health Worker
Protect personal information,,,,
  Protect personal information: Enforce role and center access,,,,
  Protect personal information: Manage consent for separate data purposes,Manage consent for separate data purposes,,Resident grants consent for a separate data purpose,Registered Resident
Review reports and audit information,,,,
  Review reports and audit information: View aggregated reports,,,,
  Review reports and audit information: Review restricted audit information,Review restricted audit information,,Administrator selects restricted audit information,Administrator

## Movement List
Process,Functional Process,Movement,Data Group
  Authenticate account: Sign up,Sign up,Entry,Google Sign-In Identity
  Authenticate account: Sign up,Sign up,Write,User Accounts and Assignments
  Authenticate account: Sign up,Sign up,Exit,User Accounts and Assignments
  Authenticate account: Sign in,Sign in,Entry,Google Sign-In Identity
  Authenticate account: Sign in,Sign in,Read,User Accounts and Assignments
  Authenticate account: Sign in,Sign in,Exit,User Accounts and Assignments
  Authenticate account: Sign out,Sign out,Entry,User Accounts and Assignments
  Authenticate account: Sign out,Sign out,Exit,User Accounts and Assignments
  Manage user accounts: Manage accounts,Manage accounts,Entry,User Accounts and Assignments
  Manage user accounts: Manage accounts,Manage accounts,Read,User Accounts and Assignments
  Manage user accounts: Manage accounts,Manage accounts,Write,User Accounts and Assignments
  Manage user accounts: Assign roles and centers,Assign roles and centers,Entry,User Accounts and Assignments
  Manage user accounts: Assign roles and centers,Assign roles and centers,Read,User Accounts and Assignments
  Manage user accounts: Assign roles and centers,Assign roles and centers,Write,User Accounts and Assignments
  Discover center services: Search and filter centers,Search and filter centers,Entry,Center Information
  Discover center services: Search and filter centers,Search and filter centers,Read,Center Information
  Discover center services: Search and filter centers,Search and filter centers,Exit,Center Information
  Discover center services: View public center information,View public center information,Entry,Center Information
  Discover center services: View public center information,View public center information,Read,Center Information
  Discover center services: View public center information,View public center information,Exit,Center Information
  Request and track appointments: Submit appointment request,Submit appointment request,Entry,Appointment Requests
  Request and track appointments: Submit appointment request,Submit appointment request,Write,Appointment Requests
  Request and track appointments: Submit appointment request,Submit appointment request,Exit,Appointment Requests
  Request and track appointments: View request status,View request status,Entry,Appointment Requests
  Request and track appointments: View request status,View request status,Read,Appointment Requests
  Request and track appointments: View request status,View request status,Exit,Appointment Requests
Participate in queues,View queue participation status,Entry,Queue Information
Participate in queues,View queue participation status,Read,Queue Information
Participate in queues,View queue participation status,Exit,Queue Information
  Participate in queues: Join a supported queue,Join a supported queue,Entry,Queue Information
  Participate in queues: Join a supported queue,Join a supported queue,Write,Queue Information
  Participate in queues: Join a supported queue,Join a supported queue,Exit,Queue Information
  Participate in queues: View public queue status,View public queue status,Entry,Queue Information
  Participate in queues: View public queue status,View public queue status,Read,Queue Information
  Participate in queues: View public queue status,View public queue status,Exit,Queue Information
  Manage center operations: Maintain center services and schedules,Maintain center services and schedules,Entry,Center Information
  Manage center operations: Maintain center services and schedules,Maintain center services and schedules,Read,Center Information
  Manage center operations: Maintain center services and schedules,Maintain center services and schedules,Write,Center Information
  Manage center operations: Publish center announcements,Publish center announcements,Entry,Center Information
  Manage center operations: Publish center announcements,Publish center announcements,Write,Center Information
  Manage center operations: Review appointment requests,Review appointment requests,Entry,Appointment Requests
  Manage center operations: Review appointment requests,Review appointment requests,Read,Appointment Requests
  Manage center operations: Review appointment requests,Review appointment requests,Write,Appointment Requests
  Manage center operations: Review appointment requests,Review appointment requests,Exit,Appointment Requests
  Manage center operations: Update queue status,Update queue status,Entry,Queue Information
  Manage center operations: Update queue status,Update queue status,Write,Queue Information
  Manage center operations: Update queue status,Update queue status,Exit,Queue Information
  Protect personal information: Manage consent for separate data purposes,Manage consent for separate data purposes,Entry,Consent Records
  Protect personal information: Manage consent for separate data purposes,Manage consent for separate data purposes,Write,Consent Records
  Protect personal information: Manage consent for separate data purposes,Manage consent for separate data purposes,Exit,Consent Records
  Review reports and audit information: Review restricted audit information,Review restricted audit information,Entry,Audit Information
  Review reports and audit information: Review restricted audit information,Review restricted audit information,Read,Audit Information
  Review reports and audit information: Review restricted audit information,Review restricted audit information,Exit,Audit Information
```
