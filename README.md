# LLM News: ask questions about the latest news

A RAG app for news: a Python scraper collects articles, embeds them into ChromaDB, and a Node API answers your question by retrieving the most relevant articles and summarising them with Gemini.

## How it works

1. **Scrape** (`scrape.py`): Playwright + BeautifulSoup collect articles. Each one is hashed to remove duplicates, embedded with Sentence Transformers, and stored in ChromaDB.
2. **Ask** (`POST /api/v1/query`): the question is embedded locally with `paraphrase-MiniLM-L3-v2` (ONNX via `@xenova/transformers`, with a PyTorch fallback), the closest articles are pulled from Chroma, and **Gemini 2.5 Flash** writes a short summary.
3. **Log**: queries are saved to MongoDB.

## API

| Method | Route | Description |
|---|---|---|
| POST | `/api/v1/query` | Ask a question, get a summary plus source articles |
| GET | `/api/v1/health` | Health check |
| GET | `/api/v1/debug/collection` | Inspect the Chroma collection |

## Tech stack

| Layer | Tech |
|---|---|
| Scraper | Python, Playwright, BeautifulSoup, sentence-transformers, ChromaDB |
| API | Node.js, Express 5, LangChain, Gemini, MongoDB (Mongoose) |
| Frontend | React 19, Vite, Tailwind CSS v4, Framer Motion |

## Getting started

```bash
# 1. scrape and index articles
pip install playwright beautifulsoup4 chromadb sentence-transformers transformers torch
python scrape.py

# 2. API
npm install
npm start                      # http://localhost:5100

# 3. client
cd client && npm install && npm run dev
```

`.env`:

```env
PORT=5100
MONGODB_URI=mongodb+srv://...
GOOGLE_API_KEY=your_gemini_key
```
