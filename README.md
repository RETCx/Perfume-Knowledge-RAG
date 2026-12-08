# Perfume Sommelier RAG Chatbot

Perfume Sommelier helps you discover fragrances in Thai or English. Describe a scent, mood, or occasion, and the assistant searches a fragrance catalog for matches and explains why they fit. You can also look up a perfume by name and ask about its notes or main accords.

[Open the web demo](https://perfume-sommelier.vercel.app/)

## Screenshot

![Perfume Sommelier chat interface](./screenshot.png)

## Features

| What you can do | Example prompt |
| --- | --- |
| Find a fragrance for a scent or occasion | Suggest a woody office fragrance with very little sweetness. |
| Identify a perfume from scent clues | น้ำหอม Kerosene ที่มีกลิ่นกาแฟ คาราเมล และช็อกโกแลตคือขวดไหน |
| Look up notes by perfume and brand | What are the top and base notes of Le Labo Another 13? |

- **Thai and English chat.** Switch languages in the interface and refine your request in a follow-up message.
- **Catalog-backed recommendations.** The assistant searches fragrance records and describes the main accords and why a recommendation fits. It can apply style preferences and exclude specified accords.
- **Price follow-ups.** The assistant can search the web for current prices when you ask about a perfume it just recommended.

## Architecture

### System overview

```mermaid
flowchart TD
    User["User"] --> LandingPage["Vercel demo landing page"]
    LandingPage -->|Opens chat| Chat

    subgraph RAG["Cloud Run RAG service"]
        Chat["Thai / English web chat"] <-->|Chat requests and replies| API["FastAPI"]
        API <--> Agent["LangGraph agent and retriever"]
        Indexing["Catalog indexing"]
    end

    Agent <-->|Generate replies| Gemini["Gemini on Vertex AI"]
    BM25["BM25 document snapshot in Cloud Storage"] -->|Load documents for in-memory keyword search| Agent
    Agent <-->|Vector search| Qdrant["Qdrant Cloud"]

    Scheduler["Cloud Scheduler"] --> Collector["Cloud Run collection job"]
    Source["External fragrance catalog"] -->|Fragrance records| Collector
    Collector -->|Publish validated records| Master["Master catalog in Cloud Storage"]
    Collector -->|Request index refresh| Indexing
    Master -->|Current catalog| Indexing
    Indexing -->|Publish search documents| BM25
    Indexing -->|Update embeddings| Qdrant

    Master -->|Versioned copy| Snapshot["Landing snapshot in Cloud Storage"]
    Snapshot --> Eventarc["Eventarc"]
    Eventarc --> Worker["Cloud Run Bronze worker"]
    Worker --> Archive["Bronze archive in Cloud Storage"]
```

The Vercel landing page opens the chat served by the Cloud Run RAG service. That service also refreshes the two search indexes from the Master catalog. A separate Bronze worker preserves versioned source snapshots for traceability. The retriever loads the BM25 document snapshot from Cloud Storage and searches it in memory alongside Qdrant.

The [Chat request flow](#chat-request-flow) follows one user message through the RAG service. The [Data Pipeline](#data-pipeline) follows one catalog update through indexing and archiving.

### Chat request flow

```mermaid
sequenceDiagram
    participant UI as Thai / English chat
    participant API as FastAPI on Cloud Run
    participant Agent as LangGraph agent
    participant Search as BM25 and Qdrant
    participant Model as Gemini on Vertex AI

    UI->>API: Message, language, model choice, and chat history
    API->>API: Apply rate limit and validate input
    alt Cached demo prompt
        API-->>UI: Return predefined reply
    else Fragrance search or recommendation
        API->>Agent: Process request with recent context
        Agent->>Model: Decide how to handle the request
        Model-->>Agent: Request catalog lookup
        Agent->>Search: Search terms, scent clues, and filters
        Search-->>Agent: Up to five matching fragrance records
        Agent->>Model: Generate an answer using the records
        Model-->>Agent: Reply in the selected language
        Agent-->>API: Return reply
        API-->>UI: Display reply
    end
```

The browser stores chat history and sends it with each request. The agent uses the last five messages as context, which lets users refine a recommendation or ask about a perfume from the previous reply. For selected common prompts, the API can return a predefined demo response. Price follow-ups can use the agent's web search tool.

### Hybrid retrieval

1. **Build the search query.** The agent extracts the perfume name and brand for a named lookup, or translates scent preferences into search terms for a recommendation.
2. **Retrieve and rank candidates.** BM25 matches words such as brand names and fragrance notes. Qdrant uses embeddings to search by meaning. The retriever combines the two rankings with weights of 0.6 for BM25 and 0.4 for vector search. If BM25 is unavailable, Qdrant serves the search on its own.
3. **Apply filters and generate the reply.** Where requested, the retriever applies masculine or feminine style filters that include unisex results and excludes specified accords. It sends up to five records to the agent, which uses their fragrance details to answer the question or explain why a suggestion fits.

**Gemini 2.5 Flash-Lite on Vertex AI** is the configured default. Groq and NVIDIA NIM are optional providers whose availability depends on deployment configuration and quota.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Chat interface | HTML, CSS, JavaScript |
| API and agent | Python 3.11, FastAPI, LangChain, LangGraph |
| Retrieval | BM25, Qdrant Cloud, all-MiniLM-L6-v2 embeddings |
| Model serving | Gemini through Google Cloud Vertex AI |
| Data and infrastructure | Cloud Scheduler, Cloud Run, Cloud Storage, Eventarc |
| Deployment | GitHub Actions with Workload Identity Federation |

## Data Pipeline

```mermaid
flowchart TD
    Scheduler["Cloud Scheduler"] --> Collection["Cloud Run collection job"]
    Collection -->|Validate and merge fragrance records| Master["Current catalog in Cloud Storage"]

    Master -->|Copy a specific catalog generation| Landing["Versioned Landing snapshot"]
    Landing -->|Object finalized| Event["Eventarc"]
    Event --> Worker["Bronze worker on Cloud Run"]
    Worker -->|Check checksum and preserve source version| Bronze["Raw CSV and manifest"]

    Master -->|Record pending generation| Refresh["RAG indexing request"]
    Master -->|Read current catalog generation| Refresh
    Refresh -->|Publish document snapshot| BM25["Cloud Storage to in-memory BM25"]
    Refresh -->|Upsert by perfume ID| Qdrant["Qdrant vector index"]
    Refresh -->|Acknowledge indexed catalog version| Delivery["Indexing status"]
```

### Collect and publish the catalog

Cloud Scheduler triggers a Cloud Run job that selects fragrances from a target list, retrieves their records from an external catalog, and checks that the extracted data is complete enough to publish. The job merges successful results into the current catalog, called the **Master**. It preserves previously successful records when a later attempt fails. A Cloud Storage generation check protects the catalog from concurrent writes. If the catalog has changed since the job read it, the job reloads it and retries the merge.

### Archive the source data in Bronze

The collection job copies a specific Master generation into **Landing** as a versioned snapshot. When that object is finalized, Eventarc delivers its name and generation to the Bronze worker. The worker reads that exact version and computes a SHA-256 checksum of the full CSV. It creates a Bronze batch with the raw CSV and a manifest that records the source object, generation, and checksum. If the same content has already been archived, it reuses the existing batch.

### Refresh the search indexes

The RAG service reads the current **Master** directly. It keeps successful rows with a valid perfume ID, name, brand, and at least one scent field. From those rows it builds searchable fragrance documents, upserts embeddings into Qdrant by perfume ID, and publishes the document snapshot used to build the BM25 index. Serving instances check Cloud Storage every five minutes and reload BM25 when the snapshot changes.

The collection job records which Master generation is pending and marks it complete once the RAG service confirms that generation or a newer one. A storage lease serializes overlapping refreshes. If a refresh fails, a later scheduled run retries it, including runs that skip collection. The Bronze archive and search indexes are tracked independently.

## Evaluation

In the December 7, 2026 offline retrieval benchmark, 16 questions had a known target perfume. The table shows how often each method found that target.

| Retrieval method | Target in top five | Target ranked first |
| --- | ---: | ---: |
| BM25 | 16/16 | 12/16 |
| Semantic search | 15/16 | 9/16 |
| Hybrid search | 16/16 | 11/16 |

A separate five-question pilot used Gemini to answer Thai queries. Four answers stayed focused on the requested perfume. The Babycat answer included the expected notes and also mixed in details from Babycat Raw Bourbon.

## Repository Scope

The public repository contains an earlier implementation and a synthetic sample dataset. The current application and data pipeline are developed privately. The hosted demo is the entry point for trying the project.

## Future Improvements

- Improve ranking and answer grounding for similarly named fragrances and flankers.
- Expand answer evaluation to cover missing catalog entries and measure latency and token usage.
