# 🤖 AI Document Assistant – Alexa 2.0

An AI-powered Document Assistant built using Python, Streamlit, LangChain, HuggingFace Embeddings, ChromaDB, and Google Gemini.

This application allows users to upload a document in PDF format and interact with it through natural language questions using Retrieval-Augmented Generation (RAG).

## 🚀 Live Demo

**Try the application:** [AI Resume Assistant – Alexa 2.0](https://pavankumarnambaru65-ux-resume-chatbot-app-ai6dej.streamlit.app/)

## ✨ Features

- 📄 Upload document in PDF format
- 📝 Extract text from PDF documents
- ✂️ Split documents into manageable text chunks
- 🧠 Generate semantic embeddings using HuggingFace
- 🗄️ Store embeddings in ChromaDB
- 🔍 Retrieve relevant information using semantic search
- 🤖 Generate contextual answers using Google Gemini
- 💬 Interactive Streamlit chat interface

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Streamlit | Web application framework |
| LangChain | RAG pipeline orchestration |
| HuggingFace | Text embeddings |
| Sentence Transformers | Embedding model support |
| ChromaDB | Vector database |
| Google Gemini | LLM for answer generation |
| PyPDF | PDF text extraction |

## 🏗️ RAG Architecture

```text
             Resume PDF
                 |
                 v
          PDF Text Extraction
                 |
                 v
             Text Chunking
                 |
                 v
        HuggingFace Embeddings
                 |
                 v
         ChromaDB Vector Store
                 |
                 v
          Semantic Retrieval
                 |
                 v
          Google Gemini LLM
                 |
                 v
          AI Generated Answer
                 |
                 v
             Streamlit UI
```

## ⚙️ Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/pavankumarnambaru65-ux/Resume-Chatbot.git
```

### 2. Navigate to the project

```bash
cd Resume-Chatbot
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

**macOS/Linux:**

```bash
source venv/bin/activate
```

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Configure API Key

Create a folder named `.streamlit` in the project root.

Inside it, create `secrets.toml`:

```toml
GOOGLE_API_KEY = "YOUR_GOOGLE_GEMINI_API_KEY"
```

Never upload your actual API key to GitHub.

### 7. Run the application

```bash
streamlit run app.py
```

Open the application at:

`http://localhost:8501`

## 💬 Sample Questions

Try asking questions such as:

- What are my technical skills?
- Summarize my resume.
- What projects have I worked on?
- How many years of experience do I have?
- What certifications do I have?
- Which programming languages do I know?
- What tools have I worked with?
- Tell me about my work experience.

## ☁️ Deployment

The application is deployed using **Streamlit Community Cloud**.

- Source code: GitHub
- Hosting: Streamlit Community Cloud
- API key management: Streamlit Secrets

## 👨‍💻 Author

**Pavan Kumar**

- GitHub: https://github.com/pavankumarnambaru65-ux
- LinkedIn: https://www.linkedin.com/in/pavan-nambaru-plsqldeveloper/

## 📄 License

This project is licensed under the MIT License.

---

⭐ If you find this project useful, consider giving the repository a star!
