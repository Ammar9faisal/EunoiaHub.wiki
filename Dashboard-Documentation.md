# Overview

The Dashboard page serves as the main hub for users, offering a personalized experience with various features such as a daily quote, mindful check-in, wellness bot, and user statistics. The page is designed using React, styled with CSS, and integrated with Recharts for data visualization.

## Features

### 1. Sidebar Navigation

Implemented as a separate component (Sidebar.jsx).

Provides access to different sections of the wellness application.

### 2. Welcome Message

Dynamically displays a personalized greeting: Welcome back, {username}!.

Username is fetched from stubData.userProfile.username.

### 3. Daily Inspirational Quote

Quotes are imported from quotesList.js.

A random quote is displayed each time the page loads.

### 4. Mindful Check-in Chart

Uses Recharts to visualize the Daily Wellness Index.

Data sourced from stubData.wellnessIndexDaily.data.

Displays user progress over time.

### 5. Interactive Dashboard Cards

Mindful Check-in: Redirects the user to the survey page.

Wellness Bot: Toggles an interactive chatbot for guidance.

Cards are styled with interactive hover effects.

### 6. Chatbot Integration

The chatbot is embedded in the dashboard as ChatBot.jsx.

Users can toggle it using a button (toggleChat function).

Components & Code Structure

## Main Files:

dashboard.jsx: Contains the main logic and UI structure.

dashboard.css: Styles the dashboard with flexbox and grid layouts.

quotesList.js: Stores an array of inspirational quotes.

stubdata.js: Mock data for user profile and wellness tracking.

## Component Breakdown:

### DashboardCard Component

Used to create interactive sections in the dashboard.

function DashboardCard({ title, description, image, bgColor, onClick }) 

### Badge Component

Displays achievements and motivational elements.

function Badge({ icon, color }) {
  return (
    <div className={`badge ${color}`}>
      {typeof icon === 'string' ? <span className="text-xl font-semibold">{icon}</span> : icon}
    </div>
  );
}

### Navigation & Routing

Implemented with React Router (useNavigate hook).

Navigation examples:

onClick={() => navigate('/survey')}  // Redirects to the survey page
onClick={() => toggleChat()}  // Opens chatbot

### Technologies Used

React for UI development.

CSS for styling.

Recharts for data visualization.

React Router for navigation.

Lucide-React icons for UI enhancements.