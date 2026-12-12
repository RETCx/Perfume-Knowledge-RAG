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

Architecture and Data Pipeline describe the implementation in the private Perfume Sommelier repository. This public repository contains an earlier implementation. See [Repository Scope](#repository-scope) for details.

### System overview

```mermaid
flowchart TD
    User["User"] --> LandingPage["Vercel demo landing page"]
    LandingPage -->|Opens chat| Chat

    subgraph RAG["Cloud Run RAG service"]
        Chat["Thai / English web chat"] <-->|Chat requests and replies| API["FastAPI"]
        API <--> Agent["LangGraph agent"]
        Agent <--> Retriever["Hybrid retriever"]
        Indexing["Catalog indexing"]
    end

    Agent <-->|Interpret requests and generate replies| Gemini["Gemini on Vertex AI"]
    Agent -->|Price follow-up| Web["Web search"]
    BM25["BM25 document snapshot in Cloud Storage"] -->|Load documents for in-memory search| Retriever
    Retriever <-->|Vector search| Qdrant["Qdrant Cloud"]

    Scheduler["Cloud Scheduler"] --> Collector["Cloud Run collection job"]
    Source["External fragrance catalog"] --> Collector
    Collector -->|Publish validated records| Master["Master catalog in Cloud Storage"]
    Collector -->|Request index refresh| Indexing
    Master -->|Current catalog| Indexing
    Indexing -->|Publish search documents| BM25
    Indexing -->|Upsert embeddings| Qdrant

    Master -->|Versioned copy| Snapshot["Landing snapshot in Cloud Storage"]
    Snapshot -->|Object finalized| Eventarc["Eventarc"]
    Eventarc --> Worker["Cloud Run Bronze worker"]
    Worker --> Archive["Bronze archive in Cloud Storage"]
```

The Vercel landing page opens the chat served by Cloud Run. The RAG service builds both search indexes from the Master catalog. The Bronze worker preserves versioned snapshots for traceability. See [Data Pipeline](#data-pipeline) for the catalog update, indexing, and archival sequence.

### Chat request flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Thai / English chat
    participant API as FastAPI on Cloud Run
    participant Agent as LangGraph agent
    participant Search as Hybrid retriever
    participant Model as Gemini on Vertex AI
    participant Web as Web search

    User->>UI: Enter a message
    UI->>API: POST /chat with message, language, model, and history
    API->>API: Apply rate limits, validation, and input screening
    alt Request rejected
        API-->>UI: Return the rejection response
    else Request accepted
        API->>Agent: Pass the message and recent context
        Agent->>Model: Interpret the request and choose a tool
        alt Price follow-up
            Agent->>Web: Look up current prices
            Web-->>Agent: Return search results
            Agent->>Model: Generate a reply using the search results
            Model-->>Agent: Draft price reply
            Agent-->>API: Return the price reply
        else Fragrance lookup or recommendation
            Agent->>Agent: Validate search terms and exclusions
            alt Clarification needed
                Agent-->>API: Return a clarification question
            else Search can proceed
                Agent->>Search: Search with the prepared query and constraints
                Search-->>Agent: Return evidence from up to five candidates
                Agent->>Model: Generate an answer from the evidence
                Model-->>Agent: Draft answer in the selected language
                Agent->>Agent: Check whether to withhold recommendations
                Agent-->>API: Return the final answer
            end
        end
        API-->>UI: Return the chat response
    end
    UI-->>User: Display the response
```

The browser sends chat history with each request. The agent uses the five most recent messages as context. For price follow-ups, the agent can use DuckDuckGo to look up current prices. Gemini 2.5 Flash-Lite on Vertex AI is the configured default. Groq and NVIDIA NIM are optional providers.

### RAG workflow

For a request like “Find me a dessert-like scent with no floral notes and nothing cloying,” the agent searches for gourmand fragrances, treats floral notes as a hard exclusion, and uses “nothing cloying” as a preference when writing the reply.

```mermaid
flowchart TD
    Input["ChatRequest and recent chat history"] --> Agent["LangGraph agent"]
    Agent -->|Fragrance lookup or recommendation| Tool["search_perfume()"]
    Tool --> Prepare["prepare_search()"]
    Prepare --> Criteria{"Unresolved exclusions and no searchable criteria?"}
    Criteria -->|Yes| Clarify["CLARIFICATION_REQUIRED"]
    Clarify --> Result
    Criteria -->|No| Hybrid["hybrid_search_perfume()"]
    Hybrid --> Candidates["search_perfume_candidates()"]
    Candidates --> BM25["In-memory BM25"]
    Candidates --> Qdrant["Qdrant Cloud vector search"]
    BM25 -->|Weight 0.6| Rank["EnsembleRetriever using weighted RRF"]
    Qdrant -->|Weight 0.4| Rank
    Qdrant -->|BM25 unavailable| Select["select_candidates()"]
    Rank --> Select
    Select --> Assess["evaluate_document()"]
    Assess -->|blocked| Drop["Exclude candidate"]
    Assess -->|eligible or unknown| Outcome["SearchOutcome"]
    Drop --> Outcome
    Outcome -->|More candidates needed| Widen["Widen Qdrant and BM25 candidate pools"]
    Widen --> Candidates
    Outcome --> Format["format_perfume_results()"]
    Format -->|Up to five candidates| Evidence["Perfume IDs, evidence, and unavailable fields"]
    Format -->|No selected candidates with hard exclusions| NoMatch["NO_VERIFIED_MATCH"]
    Format -->|No selected candidates without hard exclusions| NoResult["No result found"]
    Evidence --> Result["LangGraph ToolMessage"]
    NoMatch --> Unresolved{"Any unresolved exclusions?"}
    NoResult --> Unresolved
    Unresolved -->|Yes| Clarify
    Unresolved -->|No| Result
    Result --> Model["Gemini 2.5 Flash-Lite on Vertex AI"]
    Model --> Failure["search_failure_reply()"]
    Failure -->|CLARIFICATION_REQUIRED| Question["Return the clarification question"]
    Failure -->|Other search outcomes| Check{"should_abstain()?"}
    Check -->|Yes| Abstain["Withhold fragrance recommendations"]
    Check -->|No| Reply["Return the model reply"]
    Question --> Response["ChatResponse"]
    Abstain --> Response
    Reply --> Response
```

### Hybrid retrieval and answer grounding

1. **Interpret the request.** The agent proposes search terms and checks the user's wording for hard exclusions such as “no floral notes” and soft preferences such as “nothing cloying.” It keeps phrases such as “not sure” from becoming scent filters. An ambiguous request can trigger a clarification question.
2. **Rank the candidates.** Weighted reciprocal rank fusion combines BM25 keyword search at 0.6 with Qdrant semantic search at 0.4. Qdrant uses 384-dimensional all-MiniLM-L6-v2 embeddings. Retrieval applies the requested gender filter and can use Qdrant alone when BM25 is unavailable.
3. **Apply exclusions.** Candidates are classified as eligible, blocked, or unknown based on the available scent data. If exclusions leave too few results, retrieval expands the candidate pool in up to three stages. Records with insufficient evidence are marked provisional.
4. **Ground the reply.** The agent receives evidence for up to five candidates, including perfume IDs, catalog facts, and a record of unavailable fields. A final check can withhold recommendations when the search cannot verify a match or when the required search did not run.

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

See the [evaluation report](docs/evaluation.md) for the 57-question preliminary answer assessment, retrieval and latency metrics, and earlier baselines.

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
- Expand evaluation coverage for missing catalog entries.
- Run all 57 evaluation questions on a single Cloud Run revision and record token usage alongside latency.
