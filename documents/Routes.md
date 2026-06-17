# Routes Specification — UniFlow

This document defines the routing registry, navigation structures, authentication gates, deep-linking rules, and back-navigation behaviors for the UniFlow platforms.

---

## 1. Route Registry

### Mobile Platform (Android Apps)
| Route ID | Name/Path | Screen ID | Auth Required | Role Guard | Navigator Type |
|---|---|---|---|---|---|
| `RT-MOB-01` | `/login` | `SCR-LOGIN` | No | None | Stack (Root) |
| `RT-MOB-02` | `/student/dashboard` | `SCR-STUDENT-01` | Yes | Student | Bottom Tab |
| `RT-MOB-03` | `/student/attendance` | `SCR-STUDENT-02` | Yes | Student | Stack (Push) |
| `RT-MOB-04` | `/student/fees` | `SCR-STUDENT-03` | Yes | Student | Stack (Push) |
| `RT-MOB-05` | `/student/library` | `SCR-STUDENT-04` | Yes | Student | Stack (Push) |
| `RT-MOB-06` | `/student/id-card` | `SCR-STUDENT-05` | Yes | Student | Stack (Push) |
| `RT-MOB-07` | `/student/tickets/new` | `SCR-STUDENT-06` | Yes | Student | Stack (Push) |
| `RT-MOB-08` | `/student/assistant` | `SCR-STUDENT-07` | Yes | Student | Stack (Push) |
| `RT-MOB-09` | `/teacher/dashboard` | `SCR-TEACHER-01` | Yes | Teacher | Bottom Tab |
| `RT-MOB-10` | `/teacher/class/{sectionId}_{subjectId}`| `SCR-TEACHER-02` | Yes | Teacher | Stack (Push) |
| `RT-MOB-11` | `/teacher/assignments/new` | `SCR-TEACHER-03` | Yes | Teacher | Stack (Push) |
| `RT-MOB-12` | `/teacher/announcements/new`| `SCR-TEACHER-04` | Yes | Teacher | Stack (Push) |
| `RT-MOB-13` | `/teacher/grade/{studentId}_{subjectId}`| `SCR-TEACHER-05` | Yes | Teacher | Stack (Push) |

### Web Platform (Admin Web Portal)
| Route ID | Name/Path | Screen ID | Auth Required | Role Guard | Navigator Type |
|---|---|---|---|---|---|
| `RT-WEB-01` | `/login` | `SCR-LOGIN-WEB` | No | None | Web Router |
| `RT-WEB-02` | `/admin/super-console` | `SCR-SUPERADMIN-01` | Yes | Super Admin | Web Router |
| `RT-WEB-03` | `/admin/academic` | `SCR-ACADADMIN-01` | Yes | Academic Admin | Web Router |
| `RT-WEB-04` | `/admin/accounts` | `SCR-ACCOUNTANT-01` | Yes | Accountant | Web Router |
| `RT-WEB-05` | `/admin/hostel` | `SCR-WARDEN-01` | Yes | Hostel Warden | Web Router |
| `RT-WEB-06` | `/admin/library` | `SCR-LIBRARIAN-01` | Yes | Librarian | Web Router |

---

## 2. Navigator Tree (Mermaid)

```mermaid
graph TD
    RootNavigation[Root Navigation Controller]
    
    RootNavigation -->|Unauthenticated| AuthStack[Auth Stack Navigator]
    AuthStack --> MobileLogin[Mobile Login Screen: /login]
    AuthStack --> WebLogin[Web Login Screen: /login]
    
    RootNavigation -->|Authenticated Student| StudentAppNav[Student App Navigator]
    StudentAppNav --> StudentTabs[Student Tab Navigator]
    StudentTabs --> StudentDashboard[Student Dashboard: /student/dashboard]
    StudentDashboard --> StudentSubStack[Student Stack Navigator]
    StudentSubStack --> StudentAttendance[Attendance Analysis: /student/attendance]
    StudentSubStack --> StudentFees[Fee Payments: /student/fees]
    StudentSubStack --> StudentLibrary[Library Catalog: /student/library]
    StudentSubStack --> StudentIDCard[Digital E-ID Card: /student/id-card]
    StudentSubStack --> StudentTickets[Submit Ticket: /student/tickets/new]
    StudentSubStack --> StudentAssistant[RAG Assistant: /student/assistant]

    RootNavigation -->|Authenticated Teacher| TeacherAppNav[Teacher App Navigator]
    TeacherAppNav --> TeacherTabs[Teacher Tab Navigator]
    TeacherTabs --> TeacherDashboard[Teacher Dashboard: /teacher/dashboard]
    TeacherDashboard --> TeacherSubStack[Teacher Stack Navigator]
    TeacherSubStack --> TeacherClassConsole[Class Management: /teacher/class/{sectionId}_{subjectId}]
    TeacherClassConsole --> TeacherAssignPublish[Publish Assignment: /teacher/assignments/new]
    TeacherClassConsole --> TeacherAnnPublish[Publish Announcement: /teacher/announcements/new]
    TeacherClassConsole --> TeacherGrade[Grade Student: /teacher/grade/{studentId}_{subjectId}]

    RootNavigation -->|Authenticated Administrator| AdminAppNav[Web Admin Router]
    AdminAppNav --> SuperAdminConsole[Super Admin Console: /admin/super-console]
    AdminAppNav --> AcadAdminConsole[Academic Admin Console: /admin/academic]
    AdminAppNav --> AccountantConsole[Accountant Portal: /admin/accounts]
    AdminAppNav --> WardenConsole[Hostel Warden Portal: /admin/hostel]
    AdminAppNav --> LibrarianConsole[Librarian Portal: /admin/library]
```

---

## 3. Auth Routing Logic

### Unauthenticated Navigation
*   If a user hits any protected route (e.g. `/student/dashboard` or `/admin/super-console`) and is not logged in, the navigation controller **MUST** intercept the transition, discard the targeted path, and redirect the user immediately to the local `/login` route.

### Post-Login Redirection
Upon successful authentication, the system reads the user custom role claim from Firebase Auth and **MUST** redirect the user to their designated post-login dashboard:
*   `role == 'student'` ➔ Redirect to `/student/dashboard`
*   `role == 'teacher'` ➔ Redirect to `/teacher/dashboard`
*   `role == 'super-admin'` ➔ Redirect to `/admin/super-console`
*   `role == 'academic-admin'` ➔ Redirect to `/admin/academic`
*   `role == 'accountant'` ➔ Redirect to `/admin/accounts`
*   `role == 'hostel-warden'` ➔ Redirect to `/admin/hostel`
*   `role == 'librarian'` ➔ Redirect to `/admin/library`

### Token Expiry Mid-Session
*   If the Firebase Auth SDK detects token expiry and a refresh token call fails (or custom claims are modified/revoked by an admin), the navigation controller **MUST** clear the application state and back-stack, display an "Expired Session" alert overlay, and redirect to the `/login` screen. The previous route history is cleared.

---

## 4. Deep Links

### Deep-Link Registry
*   `RT-MOB-03` (`/student/attendance`) ➔ Deep-linkable (Yes)
*   `RT-MOB-04` (`/student/fees`) ➔ Deep-linkable (Yes)
*   `RT-MOB-08` (`/student/assistant`) ➔ Deep-linkable (Yes)
*   All other routes are **NOT** deep-linkable.

### URL Scheme / Universal Link Pattern
*   **Android App URL Scheme:** `uniflow://app`
*   **Android App Universal Link Pattern:** `https://uniflow.edu/app/{route}`

### Auth Gate Deep-Linking Behavior
*   If a student taps a universal link (e.g. `https://uniflow.edu/app/student/fees`) while unauthenticated:
    1.  The Android application intercepts the link and holds the targeted route path in local memory.
    2.  The application launches the `/login` route.
    3.  Upon successful authentication, the application checks local memory and redirects the user directly to the stored target route (`/student/fees`) instead of the standard post-login dashboard.

---

## 5. Route Guards

### Mobile Route Guards
*   **Student Route Guard:** Applied to `/student/*` routes.
    *   *Condition:* Session must be active AND custom token role claim must be `'student'`.
    *   *Failure Behavior:* Terminate session, alert, and redirect to `/login`.
*   **Teacher Route Guard:** Applied to `/teacher/*` routes.
    *   *Condition:* Session must be active AND custom token role claim must be `'teacher'`.
    *   *Failure Behavior:* Terminate session, alert, and redirect to `/login`.

### Web Route Guards
*   **Super Admin Guard:** Applied to `/admin/super-console`.
    *   *Condition:* Session must be active AND custom token role claim must be `'super-admin'`.
    *   *Failure Behavior:* Redirect to `/login`.
*   **Academic Admin Guard:** Applied to `/admin/academic`.
    *   *Condition:* Custom token role claim must be `'academic-admin'`.
    *   *Failure Behavior:* Redirect to `/login`.
*   **Accountant Guard:** Applied to `/admin/accounts`.
    *   *Condition:* Custom token role claim must be `'accountant'`.
    *   *Failure Behavior:* Redirect to `/login`.
*   **Hostel Warden Guard:** Applied to `/admin/hostel`.
    *   *Condition:* Custom token role claim must be `'hostel-warden'`.
    *   *Failure Behavior:* Redirect to `/login`.
*   **Librarian Guard:** Applied to `/admin/library`.
    *   *Condition:* Custom token role claim must be `'librarian'`.
    *   *Failure Behavior:* Redirect to `/login`.

---

## 6. Back Navigation Rules

### Screens That Clear the Back Stack
Upon navigating to these routes, the back-stack **MUST** be cleared completely (meaning hitting back exits the application or portal, and cannot navigate the user back to the login screen):
1.  `/login` (Mobile and Web)
2.  `/student/dashboard`
3.  `/teacher/dashboard`
4.  All Admin Portal Dashboards (e.g. `/admin/super-console`, `/admin/accounts`, etc.)

### Screens with Back Interception
1.  **SCR-TEACHER-02 (Class Console - Mark Attendance Mode):** Hitting back while marking attendance **MUST** trigger a dialog warning: *"Discard changes? Your attendance logs will not be saved."* User must select "Discard" or "Cancel".
2.  **SCR-STUDENT-03 (Fees Receipt Upload Modal):** Hitting back during receipt image upload **MUST** block navigation and show a circular progress bar until the upload operation finishes or the user taps "Cancel Upload".
3.  **SCR-STUDENT-07 (Campus RAG Assistant):** Hitting back on the assistant chat screen **MUST** pop to the student dashboard directly, clearing the transient chat history state from memory.
