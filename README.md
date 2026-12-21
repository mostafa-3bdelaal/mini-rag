# mini-RAG

A modular Retrieval-Augmented Generation API built with FastAPI. You upload documents into a project, the service extracts and chunks the text, indexes the chunks in a vector database, and then answers questions about that project's documents.

> Built while following the [mini-RAG course](https://github.com/bakrianoo/mini-rag) by Abu Bakr Soliman (Arabic video series). The course explains each step; this repository is my implementation of it.

## Features

- Project-based document storage, with assets and chunks tracked in MongoDB
- PDF text extraction with PyMuPDF
- Chunking with configurable size and overlap
- Vector indexing in Qdrant, with configurable generation and embedding backends
- Search over a project's index, or a full RAG answer built from the retrieved chunks
- Docker Compose file for a local MongoDB

## Tech stack

- FastAPI + Uvicorn
- MongoDB (Motor async driver)
- Qdrant as the vector store
- Groq for generation, Cohere for embeddings (both configurable)
- PyMuPDF, LangChain text splitters

## Project structure

```
src/
  main.py            # FastAPI app, MongoDB connection on startup
  routes/            # base, data and nlp routers
  controllers/       # data, project, process and NLP logic
  models/            # MongoDB models, enums and response signals
  stores/            # vector DB providers
  helpers/           # settings and config
  requirements.txt
  .env.example
docker/
  docker-compose.yml # MongoDB on host port 27007
  .env.example
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/` | App name and version |
| POST | `/api/v1/data/upload/{project_id}` | Upload a file into a project |
| POST | `/api/v1/nlp/index/push/{project_id}` | Chunk and index a project's files |
| GET | `/api/v1/nlp/index/info/{project_id}` | Number of indexed items for a project |
| POST | `/api/v1/nlp/index/search/{project_id}` | Vector search inside a project |
| POST | `/api/v1/nlp/index/answer/{project_id}` | RAG answer for a question |

## Setup

### 1. Start MongoDB

```bash
cd docker
cp .env.example .env
# set MONGO_INITDB_ROOT_USERNAME and MONGO_INITDB_ROOT_PASSWORD in .env
docker compose up -d
```

MongoDB is exposed on `localhost:27007`.

### 2. Configure the app

```bash
cd src
cp .env.example .env
```

Fill in the values you need:

- `MONGODB_URL`, `MONGODB_DATABASE` - point at the MongoDB from step 1
- `GROQ_API_KEY` - for generation (`GENERATION_BACKEND="GROQ"`)
- `COHERE_API_KEY` - for embeddings (`EMBEDDING_BACKEND="COHERE"`)
- `FILE_ALLOWED_TYPES`, `FILE_MAX_SIZE` - upload limits

### 3. Install and run

```bash
pip install -r requirements.txt
# provider clients for the backends set in .env
pip install qdrant-client cohere groq

uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

Interactive API docs are at http://localhost:5000/docs.

## Example flow

```bash
# upload a file into project 1
curl -X POST http://localhost:5000/api/v1/data/upload/1 -F "file=@paper.pdf"

# index the project
curl -X POST http://localhost:5000/api/v1/nlp/index/push/1 \
  -H "Content-Type: application/json" \
  -d '{"do_reset": 1}'

# ask a question about it
curl -X POST http://localhost:5000/api/v1/nlp/index/answer/1 \
  -H "Content-Type: application/json" \
  -d '{"text": "What dataset did the paper use?", "limit": 3}'
```

## Notes

- Each `project_id` keeps its own files and index, so several collections can live in one instance.
- Generation and embedding backends are set in `.env`, so the same code can run against Groq, OpenAI or Cohere.
