# Technical Requirements Document — UniFlow

## 1. Platform and Runtime

### Target Platforms
*   **Student Platform (Android):** Minimum SDK: API 26 (Android 8.0 Oreo); Target SDK: API 34 (Android 14).
*   **Teacher Platform (Android):** Minimum SDK: API 26 (Android 8.0 Oreo); Target SDK: API 34 (Android 14).
*   **Administrator Platform (Web Portal):** Modern HTML5/CSS3 browsers (Chrome 110+, Safari 15+, Firefox 110+).

### Runtime Environments
*   **Mobile Apps (Android):** Runs on the Android Runtime (ART) under Java Virtual Machine (JVM) 17.
*   **Backend (Cloud Functions):** Node.js 20 LTS runtime environment hosted on Firebase.
*   **Database:** Cloud Firestore (Native Mode).

---

## 2. Technology Stack

### Mobile Stack (Android Apps)
*   **Kotlin (v1.9.22):** JVM programming language for native Android apps. Tied to the compatibility requirements of the Jetpack Compose compiler.
*   **Jetpack Compose (v1.5.8):** Modern declarative UI framework. Speeds up development under the strict 8–10 week single-developer constraint.
*   **Android Jetpack Architecture (MVVM):** Uses Lifecycle ViewModels, StateFlow, and LiveData to separate logic from UI.
*   **Firestore Client SDK (v11.3.0):** Standard library for database writes and native local cache persistence.

### Web Stack (Admin Portal)
*   **React (v18.2.0):** Frontend library for single-page admin portal construction.
*   **Material UI (MUI) (v5.15.10):** Pre-styled UI component framework to complete admin panels quickly within the timeline.
*   **Firestore Web SDK (v11.3.0):** Direct database operations for authorized admin views.

### Backend & Cloud Stack
*   **Firebase Admin SDK (v12.0.0):** Programmatic backend library used in Cloud Functions for Auth user creation.
*   **Firebase Cloud Functions (Node.js 20):** Event-driven serverless functions for running isolated backend logic.
*   **Firebase Cloud Messaging (FCM) SDK (v11.3.0):** Dispatches push notifications to student and teacher devices.
*   **Firebase Storage SDK (v11.3.0):** Handles upload and storage of fee transaction receipt images.

### Custom-Made RAG Model & Utilities (Resolving Tech Gaps)
*   **Natural (v0.6.3):** Node.js natural language processing library running in Cloud Functions. Used for custom-built TF-IDF tokenization and Cosine Similarity calculation to match questions against the FAQ/Paper database without incurring external vector DB costs.
*   **Nodemailer (v6.9.9):** Node.js email agent running in Cloud Functions. Connects to custom SMTP servers to mail credentials.
*   **PDFKit (v0.14.0):** Node.js PDF generation library. Used to create pixel-perfect downloadable fee receipts and academic reports.
*   **Fast-CSV (v4.3.6):** Node.js utility for parsing uploaded student/teacher CSV templates and exporting reports.

---

## 3. Third-Party Integrations

### Services Table
| Service | Purpose | SDK / Library | Fallback Mechanism |
|---|---|---|---|
| **SMTP Mail Server** | Email temporary passwords to bulk-imported users | `nodemailer` | Write generated temporary credentials to an unassigned status field in the user's Firestore metadata document, allowing local admin lookup. |
| **University Payment Portal** | Process financial transactions | Default System Browser Intent | Render offline bank transfer details (IBAN/SWIFT) on the payment status screen. |

### Version Pinning Policy
*   All dependencies in Android `build.gradle` and Node.js `package.json` must be locked to exact versions (no `^`, `~`, or `+` wildcard operators allowed) to prevent breaking compilation changes during build.

---

## 4. Development Standards

### Language Specifications
*   **Mobile:** Kotlin 1.9.22, Java JDK 17
*   **Web/Backend:** TypeScript 5.3.3, JavaScript ES2022

### Code Style Rules
*   **Kotlin (Android):** Indent with 4 spaces. Limit line length to 120 characters. Place curly braces on the same line as the declaration.
*   **TypeScript/JavaScript:** ESLint with Prettier configuration. Indent with 2 spaces. Double quotes. Semicolons mandatory.

### Project Directory Structure
```
UniSync/
├── android/                   # Android Kotlin/Compose Project
│   ├── app/
│   │   ├── src/main/java/com/unisync/
│   │   │   ├── data/          # Retrofit, Firestore models
│   │   │   ├── ui/            # Jetpack Compose Screens
│   │   │   └── viewmodel/     # MVVM ViewModels
├── admin-portal/              # React Web Portal
│   ├── src/
│   │   ├── components/        # Reusable UI widgets
│   │   ├── pages/             # Admin, Accountant, Warden pages
│   │   └── services/          # Firebase direct connections
└── functions/                 # Node.js Cloud Functions
    ├── src/
    │   ├── rag/               # Custom Cosine-Similarity search
    │   └── index.ts           # Triggers for Auth and Emails
```

### Naming Conventions
*   **Files:** `kebab-case` for TSX/TS files (e.g. `user-profile.ts`); `snake_case` for Android layouts and resources.
*   **Classes:** `PascalCase` (e.g. `AuthRepository`).
*   **Functions:** `camelCase` starting with a verb (e.g. `fetchStudentInvoice()`).
*   **Variables:** `camelCase` (e.g. `isPaymentVerified`).
*   **Database Collections:** Pluralized `camelCase` (e.g. `auditLogs`, `studentProfiles`).

### Git and Pull Requests
*   **Branching Model:** Feature Branch Workflow. Branches branch from `main` and merge back via Pull Request.
*   **Branch Naming:** `feature/module-feature-name` (e.g. `feature/auth-bulk-import`) or `bugfix/issue-description`.
*   **Commit Message Format:** `[F-ID] Verb-first concise summary` (e.g. `[F-AUTH-01] Add CSV parser and user registration Cloud Function`).
*   **PR Requirements:** Minimum of 1 approved code review from the architect. Static analysis / build validation pipeline must pass.

---

## 5. Build and Deployment

### Day One Local Developer Setup
1.  Install Node.js v20 LTS, Java JDK 17, and Android Studio (Hedgehog or newer).
2.  Install the Firebase CLI: `npm install -g firebase-tools`.
3.  Clone the repository: `git clone https://github.com/unisync/uniflow.git`.
4.  Navigate to `functions/` and run `npm install`.
5.  Launch local emulators: `firebase emulators:start`.
6.  Open the `android/` directory in Android Studio, sync Gradle, and run the app on an API 34 emulator.

### Build Pipeline Stages
```
[Source Commit] ➔ [Lint Checks] ➔ [Unit Tests] ➔ [Dev Compile] ➔ [Production Deploy]
```
1.  **Lint Checks:** Validate code formatting (`npm run lint` / `./gradlew lint`).
2.  **Unit Tests:** Verify business logic functionality (`npm run test` / `./gradlew test`).
3.  **Dev Compile:** Compile release bundles to catch typescript or kotlin compiler warnings.
4.  **Production Deploy:** Deploys Cloud Functions and updates Firestore Security Rules.

### Environments
*   **Development:** Uses local Firebase Emulators. Configured with mock credentials.
*   **Production:** Active live project with environment secrets securely injected via Google Cloud Secret Manager.

### Release Versioning
*   Follow Semantic Versioning 2.0.0 (`MAJOR.MINOR.PATCH`).

---

## 6. Performance Requirements

*   **Login Latency:** JWT tokens and role verification checks must complete in `< 3.0 seconds`.
*   **Dashboard Loading:** Attendance summaries and timetables must render in `< 2.0 seconds` from Firestore.
*   **RAG Assistant Retrieval:** Custom TF-IDF cosine matching and query response must output text in `< 10.0 seconds`.

---

## 7. Dependency Policy

### Criteria for Adding a Dependency
1.  No existing native SDK method can accomplish the task.
2.  The library must be actively maintained (release within the last 6 months).
3.  The package footprint must not increase compilation size by more than 5%.

### Vulnerability Scan Cadence
*   Automated weekly dependency scans via `npm audit` on Cloud Functions, and OWASP Dependency-Check gradle plug-in on Android modules.

---

## 8. Hard Constraints

*   **No Raw Secret Exposure:** Under no circumstances should API keys, SMTP credentials, or service account details be hardcoded in client applications or pushed to Git. All secrets must run in Cloud Functions utilizing environment variables.
*   **No Offline Attendance Marking:** Offline caching is strictly forbidden for teacher attendance marking. All attendance must be uploaded live to prevent sync conflicts.
*   **No WebView-Based Payments:** Google Play Store Policy and native payment redirect requirements mandate that all external payment links must be launched in the default system browser to support app deep-linking (e.g. UPI apps). WebViews are prohibited for payment URLs.
*   **Immutable Logs:** Direct database deletion or modification of files inside the `auditLogs` collection is forbidden. Firestore rules must set `update` and `delete` operations to `false`.
