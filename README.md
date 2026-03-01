# AI News Aggregator

AI News Aggregator is a Python-based pipeline that collects AI news from multiple sources, processes the content, generates concise digests with OpenAI, ranks the most relevant items for the user, and sends a daily email summary.

The project is built around a simple idea: pull raw AI updates from trusted sources, enrich the content, store everything in Postgres, and turn that raw feed into a short, useful daily briefing.

## What This Project Does

- Scrapes recent videos from configured YouTube channels
- Scrapes recent updates from OpenAI and Anthropic
- Extracts YouTube transcripts when available
- Converts Anthropic article pages into markdown content
- Generates short AI-written digests for each article or video
- Ranks digests based on the target user profile
- Builds and sends an email digest with the top results

## Core Workflow

The full daily pipeline is:

1. Scrape content from YouTube, OpenAI, and Anthropic
2. Store raw source data in Postgres
3. Enrich source content with transcripts and markdown
4. Generate structured digests using OpenAI
5. Rank the digests for the user profile
6. Format the final email in markdown and HTML
7. Send the daily email through Gmail SMTP

## Tech Stack

- Python 3.12+
- PostgreSQL
- SQLAlchemy
- OpenAI API
- Gmail SMTP
- Docker Compose for local Postgres

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/SK2837/AI-News-Aggregator.git
cd AI-News-Aggregator
```

### 2. Install dependencies

If `uv` is installed:

```bash
uv sync
```

If you want to use the existing virtual environment directly:

```bash
./.venv/bin/python --version
```

### 3. Create the environment file

Create `.env` in the project root using the sample values from `app/example.env`.

Required variables:

```env
OPENAI_API_KEY=

MY_EMAIL=
APP_PASSWORD=

POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=ai_news_aggregator
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
```

Notes:

- `OPENAI_API_KEY` is required for digest generation, ranking, and email introduction generation
- `APP_PASSWORD` must be a Gmail App Password, not your regular Gmail password
- `.env` is ignored by git and should not be committed

### 4. Start PostgreSQL

```bash
docker compose -f docker/docker-compose.yml up -d
```

### 5. Create the tables

```bash
./.venv/bin/python app/database/create_tables.py
```

## Running the Project

### Run the full pipeline

```bash
./.venv/bin/python main.py
```

Or with custom values:

```bash
./.venv/bin/python main.py 24 10
```

- `24` = look back 24 hours
- `10` = include top 10 items in the email

### Run individual modules

Scrape source data:

```bash
./.venv/bin/python -m app.runner
```

Process Anthropic markdown:

```bash
./.venv/bin/python -m app.services.process_anthropic
```

Process YouTube transcripts:

```bash
./.venv/bin/python -m app.services.process_youtube
```

Generate digests:

```bash
./.venv/bin/python -m app.services.process_digest
```

Rank and send email:

```bash
./.venv/bin/python -m app.services.process_email
```

## Database Tables

The project creates and uses these tables:

- `youtube_videos`
- `openai_articles`
- `anthropic_articles`
- `digests`

## Project Structure

```text
AI-News-Aggregator/
├── app/
│   ├── agent/
│   │   ├── curator_agent.py
│   │   ├── digest_agent.py
│   │   └── email_agent.py
│   ├── database/
│   │   ├── connection.py
│   │   ├── create_tables.py
│   │   ├── models.py
│   │   └── repository.py
│   ├── profiles/
│   │   └── user_profile.py
│   ├── scrapers/
│   │   ├── anthropic.py
│   │   ├── openai.py
│   │   └── youtube.py
│   ├── services/
│   │   ├── email.py
│   │   ├── process_anthropic.py
│   │   ├── process_curator.py
│   │   ├── process_digest.py
│   │   ├── process_email.py
│   │   └── process_youtube.py
│   ├── config.py
│   ├── daily_runner.py
│   └── runner.py
├── docker/
│   └── docker-compose.yml
├── main.py
├── pyproject.toml
└── README.md
```

## Folder Explanation

### `app/scrapers`

Contains source-specific scrapers.

- `youtube.py`: fetches recent videos and transcripts
- `openai.py`: fetches OpenAI articles
- `anthropic.py`: fetches Anthropic articles and converts article pages to markdown

### `app/database`

Handles database setup and persistence.

- `connection.py`: builds the SQLAlchemy database connection
- `models.py`: defines the database tables
- `repository.py`: provides reusable database operations
- `create_tables.py`: creates tables in Postgres

### `app/agent`

Contains OpenAI-powered logic.

- `digest_agent.py`: creates digest title and summary content
- `curator_agent.py`: ranks digests for the user profile
- `email_agent.py`: writes the email introduction and final digest structure

### `app/services`

Contains workflow-level processing steps.

- `process_anthropic.py`: fills markdown for Anthropic articles
- `process_youtube.py`: fills YouTube transcripts
- `process_digest.py`: creates digests for source content
- `process_curator.py`: ranks recent digests
- `process_email.py`: builds and sends the final email
- `email.py`: low-level email sending and HTML formatting helpers

### `app/profiles`

Stores the user profile used for personalization and ranking.

### `app/config.py`

Stores application-level configuration such as the list of YouTube channel IDs.

### `app/runner.py`

Runs the scraper layer and stores raw source data.

### `app/daily_runner.py`

Runs the full end-to-end daily pipeline.

### `main.py`

Simple entrypoint that triggers the daily pipeline.

## Common Issues

### Relative import error

Do not run package files like this:

```bash
python app/runner.py
```

Use module execution instead:

```bash
./.venv/bin/python -m app.runner
```

### OpenAI 401 Unauthorized

This means `OPENAI_API_KEY` is missing or empty in `.env`.

### Gmail SMTP authentication failed

This means `MY_EMAIL` or `APP_PASSWORD` is incorrect. Use a Gmail App Password, not your normal account password.

### Postgres connection failed

This usually means the database is not running on `localhost:5432` or the `.env` credentials do not match your Postgres setup.

## Simple System Design Architecture

```text
                +-------------------+
                |   YouTube RSS     |
                +-------------------+
                          |
                          v
                +-------------------+
                | YouTube Scraper   |
                +-------------------+
                          |
                          v
                +-------------------+
                | youtube_videos    |
                +-------------------+

                +-------------------+
                | OpenAI Articles   |
                +-------------------+
                          |
                          v
                +-------------------+
                | OpenAI Scraper    |
                +-------------------+
                          |
                          v
                +-------------------+
                | openai_articles   |
                +-------------------+

                +-------------------+
                | Anthropic Posts   |
                +-------------------+
                          |
                          v
                +-------------------+
                | Anthropic Scraper |
                +-------------------+
                          |
                          v
                +-------------------+
                | anthropic_articles|
                +-------------------+

                          |
                          v
        +-------------------------------------------+
        | Services Layer                            |
        | - process_youtube                         |
        | - process_anthropic                       |
        | - process_digest                          |
        | - process_curator                         |
        | - process_email                           |
        +-------------------------------------------+
                          |
                          v
        +-------------------------------------------+
        | OpenAI Agents                             |
        | - Digest generation                       |
        | - Ranking / curation                      |
        | - Email introduction generation           |
        +-------------------------------------------+
                          |
                          v
                +-------------------+
                |      digests      |
                +-------------------+
                          |
                          v
                +-------------------+
                |   Email Output    |
                | Markdown + HTML   |
                +-------------------+
                          |
                          v
                +-------------------+
                | Gmail SMTP Send   |
                +-------------------+
```

## Summary

This project is a small end-to-end AI content pipeline: scrape, enrich, summarize, rank, and email. The codebase is organized cleanly by responsibility, so each layer can be run and debugged independently.
