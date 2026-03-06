# 🤖 Private-PDF Brain: Context-Aware RAG System

[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Frontend-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Gemini](https://img.shields.io/badge/AI-Gemini_2.5_Flash-4285F4?style=flat-square&logo=googlegemini&logoColor=white)](https://ai.google.dev/)

A high-performance **Retrieval-Augmented Generation (RAG)** system built to transform static PDF documents into interactive, conversational intelligence. Unlike basic chat-with-pdf scripts, this system implements advanced query orchestration to ensure deep contextual accuracy across multiple turns of conversation.

---

## 🚀 Key Engineering Features

* **Custom Vector DB Engine**: Built a lightweight, persistent similarity search engine using **NumPy** for vectorized math and **SentenceTransformers** (`all-MiniLM-L6-v2`) for semantic embeddings.
* **Contextual Query Rewriting**: Solves the "Coreference Resolution" problem. It uses Gemini to rewrite ambiguous follow-up questions (e.g., *"What is his salary?"*) into standalone search queries (e.g., *"What is Tim Cook's salary?"*) before hitting the database.
* **Conversational Memory**: Implemented a `deque`-based sliding window. This preserves the last 10 exchanges of conversation, providing a seamless "chat" experience without bloating the LLM's context window.
* **In-Memory Stream Processing**: Optimized PDF ingestion using **PyMuPDF (Fitz)** to handle files as streams, minimizing disk latency and improving processing speed.
* **Reactive Frontend**: A modern **Streamlit** UI featuring real-time chat bubbles, file upload status, and a dedicated indexing sidebar.

---

## 🧠 System Architecture

The application operates through a structured three-stage pipeline:

1.  **Ingestion**: Documents are parsed, cleaned of noise, and split into overlapping chunks (500 characters with 50-character overlap) to ensure semantic boundaries aren't lost.
2.  **Retrieval**: Queries are embedded into the same vector space as the PDF chunks. We utilize **Cosine Similarity** to retrieve the top-K most relevant passages.
3.  **Synthesis**: A complex prompt is constructed combining the **Retrieved Context**, **Short-term Memory**, and the **Original User Intent** to generate a grounded response.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **LLM Engine** | Google Gemini 2.5 Flash |
| **Embeddings** | HuggingFace `all-MiniLM-L6-v2` |
| **API Framework** | FastAPI |
| **Frontend UI** | Streamlit |
| **Data Handling** | NumPy, PyMuPDF |

---

## 🔧 Installation & Setup

### 1. Clone & Navigate
```bash
git clone [https://github.com/YOUR_USERNAME/private-pdf-brain.git](https://github.com/YOUR_USERNAME/private-pdf-brain.git)
cd private-pdf-brain
```

### 2. Environment Configuration
Create a `.env` file in the root directory and add your API key:
```env
GEMINI_API_KEY=your_gemini_api_key_here
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch the System
You will need two separate terminal windows:

**Terminal 1 (The Brain - FastAPI Backend):**
```bash
fastapi dev main.py
```

**Terminal 2 (The Face - Streamlit UI):**
```bash
streamlit run app.py
```

---

## ⚠️ Challenges & Learnings

* **The "Pronoun" Trap**: Initially, the RAG search failed on follow-up questions because the database couldn't understand pronouns like "he" or "it." I overcame this by implementing a **Query Rewriting layer** that interprets the conversation history before searching the Vector DB.
* **State Management**: Transitioning from a global script to a FastAPI + Streamlit architecture required strict management of session states and thread-safe data handling.
* **Context Pollution**: Managing how much data to send to the LLM was a challenge. I implemented a sliding window for history to prevent "token drowning" and maintain high-speed responses.
