# NextAI – AI Chat with PDF Support

An AI-powered full-stack web application that allows users to chat with an LLM and upload PDFs for question answering.

---

## Features

* Chat with an AI assistant powered by OpenAI API
* Upload PDF documents and extract content
* Ask questions based on uploaded documents
* Real-time interaction with a responsive UI
* Full-stack architecture (React + Node.js)

---

## Tech Stack

### Frontend

* React (Create React App)
* JavaScript (ES6+)
* Axios

### Backend

* Node.js
* Express.js
* OpenAI API
* PDF parsing libraries

---

## Project Structure

```
NextAI/
│
├── src/                # React frontend
│   ├── components/
│   │   ├── ChatComponent.js
│   │   ├── PdfUploader.js
│   │   └── RenderQA.js
│   └── App.js
│
├── server/             # Backend (Node.js + Express)
│   ├── server.js
│   ├── chat.js
│   └── package.json
│
├── .env.example
├── package.json
└── README.md
```

---

## Setup Instructions

### 1. Clone the repository

```
git clone https://github.com/yixunli-dev/NextAI.git
cd NextAI
```

---

### 2. Install dependencies

#### Frontend

```
npm install
```

#### Backend

```
cd server
npm install
cd ..
```

---

### 3. Environment Variables

Create a `.env` file in the root directory:

```
REACT_APP_DOMAIN=http://localhost:5001
```

Create a `.env` file inside `/server`:

```
OPENAI_API_KEY=your_openai_api_key
```

---

### 4. Run the application

#### Start backend

```
cd server
node server.js
```

#### Start frontend

```
npm start
```

---

## How It Works

1. User uploads a PDF file
2. Backend parses and extracts text
3. User asks a question
4. Backend sends prompt + context to OpenAI
5. AI generates response and returns to frontend

---

## API Overview

### POST /chat

* Input: user message
* Output: AI response

### POST /upload

* Input: PDF file
* Output: extracted content

---

## Future Improvements

* Add vector database (e.g., Pinecone / FAISS)
* Implement chunking + embeddings for better retrieval
* Support multi-document querying
* Add authentication system
* Deploy to cloud (AWS / GCP)

---

## Author

Yixun Li
Northeastern University – Computer Science

---
