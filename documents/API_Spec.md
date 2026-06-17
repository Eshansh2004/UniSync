# REST API Specification — UniFlow

This document defines the REST API endpoints hosted on Firebase Cloud Functions. All requests must use HTTPS, accept JSON payloads, and return JSON responses.

---

## 1. Summary Table

| Method | Path | Description | Auth | Roles | Rate Limit |
|---|---|---|---|---|---|
| `POST` | `/api/v1/admin/users/import` | Bulk CSV import and Auth account creation | Required | Super Admin | 5 req / 15 min / IP |
| `POST` | `/api/v1/admin/promotions` | Trigger semester rollover and archive records | Required | Super Admin | 1 req / 5 min / user |
| `GET` | `/api/v1/admin/audit-logs` | Retrieve immutable audit override logs | Required | Super Admin | 10 req / min / user |
| `POST` | `/api/v1/attendance/sessions` | Create attendance register for a session | Required | Teacher, Admin | 60 req / min / user |
| `PATCH` | `/api/v1/attendance/sessions/{sessionId}` | Edit attendance register within 24h window | Required | Teacher, Admin | 30 req / min / user |
| `GET` | `/api/v1/students/{studentId}/attendance/analysis` | Fetch recovery calculator metrics | Required | Student, Admin | 60 req / min / user |
| `POST` | `/api/v1/assignments` | Create and publish student assignment | Required | Teacher, Admin | 30 req / min / user |
| `POST` | `/api/v1/assignments/{assignmentId}/submissions` | Submit completed assignment | Required | Student | 20 req / min / user |
| `PATCH` | `/api/v1/grades/{studentId}_{subjectId}/internal` | Enter assignment and assessment marks | Required | Teacher, Admin | 60 req / min / user |
| `PATCH` | `/api/v1/grades/{studentId}_{subjectId}/external` | Enter mid/end-semester marks and calculate final grades | Required | Academic Admin | 60 req / min / user |
| `POST` | `/api/v1/accounts/fees` | Define global fee structures | Required | Accountant, Super Admin | 10 req / min / user |
| `POST` | `/api/v1/students/{studentId}/payments` | Upload payment receipt reference | Required | Student | 10 req / min / user |
| `PATCH` | `/api/v1/accounts/payments/{paymentId}/verify` | Approve/verify payment receipt | Required | Accountant, Super Admin | 30 req / min / user |
| `POST` | `/api/v1/warden/allocations` | Assign or transfer hostel rooms | Required | Hostel Warden, Super Admin | 30 req / min / user |
| `POST` | `/api/v1/librarian/books` | Add book to catalog | Required | Librarian, Super Admin | 30 req / min / user |
| `POST` | `/api/v1/librarian/borrows` | Log book issue checkouts | Required | Librarian, Super Admin | 60 req / min / user |
| `PATCH` | `/api/v1/librarian/borrows/{logId}/return` | Log book return checkout | Required | Librarian, Super Admin | 60 req / min / user |
| `POST` | `/api/v1/tickets` | Submit support ticket | Required | Student | 10 req / min / user |
| `PATCH` | `/api/v1/tickets/{ticketId}/resolve` | Resolve support ticket | Required | Academic Admin, Accountant, Warden, Librarian, Super Admin | 30 req / min / user |
| `POST` | `/api/v1/announcements` | Publish targeted announcements | Required | Teacher, Academic Admin, Super Admin | 30 req / min / user |
| `POST` | `/api/v1/students/assistant/query` | Submit natural query to RAG assistant | Required | Student | 5 req / min / user |

---

## 2. Endpoint Specifications

### **POST /api/v1/admin/users/import**
*   **Description:** Uploads a CSV file of users (students, teachers, admins) to parse, register in Firebase Auth, and email credentials.
*   **Auth:** Required
*   **Roles:** Super Admin
*   **Rate Limit:** 5 requests / 15 minutes / IP
*   **Idempotent:** No
*   **Request:**
    *   *Body (JSON schema):*
        ```json
        {
          "type": "object",
          "properties": {
            "csvData": { "type": "string", "description": "Base64 encoded CSV file payload" }
          },
          "required": ["csvData"]
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        {
          "status": "success",
          "importedCount": 42
        }
        ```
    *   *Errors:*
        *   `400 Bad Request` | CSV format invalid, header mismatch, or formula injection characters detected.
        *   `401 Unauthorized` | Invalid JWT or missing custom claims.
*   **Side Effects:** Creates auth accounts, emails passwords, writes Firestore profile documents.
*   **DB Tables:** `users`, `studentProfiles`, `teacherProfiles`, `auditLogs`

---

### **POST /api/v1/admin/promotions**
*   **Description:** Triggers semester promotion rollover for a targeted program, incrementing semesters, reorganizing section letters, and archiving results.
*   **Auth:** Required
*   **Roles:** Super Admin
*   **Rate Limit:** 1 request / 5 minutes / user
*   **Idempotent:** No
*   **Request:**
    *   *Body (JSON schema):*
        ```json
        {
          "type": "object",
          "properties": {
            "programId": { "type": "string" }
          },
          "required": ["programId"]
        }
        ```
*   **Response:**
    *   *200 OK:*
        ```json
        {
          "status": "success",
          "promotedCount": 120
        }
        ```
    *   *Errors:*
        *   `404 Not Found` | Target program does not exist.
*   **Side Effects:** Increments `semester` fields, archives grades/attendance to `academicHistory`, writes audit log.
*   **DB Tables:** `studentProfiles`, `grades`, `attendanceRecords`, `auditLogs`

---

### **POST /api/v1/attendance/sessions**
*   **Description:** Creates a new attendance register session and records student present/absent logs.
*   **Auth:** Required
*   **Roles:** Teacher, Super Admin, Academic Admin
*   **Rate Limit:** 60 requests / minute / user
*   **Idempotent:** No
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "subjectId": "subj-cs201",
          "sectionId": "sec-cs-11",
          "sessionDate": "2026-06-16",
          "records": [
            { "studentId": "std-001", "status": "present" },
            { "studentId": "std-002", "status": "absent" }
          ]
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        {
          "status": "success",
          "sessionId": "sess-920412"
        }
        ```
*   **Side Effects:** Creates attendance registers.
*   **DB Tables:** `attendanceSessions`, `attendanceRecords`

---

### **PATCH /api/v1/attendance/sessions/{sessionId}**
*   **Description:** Modifies attendance records within the 24-hour edit window.
*   **Auth:** Required
*   **Roles:** Teacher, Super Admin, Academic Admin
*   **Rate Limit:** 30 requests / minute / user
*   **Idempotent:** Yes
*   **Request:**
    *   *Path params:* `sessionId` (String, Required)
    *   *Body (JSON):*
        ```json
        {
          "records": [
            { "studentId": "std-002", "status": "present" }
          ]
        }
        ```
*   **Response:**
    *   *200 OK:*
        ```json
        { "status": "success" }
        ```
    *   *Errors:*
        *   `403 Forbidden` | Edit window expired (>24h since creation timestamp).
*   **Side Effects:** Modifies existing attendance record documents in Firestore.
*   **DB Tables:** `attendanceSessions`, `attendanceRecords`

---

### **GET /api/v1/students/{studentId}/attendance/analysis**
*   **Description:** Returns the student overall attendance percentage, recovery calculation classes needed, and alerts status.
*   **Auth:** Required
*   **Roles:** Student (Own data only), Super Admin, Academic Admin
*   **Rate Limit:** 60 requests / minute / user
*   **Request:**
    *   *Path params:* `studentId` (String, Required)
    *   *Query params:* `threshold` (Integer, Default: 75, Optional)
*   **Response:**
    *   *200 OK:*
        ```json
        {
          "studentId": "std-001",
          "overallPercentage": 72.5,
          "threshold": 75,
          "consecutiveClassesNeeded": 4,
          "canMissBeforeBelow": 0
        }
        ```
*   **Side Effects:** None
*   **DB Tables:** `attendanceSessions`, `attendanceRecords`, `studentProfiles`

---

### **POST /api/v1/assignments**
*   **Description:** Publishes a new coursework assignment and dispatches notification alerts.
*   **Auth:** Required
*   **Roles:** Teacher, Super Admin, Academic Admin
*   **Rate Limit:** 30 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "subjectId": "subj-cs201",
          "title": "Assignment 1 - Hash Maps",
          "deadline": "2026-06-30T23:59:59Z"
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        { "status": "success", "assignmentId": "asm-1092" }
        ```
*   **Side Effects:** Writes assignment document, triggers FCM notification payload to enrolled students.
*   **DB Tables:** `assignments`

---

### **POST /api/v1/assignments/{assignmentId}/submissions**
*   **Description:** Student uploads and registers assignment submission metadata.
*   **Auth:** Required
*   **Roles:** Student
*   **Rate Limit:** 20 requests / minute / user
*   **Request:**
    *   *Path params:* `assignmentId` (String, Required)
    *   *Body (JSON):*
        ```json
        {
          "submissionUrl": "https://storage.uniflow.edu/submissions/std-001_asm-1092.pdf"
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        { "status": "success", "submissionId": "sub-49104" }
        ```
*   **Side Effects:** Creates submission document, updates status flag to "Submitted".
*   **DB Tables:** `assignmentSubmissions`

---

### **PATCH /api/v1/grades/{studentId}_{subjectId}/internal**
*   **Description:** Teacher enters or updates continuous evaluation internal marks.
*   **Auth:** Required
*   **Roles:** Teacher, Super Admin, Academic Admin
*   **Rate Limit:** 60 requests / minute / user
*   **Request:**
    *   *Path params:* Combined key of student and subject ID.
    *   *Body (JSON):*
        ```json
        {
          "assignmentMarks": 18,
          "internalAssessment": 22
        }
        ```
*   **Response:**
    *   *200 OK:*
        ```json
        { "status": "success" }
        ```
*   **Side Effects:** Updates internal marks fields in grades documents.
*   **DB Tables:** `grades`

---

### **PATCH /api/v1/grades/{studentId}_{subjectId}/external**
*   **Description:** Academic Admin enters exam marks, triggering final SGPA/CGPA calculations.
*   **Auth:** Required
*   **Roles:** Academic Admin
*   **Rate Limit:** 60 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "midSemesterExam": 32,
          "endSemesterExam": 44
        }
        ```
*   **Response:**
    *   *200 OK:*
        ```json
        {
          "status": "success",
          "subjectGrade": "A",
          "sgpa": 8.42
        }
        ```
*   **Side Effects:** Updates exam marks, computes subject grade and GPAs.
*   **DB Tables:** `grades`, `studentProfiles`, `auditLogs`

---

### **POST /api/v1/accounts/fees**
*   **Description:** Defines a standard global fee structure for a program and semester.
*   **Auth:** Required
*   **Roles:** Accountant, Super Admin
*   **Rate Limit:** 10 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "programId": "prog-btech",
          "semester": 3,
          "amount": 45000,
          "dueDate": "2026-07-15"
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        { "status": "success" }
        ```
*   **Side Effects:** Configures fee records globally.
*   **DB Tables:** `feePayments`

---

### **POST /api/v1/students/{studentId}/payments**
*   **Description:** Students upload transaction ID and payment receipt reference.
*   **Auth:** Required
*   **Roles:** Student (Own record only)
*   **Rate Limit:** 10 requests / minute / user
*   **Request:**
    *   *Path params:* `studentId` (String, Required)
    *   *Body (JSON):*
        ```json
        {
          "amount": 45000,
          "transactionId": "TXN92041249",
          "receiptImageUrl": "https://storage.googleapis.com/uniflow-receipts/txn9204.jpg"
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        { "status": "success", "paymentId": "pay-1024" }
        ```
*   **Side Effects:** Writes payment record with status "Pending Verification".
*   **DB Tables:** `feePayments`

---

### **PATCH /api/v1/accounts/payments/{paymentId}/verify**
*   **Description:** Accountant approves or rejects student transaction reference, generating receipts.
*   **Auth:** Required
*   **Roles:** Accountant, Super Admin
*   **Rate Limit:** 30 requests / minute / user
*   **Request:**
    *   *Path params:* `paymentId` (String, Required)
    *   *Body (JSON):*
        ```json
        {
          "status": "success"
        }
        ```
*   **Response:**
    *   *200 OK:*
        ```json
        {
          "status": "success",
          "receiptUrl": "https://storage.googleapis.com/uniflow-receipts/rec-1024.pdf"
        }
        ```
*   **Side Effects:** Modifies status flag, runs PDFKit trigger to generate receipt PDF, logs action.
*   **DB Tables:** `feePayments`, `auditLogs`

---

### **POST /api/v1/warden/allocations**
*   **Description:** Allocates or updates a hostel bed allocation.
*   **Auth:** Required
*   **Roles:** Hostel Warden, Super Admin
*   **Rate Limit:** 30 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "studentId": "std-001",
          "bedId": "bed-blockA-fl1-rm102-A"
        }
        ```
*   **Response:**
    *   *200 OK:*
        ```json
        { "status": "success" }
        ```
*   **Side Effects:** Updates bed allocation document, writes audit log trail.
*   **DB Tables:** `beds`, `studentProfiles`, `auditLogs`

---

### **POST /api/v1/librarian/books**
*   **Description:** Catalogs a new library book record.
*   **Auth:** Required
*   **Roles:** Librarian, Super Admin
*   **Rate Limit:** 30 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "title": "Introduction to Algorithms",
          "author": "Thomas H. Cormen",
          "subjectId": "subj-cs201"
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        { "status": "success", "bookId": "bk-30129" }
        ```
*   **Side Effects:** Writes book catalog entry.
*   **DB Tables:** `books`

---

### **POST /api/v1/librarian/borrows**
*   **Description:** Logs a book issue check-out.
*   **Auth:** Required
*   **Roles:** Librarian, Super Admin
*   **Rate Limit:** 60 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "borrowerId": "std-001",
          "bookId": "bk-30129"
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        { "status": "success", "logId": "log-4910" }
        ```
*   **Side Effects:** Updates book availability, writes borrow document.
*   **DB Tables:** `borrowLogs`, `books`

---

### **PATCH /api/v1/librarian/borrows/{logId}/return**
*   **Description:** Logs check-in return of a borrowed book.
*   **Auth:** Required
*   **Roles:** Librarian, Super Admin
*   **Rate Limit:** 60 requests / minute / user
*   **Request:**
    *   *Path params:* `logId` (String, Required)
*   **Response:**
    *   *200 OK:*
        ```json
        { "status": "success" }
        ```
*   **Side Effects:** Updates book availability to True, writes return timestamp.
*   **DB Tables:** `borrowLogs`, `books`

---

### **POST /api/v1/tickets**
*   **Description:** Student submits a support ticket (e.g. hostel room transfer, payment issue).
*   **Auth:** Required
*   **Roles:** Student
*   **Rate Limit:** 10 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "category": "hostel",
          "description": "Requesting room transfer to Block B due to room maintenance issues."
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        { "status": "success", "ticketId": "tkt-5920" }
        ```
*   **Side Effects:** Writes ticket document in Firestore.
*   **DB Tables:** `tickets`

---

### **PATCH /api/v1/tickets/{ticketId}/resolve**
*   **Description:** Administrator resolves and closes a support ticket.
*   **Auth:** Required
*   **Roles:** Academic Admin (Academic category), Accountant (Accounts), Warden (Hostel), Librarian (Library), Super Admin (All)
*   **Rate Limit:** 30 requests / minute / user
*   **Request:**
    *   *Path params:* `ticketId` (String, Required)
    *   *Body (JSON):*
        ```json
        {
          "status": "resolved"
        }
        ```
*   **Response:**
    *   *200 OK:*
        ```json
        { "status": "success" }
        ```
*   **Side Effects:** Updates ticket status to resolved, updates resolver user ID.
*   **DB Tables:** `tickets`

---

### **POST /api/v1/announcements**
*   **Description:** Publishes targeted announcement.
*   **Auth:** Required
*   **Roles:** Teacher, Academic Admin, Super Admin
*   **Rate Limit:** 30 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "title": "Holiday Announcement",
          "content": "University will remain closed on Friday.",
          "targetSectionId": "sec-cs-11"
        }
        ```
*   **Response:**
    *   *201 Created:*
        ```json
        { "status": "success", "announcementId": "ann-491" }
        ```
*   **Side Effects:** Writes announcement document, sends FCM notifications to targeted section students.
*   **DB Tables:** `announcements`

---

### **POST /api/v1/students/assistant/query**
*   **Description:** Queries the custom TF-IDF cosine-similarity RAG assistant.
*   **Auth:** Required
*   **Roles:** Student
*   **Rate Limit:** 5 requests / minute / user
*   **Request:**
    *   *Body (JSON):*
        ```json
        {
          "query": "When is the deadline for fee payments?"
        }
        ```
*   **Response:**
    *   *200 OK:*
        ```json
        {
          "response": "The fee deadline is July 15, 2026 as per official schedules. Out-of-context queries should be directed to help desks."
        }
        ```
*   **Side Effects:** None
*   **DB Tables:** None (reads memory/read-only FAQ maps in Cloud Functions)

---

### **GET /api/v1/admin/audit-logs**
*   **Description:** Retrieves read-only system audit logs.
*   **Auth:** Required
*   **Roles:** Super Admin
*   **Rate Limit:** 10 requests / minute / user
*   **Request:**
    *   *Query params:* `limit` (Integer, Default: 50, Optional), `startAfter` (String, Optional)
*   **Response:**
    *   *200 OK:*
        ```json
        {
          "status": "success",
          "logs": [
            {
              "logId": "log-102",
              "actorId": "sys-admin-root-01",
              "action": "grade_override",
              "timestamp": "2026-06-16T12:00:00Z",
              "previousValue": "{\"grade\":\"B\"}",
              "newValue": "{\"grade\":\"A\"}"
            }
          ]
        }
        ```
*   **Side Effects:** None
*   **DB Tables:** `auditLogs`

---

## 3. Global Elements

### Global Error Envelope Format
All error responses from the API utilize a standard JSON envelope format containing a status, code, and user-friendly error message:
```json
{
  "status": "error",
  "error": {
    "code": "ERROR_CODE_STRING",
    "message": "Human-readable description of what went wrong."
  }
}
```

### Authentication Flow
1.  **Obtain Token:** Mobile app or portal logs in via Firebase Auth client SDK. Auth returns JWT ID Token and Refresh Token.
2.  **Use Token:** Place the ID Token inside the `Authorization` header on every REST call:
    ```http
    Authorization: Bearer <JWT_ID_TOKEN>
    ```
3.  **Refresh Token:** If the API returns `401 Unauthorized` with error code `TOKEN_EXPIRED`, the client SDK calls the refresh endpoint:
    ```
    POST https://securetoken.googleapis.com/v1/token?key=<FIREBASE_API_KEY>
    Body: grant_type=refresh_token&refresh_token=<REFRESH_TOKEN>
    ```
4.  **Revoke Token:** When a Super Admin disables a user, Cloud Functions trigger:
    ```typescript
    admin.auth().revokeRefreshTokens(uid);
    ```

### Pagination Contract
*   **Method:** Cursor-based pagination.
*   **Envelope parameters:** `limit` (max 100), `startAfter` (Document ID string representing cursor offset).
*   **Response Envelope:**
    ```json
    {
      "status": "success",
      "data": [],
      "pagination": {
        "limit": 50,
        "nextCursor": "doc-id-representing-next-page"
      }
    }
    ```

### API Versioning Strategy
*   Versioning is enforced strictly via the URL path prefix. Version path is locked to `/api/v1/` for current implementation. Breaking API modifications will increment the version prefix to `/api/v2/`.
