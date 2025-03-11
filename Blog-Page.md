## Overview

The Blog Page provides users with a dedicated space to read monthly blog posts. It dynamically fetches blog posts from a JSON file, allowing users to access both the latest post and previous entries.

The page is built using React, styled with CSS, and features an interactive UI for seamless navigation between blog posts.

## Features

### 1. Sidebar Navigation

**Component**: Sidebar.jsx  
**Purpose**: Allows users to navigate between different sections of the wellness app, including the Blog Page.  
**Behavior**: Uses `useNavigate` and `useState` to manage active icon selection.

Example:

```javascript
<button 
  className={`sidebar-button ${activeButton === 'blog' ? 'sidebar-button-active' : ''}`} 
  onClick={() => handleButtonClick('blog') || navigate("/blog")}
>
  <Logs className="sidebar-icon" color="white"/> 
</button>
```
### 2. Latest Blog Post

Feature: Displays the most recent blog post on page load.
Data Source: BlogPosts.json (array of { title, date, content } objects).
Behavior: Uses useEffect to fetch blog data and set the latest post as default.

Example:

```useEffect(() => {
  fetch("/BlogPosts.json")
    .then((response) => response.json())
    .then((data) => {
      setPosts(data);
      setSelectedPost(data[0]); // Default to the latest post
    })
    .catch((error) => console.error("Error fetching posts:", error));
}, []);
```

### 3. Previous Blog Posts List

Feature: Displays a list of previous blog posts that users can select.
Behavior: Clicking on a post updates the displayed content.

Example:

```<ul>
  {posts.slice(1).map((post, index) => (
    <li key={index} onClick={() => setSelectedPost(post)}>
      {post.title} - {post.date}
    </li>
  ))}
</ul>```

"View Latest Post" Button
Feature: If a user is viewing an older blog post, a button appears to navigate back to the latest post.
Behavior: Clicking the button updates the displayed post to the newest entry.

Example:

```{selectedPost && selectedPost !== posts[0] && (
  <button className="latest-post-btn" onClick={() => setSelectedPost(posts[0])}>
    View Latest Post
  </button>
)}
```

### 4. Components & Code Structure
Main Files:

    BlogPage.jsx → Handles blog fetching and UI rendering.
    BlogPost.jsx → Displays the selected blog post content.
    BlogStyle.css → CSS styles for blog layout and elements.
    BlogPosts.json → Stores blog post data (array format).

BlogPost Component

Purpose: Displays the content of a single blog post.

Example:

```const BlogPost = ({ post }) => (
  <div className="blog-post">
    <h2>{post.title}</h2>
    <p>{post.date}</p>
    <p>{post.content}</p>
  </div>
);
```

### 5. Sidebar Integration

Purpose: Enables navigation to the blog page.

Example:

```import Sidebar from '../components/Sidebar.jsx';

<div className="blog-container">
  <Sidebar />
  <div className="blog-content">
    <h1>Monthly Blog</h1>
  </div>
</div>
```

### 6. Navigation/Routing

Library Used: React Router (useNavigate hook).

Examples:

```onClick={() => navigate('/blog')}  // Redirects to the Blog Page
onClick={() => setSelectedPost(post)}  // Loads a specific blog post
```

### 7. Technologies Used

   React → UI development
   CSS → Custom styling and grid layout
   React Router → Navigation between pages
   Lucide-React → Icons for the sidebar