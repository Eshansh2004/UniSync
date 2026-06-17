# Product Requirements Document (PRD) — UniFlow

## 1. Executive Summary

### Problem
Universities frequently operate using disconnected systems, spreadsheets, paper records, WhatsApp groups, and department-specific portals. Students struggle to access fragmented information across departments; teachers spend excessive time on repetitive manual administration; and administrators lack centralized visibility into institutional operations.

### Solution
UniFlow is a role-based university ERP platform that centralizes academics, attendance, assignments, fees, hostel management, library services, communication, and institutional administration into a single ecosystem. It provides mobile-first access for students and teachers via Android applications, and a centralized web portal for administrators.

### Why Now
Modern universities require mobile-first access to information. Leveraging cloud infrastructure, digital payments, push notifications, and intelligent assistant models makes it possible to streamline university operations, reduce administrative overhead, and improve student transparency through a single, unified platform.

---

## 2. User Personas

### Student
*   **Who They Are:** Students enrolled in undergraduate or postgraduate programs.
*   **Job-to-be-Done:** Access academic, financial, hostel, and library information, check timetables, track attendance metrics, view grades, and download their digital ID card from a single application.
*   **Pain Points:** Fragmented portals, paper records, lack of real-time visibility into outstanding fees, manual library and hostel lookup systems, and lack of direct communication channels for administrative service issues.
*   **Success Criteria:** Can self-service their queries, track attendance levels, submit tickets for room transfers or billing extensions, and view grades/E-ID cards without visiting department offices.

### Teacher
*   **Who They Are:** Faculty members responsible for academics, student evaluation, and attendance.
*   **Job-to-be-Done:** Mark class-by-class attendance, create and evaluate assignments, publish internal assessment grades, and upload study materials/previous year papers.
*   **Pain Points:** Repetitive administrative tasks, manually tracking student attendance risks, manually grading and archiving student assignments, and dealing with paper/spreadsheet-based evaluations.
*   **Success Criteria:** Able to complete attendance entry in under 2 minutes, publish internal assessment results instantly, and track attendance thresholds via real-time automated flags.

### Administrator
*   **Who They Are:** Academic office staff, examination cell, accounts department, library staff, hostel staff, and super administrators.
*   **Job-to-be-Done:** Maintain institutional records, configure academic structures, manage fee structures, verify payments, allocate rooms and catalog books, and respond to student-raised tickets.
*   **Pain Points:** Out-of-sync departmental silos, lack of secure audit trails for sensitive overrides (grades, fees, roles), tedious manual CSV imports, and high overhead managing physical certificates/documents.
*   **Success Criteria:** Complete administrative tasks (like semester promotion, fee receipts, or room assignments) within a unified portal, with all actions traceably logged in an immutable audit database.

---

## 3. Feature Specifications

### Module: Authentication & User Management (AUTH)

#### F-AUTH-01: Bulk Import & Account Creation
*   **One-line Description:** Administrators upload CSV templates to batch-register student, teacher, and administrative accounts.
*   **User Story:** As a Super Administrator, I want to upload a CSV file of users so that accounts are batch-registered in Firebase and credentials are sent to them automatically.
*   **Acceptance Criteria:**
    1.  The system accepts a standard CSV file with headers for user role, full name, email, identifier, and assigned academic metadata (Department, Program, Semester, Section).
    2.  Invalid CSV formats or missing mandatory fields fail validation with a specific error message.
    3.  Valid imports trigger a Firebase Cloud Function that uses the Firebase Admin SDK to register accounts in Firebase Authentication.
    4.  The system dispatches an onboarding email containing temporary credentials via a configured third-party SMTP relay service.
*   **Priority:** P0
*   **Blueprint Reference:** "Importing users writes metadata to Firestore, triggering a Firebase Cloud Function that uses the Firebase Admin SDK to programmatically register accounts in Firebase Authentication and email them temporary credentials via a third-party SMTP relay service." (Lines 312-313)
*   **Dependencies:** None

#### F-AUTH-02: Role-Based Access Control (RBAC)
*   **One-line Description:** Restrict access to Firestore data and app features based on student, teacher, and administrator sub-roles.
*   **User Story:** As the institution, I want to restrict page views and database modifications to authorized roles so that academic, financial, and hostel data remains private and secure.
*   **Acceptance Criteria:**
    1.  Authentication is verified via Firebase Authentication.
    2.  Access to administrative modules (Super Admin, Academic Admin, Accountant, Warden, Librarian) is partitioned strictly according to sub-role attributes in the user's token.
    3.  Firestore Security Rules block unauthorized reads/writes to academic history, fees, hostel, and library collections as defined in the Permission Matrix.
    4.  Accountant, Warden, and Librarian sub-roles are blocked from viewing student grades and attendance.
*   **Priority:** P0
*   **Blueprint Reference:** "Administrators are partitioned into sub-roles (Super Admin, Academic Admin, Accountant, Warden, Librarian) with access restricted strictly to their functional modules." (Lines 630-631) & "Role-Based Access Control (including Administrator sub-roles)" (Line 642)
*   **Dependencies:** F-AUTH-01

---

### Module: Attendance (ATT)

#### F-ATT-01: Mark Attendance
*   **One-line Description:** Teachers mark student attendance class-by-class for assigned sections.
*   **User Story:** As a Teacher, I want to mark student attendance for a class session so that attendance registers are updated in real-time.
*   **Acceptance Criteria:**
    1.  The Android application lists only the subjects and sections assigned to the logged-in teacher.
    2.  The teacher selects a subject, section, date, and marks students as Present or Absent.
    3.  Attendance cannot be submitted or cached offline. Submission requires online network connectivity.
    4.  Submitting attendance registers the session to Firestore under the subject's attendance register.
*   **Priority:** P0
*   **Blueprint Reference:** "Mark and manage subject-wise attendance for assigned sections." (Line 260) & "Attendance cannot be marked or cached offline; teachers must have active internet connectivity to upload attendance." (Line 629)
*   **Dependencies:** F-AUTH-02

#### F-ATT-02: Edit Attendance Registry
*   **One-line Description:** Teachers modify submitted attendance records within 24 hours of submission.
*   **User Story:** As a Teacher, I want to edit a previously submitted attendance record within 24 hours of submission so that I can correct manual entry mistakes.
*   **Acceptance Criteria:**
    1.  The Android app displays past attendance sessions with edit options.
    2.  The edit option is disabled exactly 24 hours after the attendance submission timestamp.
    3.  Edits are updated in Firestore and trigger an updated attendance calculation for the affected students.
*   **Priority:** P0
*   **Blueprint Reference:** "Teachers can edit attendance within 24 hours of submitting the attendance record (regardless of class schedule date)." (Line 615)
*   **Dependencies:** F-ATT-01

#### F-ATT-03: Attendance Recovery Calculator & Alerts
*   **One-line Description:** Students calculate classes needed to maintain thresholds, and teachers monitor at-risk students.
*   **User Story:** As a Student, I want to compute how many classes I need to attend to meet the threshold so that I can avoid attendance penalties.
*   **Acceptance Criteria:**
    1.  The system computes attendance percentage using: `Attendance % = Attended ÷ Conducted * 100`.
    2.  The calculator outputs the number of consecutive classes a student must attend to reach the threshold: `(Attended + x) ÷ (Conducted + x) >= Threshold`.
    3.  The calculator outputs the maximum classes a student can miss before falling below the threshold.
    4.  An automated alert is triggered and dispatched as an FCM notification to students when their attendance drops below the threshold.
*   **Priority:** P1
*   **Blueprint Reference:** "Attendance Recovery Calculator" (Line 158), "Attendance Formula" (Lines 508-512), "Recovery Formula" (Lines 514-522), and "Attendance alerts are generated automatically when attendance falls below threshold." (Line 622)
*   **Dependencies:** F-ATT-01

---

### Module: Assignments (ASM)

#### F-ASM-01: Create & Upload Assignments
*   **One-line Description:** Teachers publish student assignments for assigned subjects.
*   **User Story:** As a Teacher, I want to create an assignment with instructions and deadlines so that enrolled students can complete it.
*   **Acceptance Criteria:**
    1.  The teacher enters a title, description, deadline, and optional material link.
    2.  Creating the assignment creates a document in Firestore and sends an FCM push notification to all students in the targeted section.
*   **Priority:** P0
*   **Blueprint Reference:** "Create, update, and evaluate assignments for assigned subjects." (Line 263) & "Assignment Alerts" (Line 556)
*   **Dependencies:** F-AUTH-02

#### F-ASM-02: Submit Assignments
*   **One-line Description:** Students submit completed assignments in-app before the deadline.
*   **User Story:** As a Student, I want to upload my assignment submission so that the teacher can evaluate it.
*   **Acceptance Criteria:**
    1.  The student views active assignments and uploads a submission link or document.
    2.  The assignment status changes from "Not Started" to "Submitted" upon upload.
    3.  Submissions after the deadline are flagged as late.
*   **Priority:** P0
*   **Blueprint Reference:** "Submit Assignments | Yes" (Line 130) & "Assignment Statuses" (Lines 386-390)
*   **Dependencies:** F-ASM-01

---

### Module: Grade Management (GRD)

#### F-GRD-01: Teacher Grade Entry (Internal)
*   **One-line Description:** Teachers record and publish continuous internal assessment marks.
*   **User Story:** As a Teacher, I want to record student internal assessment marks so that students can track their continuous evaluation performance.
*   **Acceptance Criteria:**
    1.  Teachers can input marks only for "Assignment Marks" and "Internal Assessment" for students in their assigned subjects.
    2.  Marks must be numerical and valid based on defined maximum limits.
    3.  Once published by the teacher, marks are immediately visible to the student in-app.
*   **Priority:** P0
*   **Blueprint Reference:** "Enter and publish grades and marks for Internal Assessments (continuous evaluation) for assigned subjects." (Lines 265-266)
*   **Dependencies:** F-AUTH-02

#### F-GRD-02: Admin Grade Entry (External)
*   **One-line Description:** Academic Administrators enter and publish mid-semester and end-semester examination marks.
*   **User Story:** As an Academic Admin, I want to record mid-semester and end-semester marks so that student final grade sheets can be computed.
*   **Acceptance Criteria:**
    1.  The Web Portal allows Academic Administrators to enter marks for "Mid-Semester Examination" and "End-Semester Examination".
    2.  The system calculates the Subject Grade, SGPA, and CGPA based on the combined marks from internal assessments, mid-terms, and final exams.
    3.  Students have read-only access to final grade sheets and computed SGPAs/CGPAs.
*   **Priority:** P0
*   **Blueprint Reference:** "External marks (Mid-Semester and End-Semester exam results) are managed by the administration department." (Lines 266-267) & "Results Structure" (Lines 393-411)
*   **Dependencies:** F-GRD-01

---

### Module: Fee Management (FEE)

#### F-FEE-01: Global Fee Structures & Due Dates
*   **One-line Description:** Accountants configure global fee schedules per program and semester.
*   **User Story:** As an Accountant, I want to define standard fee structures for each program and semester so that invoices are automatically generated for enrolled students.
*   **Acceptance Criteria:**
    1.  Accountants specify the total amount, installment options, and due dates globally for a Program + Semester combination.
    2.  Individual customization of fees is blocked.
    3.  Students enrolled in the targeted Program + Semester instantly receive fee invoices in their Android app dashboard.
*   **Priority:** P0
*   **Blueprint Reference:** "Fee Structures (strictly defined globally per Program/Semester; individual customizations are out of scope)" (Line 417)
*   **Dependencies:** F-AUTH-02

#### F-FEE-02: Payment Intent redirection & Manual Verification
*   **One-line Description:** Students initiate payment via default browser redirection and upload receipts for admin approval.
*   **User Story:** As a Student, I want to pay my fees using the system browser and upload my transaction receipt so that the accountant can verify and credit my account.
*   **Acceptance Criteria:**
    1.  The student clicks the fee payment button in the Android app, which launches the static payment portal URL in the default mobile web browser.
    2.  Partial installment payments are blocked; the student must pay the exact installment amount.
    3.  The student enters the Transaction ID and uploads a receipt image (stored in Firebase Storage) in the app, changing the status to "Pending Verification".
    4.  Accountants verify the transaction ID/image and update the status to "Success" or "Failed".
    5.  Setting status to "Success" generates a downloadable PDF receipt with Receipt Number, Student ID, Amount, and Date.
*   **Priority:** P0
*   **Blueprint Reference:** "Payment Verification Workflow" (Lines 424-432), "Installment Rules" (Lines 434-436), and "Digital Receipt Contents" (Lines 446-453)
*   **Dependencies:** F-FEE-01

---

### Module: Hostel Management (HST)

#### F-HST-01: Text-Based Room Allocation
*   **One-line Description:** Hostel Wardens allocate rooms, floors, and beds to students using standard form dropdowns.
*   **User Story:** As a Hostel Warden, I want to assign rooms and beds to students using standard form selectors so that hostel occupancy is tracked textually.
*   **Acceptance Criteria:**
    1.  The Web Portal displays a text list of Hostels, Blocks, Floors, Rooms, and Beds.
    2.  A bed can only be assigned to one active student at any given time.
    3.  Wardens assign or transfer beds via standard dropdown menus and list forms. Graphical maps or grid layouts are not displayed.
    4.  Historical allocation logs remain permanently available.
*   **Priority:** P0
*   **Blueprint Reference:** "Structure Hierarchy" (Lines 459-461), "Rules" (Lines 463-468), and "Allocation History" (Lines 476-480)
*   **Dependencies:** F-AUTH-02

---

### Module: Library Management (LIB)

#### F-LIB-01: Book Catalog & Borrow Tracking
*   **One-line Description:** Librarians log book checkouts and returns, and students browse subject-linked books.
*   **User Story:** As a Librarian, I want to record book issuances and returns so that library inventory and student borrowing limits are enforced.
*   **Acceptance Criteria:**
    1.  Librarians catalog books and tag them with subjects to assist student discovery.
    2.  Students cannot check out books if their active checkout count is 5. Issue duration is locked to 14 days.
    3.  Teachers cannot check out books if their active checkout count is 10. Issue duration is locked to 30 days.
    4.  Fines are not calculated or collected by the system.
*   **Priority:** P1
*   **Blueprint Reference:** "Librarian Features" (Lines 333-336), "Library Management System" (Lines 488-495), and "Constraints" (Lines 496-503)
*   **Dependencies:** F-AUTH-02

---

### Module: Ticket Resolution (TKT)

#### F-TKT-01: Support Ticketing System
*   **One-line Description:** Students submit support tickets that are automatically categorized and routed to corresponding administrators.
*   **User Story:** As a Student, I want to submit a ticket for a hostel room transfer, payment issue, or general inquiry so that the relevant administrator can resolve it.
*   **Acceptance Criteria:**
    1.  Students submit tickets choosing from categories: Academic Admin, Accounts, Hostel, or Library.
    2.  Academic tickets route to the Academic Admin; fee/payment tickets to the Accountant; room transfers to the Hostel Warden; book issues/lost books to the Librarian.
    3.  Administrators view tickets in their web portal, post replies, and update the status (Open, Resolved).
    4.  Teachers do not see, route, or respond to tickets.
*   **Priority:** P1
*   **Blueprint Reference:** "Ticket Submission" (Lines 189-191), "Ticket Resolution" (Lines 321, 324-325, 329-330, 335-336), and "Students can request hostel transfers by raising a support ticket in-app" (Lines 465-466)
*   **Dependencies:** F-AUTH-02

---

### Module: Communication & Assistant (COM)

#### F-COM-01: Announcements & Notifications
*   **One-line Description:** Teachers and admins publish announcements, and the system sends FCM push notifications.
*   **User Story:** As a Teacher or Admin, I want to publish an announcement so that targeted students are notified instantly in-app.
*   **Acceptance Criteria:**
    1.  Teachers target announcements to their assigned subjects/sections. Admins can target globally or department-wise.
    2.  Publishing creates a Firestore record and fires an FCM push notification.
    3.  Announcements are cached locally on students' devices for offline access.
    4.  Notifications are persisted in-app and purged automatically after 90 days.
*   **Priority:** P0
*   **Blueprint Reference:** "Announcements" (Line 277-278, 308), "Notification System" (Lines 545-570), and "Offline Support — Students" (Line 651)
*   **Dependencies:** F-AUTH-02

#### F-COM-02: Campus Assistant (RAG-Powered)
*   **One-line Description:** An AI campus assistant resolves student queries based strictly on uploaded FAQs and papers.
*   **User Story:** As a Student, I want to ask the Campus Assistant FAQs or ask for previous papers so that I get instant context-specific answers.
*   **Acceptance Criteria:**
    1.  The assistant utilizes a Retrieval-Augmented Generation (RAG) model hosted on the backend.
    2.  The model uses a low-cost LLM API (Gemini Developer API) and Firestore Vector Search to locate matching FAQ blocks or previous papers.
    3.  If a query is outside the uploaded FAQ/Paper scope, the assistant prints an out-of-context fallback message and links directly to Contact Us / Emergency Contacts.
    4.  The assistant interface includes quick-tap query buttons to fetch student data (attendance summary, fee due, hostel room details) directly from Firestore (bypassing LLM generation).
*   **Priority:** P1
*   **Blueprint Reference:** "Campus Assistant (RAG-Powered)" (Lines 240-246)
*   **Dependencies:** F-AUTH-02

---

### Module: Institutional Administration (ADM)

#### F-ADM-01: Semester Promotion Roll-overs
*   **One-line Description:** Super Administrators trigger semester promotions that archive academic history and roll over sections.
*   **User Story:** As a Super Admin, I want to trigger a semester promotion for a program so that student academic semesters and sections increment systematically.
*   **Acceptance Criteria:**
    1.  Super Admins trigger the promotion for selected Programs.
    2.  For students under Semester 8, `currentSemester` increments by 1.
    3.  Section letters roll over using year-based rules managed by the Academic Administration department (e.g., a student in CS-11 in Year 1/Sem 2 moves to CS-21 in Year 2/Sem 3).
    4.  Completed semester attendance and subject enrollments archive into an `academicHistory` subcollection.
    5.  Active subject registers for the new semester initialize automatically based on the master timetable.
    6.  Students completing Semester 8 transition to an inactive "Graduated/Alumni" status.
*   **Priority:** P1
*   **Blueprint Reference:** "Semester Promotion" (Lines 344-354)
*   **Dependencies:** F-AUTH-02

#### F-ADM-02: Immutable Audit Logger
*   **One-line Description:** Write change logs to an immutable repository for role changes, payment updates, grade overrides, and hostel assignments.
*   **User Story:** As an Institution, I want to record administrative modifications in an immutable log so that audit history is fully traceable.
*   **Acceptance Criteria:**
    1.  The system writes log entries to a read-only `auditLogs` collection on user management actions, fee status changes, grade overrides, and hostel reassignments.
    2.  Logs record: User ID, Action, Timestamp, Previous Value, and New Value.
    3.  Firestore Security Rules block all update and delete requests to the `auditLogs` collection.
*   **Priority:** P1
*   **Blueprint Reference:** "Audit Log Viewer Tracked Information" (Lines 355-360) & "Audit Logging" (Lines 603-605)
*   **Dependencies:** F-AUTH-02

---

## 4. MVP Scope

### Included in MVP (v1.0)
*   **F-AUTH-01:** Bulk Import & Account Creation
*   **F-AUTH-02:** Role-Based Access Control (RBAC)
*   **F-ATT-01:** Mark Attendance (Online only)
*   **F-ATT-02:** Edit Attendance Registry (24h Window)
*   **F-ATT-03:** Attendance Recovery Calculator & Alerts
*   **F-ASM-01:** Create & Upload Assignments
*   **F-ASM-02:** Submit Assignments
*   **F-GRD-01:** Teacher Grade Entry (Internal)
*   **F-GRD-02:** Admin Grade Entry (External)
*   **F-FEE-01:** Global Fee Structures & Due Dates
*   **F-FEE-02:** Payment Intent Redirection & Manual Verification
*   **F-HST-01:** Text-Based Room Allocation
*   **F-LIB-01:** Book Catalog & Borrow Tracking
*   **F-TKT-01:** Support Ticketing System (Admin Routing)
*   **F-COM-01:** Announcements & Notifications
*   **F-COM-02:** Campus Assistant (RAG-Powered)
*   **F-ADM-01:** Semester Promotion Roll-overs
*   **F-ADM-02:** Immutable Audit Logger

### Explicitly Deferred (Out of Scope)
*   Multi-University Support
*   Parent Portal
*   Biometric Attendance (e.g. fingerprint, facial scans)
*   Online Examination Delivery & Proctoring
*   Placement/Recruitment Management
*   Discussion Forums
*   RFID Library Integration & Barcode Scanning
*   Scholarship Management
*   AI-Based Automated Grading
*   Library Fine Collection
*   Integrated Payment Gateways (Razorpay/Stripe SDKs integrated natively inside the app)
*   AI Record Modifications & AI Question Bank Generation

---

## 5. Non-Functional Requirements

### Performance
*   **Login latency:** Authentication operations (checking roles and logging in) must complete under 3 seconds on standard mobile networks (3G/4G).
*   **Attendance Retrieval:** Querying and rendering subject-wise attendance logs on the Student Dashboard must complete under 2 seconds.
*   **Search Queries:** Global directory, book catalog, and teacher lookup searches must return matching database results in under 10 seconds.

### Reliability & Uptime
*   **Availability:** Target 99.9% application uptime, excluding scheduled database maintenance windows.
*   **Security:** Firestore Security Rules must block cross-user data leaks; no student can query another student's fee records, hostel allocations, or grades.

### Data Retention & Caching
*   **FCM Notifications:** Notifications remain stored locally in the mobile application database for 90 days, after which they are purged.
*   **Offline Access (Students):** Timetable, Attendance Summary, and Announcements are cached locally via Firestore's native persistent cache, showing the timestamp of the last successful synchronization.
*   **Offline Access (Teachers):** None. Attendance marking requires an active internet connection.

---

## 6. Assumptions and Risks

### Assumptions
*   **Active Internet for Teachers:** Teachers have access to active internet connectivity when marking attendance in the classroom; offline caching for attendance marking is not required.
*   **UPI Redirection Compatibility:** External payment links redirecting to the default system browser correctly resolve UPI application package hooks on standard Android devices.
*   **Firestore Security Invariance:** Firebase Rules remain the sole line of defense for database isolation, and no server-side custom backends (other than specific Cloud Functions) are introduced.

### Risks
*   **RAG API Billing & Cost Creep:** Hosting a vector search pipeline or LLM API could exceed the $50 infrastructure budget if student queries scale quickly. If billing spikes, the RAG assistant could be disabled or rate-limited.
*   **SMTP Mail Deliverability:** emails containing temporary passwords sent via free SMTP limits might be flagged as spam, interrupting the user onboarding flow.

---

## 7. Open Questions

| Question | Owner | Deadline |
|---|---|---|
| Which third-party SMTP relay provider will be used for onboarding email dispatch? | [Super Admin / System Architect] | June 30, 2026 |
| Will there be a rate limit enforced on the Gemini Developer API to stay within the $50 hosting budget? | [Lead Developer] | July 07, 2026 |
| Under what exact conditions can an Accountant override a rejected fee status back to Pending? | [Accounts Dept] | July 15, 2026 |
