# Overview

The **Message in a Bottle** page allows users to write messages, "send" them in a digital bottle, and then unlock them after 30 days. Users can add multiple messages, set a 30-day timer, and return to read their messages once the time has passed.

Built with React, this feature includes dynamic state handling with hooks and uses the local storage API to persist data across page reloads. The user interface also integrates a countdown and an interactive button to "open" the bottle when the time is up.

# Features

## 1. Message Input

**Purpose**: Allows users to write and submit messages to be stored in the bottle.  
**Behavior**: The input field accepts user messages and the "Add Message" button adds them to the list. Users can add multiple messages, which are displayed in a list.

Example:

```javascript
<input
  type="text"
  className="message-bottle-input"
  value={state.input}
  onChange={(e) => setState({ ...state, input: e.target.value })}
  placeholder="Write your message..."
/>
<button className="message-bottle-button" onClick={addMessage}>Add Message</button>
```
# 2. Send the Bottle

**Purpose**: Users can "send" the bottle by storing the messages and setting an unlock time.  
**Behavior**: Clicking "Send Bottle" stores the messages in local storage and sets the unlock date 30 days from the current time. It then initiates a countdown to the unlock time.

## Example:

```javascript
const sendBottle = () => {
  if (state.messages.length === 0) return;

  const unlockTime = new Date();
  unlockTime.setDate(unlockTime.getDate() + 30); // 30 days from now

  localStorage.setItem("messageBottle", JSON.stringify({
    messages: state.messages,
    unlockDate: unlockTime,
  }));

  setState({ ...state, unlockDate: unlockTime, sent: true });
  updateCountdown(unlockTime);
};
```

# 3. Countdown Timer

**Purpose**: Displays a countdown until the bottle can be opened.  
**Behavior**: Uses setInterval to update the time left every second and shows the remaining days, hours, minutes, and seconds until the unlock date.

## Example:

```javascript
const updateCountdown = (date) => {
  const now = new Date();
  const diff = date - now;
  if (diff <= 0) {
    setTimeLeft(null);
  } else {
    setTimeLeft({
      days: Math.floor(diff / (1000 * 60 * 60 * 24)),
      hours: Math.floor((diff / (1000 * 60 * 60)) % 24),
      minutes: Math.floor((diff / (1000 * 60)) % 60),
      seconds: Math.floor((diff / 1000) % 60),
    });
  }
};
```

# 4. Unlock the Bottle

**Purpose**: After 30 days, the user can open the bottle and view their saved messages.  
**Behavior**: Once the unlock date is reached, users can click an "Open Bottle" button to view the messages stored in the bottle.

# 5. Reset Bottle

**Purpose**: Allows users to reset the bottle, clear the saved messages, and start over.  
**Behavior**: Clicking "Make Another Message" will clear the bottle and reset the input state.

# 7. Technologies Used

- **React**: UI development and dynamic state handling.
- **CSS**: Custom styling for bottle, input fields, countdown, and buttons.
- **LocalStorage API**: Storing messages and unlock date persistently across page reloads.
- **JavaScript (setInterval)**: For countdown functionality to track time left until the bottle can be opened.
