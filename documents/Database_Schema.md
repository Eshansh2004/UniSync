# Database Schema Document — UniFlow

> [!NOTE]  
> In accordance with the system constraints defined in [Technical_Requirements.md](file:///c:/Web%20dev%20Projects/UniSync/documents/Technical_Requirements.md), the database technology utilized is **Cloud Firestore** (NoSQL Document Database). 
To satisfy schema modeling standards, collections are represented as **Tables**, document properties as **Columns**, document IDs/string references as **Foreign Keys**, and constraints are enforced via **Firestore Security Rules** and server-side **Cloud Functions Triggers**.

---

## 1. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    users ||--o| studentProfiles : "has one"
    users ||--o| teacherProfiles : "has one"
    departments ||--o{ programs : "hosts"
    programs ||--o{ sections : "contains"
    sections ||--o{ studentProfiles : "enrolls"
    subjects ||--o{ sections : "mapped to"
    
    studentProfiles ||--o{ attendanceRecords : "has"
    attendanceSessions ||--o{ attendanceRecords : "records"
    subjects ||--o{ attendanceSessions : "conducted for"
    
    subjects ||--o{ assignments : "has"
    assignments ||--o{ assignmentSubmissions : "receives"
    studentProfiles ||--o{ assignmentSubmissions : "submits"
    
    studentProfiles ||--o{ grades : "earns"
    subjects ||--o{ grades : "marks in"
    
    studentProfiles ||--o{ feePayments : "pays"
    
    hostels ||--o{ blocks : "contains"
    blocks ||--o{ rooms : "contains"
    rooms ||--o{ beds : "contains"
    beds ||--o| studentProfiles : "allocated to"
    
    books ||--o{ borrowLogs : "borrowed in"
    users ||--o{ borrowLogs : "logs checkouts"
    
    studentProfiles ||--o{ tickets : "raises"
    
    users ||--o{ auditLogs : "triggers"
```

---

## 2. Table (Collection) Definitions

### Table: `users`
*   **Purpose:** Stores baseline authentication credentials and global role custom claims.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `uid` | String | No | None | Primary Key | No | Firebase Auth unique identifier |
    | `email` | String | No | None | Unique, Email Pattern | No | Official institution email |
    | `role` | String | No | None | CHECK (role IN ['student', 'teacher', 'admin']) | No | Global access role claim |
    | `created_at` | Timestamp| No | serverTimestamp() | None | No | Timestamp of creation |
*   **Primary Key:** `uid`
*   **Unique Constraints:** `email` (Enforced at DB level by using email prefix as path or Firebase Auth constraints).
*   **Check Constraints:** `role` must belong to the permitted role whitelist. Enforced by Firestore Security Rules.
*   **Indexes:** Single-field index on `role` for admin searching.

---

### Table: `studentProfiles`
*   **Purpose:** Holds personal, academic, and enrollment records for students.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `studentId` | String | No | None | Primary Key, FK (users.uid) | No | Student system UID |
    | `fullName` | String | No | None | Max length 255 | No | Student's legal full name |
    | `rollNumber`| String | No | None | Unique | No | Institution enrollment ID |
    | `programId` | String | No | None | FK (programs.programId) | No | Enrolled degree program |
    | `semester` | Integer | No | 1 | CHECK (semester BETWEEN 1 AND 8) | No | Active academic term |
    | `sectionId` | String | No | None | FK (sections.sectionId) | No | Active classroom section |
    | `status` | String | No | 'active' | CHECK (status IN ['active', 'inactive']) | No | Active enrollment flag |
*   **Primary Key:** `studentId`
*   **Foreign Keys:**
    *   `studentId` ➔ `users.uid` (ON DELETE CASCADE, triggered via Firebase Auth deletion Cloud Function).
    *   `programId` ➔ `programs.programId` (ON DELETE RESTRICT).
    *   `sectionId` ➔ `sections.sectionId` (ON DELETE RESTRICT).
*   **Unique Constraints:** `rollNumber` must be unique. (Enforced by writing to a unique path `/uniqueRolls/{rollNumber}`).
*   **Check Constraints:** `semester` must be between 1 and 8. Enforced by Firestore Security Rules.
*   **Indexes:** Composite index on `sectionId` + `semester` for timetable generation queries.

---

### Table: `teacherProfiles`
*   **Purpose:** Holds academic and directory information for faculty.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `teacherId` | String | No | None | Primary Key, FK (users.uid) | No | Teacher system UID |
    | `fullName` | String | No | None | Max length 255 | No | Faculty member's name |
    | `department`| String | No | None | Max length 100 | No | Hosting department |
    | `officeHours`| String| Yes | None | None | No | consultation hours text |
    | `officeLocation`| String| Yes| None | None | No | Room/Building location |
*   **Primary Key:** `teacherId`
*   **Foreign Keys:**
    *   `teacherId` ➔ `users.uid` (ON DELETE CASCADE).
*   **Indexes:** Single-field index on `department`.

---

### Table: `attendanceSessions`
*   **Purpose:** Represents a single conducted classroom session for a subject and section.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `sessionId` | String | No | None | Primary Key | No | Session unique ID |
    | `subjectId` | String | No | None | FK (subjects.subjectId) | No | Mapped academic subject |
    | `sectionId` | String | No | None | FK (sections.sectionId) | No | Targeted student section |
    | `teacherId` | String | No | None | FK (users.uid) | No | Conducting faculty ID |
    | `sessionDate`| Date | No | None | None | No | Scheduled class session date |
    | `created_at`| Timestamp| No | serverTimestamp() | None | No | Record upload timestamp |
*   **Primary Key:** `sessionId`
*   **Foreign Keys:**
    *   `subjectId` ➔ `subjects.subjectId` (ON DELETE RESTRICT).
    *   `sectionId` ➔ `sections.sectionId` (ON DELETE RESTRICT).
    *   `teacherId` ➔ `users.uid` (ON DELETE RESTRICT).

---

### Table: `attendanceRecords`
*   **Purpose:** Records individual student present/absent logs for a classroom session.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `recordId` | String | No | None | Primary Key | No | Attendance record ID |
    | `sessionId` | String | No | None | FK (attendanceSessions.sessionId)| No | Reference to session |
    | `studentId` | String | No | None | FK (users.uid) | No | Student reference |
    | `status` | String | No | 'absent' | CHECK (status IN ['present', 'absent'])| No | Attendance state |
*   **Primary Key:** `recordId`
*   **Foreign Keys:**
    *   `sessionId` ➔ `attendanceSessions.sessionId` (ON DELETE CASCADE).
    *   `studentId` ➔ `users.uid` (ON DELETE CASCADE).
*   **Unique Constraints:** Composite uniqueness of `sessionId` + `studentId` (Enforced by document path structure: `/attendanceRecords/{sessionId_studentId}`).

---

### Table: `grades`
*   **Purpose:** Stores student academic assessment scores and computed averages.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `gradeId` | String | No | None | Primary Key | No | Unique grade identifier |
    | `studentId` | String | No | None | FK (users.uid) | No | Student reference |
    | `subjectId` | String | No | None | FK (subjects.subjectId) | No | Subject reference |
    | `assignmentMarks`| Integer| Yes | 0 | CHECK (assignmentMarks >= 0) | No | Internal assignment score |
    | `internalAssessment`| Integer| Yes| 0 | CHECK (internalAssessment >= 0)| No | Continuous evaluation marks|
    | `midSemesterExam`| Integer | Yes | 0 | CHECK (midSemesterExam >= 0) | No | Mid-semester exam score |
    | `endSemesterExam`| Integer | Yes | 0 | CHECK (endSemesterExam >= 0) | No | End-semester exam score |
    | `subjectGrade`| String | Yes | None | CHECK (subjectGrade IN ['S','A','B','C','D','E','F'])| No | Computed output grade |
*   **Primary Key:** `gradeId`
*   **Foreign Keys:**
    *   `studentId` ➔ `users.uid` (ON DELETE CASCADE).
    *   `subjectId` ➔ `subjects.subjectId` (ON DELETE RESTRICT).
*   **Unique Constraints:** Composite uniqueness of `studentId` + `subjectId` (Enforced by path: `/grades/{studentId_subjectId}`).

---

### Table: `feePayments`
*   **Purpose:** Logs payment attempts, references, and Accountant verifications.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `paymentId` | String | No | None | Primary Key | No | Unique payment ID |
    | `studentId` | String | No | None | FK (users.uid) | No | Student payer reference |
    | `amount` | Integer | No | None | CHECK (amount > 0) | No | Paid amount |
    | `transactionId`| String | No | None | Unique | No | Bank transaction reference |
    | `receiptImageUrl`| String | No | None | URL validation | No | Storage image bucket path |
    | `status` | String | No | 'pending' | CHECK (status IN ['pending','success','failed'])| No | Verification status |
    | `verified_by`| String | Yes | None | FK (users.uid) | No | Accountant user ID |
*   **Primary Key:** `paymentId`
*   **Foreign Keys:**
    *   `studentId` ➔ `users.uid` (ON DELETE RESTRICT).
    *   `verified_by` ➔ `users.uid` (ON DELETE RESTRICT).
*   **Unique Constraints:** `transactionId` must be unique. Enforced by write paths: `/uniqueTransactions/{transactionId}`.

---

### Table: `auditLogs`
*   **Purpose:** Read-only immutable event storage capturing admin operations.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `logId` | String | No | None | Primary Key | No | Unique log identifier |
    | `actorId` | String | No | None | FK (users.uid) | No | Executing Admin user ID |
    | `action` | String | No | None | None | No | Action type tag |
    | `timestamp` | Timestamp| No | serverTimestamp() | None | No | Logging timestamp |
    | `previousValue`| String | Yes | None | None | Yes | Serialized JSON pre-state |
    | `newValue` | String | Yes | None | None | Yes | Serialized JSON post-state |
*   **Primary Key:** `logId`
*   **Foreign Keys:**
    *   `actorId` ➔ `users.uid` (ON DELETE RESTRICT).
*   **Encryption Note:** `previousValue` and `newValue` columns are encrypted at the field level using AES-256-GCM before database write.

---

### Table: `tickets`
*   **Purpose:** Student support query catalog.
*   **Columns:**
    | Column | Type | Nullable | Default | Constraints | Encrypted | Description |
    |---|---|---|---|---|---|---|
    | `ticketId` | String | No | None | Primary Key | No | Unique ticket identifier |
    | `studentId` | String | No | None | FK (users.uid) | No | Student reference |
    | `category` | String | No | None | CHECK (category IN ['academic','accounts','hostel','library'])| No | Target admin domain |
    | `description`| String | No | None | Max length 1000 | No | Query description text |
    | `status` | String | No | 'open' | CHECK (status IN ['open','resolved']) | No | Ticket resolution status |
    | `resolved_by`| String | Yes | None | FK (users.uid) | No | Admin resolver UID |
*   **Primary Key:** `ticketId`
*   **Foreign Keys:**
    *   `studentId` ➔ `users.uid` (ON DELETE CASCADE).
    *   `resolved_by` ➔ `users.uid` (ON DELETE RESTRICT).

---

## 3. Soft Delete Policy

*   **Soft Delete (`deleted_at` timestamp):** Implemented on `studentProfiles`, `teacherProfiles`, and `users`.
    *   *Justification:* [Blueprint.md Section 19](file:///c:/Web%20dev%20Projects/UniSync/documents/Blueprint.md#L594-L601) requires permanent retention of student and teacher academic history, results, and fee receipts. Hard deletion is forbidden. When an account is deactivated, `status` shifts to `'inactive'` and the current timestamp writes to `deleted_at`. Direct query rules on client SDKs block deactivated accounts.
*   **Hard Delete:** Allowed on `assignments` and `tickets` (only if requested by administrators before evaluation/actions).

---

## 4. Audit Trail Requirements

*   **Target Tables:** `studentProfiles`, `grades`, `feePayments`, `tickets`, and `users`.
*   **Attributes Required:** `created_at` (Timestamp), `updated_at` (Timestamp), `created_by` (UID String), `updated_by` (UID String).
*   **Enforcement Layer:** Cloud Functions server triggers. Because client-side SDKs are exposed to modification, writing audit fields in client code is untrusted. Firestore database triggers monitor writes to target collections, compute audit metadata, and write modifications natively via Admin SDK.

---

## 5. Data Integrity Rules

*   **Bed Double Allocation Prevention:** The system enforces single occupancy at the database level. Bed allocation records utilize the `bedId` as the unique document identifier in the `/beds` collection (i.e. `/beds/{bedId}`). A write operation fails if the document already contains an active `studentId` value.
*   **Daily Attendance Lock:** Once attendance sessions are submitted, they are locked to changes exactly 24 hours after the session write timestamp. Security rules compare current time against creation time:
    ```javascript
    allow update: if request.time < resource.data.created_at + duration.value(24, 'h');
    ```
*   **Bulk CSV Formula Strip:** Node.js Cloud Functions validate CSV string columns, removing formula characters (`=`, `+`, `-`, `@`) before database insert.

---

## 6. Sensitive Data Map

| Table (Collection) | Column (Field) | Classification | Encryption Requirement |
|---|---|---|---|
| `users` | `email` | **CONFIDENTIAL** | Standard TLS Transit + Disk Encryption at Rest |
| `studentProfiles` | `fullName` | **CONFIDENTIAL** | Standard TLS Transit + Disk Encryption at Rest |
| `studentProfiles` | `rollNumber` | **CONFIDENTIAL** | Standard TLS Transit + Disk Encryption at Rest |
| `grades` | `midSemesterExam` | **CONFIDENTIAL** | Standard TLS Transit + Disk Encryption at Rest |
| `grades` | `endSemesterExam` | **CONFIDENTIAL** | Standard TLS Transit + Disk Encryption at Rest |
| `feePayments` | `receiptImageUrl`| **CONFIDENTIAL** | HTTPS Transit + Private Storage Bucket Policies |
| `auditLogs` | `previousValue` | **RESTRICTED** | Field-level AES-256-GCM encryption |
| `auditLogs` | `newValue` | **RESTRICTED** | Field-level AES-256-GCM encryption |

---

## 7. Migration Strategy

### Firestore Naming Conventions & Executions
*   All migrations are written as server-side Node.js CLI scripts housed in `/functions/migrations/` named `YYYYMMDD_migration_description.ts`.

### Rollback Strategy
*   Because Firestore does not support structural rollbacks (DDL schemas), every migration script **MUST** include a reciprocal rollback function (`down()`). The rollback reads target documents from an exported backup JSON file generated prior to execution, and rewrites the legacy attributes.

---

## 8. Seed Data

The following configurations **MUST** exist in Firestore on the initial deployment:

### 1. Unique Administrative Setup
Bootstrap script creates the root administrator auth account:
*   `uid`: `sys-admin-root-01`
*   `email`: `admin@uniflow.edu`
*   `role`: `admin`

### 2. Base Collections Mappings
Initial collection documents populated on startup:
*   `/hostels/hostel-01`
*   `/departments/dept-cs`
*   `/programs/prog-btech`
*   `/subjects/subj-cs201` (Data Structures)
