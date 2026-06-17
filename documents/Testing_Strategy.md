# Testing Strategy Specification — UniFlow

This document defines the comprehensive testing registry, integration paths, security audits, and User Acceptance Testing (UAT) scenarios for the UniFlow platforms.

---

## Part 1 — Unit Tests

### 1. CSV User Import Parser (`bulkImportUsers`)
*   **Module:** `functions/src/auth`
*   **Business Rule Enforced:** Validates administrative CSV columns, sanitizes inputs to block injection attacks, and creates Firebase Auth accounts.
*   **Test Cases:**
    *   *Happy Path:* Inputs base64 encoded valid CSV ➔ Returns parse status and array of 42 user objects.
    *   *Boundary (Empty/Null):* Inputs empty string payload ➔ Returns `INVALID_CSV_PAYLOAD` exception.
    *   *Invalid Input:* Inputs file containing formula injection characters (`=CMD`, `+EXEC`, `-SUB`) ➔ Returns `SANITIZATION_EXCEPTION` with stripped outputs.
    *   *Edge Case (Missing Roles):* CSV lacks mandatory `role` column values ➔ Throws validation exception.
*   **Mock Strategy:** Mock Firebase Admin SDK Auth methods (`admin.auth().createUser()`) to prevent network calls. Do not mock `Fast-CSV` library to verify parsing accuracy.
*   **Coverage Target:** 100% Line, 100% Branch.

### 2. Attendance Edit Validator (`validateAttendanceEditWindow`)
*   **Module:** `functions/src/attendance`
*   **Business Rule Enforced:** Restricts modifications of attendance registers to within 24 hours of submission.
*   **Test Cases:**
    *   *Happy Path:* Current time is 2 hours post-submission ➔ Returns `true` (Approved).
    *   *Boundary:* Current time is exactly 23 hours, 59 minutes post-submission ➔ Returns `true`.
    *   *Expired Window:* Current time is 24 hours, 1 minute post-submission ➔ Returns `false` (Rejected).
*   **Mock Strategy:** Mock system clock (`jest.useFakeTimers()`) to verify boundary times. Do not mock Firestore schema validation.
*   **Coverage Target:** 100% Line, 100% Branch.

### 3. Attendance Recovery Calculator (`calculateRecoveryClasses`)
*   **Module:** `android/app/src/main/java/com/unisync/ui`
*   **Business Rule Enforced:** Computes class counters required to maintain the targeted threshold.
*   **Test Cases:**
    *   *Happy Path:* Attended = 29, Conducted = 40, Target = 75% ➔ Outputs consecutive classes needed = 4.
    *   *Maximum Misses:* Attended = 35, Conducted = 40, Target = 75% ➔ Outputs max missable classes = 5.
    *   *Boundary (Null/Zero):* Conducted = 0, Attended = 0 ➔ Returns 0 classes needed.
*   **Mock Strategy:** No mocks. Pure mathematical function unit testing.
*   **Coverage Target:** 100% Line.

### 4. Custom RAG Cosine-Similarity Matcher (`calculateCosineSimilarity`)
*   **Module:** `functions/src/rag`
*   **Business Rule Enforced:** Performs cosine similarity matching on string matrices to retrieve matching FAQs.
*   **Test Cases:**
    *   *Happy Path:* Inputs exact matching query and document string vectors ➔ Outputs similarity coefficient index `1.0`.
    *   *Out of Context:* Inputs unrelated query (e.g. general chat) ➔ Outputs similarity score `0.1` (below threshold).
*   **Mock Strategy:** Mock Firestore document collection retrieval to query mock string matrices.
*   **Coverage Target:** 95% Line, 90% Branch.

---

## Part 2 — Integration Tests

### IT-AUTH-01 — CSV Bulk User Import
*   **Endpoint:** `POST /api/v1/admin/users/import`
*   **Scenario:** Super Admin batch-imports users.
*   **Preconditions:** Database initialized. Requesting token has role `'super-admin'`.
*   **Request:**
    *   *Headers:* `Authorization: Bearer <SUPER_ADMIN_JWT>`
    *   *Body:* `{ "csvData": "Base64StringPayload" }`
*   **Expected Response:** `201 Created` ➔ Body: `{ "status": "success", "importedCount": 42 }`. DB side effects: 42 new documents written to `users` and user profile collections.
*   **Cleanup:** Triggers database deletion script purging created users from Firestore.

### IT-ATT-01 — Mark Attendance Session
*   **Endpoint:** `POST /api/v1/attendance/sessions`
*   **Scenario:** Teacher submits class attendance registers.
*   **Preconditions:** Teacher role token active. Target section and subject mapped to teacher's profile.
*   **Request:**
    *   *Headers:* `Authorization: Bearer <TEACHER_JWT>`
    *   *Body:* `{ "subjectId": "subj-cs201", "sectionId": "sec-cs-11", "sessionDate": "2026-06-16", "records": [{"studentId": "std-001", "status": "present"}] }`
*   **Expected Response:** `201 Created` ➔ `{ "status": "success", "sessionId": "sess-test-999" }`.
*   **Cleanup:** Hard-delete created session document `/attendanceSessions/sess-test-999` and child records.

### IT-FEE-02 — Payment Verification Receipt Approval
*   **Endpoint:** `PATCH /api/v1/accounts/payments/{paymentId}/verify`
*   **Scenario:** Accountant approves a student receipt submission.
*   **Preconditions:** Payment ID exists with status `"pending"`. Accountant JWT active.
*   **Request:**
    *   *Path param:* `paymentId = pay-test-100`
    *   *Body:* `{ "status": "success" }`
*   **Expected Response:** `200 OK` ➔ `{ "status": "success", "receiptUrl": "http://mock-storage/receipt.pdf" }`. DB side effects: Payment status updated, PDFReceipt generated, audit log entry written.
*   **Cleanup:** Reset payment record status and delete generated receipt file.

### Integration Permissions Enforcement Matrix
For each restricted endpoint, verify rejection behavior for unauthorized roles:
*   *Test:* Teacher calling `POST /api/v1/admin/users/import` ➔ Returns `403 Forbidden`, revokes token, writes audit log.
*   *Test:* Student calling `PATCH /api/v1/grades/{studentId}_{subjectId}/internal` ➔ Returns `403 Forbidden`, revokes token, writes audit log.
*   *Test:* Accountant calling `POST /api/v1/attendance/sessions` ➔ Returns `403 Forbidden`, writes audit log.

---

## Part 3 — Security Tests

### ST-AUDIT-01 — Immutable Audit Trail Bypass
*   **Threat:** Hacker/malicious admin attempts to edit or delete existing `auditLogs` records to mask overrides.
*   **Attack Vector:** Direct client SDK write call to Firestore bypasses validation functions.
*   **Test Steps:**
    1.  Authenticate user as Super Admin.
    2.  Use direct Client Firestore SDK to call:
        ```javascript
        db.collection("auditLogs").doc("log-test-102").delete();
        ```
*   **Expected Secure Response:** Database returns write access denial. Request is blocked at the database level by Firestore Security Rules.
*   **Severity:** **CRITICAL**.

### ST-AUTH-01 — Privilege Escalation via Claims Manipulation
*   **Threat:** Attacker attempts to modify token payload fields (`role = 'super-admin'`).
*   **Attack Vector:** Client-side token tampering or modified JWT submission.
*   **Test Steps:**
    1.  Call API endpoint `/api/v1/admin/promotions` with a JWT containing forged custom claims signature.
*   **Expected Secure Response:** API rejects request with `401 Unauthorized` because the JWT signature check fails against Firebase Auth public keys.
*   **Severity:** **CRITICAL**.

### ST-GRADE-01 — Unauthorized Grade Modification
*   **Threat:** Student attempts to modify their academic grades directly.
*   **Attack Vector:** Direct write access to `/grades/{studentId_subjectId}` collection.
*   **Test Steps:**
    1.  Authenticate as student (`std-001`).
    2.  Send Firestore write request to `/grades/std-001_subj-cs201` setting `endSemesterExam = 100`.
*   **Expected Secure Response:** Firestore Security Rules reject write request since student permissions are read-only.
*   **Severity:** **HIGH**.

### Security Scan Checklists
*   **Mass Assignment Protection:** Ensure POST/PATCH handlers explicitly destruct required parameters, blocking extra parameters (e.g. sending `{ "role": "super-admin" }` in user profile update payload).
*   **Rate Limit Verification:** Call RAG query endpoint `/api/v1/students/assistant/query` 6 times within 60 seconds ➔ 6th call must return `429 Too Many Requests`.
*   **PII Masking Audit:** Verify that responses to non-authorized roles (e.g. Librarian calling search) do not return student email addresses or phone number attributes.

---

## Part 4 — UAT Scenarios

### UAT-STUDENT-01 — View Dashboard & Recovery Calculator
*   **User Goal:** Access attendance analysis to verify target thresholds.
*   **Preconditions:** Student is authenticated; student has conducted sessions on record.
*   **Steps:**
    1.  Open UniFlow app.
    2.  Observe the dashboard summary cards.
    3.  Tap the "Attendance" card.
    4.  Slide the target threshold slider to "80%".
*   **Expected Outcome:**
    1.  Dashboard renders attendance card displaying "72.5%".
    2.  Transition opens the Attendance Analysis screen.
    3.  The slider shifts, and numerical indicators display: "Classes needed consecutively: 6" and "Max classes you can miss: 0".
*   **Pass Criteria:** Exact mathematical outputs rendered on screen matching threshold equations. No text overlaps.
*   **AC Validated:** F-ATT-03 (AC-1, AC-2, AC-3).

### UAT-TEACHER-01 — Mark Classroom Attendance
*   **User Goal:** Mark attendance register live in the classroom.
*   **Preconditions:** Teacher is logged in; class section is active.
*   **Steps:**
    1.  Select "Data Structures - Section A" card on dashboard.
    2.  Toggle present switches for "Eshan" to Present, and "John Doe" to Absent.
    3.  Click "Submit Attendance".
*   **Expected Outcome:**
    1.  Class list renders options.
    2.  Toggles visually switch status.
    3.  A confirmation dialog overlay pops up, clicking confirm submits register, displaying "Attendance submitted successfully" toast.
*   **Pass Criteria:** Success toast displayed; register visible in student's profile.
*   **AC Validated:** F-ATT-01 (AC-1, AC-2, AC-3).

### UAT-SUPERADMIN-01 — Bulk User Import
*   **User Goal:** Batch register new semester student profiles.
*   **Preconditions:** CSV file formatted; admin web session active.
*   **Steps:**
    1.  Navigate to "User Management" tab in portal.
    2.  Drag and drop student list CSV file into upload box.
    3.  Click "Import Users".
*   **Expected Outcome:**
    1.  Portal renders loader bar.
    2.  "Import Success: 42 accounts registered" modal displays.
*   **Pass Criteria:** 42 users created in Firebase Auth and profile collection; onboarding emails dispatched.
*   **AC Validated:** F-AUTH-01 (AC-1, AC-2, AC-3, AC-4).

---

## Appendix — Test Infrastructure

### Test Frameworks
*   **Unit & Integration Testing:** Jest (for Node.js Cloud Functions) and Mockito + JUnit 5 (for Android Kotlin modules).
*   **Security Testing:** OWASP ZAP (automated vulnerability scanning of Cloud Function REST APIs).
*   **E2E / UAT Testing:** Playwright (for React portal UI validation) and Android Espresso (for mobile screen testing).

### CI/CD Pipeline Integration
*   **On Pull Request (PR):** Run code lint checkers and the complete unit testing suite.
*   **On Merge to Main:** Run complete API integration tests and vulnerability checks.
*   **On Release Candidate (RC):** Run full Espresso and Playwright E2E UI automation checks.

### Test Data Strategy
*   **Database Emulation:** Integration tests run on local Firebase Emulators. Local seeds configure base hostels, rooms, departments, and catalogs before suite execution.
*   **Mock Network Boundary:** Use MockWebServer (Android) and Nock (Node.js) to intercept and mock third-party SMTP and payment server calls.
