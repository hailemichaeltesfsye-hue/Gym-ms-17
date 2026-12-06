# Gym Management System — Receptionist Requirements Specification

| Metadata | Details |
|---|---|
| **System Name** | Gym Management System (`Gym-ms-17`) |
| **Document Scope** | Actor Requirements Specification (ARS) |
| **Primary Actor** | Receptionist |
| **Related Actors** | Gym Member, Cashier, Gym Manager / Admin |
| **Document Version** | 2.0 |

## Receptionist Responsibilities

The Receptionist is responsible for registering new gym members, managing member information, assigning membership plans, checking membership status, assisting with membership renewals, providing payment receipts, viewing payment records, and recording member attendance.

The Receptionist may assist members with payment requests and access payment information when authorized. However, payment processing, financial transaction management, refunds, and cash reconciliation are handled by the Cashier.

## 1. Functional Requirements

### 1.1 Account Management

| ID | Requirement |
|---|---|
| FR-R01 | The system shall allow the Receptionist to log in using valid username and password credentials. |
| FR-R02 | The system shall allow the Receptionist to securely log out after using the system. |

### 1.2 Member Management

| ID | Requirement |
|---|---|
| FR-R03 | The system shall allow the Receptionist to register new gym members by entering their required information. |
| FR-R04 | The system shall allow the Receptionist to view registered member information. |
| FR-R05 | The system shall allow the Receptionist to update permitted member information, such as phone number and address. |
| FR-R06 | The system shall allow the Receptionist to search for members by name or Member ID. |

### 1.3 Membership Management

| ID | Requirement |
|---|---|
| FR-R07 | The system shall allow the Receptionist to assign an available membership plan to a registered member. |
| FR-R08 | The system shall allow the Receptionist to check members' membership status, plan details, and expiration dates. |
| FR-R09 | The system shall allow the Receptionist to initiate membership renewal requests by selecting an available membership plan for a member. |

### 1.4 Payment and Receipt Support

| ID | Requirement |
|---|---|
| FR-R10 | The system shall allow the Receptionist to submit or refer member payment requests to the Cashier for processing. |
| FR-R11 | The system shall generate a receipt automatically after the Cashier successfully processes a payment. |
| FR-R12 | The system shall allow the Receptionist to access, print, or provide receipts generated for successful payments. |
| FR-R13 | The system shall allow the Receptionist to view authorized member payment records and payment statuses without modifying financial transactions. |

### 1.5 Attendance Management

| ID | Requirement |
|---|---|
| FR-R14 | The system shall allow the Receptionist to record member attendance when members arrive at the gym. |

## 2. Requirement Priorities and Acceptance Criteria

### FR-R01: Receptionist Login

**Priority:** High

**Acceptance Criteria:**
- The system shall allow authorized Receptionists to log in using valid credentials.
- The system shall reject incorrect login credentials.
- The system shall display an appropriate error message when login fails.
- The system shall prevent unauthorized users from accessing Receptionist functions.

### FR-R02: Receptionist Logout

**Priority:** High

**Acceptance Criteria:**
- The system shall provide a logout option to authenticated Receptionists.
- The system shall terminate the active session after logout.
- The system shall redirect the Receptionist to the login page.
- The system shall prevent access to protected functions after logout.

### FR-R03: Register Member

**Priority:** High

**Acceptance Criteria:**
- The system shall provide a registration form for new gym members.
- The system shall validate all required registration information.
- The system shall check for existing Member IDs, usernames, and email addresses where applicable.
- The system shall create a member record when all required information is valid.
- The system shall display an appropriate error message when information is missing, invalid, or duplicated.

### FR-R04: View Member Information

**Priority:** High

**Acceptance Criteria:**
- The system shall display registered member information.
- The system shall display relevant personal and membership details.
- The system shall display accurate and up-to-date information.
- The system shall restrict access to authorized Receptionists.

### FR-R05: Update Member Information

**Priority:** Medium

**Acceptance Criteria:**
- The system shall allow the Receptionist to update permitted member information.
- The system shall validate updated information before saving it.
- The system shall save valid changes.
- The system shall prevent unauthorized changes to restricted account information.
- The system shall display a confirmation message after successful updates.

### FR-R06: Search Member

**Priority:** High

**Acceptance Criteria:**
- The system shall allow the Receptionist to search members by name or Member ID.
- The system shall display matching search results.
- The system shall display an appropriate message when no matching member is found.
- The system shall display search results within 2 seconds under normal operating conditions.

### FR-R07: Assign Membership Plan

**Priority:** High

**Acceptance Criteria:**
- The system shall display available membership plans.
- The system shall allow the Receptionist to select a plan for a registered member.
- The system shall display the selected plan's duration and price.
- The system shall save the membership assignment.
- The system shall maintain accurate membership start dates, expiration dates, and status.
- The system shall not activate a membership that requires payment until successful payment confirmation is received.

### FR-R08: Check Membership Status

**Priority:** High

**Acceptance Criteria:**
- The system shall allow the Receptionist to view a member's membership status.
- The system shall display the membership plan, start date, and expiration date.
- The system shall indicate whether the membership is active, expired, pending, or suspended.
- The system shall display accurate membership information.

### FR-R09: Initiate Membership Renewal

**Priority:** High

**Acceptance Criteria:**
- The system shall allow the Receptionist to initiate a membership renewal request for a member.
- The system shall display available renewal plans.
- The system shall display the selected plan and required payment amount.
- The system shall send or refer the renewal request to the Cashier for payment processing.
- The system shall update membership information only after successful payment confirmation.
- The system shall display the renewal status.

### FR-R10: Submit Payment Request

**Priority:** High

**Acceptance Criteria:**
- The system shall allow the Receptionist to refer a member's payment request to the Cashier.
- The system shall provide the relevant member and membership information to support payment processing.
- The system shall not allow the Receptionist to independently process or modify financial transactions.
- The system shall display the payment status when it becomes available.

### FR-R11: Generate Receipt

**Priority:** High

**Acceptance Criteria:**
- The system shall generate a receipt after successful payment processing by the Cashier.
- Each receipt shall have a unique receipt number.
- The receipt shall include relevant payment information.
- The system shall not generate a successful payment receipt for failed or unconfirmed payments.

### FR-R12: Print or Provide Receipt

**Priority:** Medium

**Acceptance Criteria:**
- The system shall allow the Receptionist to access receipts for successful payments.
- The system shall allow the Receptionist to print or provide a receipt to the member.
- The system shall allow authorized access to previously generated receipts.
- The system shall maintain the original payment and receipt records.

### FR-R13: View Payment Records

**Priority:** Medium

**Acceptance Criteria:**
- The system shall allow the Receptionist to view authorized member payment records.
- Each record shall display the payment date, amount, payment method, and payment status.
- The system shall prevent the Receptionist from modifying financial transactions.
- The system shall display an appropriate message when no payment records are available.

### FR-R14: Record Attendance

**Priority:** High

**Acceptance Criteria:**
- The system shall allow the Receptionist to record member attendance.
- The system shall associate each attendance record with a valid member.
- The system shall record the attendance date and time.
- The system shall prevent duplicate attendance records for the same member and attendance session.
- The system shall save attendance records accurately.

## 3. Data Requirements

### 3.1 Receptionist Account Information

The system shall maintain the following information for each Receptionist account:

- **Receptionist ID:** A unique identifier assigned to each Receptionist.
- **Full Name:** The Receptionist's full name.
- **Username:** A unique username used for login.
- **Password Hash:** A securely stored password hash used for authentication.
- **Account Status:** Indicates whether the account is active or inactive.

### 3.2 Member Information

The system shall maintain the following member information:

- **Member ID:** A unique identifier assigned to each member.
- **Full Name:** The member's full name.
- **Phone Number:** The member's contact number.
- **Email Address:** The member's email address.
- **Address:** The member's residential address.
- **Registration Date:** The date the member registered.

### 3.3 Membership Information

The system shall maintain the following membership information:

- **Membership ID:** A unique identifier for each membership.
- **Member ID:** Identifies the member associated with the membership.
- **Plan ID:** Identifies the selected membership plan.
- **Start Date:** The date the membership begins.
- **Expiration Date:** The date the membership ends.
- **Membership Status:** Indicates whether the membership is active, expired, pending, or suspended.

### 3.4 Payment Information

The system shall provide access to relevant payment information:

- **Payment ID:** A unique identifier for each payment.
- **Member ID:** Identifies the member associated with the payment.
- **Amount:** The amount paid.
- **Payment Date:** The date the payment was processed or recorded.
- **Payment Method:** The method used for payment.
- **Payment Status:** Indicates whether the payment is successful, pending, or failed.

The Receptionist shall have authorized read-only access to payment information. Financial transaction records shall be managed by the Cashier and other authorized staff.

### 3.5 Receipt Information

The system shall maintain the following receipt information:

- **Receipt ID:** A unique identifier for each receipt.
- **Receipt Number:** A unique reference number assigned to the receipt.
- **Payment ID:** Identifies the successful payment associated with the receipt.
- **Member ID:** Identifies the member associated with the receipt.
- **Amount:** The amount paid.
- **Issue Date:** The date the receipt was generated.

### 3.6 Attendance Information

The system shall maintain the following attendance information:

- **Attendance ID:** A unique identifier for each attendance record.
- **Member ID:** Identifies the member attending the gym.
- **Attendance Date:** The date of attendance.
- **Check-in Time:** The time the member arrived.
- **Attendance Status:** Indicates the recorded attendance status.

### 3.7 Data Validation and Constraints

- Each member shall have a unique Member ID.
- Each membership shall be associated with a valid member and membership plan.
- Required member information shall not be left empty.
- Email addresses shall follow a valid email format.
- Phone numbers shall follow the accepted phone number format.
- Each payment shall be associated with a valid member.
- Each receipt shall be associated with a successful payment.
- Each receipt shall have a unique receipt number.
- Each attendance record shall be associated with a valid member.
- The system shall prevent duplicate attendance records for the same member and session.
- Passwords shall be stored securely using password hashing and shall never be stored as plain text.

### 3.8 Data Access and Security

- Only authorized Receptionists shall access Receptionist functions.
- Receptionists shall only update member information they are permitted to modify.
- Receptionists shall have read-only access to authorized payment and receipt records.
- Receptionists shall not process refunds, modify payment amounts, or alter financial transaction records.
- Only authorized staff shall modify membership and payment records.
- The system shall maintain records of important Receptionist activities.

## 4. Non-Functional Requirements

### 4.1 Performance Requirements

- **NFR-R01:** The system shall display member search results and profiles within 2 seconds under normal operating conditions.
- **NFR-R02:** The system shall process member registration and information updates within 3 seconds under normal operating conditions.
- **NFR-R03:** The system shall display membership and payment information within 3 seconds under normal operating conditions.

### 4.2 Security Requirements

- **NFR-R04:** The system shall allow only authorized Receptionists to access Receptionist functions.
- **NFR-R05:** The system shall protect member personal information and payment records from unauthorized access.
- **NFR-R06:** The system shall enforce role-based access control for Receptionist operations.
- **NFR-R07:** The system shall securely store authentication credentials using password hashing.

### 4.3 Usability Requirements

- **NFR-R08:** The system shall provide an easy-to-use interface for managing member information, memberships, and attendance.
- **NFR-R09:** The system shall provide clear messages for successful and unsuccessful operations.
- **NFR-R10:** The system shall allow the Receptionist to navigate between available functions easily.

### 4.4 Reliability and Availability Requirements

- **NFR-R11:** The system shall maintain accurate and consistent member, membership, payment, receipt, and attendance records.
- **NFR-R12:** The system shall protect stored records against data loss during normal system operations.
- **NFR-R13:** The system shall be available during gym operating hours, except during scheduled maintenance or unexpected interruptions.

### 4.5 Audit and Integrity Requirements

- **NFR-R14:** The system shall maintain an audit trail of important Receptionist activities, including member updates, membership assignments, renewal requests, and attendance records.
- **NFR-R15:** The system shall prevent duplicate payment requests and shall provide receipts only for successfully confirmed payments.

## 5. Detailed Use Case Specifications

### 5.1 Use Case: Log In

**Use Case ID:** UC-R01  
**Primary Actor:** Receptionist  
**Description:** Allows an authorized Receptionist to access the system.

**Preconditions:**
- The Receptionist has an active account.
- The system is available.

**Main Flow:**
1. The Receptionist opens the login page.
2. The system displays the login form.
3. The Receptionist enters a username and password.
4. The Receptionist submits the login form.
5. The system verifies the credentials.
6. The system grants access to authorized Receptionist functions.
7. The system displays the Receptionist dashboard.

**Alternative Flows:**
- If the credentials are incorrect, the system displays an error message.
- If required information is missing, the system asks the Receptionist to complete the form.
- If the account is inactive, the system denies access.

**Postconditions:**
- The Receptionist is successfully authenticated.
- An authorized system session is established.

### 5.2 Use Case: Log Out

**Use Case ID:** UC-R02  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to securely end the current session.

**Preconditions:**
- The Receptionist is logged in.

**Main Flow:**
1. The Receptionist selects the logout option.
2. The system terminates the active session.
3. The system redirects the Receptionist to the login page.
4. The system displays a logout confirmation message.

**Alternative Flows:**
- If the session has already expired, the system redirects the Receptionist to the login page.

**Postconditions:**
- The Receptionist's session is terminated.
- Protected functions are no longer accessible until the next login.

### 5.3 Use Case: Register Member

**Use Case ID:** UC-R03  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to register a new gym member.

**Preconditions:**
- The Receptionist is logged in.
- The system is available.
- The member does not already have an account.

**Main Flow:**
1. The Receptionist opens the member registration page.
2. The system displays the registration form.
3. The Receptionist enters the member's required information.
4. The Receptionist submits the form.
5. The system validates the submitted information.
6. The system checks for duplicate member information.
7. The system creates a new member record.
8. The system assigns a unique Member ID.
9. The system displays a successful registration message.

**Alternative Flows:**
- If required information is missing, the system asks the Receptionist to complete it.
- If information is invalid, the system displays an appropriate error message.
- If a duplicate username or email address is found, the system requests different information.

**Postconditions:**
- A new member account is created.
- The member information is stored securely.

### 5.4 Use Case: View Member Information

**Use Case ID:** UC-R04  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to view registered member information.

**Preconditions:**
- The Receptionist is logged in.
- The member has an existing record.

**Main Flow:**
1. The Receptionist opens the member management page.
2. The Receptionist selects a member.
3. The system retrieves the member's information.
4. The system displays the member's personal and relevant membership information.
5. The Receptionist reviews the information.

**Alternative Flows:**
- If the member record does not exist, the system displays an appropriate message.
- If the system cannot retrieve the information, it displays an error message.

**Postconditions:**
- The member's information is displayed.
- No member information is changed.

### 5.5 Use Case: Update Member Information

**Use Case ID:** UC-R05  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to update permitted member information.

**Preconditions:**
- The Receptionist is logged in.
- The member has an existing record.

**Main Flow:**
1. The Receptionist searches for and selects a member.
2. The system displays the member's current information.
3. The Receptionist selects the permitted information to update.
4. The Receptionist enters the updated information.
5. The Receptionist submits the changes.
6. The system validates the updated information.
7. The system saves the valid changes.
8. The system displays an update confirmation message.

**Alternative Flows:**
- If the submitted information is invalid, the system displays an error message.
- If required information is missing, the system asks the Receptionist to complete it.
- If the Receptionist attempts to update restricted information, the system rejects the change.

**Postconditions:**
- Valid member information is updated.
- The system records the update in the audit trail.

### 5.6 Use Case: Search Member

**Use Case ID:** UC-R06  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to search for registered gym members.

**Preconditions:**
- The Receptionist is logged in.
- Member records are available in the system.

**Main Flow:**
1. The Receptionist opens the member search page.
2. The system displays the search field.
3. The Receptionist enters a member name or Member ID.
4. The Receptionist submits the search request.
5. The system searches the member records.
6. The system displays matching results.

**Alternative Flows:**
- If no matching member is found, the system displays a message.
- If the search input is empty, the system asks the Receptionist to enter a search value.

**Postconditions:**
- Matching member records are displayed.
- No member information is changed.

### 5.7 Use Case: Assign Membership Plan

**Use Case ID:** UC-R07  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to assign an available membership plan to a registered member.

**Preconditions:**
- The Receptionist is logged in.
- The member has a registered account.
- Available membership plans exist.

**Main Flow:**
1. The Receptionist searches for and selects a member.
2. The system displays the member's information.
3. The Receptionist opens the membership assignment page.
4. The system displays available membership plans.
5. The Receptionist selects a membership plan.
6. The system displays the plan duration and price.
7. The Receptionist confirms the assignment.
8. The system creates the membership record with the appropriate status.
9. The system displays an assignment confirmation message.

**Alternative Flows:**
- If no membership plans are available, the system displays an appropriate message.
- If the member already has an active membership, the system displays the current membership information and prevents an invalid duplicate assignment.
- If payment is required but not confirmed, the membership remains pending.

**Postconditions:**
- The membership assignment is recorded.
- Membership activation follows the payment confirmation rules.

### 5.8 Use Case: Check Membership Status

**Use Case ID:** UC-R08  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to check a member's current membership information.

**Preconditions:**
- The Receptionist is logged in.
- The member has a registered account.

**Main Flow:**
1. The Receptionist searches for and selects a member.
2. The system retrieves the member's membership information.
3. The system displays the membership plan.
4. The system displays the membership start date and expiration date.
5. The system displays the current membership status.

**Alternative Flows:**
- If the member has no membership record, the system displays an appropriate message.
- If the membership information is unavailable, the system displays an error message.

**Postconditions:**
- The Receptionist has viewed the member's membership information.
- No membership information is changed.

### 5.9 Use Case: Renew Membership

**Use Case ID:** UC-R09  
**Primary Actor:** Receptionist  
**Supporting Actor:** Cashier  
**Description:** Allows the Receptionist to initiate a membership renewal request for a member.

**Preconditions:**
- The Receptionist is logged in.
- The member has an existing membership record.
- Available renewal plans exist.

**Main Flow:**
1. The Receptionist searches for and selects the member.
2. The system displays the member's current membership information.
3. The Receptionist opens the renewal page.
4. The system displays available renewal plans.
5. The Receptionist selects a renewal plan.
6. The system displays the renewal details and required payment amount.
7. The Receptionist submits the renewal request.
8. The system records the request as pending payment.
9. The Cashier processes the payment.
10. The system receives successful payment confirmation.
11. The system updates the membership expiration date and status.
12. The system displays a renewal confirmation message.

**Alternative Flows:**
- If no renewal plans are available, the system displays an appropriate message.
- If payment fails, the system keeps the renewal unsuccessful and does not extend the membership.
- If payment is pending, the renewal request remains pending until confirmation is received.

**Postconditions:**
- A renewal request is recorded.
- After successful payment confirmation, the membership is renewed.
- The payment transaction is managed by the Cashier.

### 5.10 Use Case: Submit Payment Request

**Use Case ID:** UC-R10  
**Primary Actor:** Receptionist  
**Supporting Actor:** Cashier  
**Description:** Allows the Receptionist to refer a member's payment request to the Cashier.

**Preconditions:**
- The Receptionist is logged in.
- The member has a valid registration or membership request.
- The required payment information is available.

**Main Flow:**
1. The Receptionist selects the member.
2. The system displays the relevant membership or service information.
3. The Receptionist selects the payment request option.
4. The system prepares the payment request with the relevant member and amount information.
5. The Receptionist refers the request to the Cashier.
6. The system makes the request available to the Cashier.
7. The Cashier processes the payment through the authorized payment function.
8. The system updates the payment status when confirmation is received.

**Alternative Flows:**
- If required payment information is missing, the system asks for the missing information.
- If the request cannot be submitted, the system displays an appropriate error message.
- If payment fails, the system records the failure status.

**Postconditions:**
- The payment request is submitted to the Cashier.
- The Receptionist does not directly modify the financial transaction.

### 5.11 Use Case: Generate Receipt

**Use Case ID:** UC-R11  
**Primary Actor:** System  
**Supporting Actor:** Cashier  
**Description:** Allows the system to generate a receipt after successful payment processing.

**Preconditions:**
- The Cashier has successfully processed a payment.
- The system has received payment confirmation.
- The payment record exists.

**Main Flow:**
1. The system receives successful payment confirmation.
2. The system retrieves the payment details.
3. The system assigns a unique receipt number.
4. The system generates the receipt.
5. The system stores the receipt record.
6. The system makes the receipt available to authorized staff.

**Alternative Flows:**
- If payment is pending or failed, the system does not generate a successful payment receipt.
- If receipt generation fails, the system displays or records an error for authorized staff to resolve.

**Postconditions:**
- A receipt is generated and stored for the successful payment.
- The receipt is available to authorized staff.

### 5.12 Use Case: Print or Provide Receipt

**Use Case ID:** UC-R12  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to provide a generated payment receipt to a member.

**Preconditions:**
- The Receptionist is logged in.
- A receipt exists for a successful payment.

**Main Flow:**
1. The Receptionist searches for the member or payment record.
2. The system displays available successful payment receipts.
3. The Receptionist selects the required receipt.
4. The system displays the receipt details.
5. The Receptionist prints or provides the receipt to the member.

**Alternative Flows:**
- If no receipt exists, the system displays an appropriate message.
- If the selected payment is not successful, the system does not provide a successful payment receipt.
- If printing fails, the system displays an error message.

**Postconditions:**
- The receipt is provided to the member.
- The original payment and receipt records remain unchanged.

### 5.13 Use Case: View Payment History

**Use Case ID:** UC-R13  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to view authorized payment records associated with a member.

**Preconditions:**
- The Receptionist is logged in.
- The member has an existing record.

**Main Flow:**
1. The Receptionist searches for and selects a member.
2. The Receptionist opens the payment history section.
3. The system retrieves the member's authorized payment records.
4. The system displays the payment date, amount, payment method, and payment status.
5. The Receptionist reviews the records.

**Alternative Flows:**
- If no payment records are available, the system displays an appropriate message.
- If access is not authorized, the system denies the request.

**Postconditions:**
- The payment records are displayed.
- No financial transaction is modified.

### 5.14 Use Case: Record Attendance

**Use Case ID:** UC-R14  
**Primary Actor:** Receptionist  
**Description:** Allows the Receptionist to record a member's arrival at the gym.

**Preconditions:**
- The Receptionist is logged in.
- The member has a registered account.

**Main Flow:**
1. The Receptionist searches for or selects the member.
2. The system displays the member's information and membership status.
3. The Receptionist selects the attendance recording option.
4. The system records the member's attendance date and check-in time.
5. The system confirms that attendance has been recorded.

**Alternative Flows:**
- If the member does not exist, the system displays an appropriate message.
- If attendance has already been recorded for the same session, the system prevents a duplicate record.
- If the membership is expired or suspended, the system displays a warning and follows the gym's attendance policy.

**Postconditions:**
- The attendance record is stored.
- The attendance record is associated with the correct member.

## 6. Business Rules and Traceability Matrix

### 6.1 Business Rules

The following business rules define the conditions and policies that the Gym Management System shall follow for Receptionist operations:

- **BR-R01:** Only authorized Receptionists shall access Receptionist functions.
- **BR-R02:** Each gym member shall have a unique Member ID.
- **BR-R03:** Required member information must be provided before a member account can be created.
- **BR-R04:** Member information shall be validated before it is saved.
- **BR-R05:** Only permitted member information shall be modified by the Receptionist.
- **BR-R06:** Only available membership plans shall be assigned to members.
- **BR-R07:** Membership activation and renewal shall follow successful payment confirmation rules.
- **BR-R08:** The Cashier shall be responsible for processing payments and managing financial transactions.
- **BR-R09:** The Receptionist shall not modify payment amounts, process refunds, or alter financial transaction records.
- **BR-R10:** A receipt shall be generated only after successful payment confirmation.
- **BR-R11:** Each receipt shall have a unique receipt number and shall be associated with a valid successful payment.
- **BR-R12:** The Receptionist shall have read-only access to authorized payment records.
- **BR-R13:** Each attendance record shall be associated with a valid member.
- **BR-R14:** The system shall prevent duplicate attendance records for the same member and session.
- **BR-R15:** Important Receptionist activities shall be recorded in the system audit trail.

### 6.2 Requirements Traceability Matrix

The following matrix connects each functional requirement to its corresponding detailed use case.

| Requirement ID | Functional Requirement | Use Case ID |
|---|---|---|
| FR-R01 | Receptionist Login | UC-R01 |
| FR-R02 | Receptionist Logout | UC-R02 |
| FR-R03 | Register Member | UC-R03 |
| FR-R04 | View Member Information | UC-R04 |
| FR-R05 | Update Member Information | UC-R05 |
| FR-R06 | Search Member | UC-R06 |
| FR-R07 | Assign Membership Plan | UC-R07 |
| FR-R08 | Check Membership Status | UC-R08 |
| FR-R09 | Initiate Membership Renewal | UC-R09 |
| FR-R10 | Submit Payment Request | UC-R10 |
| FR-R11 | Generate Receipt | UC-R11 |
| FR-R12 | Print or Provide Receipt | UC-R12 |
| FR-R13 | View Payment Records | UC-R13 |
| FR-R14 | Record Attendance | UC-R14 |

### 6.3 Business Rules Traceability

The following table connects business rules to the requirements they support.

| Business Rule ID | Related Requirement ID |
|---|---|
| BR-R01 | FR-R01, FR-R02 |
| BR-R02 | FR-R03, FR-R04 |
| BR-R03 | FR-R03 |
| BR-R04 | FR-R03, FR-R05 |
| BR-R05 | FR-R05 |
| BR-R06 | FR-R07, FR-R09 |
| BR-R07 | FR-R07, FR-R09 |
| BR-R08 | FR-R10, FR-R11 |
| BR-R09 | FR-R10, FR-R13 |
| BR-R10 | FR-R11, FR-R12 |
| BR-R11 | FR-R11, FR-R12 |
| BR-R12 | FR-R13 |
| BR-R13 | FR-R14 |
| BR-R14 | FR-R14 |
| BR-R15 | FR-R03, FR-R05, FR-R07, FR-R09, FR-R14 |
