
## Overview
Users can submit reviews and feedback tickets for the Eunoia Hub app through the `UserTickets` component. User experiences and feature requests are recorded by this component, which also briefly saves them in state and shows visual feedback upon successful submission.

## Features
**Review Submission:** - Users are able to post reviews regarding their app experiences.
**Ticket Submission:** - Users can propose new features or report problems.
**Submission Messages:** - Following a successful submission, confirmation messages show up and then vanish after three seconds.
**State Management:** - Manages form inputs and submitted data using React `useState`.


## State Variables
- `review` (string): Holds the input for the current review.
- `ticket` (string): The current ticket input is stored in.
- `reviews` (array): Stores reviews that have been submitted.
- `tickets` (array): Stores tickets that have been submitted.
- `submissionMessage` (string): Shows feedback upon the submission of the form.

## Functions
### `handleReviewSubmit(e)`
- **Purpose:** Handles the review form submission.
- **Behavior:**
  1. Stops the form from submitting by default.
  2. Verifies that the review input is not blank.
  3. Appends the review to the array called "reviews."
  4. Makes the input field empty.
  5. Sends a message of confirmation.
  6. After three seconds, the message is cleared.

### `handleTicketSubmit(e)`
- **Purpose:** Handles the ticket form submission.
- **Behavior:**
  1. Stops the form from submitting by default.
  2. Verifies that the ticket entry is not blank.
  3. Appends the ticket to the array called `tickets`.
  4. Makes the input field empty.
  5. Sends a message of confirmation.
  6. After three seconds, the message is cleared.

## UI Elements
- **Title:** "User Reviews and Feedback"
- **Forms:**
  - "Leave a Review" form with a textarea and submit button.
  - "Submit a Ticket" form with a textarea and submit button.
- **Submission Message:** Displays feedback for successful form submission.

## Styling (UserTickets.css)
- `.usertickets-container`: Main wrapper.
- `.usertickets-title`: Page title.
- `.usertickets-form-section`: Layout for the forms.
- `.usertickets-form`: Form styling.
- `.usertickets-textarea`: Input field styling.
- `.usertickets-button`: Button styling.
- `.usertickets-submission-message`: Confirmation message styling.

## Future Enhancements
**Backend Integration:** Link forms to a database so they can be stored for later use.
**Error Messages:** Include validation comments for inputs that are empty.
**Ticket & Review Display:** Present submitted tickets and reviews straight on the page.
The option to clear input without submitting the form is known as "Form Reset."

## Related Files
- `UserTickets.jsx` (Component logic)
- `UserTickets.css` (Component styling)
