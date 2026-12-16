# rag-document-qa

A clean portfolio demo of retrieval-augmented generation (RAG) for document question answering, built with LangChain, vector search, and FastAPI. This is a demo project and contains no employer or proprietary code.

## Architecture

1. Documents are loaded and split into chunks.
2. Chunks are embedded and stored in a vector database for semantic search.
3. A user question is embedded and matched against the most relevant chunks.
4. LangChain builds a grounded prompt from the retrieved context.
5. The language model answers through a FastAPI endpoint, with source chunks returned for transparency.

## Features

- Document ingestion and chunking
- Embedding-based vector search over document content
- Grounded answers with retrieved source context
- FastAPI endpoints for uploading documents and asking questions
- Clear separation between ingestion, retrieval, and generation steps

## Tech Stack

- Python
- LangChain
- Vector databases / vector search
- FastAPI
- LLMs and embeddings

## How to Run

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Then open the FastAPI docs at `http://127.0.0.1:8000/docs`, upload a document, and ask questions about it.
