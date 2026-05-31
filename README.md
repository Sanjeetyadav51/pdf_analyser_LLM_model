# PDF Analyser — LLM-Powered RAG App

A Streamlit app that lets you upload any PDF and chat with it using Retrieval-Augmented Generation (RAG). Powered by Groq's fast inference API and ChromaDB for vector storage.

## Features

- Upload any PDF and ask questions about its content
- Fast responses via Groq LPU inference
- Semantic search using ChromaDB vector store
- Clean Streamlit UI — no frontend setup needed

## Tech Stack

| Layer | Tool |
|---|---|
| Frontend | Streamlit |
| LLM | Groq API |
| Vector Store | ChromaDB |
| Embeddings | (your embedding model) |
| Language | Python |

## Getting Started

**1. Clone the repo**
```bash
git clone https://github.com/Sanjeetyadav51/pdf_analyser_LLM_model.git
cd pdf_analyser_LLM_model
```

**2. Create and activate a virtual environment**
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Set up environment variables**

Create a `.env` file in the root directory:
```
GROQ_API_KEY=your_groq_api_key_here
```

Get your free API key at [console.groq.com](https://console.groq.com)

**5. Run the app**
```bash
streamlit run app.py
```

## Usage

1. Upload a PDF using the sidebar
2. Wait for the document to be indexed
3. Ask questions in the chat input
4. Get answers grounded in your document

## Project Structure

```
pdf_analyser_LLM_model/
├── app.py               # Streamlit frontend
├── rag_utility.py       # RAG pipeline logic
├── requirements.txt
├── .env                 # API keys (never commit this)
└── .gitignore
```

## Notes

- The `.env` file is gitignored — never commit your API keys
- Vector store (`doc_vectorstore/`) is local and regenerated on each upload
- Tested with the *Attention Is All You Need* paper as a sample PDF
