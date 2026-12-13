# Zeno

A chatbot for e-commerce stores that acts as a shopping guide and customer support agent.


## What it does

Zeno is a customer-support and shopping-guide chatbot for an online store. The store
owner uploads their documents (for example product details, shipping and return
policies, FAQs) as PDF or text files through an admin page. Shoppers then ask
questions in a chat page and get answers drawn from those documents only. If the
answer isn't in the uploaded material, Zeno says it doesn't have that information
and suggests contacting support, rather than guessing.

## How it works
Zeno is a retrieval-augmented generation (RAG) pipeline behind a FastAPI backend,
with two flows.

**1. Ingestion (admin uploads a document)**
1. `POST /admin/upload` accepts a `.pdf` or `.txt` file.
2. Text is extracted (`pypdf` for PDFs).
3. The text is split into overlapping chunks of 200 words with a 50-word overlap,
   so facts that straddle a boundary aren't lost.
4. Each chunk is embedded with `all-MiniLM-L6-v2` (sentence-transformers).
5. The vectors are stored in a Pinecone index, with the chunk text and source
   filename as metadata.

**2. Chat (customer asks a question)**
1. `POST /chat` embeds the question with the same model.
2. Pinecone returns the 5 most similar chunks.
3. Those chunks and the question are sent to Llama 3.1 8B (via the Groq API) with
   a system prompt that restricts it to the supplied context.
4. The answer is returned, and the last 5 turns of each session are kept in
   memory so follow-up questions work.
## Stack

| Layer | Technology |
| ----- | ---------- |
| Backend | FastAPI, served with Uvicorn |
| LLM | Llama 3.1 8B Instant via the Groq API |
| Embeddings | sentence-transformers `all-MiniLM-L6-v2` (384-dim) |
| Vector database | Pinecone |
| Document parsing | pypdf (PDF), plain text read (.txt) |
| Frontend | Static HTML pages (customer chat and admin upload) served by FastAPI 

## Setup
```bash
git clone https://github.com/QuidUtsav/Zeno
cd Zeno
pip install -r requirements.txt
```

