# System Architecture Document — UniFlow

## 1. Architecture Style

### Pattern Chosen
UniFlow implements a **Serverless Backend-as-a-Service (BaaS) and Client-Heavy MVVM** architecture pattern. 
*   **Backend:** Serverless, event-driven Node.js Cloud Functions coupled with Cloud Firestore.
*   **Web Portal:** Client-side React single-page application communicating directly with Firestore/Auth SDKs.
*   **Mobile Apps:** Native Android applications built with Jetpack Compose using the Model-View-ViewModel (MVVM) pattern.

### Justification
This pattern is selected to align with the constraints defined in [Blueprint.md](file:///c:/Web%20dev%20Projects/UniSync/documents/Blueprint.md):
1.  **Single Developer Constraint (Team Size: 1):** Managing a standard VM-based server (e.g. EC2/VPS) with custom database scaling, SSL configuration, and Docker setups is too time-consuming. Using Firebase BaaS allows the single developer to focus strictly on features and UI.
2.  **Short Timeline (8-10 Weeks):** Out-of-the-box authentication (Firebase Auth), database observers, and storage buckets eliminate weeks of infrastructure coding.
3.  **Low Hosting Budget (Under $50/month):** Firebase provides a generous free tier. The serverless Cloud Functions only charge per execution (pay-as-you-go), keeping active hosting costs close to zero during early phases.

### Tradeoffs Accepted
*   **Vendor Lock-in:** The system is heavily coupled to Firebase SDKs. Migrating to another database (like Postgres) or server stack (like Express/Spring) would require rewriting client-side data synchronization and security structures.
*   **Cold Start Latency:** Cloud Functions experience latency spikes (up to 3 seconds) during cold starts, impacting the initial login NFR target (< 3 seconds) if functions are idle.
*   **Lack of Advanced Querying:** Firestore does not support complex join operations or full-text query aggregates natively, requiring denormalization of academic documents.

---

## 2. System Context Diagram (C4 Context Level)

```mermaid
graph TD
    Student["Student (Android App)"] -->|Queries & Updates| UniFlow["UniFlow Platform (Firebase)"]
    Teacher["Teacher (Android App)"] -->|Queries & Updates| UniFlow
    Admin["Administrators (React Portal)"] -->|Manages Platform| UniFlow
    UniFlow -->|Dispatches Onboarding Emails| SMTP["SMTP Relay (Brevo/Mailgun)"]
    UniFlow -->|Launches Browser Portal| PayPortal["External Payment Portal"]
```

---

## 3. Component Architecture (C4 Container Level)

```mermaid
graph TD
    subgraph Client Applications
        StudentApp["Student Android App\n(Kotlin/Compose/MVVM)"]
        TeacherApp["Teacher Android App\n(Kotlin/Compose/MVVM)"]
        AdminPortal["Admin Web Portal\n(React/MUI)"]
    end

    subgraph Firebase Cloud BaaS
        Auth["Firebase Authentication\n(JWT Provider)"]
        Firestore["Cloud Firestore\n(NoSQL Database)"]
        Storage["Firebase Storage\n(File Storage)"]
        CloudFuncs["Cloud Functions\n(Node.js 20 Backend APIs)"]
        FCM["Firebase Cloud Messaging\n(Push Notifications)"]
    end

    subgraph External Systems
        SMTPServer["SMTP Server\n(External Relay)"]
        SystemBrowser["System Web Browser\n(Redirect Host)"]
    end

    StudentApp -->|Direct Auth| Auth
    TeacherApp -->|Direct Auth| Auth
    AdminPortal -->|Direct Auth| Auth

    StudentApp -->|Cache & Direct Read/Write| Firestore
    TeacherApp -->|Direct Read/Write| Firestore
    AdminPortal -->|Direct Read/Write| Firestore

    StudentApp -->|Uploads Receipts| Storage
    AdminPortal -->|Reads Receipts| Storage

    StudentApp -->|HTTPS Calls / custom RAG| CloudFuncs
    TeacherApp -->|HTTPS Calls| CloudFuncs
    AdminPortal -->|Triggers Bulk Actions| CloudFuncs

    CloudFuncs -->|Sends Email| SMTPServer
    CloudFuncs -->|Fires Notifications| FCM
    FCM -->|Push Alerts| StudentApp
    FCM -->|Push Alerts| TeacherApp

    StudentApp -->|Launch Payment Link| SystemBrowser
```

### Container Specifications

#### 1. Student / Teacher Android Applications
*   **Technology:** Kotlin, Jetpack Compose, MVVM Architecture.
*   **Responsibility:** Renders the mobile user interface, executes local calculations (attendance calculator), and implements offline persistence using Firestore caching.
*   **Inputs/Outputs:** Reads Firestore database streams; outputs attendance entries, assignment submissions, support tickets, and receipt uploads.
*   **Failure Behavior:** If the mobile client goes down, only that user is affected. The local database cache remains persistent, allowing read-only access to cached timetables and announcements.

#### 2. Administrator Web Portal
*   **Technology:** React, Material UI, TypeScript.
*   **Responsibility:** Provides the UI for administrators to perform user creation, payment verifications, book cataloging, and room allocations.
*   **Inputs/Outputs:** Inputs user CSV files; outputs admin overrides, user credentials, structures, and CSV/PDF report requests.
*   **Failure Behavior:** If the web portal host goes down, admins cannot manage the system. The mobile apps and background Cloud Functions continue to operate normally.

#### 3. Firebase Cloud Functions
*   **Technology:** Node.js 20 serverless runtime, TypeScript, `Natural`, `PDFKit`, `Fast-CSV`.
*   **Responsibility:** Executes bulk user creation, performs custom TF-IDF cosine-similarity calculations for RAG queries, generates PDF receipts, and logs administrative audit events.
*   **Inputs/Outputs:** Inputs JSON HTTP request bodies and file payloads; outputs computed JWT claims, generated PDF streams, and SMTP emails.
*   **Failure Behavior:** If Cloud Functions go down, RAG queries, onboarding emails, PDF receipt generations, and CSV user imports will fail. Standard data writes (marking attendance, database reads) remain operational via client-to-Firestore direct SDK routes.

#### 4. Cloud Firestore
*   **Technology:** Firestore (NoSQL Document Database).
*   **Responsibility:** Stores all application records (profiles, timetables, grades, receipts, tickets, audit logs) and enforces permission matrix controls via security rules.
*   **Inputs/Outputs:** Reads/writes document updates from client SDKs and Cloud Functions.
*   **Failure Behavior:** If Firestore goes down, the entire system is paralyzed. Clients cannot read or write data, and offline mobile applications will show only local cached data.

---

## 4. Data Flow

### Use Case: Bulk User Onboarding (F-AUTH-01)
*   **Happy Path:** 
    1. Admin Web Portal uploads user list CSV ➔ Cloud Functions (`Fast-CSV` parser).
    2. Cloud Functions validates structure and loops user records ➔ Firebase Auth Admin SDK (registers auth accounts).
    3. Firestore write operation ➔ Creates user document in `studentProfiles`/`teacherProfiles` with role claims.
    4. Cloud Functions calls Nodemailer ➔ SMTP Relay sends temporary password.
    5. Admin Portal receives `200 OK` success message.
*   **Failure Path:** 
    *   *Invalid CSV format:* Cloud Functions rejects request with `400 Bad Request` and stops execution.
    *   *SMTP Relay Unavailable:* Cloud Functions successfully registers accounts in Firebase Auth, but write to email fails. The script catches the error and writes the password to an `unassignedPassTemp` field in the user's Firestore document so the administrator can look it up manually.

### Use Case: Mark Attendance (F-ATT-01)
*   **Happy Path:**
    1. Teacher App displays class register ➔ Teacher marks present/absent and clicks submit.
    2. Android client checks connectivity status ➔ Connected.
    3. Direct write via Firestore SDK ➔ Writes session document to `attendanceRegisters` collection.
    4. Firestore Security Rules validate teacher's custom claim ➔ Write approved.
    5. Student App dashboard updates immediately via Firestore data snapshot listeners.
*   **Failure Path:**
    *   *No Internet Connection:* The Android app detects offline state, blocks submission, and alerts the teacher that attendance must be uploaded live. No cache is written.

### Use Case: Fee Payment Verification (F-FEE-02)
*   **Happy Path:**
    1. Student App fee dashboard ➔ Clicks pay ➔ Launches external static URL in System Browser.
    2. Student pays, takes screenshot, and inputs transaction ID in-app ➔ Uploads image to Firebase Storage.
    3. Firestore document written in `feePayments` collection with status set to `Pending Verification`.
    4. Accountant Web Portal views list and clicks "Verify".
    5. Accountant Web Portal writes status `Success` to Firestore document.
    6. Firestore database trigger runs Cloud Function (`PDFKit`) ➔ Generates digital PDF receipt in Storage and alerts student.
*   **Failure Path:**
    *   *Storage Upload Fail:* If the receipt image upload fails, the database write is blocked. The student is notified in-app to retry the upload.
    *   *Verification Discrepancy:* Accountant sets status to `Failed`. The system sends an FCM alert to the student; no PDF receipt is generated.

---

## 5. Infrastructure

### Hosting Topology
UniFlow operates on Google Cloud's serverless infrastructure:
*   **Web Portal hosting:** Firebase Hosting (CDN-edge nodes for fast static delivery).
*   **Database:** Multi-region Cloud Firestore.
*   **Storage:** Cloud Storage buckets configured with distinct security profiles for public assets (study materials) and private files (receipt images).

### Inter-Component Communication
*   **Client to Firebase Services:** HTTPS using WebSocket connections for real-time document listener synchronization (Firestore SDK).
*   **Client to Cloud Functions:** Synchronous HTTPS REST calls (POST payloads).
*   **Cloud Functions to Firestore/Storage:** High-speed intra-datastore RPC (Remote Procedure Calls) via Google’s internal backplane network.
*   **Cloud Functions to SMTP:** TCP connection on Port 465 utilizing SSL handshake.

### Caching Strategy
*   **Student Timetable & Announcements:** Cached locally on the Android device's storage using Firestore's native persistent cache. 
*   **Time-To-Live (TTL):** Offline documents remain active in the local cache indefinitely. When online, the Firestore SDK does a delta-query sync to pull down only modified documents.
*   **Dashboard Caching Invalidation:** Document Snapshot Listeners invalidate client UI states instantly when database updates are written.

---

## 6. Mobile Architecture

### Pattern Justification (MVVM)
The Android applications use the **Model-View-ViewModel (MVVM)** pattern:
*   **Model:** Firestore document wrappers and local persistence managers.
*   **ViewModel:** Exposes UI state variables via Kotlin `StateFlow`. Excludes business logic from Android view context.
*   **View:** Declared strictly in Jetpack Compose. Re-renders UI nodes reactively as the ViewModel's `StateFlow` updates.
*   *Justification:* Standardizes code architecture, isolates UI development from database logic, and natively supports compose reactive recomposition states.

### Offline Strategy
*   **Students:** Reads for Timetable, Attendance Summaries, and Announcements check the local cache first. The UI displays the last sync timestamp of the local cache. Writes (submitting support tickets) are queued locally by the Firestore SDK and synced automatically once internet connection is restored.
*   **Teachers:** Offline writes are blocked for attendance marking to prevent conflicts where multiple teachers might try to edit records from offline queues.

---

## 7. Failure Modes and Recovery

| Component | Failure Scenario | System Behavior | Recovery Mechanism |
|---|---|---|---|
| **Firebase Auth** | Authentication API is down or unreachable. | Users are unable to log in or refresh tokens. Already logged-in users can operate on cached data. | The client app catches auth exceptions, shows a connection alert, and retries authentication when connection stabilizes. |
| **Cloud Functions** | Node.js function execution fails or times out. | CSV imports fail; custom RAG assistant fails to reply; payment receipts are not generated. | Cloud Functions automatically retry failed document trigger executions. Dead-letter queues (DLQ) capture unresolvable transactions for administrator review. |
| **Firestore Database** | Cloud Firestore goes offline. | The system is disabled. Clients are blocked from read/write transactions. | System falls back to offline cache reading on student applications. Writes are queued locally until service is restored. |

### Data Consistency Guarantees
*   **Strong Consistency:** Required for Grade Updates, Role Assignments, and Fee Verifications. Enforced by writing all critical updates via Cloud Firestore Transactions or Cloud Functions server-side writes.
*   **Eventual Consistency:** Acceptable for announcements, library catalog indexing, and RAG Assistant knowledge base updates. Updated data propagates to client devices within seconds via Firestore data observers.

---

## 8. Architecture Decision Records

### ADR-1: Firebase Serverless Platform vs. Custom Server (Node.js/Express VM)
*   **Context:** Need to select a development framework that accommodates an 8-10 week timeline, single-developer team size, and an under-$50 hosting budget.
*   **Options Considered:** 
    *   *Option A:* Custom VM (Express/Node.js + PostgreSQL) on AWS.
    *   *Option B:* Firebase Serverless (Cloud Functions + Cloud Auth + Firestore).
*   **Decision:** **Option B (Firebase Serverless)**.
*   **Consequences:** Focuses development entirely on UI and business logic. Eliminates server management, database scaling configurations, and infrastructure setups. Restricts portability by coupling to the Google Cloud / Firebase ecosystem.

### ADR-2: Firestore Native Local Caching vs. Custom Room Database
*   **Context:** Student application requires offline caching of timetables and announcements to satisfy performance and reliability NFRs.
*   **Options Considered:**
    *   *Option A:* Writing a custom local SQLite cache using Android Room database and syncing via custom sync adapters.
    *   *Option B:* Enabling Firestore SDK's native local offline persistence caching.
*   **Decision:** **Option B (Firestore Native Caching)**.
*   **Consequences:** Offline read capabilities are enabled with a single configuration line (`firestoreSettings { isPersistenceEnabled = true }`). Eliminates writing complex custom synchronizers and conflict resolution logic. Limits control over exact query indexing policies in the local cache.

### ADR-3: Custom TF-IDF Cosine-Similarity vs. Paid External Vector Database
*   **Context:** The RAG Campus Assistant needs to query FAQs and past papers within a strict $50 monthly budget constraint.
*   **Options Considered:**
    *   *Option A:* Provisioning an external Vector Database (e.g. Pinecone/Qdrant) running custom embeddings.
    *   *Option B:* Implementing a custom Node.js TF-IDF cosine-similarity matcher inside Firebase Cloud Functions.
*   **Decision:** **Option B (Custom TF-IDF Cosine-Similarity)**.
*   **Consequences:** Keeps operating costs at $0 (using free tier Cloud Functions CPU cycles). Eliminates external API dependencies and subscription costs. Decreases query accuracy for highly semantic or natural language variations compared to dedicated vector embeddings.
