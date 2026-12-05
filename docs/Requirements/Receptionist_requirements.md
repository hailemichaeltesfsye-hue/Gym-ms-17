# Gym Management System — Receptionist Requirements Specification

| Metadata | Details |
|---|---|
| **System Name** | Gym Management System (`Gym-ms-17`) |
| **Document Scope** | Actor Requirements Specification (ARS) |
| **Primary Actor** | Receptionist |
| **Related Actors** | Gym Member, Cashier, Gym Manager / Admin |
| **Document Version** | 1.0 |

---

## Receptionist Responsibilities

The Receptionist is responsible for registering gym members, updating member information, assigning membership plans, recording payments, providing receipts, checking membership status, recording attendance, viewing payment history, and renewing memberships.

## 1. Functional Requirements

### 1.1 Account Management

| ID | Requirement |
|---|---|
| FR-R01 | The system shall allow the Receptionist to log in using their username and password. |
| FR-R02 | The system shall allow the Receptionist to log out after using the system. |

### 1.2 Member Management

| ID | Requirement |
|---|---|
| FR-R03 | The system shall allow the Receptionist to register new gym members by entering their required information. |
| FR-R04 | The system shall allow the Receptionist to view registered member information. |
| FR-R05 | The system shall allow the Receptionist to update member information, such as phone number and address. |
| FR-R06 | The system shall allow the Receptionist to search for members by name or Member ID. |

### 1.3 Membership Management

| ID | Requirement |
|---|---|
| FR-R07 | The system shall allow the Receptionist to assign an available membership plan to a member. |
| FR-R08 | The system shall allow the Receptionist to check members' membership status and expiration dates. |
| FR-R09 | The system shall allow the Receptionist to renew expired memberships by selecting an available membership plan. |

### 1.4 Payment and Receipt Management

| ID | Requirement |
|---|---|
| FR-R10 | The system shall allow the Receptionist to record payments made by gym members. |
| FR-R11 | The system shall generate a receipt after a successful payment. |
| FR-R12 | The system shall allow the Receptionist to print or provide receipts to members. |
| FR-R13 | The system shall allow the Receptionist to view members' previous payment records. |

### 1.5 Attendance Management

| ID | Requirement |
|---|---|
| FR-R14 | The system shall allow the Receptionist to record member attendance when members arrive at the gym. |

## 2. Non-Functional Requirements

| ID | Requirement |
|---|---|
| NFR-R01 | The system shall allow only authorized Receptionists to access the system. |
| NFR-R02 | The system shall keep members' personal information and payment records secure. |
| NFR-R03 | The system shall display member search results and profiles within 2 seconds under normal conditions. |
| NFR-R04 | The system shall keep member, membership, payment, receipt, and attendance records accurate and consistent. |
| NFR-R05 | The system shall provide an easy-to-use interface that helps the Receptionist manage members, payments, memberships, and attendance. |
| NFR-R06 | The system shall be available during gym operating hours, except during maintenance or unexpected interruptions. |
| NFR-R07 | The system shall keep a record of important Receptionist activities, such as member updates, payments, renewals, and attendance. |
| NFR-R08 | The system shall prevent duplicate payments and generate receipts only for successful payments. |

## 3. Use Cases

| Use Case | Covers |
|---|---|
| Log In | FR-R01 |
| Log Out | FR-R02 |
| Register Member | FR-R03 |
| View Member Information | FR-R04 |
| Update Member Information | FR-R05 |
| Search Member | FR-R06 |
| Assign Membership Plan | FR-R07 |
| Check Membership Status | FR-R08 |
| Renew Membership | FR-R09 |
| Record Payment | FR-R10 |
| Generate Receipt | FR-R11 |
| Print or Provide Receipt | FR-R12 |
| View Payment History | FR-R13 |
| Record Attendance | FR-R14 |
