# Screens Specification — UniFlow

This document specifies the screens for the student and teacher Android mobile applications and the administrator React web portal.

---

## 1. Student Mobile Screens

### **SCR-STUDENT-01 — Student Dashboard**
*   **Role:** Student
*   **Purpose:** Provides a centralized view of attendance summaries, outstanding fees, library dues, hostel allocations, and recent announcements.
*   **Route reference:** `/student/dashboard` (To be defined in Routes.md)
*   **Entry points:** 
    *   Auth Screen (Success)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Attendance Summary Card | Firestore | Direct Firestore Read | Shows overall attendance % |
    | Outstanding Dues Card | Firestore | Direct Firestore Read | Displays pending installment invoices |
    | E-ID Card Banner | Firestore | Direct Firestore Read | Quick shortcut to download E-ID Card |
    | Announcements List | Firestore | Direct Firestore Read | Shows recent targeted announcements |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | View Attendance | Tap Card | Redirects to SCR-STUDENT-02 | None |
    | View Fees | Tap Card | Redirects to SCR-STUDENT-03 | None |
    | View RAG Assistant | Tap Icon | Launches SCR-STUDENT-07 | None |
    | Raise Ticket | Tap Icon | Launches SCR-STUDENT-06 | None |
*   **State variations:**
    *   *Loading:* Renders shimmering boxes for card elements.
    *   *Empty:* Shows default placeholder if no announcements or dashboard states exist.
    *   *Error:* Displays connection retry dialog.
*   **Exit points:** SCR-STUDENT-02, SCR-STUDENT-03, SCR-STUDENT-04, SCR-STUDENT-05, SCR-STUDENT-06, SCR-STUDENT-07, SCR-STUDENT-08

---

### **SCR-STUDENT-02 — Attendance Recovery Analysis**
*   **Role:** Student
*   **Purpose:** Allows students to view subject-wise attendance logs and calculate classes required to meet thresholds.
*   **Route reference:** `/student/attendance`
*   **Entry points:** 
    *   SCR-STUDENT-01 (Tap Attendance Card)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Subject Registers List | Firestore | Direct Firestore Read | Displays list of subjects |
    | Recovery Calculator | Cloud Function | `GET /api/v1/students/{studentId}/attendance/analysis` | Shows classes needed / can miss |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Calculate Recovery | Change Threshold Slider | Re-queries recovery analysis endpoint | `GET /api/v1/students/{studentId}/attendance/analysis` |
*   **State variations:**
    *   *Loading:* Displays circular progress indicator.
    *   *Empty:* "No class sessions conducted yet."
    *   *Error:* "Failed to retrieve attendance data."
*   **Exit points:** SCR-STUDENT-01

---

### **SCR-STUDENT-03 — Fee Invoices and Payments**
*   **Role:** Student
*   **Purpose:** Enables students to view installment dues, make online payments, and upload receipts.
*   **Route reference:** `/student/fees`
*   **Entry points:** 
    *   SCR-STUDENT-01 (Tap Fees Card)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Installment Invoices List| Firestore | Direct Firestore Read | Shows invoices and due status |
    | Transaction Receipt Form| Firestore / Storage | `POST /api/v1/students/{studentId}/payments` | Upload form for transaction ID / receipt image |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Pay Online | Tap Pay Button | Launches static Payment Portal in System Browser | None (External URL redirect) |
    | Submit Receipt | Tap Submit | Uploads image and updates payment log | `POST /api/v1/students/{studentId}/payments` |
*   **State variations:**
    *   *Loading:* Displays locking screen overlay during image upload.
    *   *Error:* File size exceeds 5MB alert.
*   **Exit points:** SCR-STUDENT-01, SCR-STUDENT-08 (Modal receipt download)

---

### **SCR-STUDENT-04 — Library Catalog & Borrow History**
*   **Role:** Student
*   **Purpose:** Allows students to search catalog books and view their active checkouts and due dates.
*   **Route reference:** `/student/library`
*   **Entry points:** 
    *   SCR-STUDENT-01 (Tap Menu Option)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Book Catalog Search Bar | Firestore | Direct Firestore Read | Searchable book index |
    | Active Borrows List | Firestore | Direct Firestore Read | Shows books currently checked out |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Search Books | Type text | Filters book items matching subject/title | None (Direct Firestore query) |
*   **Exit points:** SCR-STUDENT-01

---

### **SCR-STUDENT-05 — Digital E-ID Card**
*   **Role:** Student
*   **Purpose:** Provides a downloadable E-ID Card to verify student credentials offline.
*   **Route reference:** `/student/id-card`
*   **Entry points:** 
    *   SCR-STUDENT-01 (Tap E-ID Card Banner)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Digital Card Graphic | Firestore | Direct Firestore Read | Renders name, program, semester, ID |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Download copy | Tap Download | Saves E-ID Card PDF to device storage | None (Saves raw canvas PDF) |
*   **Exit points:** SCR-STUDENT-01

---

### **SCR-STUDENT-06 — Submit Support Ticket**
*   **Role:** Student
*   **Purpose:** Student submits help tickets categorized for specific admin resolution.
*   **Route reference:** `/student/tickets/new`
*   **Entry points:** 
    *   SCR-STUDENT-01 (Tap Help Icon)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Ticket Category Dropdown | Static enum | None | Categories: academic, accounts, hostel, library |
    | Query Description Box | Text input | `POST /api/v1/tickets` | Capped at 1000 characters |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Submit Ticket | Tap Submit | Submits support ticket and returns success alert | `POST /api/v1/tickets` |
*   **Exit points:** SCR-STUDENT-01

---

### **SCR-STUDENT-07 — Campus RAG Assistant**
*   **Role:** Student
*   **Purpose:** Text chat interface for resolving FAQs and accessing past papers.
*   **Route reference:** `/student/assistant`
*   **Entry points:** 
    *   SCR-STUDENT-01 (Tap Assistant Icon)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Chat Messages List | Local state | None | Displays text log of query and responses |
    | Quick Query Buttons | Firestore | Direct Firestore Read | Bypasses LLM parser for direct queries |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Ask Question | Tap Send | Submits query and appends assistant output | `POST /api/v1/students/assistant/query` |
    | Tap Quick Check | Tap Button | Fetches database details immediately (e.g. fees) | Direct Firestore Read |
*   **Exit points:** SCR-STUDENT-01

---

## 2. Teacher Mobile Screens

### **SCR-TEACHER-01 — Teacher Dashboard**
*   **Role:** Teacher
*   **Purpose:** Displays assigned subject cards, announcements publish portal, and navigation links.
*   **Route reference:** `/teacher/dashboard`
*   **Entry points:** 
    *   Auth Screen (Success)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Mapped Subjects List | Firestore | Direct Firestore Read | Cards for each assigned subject/section |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Open Class | Tap Subject Card | Launches SCR-TEACHER-02 | None |
    | Post Announcement | Tap Action Button | Launches SCR-TEACHER-04 | None |
*   **Exit points:** SCR-TEACHER-02, SCR-TEACHER-04

---

### **SCR-TEACHER-02 — Class Management Console**
*   **Role:** Teacher
*   **Purpose:** Action desk for marking attendance and managing assignments/grades for a section.
*   **Route reference:** `/teacher/class/{sectionId}_{subjectId}`
*   **Entry points:** 
    *   SCR-TEACHER-01 (Tap Subject Card)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Student Register List | Firestore | Direct Firestore Read | Shows name and status options |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Mark Attendance | Tap Button | Submits live class attendance register | `POST /api/v1/attendance/sessions` |
    | Edit Attendance | Tap Session | Opens 24h update portal | `PATCH /api/v1/attendance/sessions/{sessionId}` |
    | Create Assignment | Tap Add Assignment | Launches SCR-TEACHER-03 | None |
    | Enter Grades | Tap Grade Student | Launches SCR-TEACHER-05 | None |
*   **Exit points:** SCR-TEACHER-01, SCR-TEACHER-03, SCR-TEACHER-05

---

### **SCR-TEACHER-03 — Publish Assignment**
*   **Role:** Teacher
*   **Purpose:** Publishes a new assignment.
*   **Route reference:** `/teacher/assignments/new`
*   **Entry points:** 
    *   SCR-TEACHER-02 (Tap Add Assignment)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Assignment Detail Fields| Text Input | `POST /api/v1/assignments` | Title, description, due date |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Publish Assignment | Tap Publish | Saves assignment, notifies students | `POST /api/v1/assignments` |
*   **Exit points:** SCR-TEACHER-02

---

### **SCR-TEACHER-04 — Publish Announcement**
*   **Role:** Teacher
*   **Purpose:** Publishes class targeted announcements.
*   **Route reference:** `/teacher/announcements/new`
*   **Entry points:** 
    *   SCR-TEACHER-01 (Tap Post Announcement)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Target Section Selector| Firestore | Direct Firestore Read | Dropdown containing teacher's sections |
    | Announcement Body Box | Text input | `POST /api/v1/announcements` | Announcement text |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Publish Announcement | Tap Post | Saves announcement, notifies students | `POST /api/v1/announcements` |
*   **Exit points:** SCR-TEACHER-01

---

### **SCR-TEACHER-05 — Grade Student (Internal)**
*   **Role:** Teacher
*   **Purpose:** Enters student continuous evaluation internal marks.
*   **Route reference:** `/teacher/grade/{studentId}_{subjectId}`
*   **Entry points:** 
    *   SCR-TEACHER-02 (Tap Grade Student)
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Student Academic Info | Firestore | Direct Firestore Read | Student name, roll number, grades |
    | Internal Marks Inputs | Numeric input | `PATCH /api/v1/grades/{studentId}_{subjectId}/internal` | Fields for assignments / assessments |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Save Grades | Tap Save | Updates internal grades in database | `PATCH /api/v1/grades/{studentId}_{subjectId}/internal` |
*   **Exit points:** SCR-TEACHER-02

---

## 3. Web Administrator Screens

### **SCR-SUPERADMIN-01 — Super Admin Console**
*   **Role:** Super Administrator
*   **Purpose:** Platform management dashboard for importing users, running promotions, and viewing audit logs.
*   **Route reference:** `/admin/super-console`
*   **Entry points:** 
    *   Web Auth Portal
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | CSV User Import Dragbox | Local | `POST /api/v1/admin/users/import` | Drag-and-drop CSV box |
    | Program Promotion List | Firestore | `POST /api/v1/admin/promotions` | List of programs to promote |
    | System Audit Log List | Cloud Function | `GET /api/v1/admin/audit-logs` | Immutable audit trail grid |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Import CSV | Drag / Upload file | Bulk registers accounts | `POST /api/v1/admin/users/import` |
    | Run Rollover | Tap Roll Semester | Increments student semesters | `POST /api/v1/admin/promotions` |
    | View Log Diffs | Click Log Row | Displays JSON diffs modal | None |
*   **Exit points:** None

---

### **SCR-ACADADMIN-01 — Academic Admin Dashboard**
*   **Role:** Academic Administrator
*   **Purpose:** Enters external examination grades, resolves tickets, and posts system announcements.
*   **Route reference:** `/admin/academic`
*   **Entry points:** 
    *   Web Auth Portal
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Academic Tickets List | Firestore | Direct Firestore Read | Support tickets filtered to 'academic' |
    | Grade Sheet Records Grid | Firestore | `PATCH /api/v1/grades/{studentId}_{subjectId}/external` | Student grades editing grid |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Enter External Marks | Edit grid cell | Submits mid/end-sem scores | `PATCH /api/v1/grades/{studentId}_{subjectId}/external` |
    | Resolve Academic Ticket| Click Resolve | Closes open ticket | `PATCH /api/v1/tickets/{ticketId}/resolve` |
*   **Exit points:** None

---

### **SCR-ACCOUNTANT-01 — Accounts Admin Portal**
*   **Role:** Accountant
*   **Purpose:** Defines fee invoices, verifies payment receipts, and resolves billing tickets.
*   **Route reference:** `/admin/accounts`
*   **Entry points:** 
    *   Web Auth Portal
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Pending Verifications List| Firestore | Direct Firestore Read | Payments waiting for verification |
    | Billing Tickets List | Firestore | Direct Firestore Read | Support tickets filtered to 'accounts' |
    | Global Fee Creator Form | `POST /api/v1/accounts/fees` | Define global fee schedules | Input fields |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Verify Payment | Click Verify (Success) | Marks status success, generates PDF receipt | `PATCH /api/v1/accounts/payments/{paymentId}/verify` |
    | Setup Fees | Click Setup | Configures fee schemas | `POST /api/v1/accounts/fees` |
    | Resolve Accounts Ticket | Click Resolve | Closes payment ticket | `PATCH /api/v1/tickets/{ticketId}/resolve` |
*   **Exit points:** None

---

### **SCR-WARDEN-01 — Hostel Warden Portal**
*   **Role:** Hostel Warden
*   **Purpose:** Manages hostel bed allocations and room transfer tickets.
*   **Route reference:** `/admin/hostel`
*   **Entry points:** 
    *   Web Auth Portal
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Hostel Tickets List | Firestore | Direct Firestore Read | Support tickets filtered to 'hostel' |
    | Occupancy List | Firestore | Direct Firestore Read | Textual lists of room allocations |
    | Allocation Form | `POST /api/v1/warden/allocations`| Text selectors for bed assignments | Form dropdowns |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Allocate Bed | Click Assign | Allocates bed to student | `POST /api/v1/warden/allocations` |
    | Resolve Hostel Ticket | Click Resolve | Approves transfer and resolves ticket | `PATCH /api/v1/tickets/{ticketId}/resolve` |
*   **Exit points:** None

---

### **SCR-LIBRARIAN-01 — Librarian Portal**
*   **Role:** Librarian
*   **Purpose:** Catalogs books, registers checkouts/returns, and resolves library support tickets.
*   **Route reference:** `/admin/library`
*   **Entry points:** 
    *   Web Auth Portal
*   **Content inventory:**
    | Element | Data source | API endpoint | Notes |
    |---|---|---|---|
    | Library Tickets List | Firestore | Direct Firestore Read | Support tickets filtered to 'library' |
    | Book Checkout Log Grid | Firestore | Direct Firestore Read | Shows book checkout log status |
    | Book Catalog Form | `POST /api/v1/librarian/books` | Add book text form | Form fields |
*   **Available actions:**
    | Action | Trigger | Result | API call |
    |---|---|---|---|
    | Catalog Book | Click Add Book | Saves new book | `POST /api/v1/librarian/books` |
    | Issue Book | Click Issue | Logs checkout borrow | `POST /api/v1/librarian/borrows` |
    | Return Book | Click Return | Logs checkout return | `PATCH /api/v1/librarian/borrows/{logId}/return` |
    | Resolve Library Ticket | Click Resolve | Closes library ticket | `PATCH /api/v1/tickets/{ticketId}/resolve` |
*   **Exit points:** None

---

## 4. Screen Flow Diagrams

### Student Flow
```mermaid
flowchart TD
    Login[Auth Screen] -->|Success| SCR-STUDENT-01[Student Dashboard]
    SCR-STUDENT-01 --> SCR-STUDENT-02[Attendance Analysis]
    SCR-STUDENT-01 --> SCR-STUDENT-03[Fee Payments]
    SCR-STUDENT-01 --> SCR-STUDENT-04[Library Catalog]
    SCR-STUDENT-01 --> SCR-STUDENT-05[Digital E-ID Card]
    SCR-STUDENT-01 --> SCR-STUDENT-06[Submit Support Ticket]
    SCR-STUDENT-01 --> SCR-STUDENT-07[Campus Assistant]
```

### Teacher Flow
```mermaid
flowchart TD
    Login[Auth Screen] -->|Success| SCR-TEACHER-01[Teacher Dashboard]
    SCR-TEACHER-01 --> SCR-TEACHER-02[Class Console]
    SCR-TEACHER-01 --> SCR-TEACHER-04[Publish Announcement]
    SCR-TEACHER-02 --> SCR-TEACHER-03[Publish Assignment]
    SCR-TEACHER-02 --> SCR-TEACHER-05[Grade Student]
```

### Web Admin Flows
```mermaid
flowchart TD
    AdminLogin[Web Auth Portal] -->|Super Admin Role| SCR-SUPERADMIN-01[Super Admin Console]
    AdminLogin -->|Academic Admin Role| SCR-ACADADMIN-01[Academic Admin Dashboard]
    AdminLogin -->|Accountant Role| SCR-ACCOUNTANT-01[Accountant Portal]
    AdminLogin -->|Hostel Warden Role| SCR-WARDEN-01[Hostel Warden Portal]
    AdminLogin -->|Librarian Role| SCR-LIBRARIAN-01[Librarian Portal]
```

---

## 5. Modals and Confirmations

### Screens Requiring Confirmation Dialogs
1.  **SCR-TEACHER-02 (Class Console):** Triggers confirmation dialog when submitting class attendance registers (reminding teachers that attendance cannot be edited offline or modified after 24h).
2.  **SCR-SUPERADMIN-01 (Super Admin Console):** Triggers confirmation dialog when executing a Semester Promotion (warning the admin that promotions are irreversible and archive grade histories).
3.  **SCR-ACCOUNTANT-01 (Accountant Portal):** Triggers confirmation dialog when rejecting a student payment receipt (confirming the failure status updates and triggers student notification).
4.  **SCR-WARDEN-01 (Warden Portal):** Triggers confirmation dialog when resolving hostel room transfer requests (verifying bed availability).
5.  **SCR-LIBRARIAN-01 (Librarian Portal):** Triggers confirmation dialog when issuing a book to a user (verifying borrow limits).

### Modals vs. Full-Screen Pushes
*   **Modals (Overlay Dialogs):**
    *   *Receipt Uploader Form (SCR-STUDENT-03)*
    *   *Ticket Submission Form (SCR-STUDENT-06)*
    *   *Audit Log Detail Viewer (SCR-SUPERADMIN-01)*
    *   *Book Catalog Form (SCR-LIBRARIAN-01)*
*   **Full-Screen Pushes (Standard Route Changes):**
    *   *Student Dashboard ➔ Attendance Analysis (SCR-STUDENT-02)*
    *   *Student Dashboard ➔ Campus RAG Assistant (SCR-STUDENT-07)*
    *   *Teacher Dashboard ➔ Class Management Console (SCR-TEACHER-02)*
    *   *Class Console ➔ Grade Student (SCR-TEACHER-05)*
