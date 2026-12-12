# Retrieval-Augmented Generation (RAG) Development

A Python learning project that demonstrates a basic Retrieval-Augmented Generation workflow using local text documents, vector search, and an LLM served through the Groq API.

## Overview

The project loads three sample text files, splits them into paragraph-based chunks, stores the chunks in ChromaDB, and exposes document retrieval as a tool that the language model can call when answering questions.

## Features

- Load and process local text documents.
- Split documents into paragraph-based chunks.
- Generate text embeddings with Sentence Transformers.
- Store and retrieve document chunks with ChromaDB.
- Calculate cosine similarity between example sentence embeddings.
- Use Groq's OpenAI-compatible API for LLM responses and tool calling.

## Technology Stack

| Component | Technology |
| --- | --- |
| Language | Python |
| LLM API | Groq API through the OpenAI Python SDK |
| Chat model | `openai/gpt-oss-20b` |
| Embeddings | Sentence Transformers — `all-MiniLM-L6-v2` |
| Vector database | ChromaDB |
| Similarity calculation | scikit-learn |
| Environment variables | python-dotenv |

## How It Works

1. Load the API key from the local `.env` file.
2. Read the three included text documents.
3. Split each document into paragraph chunks and attach source metadata.
4. Create example sentence embeddings and compare them using cosine similarity.
5. Add the document chunks to a ChromaDB collection.
6. Retrieve the three most relevant chunks for a question.
7. Let the LLM call the retrieval function when document context is needed.
8. Return an answer based on the retrieved context, or state when the documents do not contain the answer.

## Project Structure

```text
rag-development/
├── rag.py          # RAG pipeline, retrieval tool, and agent loop
├── textfil1.txt    # Sample source document
├── textfile2.txt   # Sample source document
├── textfile3.txt   # Sample source document
├── .env.example    # Environment variable template
├── .gitignore
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Python and pip
- A Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/sailesh1717v/rag-development.git
cd rag-development
```

### 2. Create and activate a virtual environment

macOS / Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure the API key

Copy the example environment file:

macOS / Linux:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Open `.env` and replace the placeholder with your own Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Do not commit your real `.env` file or share your API key.

### 5. Run the project

```bash
python rag.py
```

The script runs the sample API request, embedding-similarity examples, document-ingestion workflow, and two example agent questions. The Sentence Transformers model may be downloaded the first time it is used.

## Current Scope and Limitations

- This is a learning/demo script, not a production deployment.
- The source documents and example questions are currently defined directly in the project.
- ChromaDB is created with an in-memory client, so the collection is not persisted between runs.
- The agent currently runs the example questions at the end of `rag.py`; it is not an interactive web application or API server.
- API access and model availability depend on the Groq account and service.

## Security

- Keep API keys in `.env`.
- The `.env` file is excluded through `.gitignore`.
- Use `.env.example` only for placeholder configuration; never place real credentials in it.

## Future Improvements

- Add configurable document ingestion and chunk sizes.
- Persist the vector database between runs.
- Add an interactive command-line interface.
- Add automated tests and structured logging.
- Separate ingestion, retrieval, and agent logic into modules.
