# Klockit – Functional Testing (Jira + Xray)

Klockit is a location-based time-tracking app: admins manage staff on a web portal, employees clock in and out on a mobile app inside a geofence.

**My role:** QA tester (learning project) · **Tools:** Jira, Xray · **Sprint:** KIT1 Sprint 1, 21 Jul – 4 Aug 2026 · **App:** https://klockit.pages.dev/

## Summary

| Item | Count |
| --- | --- |
| User stories | 10 |
| Tests | 21 (19 unique: KIT1-14 and KIT1-34 repeat KIT1-13 and KIT1-35) |
| Test sets | 2 |
| Test plans | 2 |
| Test executions | 2 |
| Defects logged | 13 |

## How the testing is organised

| Area | Test set | Test plan | Test execution | Defects |
| --- | --- | --- | --- | --- |
| Organisation admin signup + login | KIT1-20 | KIT1-21 | KIT1-22 | 8 |
| Admin adds an employee | KIT1-45 | KIT1-46 | KIT1-47 | 5 |

Every defect is created from its failed test inside the execution, so it stays linked to the test, and it is assigned to the developer.

## User stories (backlog)

| Key | Story | Priority | Status |
| --- | --- | --- | --- |
| KIT1-1 | Organisation Admin can sign up successfully via the web portal | Highest | Done |
| KIT1-2 | Organisation Admin can create and manage employee accounts | Highest | To Do |
| KIT1-3 | Employee can log in to the mobile app and device gets bound on first login | Highest | To Do |
| KIT1-4 | Employee can clock in only when inside the configured geofence | Highest | To Do |
| KIT1-5 | Employee can clock out after completing their shift | Highest | To Do |
| KIT1-6 | Admin can create and assign shifts to employees | High | To Do |
| KIT1-7 | System automatically calculates employee gross earnings from worked hours | Medium | To Do |
| KIT1-8 | Admin can view attendance, payroll and other reports | Medium | To Do |
| KIT1-9 | User can switch between English and German language | Medium | To Do |
| KIT1-10 | Users receive notifications for key attendance and shift events | Medium | To Do |

## Tests

| Key | Area | Test |
| --- | --- | --- |
| KIT1-11 | Signup | Admin successful signup with valid details |
| KIT1-12 | Signup | Cannot sign up with an already registered email |
| KIT1-13 | Signup | Cannot sign up with all fields left empty |
| KIT1-15 | Signup | Signup with an invalid email format |
| KIT1-16 | Signup | Signup with a weak or short password |
| KIT1-17 | Signup | Password and confirm password not matching |
| KIT1-18 | Signup | Signup with a missing organisation name |
| KIT1-19 | Signup | Signup form resets after successful account creation |
| KIT1-52 | Login | Forgot password option on the login page |
| KIT1-35 | Add employee | Add a new employee with valid details |
| KIT1-36 | Add employee | Cannot add an employee with all fields empty |
| KIT1-37 | Add employee | Cannot add an employee with Full Name empty |
| KIT1-38 | Add employee | Cannot add an employee with Role empty |
| KIT1-39 | Add employee | Cannot add an employee with Hourly Rate empty |
| KIT1-40 | Add employee | Cannot enter a negative or zero Hourly Rate |
| KIT1-41 | Add employee | Cannot enter letters or special characters in Hourly Rate |
| KIT1-42 | Add employee | Close the New Employee form without saving |
| KIT1-43 | Add employee | Search for an employee by name |
| KIT1-44 | Add employee | Search returns no results for a name or role that does not exist |

Full defect write-ups: [bug-reports.md](bug-reports.md). Screenshots: [../screenshots](../screenshots).
