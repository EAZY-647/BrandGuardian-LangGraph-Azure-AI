# BrandGuardian-LangGraph-Azure-AI

## 1. Executive Summary

**BrandGuardian-LangGraph-Azure-AI** is a sophisticated, automated compliance orchestration engine designed to audit video assets against strict regulatory frameworks.

In industries such as healthcare, finance, and automotive, video advertisements must adhere to rigorous legal standards (e.g., FTC disclosures, FDA warnings, or platform-specific ad specifications). Manual review of these assets is slow, inconsistent, and unscalable. This project solves that problem by treating video compliance as a code-able, agentic workflow.

It functions as an autonomous AI auditor: it watches a video, reads the on-screen text, listens to the audio, and cross-references every claim against a vectorized legal knowledge base to generate a pass/fail compliance report.

## 2. System Architecture
graph TD
    %% Define Styles
    classDef client fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef api fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef logic fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef azure fill:#fff3e0,stroke:#ef6c00,stroke-width:2px;
    classDef storage fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    %% Client Layer
    subgraph Client_Layer [User Interaction]
        Admin([Admin / Developer]):::client
        User([End User / Client]):::client
    end

    %% API Layer
    subgraph Entry_Points [Entry Points]
        SetupScript[index_document.py<br/>KB Initialization]:::api
        FastAPI[FastAPI Server<br/>server.py]:::api
    end

    %% Core Logic
    subgraph Orchestration [LangGraph Agentic Workflow]
        State[Shared State<br/>VideoAuditState]:::logic
        IndexerNode[Indexer Node<br/>Video Processing]:::logic
        AuditorNode[Auditor Node<br/>RAG & Reasoning]:::logic
    end

    %% Azure Services
    subgraph Azure_Cloud [Azure Cloud Services]
        VI[Azure Video Indexer<br/>OCR & Transcript]:::azure
        AOAI[Azure OpenAI<br/>GPT-4o & Embeddings]:::azure
        AISearch[(Azure AI Search<br/>Vector DB)]:::storage
        Blob[(Azure Blob Storage<br/>Temp Video)]:::storage
        AppInsights[Azure App Insights<br/>Monitoring]:::azure
    end

    %% Connections - Knowledge Base Setup
    Admin -->|1. Upload PDFs| SetupScript
    SetupScript -->|2. Chunk & Embed| AOAI
    SetupScript -->|3. Index Vectors| AISearch

    %% Connections - Audit Flow
    User -->|4. POST /audit URL| FastAPI
    FastAPI -->|5. Init Workflow| State
    
    State --> IndexerNode
    IndexerNode -->|6. Download & Upload| Blob
    IndexerNode -->|7. Extract Multimodal Data| VI
    VI -.->|Return Transcript/OCR| IndexerNode
    
    IndexerNode --> AuditorNode
    AuditorNode -->|8. Retrieve Rules| AISearch
    AuditorNode -->|9. Reasoning Request| AOAI
    AOAI -.->|Compliance Verdict| AuditorNode
    
    AuditorNode -->|10. Final Report| FastAPI
    FastAPI -->|11. JSON Response| User

    %% Observability Connections
    FastAPI -.-> AppInsights
    IndexerNode -.-> AppInsights

The solution is architected as a **stateful Multi-Agent System** using LangGraph. It is not a linear script but a graph of decision-making nodes that share a common state.

### The Pipeline Flow:
1.  **Ingestion (Knowledge Base):** Regulatory PDF documents (rulebooks) are ingested, chunked, and stored in **Azure AI Search** as vector embeddings.
2.  **Input (Video):** The user submits a YouTube URL via the API.
3.  **Multimodal Processing:** The system downloads the video and sends it to **Azure Video Indexer**, which separates the content into two streams:
    * **Transcript:** The spoken dialogue.
    * **OCR (Optical Character Recognition):** The text visible on screen.
4.  **Orchestration (The Graph):**
    * **Indexer Node:** Standardizes the raw data from Azure into a clean state format.
    * **Auditor Node:** Performs Retrieval Augmented Generation (RAG). It fetches the specific legal clauses relevant to the video's content and uses **GPT-4o** to reason whether the video complies with those rules.
5.  **Output:** A structured JSON report detailing the compliance status, specific violations, and severity levels.

## 3. Technology Stack

* **Core Logic:** Python 3.12+, LangGraph, LangChain.
* **API Layer:** FastAPI.
* **Package Management:** uv.
* **Generative AI:** Azure OpenAI (GPT-4o for reasoning, Text-Embedding-3-Small for vectorization).
* **Video Intelligence:** Azure Video Indexer (for multimodal extraction).
* **Database:** Azure AI Search (Vector Store).
* **Infrastructure:** Azure Blob Storage, Azure Application Insights.

## 4. Repository Structure & File Explanations

This section details the purpose of every key file in the repository, explaining why it exists and how it contributes to the pipeline.

### Backend Core (`backend/src/`)

#### Graph Logic (`backend/src/graph/`)
This directory contains the "brain" of the agentic workflow.
* **`state.py`**:
    * *Purpose:* Defines the "memory" of the application. It establishes the `VideoAuditState` class, a typed dictionary that holds data (video URL, transcript, OCR text, compliance results) as it moves between different nodes in the graph.
    * *Why use it:* In a stateful graph, we need a standardized schema so that the "Indexer" knows exactly how to pass data to the "Auditor."
* **`nodes.py`**:
    * *Purpose:* Contains the actual worker functions.
    * *Function `index_video_node`:* Handles the downloading of the video and interaction with the Video Indexer service.
    * *Function `audit_content_node`:* The AI logic. It constructs the prompt, retrieves relevant legal rules from the vector store, and asks GPT-4o to judge the video.
* **`workflow.py`**:
    * *Purpose:* The orchestrator. It uses `StateGraph` to wire everything together. It defines the edges (connections) between the nodes (e.g., "Start -> Indexer -> Auditor -> End") and compiles the graph into a runnable application.

#### Services (`backend/src/services/`)
* **`video_indexer.py`**:
    * *Purpose:* A custom wrapper class for the Azure Video Indexer API.
    * *Why use it:* Azure's raw API is complex. This file handles authentication (getting ARM tokens), file uploading, polling for job completion, and parsing the massive JSON response from Azure into clean `transcript` and `OCR` lists.

#### API Layer (`backend/src/api/`)
* **`server.py`**:
    * *Purpose:* The entry point for the web server. It uses **FastAPI** to expose the logic as a RESTful endpoint (`POST /audit`).
    * *Why use it:* Allows the system to be integrated into frontend applications or other microservices. It handles request validation using Pydantic models.
* **`telemetry.py`**:
    * *Purpose:* Observability configuration.
    * *Why use it:* Connects the application to **Azure Application Insights**. It ensures that every request, error, and latency metric is logged for production monitoring.

### Utilities (`backend/scripts/`)
* **`index_document.py`**:
    * *Purpose:* The setup script for the knowledge base.
    * *Why use it:* Before the AI can audit anything, it needs to know the rules. This script reads PDFs from the `data/` folder, splits them into small chunks, creates vector embeddings, and uploads them to Azure AI Search.

## 5. Prerequisites

1.  **Python 3.10+** installed.
2.  **uv** package manager installed.
3.  **Azure Resources** (deployed and active):
    * Azure OpenAI (GPT-4o & Embeddings).
    * Azure AI Search.
    * Azure Video Indexer & Media Services.
    * Azure Blob Storage.
    * Azure Application Insights.

## 6. Configuration (.env)

Create a `.env` file in the root. This acts as the configuration center for the application.

```ini
# --- Azure OpenAI ---
AZURE_OPENAI_API_KEY=your_key
AZURE_OPENAI_ENDPOINT=[https://your-resource.openai.azure.com/](https://your-resource.openai.azure.com/)
AZURE_OPENAI_API_VERSION=2024-02-01
AZURE_OPENAI_CHAT_DEPLOYMENT=gpt-4o
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=text-embedding-3-small

# --- Azure AI Search ---
AZURE_SEARCH_ENDPOINT=[https://your-search.windows.net](https://your-search.windows.net)
AZURE_SEARCH_API_KEY=your_admin_key
AZURE_SEARCH_INDEX_NAME=compliance-kb

# --- Azure Video Indexer ---
AZURE_VI_ACCOUNT_ID=your_vi_id
AZURE_VI_LOCATION=trial
AZURE_VI_NAME=your_vi_name
AZURE_SUBSCRIPTION_ID=your_sub_id
AZURE_RESOURCE_GROUP=your_rg

# --- Observability ---
APPLICATION_INSIGHTS_CONNECTION_STRING=your_app_insights_string
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=your_langsmith_key

# --- Storage ---
AZURE_STORAGE_CONNECTION_STRING=your_blob_connection_string
