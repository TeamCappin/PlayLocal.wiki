# Scraper Backend README

## Overview

This backend is designed to handle web scraping, storage, and parsing of municipal data sources. It provides a modular, extensible structure to support multiple municipalities and scrapers, ensuring maintainability and scalability.

## Architecture

### Scraping Domain Architecture

![Scraping Domain Architecture](./plantuml/img/domain-model-scraping.png)

We are building NEW scrapers using the Scrapy framework:
- **Scrapy Framework:** Stakeholder requirement - we build new scrapers using Scrapy
- **Cloud Run Jobs:** Deployment platform for scrapers
- **Strategy Pattern:** Pluggable scrapers for different municipalities
- **Cloud Scheduler:** Weekly automated runs (following stakeholder's Monday pattern)
- **Duplicate Detection:** Uses contentHash to avoid re-processing documents
- **Output:** Raw documents to GCS, metadata to BQ_Meta

![Scraping Deployment Sequence](./plantuml/img/scraping-deployment-sequence.png)

Our automated CI/CD pipeline: GitHub Actions → Workload Identity Federation → Artifact Registry → Cloud Run Jobs deployment.

### Data Model

![Municipal Scraper ERD](./plantuml/img/municipal-scraper-erd.png)

**Scraper-Specific Tables (BQ_Meta):**
- **Municipality, ScrapingConfig, ScrapingTarget:** Configuration entities
- **ingest_runs, file_assets:** Execution tracking and file management
- **Domain tables:** bylaws_raw, public_notices_raw, council_documents_raw, urban_planning_raw, projects_raw

## Folder Structure

```
scraper_service/
├── config/               # Configuration files for scrapers
│   └── sources.yaml      # Defines scraping sources for each municipality
├── lib/                  # Core library code
│   ├── abstract_scraper.py   # Abstract classes for scrapers
│   ├── browser/              # Browser agent using Playwright
│   │   └── agent.py
│   ├── cli.py                # Shared CLI parser
│   ├── config.py             # Config loader and parser
│   ├── http.py               # HTTP utilities
│   ├── logging_conf.py       # Logging configuration
│   ├── robots.py             # Robots.txt handling
│   └── storage/              # Storage interfaces (Local/GCS)
├── scrapers/              # Scraper modules for each municipality
│   └── laval/
│       ├── council/       # Laval council scraper
│       │   ├── main.py
│       │   ├── web_handler.py
│       │   └── web_parser.py
│       └── donnees_quebec/  # Laval Donnees Quebec scraper
├── setup_python.sh        # Python and Playwright setup script
├── requirements.txt       # Python dependencies
├── README.md
└── dockerfile             # Dockerfile for backend containerization
```

## Components

### 1. Config

* `sources.yaml` contains all municipal sources, URLs, and settings.
* Each scraper reads its configuration to know where and how to fetch data.

### 2. Lib

* **abstract_scraper.py**: Base classes for web handlers and parsers.
* **browser/agent.py**: Playwright browser wrapper for headless or visible scraping.
* **storage/**: LocalStorage writes to disk, GCSStorage uploads to Google Cloud.
* **cli.py**: Standardizes CLI flags (`--output`, `--municipality`).
* **logging_conf.py**: Unified logging setup.

### 3. Scrapers

* Each municipality has its own module (`scrapers/laval/`).
* Each scraper has `main.py`, `web_handler.py` (fetching), and `web_parser.py` (parsing).
* Scrapers are executed via `python -m scrapers.<municipality>.<scraper> --output FILE|GCS|STDOUT`.
* A general Scraper endpoint will be added soon via `python -m scrapers --city LAVAL --output FILE`.

### 4. Data

* JSONL or JSON files are saved under `data/<municipality>/<scraper>/`.
* `RawDocument` schema is used for standardized output.

### 5. Jobs

* (TO DO) YAML files for CI/CD or cron jobs to schedule scraper runs.

## Running Locally (Development)

1. Install Python 3.11 and dependencies: (requires Ubuntu apt)

```bash
chmod +x setup_python.sh
./setup_python.sh
```

2. Activate virtual environment:

```bash
source venv/bin/activate
```

3. Run a scraper:

```bash
python3.11 -m scrapers.laval.council.main --output FILE
python3.11 -m scrapers --city LAVAL --output FILE
```

4. Output will be stored under `data/laval/council/` or on GCS.

## Running with Docker

1. Build Docker image:

```bash
docker build -t scraper_service .
```

2. Run Docker container:

```bash
sudo docker run --rm -it \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/config:/app/config \
  scraper_service:latest --output FILE
```
### Note 
When running the container, data/ and config/ are typically mounted from the host to allow reading/writing files without rebuilding the image
```
--rm removes the container after it exits.

-it gives interactive terminal access.

The -v flags mount host folders inside the container.

The last part is the command executed inside the containe
```

3. The `data` folder is mounted for persistent storage.

## CLI Options

* `--output`: `FILE`, `STDOUT`, `GCS`
* `--municipality`: specifies which municipality's scrapers to run (planned for future nested module execution)

## Development Guidelines

* Follow [Code Standards](https://github.com/MuneraCappin/PermitParser/wiki/Code-Standards)
* Use `RawDocument` schema for all scraper outputs.
* Unit tests located under `test/Unit Tests/`.

## Notes

* All scrapers are modular and can be extended for new municipalities.
* Browser interactions use Playwright for JS-rendered pages.