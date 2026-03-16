# Low-Level Architecture (LLD): Agentic News Curation System

## 1. System Interfaces & Orchestration

### 1.1 API Layer (FastAPI)
* **Framework:** FastAPI running on Uvicorn.
* **Endpoints:**
  * `POST /api/v1/news/trigger`: `{ "region": "str", "domains": ["str"], "capping": int }`
  * `POST /api/v1/news/schedule`: Registers a new CRON job.
  * `GET /api/v1/news/jobs`: Lists active scheduled pipelines.
  * `GET /api/v1/news/health`: System health (MongoDB, ChromaDB, Ollama, SearXNG).

### 1.2 Orchestration Layer (CrewAI)
* **Process Mode:** Sequential.
* **LLM Binding:** `ChatOllama(model="gemma3:4b")` configured for all agents.

## 2. Component & Tool Specifications

### 2.1 Agent 1: Research & Retrieval
* **SearXNG_Tool:** Constructs HTTP GET to local SearXNG instance. Implements fallback: if `domains` is empty, searches freely based on `region`.
* **Scraper_Tool:** Uses `BeautifulSoup` to parse `<article>` and `<p>` tags.
* **Memory_Check_Tool:** * Generates embedding via `nomic-embed-text`.
  * Queries ChromaDB collection `processed_news`. 
  * Drops article if cosine distance < 0.05 (similarity > 0.95).

### 2.2 Agent 2: The Journalist
* **Input:** Deduplicated raw text string.
* **Output:** Markdown-formatted story.
* **Execution:** Pure LLM reasoning via `gemma3:4b`.

### 2.3 Agent 3: Media & Citation
* **Metadata_Extractor_Tool:** Parses `og:image`, `twitter:image`, and `<img>` tags.
* **Citation_Tool:** Maps image URLs to source domains and extracts `alt`/author metadata.

### 2.4 Agent 4: Compiler & Archiver
* **Pydantic Validation:** Enforces the JSON schema. Applies `@field_validator` to intercept and force `standard_country`, `standard_state`, and `standard_area` to `.upper()`.
* **Atlas_Writer_Tool:** Upserts the validated JSON into MongoDB Atlas (`agent_collection`).
* **Memory_Writer_Tool:** Inserts `headline` embedding and URL metadata into ChromaDB.

## 3. Data Models

### 3.1 MongoDB Atlas Schema (Target JSON)
```json
{
  "_id": "ObjectId",
  "processing_date": "ISO-8601 Timestamp",
  "location": {
    "raw_region": "String",
    "raw_sub_region": "String", 
    "raw_area": "String",
    "standard_country": "String (UPPERCASE)",
    "standard_state": "String (UPPERCASE)",
    "standard_area": "String (UPPERCASE)"
  },
  "headline": "String",
  "tagline": "String",
  "story_paragraphs": ["String", "String"],
  "sources": [
    {
      "domain": "String",
      "url": "String",
      "publish_date": "String (if available)"
    }
  ],
  "media": [
    {
      "image_url": "String",
      "alt_text": "String",
      "citation": "String"
    }
  ]
}
```
## 4. Infrastructure & Volume Mapping (External HDD)

To optimize the M1 MacBook Air's internal SSD and memory, dependencies are routed to an external drive.

* **Base Path**: `/Volumes/ExternalDrive/AgenticNews/`

* **SearXNG (Docker)**:

    * **Image**: `searxng/searxng:latest`
    * **Port**: `8080:8080`
    * **Volume** : `/Volumes/ExternalDrive/AgenticNews/searxng_data:/etc/searxng`
    * **Config**: `settings.yml` configured for JSON output, UI disabled.

* **ChromaDB**:

    * **Persistent Client Path**: `/Volumes/ExternalDrive/AgenticNews/chroma_data`

* **Ollama**:

    * Models symlinked from `~/.ollama/models` to `/Volumes/ExternalDrive/OllamaModels`.