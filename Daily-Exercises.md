# Overview
The Daily Exercises component is a core feature of the EunoiaHub application, designed to guide users through a variety of wellness activities to support mental health and emotional well-being. It offers six distinct exercises: Box Breathing, Gratitude Journal, 5-4-3-2-1 Grounding, Self-Compassion Exercise, Trigger Identification, and Mindfulness Timer. Each exercise is interactive, with features like timers, input forms, and audio support, providing users with a structured and engaging experience. The component uses a custom hook (useDailyExercisesLogic) to manage state and logic, ensuring a seamless user experience. Users can start, pause, and complete exercises, with visual feedback and affirmations to encourage progress.

NOTE: While the Daily Exercises feature provides structured wellness activities, it is not a substitute for professional mental health support. Users are encouraged to consult a licensed professional for personalized guidance. 

# Components
## Daily Exercise service (DailyExercise.js)
The DailyExercise.js file contains the logic for managing the exercises, their state, and user interactions. It defines the exercises, triggers, prompts, and a custom hook to handle the functionality of the Daily Exercises page.
###  Key Functions and Variables
#### exercises
Defines the list of available exercises, including their type, duration, theme, and associated icons/images.
#### triggersList
Lists scenarios for the Trigger Identification exercise, each with a label and coping strategy.
#### selfCompassionPrompts
Provides prompts for the Self-Compassion Exercise to guide user reflections.
#### requiredGroundingCounts
Specifies the number of items needed for each step in the 5-4-3-2-1 Grounding exercise.
#### useDailyExercisesLogic()
A custom hook that manages state and logic for all exercises, handling timers, user inputs, and exercise progression.
#### startExercise(exercise)
Initializes a selected exercise, resetting state and setting up the timer.
#### goBack()
Returns the user to the exercise list, resetting the current exercise.
#### pauseExercise()
Pauses or resumes the current exercise, affecting timers and audio.
#### startBreathingExercise()
Starts the Box Breathing exercise, initiating the timer and phase transitions.
#### startMindfulnessTimer()
Starts the Mindfulness Timer, playing background music if enabled.

## Daily Exercises Component (DailyExercises.jsx)
The DailyExercises.jsx file contains the React component that renders the UI for selecting and interacting with wellness exercises.

### State Variables
#### selectedExercise
Tracks the currently selected exercise by its ID.
#### timeLeft
Monitors the remaining time for timed exercises like Box Breathing and Mindfulness Timer.
#### phase
Tracks the current phase of the Box Breathing exercise (inhale, hold, exhale).
#### paused
Indicates if the current exercise is paused.
#### gratitudeEntries
Stores user entries for the Gratitude Journal (up to 3).
#### groundingAnswers
Stores user responses for the 5-4-3-2-1 Grounding exercise.
#### selfCompassionAnswers
Stores user responses to self-compassion prompts.
#### triggers
Tracks selected triggers in the Trigger Identification exercise.
#### playMusic
Controls whether background music plays during the Mindfulness Timer.

### Key Functions
#### startExercise(exercise)
Starts a selected exercise, resetting relevant state.
#### goBack()
Returns to the exercise list, stopping the current exercise.
#### pauseExercise()
Pauses or resumes the current exercise.

# Audio Integration
The Mindfulness Timer uses an audio file (uplifting.mp3) for background music, controlled via an audio element. Ensure the file is correctly placed in the assets directory for proper playback.

# Conclusion
The Daily Exercises feature provides a robust set of wellness activities within the EunoiaHub application, supporting users in their mental health journey. With interactive exercises, timers, and audio support, it encourages daily mindfulness and self-care. The service layer ensures clean logic management, while the component delivers a user-friendly interface. Developers can extend this feature by adding new exercises or integrating additional media for enhanced user engagement