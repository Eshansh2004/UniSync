# Permissions Matrix Document — UniFlow

## 1. Role Definitions

### Student
*   **Description:** Students enrolled in undergraduate or postgraduate university programs.
*   **Who Holds It:** Verified learners accessing the system via the Android mobile application.
*   **How Assigned:** Batch-created by Super Administrators via CSV imports; credentials sent via SMTP email.
*   **Can It Coexist with Other Roles:** **No**. A student account is strictly locked to this single role to prevent grading or financial escalations.

### Teacher
*   **Description:** Faculty members responsible for lecturing, attendance tracking, assignments, and internal grading.
*   **Who Holds It:** University professors and teaching assistants accessing the system via the Android mobile application.
*   **How Assigned:** Created by Super Administrators via CSV imports or administrative console.
*   **Can It Coexist with Other Roles:** **No**. A teacher account cannot coexist with student or administrative sub-roles.

### Super Administrator
*   **Description:** The root administrator responsible for system configuration, user provisioning, audit logging, and rollovers.
*   **Who Holds It:** Senior IT staff or registrar officers accessing the platform via the Web Portal.
*   **How Assigned:** Manually provisioned directly in the Firebase Console or initialized via server startup scripts.
*   **Can It Coexist with Other Roles:** **No**. Super Admins have system-wide setup permissions and are segregated from daily operational administrative tasks.

### Academic Administrator
*   **Description:** Academic office staff and examination cell administrators who manage timetables, schedules, and external marks.
*   **Who Holds It:** Registrar department clerks accessing the platform via the Web Portal.
*   **How Assigned:** Created and role-assigned by the Super Administrator.
*   **Can It Coexist with Other Roles:** **No**. Blocked from financial (Accountant) and library duties.

### Accounts Administrator (Accountant)
*   **Description:** Accounts department staff responsible for fees structure definition and payment verification.
*   **Who Holds It:** Financial auditors and bursar staff accessing the platform via the Web Portal.
*   **How Assigned:** Created and role-assigned by the Super Administrator.
*   **Can It Coexist with Other Roles:** **No**. Segregated from grading, attendance marking, or library cataloging.

### Hostel Warden
*   **Description:** Hostel staff responsible for managing student room allocations, bed counts, and transfer requests.
*   **Who Holds It:** Hostel administrative clerks and wardens accessing the platform via the Web Portal.
*   **How Assigned:** Created and role-assigned by the Super Administrator.
*   **Can It Coexist with Other Roles:** **No**. Segregated from grading, financial operations, or library services.

### Librarian
*   **Description:** Library staff responsible for cataloging books and tracking student/teacher book borrow logs.
*   **Who Holds It:** University library clerks accessing the platform via the Web Portal.
*   **How Assigned:** Created and role-assigned by the Super Administrator.
*   **Can It Coexist with Other Roles:** **No**. Segregated from grading, financial operations, or hostel allocations.

---

## 2. Permission Matrix

| Resource · Action | Student | Teacher | Super Admin | Academic Admin | Accountant | Hostel Warden | Librarian |
|---|---|---|---|---|---|---|---|
| **View Audit Logs** | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied |
| **Modify/Delete Audit Logs**| ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied |
| **Create/Deactivate Users** | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied |
| **Mark Attendance** | ❌ Denied | ✅ Allowed | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **Edit Attendance (24h)** | ❌ Denied | ⚠️ Conditional | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **View Attendance** | ⚠️ Conditional | ⚠️ Conditional | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **Create Assignments** | ❌ Denied | ✅ Allowed | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **Submit Assignments** | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied |
| **Grade Assignments** | ❌ Denied | ✅ Allowed | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **Enter/Publish Internal Marks**| ❌ Denied | ✅ Allowed | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **Enter/Publish External Marks**| ❌ Denied | ❌ Denied | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **View Grades & Results** | ⚠️ Conditional | ⚠️ Conditional | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **Create Fee Structures** | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied |
| **Verify Fee Payments** | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied |
| **View Fee Records** | ⚠️ Conditional | ❌ Denied | ✅ Allowed | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied |
| **Manage Hostel Allocations** | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied |
| **View Hostel Records** | ⚠️ Conditional | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied |
| **Manage Library Catalog** | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied | ✅ Allowed |
| **Log Book Issue/Return** | ❌ Denied | ❌ Denied | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied | ✅ Allowed |
| **View Library Records** | ✅ Allowed | ✅ Allowed | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ✅ Allowed |
| **Submit Tickets** | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied |
| **Resolve Tickets** | ❌ Denied | ❌ Denied | ✅ Allowed | ⚠️ Conditional | ⚠️ Conditional | ⚠️ Conditional | ⚠️ Conditional |
| **Publish Announcements** | ❌ Denied | ⚠️ Conditional | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **Upload RAG Papers/FAQs** | ❌ Denied | ✅ Allowed | ✅ Allowed | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied |
| **Query Campus Assistant** | ✅ Allowed | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied | ❌ Denied |

---

## 3. Conditional Permission Definitions

### ⚠️ Edit Attendance (24h) — Teacher
*   **Plain Language Condition:** A teacher is only permitted to modify an attendance registry if the session timestamp is within exactly 24 hours of the edit submission time.
*   **Enforcement Layer:** Cloud Functions API verification (calculating difference in time) and Firestore Security Rules.

### ⚠️ View Attendance / Grades — Student
*   **Plain Language Condition:** Students can view attendance metrics and grades only if they are the owner of the record (document identifier matches the student’s `uid`).
*   **Enforcement Layer:** Firestore Security Rules: `allow read: if request.auth.uid == resource.data.studentId`.

### ⚠️ View Attendance / Grades — Teacher
*   **Plain Language Condition:** Teachers can only view attendance registers and internal assessment grades for subjects/sections assigned to their profile.
*   **Enforcement Layer:** Cloud Functions verification checks against the teacher's active assignment mappings.

### ⚠️ View Fee Records / Hostel Records — Student
*   **Plain Language Condition:** Students can only view fee invoices, payment receipts, and hostel allocations if the record owns their specific student identifier (`studentId`).
*   **Enforcement Layer:** Firestore Security Rules: `allow read: if request.auth.uid == resource.data.studentId`.

### ⚠️ Resolve Tickets — Admins (Academic, Accountant, Warden, Librarian)
*   **Plain Language Condition:** Administrators can only view, reply to, and resolve tickets categorized within their specific functional domain:
    *   Academic Admin resolves Academic Admin tickets.
    *   Accountant resolves Fee and Payment tickets.
    *   Hostel Warden resolves Room and Hostel tickets.
    *   Librarian resolves Book and Library tickets.
*   **Enforcement Layer:** Cloud Functions gateway routing and Firestore Security Rules validating the ticket's category tag against user custom claims.

### ⚠️ Publish Announcements — Teacher
*   **Plain Language Condition:** Teachers can only publish announcements targeted to sections or subjects assigned to their profile.
*   **Enforcement Layer:** Cloud Functions validation checks.

---

## 4. Ownership Rules

### Creator Ownership
*   **Timetable, Schedules, Calendars:** Owned by the Academic Administrator who published the document.
*   **Attendance & Assignments:** Owned by the Teacher who created the record.
*   **Fee Payments & Receipts:** Owned by the Student who initiated the transaction; payment approval transitions status ownership to the Accountant.
*   **Hostel Allocations:** Owned by the Hostel Warden who set the assignment mapping.
*   **Tickets:** Owned by the Student who submitted the ticket.

### Transfer Conditions
*   **Payment Verification:** When a student uploads a fee payment receipt, they own the document in a "Pending Verification" state. Upon verification, edit rights to the payment status transfer to the Accountant, who outputs a downloadable PDF receipt owned by the student.
*   **Hostel Allocation Transfer:** Wardens can transfer bed allocation ownership records between students. The transfer record is locked and archived in `auditLogs` immediately.

### Shared Ownership
*   **Shared Ownership Rules:** Shared write ownership is **NOT ALLOWED** on student files, grades, fee receipts, or room allocations to prevent privilege conflicts. Academic schedules and library catalogs have shared read access for students, teachers, and admins, but are writable only by specific admins.

---

## 5. Role Assignment and Escalation

### Provisioning & Revocation
*   **Super Administrator:** Can assign and revoke any operational role (Academic Admin, Accountant, Warden, Librarian, Teacher, Student) using the user management tools in the portal. Assigning a role writes the custom role metadata to the user's document in Firestore.
*   **Revocation:** Super Admins can deactivate accounts, which instantly triggers token revocation via Firebase Auth SDK in Cloud Functions.

### Break-Glass Mechanism
*   **Is There a Break-Glass Mechanism:** **No**. Standard emergency role escalation is not supported. All elevated activities must go through a Super Administrator account.
*   **Auditing Admins:** Any administrative action (role promotion, grade override, fee verification status shift) is write-locked to the `auditLogs` collection immediately, capturing the actor's `uid`, IP, timestamp, old value, and new value.

---

## 6. Enforcement Layer Map

For highly sensitive operations, the application enforces access control across multiple layers:

### 1. Grade Overrides & Modifications
*   **Presentation Layer (Client):** UI blocks input fields for students and administrators who are not Academic Admins.
*   **Service Layer (Cloud Functions):** Verifies the JWT custom claims of the calling user. Resolves if the user has an `Academic Admin` role tag.
*   **Database Layer (Firestore Rules):** Blocks direct Firestore write access for teachers/students to the `academicHistory` collection.
```javascript
// Firestore Rule enforcement
match /academicHistory/{historyId} {
  allow read: if isOwner(resource.data.studentId) || isAcademicAdmin() || isSuperAdmin();
  allow write: if isAcademicAdmin() || isSuperAdmin();
}
```

### 2. Fee Receipts & Verification Modifications
*   **Presentation Layer (Client):** Android app restricts fee status fields to read-only; admin portal restricts fee verification buttons to Accountants.
*   **Service Layer (Cloud Functions):** Cloud Functions check the custom claims token for the `Accountant` role before updating payment collection status.
*   **Database Layer (Firestore Rules):** Blocks write permission to `feeRecords` unless the writer has an `Accountant` or `Super Admin` role claim.
```javascript
match /feeRecords/{feeId} {
  allow read: if isOwner(resource.data.studentId) || isAccountant() || isSuperAdmin();
  allow write: if isAccountant() || isSuperAdmin();
}
```

### 3. Audit Log Modification Prevention
*   **Database Layer (Firestore Rules):** Direct write access is blocked completely on the client SDK for the `auditLogs` collection. Update and delete functions are explicitly disabled (`false`), forcing log creation through server-side triggers only.
```javascript
match /auditLogs/{logId} {
  allow read: if isSuperAdmin();
  allow create: if true; // Writable only via trusted Cloud Functions Server SDK
  allow update, delete: if false; // STRICT IMMUTABILITY
}
```
