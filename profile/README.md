# CredFlow — Loan Management System

CredFlow is a native iOS application built to manage the complete lifecycle of a loan — from borrower onboarding and KYC verification through multi-level approval, disbursement, repayment tracking, and loan closure. It is designed to operate within the compliance requirements of Indian lending institutions, including NBFCs and cooperative banks, and is built for deployment across iPhone and iPad.

---

## Demo

[![CredFlow Demo](https://img.shields.io/badge/Watch%20Demo-Click%20Here-blue?style=for-the-badge)](https://drive.google.com/file/d/1Uvl47LGNLwqmntrKSkGJ208CtaOwrfS9/view?usp=sharing)

---

## What CredFlow Does

The lending lifecycle in India involves multiple stakeholders, regulatory checkpoints, and document-heavy workflows that are traditionally fragmented across systems. CredFlow consolidates this into a single, role-aware iOS application.

A borrower submits an application with KYC documents and income proof. A Loan Officer reviews, verifies, and assesses the application. A Manager makes the final credit decision and monitors branch portfolio health. An Admin configures the system, manages users, and maintains the audit trail. Each role sees only what is relevant to them, and every action is logged.

---

## Core Features

**Loan Lifecycle Management**
End-to-end loan processing from application submission to closure, including sanction letter generation, agreement signing, disbursement, and NOC issuance on full repayment.

**Role-Based Access**
Four distinct role modules — Borrower, Loan Officer, Manager, and Admin — each with scoped permissions, dedicated workflows, and tailored UI. Role assignment is managed by the Admin.

**Identity Verification**
A custom-built identity verification module handling Aadhaar and PAN validation, document upload, and KYC status tracking through the loan officer review workflow.

**Multi-Level Approval Workflow**
Loan applications move through a structured pipeline: submission → officer review → manager approval → sanction → disbursement. Each stage has defined actions, status transitions, and notification triggers.

**Repayment & EMI Tracking**
Borrowers access a repayment dashboard showing upcoming EMIs, payment history, outstanding balance, and overdue alerts. The system tracks paid, pending, and overdue instalments.

**Portfolio Dashboard**
Loan Managers have a live branch-level dashboard showing active loans, disbursed amounts, collection efficiency, overdue aging, and NPA ratio — calculated per RBI IRACP norms.

**Reports**
Periodic report generation (daily, weekly, monthly) exportable as PDF or CSV, covering disbursements, collections, application pipeline, and NPA metrics.

**In-App Messaging**
Direct communication channel between borrowers and loan officers for document clarifications and application queries, with full message history per application.

**Push Notifications**
Automated notifications for EMI due dates, approval decisions, document requests, disbursement confirmations, and overdue reminders.

**Audit Trail**
Every action across all roles is logged with user ID, timestamp, and outcome — accessible to Admin for compliance and regulatory inspection readiness.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Platform | iOS 26+ — iPhone and iPad |
| Language | Swift |
| UI Framework | SwiftUI |
| Architecture | MVVM with Swift Concurrency |
| Backend & Database | Supabase (PostgreSQL) |
| Authentication | Supabase Auth with Passkeys |
| On-Device ML | Core ML, Vision Framework |
| App Intelligence | App Intents |

---

## Repositories

| Repository | Description |
|---|---|
| [Bank-LoanSystem](https://github.com/LMS-Group-9/Bank-LoanSystem) | Core iOS application — Loan Officer, Manager, and Admin role modules |
| [Borrower-App](https://github.com/LMS-Group-9/Borrower-App) | Borrower-facing iOS application — application submission, KYC, repayment dashboard |

---

## Compliance Context

CredFlow is designed with Indian regulatory requirements in mind. The KYC workflow, NPA classification logic, rejection audit requirements, and data handling practices are aligned with RBI Master Directions on KYC (2025), RBI Digital Lending Directions (2025), and NBFC Scale-Based Regulation norms. This is not a generic loan tracker — it is built to function within the operational and legal framework of a licensed Indian lending institution.

---

*CredFlow — Built for the Indian lending ecosystem.*
