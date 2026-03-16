# Agentic News Curation System

An autonomous, multi-agent AI pipeline designed to curate, deduplicate, summarize, and archive localized news. Built entirely on open-source technologies, this system leverages local Large Language Models (LLMs) and vector memory to ensure maximum data privacy, cost-effectiveness, and high performance.

## System Overview

This project utilizes a sequential multi-agent architecture to process daily news. It dynamically searches for localized content, extracts relevant articles while filtering out previously processed data, writes engaging summaries, maps standard geographical tags, and archives the structured output to MongoDB Atlas.

### Key Features
* **Multi-Agent Orchestration:** Specialized agents handling distinct roles (Retrieval, Summarization, Media Curation, Compiling).
* **Local AI Processing:** Powered by local Ollama models (`gemma3:4b` for reasoning, `nomic-embed-text` for embeddings) to maintain zero API costs for generation.
* **Smart Deduplication:** Utilizes ChromaDB vector storage to remember previously processed news and avoid redundant database entries.
* **Geographical Standardization:** Enforces strictly capitalized, standard country, state, and area tags for analytics-ready database records.
* **Hardware Optimized:** Specifically architected to run on Apple Silicon (M1) with heavy I/O operations and database volumes mapped to an external hard drive.

## Core Technology Stack

* **Orchestration & API:** Python 3.11+, FastAPI, APScheduler, CrewAI (LangChain)
* **Local LLM & Memory:** Ollama, ChromaDB
* **Web Scraping & Search:** SearXNG (Dockerized), BeautifulSoup
* **Cloud Database:** MongoDB Atlas

## Multi-Agent Pipeline Workflow

1. **The Research & Retrieval Agent:** Interfaces with local SearXNG to fetch news based on region/domains. Checks ChromaDB vector memory to discard already processed articles.
2. **The Journalist Agent:** Takes the raw, deduplicated text and drafts a cohesive, inspiring narrative.
3. **The Media & Citation Agent:** Extracts public image URLs and metadata, formulating precise citations using source domains and alt text.
4. **The Compiler & Archiver Agent:** Aggregates outputs, enforces the strict JSON schema (forcing geographical data to uppercase), and persists the final document to MongoDB Atlas and ChromaDB.

## Infrastructure Setup (Mac M1 & External HDD)

To preserve the host machine's unified memory and internal SSD lifespan, heavy data components are offloaded.

* **External Drive Path:** `/Volumes/ExternalDrive/AgenticNews/`
* **SearXNG:** Runs via Docker with port `8080` exposed. Configuration and logs are mapped to the external drive.
* **ChromaDB:** Configured as a Persistent Client pointing directly to the external drive.
* **Ollama Models:** Model blobs are symlinked from the default `~/.ollama/models` directory to the external drive.

## API Interfaces

The system is controlled via a FastAPI wrapper supporting both on-demand triggers and CRON scheduling.

* `POST /api/v1/news/trigger`: On-demand pipeline execution. Requires region, domain list (optional), and capping parameters.
* `POST /api/v1/news/schedule`: Registers a new CRON job for recurring curation.
* `GET /api/v1/news/jobs`: Lists all active scheduled pipelines.
* `GET /api/v1/news/health`: Validates connections to MongoDB, ChromaDB, Ollama, and SearXNG.

## Data Structure

The pipeline outputs a highly structured document to MongoDB Atlas containing:
* Processing metadata (timestamps, ObjectIDs).
* Standardized location blocks (Raw and Uppercase Standard formatting for Country, State, Area).
* Story attributes (Headline, Tagline, Paragraphs).
* Sourcing and Media arrays with generated citations.