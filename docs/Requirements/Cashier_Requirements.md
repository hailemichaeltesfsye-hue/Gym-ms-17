# Gym Management System — Cashier Requirements Specification

## Document Information

| Metadata | Details |
|---|---|
| **System Name** | Gym Management System (`Gym-ms-17`) |
| **Document Scope** | Actor Requirements Specification (ARS) |
| **Primary Actor** | Cashier |
| **Related Actors** | Gym Member, Gym Manager / Admin, Payment Gateway |
| **Document Version** | 2.1 |

---

## 1. Actor Description & Operational Context

### 1.1 Actor Profile

- **Actor Name:** Cashier
- **Summary:** An authorized front-desk financial staff member responsible for managing Point-of-Sale (POS) checkout, collecting membership and walk-in payments, verifying member billing eligibility, applying approved discounts, issuing official receipts, handling authorized voids and refunds, and performing end-of-shift cash drawer reconciliation.
- **Operational Environment:** Operates primarily on a front-desk workstation or tablet POS connected to available receipt-printing and payment-processing devices during gym business hours.

### 1.2 Role-Based Access Control (RBAC) Matrix

To enforce separation of duties and protect financial information, the Cashier operates under the following role-based access restrictions:

| System Resource | Create | Read | Update | Delete | Operational Constraints |
|---|---|---|---|---|---|
| **Cash Shifts** | Yes | Own Shifts | Close Own | No | Cannot modify closed shift totals or another cashier's active shift. |
| **Member Profiles** | Limited | Yes | Billing Contact Only | No | Can view membership status and balances but cannot alter medical, workout, or trainer records. |
| **Membership Plans & Pricing** | No | Yes | No | No | Read-only access to active plans, prices, taxes, and promotions. |
| **Invoices & Line Items** | Yes | Yes | Void (Unpaid) | No | Paid invoices are locked; corrections require authorized financial adjustments. |
| **Payments & Receipts** | Yes | Yes | No | No | Finalized payment records are immutable; receipts can be reprinted with a `REPRINT / COPY` label. |
| **Refunds & Voids** | Request / Authorized Processing | Yes | No | No | Refunds and adjustments above the cashier's authorization limit require Manager/Admin approval. |
| **Financial Audit Logs** | Automatic | Own Shift | No | No | System-generated records cannot be modified or deleted by front-desk staff. |

---

## 2. Functional Requirements

### 2.1 Authentication & Cash Shift Management

#### FR-C01: Cashier Authentication & Session Security

- **Priority:** High
- **Description:** The system shall authenticate cashiers using unique staff credentials, such as username or email and password, and enforce role-based access control for POS and billing modules.
- **Acceptance Criteria:**
  - Invalid credentials return a generic authentication error without exposing account existence.
  - Inactive POS sessions automatically lock after a configurable idle timeout without losing an open shift's information.
  - Every login, logout, and terminal-lock event is recorded with a timestamp and terminal ID.

#### FR-C02: Open Cash Shift (Register Initialization)

- **Priority:** High
- **Description:** The system shall require the cashier to open a cash shift by recording the starting cash drawer balance before processing financial transactions.
- **Acceptance Criteria:**
  - The system blocks payment collection if the cashier does not have an active, open shift.
  - The opening cash amount must be a non-negative numeric value (`>= 0.00`).
  - Only one active shift may be open on a particular cashier terminal at a time.

#### FR-C03: Cash Drawer Drop & Pay-In / Pay-Out Logging

- **Priority:** Medium
- **Description:** The system shall allow the cashier to record mid-shift cash movements, such as safe drops, additional cash deposits, and authorized petty-cash payouts, with a mandatory reason.
- **Acceptance Criteria:**
  - Cash drops, pay-ins, and pay-outs update the expected drawer balance.
  - Pay-outs exceeding configured cash limits require supervisor approval.
  - Each cash movement is recorded with its amount, type, reason, cashier ID, and timestamp.

#### FR-C04: Close Cash Shift & Count Verification

- **Priority:** High
- **Description:** The system shall allow the cashier to close an active shift by entering the counted physical cash amount and reviewing non-cash settlement totals.
- **Acceptance Criteria:**
  - The system calculates expected cash using the following formula:

    `Expected Cash = Opening Float + Cash Sales + Cash Pay-Ins - Cash Refunds - Cash Pay-Outs - Cash Drops`

  - Any difference between counted and expected cash is displayed as a surplus or shortage.
  - A mandatory explanation note is required when a cash discrepancy exists.
  - Once closed, the shift is locked and cannot accept new transactions.

---

### 2.2 Member Lookup, Billing Status & Catalog Access

#### FR-C05: Fast Member Lookup & Verification

- **Priority:** High
- **Description:** The system shall allow the cashier to search and retrieve member accounts using Member ID, full name, phone number, email, or an available membership barcode/QR code.
- **Acceptance Criteria:**
  - The system displays available member information, membership status (`Active`, `Expired`, `Suspended`, `Pending Payment`), current plan, expiration date, and outstanding balance.
  - Partial text searches return matching members within 2 seconds under normal operating conditions.

#### FR-C06: View Active Membership Plans, Add-Ons & Pricing Rules

- **Priority:** High
- **Description:** The system shall display active membership plans, walk-in day-pass fees, available additional services, retail items, applicable taxes, and active promotions.
- **Acceptance Criteria:**
  - Inactive or archived plans are not available for new sales.
  - Prices reflect the configured tax rates and gym billing settings.
  - The cashier cannot modify membership plan prices or tax configurations.

---

### 2.3 Point-of-Sale (POS) Billing & Payment Processing

#### FR-C07: Process New Membership & Renewal Payments

- **Priority:** High
- **Description:** The system shall allow the cashier to create invoices and collect payments for new membership registrations, membership renewals, and plan upgrades or downgrades.
- **Acceptance Criteria:**
  - Upon successful payment confirmation, the system activates a pending membership or updates the validity period of an existing membership according to the selected plan.
  - The system prevents accidental duplicate billing of an already-settled invoice.
  - Membership activation or extension occurs only after verified payment completion.

#### FR-C08: Process Walk-In Day Passes & Ancillary Sales

- **Priority:** High
- **Description:** The system shall allow the cashier to bill non-member guests for single-day or short-term passes and registered members for additional services or gym merchandise.
- **Acceptance Criteria:**
  - Walk-in checkout captures the required guest identification information, such as full name and phone number.
  - A time-bound access pass or QR code is generated after successful payment when supported by the system.
  - Walk-in purchases are recorded separately from recurring membership payments.

#### FR-C09: Multi-Method & Split Payment Processing

- **Priority:** High
- **Description:** The system shall support payment collection through Cash, Credit/Debit Card, Bank Transfer, Mobile/QR Wallet, or a combination of supported payment methods in one transaction.
- **Acceptance Criteria:**
  - For cash payments, the tendered amount must be equal to or greater than the cash amount due, and the system calculates the change correctly.
  - For split payments, the total amounts applied across all payment methods must equal the invoice total before checkout is completed.
  - Card and mobile payment transactions record an external authorization or reference ID when provided by the payment service.

#### FR-C10: Apply Promo Codes & Authorized Discounts

- **Priority:** Medium
- **Description:** The system shall allow the cashier to apply valid promotional codes or authorized discounts to eligible invoice items.
- **Acceptance Criteria:**
  - The system validates promotional code dates, usage limits, and membership plan eligibility.
  - Manual discounts exceeding the cashier's permitted limit require supervisor authorization.
  - The discount amount, discount type, and approving staff ID are recorded with the invoice.

#### FR-C11: Handle Pending Invoices & Partial Payments

- **Priority:** Medium
- **Description:** The system shall allow the cashier to retrieve unpaid or partially paid invoices and collect outstanding balances when partial payments are enabled by gym policy.
- **Acceptance Criteria:**
  - The system updates the remaining balance after each successful installment.
  - The invoice is marked `Paid` only when the remaining balance reaches `0.00`.
  - The system retains the payment history for each invoice.

---

### 2.4 Receipts, Voids & Refunds

#### FR-C12: Generate, Print & Deliver Official Receipts

- **Priority:** High
- **Description:** The system shall automatically generate an itemized receipt after successful payment and support available printing or digital delivery methods.
- **Acceptance Criteria:**
  - Every receipt displays the gym name, receipt number, transaction date and time, shift ID, cashier name or ID, customer name or Member ID, itemized purchases, discounts, taxes, payment methods, amount paid, change given when applicable, and net total.
  - Reprinting an existing receipt displays a clear `REPRINT / COPY` label.
  - Receipt reprint events are recorded in the system.

#### FR-C13: Void Erroneous Same-Shift Transactions

- **Priority:** High
- **Description:** The system shall allow the cashier to void eligible erroneous invoices or transactions created during the current open shift, subject to authorization rules.
- **Acceptance Criteria:**
  - A void requires a reason, such as `Wrong Plan Selected`, `Duplicate Entry`, or `Customer Cancelled Before Completion`.
  - If a completed payment is eligible for voiding, the system reverses its related effects according to the payment and membership rules.
  - Voided records remain in transaction history with the status `Voided` and are never physically deleted.

#### FR-C14: Process Refunds & Credit Notes

- **Priority:** High
- **Description:** The system shall allow the cashier to initiate and process eligible full or partial refunds according to gym refund policies and authorization limits.
- **Acceptance Criteria:**
  - Total refunds cannot exceed the original net amount paid.
  - Refunds exceeding the cashier's authorization limit or involving transactions from a closed shift require Manager/Admin approval.
  - The system generates a refund confirmation record linked to the original receipt.
  - The refunded amount is reflected in the relevant payment and shift records.

---

### 2.5 Transaction Monitoring & Reporting

#### FR-C15: Search & Inspect Transaction History

- **Priority:** Medium
- **Description:** The system shall provide a searchable transaction history allowing the cashier to filter transactions by date range, shift ID, receipt number, member name or ID, payment method, and transaction status.
- **Acceptance Criteria:**
  - The system supports searching for transactions with statuses such as `Paid`, `Partial`, `Voided`, and `Refunded`.
  - Selecting a transaction displays its details, payment references, and related refund or void records.
  - Standard shift and daily transaction searches return results within 2 seconds under normal operating conditions.

#### FR-C16: Generate End-of-Shift & Daily Financial Summary Reports

- **Priority:** High
- **Description:** The system shall generate shift reconciliation and daily sales reports summarizing sales, discounts, voids, refunds, net revenue, payment method totals, and cash drawer differences.
- **Acceptance Criteria:**
  - Reports can be viewed on-screen, printed, or exported in available formats such as PDF or CSV.
  - Reports separate Cash, Card, Bank Transfer, and Mobile/QR totals.
  - Shift reports include opening cash, expected cash, counted cash, and any recorded variance.

---

## 3. Data Requirements (Core Cashier Entities)

The cashier workflows interact with the following core system entities:

| Entity | Key Attributes | Integrity & Validation Rules |
|---|---|---|
| **`CashShift`** | `shiftId`, `cashierId`, `terminalId`, `openedAt`, `closedAt`, `openingFloat`, `expectedCash`, `countedCash`, `variance`, `varianceNote`, `status` (`Open` / `Closed`) | Only one open shift per terminal; `variance = countedCash - expectedCash`. |
| **`Invoice`** | `invoiceId`, `invoiceNumber`, `memberId` (nullable for walk-ins), `guestName`, `shiftId`, `subtotal`, `discountTotal`, `taxTotal`, `grandTotal`, `balanceDue`, `status` | `grandTotal = subtotal - discountTotal + taxTotal`; `balanceDue >= 0`. |
| **`PaymentTransaction`** | `transactionId`, `invoiceId`, `shiftId`, `cashierId`, `paymentMethod`, `amount`, `tenderedAmount`, `changeGiven`, `externalRefNo`, `idempotencyKey`, `paidAt`, `status` | Idempotency keys help prevent duplicate payment submissions; finalized transactions cannot be directly edited. |
| **`Receipt`** | `receiptNumber`, `transactionId`, `issuedAt`, `reprintCount`, `deliveryChannel` (`Print` / `Email` / `SMS`) | Each receipt number must be unique and assigned according to the system's numbering sequence. |
| **`RefundOrVoid`** | `adjustmentId`, `originalTransactionId`, `shiftId`, `type` (`Void` / `Refund`), `amount`, `reasonCode`, `notes`, `requestedBy`, `approvedBy`, `createdAt` | Total refunds cannot exceed the original amount paid; approval is required when the cashier's authorization limit is exceeded. |
| **`CashMovement`** | `movementId`, `shiftId`, `cashierId`, `type` (`Drop` / `Pay-In` / `Pay-Out`), `amount`, `reason`, `approvedBy`, `createdAt` | Each cash movement must have a valid amount and reason; approval is recorded when required. |

---

## 4. Non-Functional Requirements

- **NFR-C01 (Financial Auditability & Immutability):** All finalized payments, voids, refunds, discounts, and shift closures shall be recorded in an audit log containing the responsible staff ID, timestamp, terminal ID, and relevant transaction details. Finalized financial records shall not be physically deleted.

- **NFR-C02 (Transaction Atomicity & Idempotency):** Payment confirmation, invoice settlement, receipt generation, and membership activation shall be handled consistently. Payment requests shall use idempotency protection to reduce duplicate processing caused by repeated requests or network failures.

- **NFR-C03 (Performance):** Member lookup and POS item addition should respond within 2 seconds, while payment recording and receipt generation should complete within 3 seconds under normal operating conditions, excluding external payment service delays.

- **NFR-C04 (Usability & Front-Desk Ergonomics):** The POS interface should support clear navigation, keyboard input, available barcode/QR scanners, understandable validation messages, and visible membership status indicators.

- **NFR-C05 (Currency & Precision):** Monetary calculations shall use exact decimal arithmetic with the configured currency precision to avoid calculation errors during payment processing and cash reconciliation.

- **NFR-C06 (Data Security):** Sensitive payment information shall be protected. The gym system shall not store card security codes or full card credentials in plain text. Cashier sessions and payment-related communications shall use secure connections.

---

## 5. Detailed Use Case Specifications

### UC-C00: Cashier Login

- **Primary Actor:** Cashier
- **Trigger:** Cashier needs to access the POS system.
- **Preconditions:** The cashier has an active system account.

**Main Flow:**
1. The cashier opens the POS login page.
2. The cashier enters the username or email and password.
3. The cashier submits the login form.
4. The system validates the credentials and account status.
5. The system checks the cashier's assigned role.
6. The system grants access to the authorized POS functions.

**Alternative Flow:**
- If the credentials are invalid, the system displays an authentication error.
- If the account is inactive, the system denies access.
- If the account lacks the required role, the system denies access to cashier functions.

**Postconditions:** The authorized cashier successfully accesses the POS system.

### UC-C01: Open Cash Shift

- **Primary Actor:** Cashier
- **Trigger:** Cashier starts a scheduled front-desk shift.
- **Preconditions:** Cashier is authenticated; no open shift exists on the assigned terminal.

**Main Flow:**
1. The cashier logs into the POS workstation.
2. The system checks the terminal's shift status.
3. The system prompts the cashier to open a cash shift.
4. The cashier counts the starting cash and enters the opening amount.
5. The cashier confirms the opening amount.
6. The system creates a `CashShift` record with status `Open`.
7. The system records the opening timestamp and enables POS billing functions.

**Exception Flow:**
- If a previous shift remains open, the system alerts the cashier and requires the shift to be closed or handled through an authorized handover.

**Postconditions:** An active cash shift is initialized and ready for transactions.

### UC-C02: Verify Member Billing Status

- **Primary Actor:** Cashier
- **Trigger:** A member approaches the front desk to ask about membership status, renewal, or outstanding payments.
- **Preconditions:** Cashier is authenticated and has an open shift.

**Main Flow:**
1. The cashier scans the member's card or QR code, or searches using the member's details.
2. The system retrieves the member profile.
3. The system displays the membership plan, status, expiration date, and outstanding invoices.
4. The cashier reviews the billing information.
5. The cashier informs the member or proceeds to the appropriate payment workflow.

**Alternative Flow:**
- If no matching member is found, the system displays a message and allows the cashier to proceed with an authorized new-member registration workflow or a walk-in sale.

**Postconditions:** The member's billing status is verified.

### UC-C03: Process Membership Registration or Renewal Payment

- **Primary Actor:** Cashier
- **Secondary Actors:** Gym Member, Payment Gateway (when applicable)
- **Trigger:** A member requests payment for a new membership, renewal, or plan change.
- **Preconditions:** Cashier has an open shift; the member record exists or has been created through an authorized registration workflow.

**Main Flow:**
1. The cashier opens POS checkout for the member.
2. The cashier selects the membership plan or an existing unpaid invoice.
3. The system displays the applicable price and charges.
4. The cashier applies an eligible promotional code or authorized discount when applicable.
5. The cashier selects one or more supported payment methods.
6. The system calculates the amount due.
7. The cashier confirms the payment.
8. The system verifies the payment result.
9. The system records the payment and updates the invoice.
10. After successful payment, the system activates or extends the membership as appropriate.
11. The system generates an official receipt through UC-C05.

**Exception Flows:**
- If the cash tendered is insufficient, the system prevents checkout completion.
- If a card or payment gateway transaction is declined, the system displays an error and allows another payment attempt without duplicating a successful charge.
- If a promotional code is invalid or expired, the system rejects it and retains the original pricing.
- If payment confirmation is unavailable, the system does not mark the invoice as paid until the payment result is verified.

**Postconditions:** The payment is recorded, the invoice is updated, and the membership is activated or extended after successful payment.

### UC-C04: Process Walk-In Day Pass & Add-On Sale

- **Primary Actor:** Cashier
- **Trigger:** A non-member guest requests a day pass, or a member purchases an additional service or item.
- **Preconditions:** Cashier has an open shift.

**Main Flow:**
1. The cashier selects `Walk-In Day Pass` or adds an available service or item to the POS cart.
2. For walk-ins, the cashier enters the required guest details.
3. For member purchases, the cashier links the member profile.
4. The system calculates the total amount due.
5. The cashier collects payment using a supported payment method.
6. The system confirms payment and records the sale.
7. The system generates an itemized receipt.
8. For a day pass, the system generates a time-bound access pass when supported.

**Postconditions:** The walk-in or additional sale is recorded under the active shift.

### UC-C05: Issue & Reprint Official Receipt

- **Primary Actor:** Cashier
- **Trigger:** A payment is completed or a customer requests a duplicate receipt.
- **Preconditions:** A valid completed payment transaction exists.

**Main Flow:**
1. The system generates a unique receipt number.
2. The system prepares the receipt with transaction and customer details.
3. The cashier selects `Print Receipt` or an available digital delivery method.
4. The system produces or sends the receipt.
5. The system records the receipt issuance event.

**Alternative Flow:**
- If a customer requests an old receipt, the cashier searches for the original transaction and selects `Reprint`.
- The system displays a `REPRINT / COPY` label and updates the reprint count.
- If the receipt cannot be printed or delivered, the system displays an appropriate message while retaining the transaction record.

**Postconditions:** The customer receives proof of payment, and receipt issuance is recorded.

### UC-C06: Process Void or Refund

- **Primary Actor:** Cashier
- **Secondary Actor:** Gym Manager / Admin (when approval is required)
- **Trigger:** A duplicate transaction, billing error, or eligible cancellation requires a financial adjustment.
- **Preconditions:** The original transaction exists, and the cashier has an open shift.

**Main Flow:**
1. The cashier searches for the original transaction using its receipt number or member details.
2. The cashier selects `Void` or `Refund` according to the transaction status and applicable policy.
3. The cashier enters the amount when a refund is requested and provides a reason.
4. The system checks the remaining refundable amount and cashier authorization limit.
5. If approval is required, the system requests Manager/Admin authorization.
6. The authorized person approves or rejects the request.
7. The system records the adjustment and updates the related financial records.
8. The system updates the expected shift cash balance when a cash refund or adjustment applies.
9. The system generates a confirmation record.

**Exception Flow:**
- If the requested refund exceeds the remaining refundable amount, the system blocks the request.
- If required approval is denied, the adjustment is not processed.
- If the original transaction cannot be found, the system displays an error.

**Postconditions:** The financial adjustment is recorded and available for audit.

### UC-C07: Close Shift & End-of-Day Reconciliation

- **Primary Actor:** Cashier
- **Trigger:** The cashier finishes a shift or the gym reaches closing time.
- **Preconditions:** Cashier has an open shift; ongoing transactions have been completed or cancelled.

**Main Flow:**
1. The cashier selects `Close Shift`.
2. The system displays cash and non-cash transaction totals.
3. The cashier counts the physical cash and enters the counted amount.
4. The system calculates the expected cash and displays the difference.
5. If a discrepancy exists, the cashier enters an explanation.
6. The cashier confirms shift closure.
7. The system changes the shift status to `Closed`.
8. The system generates the shift reconciliation report.

**Postconditions:** The shift is closed, cash accountability is recorded, and the reconciliation report is available.

### UC-C08: Record Cash Drawer Movement

- **Primary Actor:** Cashier
- **Secondary Actor:** Gym Manager / Supervisor (when approval is required)
- **Trigger:** A cashier needs to record a cash drop, pay-in, or pay-out during an active shift.
- **Preconditions:** Cashier is authenticated and has an open shift.

**Main Flow:**
1. The cashier opens the cash movement section.
2. The cashier selects the movement type: `Drop`, `Pay-In`, or `Pay-Out`.
3. The cashier enters the amount and a reason.
4. The system validates the amount and applicable authorization rules.
5. If approval is required, the system requests supervisor authorization.
6. The system records the movement with its details and timestamp.
7. The system updates the expected cash balance.
8. The system displays a confirmation message.

**Alternative Flow:**
- If the amount is invalid, the system rejects the entry.
- If required approval is denied, the system does not record the movement.

**Postconditions:** The cash movement is recorded and reflected in the active shift balance.

### UC-C09: Search & Inspect Transaction History

- **Primary Actor:** Cashier
- **Trigger:** Cashier needs to review a previous transaction.
- **Preconditions:** Cashier is authenticated and has permission to view the relevant transaction records.

**Main Flow:**
1. The cashier opens the transaction history section.
2. The system displays available transaction records.
3. The cashier enters search criteria such as date range, receipt number, shift ID, member ID, or payment method.
4. The system retrieves matching records.
5. The cashier selects a transaction.
6. The system displays the transaction details and related payment, receipt, void, or refund records.

**Alternative Flow:**
- If no matching transaction is found, the system displays an appropriate message.
- If the selected record cannot be retrieved, the system displays an error.

**Postconditions:** The cashier can review the selected transaction and its related records.

---

## 6. Business Rules & Constraints

| Rule ID | Rule Name | Specification |
|---|---|---|
| **BR-C01** | Shift Gatekeeping | No sale, payment, cash movement, or refund can be executed unless the cashier has an active open shift. |
| **BR-C02** | Append-Only Financial Ledger | Finalized transactions and receipts cannot be directly edited or deleted; corrections must use authorized voids, refunds, or credit notes. |
| **BR-C03** | Atomic Membership Sync | Membership activation or validity extension must occur only after verified payment completion. Eligible voids must reverse related membership changes according to system policy. |
| **BR-C04** | Dual-Control Thresholds | Discounts, cash payouts, and refunds exceeding the cashier's authorization limits require Manager/Admin approval. |
| **BR-C05** | Unique Receipt Numbering | Every issued receipt must have a unique sequentially assigned receipt number. Unused or cancelled numbers must be handled in a way that preserves audit records. |
| **BR-C06** | Refund Method Integrity | Refunds should be returned through the original payment method where supported, or through another method permitted by gym policy. Total refunds must never exceed the original net amount paid. |
| **BR-C07** | Cash Reconciliation | Cash drawer differences must be calculated and recorded during shift closure. A discrepancy requires an explanation before closure is finalized. |
| **BR-C08** | Role-Based Access | Cashiers may only perform operations permitted by their assigned role and authorization limits. |

---

## 7. Requirements Traceability Matrix

| Requirement ID | Requirement Title | Mapped Use Case(s) | Governing Business Rule(s) |
|---|---|---|---|
| **FR-C01** | Cashier Authentication & Session Security | UC-C00 | BR-C08 |
| **FR-C02** | Open Cash Shift | UC-C01 | BR-C01 |
| **FR-C03** | Cash Drawer Drop & Pay-In/Pay-Out | UC-C08 | BR-C01, BR-C04, BR-C07 |
| **FR-C04** | Close Cash Shift & Count Verification | UC-C07 | BR-C01, BR-C07 |
| **FR-C05** | Fast Member Lookup & Verification | UC-C02 | BR-C08 |
| **FR-C06** | View Active Plans, Add-Ons & Pricing | UC-C03, UC-C04 | BR-C08 |
| **FR-C07** | Process Membership & Renewal Payments | UC-C03 | BR-C01, BR-C03 |
| **FR-C08** | Process Walk-In & Ancillary Sales | UC-C04 | BR-C01 |
| **FR-C09** | Multi-Method & Split Payment Processing | UC-C03, UC-C04 | BR-C01, BR-C02 |
| **FR-C10** | Apply Promo Codes & Discounts | UC-C03 | BR-C04 |
| **FR-C11** | Pending Invoices & Partial Payments | UC-C03 | BR-C02, BR-C03 |
| **FR-C12** | Generate, Print & Deliver Receipts | UC-C05 | BR-C02, BR-C05 |
| **FR-C13** | Void Erroneous Same-Shift Transactions | UC-C06 | BR-C02, BR-C03, BR-C04 |
| **FR-C14** | Process Refunds & Credit Notes | UC-C06 | BR-C02, BR-C04, BR-C06 |
| **FR-C15** | Search & Inspect Transaction History | UC-C09 | BR-C02 |
| **FR-C16** | End-of-Shift & Daily Summary Reports | UC-C07 | BR-C07 |

**End of Cashier Requirements Specification**
