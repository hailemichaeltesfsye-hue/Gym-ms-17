# Gym Membership Management System
# Admin Requirements

## 1. Actor Description

**Actor Name:** Admin

**Description:**

The Admin manages the Gym Membership Management System and makes sure everything runs properly. The Admin manages members, membership plans, system users, and monitors gym activities.

**Main Responsibilities:**
- Manage member information.
- Create and update membership plans.
- Manage Cashier and Trainer accounts.
- Assign user roles and permissions.
- Monitor membership and payment records.
- View gym reports and activities.

## 2. Functional Requirements

| ID | Requirement |
|---|---|
| FR-ADM-01 | The system shall allow the Admin to log in. |
| FR-ADM-02 | The Admin shall be able to view member records. |
| FR-ADM-03 | The Admin shall be able to add and update members. |
| FR-ADM-04 | The Admin shall be able to deactivate member records. |
| FR-ADM-05 | The Admin shall be able to create and update membership plans. |
| FR-ADM-06 | The Admin shall be able to view membership status. |
| FR-ADM-07 | The Admin shall be able to create and manage user accounts. |
| FR-ADM-08 | The Admin shall be able to assign roles to users. |
| FR-ADM-09 | The Admin shall be able to activate and deactivate user accounts. |
| FR-ADM-10 | The Admin shall be able to view payment records. |
| FR-ADM-11 | The Admin shall be able to monitor payment status. |
| FR-ADM-12 | The Admin shall be able to generate gym reports. |
| FR-ADM-13 | The Admin shall be able to view system activities. |

## 3. Use Cases

| ID | Use Case | Description |
|---|---|---|
| UC-ADM-01 | Log In | Access the system using login details. |
| UC-ADM-02 | Manage Members | Add, view, update, and deactivate members. |
| UC-ADM-03 | Manage Membership Plans | Create, update, and deactivate plans. |
| UC-ADM-04 | Manage Users | Create accounts and assign user roles. |
| UC-ADM-05 | Monitor Payments | View payment records and statuses. |
| UC-ADM-06 | Generate Reports | View reports about gym activities. |
| UC-ADM-07 | View System Activities | Check activities performed by users. |

## 4. Requirement Priority and Acceptance Criteria

| Requirement ID | Priority | Acceptance Criteria |
|---|---|---|
| FR-ADM-01 | High | Admin can log in with correct details. |
| FR-ADM-02 | High | The system displays registered members. |
| FR-ADM-03 | High | Admin can add and update member information. |
| FR-ADM-04 | Medium | Admin can deactivate a member. |
| FR-ADM-05 | High | Admin can create and update membership plans. |
| FR-ADM-06 | High | The system displays the correct membership status. |
| FR-ADM-07 | High | Admin can create user accounts. |
| FR-ADM-08 | High | Admin can assign roles to users. |
| FR-ADM-09 | Medium | Admin can activate or deactivate accounts. |
| FR-ADM-10 | High | Admin can view payment records. |
| FR-ADM-11 | High | Payment statuses are displayed correctly. |
| FR-ADM-12 | Medium | The system generates the selected report. |
| FR-ADM-13 | Medium | Admin can view recorded system activities. |

## 5. Data Requirements

The system should store the following information:

**Admin Information**
- Admin ID
- Full name
- Username
- Email
- Password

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

**User Information**
- User ID
- Full name
- Username
- Email
- Password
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

## 6. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-ADM-01 | Security | Only authorized users can access the system. |
| NFR-ADM-02 | Performance | The system should respond quickly to user requests. |
| NFR-ADM-03 | Usability | The system should be simple and easy to use. |
| NFR-ADM-04 | Reliability | The system should save information correctly. |
| NFR-ADM-05 | Data Protection | User passwords and private information must be protected. |
| NFR-ADM-06 | Availability | The system should be available during gym working hours. |
| NFR-ADM-07 | Maintainability | The system should be easy to update and maintain. |

## 7. Detailed Use Case Specifications

### UC-ADM-01: Log In

**Actor:** Admin

**Description:** Allows the Admin to access the system.

**Precondition:** The Admin must have an active account.

**Main Flow:**
1. Admin opens the login page.
2. Admin enters username and password.
3. Admin clicks the login button.
4. The system checks the information.
5. The system opens the Admin dashboard.

**Alternative Flow:**
- If the login details are incorrect, the system displays an error message.

**Postcondition:** Admin successfully enters the system.

### UC-ADM-02: Manage Members

**Actor:** Admin

**Description:** Allows the Admin to manage member information.

**Precondition:** Admin must be logged in.

**Main Flow:**
1. Admin opens the member section.
2. The system displays the member list.
3. Admin chooses to add, view, update, or deactivate a member.
4. Admin enters or changes the required information.
5. The system saves the changes.
6. The system displays a confirmation message.

**Alternative Flow:**
- If required information is missing, the system asks Admin to complete it.

**Postcondition:** Member information is updated.

### UC-ADM-03: Manage Membership Plans

**Actor:** Admin

**Description:** Allows the Admin to manage membership plans.

**Precondition:** Admin must be logged in.

**Main Flow:**
1. Admin opens the membership plan section.
2. The system displays available plans.
3. Admin chooses to create or update a plan.
4. Admin enters the plan details.
5. The system saves the information.
6. The system displays a confirmation message.

**Alternative Flow:**
- If the information is invalid, the system displays an error message.

**Postcondition:** Membership plans are updated.

### UC-ADM-04: Manage Users

**Actor:** Admin

**Description:** Allows the Admin to manage Cashier and Trainer accounts.

**Precondition:** Admin must be logged in.

**Main Flow:**
1. Admin opens user management.
2. The system displays registered users.
3. Admin chooses to create or update an account.
4. Admin enters user details.
5. Admin assigns a role.
6. The system saves the information.

**Alternative Flow:**
- If the username already exists, the system displays an error message.

**Postcondition:** User account information is saved.

### UC-ADM-05: Monitor Payments

**Actor:** Admin

**Description:** Allows the Admin to check payment records.

**Precondition:** Admin must be logged in.

**Main Flow:**
1. Admin opens the payment section.
2. The system displays payment records.
3. Admin selects a payment record.
4. The system displays its details and status.
5. Admin reviews the information.

**Alternative Flow:**
- If no records are available, the system displays a message.

**Postcondition:** Admin can view payment information.

### UC-ADM-06: Generate Reports

**Actor:** Admin

**Description:** Allows the Admin to view reports about gym activities.

**Precondition:** Admin must be logged in.

**Main Flow:**
1. Admin opens the reports section.
2. The system displays available report types.
3. Admin selects a report.
4. The system collects the required information.
5. The system generates and displays the report.

**Alternative Flow:**
- If no matching information is available, the system displays a message.

**Postcondition:** The selected report is displayed.

## 8. Business Rules and Traceability Matrix

### 8.1 Business Rules

| ID | Business Rule |
|---|---|
| BR-ADM-01 | Only authorized Admin users can access administrative functions. |
| BR-ADM-02 | Each system user must have a unique username. |
| BR-ADM-03 | Every user must have an assigned role. |
| BR-ADM-04 | Required information must be entered before saving a record. |
| BR-ADM-05 | Membership plans must have a valid duration and price. |
| BR-ADM-06 | Deactivated plans cannot be used for new registrations. |
| BR-ADM-07 | Inactive user accounts cannot log in. |
| BR-ADM-08 | Payment records must be kept for future reference. |
| BR-ADM-09 | Important system activities must be recorded. |

### 8.2 Traceability Matrix

| Requirement ID | Related Use Case |
|---|---|
| FR-ADM-01 | UC-ADM-01 |
| FR-ADM-02, FR-ADM-03, FR-ADM-04 | UC-ADM-02 |
| FR-ADM-05, FR-ADM-06 | UC-ADM-03 |
| FR-ADM-07, FR-ADM-08, FR-ADM-09 | UC-ADM-04 |
| FR-ADM-10, FR-ADM-11 | UC-ADM-05 |
| FR-ADM-12 | UC-ADM-06 |
| FR-ADM-13 | UC-ADM-07 |

**End of Admin Requirements Document**
