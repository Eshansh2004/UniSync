# Security Requirements Document — UniFlow

## 1. Threat Model

### Adversary List
1.  **Academic Dishonesty Seekers (Students):** Want to alter academic results, manipulate attendance percentages to bypass thresholds, or steal upcoming examination schedules and question papers.
2.  **Financial Fraudsters (External Attackers / Dishonest Students):** Aim to forge fee receipts, manipulate payment verification records, or access billing systems to mark unpaid dues as paid.
3.  **Malicious Administrators (Insider Threat):** Administrators attempting to override grades, allocate rooms without authorization, or alter audit trails to cover unauthorized actions.
4.  **Data Harvesters / Cybercriminals (External Attackers):** Seek to extract Personal Identifiable Information (PII) of students and faculty, steal authentication credentials, or compromise system availability.

### High-Value Targets
1.  **Audit Logs (`auditLogs` collection):** Compromise here allows malicious users to hide unauthorized edits to grades, fees, or roles. (Impact: CRITICAL)
2.  **User Authentication Credentials & Sessions (Firebase Auth / JWT):** Hijacking these grants full access to system modules. (Impact: CRITICAL)
3.  **Examination Marks & Grade Registers (Firestore results collections):** Modification here breaks institutional grading integrity. (Impact: HIGH)
4.  **Fee Collection Logs & Verified Receipts:** Tampering allows financial theft and reconciliation discrepancies. (Impact: HIGH)
5.  **PII Databases (Student/Teacher profiles):** Exposure leads to legal liabilities and privacy violations. (Impact: HIGH)

### STRIDE Table by Component
| Component | Spoofing | Tampering | Repudiation | Information Disclosure | Denial of Service | Elevation of Privilege | Risk Rating |
|---|---|---|---|---|---|---|---|
| **Auth Service** | Yes | Yes | No | Yes | Yes | Yes | **CRITICAL** |
| **API / Cloud Functions** | Yes | Yes | Yes | Yes | Yes | Yes | **CRITICAL** |
| **Database (Firestore)** | No | Yes | Yes | Yes | Yes | Yes | **HIGH** |
| **Mobile Clients** | Yes | Yes | No | Yes | No | No | **MEDIUM** |
| **Admin Web Portal** | Yes | Yes | No | Yes | No | Yes | **HIGH** |

### Component Risk Justification
*   **Auth Service:** *CRITICAL* — Compromise yields systemic access to the entire platform.
*   **API / Cloud Functions:** *CRITICAL* — Serves as the gateway for sensitive transactions and operations like CSV imports and RAG queries.
*   **Database (Firestore):** *HIGH* — Direct database access risks bulk data leakage if rules are incorrectly implemented.
*   **Mobile Clients:** *MEDIUM* — Vulnerable to decompilation, credential harvesting, or token leakage on root/compromised devices.
*   **Admin Web Portal:** *HIGH* — Portal controls administrative rollovers, fee overrides, and user management.

---

## 2. Authentication and Session Management

### Mechanism and Token Lifecycle
*   **Requirement:** The system **MUST** use Firebase Authentication utilizing OAuth 2.0 / OpenID Connect JWT (JSON Web Token) architecture.
*   **Access Token (ID Token):** **MUST** have an expiry window of exactly 60 minutes. Clients **MUST** automatically refresh this token in the background using the SDK's built-in token listener.
*   **Refresh Token:** **MUST** remain valid unless revoked (e.g., when a password changes, a user is disabled, or a manual sign-out is triggered).
*   **Session Revocation:** Cloud Functions **MUST** force-revoke user refresh tokens instantly when a Super Administrator deactivates a user account or alters their role attributes.

### Expiry Windows and MFA requirements per role
| Role | Session Inactivity Timeout | MFA Requirement | Justification |
|---|---|---|---|
| **Student** | 30 Days (Remember Me) | **NOT APPLICABLE** | Low-privilege read access. |
| **Teacher** | 7 Days | **OPTIONAL** | Mid-privilege grading capability. |
| **Super Admin** | 15 Minutes | **REQUIRED** | System-wide administrative authorization. |
| **Academic Admin** | 30 Minutes | **REQUIRED** | Access to exam marks and section promotions. |
| **Accountant** | 30 Minutes | **REQUIRED** | Access to fee records and payment verifications. |
| **Hostel Warden** | 30 Minutes | **REQUIRED** | Access to room allocations and ward details. |
| **Librarian** | 30 Minutes | **REQUIRED** | Access to book catalog and borrow limits. |

### Device Binding Strategy
*   **Requirement:** For Student and Teacher roles, the application **SHOULD** capture unique Android hardware signatures (GCM registration ID or Hardware ID) during registration. The system **MAY** verify these signatures in Cloud Functions to restrict session usage to a single registered mobile device, preventing exam fraud or login-sharing.

---

## 3. Authorisation

### Server-Side Enforcement Requirement
*   **Requirement:** All database requests **MUST** be verified on the server side via Firestore Security Rules or Cloud Functions verification. Client-side authorization check results **MUST** be used strictly for UI/presentation purposes only, and never for access control.
*   **Firestore Rules:** Rules **MUST** validate that `request.auth.uid` is authenticated and matches the role-mapping of the targeted document resource. The rule **MUST** block any direct write or modification to collections containing logs or results if the user is not explicitly permitted in the Permission Matrix.

### Behaviour on Escalation Attempt
*   **Requirement:** If an endpoint receives a request attempting to access or edit resources beyond the user's role:
    1.  The API **MUST** instantly terminate the current user session and revoke their refresh token.
    2.  The API **MUST** write a security exception log to the `auditLogs` collection containing the user ID, source IP, attempted action, and timestamp.
    3.  The API **MUST** return a generic `403 Forbidden` response to the client, omitting stack traces or database structure descriptions.

---

## 4. Data Security

### Classification Table
| Data Type | Classification | Target Encryption |
|---|---|---|
| **Passwords / Credentials** | **RESTRICTED** | Hashed via bcrypt (handled natively by Firebase Auth) |
| **Grades and Academic Marks** | **CONFIDENTIAL** | Encrypted at Rest (Firestore standard) |
| **Fee Invoices & Payment Logs**| **CONFIDENTIAL** | Encrypted at Rest (Firestore standard) |
| **Student Personal Details (PII)**| **CONFIDENTIAL** | Encrypted at Rest (Firestore standard) |
| **Audit Logs** | **RESTRICTED** | Field-level Encryption (using AES-256) |
| **Attendance Registers** | **INTERNAL** | Encrypted at Rest (Firestore standard) |
| **Hostel Room Allocations** | **INTERNAL** | Encrypted at Rest (Firestore standard) |
| **Library Catalog** | **PUBLIC** | None |
| **Announcements** | **PUBLIC** | None |

### Encryption
*   **At Rest:** Firestore encrypts all tables/collections automatically at the physical disk level. For data classified as **RESTRICTED** (such as specific audit log values or raw transaction tokens), the application **MUST** implement field-level encryption using AES-256-GCM before writing to the database, storing the encryption key in Google Cloud Secret Manager.
*   **In Transit:** All API communication and database exchanges **MUST** be forced over TLS 1.3 (with fallback to TLS 1.2 minimum). The Android application **SHOULD** implement SSL Pinning (pinning the domain's certificate authority hash) to prevent Man-in-the-Middle (MitM) attacks.

### PII Retention & Deletion
*   **PII Fields:** Full Name, Email Address, Roll Number/ID, Phone Number, Date of Birth, and Fee Receipt Images.
*   **Retention Period:** PII **MUST** be retained for the active enrollment duration of the student + 5 years post-graduation (to facilitate academic records verification and transcript reference).
*   **Deletion Procedure:** Upon expiration of the retention window, the system **MUST** run a soft-deletion script replacing PII fields with anonymized identifiers (e.g. `User_49204`) while keeping the underlying academic marks intact for statistical archives.

---

## 5. Input Validation

### Validation Rules by Type
*   **Strings (Usernames, Titles):** **MUST** be sanitized to remove HTML tags, JavaScript payloads, and SQL syntax. String length **MUST** be limited to a maximum of 255 characters.
*   **Integers (Marks, Attendances):** **MUST** be parsed as safe numerical values. Marks **MUST** fall within a range of `[0, Max_Subject_Marks]`.
*   **Emails:** **MUST** match standard RFC 5322 regex checks.
*   **File Uploads (Receipts, CSVs):** **MUST** be limited to `[JPEG, PNG]` for receipts and `[CSV]` for bulk imports. Maximum file size **MUST** be capped at 5MB. Cloud Functions **MUST** validate file headers (magic bytes) to ensure file extensions are not forged.

### Attack Surface Map
*   **CSV User Import:** Vulnerable to CSV Injection (Formula Injection). The Node.js parser **MUST** strip any starting formula characters (`=`, `+`, `-`, `@`) from fields to prevent payload execution on admin spreadsheets.
*   **Receipt Image Upload:** Vulnerable to shell uploads. The system **MUST** rename files dynamically using UUIDs and store them in an isolated Firebase Storage bucket with execution permissions disabled.
*   **RAG Assistant Query Text:** Vulnerable to Prompt Injection. The custom RAG engine **MUST** pass incoming queries through strict preprocessing filters that strip instruction override phrases (e.g., "ignore previous instructions").

---

## 6. API Security

### Rate Limits
*   **Auth Endpoints (Login/Password Reset):** Capped at `5 requests per 15 minutes` per IP address.
*   **General Database Queries:** Capped at `60 requests per minute` per authenticated user.
*   **RAG Assistant Endpoint:** Capped at `5 requests per minute` per student to prevent model billing exhaustion.

### Brute Force Protection
*   **Lockout Policy:** Accounts **MUST** be locked out for exactly 15 minutes after 5 consecutive failed login attempts. Lockout status **MUST** be tracked via Firebase Auth configuration.

### Response Sanitisation
*   **Requirement:** The API **MUST** strip backend stack traces, private Firestore document keys, and internal identifiers from HTTP responses.
*   **Sanitization Rules by Role:**
    *   **Student Requests:** The API response **MUST NOT** include other students' grades, attendance records, or payment receipt references.
    *   **Librarian/Warden Requests:** The API response **MUST NOT** include student academic grades or attendance percentages.
    *   **Common Endpoints:** Internal user IDs (`uid`) **MUST** be replaced with transient session tokens or masked references where feasible.

---

## 7. Dependency Security

### Scan Cadence
*   **Requirement:** The build system **MUST** run vulnerability checks on code commits.
*   **Static Scanning:** Automated dependency checks (`npm audit` for Functions, OWASP Dependency Check for Android Gradle) **MUST** run weekly.

### CVE Response SLA
If a vulnerability is discovered, remediation timelines **MUST** strictly align with CVSS scoring:
*   **CRITICAL (9.0 - 10.0):** Patch **MUST** be deployed in production within `48 hours`.
*   **HIGH (7.0 - 8.9):** Patch **MUST** be deployed within `7 days`.
*   **MEDIUM (4.0 - 6.9):** Patch **SHOULD** be deployed within `30 days`.
*   **LOW (0.1 - 3.9):** Patch **MAY** be deployed during scheduled feature releases.

---

## 8. Logging and Incident Response

### Logging Scope
*   **Events that MUST be logged:**
    1.  Failed login attempts, password changes, and multi-factor registration events.
    2.  Grade modifications, score overrides, and final result publications.
    3.  Fee payment status changes (e.g., accountant marking receipt as "Success").
    4.  Hostel room reassignments and warden transfer approvals.
    5.  Privilege change actions (e.g. promoting a user to Accountant).
*   **Values that MUST NOT be logged:**
    1.  Plaintext credentials or temporary passwords.
    2.  JWT session tokens and API keys.
    3.  Student PII (such as mobile numbers or date of birth details).

### Alerting Thresholds
*   The system **MUST** trigger an administrator alert (email/SMS) if:
    *   An IP address triggers more than 3 failed validation attempts on the CSV bulk upload endpoint.
    *   More than 10 grade override events are initiated by a single admin account within 5 minutes.
    *   A write operation is attempted directly on the `auditLogs` collection (indicating database rule bypass attempt).

### Breach Notification
*   **Requirement:** In the event of a confirmed data breach exposing PII, the institution **MUST** notify affected users and regulatory bodies within `72 hours` of discovery, detailing the exposed categories and mitigation steps.
