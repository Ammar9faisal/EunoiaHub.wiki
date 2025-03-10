# Vision Board Component

## Overview
The `VisionBoard` component allows users to create a **personalized vision board** where they can add notes/upload images to visualize their goals. The data persists using `localStorage`, ensuring that all notes and images remain saved across sessions. The component is built using **React** and styled with **CSS**.

---

## Features
1. **Sidebar Navigation**  
    **Component:** `Sidebar.jsx`
    **Purpose:** Provides navigation to different sections of the app.
    **Behavior:** Uses `useNavigate` for routing and `useState` for active state management.

2. **Adding & Deleting Notes**  
     **Data Storage:** Notes are stored in `localStorage`.
     **Adding Notes:** Users can input text and save it as a sticky note.
     **Deleting Notes:** Users can remove individual notes by clicking a ✔ button.

3. **Image Uploading & Management**  
     **File Handling:** Users can upload images to personalize their board.
     **Compression:** Images are automatically compressed before storage.
     **Storage:** Images persist using `localStorage`.
     **Removing Images:** Users can delete individual uploaded images.

4. **Responsive UI with Sticky Notes Layout**  
     **Styled using CSS** for a user-friendly, grid-based structure.
     **Interactive design** with hover effects and smooth transitions.

---

## Components & Code Structure

### **Main Files:**
- **`visionboard.jsx`** - Handles the UI structure and logic for the vision board.
- **`visionboard.css`** - Defines styling for sticky notes, layout, and buttons.

### **Component Breakdown**
#### **VisionBoard Component (`visionboard.jsx`)**

##### **State Management**
- `notes`: Stores vision board text entries.
- `images`: Stores uploaded images.
- `newNote`: Manages user input for adding a new note.

##### **Local Storage Handling**
```javascript
useEffect(() => {
  localStorage.setItem("visionBoard", JSON.stringify(notes));
}, [notes]);

useEffect(() => {
  localStorage.setItem("visionBoardImages", JSON.stringify(images));
}, [images]);
```
## Deleting notes
```javascript
const deleteNote = (index) => {
  const updatedNotes = notes.filter((_, i) => i !== index);
  setNotes(updatedNotes);
};
```

### Technologies Used

React: UI development.

CSS: Custom styling and grid layout.

LocalStorage: Persistent data storage.

FileReader API: Handles image uploads.