# Design System and Visual Guidelines — UniFlow

This document defines the visual identity, typography, spacing, component library, and user experience patterns for UniFlow. It aligns directly with the target platforms: **Material Design 3 (Material You)** for the student and teacher Android applications, and **MUI (Material UI v5)** for the administrator Web Portal.

---

## 1. Design Principles

### 1. Data Density Over Decoration
*   **Definition:** Screen space is prioritized for readability of operational data (e.g. attendance lists, grades, checkouts) rather than white space or decorative images.
*   **Design Conflict Resolution:** When designing mobile dashboard cards, we reject large illustrative placeholders in favor of concise, text-based data summaries to allow students to scan their status in under 2 seconds.

### 2. High-Contrast Legibility
*   **Definition:** All text, status indicators, and alerts must be clearly readable under variable lighting (e.g. walking between classrooms or outdoors).
*   **Design Conflict Resolution:** We reject subtle pastel colors for active warning badges or critical attendance metrics. If attendance drops below 75%, we use a high-contrast, pure warning red (`#B00020`) with white text, guaranteeing readability at a glance.

### 3. Immediate Action feedback
*   **Definition:** Every user input, page transition, or database action must return immediate visual feedback to the user.
*   **Design Conflict Resolution:** When teachers submit attendance, we show a blocking circular spinner overlay and prevent back navigation until database confirmation is complete, avoiding accidental double-submits or exit data loss.

---

## 2. Visual Identity

### Color Tokens
UniFlow uses a high-contrast Material 3 palette to satisfy WCAG AA legibility criteria:
*   `primary`: `#1A73E8` (Google Blue / Brand Color)
*   `primary-variant`: `#1557B0` (Dark Blue for links/focused states)
*   `secondary`: `#34A853` (Institutional Green)
*   `surface`: `#FFFFFF` (Surface white for cards/menus)
*   `surface-variant`: `#F1F3F4` (Light grey for inactive inputs and background dividers)
*   `background`: `#F8F9FA` (Off-white application canvas background)
*   `error`: `#B00020` (Critical alert / failed states)
*   `warning`: `#E37400` (Attendance risk orange)
*   `success`: `#137333` (Success verification green)
*   `info`: `#1A73E8` (Notification / general details blue)
*   `on-primary`: `#FFFFFF` (Text/icons on primary buttons)
*   `on-surface`: `#202124` (Charcoal black text for maximum readability)
*   `on-background`: `#202124` (Charcoal black text for application canvas)
*   `on-error`: `#FFFFFF` (White text on error panels)

### Typography
The mobile system uses the **Roboto** typeface (Android standard) and the web portal uses **Inter** (for clean data grid presentation).

| Role | Typeface | Size | Weight | Line Height | Usage |
|---|---|---|---|---|---|
| Display / Header | Roboto / Inter | 24sp (24px) | Bold (700) | 32sp | Screen titles, Main headers |
| Subheading | Roboto / Inter | 18sp (18px) | Semi-Bold (600) | 24sp | Dashboard card headers, section titles |
| Body Medium | Roboto / Inter | 14sp (14px) | Regular (400) | 20sp | General text, lists, descriptions |
| Body Small | Roboto / Inter | 12sp (12px) | Regular (400) | 16sp | Captions, dates, inactive details |
| Button Label | Roboto / Inter | 14sp (14px) | Medium (500) | 20sp | Primary and secondary buttons |

### Spacing System
*   **Base Unit:** 8dp (8px).
*   **Scale Steps:** 4dp (half-step), 8dp, 16dp, 24dp, 32dp, 48dp, 64dp. All padding, margins, and component alignments must align to these values.

### Border Radius Tokens
*   `none`: 0dp (Used for web data grid headers)
*   `sm`: 4dp (Used for small input fields)
*   `md`: 8dp (Standard card corners, dropdowns)
*   `lg`: 16dp (Bottom sheets, dialog overlays)
*   `full`: 999dp (Pills, badges, action button roundings)

### Elevation / Shadow Tokens
*   `elevation-0`: No shadow. Used for flat elements on variants.
*   `elevation-1`: Subtle shadow. Used for standard dashboard cards.
*   `elevation-2`: Raised state shadow. Used for active hover states on portal.
*   `elevation-3`: Menu dropdowns, floating action buttons.
*   `elevation-4`: Modals, dialogs overlays.
*   `elevation-5`: Bottom sheets (Mobile).

### Icon Library
*   **Library:** Material Symbols (Rounded style).
*   **Usage Rules:** Use filled style for active navigation/tabs; outlined style for secondary elements.
*   **Size Grid:** Small (16dp), Standard (24dp), Large (32dp).

---

## 3. Component Library

### 1. Button
*   **Visual Spec:** Height: 48dp (min touch target); Horizontal padding: 24dp; Border radius: `full` (Mobile), `md` (Web).
*   **States:**
    *   *Default:* `primary` background, `on-primary` text.
    *   *Pressed:* `primary-variant` background.
    *   *Disabled:* `#D2D2D2` background, `#8A8A8A` text.
    *   *Loading:* Renders centered spinner in place of text.
*   **Usage Rule:** Use Filled Button for primary action (Submit/Save). Use Outlined Button for secondary action (Cancel/Back).
*   **Accessibility:** Min touch target 48dp. Contrast ratio: 4.5:1 minimum between background and label.

### 2. Input Field
*   **Visual Spec:** Height: 56dp; Padding: 16dp; Border radius: `sm`.
*   **States:**
    *   *Default:* Outlined border in `#8A8A8A`.
    *   *Focused:* Outlined border in `primary` (`#1A73E8`) with 2dp width.
    *   *Error:* Outlined border in `error` (`#B00020`).
*   **Usage Rule:** Use for all textual inputs (passwords, descriptions). Text fields must include persistent label tags.
*   **Accessibility:** Mandatory `contentDescription` for screen readers; placeholder text does not count as label.

### 3. Card
*   **Visual Spec:** Padding: 16dp; Border radius: `md`; Shadow: `elevation-1`.
*   **States:**
    *   *Default:* White background.
    *   *Pressed:* Slight gray tint overlay.
*   **Usage Rule:** Container for dashboards modules (SCR-STUDENT-01).

### 4. List Item
*   **Visual Spec:** Height: 72dp; Padding: 16dp; Border radius: `none`.
*   **States:** Default | Pressed.
*   **Usage Rule:** Use in lists (books lists, student lists). Includes leading icon and trailing action buttons.

### 5. Bottom Sheet
*   **Visual Spec:** Rounded top corners: `lg`; Shadow: `elevation-5`.
*   **States:** Default.
*   **Usage Rule:** Used on mobile for selection options (e.g. categorizing tickets or filtering attendance options).

### 6. Dialog (Modal)
*   **Visual Spec:** Width: 280dp (min); Padding: 24dp; Border radius: `lg`; Shadow: `elevation-4`.
*   **States:** Default.
*   **Usage Rule:** Used for blocking confirmation actions (destructive rollovers, edits). Must include a title, body, and horizontal action button cluster.

### 7. Toast / Snackbars
*   **Visual Spec:** Background: `#202124` (Dark grey); Text: `#FFFFFF`; Border radius: `md`.
*   **States:** Default.
*   **Usage Rule:** Used for non-blocking success alerts. Dissolves automatically after 3 seconds.

### 8. Badge
*   **Visual Spec:** Height: 16dp; Border radius: `full`; Padding: 4dp.
*   **States:**
    *   *Critical:* Red (`#B00020`) for warning status.
    *   *Success:* Green (`#137333`) for verified status.
*   **Usage Rule:** Overlay on card modules indicating status.

---

## 4. UX Patterns

### Form Validation
*   **Rule:** Validate on **Blur** for text fields (emails, inputs) to prevent premature validation warnings while typing. Validate on **Submit** for complete forms.
*   **Error Placement:** Display inline directly below the invalid input field, utilizing error color token (`#B00020`) and an error symbol icon.

### Loading Indicators
*   **Skeleton Placeholders:** Used for full-screen data loads (e.g., loading the Student Dashboard or Book Catalog grid). Shimmer animation runs from left to right.
*   **Spinners (CircularProgress):** Used for blocking transitions (e.g. clicking "Mark Attendance" or "Verify Payment"). Blocks user interactions via transparent loading overlays.

### Empty States
*   **Requirement:** Empty screens (no assignments, empty log registers) must display:
    1.  A high-contrast icon (tinted `#8A8A8A`).
    2.  A clear bold title (e.g., "No Assignments Published").
    3.  A body instruction ("Your teacher has not uploaded any assignments for this term.").
    4.  An optional primary CTA button if action is possible.

### Error Handling
*   **Toast Alert:** Used for transient network anomalies ("Unable to sync. Retrying...").
*   **Inline Warnings:** Used for form-field exceptions.
*   **Full-Page Error:** Used if database/auth queries fail completely, displaying a refresh icon button.

### Destructive Actions
*   **Rule:** Operations that alter student states permanently (e.g. deleting an assignment draft, running a semester promotion, rejecting a fee verification) require double-confirmation via dialog overlay. The confirmation button must be tinted using the `error` color token (`#B00020`).

---

## 5. Accessibility Standards

*   **WCAG Compliance Level:** Level AA minimum.
*   **Touch Targets:** Minimum touch target size for every interactive element (buttons, tabs, inputs) is exactly **48dp x 48dp** (48px on web).
*   **Contrast Ratios:**
    *   Normal text: 4.5:1 minimum against background.
    *   Large text (18sp and above): 3.0:1 minimum.
    *   UI components (borders, state markers): 3.0:1 minimum.
*   **Dynamic Type Support:** The layout must scale without clipping or text overlapping when systems font scale is adjusted between 80% and 150%.
*   **Screen Readers:** All icon buttons must contain explicit `contentDescription` tags (e.g., `contentDescription = "Search Catalog"`, not "Button 1").

---

## 6. Motion Tokens

### Duration
*   `instant`: 0ms (Used for simple toggles, checkboxes)
*   `fast`: 100ms (Hover states, fade-in text)
*   `standard`: 200ms (Default Compose card selections, portal route transitions)
*   `slow`: 300ms (Bottom sheets entering viewport, confirmation dialog fades)

### Easing Curves
*   **Standard Easing:** `CubicBezier(0.4, 0.0, 0.2, 1.0)` (For elements entering/navigating within screens).
*   **Decelerate Easing:** `CubicBezier(0.0, 0.0, 0.2, 1.0)` (For elements entering screen overlay states like Dialogs).
*   **Accelerate Easing:** `CubicBezier(0.4, 0.0, 1.0, 1.0)` (For elements leaving the screen viewport).

### Reduced Motion
*   If the user has enabled "Reduce Motion" in their Android device OS settings, standard and slow transitions are collapsed to `instant` (0ms) fade-ins, removing structural slide/spring animations.
