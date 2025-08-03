# STAN Internship Challenge: Human-Like Conversational Chatbot

This repository contains the submission for the Round 1 assignment of the STAN Internship Challenge. It is a human-like conversational chatbot agent designed with empathy, memory, and contextual awareness.

## Architecture Overview

The application is built around a robust and modular architecture designed for scalability and maintainability. The core flow is as follows:

1.  A user sends a message to a **FastAPI** endpoint.
2.  The Core Logic retrieves relevant context from the **Memory System**.
3.  The Memory System uses **MongoDB** for long-term chat history and **ChromaDB** for semantic memory recall.
4.  A carefully engineered prompt containing the persona, rules, and retrieved context is sent to the **Google Gemini Pro LLM**.
5.  The LLM's response is received and sent back to the user.
6.  The new interaction is saved to both MongoDB and ChromaDB to enhance future conversations.

## Technology Stack

*   **Backend Framework:** FastAPI
*   **Language:** Python
*   **Large Language Model (LLM):** Google Gemini Pro
*   **Chat History Database:** MongoDB Atlas
*   **Semantic Vector Database:** ChromaDB (Local/Persistent)
*   **Configuration:** Python-dotenv

## Setup and Local Installation

Follow these steps to run the project locally.

### 1. Clone the Repository
```bash
git clone https://github.com/YourUsername/stan-chatbot-challenge.git
cd stan-chatbot-challenge          

# .env file
GOOGLE_API_KEY="YOUR_GOOGLE_API_KEY"
MONGO_URI="YOUR_MONGODB_CONNECTION_STRING"```

### 3. Install Dependencies
It is recommended to use a Python virtual environment.
```bash
# Create and activate a virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate # On Windows: venv\Scripts\activate

# Install required packages
pip install -r requirements.txt

uvicorn main:app --reload

curl -X POST "http://127.0.0.1:8000/chat" \
-H "Content-Type: application/json" \
-d '{"user_id": "user_001", "message": "Hello, how are you?"}'


#### **Step 3: Create `requirements.txt` and `.env.example`**

1.  **`requirements.txt`**: In your terminal (with the `venv` active), run this command. It automatically generates a list of all the packages your project needs.
    ```bash
    pip freeze > requirements.txt
    ```
2.  **`.env.example`**: Create a file named `.env.example`. This file is a template that shows what variables are needed. **It contains no secrets.**
    ```
    # .env.example
    GOOGLE_API_KEY="YOUR_GOOGLE_API_KEY"
    MONGO_URI="YOUR_MONGODB_CONNECTION_STRING"
    ```

---

### **Part 3: The Architecture Document (PDF)**

This document explains *how* your chatbot works.

#### **Step 1: Choose a Tool**

Use any simple document editor like **Google Docs** or **Microsoft Word**. When you're done, save it as a PDF.

#### **Step 2: Create a Diagram (Page 1)**

1.  Use a free online tool like [draw.io (diagrams.net)](https://app.diagrams.net/) or even PowerPoint/Google Slides.
2.  Create a simple flowchart showing the data flow:
    `[User] -> [FastAPI Server] -> [Memory Manager] -> [MongoDB Atlas (History) & ChromaDB (Memories)] -> [LLM Service (Gemini)] -> [FastAPI Server] -> [User]`
3.  Take a screenshot or export this diagram and place it on the first page of your document.

#### **Step 3: Write the Explanation (Page 2)**

Write a few paragraphs explaining how your design meets the requirements. Use these headings:

*   **Context Handling:** "Context is managed through a dual-memory system. Short-term context is maintained by retrieving the last 10 messages from the MongoDB chat history. Long-term context is achieved by querying a ChromaDB vector store for semantically similar past interactions, allowing the chatbot to recall concepts, not just recent messages."
*   **Memory Strategy:** "The memory is split into two components. A MongoDB collection stores the full, chronological chat history for each user, providing a perfect record. A separate ChromaDB collection per user stores embeddings of key conversational snippets. This allows for efficient, semantic searching of past memories without needing to feed the entire chat history to the LLM."
*   **Emotional Tone & Scalability:** "The chatbot's emotional tone and personality are defined in a system prompt sent to the Gemini LLM. This prompt instructs the AI on how to behave and adapt. The architecture is designed for scalability; since it's a stateless API and MongoDB Atlas is a managed service, the system can handle many users."
*   **Tools and Justification:** "FastAPI was chosen for its high performance and ease of use. MongoDB Atlas was selected for its flexible and scalable document storage, perfect for chat histories. ChromaDB was used for its simplicity and efficiency in running locally for semantic vector search, minimizing costs."

---

### **Part 4: The Mandatory Video Sample**

This is your chance to shine. Keep it concise (2-5 minutes).

#### **Step 1: Choose a Recorder**

*   **Loom:** The easiest. It's free, records your screen and voice, and instantly gives you a shareable link.
*   **OBS Studio:** Free and powerful, but has a steeper learning curve.
*   **QuickTime Player (macOS):** Has a built-in screen recorder.

#### **Step 2: Plan and Rehearse Your Script**

Have your code editor and terminal visible. Practice once!

*   **(0:00 - 0:20) Introduction:** "Hello, this is [Your Name] with my submission for the STAN Internship Challenge. I've built a conversational chatbot named Kai. Let's demonstrate its key features."
*   **(0:20 - 1:30) Demo 1: Long-Term Memory & Personality:** Start a conversation. "Let's say my favorite animal is a red panda." Then, after a few messages, ask "Do you remember what my favorite animal is?". Then ask "Are you an AI?". Show the bot's in-character response.
*   **(1:30 - 2:30) Demo 2: Tone Shifting:** Start with an excited message. "I'm so happy today, the weather is beautiful!". Then, send a sad one. "But I'm also a bit sad because my favorite show just ended." Narrate how the bot's tone changes from cheerful to supportive.
*   **(2:30 - 3:00) Proof of Backend:** Briefly show your MongoDB Atlas dashboard, refreshing the `users` collection to show the new chat history being saved in real-time. This is a very impressive touch.
*   **(3:00+) Conclusion:** "Thank you for watching. This demonstrates the chatbot's memory, personality, and contextual awareness."

---

### **Part 5: The Final Submission**

This is the final checklist.

1.  **Update `.gitignore`**: Make sure your `.gitignore` file contains `venv/`, `__pycache__/`, and `.env`.
2.  **Push to GitHub**:
    *   `git add .`
    *   `git commit -m "Final submission: Add documentation and test script"`
    *   `git push`


