# Eunoia Hub - Resources Page Documentation

The **Resources Page** provides curated mental health support tools across various categories like **Podcasts, Books, Videos, Support Groups, Hotlines, and Workbooks**.
It is built for accessibility and relevance, offering users helpful links in a clean, collapsible layout.

---

## Key Files
The resources page is implemented using the following files:

- **`Resources.jsx`** – Main component that renders all resource sections with collapsible functionality.
- **`resourcesService.js`** – Stores categorized arrays of podcast, book, video, support group, hotline, and workbook objects.
- **`Resources.css`** – Handles layout, styling of buttons, containers, and gradient backgrounds.

---

## Component Breakdown

### 1. `Resources.jsx` (Collapsible Resource UI)
- **Header & Subtext** – Includes a page title and a short introductory paragraph.
- **Collapsible Sections** – Each category has a toggle button to show/hide items.
- **Resource Items** – Each item contains a title, description, and an external link.
- **Back to Dashboard Button** – Located at the bottom-right corner for easy navigation.

### 2. `resourcesService.js` (Data Storage)
- **Exports six arrays**:
  - `podcasts`
  - `books`
  - `videos`
  - `supportGroups`
  - `hotlines`
  - `workbooks`
- Each object contains: `title`, `description`, and `link`.

### 3. `Resources.css` (Page Styling)
- **Gradient Background** – Purple-to-pink gradient consistent with Eunoia branding.
- **Collapsible Buttons** – Large, centered, with clear toggle icons.
- **Hover Effects** – Buttons and links respond visually on hover.
- **Responsive Layout** – Ensures clean stacking across screen sizes.

---

## How It Works

### Page Layout
1. **Sidebar Navigation** – Appears on the left, consistent across the app.
2. **Main Container** – Centers all content and adds spacing.
3. **Header Section** – Contains title and introductory paragraph.
4. **Collapsible Sections** – Organized by category for easy browsing.

### Interaction Flow

- **Opening a Section**: Clicking a category button expands the section and collapses others.
- **Resource View**: Inside each expanded section, users see a list of items with short descriptions and a clickable external link.
- **Back to Dashboard**: Button at the bottom-right returns the user to the dashboard.

---

## Categories Overview

| Category       | Description                                      |
|----------------|--------------------------------------------------|
| **Podcasts**    | Mental health conversations and stories          |
| **Books**       | Self-help and psychological literature           |
| **Videos**      | TED talks, therapist explainers, coping tools    |
| **Support Groups** | Peer-based or organization-led groups         |
| **Hotlines**     | Emergency and talk-based phone support           |
| **Workbooks**    | Interactive PDF-style exercises and guides       |

---

## Future Improvements
- **Search Functionality** – Let users filter results by keyword.
- **Bookmarking** – Save favorite resources to user dashboard.
- **Resource Submission** – Allow users to submit helpful links for approval.

---

## Navigation Notes
- This page is linked via the **Sidebar** using a **Plus (+)** icon.
- Smooth routing is managed using `react-router-dom`.

---

## Summary
The Resources Page serves as a central hub for discovering trusted mental health support tools.
With collapsible sections, responsive layout, and thoughtful UI, it ensures users feel empowered to seek help and explore wellness on their own terms.
