# Gym Member Requirements

## 1. Actor Description

**Actor Name:** Gym Member

**Description:** A person who registers with the gym and uses the system to manage their account, view membership plans, check membership status, renew membership, and review payment history.

## 2. Functional Requirements

- **FR-M01:** The system shall allow new gym members to register their accounts.
- **FR-M02:** The system shall allow registered gym members to log in and log out.
- **FR-M03:** The system shall allow members to view available membership plans.
- **FR-M04:** The system shall allow members to view their membership status and details.
- **FR-M05:** The system shall allow members to request membership renewal.
- **FR-M06:** The system shall allow members to view their payment history.
- **FR-M07:** The system shall allow members to update their permitted personal information.

## 3. Use Cases

1. Register Account
2. Login
3. Logout
4. View Membership Plans
5. View Membership Status
6. Renew Membership
7. View Payment History
8. Update Profile

## 4. Requirement Priorities and Acceptance Criteria

### FR-M01: Member Registration

**Priority:** High

**Acceptance Criteria:**
- The system shall allow new members to enter the required registration information.
- The system shall validate the submitted information.
- The system shall check whether the username and email address are already registered.
- The system shall create a member account when all required information is valid.
- The system shall display an appropriate error message when required information is missing or invalid.

### FR-M02: Member Login and Logout

**Priority:** High

**Acceptance Criteria:**
- The system shall allow registered members to log in using valid credentials.
- The system shall reject incorrect login credentials.
- The system shall allow authenticated members to log out securely.
- The system shall prevent unauthenticated users from accessing member-only functions.

### FR-M03: View Membership Plans

**Priority:** Medium

**Acceptance Criteria:**
- The system shall display all available membership plans.
- Each plan shall display its name, duration, and price.
- Members shall be able to view the details of available plans.
- The system shall not display unavailable plans as selectable options.

### FR-M04: View Membership Status

**Priority:** High

**Acceptance Criteria:**
- The system shall display the member's current membership status.
- The system shall display the membership plan, start date, and expiration date.
- The system shall indicate whether the membership is active, expired, or pending.
- The displayed membership information shall belong to the authenticated member.

### FR-M05: Renew Membership

**Priority:** High

**Acceptance Criteria:**
- The system shall allow members to request membership renewal.
- The system shall display available renewal options.
- The system shall display the selected renewal plan and required payment amount.
- The system shall update the membership expiration date only after successful payment confirmation.
- The system shall display an appropriate renewal confirmation or failure message.
- The system shall keep the renewal request pending when payment has not yet been confirmed.

### FR-M06: View Payment History

**Priority:** Medium

**Acceptance Criteria:**
- The system shall display the member's previous payment records.
- Each payment record shall include the payment date, amount, payment method, and payment status.
- Members shall only be able to view their own payment history.
- The system shall display an appropriate message when no payment records are available.

### FR-M07: Update Personal Information

**Priority:** Medium

**Acceptance Criteria:**
- The system shall allow members to update their permitted personal information.
- The system shall validate updated information before saving it.
- The system shall save valid changes.
- The system shall prevent members from modifying restricted account or administrative information.
- The system shall display a confirmation message after successful updates.

## 5. Data Requirements

### 5.1 Member Information

The system shall store the following information for each gym member:

- **Member ID:** A unique identifier assigned to each member.
- **Full Name:** The member's first and last name.
- **Gender:** The member's gender.
- **Date of Birth:** The member's birth date.
- **Phone Number:** The member's contact number.
- **Email Address:** The member's email address.
- **Address:** The member's residential address.
- **Username:** A unique username used for login.
- **Password Hash:** A securely generated password hash used for account authentication.

### 5.2 Membership Information

The system shall maintain the following membership details:

- **Membership ID:** A unique identifier for each membership.
- **Member ID:** Identifies the member associated with the membership.
- **Membership Plan:** The selected membership plan.
- **Start Date:** The date the membership begins.
- **Expiration Date:** The date the membership ends.
- **Membership Status:** Indicates whether the membership is active, expired, or pending.

### 5.3 Membership Plan Information

The system shall maintain the following information for available membership plans:

- **Plan ID:** A unique identifier for each membership plan.
- **Plan Name:** The name of the membership plan.
- **Duration:** The length of the membership period.
- **Price:** The cost of the membership plan.
- **Plan Availability:** Indicates whether the plan is available for selection.

### 5.4 Payment Information

The system shall store the following payment details:

- **Payment ID:** A unique identifier for each payment.
- **Member ID:** Identifies the member associated with the payment.
- **Amount:** The amount paid by the member.
- **Payment Date:** The date the payment was made or recorded.
- **Payment Method:** The method used for payment.
- **Payment Status:** Indicates whether the payment is successful, pending, or failed.

### 5.5 Data Validation and Constraints

- Each member shall have a unique Member ID.
- Each member shall have a unique username.
- Each member account shall have a unique email address.
- Required member information shall not be left empty.
- Email addresses shall follow a valid email format.
- Phone numbers shall follow the accepted phone number format.
- Payment amounts shall be greater than zero.
- Each payment shall be associated with a valid member.
- Each membership shall be associated with a valid member and membership plan.
- Passwords shall be stored securely using password hashing and shall never be stored as plain text.

### 5.6 Data Access and Security

- Members shall only be allowed to view their own personal information.
- Members shall only be allowed to view their own membership details.
- Members shall only be allowed to view their own payment history.
- Members shall only be allowed to update information they are authorized to modify.
- The system shall protect member information from unauthorized access.
- Only authorized gym staff shall be allowed to modify membership and payment records.

## 6. Non-Functional Requirements

### 6.1 Performance Requirements

- **NFR-M01:** The system shall display member information within 3 seconds under normal operating conditions.
- **NFR-M02:** The system shall process member login requests within 3 seconds under normal operating conditions.
- **NFR-M03:** The system shall display membership plans and payment history within 3 seconds under normal operating conditions.

### 6.2 Security Requirements

- **NFR-M04:** The system shall protect member accounts through secure authentication.
- **NFR-M05:** The system shall store passwords using secure password hashing.
- **NFR-M06:** The system shall prevent members from accessing other members' personal and payment information.
- **NFR-M07:** The system shall protect member information against unauthorized access.

### 6.3 Usability Requirements

- **NFR-M08:** The system shall provide a simple and user-friendly interface.
- **NFR-M09:** The system shall provide clear messages for successful and unsuccessful operations.
- **NFR-M10:** The system shall allow members to navigate between available functions easily.

### 6.4 Reliability and Availability Requirements

- **NFR-M11:** The system shall maintain accurate member, membership, and payment records.
- **NFR-M12:** The system shall protect member data against loss during normal system operations.
- **NFR-M13:** The system shall be available to members during the gym's operating hours, except during scheduled maintenance.

### 6.5 Compatibility Requirements

- **NFR-M14:** The system shall work with commonly used modern web browsers.
- **NFR-M15:** The system shall provide an interface that can be accessed on desktop computers, tablets, and smartphones.

## 7. Detailed Use Case Specifications

### 7.1 Use Case: Register Account

**Use Case ID:** UC-M01  
**Primary Actor:** Gym Member  
**Description:** Allows a new gym member to create an account in the system.

**Preconditions:**
- The member does not already have an account.
- The system is available.

**Main Flow:**
1. The member opens the registration page.
2. The system displays the registration form.
3. The member enters the required personal information.
4. The member submits the registration form.
5. The system validates the submitted information.
6. The system checks whether the username and email address are already registered.
7. The system creates the member account.
8. The system displays a successful registration message.

**Alternative Flows:**
- If required information is missing, the system asks the member to complete it.
- If the submitted information is invalid, the system displays an appropriate error message.
- If the username or email address already exists, the system asks the member to use different information.

**Postconditions:**
- A new member account is created successfully.
- The member's information is stored securely in the system.

### 7.2 Use Case: Login

**Use Case ID:** UC-M02  
**Primary Actor:** Gym Member  
**Description:** Allows registered members to access their accounts.

**Preconditions:**
- The member has a registered account.
- The system is available.

**Main Flow:**
1. The member opens the login page.
2. The system displays the login form.
3. The member enters their username and password.
4. The member submits the login form.
5. The system verifies the login credentials.
6. The system grants access to the member's account.
7. The system displays the member dashboard.

**Alternative Flows:**
- If the username or password is incorrect, the system displays an error message.
- If required login information is missing, the system asks the member to enter it.

**Postconditions:**
- The member is successfully logged in.
- The member can access authorized account functions.

### 7.3 Use Case: Logout

**Use Case ID:** UC-M03  
**Primary Actor:** Gym Member  
**Description:** Allows a logged-in member to securely end their session.

**Preconditions:**
- The member is logged in.

**Main Flow:**
1. The member selects the logout option.
2. The system ends the member's session.
3. The system redirects the member to the login page.
4. The system displays a logout confirmation message.

**Alternative Flows:**
- If the session has already expired, the system redirects the member to the login page.

**Postconditions:**
- The member's session is ended.
- The member must log in again to access protected functions.

### 7.4 Use Case: View Membership Plans

**Use Case ID:** UC-M04  
**Primary Actor:** Gym Member  
**Description:** Allows members to view available gym membership plans.

**Preconditions:**
- The system is available.
- Membership plans have been added to the system.

**Main Flow:**
1. The member opens the membership plans page.
2. The system retrieves available membership plans.
3. The system displays the available plans.
4. The member selects a plan to view its details.
5. The system displays the selected plan's name, duration, and price.

**Alternative Flows:**
- If no membership plans are available, the system displays an appropriate message.

**Postconditions:**
- The member has viewed the available membership plans.
- No membership information is changed.

### 7.5 Use Case: View Membership Status

**Use Case ID:** UC-M05  
**Primary Actor:** Gym Member  
**Description:** Allows members to check their current membership information and status.

**Preconditions:**
- The member is logged in.
- The system is available.

**Main Flow:**
1. The member opens the membership status page.
2. The system retrieves the authenticated member's membership information.
3. The system displays the membership plan.
4. The system displays the membership start date and expiration date.
5. The system determines and displays the current membership status.

**Alternative Flows:**
- If the member has no membership record, the system displays a message indicating that no membership is available.

**Postconditions:**
- The member has viewed their membership information.
- No membership information is changed.

### 7.6 Use Case: Renew Membership

**Use Case ID:** UC-M06  
**Primary Actor:** Gym Member  
**Supporting Actor:** Cashier  
**Description:** Allows members to request renewal of their gym membership and complete the required payment process.

**Preconditions:**
- The member is logged in.
- The member has an existing membership record.
- Renewal options are available.
- The system is available.

**Main Flow:**
1. The member opens the membership renewal page.
2. The system displays available renewal options.
3. The member selects a renewal option.
4. The system displays the selected renewal details and required payment amount.
5. The member confirms the renewal request.
6. The system records the renewal request as pending payment.
7. The payment is processed through the gym's authorized payment process.
8. The system receives successful payment confirmation.
9. The system updates the membership expiration date and status.
10. The system displays a renewal confirmation message.

**Alternative Flows:**
- If no renewal options are available, the system displays an appropriate message.
- If payment fails, the system displays a payment failure message and does not update the membership expiration date.
- If payment is pending, the system keeps the renewal request pending until confirmation is received.
- If the payment has not been confirmed, the system does not activate the renewal.

**Postconditions:**
- After successful payment confirmation, the membership expiration date is updated.
- The renewal payment record is stored in the system.
- If payment is unsuccessful or remains pending, the membership is not renewed.

### 7.7 Use Case: View Payment History

**Use Case ID:** UC-M07  
**Primary Actor:** Gym Member  
**Description:** Allows members to view their previous payment records.

**Preconditions:**
- The member is logged in.

**Main Flow:**
1. The member opens the payment history page.
2. The system retrieves the authenticated member's payment records.
3. The system displays the available payment records.
4. Each record displays the payment date, amount, payment method, and payment status.
5. The member reviews their payment history.

**Alternative Flows:**
- If no payment records are available, the system displays a message indicating that no payment history exists.

**Postconditions:**
- The member has viewed their payment history.
- Payment records remain unchanged.

### 7.8 Use Case: Update Profile

**Use Case ID:** UC-M08  
**Primary Actor:** Gym Member  
**Description:** Allows members to update their permitted personal information.

**Preconditions:**
- The member is logged in.
- The member has an existing account.

**Main Flow:**
1. The member opens the profile page.
2. The system displays the member's current personal information.
3. The member selects the information they want to update.
4. The member enters the new information.
5. The member submits the changes.
6. The system validates the updated information.
7. The system saves the valid changes.
8. The system displays a successful update message.

**Alternative Flows:**
- If the submitted information is invalid, the system displays an appropriate error message.
- If required information is missing, the system asks the member to complete it.
- If the updated email address or username is already in use, the system asks the member to provide a different one.
- If the member attempts to modify restricted information, the system rejects the change.

**Postconditions:**
- The member's valid updated information is saved.
- The updated information is available in the member's profile.

## 8. Business Rules and Traceability Matrix

### 8.1 Business Rules

The following business rules define the conditions and policies that the Gym Membership Management System shall follow:

- **BR-M01:** Each gym member shall have a unique Member ID.
- **BR-M02:** Each member shall register using a unique username and email address.
- **BR-M03:** A member must provide all required registration information before an account can be created.
- **BR-M04:** Only registered members with valid login credentials shall access member-only functions.
- **BR-M05:** Members shall only be allowed to view and update their own permitted personal information.
- **BR-M06:** Each member shall have access only to their own membership information.
- **BR-M07:** The system shall determine membership status based on payment confirmation, membership start date, and expiration date.
- **BR-M08:** The system shall update a member's membership expiration date only after successful payment confirmation for the renewal.
- **BR-M09:** Each payment record shall be associated with a valid member.
- **BR-M10:** Members shall only be allowed to view their own payment history.
- **BR-M11:** Only authorized gym staff shall be allowed to modify payment records.
- **BR-M12:** The system shall display only membership plans that are available for selection.
- **BR-M13:** Members shall not be allowed to modify restricted account, membership, or payment information.

### 8.2 Requirements Traceability Matrix

The traceability matrix connects each functional requirement to its corresponding detailed use case.

| Requirement ID | Functional Requirement | Use Case ID |
|---|---|---|
| FR-M01 | Member Registration | UC-M01 |
| FR-M02 | Member Login and Logout | UC-M02, UC-M03 |
| FR-M03 | View Membership Plans | UC-M04 |
| FR-M04 | View Membership Status | UC-M05 |
| FR-M05 | Renew Membership | UC-M06 |
| FR-M06 | View Payment History | UC-M07 |
| FR-M07 | Update Personal Information | UC-M08 |

### 8.3 Business Rules Traceability

The following table connects business rules to the requirements they support.

| Business Rule ID | Related Requirement ID |
|---|---|
| BR-M01 | FR-M01 |
| BR-M02 | FR-M01 |
| BR-M03 | FR-M01 |
| BR-M04 | FR-M02 |
| BR-M05 | FR-M07 |
| BR-M06 | FR-M04 |
| BR-M07 | FR-M04 |
| BR-M08 | FR-M05 |
| BR-M09 | FR-M05, FR-M06 |
| BR-M10 | FR-M06 |
| BR-M11 | FR-M06 |
| BR-M12 | FR-M03 |
| BR-M13 | FR-M07 |
