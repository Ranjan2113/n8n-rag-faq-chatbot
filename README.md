<p align="center">
  <img src="assets/hero-banner.svg" alt="n8n RAG FAQ Chatbot" width="100%"/>
</p>

<h1 align="center">n8n RAG FAQ Chatbot</h1>

<p align="center">
  A production-grade Retrieval-Augmented Generation (RAG) system built with <strong>n8n</strong>, <strong>Google Gemini</strong>, and <strong>Qdrant</strong> that answers FAQ questions with zero hallucination.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n"/>
  <img src="https://img.shields.io/badge/Google%20Gemini-AI%20Model-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Qdrant-Vector%20DB-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" alt="Qdrant"/>
  <img src="https://img.shields.io/badge/Google%20Docs-Knowledge%20Base-34A853?style=for-the-badge&logo=googledocs&logoColor=white" alt="Google Docs"/>
</p>

---

## Overview

This project implements a **two-workflow RAG pipeline** in n8n:

1. **Ingestion Workflow** -- Pulls FAQ content from Google Docs, converts it into vector embeddings using Gemini, and stores them in Qdrant.
2. **Query Workflow** -- Takes a user question, performs semantic search against the vector database, and generates a grounded answer using Gemini.

The architecture cleanly separates **data ingestion** from **query answering**, which is how production-grade RAG systems are structured.

---

## Architecture

```
                         INGESTION PIPELINE
    +-------------+     +-------------+     +-----------+     +--------+
    | Google Docs  | --> | Edit Fields | --> |  Gemini   | --> | Qdrant |
    | (FAQ Source) |     | (Clean Data)|     | Embedding |     | (Store)|
    +-------------+     +-------------+     +-----------+     +--------+

                          QUERY PIPELINE
    +----------+     +-----------+     +--------+     +---------+
    | User     | --> |  Gemini   | --> | Qdrant | --> | Gemini  |
    | Question |     | Embedding |     | Search |     | Answer  |
    +----------+     +-----------+     +--------+     +---------+
```

---

## Workflow Screenshots

### Ingestion Workflow (RAG -- FAQ)

> Fetches knowledge from Google Docs, embeds it with Gemini, and stores it in Qdrant.

<p align="center">
  <img src="assets/ingestion-workflow.png" alt="Ingestion Workflow" width="90%"/>
</p>

| Step | Node | Purpose |
|------|------|---------|
| 1 | **Manual Trigger** | Starts the ingestion process |
| 2 | **Google Docs** | Fetches raw FAQ content from a live document |
| 3 | **Edit Fields** | Cleans and prepares text for vector storage |
| 4 | **Gemini Embedding** | Converts text into numeric vectors |
| 5 | **Default Data Loader** | Handles chunking and links text with embeddings |
| 6 | **Qdrant Vector Store** | Stores embedded knowledge in a searchable vector DB |

---

### Query Workflow (RAG FAQ - ANS)

> Takes a user question, searches the vector DB, and generates a grounded answer.

<p align="center">
  <img src="assets/query-workflow.png" alt="Query Workflow" width="90%"/>
</p>

| Step | Node | Purpose |
|------|------|---------|
| 1 | **Manual Trigger** | Starts the query workflow |
| 2 | **Edit Fields** | Stores the user's question |
| 3 | **Gemini Embedding** | Converts the question into a vector for semantic search |
| 4 | **Qdrant Vector Store** | Searches for the top relevant FAQ chunks |
| 5 | **Gemini (Answer)** | Generates a final answer strictly from retrieved context |

---

## Key Features

- **Zero Hallucination** -- The LLM only answers from retrieved context. If the answer isn't found, it responds with _"I don't have that information yet."_
- **Semantic Search** -- Uses Gemini embeddings + Qdrant for meaning-based retrieval, not keyword matching.
- **Live Knowledge Base** -- FAQ content lives in Google Docs, making updates easy without touching code.
- **Separation of Concerns** -- Ingestion and querying are independent workflows, making the system modular and maintainable.
- **Production-Ready Design** -- Manual triggers can easily be swapped for Webhooks or Chat triggers for live deployment.

---

## Tech Stack

| Component | Technology | Role |
|-----------|------------|------|
| Workflow Engine | **n8n** | Orchestrates the entire RAG pipeline |
| Embedding Model | **Google Gemini** (`gemini-embedding-001`) | Converts text to vector representations |
| Vector Database | **Qdrant** | Stores and retrieves embeddings via similarity search |
| LLM | **Google Gemini** (`gemini-2.5-flash`) | Generates final answers from context |
| Knowledge Source | **Google Docs** | Hosts the FAQ content |

---

## Getting Started

### Prerequisites

- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- [Qdrant Cloud](https://cloud.qdrant.io/) account (free tier available)
- [Google Cloud](https://console.cloud.google.com/) project with Gemini API enabled
- Google Docs OAuth2 credentials

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Ranjan2113/n8n-rag-faq-chatbot.git
   cd n8n-rag-faq-chatbot
   ```

2. **Import workflows into n8n**
   - Open your n8n instance
   - Go to **Workflows** > **Import from File**
   - Import `workflows/RAG_FAQ_Ingestion.json`
   - Import `workflows/RAG_FAQ_Query.json`

3. **Configure credentials in n8n**
   - **Google Gemini API** -- Add your API key under _Credentials > Google PaLM API_
   - **Qdrant** -- Add your Qdrant Cloud URL and API key
   - **Google Docs** -- Set up OAuth2 credentials for Google Docs access

4. **Prepare your FAQ document**
   - Create a Google Doc with your FAQ content
   - Update the Google Docs node in the ingestion workflow with your document URL

5. **Run the ingestion workflow** to populate the vector database

6. **Run the query workflow** to test question answering

---

## Project Structure

```
n8n-rag-faq-chatbot/
├── workflows/
│   ├── RAG_FAQ_Ingestion.json   # Knowledge ingestion pipeline
│   └── RAG_FAQ_Query.json       # Question answering pipeline
├── assets/
│   ├── hero-banner.svg          # README hero image
│   ├── ingestion-workflow.png   # Ingestion workflow screenshot
│   └── query-workflow.png       # Query workflow screenshot
├── .gitignore
├── LICENSE
└── README.md
```

---

## How It Works

```
User asks: "What is CloudNest AI?"
        │
        ▼
┌─────────────────┐
│  Gemini Embed   │  Convert question to vector
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Qdrant Search  │  Find top 3 relevant FAQ chunks
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Gemini Answer  │  Generate answer ONLY from context
└────────┬────────┘
         │
         ▼
   "CloudNest AI is..."  (grounded, no hallucination)
```

---

## Future Improvements

- Replace manual triggers with **Webhook** or **Chat triggers** for live deployment
- Add **conversation memory** for multi-turn chat support
- Implement **chunk overlap** for better retrieval accuracy
- Add a **frontend UI** (e.g., Streamlit, React) for end-user interaction

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

---

<p align="center">
  Built with n8n + Gemini + Qdrant
</p>
