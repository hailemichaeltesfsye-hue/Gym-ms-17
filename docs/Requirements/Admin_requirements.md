# Gym Membership Management System
# Admin Requirements Specification

## Document Information

| Metadata | Details |
|---|---|
| System Name | Gym Membership Management System |
| Document Scope | Admin Requirements |
| Primary Actor | Admin |
| Related Actors | Cashier, Trainer, Member, Receptionist |
| Document Version | 2.0 |

## 1. Actor Description

**Actor Name:** Admin

**Description:**

The Admin manages the Gym Membership Management System and ensures that its operations run properly. The Admin is responsible for managing member information, membership plans, system users, access permissions, and monitoring gym activities.

**Main Responsibilities:**
- Manage member information and membership status.
- Create, update, and deactivate membership plans.
- Create and manage system user accounts.
- Assign roles and manage user account access.
- Monitor membership and payment records.
- Generate gym reports.
- View and monitor recorded system activities.

## 2. Functional Requirements

| ID | Requirement |
|---|---|
| FR-ADM-01 | The system shall allow the Admin to log in using valid credentials. |
| FR-ADM-02 | The system shall allow the Admin to view registered member records. |
| FR-ADM-03 | The system shall allow the Admin to add and update member information. |
| FR-ADM-04 | The system shall allow the Admin to deactivate member records. |
| FR-ADM-05 | The system shall allow the Admin to create and update membership plans. |
| FR-ADM-06 | The system shall allow the Admin to view the membership status of registered members. |
| FR-ADM-07 | The system shall allow the Admin to create and manage system user accounts. |
| FR-ADM-08 | The system shall allow the Admin to assign roles to system users. |
| FR-ADM-09 | The system shall allow the Admin to activate and deactivate system user accounts. |
| FR-ADM-10 | The system shall allow the Admin to view payment records. |
| FR-ADM-11 | The system shall allow the Admin to monitor payment statuses. |
| FR-ADM-12 | The system shall allow the Admin to generate reports about gym activities. |
| FR-ADM-13 | The system shall allow the Admin to view recorded system activities. |

## 3. Use Cases

| ID | Use Case | Description |
|---|---|---|
| UC-ADM-01 | Log In | Allows the Admin to access the system using valid login credentials. |
| UC-ADM-02 | Manage Members | Allows the Admin to add, view, update, and deactivate member records and check membership status. |
| UC-ADM-03 | Manage Membership Plans | Allows the Admin to create, update, and deactivate membership plans. |
| UC-ADM-04 | Manage Users | Allows the Admin to create and update user accounts, assign roles, and activate or deactivate accounts. |
| UC-ADM-05 | Monitor Payments | Allows the Admin to view payment records and monitor payment statuses. |
| UC-ADM-06 | Generate Reports | Allows the Admin to generate and view reports about gym activities. |
| UC-ADM-07 | View System Activities | Allows the Admin to review activities recorded by the system. |

## 4. Requirement Priority and Acceptance Criteria

| Requirement ID | Priority | Acceptance Criteria |
|---|---|---|
| FR-ADM-01 | High | The Admin can access the dashboard using valid credentials. Invalid credentials are rejected. |
| FR-ADM-02 | High | The system displays the registered member records to the Admin. |
| FR-ADM-03 | High | The Admin can add a member and update existing member information successfully. |
| FR-ADM-04 | Medium | The Admin can deactivate a member, and the updated status is displayed. |
| FR-ADM-05 | High | The Admin can create and update membership plans with valid information. |
| FR-ADM-06 | High | The system displays the correct membership status for each selected member. |
| FR-ADM-07 | High | The Admin can create and manage system user accounts. |
| FR-ADM-08 | High | The Admin can assign an available role to a system user. |
| FR-ADM-09 | Medium | The Admin can activate or deactivate a user account, and the account status is updated. |
| FR-ADM-10 | High | The system displays available payment records and their details. |
| FR-ADM-11 | High | The system displays the correct status for each payment record. |
| FR-ADM-12 | Medium | The system generates and displays the report selected by the Admin. |
| FR-ADM-13 | Medium | The Admin can view recorded system activities with their relevant details. |

## 5. Data Requirements

The system should store and manage the following information:

**Admin Information**
- Admin ID
- Full name
- Username
- Email
- Password hash

**Member Information**
- Member ID
- Full name
- Phone number
- Email
- Address
- Registration date
- Membership status

**Membership Plan Information**
- Plan ID
- Plan name
- Duration
- Price
- Description
- Plan status

**User Information**
- User ID
- Full name
- Username
- Email
- Password hash
- Role
- Account status

**Payment Information**
- Payment ID
- Member ID
- Amount
- Payment date
- Payment method
- Payment status

**System Activity Information**
- Activity ID
- User ID
- Activity description
- Date and time

**Data Protection Rule:** Passwords must be stored as securely hashed values rather than plain text.

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-ADM-01 | Security | Only authenticated and authorized users shall access administrative functions. |
| NFR-ADM-02 | Performance | The system should respond to normal administrative requests within 3 seconds under normal operating conditions. |
| NFR-ADM-03 | Usability | The administrative interface should be clear, consistent, and easy to use. |
| NFR-ADM-04 | Reliability | The system shall save valid information accurately and prevent unauthorized or incomplete updates. |
| NFR-ADM-05 | Data Protection | Passwords shall be securely hashed, and sensitive information shall be protected from unauthorized access. |
| NFR-ADM-06 | Availability | The system should be available during the gym's normal working hours. |
| NFR-ADM-07 | Maintainability | The system should be organized so that authorized developers can update and maintain it easily. |

## 7. Detailed Use Case Specifications

### UC-ADM-01: Log In

**Actor:** Admin

**Description:** Allows the Admin to access the system using valid login credentials.

**Precondition:** The Admin must have an active account.

**Main Flow:**
1. The Admin opens the login page.
2. The Admin enters a username and password.
3. The Admin clicks the login button.
4. The system validates the entered credentials.
5. The system opens the Admin dashboard.

**Alternative Flow:**
- If the login credentials are incorrect, the system displays an appropriate error message.
- If the account is inactive, the system denies access.

**Postcondition:** The Admin successfully accesses the system.

### UC-ADM-02: Manage Members

**Actor:** Admin

**Description:** Allows the Admin to manage member information and check membership status.

**Precondition:** The Admin must be logged in.

**Main Flow:**
1. The Admin opens the member management section.
2. The system displays the registered member list.
3. The Admin selects a member or chooses to add a new member.
4. The Admin views, adds, updates, or deactivates the selected member record.
5. The Admin enters or updates the required information.
6. The system validates and saves the changes.
7. The system displays a confirmation message.

**Alternative Flow:**
- If required information is missing, the system asks the Admin to complete it.
- If the selected member does not exist, the system displays an appropriate message.

**Postcondition:** Member information and membership status are available in the system.

### UC-ADM-03: Manage Membership Plans

**Actor:** Admin

**Description:** Allows the Admin to create, update, and deactivate membership plans.

**Precondition:** The Admin must be logged in.

**Main Flow:**
1. The Admin opens the membership plan section.
2. The system displays the available membership plans.
3. The Admin chooses to create, update, or deactivate a plan.
4. The Admin enters or updates the plan details.
5. The system validates the plan information.
6. The system saves the changes.
7. The system displays a confirmation message.

**Alternative Flow:**
- If the entered information is invalid, the system displays an error message.
- If the selected plan does not exist, the system displays an appropriate message.

**Postcondition:** The membership plan information and status are updated.

### UC-ADM-04: Manage Users

**Actor:** Admin

**Description:** Allows the Admin to create and manage system user accounts, assign roles, and control account status.

**Precondition:** The Admin must be logged in.

**Main Flow:**
1. The Admin opens the user management section.
2. The system displays the registered system users.
3. The Admin chooses to create or update a user account.
4. The Admin enters the required user information.
5. The Admin assigns an appropriate role.
6. The Admin activates or deactivates the account when necessary.
7. The system validates and saves the information.
8. The system displays a confirmation message.

**Alternative Flow:**
- If the username already exists, the system displays an error message.
- If required information is missing, the system asks the Admin to complete it.
- If the assigned role is invalid, the system rejects the change.

**Postcondition:** The user account, assigned role, and account status are updated.

### UC-ADM-05: Monitor Payments

**Actor:** Admin

**Description:** Allows the Admin to view payment records and monitor their statuses.

**Precondition:** The Admin must be logged in.

**Main Flow:**
1. The Admin opens the payment management section.
2. The system displays available payment records.
3. The Admin selects a payment record.
4. The system displays the payment details and status.
5. The Admin reviews the payment information.

**Alternative Flow:**
- If no payment records are available, the system displays an appropriate message.
- If the selected record does not exist, the system displays an error message.

**Postcondition:** The Admin can view and monitor payment information.

### UC-ADM-06: Generate Reports

**Actor:** Admin

**Description:** Allows the Admin to generate and view reports about gym activities.

**Precondition:** The Admin must be logged in.

**Main Flow:**
1. The Admin opens the reports section.
2. The system displays available report types.
3. The Admin selects a report type.
4. The system collects the required information.
5. The system generates the selected report.
6. The system displays the report to the Admin.

**Alternative Flow:**
- If no matching information is available, the system displays an appropriate message.
- If the report cannot be generated, the system displays an error message.

**Postcondition:** The selected report is generated and displayed.

### UC-ADM-07: View System Activities

**Actor:** Admin

**Description:** Allows the Admin to view activities recorded by the system.

**Precondition:** The Admin must be logged in.

**Main Flow:**
1. The Admin opens the system activities section.
2. The system retrieves recorded activities.
3. The system displays activity details, including the user, activity description, and date and time.
4. The Admin reviews the recorded activities.

**Alternative Flow:**
- If no activities are recorded, the system displays an appropriate message.
- If activity records cannot be retrieved, the system displays an error message.

**Postcondition:** The Admin can review recorded system activities.

## 8. Business Rules and Traceability Matrix

### 8.1 Business Rules

| ID | Business Rule |
|---|---|
| BR-ADM-01 | Only authorized Admin users can access administrative functions. |
| BR-ADM-02 | Each system user must have a unique username. |
| BR-ADM-03 | Every system user must have an assigned role. |
| BR-ADM-04 | Required information must be entered before a record can be saved. |
| BR-ADM-05 | Membership plans must have a valid duration and price. |
| BR-ADM-06 | Deactivated membership plans cannot be selected for new registrations. |
| BR-ADM-07 | Inactive user accounts cannot log in to the system. |
| BR-ADM-08 | Payment records must be retained for future reference. |
| BR-ADM-09 | Important system activities must be recorded for monitoring purposes. |
| BR-ADM-10 | User passwords must not be stored as plain text. |

### 8.2 Traceability Matrix

| Requirement ID | Related Use Case |
|---|---|
| FR-ADM-01 | UC-ADM-01 |
| FR-ADM-02, FR-ADM-03, FR-ADM-04, FR-ADM-06 | UC-ADM-02 |
| FR-ADM-05 | UC-ADM-03 |
| FR-ADM-07, FR-ADM-08, FR-ADM-09 | UC-ADM-04 |
| FR-ADM-10, FR-ADM-11 | UC-ADM-05 |
| FR-ADM-12 | UC-ADM-06 |
| FR-ADM-13 | UC-ADM-07 |

**End of Admin Requirements Specification**
