#  VibeCode AI

A smart AI chat application that responds based on **user mood and selected personality**.  
This app analyzes the tone of the user's message and generates responses with different “vibes” like Coach, Therapist, Buddy, or Neutral.

---

##  Features

-  **Tone Detection (AI-like logic)**
  - Detects emotions like:
    -  Sad
    -  Happy
    -  Angry
    -  Stressed
    -  Confused
    -  Motivated

-  **Personality Modes**
  - Therapist 
  - Coach 
  - Buddy 
  - Neutral 

-  **Dynamic AI Responses**
  - Uses Groq API (LLaMA 3.1 model)
  - Combines personality + mood context

-  **Chat Interface**
  - Real-time responses
  - Clean UI with Tailwind CSS

---

##  Tech Stack

- React (Vite)
- Tailwind CSS
- Groq API 
- JavaScript 

---

##  Project Structure
src/
│
├── App.jsx
├── main.jsx
└── index.css


---

##  How It Works

1. User types a message
2. App detects emotional tone using regex
3. User selects a personality mode
4. App sends request to Groq API
5. AI responds based on:
   - Selected personality
   - Detected mood
6. Response is displayed in UI

---

##  Environment Setup

Create a `.env` file in root:

VITE_API_KEY=your_groq_api_key


---

## Run Locally

```bash
npm install
npm run dev