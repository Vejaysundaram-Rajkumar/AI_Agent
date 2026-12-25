# Moara Research Agent | VJ Builds

Moara Research Agent is a small Python research-assistant example. It searches a fictional local source collection, returns structured evidence, and optionally uses Google Gemini through LangChain and LangGraph to synthesize an evidence-based summary.

This project demonstrates an end-to-end application that is useful for learning:

- deterministic search and Pydantic data models;
- FastAPI HTTP APIs and a browser interface;
- LangChain tools and LangGraph stateful workflows;
- evidence citations, bounded tool loops, and no-evidence handling.

The primary technologies are Python, FastAPI, Pydantic, LangChain, LangGraph, Gemini, HTML, JavaScript, and pytest.

## Three Ways to Learn

### 01. End-to-End Implementation

This repository contains the complete, practical implementation. Explore the source, run it locally, and use the finished offline and optional Gemini paths together.

The offline path loads fictional records from `data/sample_sources.json`, scores them with keyword overlap, and returns matching evidence without an API key or network access. Gemini mode can call a bounded local search tool, collect evidence, and synthesize a cited answer.

### 02. Code Walkthrough - Your Implementation Companion

Follow [WALKTHROUGH.md](./WALKTHROUGH.md), a step-by-step coding workbook that builds the implementation in lessons.

It explains the project structure, important files, function responsibilities, and request-to-response workflow. It also provides coding exercises, testing checkpoints, troubleshooting guidance, and examples for adapting the pattern to another project.

### 03. Concept Handbook - Understand the Supporting Concepts

A separate concept handbook is not currently included in this repository. The concept foundations are integrated throughout [WALKTHROUGH.md](./WALKTHROUGH.md), especially in its mental-model, architecture, testing, limitations, and adaptation sections.

## How to Use This Repository

1. Start with [WALKTHROUGH.md](./WALKTHROUGH.md) to learn the agent, tool, evidence, and workflow concepts.
2. Explore the end-to-end implementation and run the offline example.
3. Work through the walkthrough lessons to implement your own version.
4. Experiment with the source data, search behavior, graph, API, and tests.

Experienced developers can start directly with the source code and use the walkthrough as a reference.

## Getting Started

### Prerequisites

- Python 3.11 or newer.
- Windows PowerShell, macOS, or Linux.
- `pip` and `venv`, normally included with Python.
- A Google Gemini API key only for the optional Gemini mode.

The default offline mode needs no external service and searches only local fictional data.

### Clone the Repository

This workspace does not contain Git remote metadata, so the exact clone URL could not be verified. Replace `<repository-url>` with the URL of your published repository:

```bash
git clone <repository-url>
cd AI_Agent
```

If you already have the project folder, open a terminal in that folder and continue below.

### Install Dependencies

For the offline application and tests:

**Windows PowerShell**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

For Gemini mode, activate the environment and install the optional packages:

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-gemini.txt
```

**macOS or Linux**

```bash
python -m pip install -r requirements-gemini.txt
```

### Environment Configuration

Gemini mode is optional. Create a local `.env` file from the example:

**Windows PowerShell**

```powershell
Copy-Item .env.example .env
```

**macOS or Linux**

```bash
cp .env.example .env
```

Create your own key at [Google AI Studio](https://aistudio.google.com/apikey), then replace the placeholder in `.env`:

```dotenv
GEMINI_API_KEY=replace_with_your_own_key
GEMINI_MODEL=gemini-4-hydrogen
```

The application reads `GEMINI_API_KEY` or `GOOGLE_API_KEY`. `GEMINI_MODEL` is optional and controls the model name passed to LangChain. The supplied example is the project's configured default.

Never commit real credentials or a populated `.env` file. `.env` is ignored by this repository through `.gitignore`; keep `.env.example` as placeholders only.

Gemini mode makes an external model request and may use quota or incur charges. Offline mode does not require this configuration.

### Run the Application

**Windows PowerShell**

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload
```

**macOS or Linux**

```bash
python -m uvicorn app.main:app --reload
```

Open <http://127.0.0.1:8000>.

- Select **Offline** for local deterministic search.
- Select **Gemini agent** to use the optional LangChain/LangGraph flow.
- The prefilled question uses fictional Aurora Lab records.
- Open <http://127.0.0.1:8000/docs> for the FastAPI interactive API documentation.
- Open <http://127.0.0.1:8000/health> to verify that the app is running.

The main HTTP route is `POST /research`. It accepts a JSON body such as:

```json
{
  "question": "What safety checks did fictional Aurora Lab use in its 2024 demo?",
  "mode": "offline"
}
```

Use `"mode": "gemini"` to select Gemini mode. Questions must contain 8–500 characters and be selected from `offline` or `gemini`.

### Run Tests

```bash
python -m pytest -q
```

On Windows, use `.\.venv\Scripts\python.exe -m pytest -q`. The test suite covers local search, Pydantic/API behavior, missing evidence, missing Gemini credentials, and the bounded LangGraph tool loop.

## Architecture and Workflow

The application has one FastAPI process with an HTML browser client and two research modes.

```mermaid
flowchart TD
    Browser["Browser: app/frontend/index.html"] -->|"POST /research"| API["FastAPI: app/api/routes.py"]
    API --> Research["run_research"]
    Research -->|mode=offline| Search["Load JSON + keyword search"]
    Search --> Evidence["Pydantic evidence records"]
    Research -->|mode=gemini| Agent["LangGraph agent"]
    Agent --> Model["Gemini model"]
    Model -->|"tool call"| Tool["Local search tool"]
    Tool -->|"fictional records"| Agent
    Agent --> Summary["Evidence-based summary"]
    Evidence --> Report["Structured research report"]
    Summary --> Report
    Report --> Browser
```

In offline mode, `app/research.py` loads `data/sample_sources.json`, tokenizes the question and source text, ranks sources by keyword overlap, and converts matches to evidence records.

In Gemini mode, `app/agent.py` creates a LangChain search tool around the same local data. A LangGraph workflow lets the model request searches, executes them, stores deduplicated evidence, and stops after at most two tool rounds. It then asks the model to summarize only the collected evidence.

FastAPI validates requests and responses with Pydantic models in `app/models.py`. The browser sends JSON and renders the returned report.

## Technologies Used

| Technology | Role |
|---|---|
| Python 3.11+ | Application language and runtime |
| FastAPI | HTTP application, routes, validation, and API documentation |
| Uvicorn | ASGI development server |
| Pydantic | Typed request, source, evidence, and report models |
| python-dotenv | Loads local environment variables from `.env` |
| LangChain | Gemini chat-model integration and typed tool definitions |
| LangGraph | Stateful agent nodes, routing, tool loop, and synthesis |
| Google Gemini API | Optional model provider for Gemini agent mode |
| HTML and JavaScript | Browser interface served at `/` |
| pytest and httpx | Local unit, API, and fake-model tests |

## Project Structure

```text
AI_Agent/
├── app/
│   ├── main.py              # FastAPI app, health route, browser route
│   ├── models.py            # Pydantic request, report, source, and evidence models
│   ├── research.py          # Local loading, search, planning, and mode dispatch
│   ├── agent.py             # Optional Gemini, LangChain tool, and LangGraph workflow
│   ├── api/
│   │   └── routes.py        # POST /research route
│   └── frontend/
│       └── index.html       # Browser interface
├── data/
│   └── sample_sources.json  # Fictional source records
├── tests/
│   ├── test_research.py     # Search and offline workflow tests
│   ├── test_api.py          # FastAPI endpoint tests
│   └── test_agent.py        # Fake-model LangGraph tests
├── .env.example             # Placeholder Gemini configuration
├── .gitignore               # Excludes local environments and secrets
├── requirements.txt         # Offline dependencies
├── requirements-gemini.txt  # Optional Gemini/LangChain/LangGraph dependencies
├── WALKTHROUGH.md           # Coding walkthrough and concept guide
└── README.md                # Repository entry point
```

## Limitations and Future Improvements

Current limitations:

- Offline search uses keyword overlap, not semantic search or a real search engine.
- The source collection is intentionally fictional and contains only a few records.
- Neither mode searches the live web.
- Gemini mode has no authentication, rate limits, cost controls, persistent memory, database, or checkpoint storage.
- The LangGraph workflow is in memory and starts fresh for each HTTP request.
- The fixed plan in offline mode is a demonstration checklist, not an AI-generated plan.
- Gemini summaries can overstate or misinterpret evidence; the returned excerpts remain the source of truth.
- The repository has no declared license.

Possible improvements include:

- replace keyword search with embeddings or a document database;
- add documents that users can upload or index;
- add multiple tools and validation branches;
- add authentication, authorization, rate limiting, and timeouts;
- add persistent LangGraph checkpoints;
- add human approval before actions with external side effects;
- improve evaluation, observability, and cost tracking;
- add a dedicated concept handbook if the project expands.

## About VJ Builds

VJ Builds is about learning by building – understanding the concepts, exploring practical implementations and developing the skills to create real-world technology solutions.

Explore the repository, fork it, experiment with the implementation, and build your own version.
