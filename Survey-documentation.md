Survey class documentation:

The Survey component provides an interactive wellness check-in for users. It is related to user story-Daily Questions. It allows users to rate their daily happiness on a scale from 1 to 10 and track their mental well-being over time. The component manages user responses, progress tracking, and navigation between different survey pages.

Key Files:
• Survey.jxs = Main survey component
• Survey.css = Style sheet for survey UI
• /services/surveyService.js = handles the logic for survey and navigation functions
• /stubdata.js = stores temporary data for testing
• ../assets/Purple.png = Background image for survey
Component Breakdown:
-State Variables
* currentPage: Tracks the current step in the survey (0 = intro, 1-7 = questions, 8 = completion page).
* responses: Stores user-selected answers in an object format {questionNumber: rating}.
* showWarning: Displays a warning message when no answer is selected before proceeding.
-Functions 
* handleNext(currentPage, responses, setResponses, setCurrentPage, navigate)
Moves to the next survey question or the completion page. Checks if a response is selected before proceeding. If the last question is reached, it finalizes the survey.
* handleBack(currentPage, setCurrentPage)
Moves back to the previous question. Only available from question 2 onward.
* handleNumberClick(value, currentPage, responses, setResponses)
Saves the user’s selected rating for a question. Updates the responses state.
* happinessIndex(responses)
Calculates the average score of the user’s responses. Determines a message based on the score (happy, neutral, or sad).
* renderProgressBar()
Displays a progress bar with 7 steps representing each question. Highlights the current question in the survey.
* renderScale()
Displays a 1-10 scale for users to select a response. Includes emojis to visually represent the rating spectrum.

-Logic
* Progress Bar
Displays progress across the 7 survey questions. Highlights the current question with an active-dash style.
* Survey Scale
Provides a numerical 1-10 rating scale with corresponding background colors. Displays emojis at key points (1, 5, and 10) for visual representation.
* Navigation
handleNext: Moves to the next question or completes the survey if on the last page.
handleBack: Returns to the previous question.
handleNumberClick: Saves the user’s selected response and updates state.
* Completion Logic
Uses the happinessIndex function to calculate the average response. Updates stubData.wellnessIndexDaily.isCompleted to track survey completion status. Displays feedback messages based on the average rating:
≤ 5: Encourages self-care and seeking support.
6-7: Neutral response, encouraging continuation.
≥ 8: Positive reinforcement for good well-being.

Usage
1. The user starts at the welcome page (currentPage === 0).
2. They progress through 7 questions and selecting ratings.
3. Upon completing the survey, an average happiness index is calculated.
4. The completion page provides feedback based on the user’s average score.
5. The user can navigate to the dashboard after completing the survey.


