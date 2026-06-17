# UI Prompts Specification — UniFlow

This document contains self-contained prompts designed to generate UI wireframes, code components, image mockups, and design token files for the UniFlow applications.

---

## Screen Prompts

### SCR-STUDENT-01 — Student Dashboard

#### Figma AI
```
Generate an Android mobile screen wireframe for the Student Dashboard in the UniFlow ERP application. Target platform is Android API 34 using Material Design 3 (Material You) styling.
Layout structure:
- Top App Bar: App name "UniFlow" in Roboto Display Bold 24sp (Color: #1A73E8), profile avatar trailing icon.
- Scrolling container (8dp padding, base unit spacing system):
  - Card 1: Attendance Summary. Title: "Attendance". Subtitle: "72.5%". Displays a Badge warning alert (Color: #B00020) because it is below the 75% threshold.
  - Card 2: Outstanding Dues. Title: "Fees & Inductions". Details: "Next Installment due: $450.00".
  - Card 3: Library Checkouts. Title: "Library". Details: "2 Books checked out, 1 overdue".
  - Banner: E-ID Card. Title: "Digital E-ID Card". Subtext: "Tap to download/view".
  - List Header: "Recent Announcements".
  - List Items: 2 rows showing announcement snippets.
Colors: canvasBackground (#F8F9FA), primaryBlue (#1A73E8), surfaceWhite (#FFFFFF), textBlack (#202124).
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `StudentDashboard` in `/components/student-dashboard.tsx` using Tailwind CSS and Lucide React icons.
Interface:
```typescript
interface StudentDashboardProps {
  studentId: string;
  onNavigate: (route: string) => void;
}
```
Expected Data:
- Reads student dashboard state from Firestore (attendance, fee invoice, book checkout count, notifications).
Color tokens as Tailwind variables:
- `primary`: `#1A73E8`
- `surface`: `#FFFFFF`
- `background`: `#F8F9FA`
- `text`: `#202124`
- `error`: `#B00020`
Implement skeleton placeholders for loading state. Contrast ratio must satisfy 4.5:1. Renders cards for Attendance, Fees, Library, E-ID Card, and a scrollable announcements panel.
```

#### Gemini / Image Generation (Mockup)
```
A realistic mockup of an Android mobile application screen inside a modern phone frame. The screen is the Student Dashboard for the UniFlow app. Clean, modern flat Material Design 3 interface. At the top, a clean header with "UniFlow" in bold blue text (#1A73E8) and a user avatar. Below the header, a scrollable list of dashboard cards: a card for Attendance showing "72.5% - below 75% threshold" in warning red text (#B00020), a Fees card showing "Next payment: $450.00 due July 15", a Library card showing "2 Books Checked Out", and a prominent blue card banner showing "Digital E-ID Card". Clean typography in Roboto. Light grey background (#F8F9FA) with crisp white cards (#FFFFFF).
```

---

### SCR-STUDENT-02 — Attendance Recovery Analysis

#### Figma AI
```
Generate an Android mobile screen wireframe for the Attendance Recovery Analysis view. Target platform is Android API 34 using Material Design 3.
Layout structure:
- Top App Bar: Back arrow navigation icon leading to /student/dashboard, Title: "Attendance Recovery" (Roboto Title 18sp).
- Header panel: Subject Name ("Data Structures - CS201"), conducted classes counter ("Conducted: 40"), attended classes counter ("Attended: 29").
- Calculator Card: Slider to adjust targeted threshold percentage (range 50% to 100%, step 5%).
- Analysis Outputs: Large bold numerical display (Roboto Bold 24sp) showing "Classes to attend consecutively: 4" and "Maximum classes you can miss: 0".
Colors: canvasBackground (#F8F9FA), textBlack (#202124), primaryBlue (#1A73E8), warningOrange (#E37400).
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `AttendanceAnalysis` in `/components/attendance-analysis.tsx`.
Interface:
```typescript
interface AttendanceAnalysisProps {
  studentId: string;
  onBack: () => void;
}
```
Expected Data:
Calls endpoint `GET /api/v1/students/{studentId}/attendance/analysis` returning:
```json
{
  "studentId": "string",
  "overallPercentage": 72.5,
  "threshold": 75,
  "consecutiveClassesNeeded": 4,
  "canMissBeforeBelow": 0
}
```
Enforces input slider boundaries and displays recovery calculations reactively. Color variables: `primary` (#1A73E8), `warning` (#E37400), `background` (#F8F9FA). Touch target for slider handle must be at least 48dp.
```

#### Gemini / Image Generation (Mockup)
```
A high-fidelity mockup of an Android mobile screen showing the Attendance Recovery Calculator. Top app header shows a back arrow and "Attendance Recovery". The main viewport displays a circular progress chart at 72.5% colored in warning orange (#E37400) to signify threshold risk. Below, a Material You slider handle set at 75% for target threshold. Two large card metrics are displayed side-by-side: "4 classes needed consecutively" in green, and "0 classes you can miss" in red. Realistic layout matching Roboto typography and clean white card spacing.
```

---

### SCR-STUDENT-03 — Fee Invoices and Payments

#### Figma AI
```
Generate an Android mobile screen wireframe for Fee Invoices and Payments.
Layout:
- Top App Bar: Back arrow, Title: "Fee Details".
- List of Fee Installments: Showing Invoice Number ("INV-2026-03"), Amount ("$450.00"), Due Date ("July 15, 2026"), and Status badge ("Pending Verification" in #E37400).
- Action Panel: "Pay Installment" button (Primary Blue #1A73E8) which launches system browser redirect, and "Upload Receipt" button.
- Receipt Modal (overlay): Input field for Transaction ID, drag-drop receipt upload file box, and "Submit Receipt" primary button.
Platform: Android. Spacing base: 8dp.
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `StudentFees` in `/components/student-fees.tsx`.
Interface:
```typescript
interface StudentFeesProps {
  studentId: string;
  onPaymentSubmitted: (paymentId: string) => void;
}
```
Expected Data:
- Direct Firestore read for student invoices.
- Calls API `POST /api/v1/students/{studentId}/payments` with body `{ amount: number, transactionId: string, receiptImageUrl: string }` returning `{ status: "success", paymentId: "string" }`.
Handles validation checks (receipt image file size must be under 5MB). Renders loading spinner overlay during upload. Colors: `primary` (#1A73E8), `surface` (#FFFFFF), `error` (#B00020).
```

#### Gemini / Image Generation (Mockup)
```
An Android mobile screen mockup showing fee installment items. The main list shows a card titled "B.Tech Semester 3 Fee" showing "$450.00 due July 15, 2026" with an orange "Pending Verification" badge. Below the invoice list, a bottom modal overlay displays a text input box containing the sample entered transaction ID "TXN92041249" and a preview of an uploaded bank receipt image. The submit button is highlighted in bright primary blue (#1A73E8).
```

---

### SCR-STUDENT-04 — Library Catalog & Borrow History

#### Figma AI
```
Generate an Android mobile wireframe for Library Catalog search and borrow tracking.
Layout:
- Search Bar: Centered input text field labeled "Search books by title, author, or subject..." with leading Material magnifying glass icon.
- Tab bar: "Active Borrows" (showing checked out items) and "Catalog Search".
- Active Borrows List: Row items showing book name ("Introduction to Algorithms"), due date ("June 30, 2026"), and remaining days counter ("14 Days Remaining").
Platform: Android. Fonts: Roboto.
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `LibraryCatalog` in `/components/library-catalog.tsx`.
Interface:
```typescript
interface LibraryCatalogProps {
  studentId: string;
}
```
Enables Firestore querying on the `books` collection and user borrow logs. Emits list filters as the search bar input changes. Enforces active book limit checks (max 5 books). Colors: `primary` (#1A73E8), `background` (#F8F9FA).
```

#### Gemini / Image Generation (Mockup)
```
Android mobile interface showing a library search page. At the top, a clean search bar with a search icon and the text "Introduction to Algorithms". Below the search bar, a card listing checked-out books. The card displays a book cover icon, title, and a subtitle "Due in 14 days (June 30, 2026)" in dark gray text. Minimalist, clean flat styling.
```

---

### SCR-STUDENT-05 — Digital E-ID Card

#### Figma AI
```
Generate an Android mobile wireframe for the Digital E-ID Card viewer.
Layout:
- Center container: A card styled like a physical ID card (Border radius: 16dp, elevation-3).
- ID Card contents:
  - Header: University logo and "UniFlow University".
  - Student photo placeholder.
  - Detail grid: Name ("Eshan"), Roll Number ("CS-2026-0042"), Program ("B.Tech CS"), Semester ("Semester 3").
  - QR Code placeholder centered at bottom.
- Action: Outlined "Download E-ID PDF" button at the bottom (Height 48dp, border radius full).
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `DigitalIDCard` in `/components/digital-id-card.tsx`.
Props:
```typescript
interface DigitalIDCardProps {
  studentDetails: {
    fullName: string;
    rollNumber: string;
    programId: string;
    semester: number;
  };
  onDownload: () => void;
}
```
Renders the card graphic using HTML5 Canvas or SVG overlays for downloading copies. Color variables: `primary` (#1A73E8), `text` (#202124), `surface` (#FFFFFF).
```

#### Gemini / Image Generation (Mockup)
```
Android mobile application mockup displaying a digital university ID card. The ID card features a clean layout, a profile photo, student details (Name: Eshan, Roll: CS-2026-0042, B.Tech Computer Science), and a barcode at the bottom. Below the ID card graphic is a download button labeled "Save Copy to Device" in white text on a blue button (#1A73E8).
```

---

### SCR-STUDENT-06 — Submit Support Ticket

#### Figma AI
```
Generate an Android mobile wireframe for submitting a support ticket.
Layout:
- Top bar with back arrow and title "Raise Ticket".
- Input 1: Dropdown selector labeled "Choose Category". Options: academic, accounts, hostel, library.
- Input 2: Large text box input field labeled "Description", showing placeholder "Describe your support request or issue..." (Max 1000 characters).
- Bottom Action: Full-width button labeled "Submit Support Ticket" in primary blue (#1A73E8).
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `SubmitTicket` in `/components/submit-ticket.tsx`.
Interface:
```typescript
interface SubmitTicketProps {
  studentId: string;
  onSubmitSuccess: () => void;
}
```
Expected Data:
- Calls API `POST /api/v1/tickets` with payload `{ category: string, description: string }` returning `{ status: "success", ticketId: "string" }`.
Implements validation checks (description cannot be blank or exceed 1000 characters). Colors: `primary` (#1A73E8), `error` (#B00020).
```

#### Gemini / Image Generation (Mockup)
```
Android mobile app mockup showing the "Raise Ticket" screen. A dropdown selector has "Hostel" selected. Below, a text box displays a query: "Requesting room transfer to Block B due to room maintenance issues." An active character counter shows "86/1000". At the bottom, a blue submit button is displayed.
```

---

### SCR-STUDENT-07 — Campus RAG Assistant

#### Figma AI
```
Generate an Android mobile wireframe for the Campus RAG Assistant chat interface.
Layout:
- Scrollable chat message list:
  - User messages: Align right, blue bubble (#1A73E8), white text.
  - Assistant messages: Align left, grey bubble (#F1F3F4), black text.
- Quick Query pill row: Horizontal scrolling list of buttons ("My Attendance", "My Fees", "Exams FAQ").
- Bottom Action bar: Text input bar with placeholders and a trailing "Send" icon button.
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `CampusAssistant` in `/components/campus-assistant.tsx`.
Interface:
```typescript
interface CampusAssistantProps {
  studentId: string;
  onClose: () => void;
}
```
Expected Data:
- Calls API `POST /api/v1/students/assistant/query` with body `{ query: string }` returning `{ response: string }`.
Bypasses LLM API queries when tapping Quick Check buttons, reading directly from Firestore. Rate limit enforced (max 5 queries/min). Colors: `primary` (#1A73E8), `surface-variant` (#F1F3F4).
```

#### Gemini / Image Generation (Mockup)
```
Android mobile interface showing an active AI chat screen. A message from the user asks: "When is the deadline for fee payments?". The RAG assistant responds: "The fee deadline is July 15, 2026 as per official schedules." Below, quick tap buttons are displayed: "Fee Status", "Timetable". At the bottom is a message input box.
```

---

### SCR-TEACHER-01 — Teacher Dashboard

#### Figma AI
```
Generate an Android mobile wireframe for the Teacher Dashboard.
Layout:
- Top bar with app name "UniFlow" and profile avatar.
- Scrollable subject sections:
  - Card 1: "Data Structures - Section A". Details: "Conducted: 40 | Mark Attendance".
  - Card 2: "Object Oriented Programming - Section B".
- Action FAB (Floating Action Button): Circular icon button with "+" symbol at bottom right (Color: #1A73E8).
Fonts: Roboto. Colors: background (#F8F9FA), text (#202124).
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `TeacherDashboard` in `/components/teacher-dashboard.tsx`.
Interface:
```typescript
interface TeacherDashboardProps {
  teacherId: string;
  onNavigateClass: (sectionId: string, subjectId: string) => void;
  onNewAnnouncement: () => void;
}
```
Expected Data:
- Reads teacher profiles and assigned sections from Firestore.
Displays cards for each class and a button to create announcements. Colors: `primary` (#1A73E8), `surface` (#FFFFFF), `background` (#F8F9FA).
```

#### Gemini / Image Generation (Mockup)
```
Android app dashboard screen for teachers. A clean grid list displays assigned subject cards: "Data Structures (CS-201) - Section A" and "Algorithms (CS-301) - Section C". At the bottom right, a circular blue FAB icon containing a plus symbol is shown.
```

---

### SCR-TEACHER-02 — Class Management Console

#### Figma AI
```
Generate an Android mobile wireframe for the Class Management Console.
Layout:
- Header: "Data Structures - Section A" with counters for conducted classes.
- Scrollable List of Students: List items showing student photo placeholders, name, and toggle switches for "Present / Absent".
- Actions: Primary button at bottom "Mark Session Attendance". Option links to "Create Assignment" and "Enter Grades".
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `ClassConsole` in `/components/class-console.tsx`.
Interface:
```typescript
interface ClassConsoleProps {
  teacherId: string;
  sectionId: string;
  subjectId: string;
  onGradeStudent: (studentId: string) => void;
}
```
Expected Data:
- Calls `POST /api/v1/attendance/sessions` with body `{ subjectId: string, sectionId: string, records: Array }`.
- Calls `PATCH /api/v1/attendance/sessions/{sessionId}` for edits.
Enforces 24-hour edit windows. Colors: `primary` (#1A73E8), `error` (#B00020), `success` (#137333).
```

#### Gemini / Image Generation (Mockup)
```
Android mobile interface showing a class student list. Toggle switches are aligned next to names: "Eshan" (checked Green) and "John Doe" (unchecked Gray). A blue button at the bottom displays "Submit Attendance".
```

---

### SCR-TEACHER-03 — Publish Assignment

#### Figma AI
```
Generate an Android mobile wireframe for creating an assignment.
Layout:
- Top bar with back arrow and title "New Assignment".
- Input 1: Text field "Assignment Title" (e.g. Hash Maps).
- Input 2: Large text area "Instructions / Details".
- Input 3: Date picker field "Due Date" showing date selection pop-up.
- Action: Button "Publish Assignment" (Color: #1A73E8).
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `PublishAssignment` in `/components/publish-assignment.tsx`.
Interface:
```typescript
interface PublishAssignmentProps {
  teacherId: string;
  subjectId: string;
  onSuccess: () => void;
}
```
Expected Data:
- Calls `POST /api/v1/assignments` with body `{ subjectId: string, title: string, deadline: string }` returning `{ status: "success", assignmentId: "string" }`.
Handles validation checks (deadline must be in the future). Colors: `primary` (#1A73E8), `error` (#B00020).
```

#### Gemini / Image Generation (Mockup)
```
Android screen mockup showing the "New Assignment" form. Input fields display: "Assignment 1 - Hash Maps" and "Implement a custom hash table in Java". The due date displays "June 30, 2026" with a blue calendar icon.
```

---

### SCR-TEACHER-04 — Publish Announcement

#### Figma AI
```
Generate an Android mobile wireframe for posting announcements.
Layout:
- Dropdown selector: "Target Section" displaying the teacher's sections.
- Input: Text area "Announcement Content" (e.g. Class rescheduled).
- Action: Primary button "Publish Announcement" (Color: #1A73E8).
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `PublishAnnouncement` in `/components/publish-announcement.tsx`.
Interface:
```typescript
interface PublishAnnouncementProps {
  teacherId: string;
  onSuccess: () => void;
}
```
Expected Data:
- Calls `POST /api/v1/announcements` with body `{ title: string, content: string, targetSectionId: string }`.
Colors: `primary` (#1A73E8), `surface` (#FFFFFF).
```

#### Gemini / Image Generation (Mockup)
```
Android screen mockup showing the "Publish Announcement" view. Dropdown shows "CS-11" selected. Text box displays: "Class will start at 10 AM tomorrow." A button at the bottom displays "Post Announcement" in white text on a blue background (#1A73E8).
```

---

### SCR-TEACHER-05 — Grade Student (Internal Marks)

#### Figma AI
```
Generate an Android mobile wireframe for grading student internal marks.
Layout:
- Student Header: Name ("Eshan"), Roll Number ("CS-2026-0042").
- Input 1: Numeric text field "Assignment Marks" (max 20).
- Input 2: Numeric text field "Internal Assessment" (max 30).
- Action: Bottom button "Save Internal Grades" (Color: #1A73E8).
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `GradeStudent` in `/components/grade-student.tsx`.
Interface:
```typescript
interface GradeStudentProps {
  studentId: string;
  subjectId: string;
  onSaveSuccess: () => void;
}
```
Expected Data:
- Calls `PATCH /api/v1/grades/{studentId}_{subjectId}/internal` with payload `{ assignmentMarks: number, internalAssessment: number }`.
Handles validation checks (marks cannot exceed maximum constraints). Colors: `primary` (#1A73E8), `error` (#B00020).
```

#### Gemini / Image Generation (Mockup)
```
Android screen mockup displaying internal marks input. Under the student name "Eshan", two text boxes display "18 / 20" for assignments and "22 / 30" for assessments. A blue save button is shown at the bottom.
```

---

### SCR-SUPERADMIN-01 — Super Admin Console

#### Figma AI
```
Generate a Web Portal dashboard wireframe for the Super Admin Console. Target platform: Web (Inter typography, MUI v5).
Layout:
- Left sidebar: Nav links ("User Management", "Promotions", "System Logs").
- Main content pane split into two sections:
  - Panel 1: Bulk CSV Import. A drag-and-drop dotted outline box containing text: "Drag and drop student/teacher CSV file here to upload". Action button: "Browse Files".
  - Panel 2: Semester Promotion. A checklist dropdown to select Programs and a red "Trigger Semester Rollover" button (Color: #B00020).
  - Panel 3: Audit Logs grid list showing columns: Timestamp, User, Action, Old State, New State.
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `SuperAdminConsole` in `/components/super-admin-console.tsx`.
Interface:
```typescript
interface SuperAdminConsoleProps {
  adminId: string;
}
```
Expected Data:
- Calls API `POST /api/v1/admin/users/import` for CSV bulk files.
- Calls API `POST /api/v1/admin/promotions` for rollovers.
- Calls API `GET /api/v1/admin/audit-logs` returning array of audit log logs.
Renders data grid with pagination support. Colors: `primary` (#1A73E8), `error` (#B00020), `surface` (#FFFFFF).
```

#### Gemini / Image Generation (Mockup)
```
A desktop browser dashboard mockup. The page header displays "Super Admin Console". On the left is a dark gray navigation sidebar. The main pane displays a large drag-and-drop CSV box with a dotted border. On the right, a program list displays a red button labeled "Trigger Semester Rollover". Below is an audit log grid showing "sys-admin-root-01 overridden grades for std-001" with a timestamp.
```

---

### SCR-ACADADMIN-01 — Academic Admin Dashboard

#### Figma AI
```
Generate a Web Portal wireframe for the Academic Admin Dashboard. Web platform using Inter fonts.
Layout:
- Top bar with logo and title "Academic Administration Portal".
- Main Viewport:
  - Table showing student grade records grid with columns: Name, Roll Number, Subject, Internal, Mid-Sem, End-Sem, Final Grade. Mid-Sem and End-Sem cells are editable text fields.
  - Sidebar: List of open tickets filtered to "academic" category with a "Resolve" button on each row.
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `AcademicAdminDashboard` in `/components/academic-admin-dashboard.tsx`.
Interface:
```typescript
interface AcademicAdminDashboardProps {
  adminId: string;
}
```
Expected Data:
- Calls `PATCH /api/v1/grades/{studentId}_{subjectId}/external` with mid-term and end-sem marks.
- Calls `PATCH /api/v1/tickets/{ticketId}/resolve` to close academic queries.
Colors: `primary` (#1A73E8), `surface` (#FFFFFF), `background` (#F8F9FA).
```

#### Gemini / Image Generation (Mockup)
```
Desktop browser screenshot of the Academic Admin Portal. The main workspace displays a database grid. Cells in the "Mid-Sem" and "End-Sem" columns are edit text inputs displaying numbers like "32" and "44". On the right, a sidebar panel displays "Academic Tickets" with a button labeled "Resolve Ticket" in blue.
```

---

### SCR-ACCOUNTANT-01 — Accounts Admin Portal

#### Figma AI
```
Generate a Web Portal wireframe for the Accounts Admin Portal. Web layout.
- Left Panel: List of student transaction verifications showing Payer, Amount, Bank Transaction ID, and a thumbnail of the receipt image. Actions: "Verify (Success)" (Green button) and "Reject" (Red button).
- Right Panel: Global Fee Setup form (Program dropdown, Semester dropdown, Amount number input).
- Bottom Panel: List of accounts tickets with "Resolve" actions.
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `AccountantPortal` in `/components/accountant-portal.tsx`.
Interface:
```typescript
interface AccountantPortalProps {
  adminId: string;
}
```
Expected Data:
- Calls `POST /api/v1/accounts/fees` to setup dues.
- Calls `PATCH /api/v1/accounts/payments/{paymentId}/verify` with verify status.
- Calls `PATCH /api/v1/tickets/{ticketId}/resolve` to resolve billing tickets.
Colors: `primary` (#1A73E8), `success` (#137333), `error` (#B00020).
```

#### Gemini / Image Generation (Mockup)
```
Desktop browser screenshot of the Accounts Portal. The interface displays a "Pending Payments" grid. Each row features a thumbnail preview of an uploaded bank transaction screenshot. Two buttons are displayed: "Approve Payment" in green (#137333) and "Reject" in red (#B00020).
```

---

### SCR-WARDEN-01 — Hostel Warden Portal

#### Figma AI
```
Generate a Web Portal wireframe for the Hostel Warden Portal.
- Main area: Text list of rooms and beds with occupant assignments (e.g. Block A - Room 102 - Bed A: Eshan).
- Allocation Form: Dropdown selectors to assign a bed to a student ID.
- Sidebar: Hostel room transfer ticket requests (e.g., Eshan requests transfer to Block B). Action: "Approve Transfer".
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `WardenPortal` in `/components/warden-portal.tsx`.
Interface:
```typescript
interface WardenPortalProps {
  adminId: string;
}
```
Expected Data:
- Calls `POST /api/v1/warden/allocations` with `{ studentId, bedId }`.
- Calls `PATCH /api/v1/tickets/{ticketId}/resolve` to process room transfer tickets.
Colors: `primary` (#1A73E8), `surface` (#FFFFFF).
```

#### Gemini / Image Generation (Mockup)
```
Desktop browser view showing the Hostel Warden Portal. The page displays a room inventory listing. Next to the list, a form panel titled "Allocate Bed" contains a student input box and dropdowns for Block, Floor, Room, and Bed. Below, a support ticket displays "Room Transfer Request: Eshan" with an approve button.
```

---

### SCR-LIBRARIAN-01 — Librarian Portal

#### Figma AI
```
Generate a Web Portal wireframe for the Librarian Portal.
- Main Area: Grid log of active checked-out books showing Student, Book, Checkout Date, Due Date, and "Return Book" action buttons.
- Sidebar Form: "Issue Book" inputs (Student ID and Book ID) and "Catalog Book" inputs (Title, Author, Subject).
- Bottom: Library support tickets list.
```

#### Bolt / Lovable / v0 (Component Code)
```
Create a React component named `LibrarianPortal` in `/components/librarian-portal.tsx`.
Interface:
```typescript
interface LibrarianPortalProps {
  adminId: string;
}
```
Expected Data:
- Calls `POST /api/v1/librarian/books` to catalog books.
- Calls `POST /api/v1/librarian/borrows` to log checkouts.
- Calls `PATCH /api/v1/librarian/borrows/{logId}/return` to log returns.
- Calls `PATCH /api/v1/tickets/{ticketId}/resolve` to close library tickets.
Colors: `primary` (#1A73E8), `surface` (#FFFFFF).
```

#### Gemini / Image Generation (Mockup)
```
Desktop portal view displaying the Librarian dashboard. The main section displays a "Checked Out Books" data grid with a column button labeled "Mark Returned" in light gray. The right sidebar features a tabbed panel displaying "Issue Book" and "Add New Book" text forms.
```

---

## Global Component Prompts

### Button Component Prompt
```
Generate a reusable button component (`Button`) in React using Tailwind CSS. 
The component must support states: default, pressed, focused, disabled, and loading (renders inline spinner). 
Padding must be 12px vertical and 24px horizontal, with height 48px to satisfy accessibility. 
Colors must use primary (#1A73E8), primary-variant (#1557B0), surface-variant (#F1F3F4), and text colors mapping to WCAG AA.
```

### Input Field Component Prompt
```
Generate a reusable input field component (`InputField`) in React using Tailwind CSS and TypeScript. 
Includes labeled text, outlined border, and inline error styling. 
Height: 56px, horizontal padding: 16px. 
States: default (border #8A8A8A), focused (border #1A73E8, width 2px), and error (border #B00020). 
Must include explicit accessibility content description attributes.
```

### Dashboard Card Component Prompt
```
Generate a reusable card container component (`DashboardCard`) in React using Tailwind CSS. 
Padding: 16px, border radius: 8px, shadow: elevation-1. 
Supports hover raised states (elevation-2) and pressed gray overlays.
```

### List Item Component Prompt
```
Generate a reusable row item component (`ListItem`) in React using Tailwind CSS. 
Height: 72px, padding: 16px. 
Includes leading icon placeholder, vertical title/subtitle text block, and trailing action button slot.
```

---

## Design Token Prompt

```css
/* Write to /documents/tokens.css */
:root {
  /* Spacing system (8px base) */
  --space-unit: 8px;
  --space-half: 4px;
  --space-1: 8px;
  --space-2: 16px;
  --space-3: 24px;
  --space-4: 32px;
  --space-6: 48px;
  --space-8: 64px;

  /* Color Palette hex tokens */
  --color-primary: #1A73E8;
  --color-primary-variant: #1557B0;
  --color-secondary: #34A853;
  --color-surface: #FFFFFF;
  --color-surface-variant: #F1F3F4;
  --color-background: #F8F9FA;
  --color-error: #B00020;
  --color-warning: #E37400;
  --color-success: #137333;
  --color-info: #1A73E8;
  
  /* Text overlays contrast color tokens */
  --color-on-primary: #FFFFFF;
  --color-on-surface: #202124;
  --color-on-background: #202124;
  --color-on-error: #FFFFFF;

  /* Typography size tokens (sp/px scale) */
  --font-display-size: 24px;
  --font-subheading-size: 18px;
  --font-body-medium-size: 14px;
  --font-body-small-size: 12px;
  --font-button-size: 14px;

  /* Border radius tokens */
  --radius-none: 0px;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 16px;
  --radius-full: 9999px;

  /* Elevation/Shadow depth tokens */
  --shadow-elevation-0: none;
  --shadow-elevation-1: 0px 1px 3px rgba(0, 0, 0, 0.12), 0px 1px 2px rgba(0, 0, 0, 0.24);
  --shadow-elevation-2: 0px 3px 6px rgba(0, 0, 0, 0.16), 0px 3px 6px rgba(0, 0, 0, 0.23);
  --shadow-elevation-3: 0px 10px 20px rgba(0, 0, 0, 0.19), 0px 6px 6px rgba(0, 0, 0, 0.23);
  --shadow-elevation-4: 0px 14px 28px rgba(0, 0, 0, 0.25), 0px 10px 10px rgba(0, 0, 0, 0.22);
  --shadow-elevation-5: 0px 19px 38px rgba(0, 0, 0, 0.30), 0px 15px 12px rgba(0, 0, 0, 0.22);

  /* Motion duration tokens */
  --duration-instant: 0ms;
  --duration-fast: 100ms;
  --duration-standard: 200ms;
  --duration-slow: 300ms;
}
```
