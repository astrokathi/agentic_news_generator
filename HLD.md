# High-Level Architecture (HLD): Agentic News Curation System

## 1. System Overview
An asynchronous, multi-agent pipeline designed to curate, deduplicate, summarize, and archive localized news. The system operates autonomously using open-source tools, leveraging local LLMs and vector embeddings to ensure data privacy, cost-effectiveness, and high performance.

## 2. Core Technology Stack
* **Language:** Python 3.11+
* **Orchestration:** CrewAI (built on LangChain) for multi-agent management.
* **LLM & Embeddings:** Ollama (Local)
  * **Reasoning/Generation:** `gemma3:4b` 
  * **Embeddings:** `nomic-embed-text`
* **Storage / Document DB:** MongoDB Atlas
* **Vector DB / Memory:** ChromaDB (Local, Open-source)
* **Search / Scraping:** SearXNG (Dockerized) + BeautifulSoup/Playwright

## 3. Infrastructure & Deployment (Mac M1 Optimized)
* **Compute Environment:** Apple Silicon (M1 MacBook Air, 2021).
* **Storage Strategy:** Heavy I/O components (SearXNG containers, ChromaDB vector stores, and Ollama model weights) are symlinked or volume-mapped to an external hard disk to preserve the host machine's unified memory and internal SSD lifespan.
* **API & Scheduling:** FastAPI (REST endpoints) paired with APScheduler for both on-demand and CRON-based pipeline execution.

## 4. Multi-Agent Pipeline
The pipeline operates sequentially to manage memory overhead efficiently:

1. **Agent 1: Research & Retrieval Agent**
   * **Role:** Gathers localized news via SearXNG.
   * **Logic:** Applies domain whitelists or executes broad geographical searches. Uses ChromaDB to compare new headline embeddings against historical data to filter out duplicates.
2. **Agent 2: The Journalist (Summarizer)**
   * **Role:** Synthesizes raw scraped text into a cohesive, engaging narrative.
   * **Persona:** A young, inspiring journalist.
3. **Agent 3: Media & Citation Agent**
   * **Role:** Extracts public image URLs and metadata from raw HTML.
   * **Logic:** Formulates precise citations using source domains and `alt` text.
4. **Agent 4: Compiler & Archiver Agent**
   * **Role:** Structures the aggregated data and handles persistence.
   * **Logic:** Enforces strict JSON schemas (including standardized geographical data) and pushes the final document to MongoDB Atlas while updating ChromaDB memory.

## 5. High-Level Data Flow
1. **Trigger:** Pipeline invoked via FastAPI (On-demand or CRON).
2. **Retrieve:** Agent 1 fetches raw articles and drops existing duplicates.
3. **Process:** Agent 2 drafts the story; Agent 3 parses media links.
4. **Compile:** Agent 4 merges content into a strict JSON schema.
5. **Persist:** Data saved to MongoDB Atlas; embeddings saved to ChromaDB.