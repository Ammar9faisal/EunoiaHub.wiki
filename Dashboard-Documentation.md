# Overview

The Dashboard page serves as the main hub for users, offering a distinct experience with unique features such as dynamic daily quotes, mindful check-in,  AI powered wellness bot, and user statistics. The page is built using React, styled with CSS, and it leverages Recharts for data visualization.

## Features

### 1. Sidebar Navigation

Component: `Sidebar.jsx`

Purpose: Provide navigation to different sections of the wellness app.

Behavior: Uses: `useNavigate` and `useState` for active state of icon selection

### 2. Welcome Message

Displays `Welcome back {username}!`

Data source for username: `stubData.userProfile.username`

### 3. Daily Inspirational Quote

Source: `quotesList.js` (array of quote objects)

Behavior: Randomly selects and displays a quote on page load using `useEffect`.

### 4. Mindful Check-in Chart

Library: Recharts

Data source: `stubData.wellnessIndexDaily.data`

Visualizes: Daily Wellness Index as a line chart with custom X/Y axes.

### 5. Interactive Dashboard Cards

Mindful Check-in: Redirects to `/survey`.

Wellness Bot: Toggles the chatbot visibility

Styling: Hover effects via CSS (defined in `dashboard.css`).

### 6. Chatbot Integration

Component: `ChatBot.jsx`

Toggle: Controlled by `toggleChat` function.

Components & Code Structure

## Main Files:

`dashboard.jsx`: Core logic and UI structure for the dashboard

`dashboard.css`: Flexbox and grid-based styling

`quotesList.js`: Stores an array of objects `{ quote, author, date }`.

`stubdata.js`: Mock data for user profile and wellness metrics.

## Component Breakdown:

### DashboardCard Component

Purpose: Reusable card for interactive sections on the Dashboard.

Example:
```javascript
<DashboardCard
  title="Mindful Check-in"
  description="Complete your daily check-in now"
  image={mindfulPic}
  bgColor="dashboard-card"
  onClick={() => navigate('/survey')}
/>```

### Badge

Purpose: Display achievements/motivational icons

Layout:
```javascript
function Badge({ icon, color }) {
}
```

### Header

Purpose: Top bar with search and user actions.

Components: `Search, Bell, User icons from lucide-react`.

### Navigation/Routing:

Library: React Router (`useNavigate` hook)

Examples:
```javascript
onClick={() => navigate('/survey')}  // Redirects to the survey page
onClick={() => toggleChat()}  // Opens chatbot
```
### Technologies Used

React: UI development.

CSS: Custom styling and grid.

Recharts: Data visualization (`LineChart`, `Line`, `XAxis`, `YAxis`).

React Router: Navigation between pages.

Lucide-React: Icons (`Rocket`, `Brain`, `Bot`).