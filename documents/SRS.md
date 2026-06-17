# Software Requirements Specification (SRS) — UniFlow

## 1. Introduction

### Purpose and Scope
This document specifies the software requirements for UniFlow (v1.0), a university ERP ecosystem. UniFlow centralizes academics, attendance, assignments, grades, fees, hostel, library, and support tickets into a single unified platform. The scope includes native Android applications for students and teachers, a React web portal for administrators, and a serverless Node.js backend running on Firebase.

### Definitions and Abbreviations
*   **ERP:** Enterprise Resource Planning
*   **FCM:** Firebase Cloud Messaging
*   **JWT:** JSON Web Token
*   **MFA:** Multi-Factor Authentication
*   **RAG:** Retrieval-Augmented Generation
*   **SMTP:** Simple Mail Transfer Protocol
*   **SSL/TLS:** Secure Sockets Layer / Transport Layer Security
*   **PII:** Personally Identifiable Information

### Intended Audience
This document is intended for frontend developers (Android and React), backend engineers, QA engineers, database administrators, and institutional stakeholders to verify the implementation path.

### Version and Date
*   **Version:** 0.1
*   **Date:** June 16, 2026

---

## 2. System Description

### System Context
The UniFlow platform acts as the central institutional repository. It interacts with three client classes: students, teachers, and administrative sub-roles. The only external systems are the SMTP Relay Server for onboarding emails and the University Payment Portal accessed via the system browser.

```mermaid
graph TD
    Student["Student (Android App)"] -->|HTTPS / Firebase SDK| Backend["Firebase Backend (Cloud Functions)"]
    Teacher["Teacher (Android App)"] -->|HTTPS / Firebase SDK| Backend
    Admin["Administrators (React Web Portal)"] -->|HTTPS / Firebase SDK| Backend
    Backend -->|Reads / Writes| DB[("Cloud Firestore")]
    Backend -->|User Sessions| Auth["Firebase Authentication"]
    Backend -->|Stores Files| Storage["Firebase Storage"]
    Backend -->|FCM Push| Push["Firebase Cloud Messaging"]
    Backend -->|SMTP Protocol| SMTP["SMTP Relay Service"]
    Student -->|Launch URL| Browser["Default System Browser"]
    Browser -->|Process Payment| PayPortal["External Payment Portal"]
```

### Environmental Assumptions
1.  Users have active internet connections when marking attendance, uploading grades, or verifying fees.
2.  Android devices possess default system web browsers supporting Android package redirection intents.
3.  The institution has acquired an active SMTP server relay subscription for programmatic emails.

---

## 3. Functional Requirements

### Module: Authentication & User Management (AUTH)

#### FR-AUTH-01: Bulk CSV User Import
*   **Statement:** The system **SHALL** parse uploaded CSV templates containing columns for role, name, email, department, program, semester, and section, validate all fields, and trigger bulk Firebase Authentication account creation via Node.js Cloud Functions.
*   **Rationale:** Allows administrators to register entire classrooms at the start of a semester.
*   **Source:** F-AUTH-01
*   **Verification:** Test
*   **Priority:** Must

#### FR-AUTH-02: Temporary Password Dispatch
*   **Statement:** The system **SHALL** programmatically generate a temporary password for every newly created user and dispatch it to their registered email address using Nodemailer over SMTP.
*   **Rationale:** Establishes secure onboarding credentials for imported users.
*   **Source:** F-AUTH-01
*   **Verification:** Demonstration
*   **Priority:** Must

#### FR-AUTH-03: Firestore Security Rules Enforcement
*   **Statement:** The database **SHALL** validate that every user query contains a verified Firebase Auth custom claim corresponding to their role, blocking database access if authorization claims fail the Permission Matrix.
*   **Rationale:** Enforces role-based permissions at the database level.
*   **Source:** F-AUTH-02
*   **Verification:** Test
*   **Priority:** Must

---

### Module: Attendance Intelligence (ATT)

#### FR-ATT-01: Live Attendance Entry
*   **Statement:** The system **SHALL** accept teacher attendance submissions containing student identifiers, present/absent statuses, subject ID, and timestamps, and write them directly to Firestore only if the teacher is currently online.
*   **Rationale:** Restricts attendance uploads to active network conditions to avoid local database sync conflicts.
*   **Source:** F-ATT-01
*   **Verification:** Demonstration
*   **Priority:** Must

#### FR-ATT-02: Edit Registry Window
*   **Statement:** The system **SHALL** allow a teacher to modify an attendance register only if the modification request timestamp is within exactly 24 hours of the register's initial submission timestamp.
*   **Rationale:** Limits the window during which attendance records can be edited to prevent fraud.
*   **Source:** F-ATT-02
*   **Verification:** Test
*   **Priority:** Must

#### FR-ATT-03: Attendance Alert Dispatches
*   **Statement:** The system **SHALL** calculate overall student attendance percentage and automatically dispatch an FCM notification to a student's device if their attendance level drops below the institutional threshold.
*   **Rationale:** Notifies students when they are at risk of missing attendance criteria.
*   **Source:** F-ATT-03
*   **Verification:** Test
*   **Priority:** Should

---

### Module: Assignments (ASM)

#### FR-ASM-01: Assignment Publishing
*   **Statement:** The system **SHALL** create an assignment document in Firestore containing title, details, and deadlines, and immediately send an FCM notification to all students enrolled in the targeted section.
*   **Rationale:** Informs students of newly published assignments.
*   **Source:** F-ASM-01
*   **Verification:** Demonstration
*   **Priority:** Must

#### FR-ASM-02: Student Assignment Submission
*   **Statement:** The system **SHALL** accept student assignment submissions (containing document URL links and timestamps) and update the assignment's status flag to "Submitted".
*   **Rationale:** Registers that the student has completed the coursework.
*   **Source:** F-ASM-02
*   **Verification:** Test
*   **Priority:** Must

---

### Module: Grade Management (GRD)

#### FR-GRD-01: Internal Marks Grading
*   **Statement:** The system **SHALL** allow Teachers to input and publish marks only for Assignment Marks and Internal Assessments for subjects mapped to their profile.
*   **Rationale:** Enforces data segregation, preventing teachers from modifying final exam grades.
*   **Source:** F-GRD-01
*   **Verification:** Analysis
*   **Priority:** Must

#### FR-GRD-02: External Marks Grading & Result Calculation
*   **Statement:** The system **SHALL** allow Academic Administrators to enter Mid-Semester and End-Semester exam marks, and dynamically calculate student SGPA and CGPA metrics based on combined weightings.
*   **Rationale:** Restricts final grade publishing to the central administration office.
*   **Source:** F-GRD-02
*   **Verification:** Test
*   **Priority:** Must

---

### Module: Fee Management (FEE)

#### FR-FEE-01: Static Payment Browser Hand-off
*   **Statement:** The system **SHALL** execute payment actions in the student Android app by launching the static university payment portal URL in the default mobile web browser, bypassing in-app WebViews.
*   **Rationale:** Supports native mobile deep-linking to UPI apps and complies with Play Store security guidelines.
*   **Source:** F-FEE-02
*   **Verification:** Demonstration
*   **Priority:** Must

#### FR-FEE-02: Payment Receipt PDF Generation
*   **Statement:** The system **SHALL** generate a downloadable PDF receipt containing transaction ID, student ID, amount, and date, immediately when an Accountant changes a fee record's status to "Success".
*   **Rationale:** Provides verified proof of payment for the student's records.
*   **Source:** F-FEE-02
*   **Verification:** Test
*   **Priority:** Must

---

### Module: Hostel & Library (HST/LIB)

#### FR-HST-01: Textual Allocation Forms
*   **Statement:** The system **SHALL** expose hostel bed allocations exclusively via text forms and selectors, blocking dynamic graphical selectors or maps.
*   **Rationale:** Reduces development overhead to align with project schedule and constraints.
*   **Source:** F-HST-01
*   **Verification:** Inspection
*   **Priority:** Must

#### FR-LIB-01: Borrow Inventory Limits
*   **Statement:** The system **SHALL** prevent librarians from checking out books to a student if they have 5 active books, and prevent checkout to a teacher if they have 10 active books.
*   **Rationale:** Enforces library inventory rules and limits.
*   **Source:** F-LIB-01
*   **Verification:** Test
*   **Priority:** Should

---

### Module: Tickets & Communication (TKT/COM)

#### FR-TKT-01: Admin Ticket Routing
*   **Statement:** The system **SHALL** categorize student-submitted support tickets and route them to Wardens, Accountants, Librarians, or Academic Admins based on the ticket classification, blocking Teachers from viewing or responding to them.
*   **Rationale:** Keeps student support query routing restricted to administrative staff.
*   **Source:** F-TKT-01
*   **Verification:** Test
*   **Priority:** Should

#### FR-COM-01: Custom cosine-similarity RAG Assistant
*   **Statement:** The system **SHALL** match student text queries against indexed FAQ and Question Paper collections using custom TF-IDF cosine-similarity calculations in Cloud Functions, bypassing external vector database calls.
*   **Rationale:** Delivers context-specific answers within strict hosting budget limits.
*   **Source:** F-COM-02
*   **Verification:** Test
*   **Priority:** Should

#### FR-COM-02: Out-of-Context RAG Redirection
*   **Statement:** The system **SHALL** display a static contact redirection message if the RAG search score is below a predefined similarity coefficient.
*   **Rationale:** Prevents AI hallucinations and guides students to correct contacts.
*   **Source:** F-COM-02
*   **Verification:** Test
*   **Priority:** Should

---

### Module: Administration (ADM)

#### FR-ADM-01: Semester Promotion Rollover
*   **Statement:** The system **SHALL** increment student semesters, archive active course grades and registers to `academicHistory`, and roll over section assignments based on administration year-naming rules when triggered by a Super Administrator.
*   **Rationale:** Transitions students to their next academic term.
*   **Source:** F-ADM-01
*   **Verification:** Test
*   **Priority:** Should

#### FR-ADM-02: Write-Once Audit Logging
*   **Statement:** The system **SHALL** write log documents containing user ID, timestamp, and old/new values to the `auditLogs` collection on every administrative override, blocking update and delete actions.
*   **Rationale:** Guarantees database trace integrity.
*   **Source:** F-ADM-02
*   **Verification:** Test
*   **Priority:** Should

---

## 4. Non-Functional Requirements

### Performance (PERF)

#### NFR-PERF-01: Auth Verification Latency
*   **Statement:** User authentication and role retrieval operations **SHALL** complete and return user metadata in under 3.0 seconds.
*   **Rationale:** Meets PRD performance SLA targets.
*   **Source:** Section 5 (PRD)
*   **Verification:** Test
*   **Priority:** Must

#### NFR-PERF-02: Dashboard Render Speed
*   **Statement:** Student attendance summary documents **SHALL** render on the mobile client in under 2.0 seconds from the database cache.
*   **Rationale:** Optimizes dashboard responsiveness.
*   **Source:** Section 5 (PRD)
*   **Verification:** Test
*   **Priority:** Must

#### NFR-PERF-03: Search Query Return
*   **Statement:** Global book catalog and directory searches **SHALL** return matching results in under 10.0 seconds.
*   **Rationale:** Establishes search performance parameters.
*   **Source:** Section 5 (PRD)
*   **Verification:** Test
*   **Priority:** Must

### Security (SEC)

#### NFR-SEC-01: Student Data Isolation
*   **Statement:** The database security rules **SHALL** reject read queries to fees, hostel, and grades collection unless the record contains the requester's uid.
*   **Rationale:** Prevents cross-student data leakage.
*   **Source:** Section 5 (PRD)
*   **Verification:** Test
*   **Priority:** Must

#### NFR-SEC-02: Audit Log Immutability
*   **Statement:** The database **SHALL** block direct update and delete calls to the `auditLogs` collection.
*   **Rationale:** Guarantees logging integrity.
*   **Source:** Section 5 (PRD)
*   **Verification:** Test
*   **Priority:** Must

### Reliability (REL)

#### NFR-REL-01: Application Uptime
*   **Statement:** The application backend **SHALL** maintain a 99.9% uptime coefficient, measured monthly, excluding database maintenance windows.
*   **Rationale:** Ensures platform availability.
*   **Source:** Section 5 (PRD)
*   **Verification:** Analysis
*   **Priority:** Must

### Usability (USA)

#### NFR-USA-01: Notification Persistence
*   **Statement:** Stored notifications **SHALL** be persisted locally on Android client applications for 90 days before deletion.
*   **Rationale:** Prevents local database storage bloating.
*   **Source:** Section 5 (PRD)
*   **Verification:** Inspection
*   **Priority:** Should

### Portability (PORT)

#### NFR-PORT-01: Client Target Compatibility
*   **Statement:** Student and Teacher Android applications **SHALL** execute correctly on Android API Level 26 and above.
*   **Rationale:** Ensures wide device coverage.
*   **Source:** Section 1 (Technical Requirements)
*   **Verification:** Demonstration
*   **Priority:** Must

---

## 5. External Interface Requirements

### User Interfaces
*   **Student App UI:** Main Dashboard, Attendance Log, Timetable view, Assignment submit view, Fees transaction list, Hostel room details, Library card status, Digital E-ID Card, Ticketing panel, and Campus RAG Assistant interface.
*   **Teacher App UI:** Assignment creation form, Grade entry portal, Class list selector, Live Attendance roll-call screen, and Profile consultation hours form.
*   **Admin Portal UI:** Super Admin CSV import console, Academic Admin course scheduler, Accountant payments verification desk, Hostel Warden allocations database, and Librarian catalog editor.

### Hardware Interfaces
*   No hardware interfaces (biometrics, sensors, Bluetooth) are used by the UniFlow application. All interfaces are database and web-based.

### Software Interfaces
*   **SMTP Relay Service:** Node.js Nodemailer client communicates with Brevo/Mailgun SMTP relays using standard SSL/TLS configuration over port 465.
*   **External Payment Portal:** Triggered via Android web intent, redirecting students to an external payment address in the system's browser.

### Communication Interfaces
*   **Protocols:** HTTPS (TLS 1.2 minimum).
*   **Data Formats:** JSON for all REST and Firestore payloads; CSV for bulk user imports.

---

## 6. Constraints

### Regulatory
*   **Data Protection:** The system must comply with data protection principles regarding PII storage, requiring encryption at rest and deletion of student PII within 5 years post-graduation.

### Hardware
*   **Client Device:** Student/Teacher apps are restricted to devices running Android API Level 26 (Android 8.0) or higher.

### Technology
*   **Backend:** Backend operations must execute on serverless Firebase Cloud Functions using Node.js 20.
*   **Database:** Data storage must reside in Cloud Firestore.
*   **Budget:** Infrastructure costs must not exceed $50 monthly.

---

## 7. Traceability Matrix

| Business Need (Blueprint) | PRD Feature | SRS Requirement(s) | Verification Method |
|---|---|---|---|
| User Management & CSV Import (Section 8) | F-AUTH-01 | FR-AUTH-01, FR-AUTH-02 | Test, Demonstration |
| Role-Based Access Control (Section 21) | F-AUTH-02 | FR-AUTH-03, NFR-SEC-01 | Test, Analysis |
| Teacher Attendance Marking (Section 7) | F-ATT-01 | FR-ATT-01 | Demonstration |
| Attendance Edit Window (Section 20) | F-ATT-02 | FR-ATT-02 | Test |
| Attendance alerts and checks (Section 15) | F-ATT-03 | FR-ATT-03 | Test |
| Assignment publishing & uploads (Section 7) | F-ASM-01 | FR-ASM-01 | Demonstration |
| Student assignment submission (Section 6) | F-ASM-02 | FR-ASM-02 | Test |
| Internal Assessment grading (Section 7) | F-GRD-01 | FR-GRD-01 | Analysis |
| External Examinations grading (Section 8) | F-GRD-02 | FR-GRD-02 | Test |
| Fee invoice schedules & deadlines (Section 12) | F-FEE-01 | FR-FEE-01 | Demonstration |
| Payment confirmation & receipts (Section 12) | F-FEE-02 | FR-FEE-02 | Test |
| Hostel bed assignment (Section 13) | F-HST-01 | FR-HST-01 | Inspection |
| Library borrow allocations & limits (Section 14)| F-LIB-01 | FR-LIB-01 | Test |
| Student Ticket categories & routing (Section 6)| F-TKT-01 | FR-TKT-01 | Test |
| RAG Campus Assistant (Section 6) | F-COM-02 | FR-COM-01, FR-COM-02 | Test |
| Semester transitions and promotions (Section 8)| F-ADM-01 | FR-ADM-01 | Test |
| Immutable system audit logs (Section 19) | F-ADM-02 | FR-ADM-02, NFR-SEC-02 | Test |
| System responsiveness SLAs (Section 21) | Performance | NFR-PERF-01, NFR-PERF-02, NFR-PERF-03 | Test |
