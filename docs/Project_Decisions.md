# Gym Management System — Project-Wide Design Decisions

## 1. Purpose

This document records the common design decisions and business rules that apply across the Gym Management System. These decisions help maintain consistency among all actor requirements specifications.

## 2. Global Business Rules

### BR-GLOBAL-01: Payment Responsibility

Only authorized Cashiers shall process, modify, void, or refund financial transactions.

Receptionists may submit payment requests to Cashiers and view authorized payment records, but shall not directly modify financial transactions.

### BR-GLOBAL-02: Membership Activation

A membership that requires payment shall only become active after successful payment confirmation.

### BR-GLOBAL-03: Role-Based Access Control

Each system actor shall access only the functions and information permitted by their assigned role.

### BR-GLOBAL-04: Data Security

User passwords shall be stored securely using password hashing and shall never be stored as plain text.

### BR-GLOBAL-05: Audit Trail

Important system activities shall be recorded to support accountability and traceability.

## 3. Role Responsibility Summary

| Actor | Main Responsibilities |
|---|---|
| Admin | System configuration, user management, membership plan management, and oversight |
| Receptionist | Member registration, member information, membership assistance, attendance, and payment request support |
| Cashier | Payment processing, receipts, refunds, cash management, and financial reports |
| Trainer | Training schedules, workout plans, fitness assessments, and member progress |
| Member | Personal profile, membership information, and available member services |

## 4. Document Maintenance

Any change to these global decisions should be reviewed by the project team to ensure consistency across all actor requirements documents.
