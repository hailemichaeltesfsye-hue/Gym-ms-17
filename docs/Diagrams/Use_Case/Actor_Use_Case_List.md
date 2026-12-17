# Gym Management System — Actor and Use Case List

## 1. Primary Actors

| No. | Actor | Description |
|---|---|---|
| 1 | Admin | Manages members, membership plans, users, payments monitoring, reports, and system activities. |
| 2 | Cashier | Handles membership payments, sales, receipts, refunds, cash shifts, and transaction records. |
| 3 | Gym Member | Registers an account, views membership information, renews membership, and manages their profile. |
| 4 | Receptionist | Registers members, manages membership information, submits payment requests, and records attendance. |
| 5 | Trainer | Manages training availability, fitness assessments, workout plans, training sessions, and member progress. |

## 2. Admin Use Cases

| Use Case ID | Use Case Name |
|---|---|
| UC-ADM-01 | Log In |
| UC-ADM-02 | Manage Members |
| UC-ADM-03 | Manage Membership Plans |
| UC-ADM-04 | Manage Users |
| UC-ADM-05 | Monitor Payments |
| UC-ADM-06 | Generate Reports |
| UC-ADM-07 | View System Activities |

## 3. Cashier Use Cases

| Use Case ID | Use Case Name |
|---|---|
| UC-C00 | Cashier Login |
| UC-C01 | Open Cash Shift |
| UC-C02 | Verify Member Billing Status |
| UC-C03 | Process Membership Registration or Renewal Payment |
| UC-C04 | Process Walk-In Day Pass & Add-On Sale |
| UC-C05 | Issue & Reprint Official Receipt |
| UC-C06 | Process Void or Refund |
| UC-C07 | Close Shift & End-of-Day Reconciliation |
| UC-C08 | Record Cash Drawer Movement |
| UC-C09 | Search & Inspect Transaction History |

## 4. Gym Member Use Cases

| Use Case ID | Use Case Name |
|---|---|
| UC-M01 | Register Account |
| UC-M02 | Login |
| UC-M03 | Logout |
| UC-M04 | View Membership Plans |
| UC-M05 | View Membership Status |
| UC-M06 | Renew Membership |
| UC-M07 | View Payment History |
| UC-M08 | Update Profile |

## 5. Receptionist Use Cases

| Use Case ID | Use Case Name |
|---|---|
| UC-R01 | Log In |
| UC-R02 | Log Out |
| UC-R03 | Register Member |
| UC-R04 | View Member Information |
| UC-R05 | Update Member Information |
| UC-R06 | Search Member |
| UC-R07 | Assign Membership Plan |
| UC-R08 | Check Membership Status |
| UC-R09 | Renew Membership |
| UC-R10 | Submit Payment Request |
| UC-R11 | Generate Receipt |
| UC-R12 | Print or Provide Receipt |
| UC-R13 | View Payment History |
| UC-R14 | Record Attendance |

## 6. Trainer Use Cases

| Use Case ID | Use Case Name |
|---|---|
| UC-T01 | Configure Trainer Working Hours & Availability |
| UC-T02 | Review Member Eligibility & Conduct Fitness Assessment |
| UC-T03 | Create & Assign Personalized Workout & Nutrition Plan |
| UC-T04 | Schedule, Reschedule, or Cancel Personal Training Session |
| UC-T05 | Conduct Group Class & Record Attendance |
| UC-T06 | Log In-Session Performance & Post-Session Feedback |
| UC-T07 | Review Trainer Session & Utilization Summary |
| UC-T08 | Authenticate Trainer & Manage Trainer Profile |
| UC-T09 | Review Member Progress & Historical Fitness Trends |

## 7. Supporting Actors

| Supporting Actor | Role |
|---|---|
| Payment Gateway | Supports online payment processing when applicable. |
| Gym Manager / Admin | Provides approvals when required; confirm whether this is the same role as Admin. |
| Supervisor | May approve cash drawer movements; confirm whether this is a separate role. |

## 8. Notes and Items for Team Confirmation

1. The five primary actors are Admin, Cashier, Gym Member, Receptionist, and Trainer.
2. Login and logout activities appear in multiple actor requirements. Their representation as shared or separate use cases should follow the approved team model.
3. Membership renewal involves different responsibilities: the member requests renewal, the receptionist may assist, and the cashier handles payment.
4. Receipt generation is system behavior associated with successful payment processing; the system itself is not an external actor.
5. Trainer logout is not explicitly listed as a separate detailed use case.
6. Trainer training updates and session reminders are mentioned in the requirements but are not listed as a separate detailed use case.
7. The Admin membership-plan requirements should be checked because deactivation is mentioned in the use case description but not clearly in the corresponding functional requirement.
8. Confirm whether Gym Manager and Admin are the same actor, and whether Supervisor is a separate actor.
9. The final diagram should use only UML relationships supported by the approved requirements.

## 9. Summary

| Actor | Number of Use Case Entries |
|---|---:|
| Admin | 7 |
| Cashier | 10 |
| Gym Member | 8 |
| Receptionist | 14 |
| Trainer | 9 |
| **Total** | **48** |

**Note:** The total of 48 represents the initial actor-specific use case entries. Some behaviors may be shared or overlap in the final UML diagram.