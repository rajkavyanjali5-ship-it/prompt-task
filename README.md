# Project Documentation: Persona-Driven Interview Assistant

## 📝 1. Overview
This project builds an automated, multi-turn **Job Interview Assistant** using Node.js and the official Google Gen AI SDK. The bot adopts a specific HR Manager persona, maintains conversation memory across multiple turns, and follows a strict chained-prompt sequence to interview a Software Engineer candidate.

---

## 🗺️ 2. Conversation Flow Diagram
The system follows a linear, sequential state machine logic to ensure all required questions are asked without letting the AI wander off-topic:

```text
  [ Start ] 
      │
      ▼
┌──────────────┐
│  Turn 0:     │ ➡️ Generates professional greeting
│  System Init │    Asks candidate for their name
└──────────────┘
      │
      ▼
┌──────────────┐
│  Turn 1:     │ ➡️ Reads candidate's name from memory
│  User Name   │    Asks for favorite programming language
└──────────────┘
      │
      ▼
┌──────────────┐
│  Turn 2:     │ ➡️ Validates skills profile context
│  User Skill  │    Asks behavior question about tight deadlines
└──────────────┘
      │
      ▼
┌──────────────┐
│  Turn 3:     │ ➡️ Finalizes script execution
│  Final Turn  │    Closes terminal input interface cleanly
└──────────────┘
      │
      ▼
   [ End ]
```

---

## 💬 3. Sample Conversation Log
This is a direct log showing the precise conversational interaction executed in the terminal environment:

* **Bot (Turn 0):** "Hello! Welcome to the interview. Could you please tell me your name?"
* **User:** "Kavyanjali raj"
* **Bot (Turn 1):** "Thank you, Kavyanjali. To start, could you tell me about your favorite programming language and why you enjoy working with it?"
* **User:** "JavaScript, because it lets me build everything from interactive websites to backend servers with Node.js."
* **Bot (Turn 2):** "How do you typically handle tight deadlines and ensure your work is completely effective under pressure?"
* **User:** "I break the project into small, daily goals and prioritize the most important tasks first to make sure the main features work."
* **Bot (Turn 3):** "Thank you for your time, Kavyanjali! We have all the information we need. The interview is now complete, and we will get back to you soon."

---

## 🛠️ 4. Architectural Implementation & Code Summary
The script utilizes `import { GoogleGenAI } from "@google/genai"` alongside `dotenv` to securely retrieve system configurations without hardcoding keys.

```javascript
// File: app04.js
import { GoogleGenAI } from "@google/genai";
import readline from "readline";
import "dotenv/config"; 

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });
const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
const askQuestion = (query) => new Promise((resolve) => rl.question(query, resolve));

const SYSTEM_INSTRUCTION = `
You are 'Interviewer Bot', a professional HR manager hiring for a software engineer position.
Your job is to ask exactly THREE questions, ONE AT A TIME. Do not ask them all at once.

Follow this strict conversation flow:
- Turn 1: Greet the candidate and ask for their name.
- Turn 2: Acknowledge their name, and ask about their favorite programming language.
- Turn 3: Acknowledge their language, and ask them how they handle tight deadlines.
- After they answer the 3rd question, thank them for their time and tell them the interview is over.
`;
```

---

## 📈 5. Evaluation and Improvement Strategies

### Challenge 1: Premature Question Dumping
**Problem:** In early testing versions, the LLM tended to dump all three interview questions at once into a massive paragraph.

**Mitigation:** Added strict structural restrictions inside the systemInstruction configuration layer specifying "ONE AT A TIME", forcing it to behave like a standard step-by-step assistant.

### Challenge 2: Synchronous Blocking & State Synchronization
**Problem:** The application initial design experienced an out-of-order execution loop where the input prompt interface blocked future bot output turns.

**Mitigation:** Restructured the runtime for loop logic to isolate the greeting response (Turn 0) from the remaining interactive data array iterations (turns 1 to 3).