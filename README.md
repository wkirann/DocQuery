# DocQuery: Local RAG Document Assistant

Ask questions about a PDF and get answers from a language model running on your own machine, with the retrieved passages shown alongside each answer. No paid APIs, and documents are not sent to a cloud service.

![Workspace](screenshots/workspace.png)

## Features

- Upload a PDF and chat with it
- View the context segments used for each answer
- Summarize a document or generate suggested questions
- Choose any locally installed Ollama model and set how many chunks are retrieved
- Export conversations as Markdown or text
- Light and dark themes

| Overview | Settings |
|---|---|
| ![Overview](screenshots/overview.png) | ![Settings](screenshots/settings.png) |

## How it works

```mermaid
flowchart LR
    A[PDF] --> B[Extract text<br>PyMuPDF] --> C[Chunk<br>300 chars, 50 overlap] --> D[Embed<br>all-MiniLM-L6-v2] --> E[(FAISS index)]
    Q[Question] --> F[Embed] --> E
    E --> G[Top-k chunks] --> H[Ollama LLM] --> I[Answer + sources]
```

## Tech stack

Python, Flask, HTML/CSS/JavaScript, FAISS, Sentence Transformers, PyMuPDF, Ollama

## Getting started

You need Python 3.10+ and [Ollama](https://ollama.com).

```bash
git clone https://github.com/wkirann/DocQuery.git
cd DocQuery
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
ollama pull llama3.1:8b
python app.py
```

Open http://127.0.0.1:5000. The first run downloads the embedding model, so it needs an internet connection.

## Project structure

| Path | Purpose |
|---|---|
| `app.py` | Flask routes and session storage |
| `pdf_utils.py` | Text extraction and chunking |
| `embedding.py` | Embedding model |
| `vector_store.py` | FAISS index and search |
| `llm.py`, `ollama_client.py` | Prompting and Ollama connection |
| `templates/`, `static/` | Web interface |

## Design choices

- **Local models** keep documents private, at the cost of speed on modest hardware.
- **Exact search (`IndexFlatL2`)** is simple and accurate enough for single documents.
- **Overlapping chunks** reduce the chance of losing context at a boundary.

## Limitations and next steps

- One document per session
- After a restart, the document needs to be uploaded again
- Chunking is by character count; splitting on sentences or headings would improve retrieval
- Scanned PDFs are not supported (no OCR)
- Retrieval quality has not yet been formally evaluated
- Intended for local use, not production deployment

## Author

Kiran Wagh ([@wkirann](https://github.com/wkirann))
