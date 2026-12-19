# AI-Powered Football Analysis Chatbot

**Premier League AI Scout** is a conversational football analytics application built around the English Premier League's 2023/24 season. It combines a Neo4j knowledge graph, Google Gemini, and a Next.js web interface to make structured football statistics accessible through natural-language questions.

Rather than manually writing database queries, users can ask about goal scorers, match results, club performances, player statistics, and tactical approaches. The backend translates supported statistical questions into Cypher queries, retrieves relevant records, and generates readable explanations.

## Dataset at a glance

| Season | Matches | Clubs | Matchweeks | Unique players | Player-match records |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 2023/24 | 380 | 20 | 38 | 734 | 15,180 |

These counts are based on the JSON datasets included in the repository. Player-match records include lineup entries and substitutes; an entry does not necessarily mean that the player appeared on the pitch.

## Features

- **Natural-language to Cypher:** Converts football questions into graph database queries using Gemini.
- **Graph-based statistics:** Retrieves match results and individual performance metrics from Neo4j.
- **Player and team analysis:** Supports goals, assists, passing, defensive actions, expected goals (xG), expected assists (xA), and other available statistics.
- **Tactical intelligence:** Generates contextual explanations of formations, pressing, buildup play, and team styles.
- **Data-backed opinions:** Supports analytical answers to subjective questions using retrieved metrics when the query-based opinion route is selected.
- **Query validation and retry:** Checks generated queries for unsupported operations and common schema errors, and attempts to correct failed queries.
- **Conversational interface:** Includes suggested prompts, follow-up questions, Markdown-formatted answers, loading states, and response regeneration.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| Backend | Python, FastAPI, Pydantic, Uvicorn |
| AI | Google Gemini via the `google-generativeai` SDK |
| Graph database | Neo4j, Cypher |
| Data processing | Python, JSON, Neo4j Python driver |
| UI components | Lucide React, React Markdown |

## System architecture

```mermaid
flowchart TD
    A[User] --> B[Next.js chat interface]
    B -->|POST /chat| C[FastAPI backend]
    C --> D{Question routing}
    D -->|Statistical question| E[Gemini: generate Cypher]
    E --> F[Cypher validation]
    F -->|Accepted read query| G[(Neo4j knowledge graph)]
    G -->|Query results| H[Gemini: summary or opinion]
    F -.->|Rejected query| E
    G -.->|Query error| E
    D -->|Tactical question| I[Tactical analysis engine]
    H --> J[Response]
    I --> J
    J --> B
    K[Historical JSON datasets] --> L[Python data importer]
    L --> G
```

### How requests are processed

1. The frontend sends a question and recent conversation history to the FastAPI backend.
2. The backend identifies tactical keywords and routes the request to tactical analysis or statistical retrieval.
3. For statistical requests, Gemini proposes a Cypher query and any query parameters in JSON format.
4. The query guard checks the statement, rejects certain write and administrative operations, and adds a default result limit when one is missing.
5. An accepted query runs against Neo4j. If execution fails, the backend attempts one model-assisted correction.
6. Retrieved rows are formatted into statistics, a natural-language explanation, or an opinion. The answer is returned to the web interface.

Tactical requests can bypass Neo4j and rely on the model's football knowledge and predefined tactical context. They should not be confused with database-verified statistics.

## Knowledge graph

The graph represents clubs, matches and individual player performances.

```mermaid
flowchart LR
    P["Player<br/>id, name, position, country"]
    M["Match<br/>id, round, date, score"]
    T1["Team<br/>name"]
    T2["Team<br/>name"]
    P -->|"PLAYED_IN<br/>minutes, goals, assists, xG and other stats"| M
    M -->|HOME_TEAM| T1
    M -->|AWAY_TEAM| T2
```

Performance metrics are stored on the `PLAYED_IN` relationship so that individual match statistics can be aggregated across players, clubs, and the season.

| Data category | Examples |
| --- | --- |
| Attacking | Goals, shots, assists, expected goals |
| Creativity and passing | Key passes, accurate passes, crosses, big chances created |
| Defensive performance | Tackles, interceptions, clearances, duels |
| Goalkeeping | Saves, goals prevented, penalty saves |
| Match context | Home and away clubs, score, matchweek, date |
| Player context | Position, country, team, minutes played, substitute status |

The bundled JSON data contains historical records rather than a live feed. The collection scripts refer to SofaScore endpoints; check the applicable data-use terms before collecting or redistributing the dataset.

## Getting started

### Prerequisites

- Git
- Python 3.10+ (a recent Python 3 version is recommended)
- Node.js 20.9+ and npm
- A running Neo4j database (local installation or a cloud instance)
- A Google Gemini API key and access to a compatible Gemini model

The backend and frontend are run separately during local development.

### 1. Clone the repository

```bash
git clone https://github.com/abderahmanezatri-netizen/AI-Powered-Football-Analysis-chatbot.git
cd AI-Powered-Football-Analysis-chatbot
```

### 2. Set up the Python backend

Create and activate a virtual environment.

```bash
python -m venv .venv
```

On Windows using Git Bash:

```bash
source .venv/Scripts/activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

Install the backend dependencies:

```bash
python -m pip install fastapi "uvicorn[standard]" neo4j google-generativeai python-dotenv
```

The repository does not currently include a pinned Python dependency manifest. The existing implementation uses the legacy Google Generative AI SDK; a future migration to the newer Google Gen AI SDK may be needed as model and SDK support changes.

### 3. Configure environment variables

Copy the included example:

```bash
cp .env.example .env
```

Open the root `.env` file and fill in the following:

```dotenv
GOOGLE_API_KEY=YOUR_GOOGLE_API_KEY
GENAI_MODEL=YOUR_AVAILABLE_GEMINI_MODEL
NEO4J_URI=neo4j://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASS=YOUR_NEO4J_PASSWORD
```

For a cloud-hosted Neo4j instance, substitute its provided connection URI and credentials. Set `GENAI_MODEL` to a model available to your API account that supports the existing SDK and JSON response generation.

| Variable | Purpose |
| --- | --- |
| `GOOGLE_API_KEY` | Authentication for Gemini requests |
| `GENAI_MODEL` | Gemini model identifier |
| `NEO4J_URI` | Neo4j connection URI |
| `NEO4J_USER` | Database username |
| `NEO4J_PASS` | Database password |

Keep real API keys and database credentials in your local `.env` file. Never commit them to GitHub.

### 4. Import the dataset into Neo4j

The two required JSON datasets are already in `data/`; no data collection is needed for an initial setup.

The existing `scripts/import_data.py` defines the graph importer but leaves its connection settings empty. To use the importer with the root `.env` file without editing the source or hardcoding credentials, run the following from the repository root in Git Bash, Linux, or macOS:

```bash
python - <<'PY'
import json
import os
from dotenv import load_dotenv
from scripts.import_data import FootballGraph, MATCHES_FILE, PLAYERS_FILE

load_dotenv(".env")

graph = FootballGraph(
    os.environ["NEO4J_URI"],
    (os.environ["NEO4J_USER"], os.environ["NEO4J_PASS"]),
)

try:
    with open(MATCHES_FILE, encoding="utf-8") as file:
        graph.load_matches(json.load(file))

    with open(PLAYERS_FILE, encoding="utf-8") as file:
        graph.load_players(json.load(file))
finally:
    graph.close()
PY
```

Use a database account with write permissions for the import. Afterward, prefer a separate read-only database account for chatbot queries where supported.

To verify the import, run this Cypher in Neo4j Browser against a dedicated, freshly populated database:

```cypher
MATCH (m:Match)
RETURN count(m) AS matches;
```

Expected result: **380**.

```cypher
MATCH (:Player)-[r:PLAYED_IN]->(:Match)
RETURN count(r) AS playerMatchRecords;
```

Expected result: **15,180**.

### 5. Start the FastAPI backend

From the project root, with the virtual environment active:

```bash
python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000 --env-file .env
```

- API: [http://127.0.0.1:8000](http://127.0.0.1:8000)
- Interactive API documentation: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

The `--env-file` option is needed because the application reads configuration from environment variables and does not load the root `.env` file itself.

### 6. Start the frontend

Open a second terminal from the repository root:

```bash
cd frontend
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The frontend currently sends requests directly to `http://127.0.0.1:8000/chat`, and the backend permits requests from `http://localhost:3000`. Use these addresses for the local setup.

## Example questions

| Category | Example |
| --- | --- |
| Goals | Who were the top 10 goal scorers in the 2023/24 season? |
| Matches | What was the score when Arsenal played Chelsea at home? |
| Standings | Show me the league standings for the 2023/24 season. |
| Creativity | Which players had the most key passes? |
| Advanced metrics | What were Erling Haaland's expected goals and goals scored? |
| Opinion | Who was the best player of the season based on the available statistics? |
| Tactical analysis | Explain Arsenal's tactical approach during the 2023/24 season. |

Generated Cypher and AI interpretations may be imperfect. Verify important statistics directly against the underlying dataset.

## API reference

### `POST /chat`

Accepts a natural-language question and optional conversation history.

**Request**

```json
{
  "message": "Who were the top scorers in the 2023/24 season?",
  "history": []
}
```

**Response shape**

```json
{
  "response": "A natural-language answer generated by the backend."
}
```

Successful statistical requests can also return a `raw` field containing the Neo4j results.

To test the API from Git Bash:

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"How many Premier League matches are in the database?","history":[]}'
```

## Project structure

```text
AI-Powered-Football-Analysis-chatbot/
├── app/
│   ├── main.py                         # FastAPI routes and AI query orchestration
│   ├── cypher_guard.py                 # Query validation and execution
│   ├── football_intelligence_engine.py  # Tactical and contextual analysis
│   └── neo4j_client.py                  # Graph database connection
├── data/
│   ├── all_matches_export.txt
│   ├── premier_league_23_24_matchs.json
│   └── premier_league_detailed_players_23_24.json
├── frontend/
│   ├── app/                            # Next.js application and chat page
│   ├── components/                     # UI components
│   ├── public/                         # Static assets
│   ├── package.json
│   └── package-lock.json
├── scripts/
│   ├── import_data.py                  # JSON-to-Neo4j importer
│   ├── PL_seasons_matchs.py             # Historical match collection
│   └── Players_stats.py                 # Historical player statistics collection
├── .env.example
├── .gitignore
├── report.pdf                          # Project report
└── README.md
```

## Limitations and future improvements

- The data covers the 2023/24 Premier League season only; it is not updated in real time.
- Tactical responses can use model knowledge without retrieving database evidence.
- The Cypher guard uses heuristic checks rather than a complete authorization boundary. Production deployments should enforce database-level read-only access, query timeouts, authentication, and rate limits.
- The application uses an external LLM service, so availability, accuracy, and response latency depend partly on the model and API.
- Conversation history is held in frontend memory rather than persistent storage.
- Future enhancements could include additional leagues and seasons, automated query-generation tests, persistent conversations, data visualizations, and configurable API endpoints.

## Data and project documentation

See [report.pdf](report.pdf) for additional project context and design documentation. This repository contains an independent educational football analytics application; it is not an official Premier League or SofaScore product.
