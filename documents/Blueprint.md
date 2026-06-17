# UniFlow — University Management System
## System Blueprint & Technical Specification

| | |
|---|---|
| **VERSION** | 1.0 FINAL |
| **UPDATED** | June 2026 |
| **STATUS** | LOCKED |

**Modules:** Academics · Attendance · Assignments · Results · Fees · Hostel · Library · Reports · Notifications · Examinations

*Confidential · Internal Use Only · UniFlow © 2026*

---

## Table of Contents

1. Project Identity
2. Users and Roles
3. Platform and Technology Stack
4. Academic Structure
5. Permission Matrix
6. Student Features
7. Teacher Features
8. Administrator Features
9. Teacher Directory
10. Assignment Lifecycle
11. Results Structure
12. Fee Management System
13. Hostel Management System
14. Library Management System
15. Attendance Intelligence Engine
16. Academic Calendar
17. Notification System
18. Reports
19. Data Ownership and Retention
20. Business Rules
21. Non-Functional Requirements
22. Explicit Out of Scope
23. Constraints
24. Success Metrics

---

## 1. Project Identity

**Name**
UniFlow — University Management System

**One-Line Purpose**
A role-based university ERP platform that centralizes academics, attendance, assignments, fees, hostel management, library services, communication, and institutional administration into a single ecosystem.

**Core Problem Being Solved**
- Universities frequently operate using disconnected systems, spreadsheets, paper records, WhatsApp groups, and department-specific portals.
- Students struggle to access information.
- Teachers spend excessive time on administration.
- Administrators lack centralized visibility into institutional operations.

**Why This Problem, Why Now**
- Modern universities require mobile-first access to information.
- Cloud infrastructure, digital payments, push notifications, and intelligent assistants make it possible to streamline operations through a unified platform.

---

## 2. Users and Roles

### Student
| | |
|---|---|
| **Who They Are** | Students enrolled in undergraduate or postgraduate programs. |
| **Primary Goal** | Access academic, financial, hostel, and library information from a single application. |
| **Frustration** | Information is fragmented across departments and systems. |

### Teacher
| | |
|---|---|
| **Who They Are** | Faculty members responsible for academics and student evaluation. |
| **Primary Goal** | Manage attendance, assessments, assignments, and learning resources efficiently. |
| **Frustration** | Manual record keeping and repetitive administrative work. |

### Administrator
| | |
|---|---|
| **Who They Are** | Academic office staff, examination cell, accounts department, library staff, hostel staff, and institutional administrators. |
| **Primary Goal** | Maintain institutional records and provide university services efficiently. |
| **Frustration** | Data is spread across departments and disconnected tools. |

---

## 3. Platform and Technology Stack

| Component | Technology |
|---|---|
| Student Platform | Android Application |
| Teacher Platform | Android Application |
| Administrator Platform | Web Portal |
| Mobile Stack | Kotlin · Jetpack Compose · MVVM |
| Web Stack | React · Material UI |
| Backend | Firebase (including Cloud Functions) |
| Database | Cloud Firestore |
| Authentication | Firebase Authentication |
| Storage | Firebase Storage |
| Notifications | Firebase Cloud Messaging (FCM) |
| Payments | University External Payment Link (opened in default System Browser to support app-deep-linking) |
| AI Services / Assistant | RAG Model (FAQ & Previous Year Papers support) |

---

## 4. Academic Structure

**Hierarchy**

> University → Department → Program → Semester → Subject → Section → Student

- Students belong to one Program, one Semester, and one Section.
- Subjects are inherited through section enrollment.

---

| Module | Student | Teacher | Super Admin | Academic Admin | Accountant | Hostel Warden | Librarian |
|---|---|---|---|---|---|---|---|
| View Attendance | Yes | Yes | Yes | Yes | No | No | No |
| Mark Attendance | No | Yes | Yes | Yes | No | No | No |
| Edit Attendance | No | Yes (24 hrs) | Yes | Yes | No | No | No |
| View Results | Yes (Own) | Yes (Assigned) | Yes | Yes | No | No | No |
| Publish Results | No | Yes (Internal) | Yes | Yes (External) | No | No | No |
| Create Assignments | No | Yes | Yes | Yes | No | No | No |
| Submit Assignments | Yes | No | No | No | No | No | No |
| Upload Study Materials | No | Yes | Yes | Yes | No | No | No |
| View Library Records | Yes | Yes | Yes | Yes | No | No | Yes |
| Manage Library Records | No | No | Yes | No | No | No | Yes |
| View Fee Records | Yes (Own) | No | Yes | No | Yes | No | No |
| Manage Fee Records | No | No | Yes | No | Yes | No | No |
| View Hostel Records | Yes (Own) | No | Yes | No | No | Yes | No |
| Manage Hostel Records | No | No | Yes | No | No | Yes | No |
| Submit Tickets | Yes | No | No | No | No | No | No |
| Resolve Tickets | No | No | Yes | Yes (Academic) | Yes (Accounts) | Yes (Hostel) | Yes (Library) |
| View Audit Logs | No | No | Yes | No | No | No | No |

---

## 6. Student Features

### Dashboard
- Attendance Summary
- Assignment Summary
- Fee Status
- Hostel Status
- Library Due Books
- Notifications
- Academic Calendar

### Attendance
- Subject-wise Attendance
- Overall Attendance
- Attendance Recovery Calculator
- Attendance Risk Alerts

### Academics
- Timetable
- Assignments
- Results
- Grade Sheets
- Study Materials
- Previous Year Papers

### Library
- Borrow History
- Due Dates
- Available Books
- Subject-wise Books

### Fees
- Outstanding Dues
- Installments
- Online Payments
- Fee Receipts
- Payment History

### Hostel
- Room Allocation
- Hostel Validity
- Hostel Fee Status
- Hostel Receipts

### Communication
- Announcements
- Ticket Submission: Students can raise support tickets for room transfers, fee queries, library disputes, or academic admin questions. Tickets are routed to the corresponding administrator (Wardens, Accountants, Librarians, or Academic Admins) for resolution. Teachers do not participate in ticketing.
- Notification Center

### Teacher Directory
- Teacher Name
- Department
- Designation
- Assigned Subjects
- Official Email
- Office Location
- Consultation Hours — Read-only access (Students can contact faculty externally using listed emails or during consultation hours; there is no direct in-app teacher contact or messaging)

### Examination Services
- View Examination Schedule
- View Internal Assessment Schedule
- View Mid-Semester Examination Schedule
- View End-Semester Examination Schedule
- View Hall Ticket Information

### Digital ID Card (E-ID Card)
- **E-ID Card Viewer:** Students can view and download a digital copy of their E-ID Card in-app. If a student misplaces or loses their physical card, they can retrieve the digital copy directly. Semi-semester physical ID card issuance is handled offline by the university.

### Search
- Subjects
- Study Materials
- Previous Year Papers
- Books
- Teachers

### About University
- University Name
- University Logo
- History
- Mission
- Vision
- Address
- Website
- Contact Information
- Emergency Contacts

### Campus Assistant (RAG-Powered)
- **FAQ & Papers RAG Model:** Uses a Retrieval-Augmented Generation (RAG) model (hosted on the backend via Cloud Functions) to answer student questions.
- **Strict Scope Guardrails:** The model is strictly constrained to answering questions based on the uploaded University FAQs and Previous Year Question Papers.
- **Out-of-Context Handler:** If a student asks a query outside the RAG knowledge base (e.g., general chat or out-of-scope tasks), the assistant redirects them to the **Contact Us** or **Emergency Contacts** section.
- **Navigation Help:** Text-only directional guides (e.g., classroom and office locations) instead of graphic or interactive map visualization.
- **Student Data Queries:** Quick tap-buttons to retrieve active attendance, fee status, and hostel details from Firestore (bypassing the text LLM parser for precision).

### Service Request Lifecycle

**Request Flow**

> Submitted → Under Review → Approved / Rejected → Completed

*Note: For certificates, "Completed" indicates the generated PDF is available for in-app download. For physical items like duplicate IDs, it indicates the item is ready for office pickup.*

---

## 7. Teacher Features

### Attendance Management
- Mark and manage subject-wise attendance for assigned sections.

### Assignment Management
- Create, update, and evaluate assignments for assigned subjects.

### Grade Management
- Enter and publish grades and marks for Internal Assessments (continuous evaluation) for assigned subjects. External marks (Mid-Semester and End-Semester exam results) are managed by the administration department.

### Study Materials
- Upload and manage study materials for assigned subjects.

### Previous Year Papers
- Upload and manage previous year question papers.

### Student Performance Monitoring
- View and track student performance across assessments and attendance.

### Announcements
- Publish announcements targeted to assigned sections or subjects.



### Attendance Risk Monitoring
- Students Below Attendance Threshold
- Students Near Attendance Threshold
- Subject-wise Attendance Summary

### Teacher Profile Management
- Office Location
- Contact Information
- Consultation Hours

### Search
- Students
- Subjects
- Assignments
- Study Materials

### Previous Year Papers Upload
- Teachers upload and index previous year question papers to the RAG database for students to access.

---

## 8. Administrator Features

*Administrative features are partitioned by sub-role access levels:*

### Super Administrator Features
- **User Management:** Create, update, and deactivate student, teacher, and administrative accounts.
- **Bulk Import & Auth Creation:**
  - Upload CSV templates for Students, Teachers, and Subjects.
  - Importing users writes metadata to Firestore, triggering a **Firebase Cloud Function** that uses the Firebase Admin SDK to programmatically register accounts in Firebase Authentication and email them temporary credentials via a third-party SMTP relay service.
- **Audit Log Viewer:** Access read-only immutable logs capturing all user management actions, fee edits, grade overrides, and hostel changes.
- **Semester Promotion Management:** Trigger semester transitions (described below).

### Academic Administrator Features
- **Academic Structure Management:** Manage departments, programs, semesters, subjects, and sections.
- **Timetable & Calendar:** Create and publish timetables, section details, and the institutional academic calendar.
- **Examination Management:** Define examination schedules, mid/end-semester timelines, and read-only hall ticket allocations.
- **Attendance Oversight:** Institution-wide and subject-level attendance audits.
- **External Marks Management:** Enter, update, and publish Mid-Semester and End-Semester examination marks and results.
- **Ticket Resolution:** Review and resolve academic and general administration support tickets.

### Accounts Administrator (Accountant) Features
- **Fee Management:** Define global fee structures per Program and Semester, set installment deadlines, and manually verify transactions.
- **Payment Verification:** Verify student-submitted payment receipts and transaction references against bank records, marking statuses as Success or Failed, and generating receipts.
- **Ticket Resolution:** Review and resolve fee payment, invoice, and installment extension support tickets.
- **Reporting:** Export periodic collection and outstanding fee summaries to CSV/PDF.

### Hostel Warden Features
- **Hostel Allocation:** Manage blocks, floors, rooms, and text-based bed allocations using simple form dropdowns (no visual maps).
- **Hostel Transfers:** Approve and process student room/bed transfer requests.
- **Ticket Resolution & Room Transfers:** Process hostel room transfer requests raised via tickets and perform room/bed updates.
- **Occupancy Reporting:** Export occupancy audits.

### Librarian Features
- **Library Catalog Management:** Catalog books, link books to subjects, and track availability status.
- **Borrow & Return Records:** Log student issues and returns (maximum 5 books, 14 days duration).
- **Ticket Resolution:** Resolve library borrowing disputes, book catalog issues, and lost book reports raised via tickets.

---

### Shared Operations

### Search
- Students, Teachers, Subjects, Programs, Books, Hostel Records, and Fee Records searchable by authorized sub-roles.

### Semester Promotion

**Promotion Path**

> Semester 1 → Semester 2 → Semester 3 → Semester 4 → Semester 5 → Semester 6 → Semester 7 → Semester 8

**State Transition Logic:**
1. The student's `currentSemester` attribute is incremented (up to Semester 8). Students who complete Semester 8 are marked as "Graduated/Alumni" and their status is set to inactive.
2. Active subject enrollments and attendance records for the completed semester are archived into an `academicHistory` subcollection.
3. The student's active subjects are updated and new attendance registers are initialized based on the master timetable for their new section. Section assignments do not remain identical (e.g., CS-11 for Year 1 Sem 1/2 rolls over to CS-21 for Year 2 Sem 3/4, where the first digit signifies year and the second signifies section/stream). The exact roll-over naming convention and allocation are defined and managed by the Academic Administration department.

### Audit Log Viewer Tracked Information
- User
- Action
- Timestamp
- Previous Value
- New Value

---

## 9. Teacher Directory

- Teacher Name
- Department
- Designation
- Assigned Subjects
- Official Email
- Office Location
- Consultation Hours

**Access:** Read-only for students.

Teachers may update their own office location, contact information, and consultation hours.

---

## 10. Assignment Lifecycle

**Assignment Workflow**

> Teacher Creates Assignment → Student Submits → Teacher Reviews → Marks Assigned → Published

**Assignment Statuses**

| Not Started | Submitted | Reviewed | Graded |
|---|---|---|---|

---

## 11. Results Structure

### Assessment Components

| Component | Description |
|---|---|
| Assignment Marks | Evaluated from submitted assignments |
| Internal Assessment | Continuous internal evaluation marks |
| Mid-Semester Examination | Mid-term examination marks |
| End-Semester Examination | Final semester examination marks |

### Computed Outputs

| Output | Description |
|---|---|
| Subject Grade | Derived from combined component marks for each subject |
| SGPA | Semester Grade Point Average calculated across all subjects in a semester |
| CGPA | Cumulative Grade Point Average calculated across all completed semesters |

---

## 12. Fee Management System

### Features
- Fee Structures (strictly defined globally per Program/Semester; individual customizations are out of scope)
- Installments
- Due Dates
- Payment Tracking
- University External Payment Link (opens a static payment portal URL in the default system browser to support native UPI/payment application app-linking)
- Digital Receipts

### Payment Verification Workflow

**Payment Flow**

> Student Initiates Payment → System Browser Opens External Payment Link → Student Completes Payment → Student Uploads Transaction ID & Receipt Image In-App → Accounts Admin Verifies Transaction → Status Set to Success → Receipt Generated

**Payment Statuses**

| Pending Verification | Success | Failed | Cancelled |

### Installment Rules
- Partial payment inside a single installment is not allowed.
- Students must pay the complete installment amount.

### Fee Reminders
- 30 Days Before Due Date
- 14 Days Before Due Date
- 7 Days Before Due Date
- 1 Day Before Due Date
- Due Date
- Overdue

### Digital Receipt Contents
- Receipt Number
- Transaction ID
- Student ID
- Student Name
- Amount
- Date
- Payment Method — Download Format: PDF

---

## 13. Hostel Management System

**Structure Hierarchy**

> Hostel → Block → Floor → Room → Bed

### Rules
- One Bed = One Student at any given time.
- Only administrators (Hostel Wardens) may transfer students between rooms in the database.
- Students can request hostel transfers by raising a support ticket in-app, which must be reviewed and approved/executed by the Hostel Warden.
- **Text-Based Management:** All room allocations and transfers must be managed via standard form dropdowns and list views (visual graphic maps or grid selectors are out of scope).

### Features
- Allocation Tracking
- Occupancy Tracking
- Hostel Fees
- Hostel Receipts
- Hostel Validity Tracking

### Allocation History
- Previous Room Allocations
- Allocation Dates
- Transfer History
- Historical records remain permanently available to administrators.

### Reminders
- Fee Due Reminders
- Allocation Expiry Reminders

---

## 14. Library Management System

### Features
- Subject-linked Books (linked to standard subjects like 'Mathematics' or 'Data Structures' to support easy course reading discovery, though searchable globally)
- Borrow Records
- Return Records
- Availability Tracking

### Constraints

| | |
|---|---|
| Maximum Books Per Student | 5 |
| Student Issue Duration | 14 Days |
| Maximum Books Per Teacher | 10 |
| Teacher Issue Duration | 30 Days |
| Fine Collection | Out of Scope |

---

## 15. Attendance Intelligence Engine

### Attendance Formula

**Formula**

> Attendance % = Attended ÷ Conducted × 100

### Recovery Formula

**Recovery Calculation**

> (Attended + x) ÷ (Conducted + x) ≥ Threshold

- Output: Classes Needed to Reach Threshold
- Output: Maximum Classes Student Can Miss

---

## 16. Academic Calendar

### Features
- Semester Start Dates
- Semester End Dates
- Examination Dates
- Registration Windows
- Fee Deadlines
- Public Holidays

### Calendar Notifications

**Automated Notification Triggers**

> Upcoming Exams → Registration Deadlines → Fee Deadlines → Semester Start → Semester End → Public Holidays

Calendar events are published by administrators. Notifications are automatically dispatched to all relevant users based on event type and proximity.

---

## 17. Notification System

| | |
|---|---|
| **Delivery** | FCM Push Notifications |
| **Persistence** | Stored In-App — Retention: 90 Days |

### Notification Types
- Attendance Alerts
- Fee Reminders
- Hostel Reminders
- Assignment Alerts
- Announcements
- Calendar Events

### Notification States
- Unread
- Read
- Archived

### Notification Center
- View Notification History
- Mark Notifications as Read
- Archive Notifications

---

## 18. Reports

| Report | Description |
|---|---|
| Attendance Reports | Institution-wide and subject-level attendance summaries. |
| Academic Performance Reports | Student grades, SGPA, CGPA, and assessment breakdowns. |
| Fee Collection Reports | Total fees collected per period, per program, or per student. |
| Outstanding Fee Reports | Students with pending or overdue fee installments. |
| Hostel Occupancy Reports | Room-wise and block-wise occupancy status. |
| Library Borrowing Reports | Book issuance, return records, and overdue tracking. |

### Export Formats

> PDF · CSV

---

## 19. Data Ownership and Retention

### Ownership
- Institution owns all data: Academic Records, Attendance, Fees, Hostel, Library.

### Retained Permanently
- Student Records
- Teacher Records
- Attendance Records
- Fee Receipts
- Hostel Allocation History
- Academic Results
- Soft deletion only — No hard deletes.

### Audit Logging
- Track changes to critical fields (specifically user role changes, fee verification status updates, grade overrides, and hostel room assignments) capturing the previous and new values. Full-entity state differences for other modifications are omitted to optimize performance and storage.
- Audit logs cannot be modified or deleted.

---

## 20. Business Rules

1. Students cannot self-register.
2. One account = one role.
3. Students cannot modify attendance.
4. Students cannot modify grades.
5. Teachers can edit attendance within 24 hours of submitting the attendance record (regardless of class schedule date).
6. One bed can be assigned to only one student at a time.
7. Subjects are inherited through section enrollment.
8. Receipt is generated only after administrative (Accountant) verification of the submitted payment receipt and transaction ID.
9. Partial installment payments are not allowed.
10. Hostel transfers require administrator approval.
11. Historical hostel allocations must be retained permanently.
12. Attendance alerts are generated automatically when attendance falls below threshold.
13. Notification history is retained for 90 days.
14. Only administrators (Hostel Wardens) may perform hostel room transfers.
15. Hall ticket information is read-only for students.
16. Audit logs cannot be modified or deleted.
17. Campus Assistant answers queries using a restricted FAQ & Papers RAG model and redirects out-of-context queries to Contact Us.
18. Service requests must move through the defined approval workflow.
19. Attendance cannot be marked or cached offline; teachers must have active internet connectivity to upload attendance.
20. Administrators are partitioned into sub-roles (Super Admin, Academic Admin, Accountant, Warden, Librarian) with access restricted strictly to their functional modules.

---

## 21. Non-Functional Requirements

### Performance
- Login: Under 3 seconds
- Attendance Retrieval: Under 2 seconds

### Security
- Firebase Authentication
- Role-Based Access Control (including Administrator sub-roles)
- Firestore Security Rules

### Availability
- Target: 99.9% uptime

### Offline Support — Students
- Timetable (Cached via Firestore's native offline persistence, showing last synced timestamp)
- Attendance Summary (Cached via Firestore's native offline persistence, showing last synced timestamp)
- Announcements (Cached via Firestore's native offline persistence, showing last synced timestamp)

### Offline Support — Teachers
- None. Attendance marking requires online network connectivity.

---

## 22. Explicit Out of Scope

| | |
|---|---|
| ✕ Multi-University Support | ✕ Parent Portal |
| ✕ Biometric Attendance | ✕ Online Examinations |
| ✕ Placement Management | ✕ Discussion Forums |
| ✕ RFID Library Integration | ✕ Barcode Scanning |
| ✕ Scholarship Management | ✕ AI-Based Grading |
| ✕ AI Record Modification | ✕ Student Self Enrollment |
| ✕ AI Question Bank Generation | ✕ Online Exam Proctoring |
| ✕ Fine Collection (Library) | ✕ Integrated Payment Gateways (Razorpay SDKs) |

---

## 23. Constraints

| | |
|---|---|
| **Team Size** | 1 Developer |
| **Timeline** | 8–10 Weeks |
| **Budget** | Under $50 |

---

## 24. Success Metrics

| Metric | Criteria |
|---|---|
| Attendance | Attendance alerts are generated accurately when thresholds are crossed. |
| Fees | Payments are verified and receipts are generated correctly after Accountant confirmation of transaction ID and receipt image. |
| Hostel | Allocation and expiry tracking function correctly with full historical records. |
| Library | Borrow and return records remain accurate. |
| Reporting | Reports are generated successfully across all modules in PDF and CSV formats. |
| Reliability | No cross-user data leakage occurs. |
| User Satisfaction | Users can complete common tasks without administrator assistance. |
| Student Services | Service requests are processed successfully from submission through completion. |
| Examination | Examination schedules and hall ticket information are accessible without administrator assistance. |
| Search | Users locate requested records within 10 seconds. |
| Auditability | All administrative actions are fully traceable through audit logs. |

---

*Confidential · Internal Use Only · UniFlow © 2026*
