# Eunoia Hub – Habit Tracker Documentation

The **Habit Tracker** system helps users build consistency by tracking their daily progress across a customizable list of habits.  
Each habit is tracked over a 7-day rolling window, using a simple click-based logging interface.

---

## Key Files

The habit tracker consists of the following core files:

- **`HabitTracker.jsx`** – Main page UI; handles habit creation, logging state, and weekly reset logic.
- **`HabitCard.jsx`** – Displays each habit as a card with interactive day buttons and delete functionality.
- **`HabitTracker.css`** – Styles layout, input fields, control buttons, instructions box, and error handling.
- **`HabitCard.css`** – Styles individual habit cards, log buttons, and day labels.

---

## Component Breakdown

### 1. `HabitTracker.jsx` (Page Layout & Logic)
- **Title & Description** – Introduces the tracker and sets expectations.
- **Instructions Box** – Explains the meaning of each log button state.
- **Add Habit Input** – Users can add custom habit names to track.
- **Reset Button** – Only enabled when all habits have a log for all 7 days. Resets all logs for a new week.
- **Error Handling** – Displays a tooltip and warning when reset requirements aren't met.
- **State Management**:
  - `habits[]` – List of all tracked habits.
  - `newHabit` – Input value for adding a new habit.
  - `errorMessage` – Shows error if trying to reset prematurely.

### 2. `HabitCard.jsx` (Habit Display & Interaction)
- **Habit Title** – Displays the habit name.
- **Day Labels** – Shows the last 7 days (e.g. Mon, Tue, Wed...).
- **Log Buttons**:
  - Click once: ✅ Done
  - Click twice: ❌ Not Done
  - Click three times: ➖ Skipped
  - Click four times: ⭕ Clears the day
- **Delete Habit Button** – Appears in bottom right of each card to remove the habit entirely.

### 3. `HabitTracker.css` (Page Styling)
- **Grid Layout** – Sidebar on the left, tracker content on the right.
- **Input & Controls** – Styled input box, add/reset buttons, and control section.
- **Instructions Box** – White box with rounded corners to visually separate help text.
- **Reset Button**:
  - Styled as a call-to-action.
  - Greyed out if conditions aren't met, with tooltip on hover.
- **Animations** – Transitions for tooltips and button hover effects.

### 4. `HabitCard.css` (Card Styling)
- **Card Appearance** – Rounded, shadowed boxes for each habit.
- **Day Buttons**:
  - Green for Done
  - Red for Not Done
  - Gray for Skipped
  - Pale for unmarked
- **Hover Effects** – Subtle scaling for interactivity.
- **Delete Button** – Red and positioned at bottom-right for easy access but low distraction.

---

## How It Works

### Navigation Flow

#### 1. Add a New Habit
- Users type a habit name and click **Add**.
- Duplicates are prevented (case-insensitive).

#### 2. Track Daily Progress
- Each habit shows the past 7 days.
- Clicking the day’s button cycles through:
  - ✅ Done
  - ❌ Not Done
  - ➖ Skipped
  - ⭕ Clear (returns to empty)

#### 3. Reset for New Week
- Button is **only enabled** if every habit has logs for all 7 days.
- Hovering over the disabled button shows a tooltip explaining the requirement.
- Clicking **Reset** clears all logs.

#### 4. Delete Habit
- Each card has a **"Delete Habit"** button.
- Clicking it permanently removes the habit from the tracker.
