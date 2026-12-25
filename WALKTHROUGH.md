# Moara Research Agent: Simple Step-by-Step Guide

This project is a small research assistant written in Python. It reads a collection of fictional source records, finds records that match a question, and returns structured evidence.

The app has two modes:

1. **Offline mode** searches the local JSON file with keyword matching. It does not need a model key or internet access.
2. **Gemini mode** asks Google Gemini to choose search queries, runs one local search tool, and creates a cited summary. This mode needs optional packages and a Gemini API key.

This guide is for absolute beginners and developers who already know some programming. You do not need to understand AI agents before starting. By following the numbered steps, you will run the application and understand how a browser request travels through the Python code.

The first working result is the browser showing evidence for the fictional Aurora Lab sample question.

## What you will learn

By the end, you will be able to:

- Create and use a Python virtual environment.
- Run a FastAPI application with Uvicorn.
- Read Pydantic models that validate incoming and outgoing data.
- Search local JSON records with a small Python function.
- Call an API endpoint from the browser or a terminal.
- Understand one LangChain tool and one bounded LangGraph workflow.
- Run and add pytest tests.
- Protect API credentials in a local environment file.

## The Simple Concept

A normal Python function can already search local records. A tool-using agent adds a model decision step: the model can request a search, the application executes that search, and the model receives the result before responding.

Think of a library assistant:

1. A person asks a question.
2. The assistant checks a card catalog.
3. The assistant finds one or more relevant cards.
4. The assistant reads the excerpts.
5. The assistant explains what the cards support.
6. The assistant says when there is no evidence.

The project follows the same idea, but the cards are records in `data/sample_sources.json`.

```mermaid
flowchart LR
    Question["Question"] --> Entry["FastAPI route"]
    Entry --> Mode{"Select mode"}
    Mode -->|Offline| Search["Local keyword search"]
    Mode -->|Gemini| Agent["LangGraph and Gemini"]
    Agent --> Tool["Local search tool"]
    Tool --> Agent
    Search --> Report["Evidence and summary"]
    Agent --> Report
    Report --> Browser["Browser or API caller"]
```

Important terms:

- **Endpoint**: a URL that accepts an application action, such as `POST /research`.
- **Model**: a Pydantic data shape or, in Gemini mode, a hosted language model.
- **Tool**: a Python function that the application exposes for a model to request.
- **State**: temporary data passed between the LangGraph workflow steps.
- **Evidence**: a source record or excerpt returned by the application.

## Before you begin

### Required

- Python **3.11 or newer**.
- `pip`, the Python package installer.
- Python's `venv` module for an isolated local environment.
- A terminal: Windows PowerShell or a macOS/Linux shell.

### Required only for Gemini mode

- The optional dependencies in `requirements-gemini.txt`.
- Network access.
- A Google Gemini API key.
- A Gemini model name accepted by the configured provider.

Offline mode needs no API key, external service, database, or network access.

The repository contains both dependency files:

- `requirements.txt`: FastAPI, Uvicorn, Pydantic, python-dotenv, HTTPX, and pytest.
- `requirements-gemini.txt`: installs `requirements.txt` and adds LangChain, LangGraph, and the Google Gemini integration.

## Step-by-Step Setup

### 1. Open the project

Open a terminal in the repository folder containing `README.md`, `app`, `data`, and `tests`.

### 2. Create a Python environment

**Windows PowerShell**

```powershell
py -3 -m venv .venv
```

**macOS or Linux**

```bash
python3 -m venv .venv
```

This creates a local `.venv` directory. It is ignored by Git and should not be committed.

### 3. Install dependencies

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS or Linux**

```bash
python -m pip install -r requirements.txt
```

For the offline app and tests, stop at this step.

To add Gemini support later:

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-gemini.txt
```

**macOS or Linux**

```bash
python -m pip install -r requirements-gemini.txt
```

### 4. Configure Gemini only if needed

No `.env` file is required for offline mode.

For Gemini mode, copy the placeholder file:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS or Linux**

```bash
cp .env.example .env
```

Create your own key through [Google AI Studio](https://aistudio.google.com/apikey). Put only your own value in the ignored `.env` file:

```dotenv
GEMINI_API_KEY=replace_with_your_own_key
GEMINI_MODEL=gemini-4-hydrogen
```

The code accepts `GEMINI_API_KEY` or `GOOGLE_API_KEY`. `GEMINI_MODEL` is optional. Never commit the populated `.env` file or place a real key in walkthrough examples.

The app loads `.env` with `python-dotenv` in `app/main.py`.

### 5. Prepare the sample data

No build step or database setup is required. The application reads `data/sample_sources.json` at runtime.

The file contains fictional records with source IDs such as `FIC-01`. The URLs use the `.example` domain and are not live research sources.

### 6. Run the offline tests

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

**macOS or Linux**

```bash
python -m pytest -q
```

The suite contains nine tests. Without the optional LangChain and LangGraph packages, the two agent tests skip. The remaining tests use the offline app and local HTTP test transport.

### 7. Build no generated resources

There is no frontend build, database migration, or generated bundle. The HTML interface already exists at `app/frontend/index.html`.

### 8. Start the application

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

**macOS or Linux**

```bash
python -m uvicorn app.main:app --reload
```

Uvicorn starts the FastAPI object named `app` from `app/main.py`. `--reload` restarts the server after Python file changes during development.

### 9. Open the application

Open <http://127.0.0.1:8000>.

1. Leave **Offline** selected.
2. Review or keep the prefilled research question.
3. Select **Research**.
4. Confirm that the result includes the fictional evidence IDs `FIC-01` and `FIC-02`.

You can also open:

- <http://127.0.0.1:8000/health> for `{"status":"ok"}`
- <http://127.0.0.1:8000/docs> for FastAPI's interactive API page

## How one complete action travels through the project

This example traces an offline question submitted through the browser.

### Step 1: The browser sends the request

The HTML page in `app/frontend/index.html` reads the question and selected mode. It sends:

```json
{
  "question": "What safety checks did fictional Aurora Lab use in its 2024 demo?",
  "mode": "offline"
}
```

It uses JavaScript `fetch` to send this JSON to `POST /research`.

### Step 2: FastAPI receives the request

`app/api/routes.py` receives the request through `research(request)`.

The request is a `ResearchRequest` Pydantic model. `app/models.py` requires:

- `question`: a string of 8–500 characters containing something other than whitespace.
- `mode`: exactly `offline` or `gemini`.

Invalid input produces HTTP status `422`.

### Step 3: The mode is dispatched

`run_research` in `app/research.py` checks `request.mode`.

Offline mode:

1. Loads `data/sample_sources.json`.
2. Validates each object as a `SourceRecord`.
3. Removes common stop words and short tokens from the question.
4. Compares the remaining question words with each source title, excerpt, and topics.
5. Ranks records by the number of matching words.
6. Returns up to five matches.

### Step 4: Evidence is created

Matching sources become `EvidenceRecord` objects. These contain the source ID, title, URL, publication date, and excerpt.

The offline summary is fixed by `_offline_summary`. It does not use an external language model.

### Step 5: Gaps are calculated

If no evidence is found, `run_research` creates a `ResearchGap` record. If evidence exists, the gap list stays empty.

### Step 6: The response is returned

FastAPI returns a Pydantic `ResearchReport` as JSON. The browser formats it with `JSON.stringify` and displays it in the page.

### Gemini workflow

Gemini mode follows a longer path:

1. `run_research` calls `run_gemini_agent`.
2. `run_gemini_agent` checks `GEMINI_API_KEY` or `GOOGLE_API_KEY`.
3. It creates `ChatGoogleGenerativeAI`.
4. LangGraph sends the question to the model.
5. The model may request `search_sample_sources`.
6. The ToolNode executes that Python search against the local JSON file.
7. Evidence is deduplicated by source ID.
8. The graph stops after at most two tool rounds.
9. The model receives the collected evidence and writes a summary.

Gemini mode also searches only the fictional local collection. It does not perform live web search.

```mermaid
sequenceDiagram
    participant Browser
    participant FastAPI
    participant Research
    participant LangGraph
    participant Gemini
    Browser->>FastAPI: POST /research
    FastAPI->>Research: Validate and dispatch
    Research->>LangGraph: mode = gemini
    LangGraph->>Gemini: Question and tool definition
    Gemini-->>LangGraph: Search tool call
    LangGraph->>Research: Execute local search
    Research-->>LangGraph: Fictional evidence
    LangGraph->>Gemini: Evidence for synthesis
    Gemini-->>LangGraph: Cited summary
    LangGraph-->>FastAPI: AgentResult
    FastAPI-->>Browser: ResearchReport JSON
```

## How the files fit together

| File or folder | Responsibility | Relationship to the workflow |
|---|---|---|
| `app/main.py` | Creates the FastAPI app and loads `.env`. | Entry point for Uvicorn; serves `/`, `/health`, and the API router. |
| `app/api/routes.py` | Defines `POST /research`. | Converts route errors into HTTP responses and calls `run_research`. |
| `app/models.py` | Defines Pydantic request, source, evidence, and report classes. | Validates data at the API boundary and inside the workflow. |
| `app/research.py` | Loads sources, searches them, creates gaps, and selects offline or Gemini mode. | Main application workflow. |
| `app/agent.py` | Defines the optional LangChain tool and LangGraph workflow. | Used only for Gemini mode. |
| `app/frontend/index.html` | Provides the browser form and JavaScript request code. | Sends requests and displays JSON responses. |
| `data/sample_sources.json` | Stores the three fictional source records. | Supplies offline evidence and Gemini tool results. |
| `tests/test_research.py` | Tests loading, search, and mode dispatch. | Verifies local workflow behavior. |
| `tests/test_api.py` | Tests HTTP endpoints and validation. | Runs the FastAPI app through an in-memory HTTP transport. |
| `tests/test_agent.py` | Tests the LangGraph workflow with fake model objects. | Makes no live Gemini request. |
| `requirements.txt` | Defines the default dependencies. | Installs everything needed for offline mode. |
| `requirements-gemini.txt` | Adds the optional Gemini and agent dependencies. | Installs LangChain, LangGraph, and the Gemini integration. |
| `.env.example` | Shows placeholder Gemini environment values. | Copy this to `.env` only for Gemini mode. |
| `.gitignore` | Excludes `.env`, `.venv`, caches, private data, and reports. | Keeps local secrets and generated files out of normal Git results. |

## Scripts and logic walkthrough

## Script 1: Application entry point

Open `app/main.py`.

This script creates the FastAPI application and starts configuration loading.

Its main lines perform these actions:

1. Import `load_dotenv` and read the local `.env` file.
2. Import the API router.
3. Create `FastAPI(title="Moara Research Agent")`.
4. Include the `/research` route.
5. Point to `app/frontend/index.html`.
6. Define `/health` and `/`.

`load_dotenv()` runs before the application handles requests. This makes a local Gemini key available to `run_gemini_agent`.

The `/` route returns `FileResponse`, which sends the HTML file instead of JSON.

The `/health` route returns a dictionary. FastAPI converts it to JSON.

## Script 2: API route

Open `app/api/routes.py`.

The router declares `POST /research`.

1. FastAPI parses the JSON body.
2. Pydantic creates a `ResearchRequest`.
3. `run_research(request)` executes the selected workflow.
4. `RuntimeError` exceptions become HTTP `503` responses.
5. A valid result is returned as a `ResearchReport`.

Missing questions or blank questions fail Pydantic validation before the route logic runs. FastAPI normally returns status `422`.

Gemini mode returns `503` when the key is missing or the optional packages are unavailable. That HTTP behavior is implemented in `app/research.py` and `app/agent.py`.

## Script 3: Data and response models

Open `app/models.py`.

This file defines the application's typed records:

- `ResearchRequest`: question and mode.
- `ResearchTask`: a task description, priority, and status.
- `ResearchPlan`: the original question and planned task checklist.
- `SourceRecord`: the complete local source shape.
- `EvidenceRecord`: the evidence fields returned to callers.
- `ResearchGap`: an unanswered sub-question and a missing-evidence reason.
- `ResearchReport`: the complete API response.
- `AgentResult`: the Gemini summary, evidence, and search-query log.

Pydantic validates the shapes and types. The `@field_validator` method on `ResearchRequest.question` rejects strings containing only whitespace.

The returned plan is currently a fixed demonstration plan created in `app/research.py`. It is not generated by Gemini.

## Script 4: Local search and dispatch

Open `app/research.py`.

The script starts by defining `SOURCES_FILE`, which points to `data/sample_sources.json`.

`load_sources`:

1. Opens the JSON file.
2. Requires a top-level list.
3. Converts each item to `SourceRecord`.
4. Raises `ValueError` if the file has an invalid shape.

`search_sources`:

1. Converts the question to a set of useful lowercase words.
2. Ignores configured stop words and one-character tokens.
3. Converts each source title, excerpt, and topics to the same word form.
4. Counts shared terms.
5. Skips sources with no match.
6. Sorts by descending match count and then source ID.
7. Returns at most five sources by default.

`run_research` dispatches between modes:

- In `offline` mode, it performs local search and creates evidence records.
- In `gemini` mode, it imports `run_gemini_agent` and uses the agent result.

The offline summary says how many matches were found. It does not produce a separate model-written conclusion.

The script also creates a gap when no evidence was found.

## Script 5: Optional Gemini agent

Open `app/agent.py`.

This module is loaded for Gemini mode. It does not affect the local offline path until Gemini is selected.

`run_gemini_agent`:

1. Reads `GEMINI_API_KEY` or `GOOGLE_API_KEY`.
2. Rejects a missing key or the example placeholder.
3. Imports the optional LangChain Gemini package.
4. Creates `ChatGoogleGenerativeAI`.
5. Calls `_run_agent_with_model`.

`_run_agent_with_model` contains the graph.

The inner `search_sample_sources` function:

- Accepts a search query and a limit.
- Limits the result count to five.
- Calls `load_sources` and `search_sources`.
- Converts records to JSON.

The graph state contains:

- the question;
- messages;
- evidence;
- search queries;
- the tool-round count;
- the final summary.

The graph nodes perform these jobs:

- `agent_node` asks the model whether it wants to call a tool.
- `execute_tools` runs the requested tool and stores evidence.
- `route_after_agent` sends the workflow back to tools or to synthesis.
- `synthesize` creates the final answer from collected evidence.

The workflow allows at most two tool rounds. Search results are deduplicated by `source_id`.

If no evidence is found, synthesis returns an explicit no-evidence summary instead of inventing facts.

## Script 6: Browser interface

Open `app/frontend/index.html`.

The page contains:

- a text area for the question;
- a mode selector;
- a research button;
- a `pre` element for returned JSON.

The JavaScript handler:

1. Disables the button while a request is running.
2. Sends `POST /research` with a JSON body.
3. Parses the JSON response.
4. Throws an error when the HTTP status is not successful.
5. Displays the formatted report or error.
6. Re-enables the button.

## Script 7: Tests

Open the `tests` folder.

`test_research.py` verifies:

- the sample source flow;
- source IDs and evidence URLs;
- a report with no evidence gaps;
- unmatched-question behavior.

`test_api.py` verifies:

- `/health`;
- `/research` in offline mode;
- missing and blank questions;
- the missing-key Gemini `503` response.

`test_agent.py` uses fake model objects. It verifies:

- a tool call searches local records;
- evidence IDs are retained;
- the graph stops after two search rounds;
- no live Gemini call is made.

The agent tests call `pytest.importorskip("langchain_core")` and `pytest.importorskip("langgraph")`, so they skip when those optional packages are absent.

## Practical exercises

### Exercise 1: Add a clearly fictional source

File: `data/sample_sources.json`

Add one object with a unique `source_id`, title, `.example` URL, date, excerpt, and topic list.

Safe check:

1. Restart Uvicorn if it is running with `--reload` if the reload does not detect the change.
2. Ask a question that uses words from the new record.
3. Confirm the new source ID appears in the evidence.

Do not use real-world claims or real URLs unless you intend to replace the fictional sample.

### Exercise 2: Change the browser label

File: `app/frontend/index.html`

Change a visible phrase such as `Search a small fictional source collection` to describe the app in your own words.

No data or API change is required. Refresh the browser. Restart the server only if the HTML file is not reloaded.

### Exercise 3: Add a search test

File: `tests/test_research.py`

Add a test that calls `search_sources` with a known question and asserts the expected source ID.

Run:

**Windows**

```powershell
.\.venv\Scripts\python.exe -m pytest -q tests/test_research.py
```

**macOS/Linux**

```bash
python -m pytest -q tests/test_research.py
```

### Exercise 4: Test the no-evidence path

File: `tests/test_research.py`

Use a question that intentionally does not share words with the sample sources. Assert that:

- `report.evidence` is empty;
- `report.gaps` has one item;
- the gap reason is `no_matching_sources`.

The existing unmatched `Moonbase Zeta` test already demonstrates this pattern. Running the test requires no API key.

## Use the interface or API directly

### Browser

Open <http://127.0.0.1:8000>.

### Health endpoint

```text
GET /health
```

Response:

```json
{
  "status": "ok"
}
```

### Research endpoint

```text
POST /research
```

Content type: `application/json`

Offline request:

```json
{
  "question": "What safety checks did fictional Aurora Lab use in its 2024 demo?",
  "mode": "offline"
}
```

Example response fields:

```json
{
  "question": "What safety checks did fictional Aurora Lab use in its 2024 demo?",
  "mode": "offline",
  "summary": "Found 2 matching fictional source(s). The evidence excerpts below are the source-backed results; offline mode does not generate a separate model-written conclusion.",
  "plan": {
    "original_question": "What safety checks did fictional Aurora Lab use in its 2024 demo?",
    "tasks": [
      {
        "question": "Find sample sources that match the research question.",
        "priority": "high",
        "status": "done"
      },
      {
        "question": "Keep source excerpts and their citations together.",
        "priority": "medium",
        "status": "done"
      },
      {
        "question": "Report when the sample collection has no matching evidence.",
        "priority": "low",
        "status": "done"
      }
    ]
  },
  "evidence": [
    {
      "source_id": "FIC-01",
      "title": "Aurora Lab fictional demo notes (2024)",
      "source_url": "https://aurora-lab.example/fictional-demo-2024",
      "published_on": "2024-06-15",
      "excerpt": "In this fictional demo, Aurora Lab ran a refusal check and an unsafe-instruction check on 40 scripted prompts."
    },
    {
      "source_id": "FIC-02",
      "title": "Aurora Lab fictional evaluation card",
      "source_url": "https://aurora-lab.example/fictional-evaluation-card",
      "published_on": "2024-07-02",
      "excerpt": "The fictional evaluation card says reviewers manually checked answers for unsupported claims and recorded six flagged outputs."
    }
  ],
  "gaps": [],
  "search_queries": [
    "What safety checks did fictional Aurora Lab use in its 2024 demo?"
  ]
}
```

Gemini request:

```json
{
  "question": "What safety checks did fictional Aurora Lab use in its 2024 demo?",
  "mode": "gemini"
}
```

This request requires the optional packages and a private valid key in `.env`. It returns `503` if credentials or packages are unavailable.

### Validation behavior

- Missing question: HTTP `422`.
- Blank or whitespace-only question: HTTP `422`.
- Question under 8 characters: HTTP `422`.
- Question over 500 characters: HTTP `422`.
- Mode outside `offline` or `gemini`: HTTP `422`.
- Gemini key missing: HTTP `503`.

## Check before committing

Run the complete test suite:

**Windows**

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

**macOS/Linux**

```bash
python -m pytest -q
```

If Git is available, inspect changes without destroying work:

```bash
git status --short
git diff -- README.md WALKTHROUGH.md
```

Keep private:

- `.env`
- real Gemini or Google API keys
- private source data
- local virtual environments

These entries are ignored through `.gitignore`:

- `.env` and `.env.*`, except `.env.example`
- `.venv/` and `venv/`
- Python and pytest caches
- private data, indexes, reports, and SQLite files

Do not commit populated credential files or `.venv`. No license file is present, so do not publish or redistribute the project as licensed by you unless you have the right to do so.

## Common problems

| Symptom | Likely cause | Check or fix |
|---|---|---|
| `python` or `py` is not recognized | Python is not installed or not on `PATH` | Install Python 3.11+, reopen the terminal, and verify `py -3 --version` or `python3 --version`. |
| `No module named fastapi` | Dependencies are not installed in the active environment | Run the appropriate `pip install -r requirements.txt` command. |
| PowerShell cannot run `.venv\Scripts\Activate.ps1` | PowerShell execution policy blocks activation | Use `.\.venv\Scripts\python.exe` directly, as this guide shows. |
| Port 8000 is busy | Another process uses port 8000 | Stop that process or start Uvicorn with `--port 8001`. Open `http://127.0.0.1:8001`. |
| Browser reports a missing page | Uvicorn is stopped or started in the wrong folder | Run Uvicorn from the repository root and open port 8000. |
| HTTP `422` | JSON is missing fields or has an invalid value | Check that `question` is 8–500 characters and `mode` is `offline` or `gemini`. |
| HTTP `503` in Gemini mode | The key or optional packages are missing | Install `requirements-gemini.txt`, create `.env` from `.env.example`, and set a private key. Restart Uvicorn. |
| Gemini reports a model error | The configured model name or provider account is unavailable | Verify `GEMINI_MODEL`, account access, quotas, and provider availability. Do not change the key while sharing logs publicly. |
| Search finds no evidence | The question has no shared terms with the three records | Try the prefilled fictional Aurora Lab question or add a clearly fictional source. |
| Agent tests are skipped | Optional LangChain or LangGraph packages are not installed | Install `requirements-gemini.txt`, then rerun pytest. |

## Limits and next steps

### Implemented limitations

- Keyword overlap can miss synonyms and weakly rank unrelated records.
- Offline mode has only the three records in `data/sample_sources.json`.
- Gemini mode searches the same local collection; it has no live web search.
- The graph does not persist state or checkpoints.
- The app has no authentication, authorization, database, rate limits, or cost limits.
- Gemini summaries can overstate or misread evidence.
- The repository has no user authentication or private-data isolation.
- The repository has no license file.

### Possible next steps

These are ideas, not implemented features:

- Add embedding or full-text search.
- Add a document upload or indexing workflow.
- Add more tools and conditional branches.
- Add authentication and user-specific evidence filtering.
- Add durable LangGraph checkpoints.
- Add human approval before external actions.
- Add monitoring and model-output evaluation.
- Add a separate concept handbook if this project grows beyond the walkthrough.

Continue with [README.md](./README.md) for a repository overview and setup summary.
