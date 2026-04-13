# 📄 RAG-Powered PDF Question Answering System

A production-ready **Retrieval-Augmented Generation (RAG)** application that enables natural language querying over PDF documents. Built with LangChain, FAISS, Hugging Face embeddings, and Groq's LLM for fast, context-grounded responses.

---

## 🚀 Features

- ✅ **Document Ingestion**: Loads and parses PDF files efficiently
- ✅ **Smart Chunking**: Recursive text splitting with configurable size & overlap
- ✅ **Semantic Search**: FAISS vector database for fast similarity retrieval
- ✅ **Local Persistence**: Vector store saved locally for zero-recomputation on restart
- ✅ **Context-Aware QA**: LLM answers strictly based on retrieved document context
- ✅ **Interactive CLI**: Real-time query loop for seamless testing

---

## Pipeline Breakdown:

- **Load & Split**: PDF is chunked into 500-token segments with 50-token overlap to preserve context.
- **Embed & Store**: Chunks are converted to 384-dim vectors using all-MiniLM-L6-v2 and indexed in FAISS.
- **Retrieve**: Top-4 semantically relevant chunks are fetched per query.
- **Generate**: Retrieved context + user query are injected into a strict prompt, ensuring grounded, hallucination-free responses.

## 🛠️ Setup & Installation

Follow these steps to configure and run the project locally:

### 1. Prerequisites
- Python `3.8` or higher
- A valid Groq API key ([Get one here](https://console.groq.com))
- A target PDF document (default: `aiml.pdf`)

### 2. Clone the Repository
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```
### 3.Create & Activate a Virtual Environment
```bash

// for create

python -m venv venv 
```
```bash

 // for activate

# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```
### 5. Configure Environment Variables
- Create a .env file in the project root and add your Groq API key:
  ```bash
  GROQ_API_KEY=your_groq_api_key_here
  ```
### 6. Prepare the Document
- Place your target PDF in the project root directory. Ensure the filename matches the loader path in main.py (default: aiml.pdf).

 ### 7. Run the Application
 ```bash
python main.py
```

Type your question or exit to close the session.
 

  

  




    
