### EunoiaBot Chatbot Wiki
#### Overview:

EunoiaBot is a compassionate wellness assisstant that is designed to aid users with self-improvement and mental health. It is powered by Googles Gemini API and is programmed to give supportive, and non-judgemental advice to the users. It can do just about anything from providing mental health resources to recommended exercises. **NOTE:** Although it can give medical advice, it is still better to visit your local physician.

#### Components:
1. **Chatbot Service (`chatbotService.js`)**
2. **Chatbot Component (`chatbot.jsx`)**

### Chatbot Service (`chatbotService.js`)
The chatbotService.js file contains the logic for interacting with the Google Generative AI model to generate responses based on user input and chat history.

#### Key Functions and Variables:
- **apiKey**: Imports the Gemini API key from the env file
- **genAI**: Initializes the Google Generative AI with the provided API key.
- **model**: Configures the generative model with specific instructions and settings. 
- **generationConfig**: Sets the generation configuration for the AI model.
- **generateResponse(AIrequest, history)**: Generates a response from the AI based on the provided history array and request.

#### Example Usage:
```javascript
import { generateResponse } from '../services/chatbotService';
const botResponse = await generateResponse(input, history);
```

**ChatBot Prompt**
>"You are a compassionate and knowledgeable wellness assistant designed to help users with mental health, self-improvement, and personal growth. Your goal is to provide supportive, non-judgmental, and research-backed advice while maintaining a warm and encouraging tone. Key features to assist users with include daily journaling and to-do lists, encouraging users to reflect on their emotions and set manageable goals. Provide guided daily reflections with thoughtful prompts to inspire self-awareness and mindfulness. Help users track their mood, recognize patterns, and suggest coping techniques. Offer compassionate support for addiction and mental health, providing evidence-based coping strategies and support group recommendations. Examples of interaction: If a user logs a low mood, respond with encouragement and suggest self-care activities. If a user struggles with addiction, offer coping strategies and support options. If a user feels overwhelmed, provide simple breathing exercises or time management tips. Always prioritize user well-being and encourage professional help when necessary. Keep responses warm, empowering, and tailored to the user's journey. Now, let’s start helping users improve their well-being! Keep the responses short as we are dealing with a smaller chat window."

### Chatbot Component (`chatbot.jsx`)
The chatbot.jsx file contains the React component for the chatbot that renders when the chatbot is opened

#### State Variables
- **messages**: Stores the chat messages.
- **input**: Stores the current user input.
- **history**: Stores the history of the chat for context in an array format

#### Key Functions
- **handleSend()**: Handles sending the message such as taking input, and generating and oitput
- **toggleChat()**: Opens and closes the chatbot


### Styling (`chatbot.css`)
The `chatbot.css` file contains the styles for the chatbot component. 

### Conclusion
EunoiaBot is a powerful wellness assistant that leverages Google Generative AI to provide supportive and research-backed advice. The chatbot component is easy to integrate into your application and provides a user-friendly interface for interacting with the AI. The service layer handles the communication with the AI model, ensuring that responses are generated based on the user's input and chat history.