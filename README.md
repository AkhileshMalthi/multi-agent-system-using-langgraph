# Multi-Agent System using LangGraph

A backend service that turns a written request into a researched text, with an approval step before the result is saved. A research step and a writing step run in a LangGraph workflow inside a Celery worker, behind a FastAPI REST API.

## What it does

- Accepts a prompt over HTTP and returns a task ID at once.
- Asks an LLM to pick research topics and a task type: comparison, tutorial, analysis or summary.
- Researches each topic with an LLM call. There is no web search.
- Writes a draft with a prompt template that matches the task type.
- Pauses until the task is approved or rejected.
- Stores task status, result and log entries in PostgreSQL.

## How it works

![Diagram of the API, Celery worker, LangGraph workflow, PostgreSQL task table and Redis](assets/System%20Architecture.png)

Redis is the Celery broker and result backend. It also holds a copy of the research findings, which the writing node reads only if the graph state has none.

The diagram differs from the code in three places:

- Redis receives research results, not agent logs.
- The Celery task code, not the LangGraph nodes, updates PostgreSQL.
- A rejection through the API marks the task as failed without running the `failed` node.

One run, in order:

1. `POST /api/v1/tasks` creates a `PENDING` row and queues a Celery job. The API answers `202`.
2. The worker sets the task to `RUNNING` and starts the graph.
3. The research node asks the LLM for topics, task type and context. If the reply is not valid JSON, keyword matching is used instead.
4. The same node researches the topics one by one. It saves the findings to the graph state and to Redis.
5. The writing node builds a draft from the findings.
6. The approval node calls `interrupt()`. The task becomes `AWAITING_APPROVAL`.
7. `POST /api/v1/tasks/{task_id}/approve` answers the pause:
   - Approved: a second Celery job resumes the graph. The draft is saved as `result` and the task becomes `COMPLETED`.
   - Rejected: the API sets the task to `FAILED`. The graph is not resumed.

## Design decisions

- **Background execution.** The API only records and queues a task, so requests do not wait for LLM calls. Clients poll for the status.
- **Pause inside the graph.** LangGraph's `interrupt()` stops the run before the result is saved. The checkpoint is kept by `MemorySaver`, in the worker's memory.
- **Separate database engines.** The API uses an async SQLAlchemy engine. The worker uses a sync one, to avoid event loop problems in Celery.
- **Switchable LLM provider.** `LLM_PROVIDER` selects Groq (default, `llama-3.3-70b-versatile`) or OpenAI (`gpt-4o-mini`).
- **Retries.** A research call is tried up to 3 times with exponential backoff. A failed start job is retried up to 3 times by Celery.

## Run it locally

You need Docker with Docker Compose, and an API key for Groq or OpenAI.

Create a `.env` file in the repository root with these values:

```bash
LLM_PROVIDER=groq
GROQ_API_KEY=your_groq_api_key_here
DATABASE_URL=postgresql://user:password@db:5432/agent_db
REDIS_URL=redis://redis:6379/0
CELERY_BROKER_URL=redis://redis:6379/1
CELERY_RESULT_BACKEND=redis://redis:6379/2
```

For OpenAI, set `LLM_PROVIDER=openai` and `OPENAI_API_KEY`. Do not copy `.env.example` as it is: its database URL does not match `docker-compose.yml`, and the two Celery variables are missing.

Start the API, worker, PostgreSQL and Redis:

```bash
docker compose up -d --build
```

The API is at `http://localhost:8000`, with interactive docs at `http://localhost:8000/docs`. PostgreSQL and Redis are exposed on ports 5432 and 6379.

Create a task:

```bash
curl -X POST http://localhost:8000/api/v1/tasks \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Compare Redis vs PostgreSQL for caching"}'
```

Check it until the status is `AWAITING_APPROVAL`. Replace `{task_id}` with the returned ID.

```bash
curl http://localhost:8000/api/v1/tasks/{task_id}
```

Approve it, then run the status request again to read `result`:

```bash
curl -X POST http://localhost:8000/api/v1/tasks/{task_id}/approve \
  -H "Content-Type: application/json" \
  -d '{"approved": true}'
```

The worker writes detailed JSON logs to `logs/agent_activity.log`.

## Project structure

```text
src/
  agents/    LangGraph workflow, research and writing nodes, tools
  api/       FastAPI app, task routes, WebSocket endpoint
  database/  SQLAlchemy model and queries
  shared/    LLM provider, Redis client, logger
  worker/    Celery tasks
tests/       API, database, workflow and end-to-end tests
scripts/     Demo client
assets/      Architecture diagram
```

## Limits

- **Research has no sources.** Findings come from the model's training data, not from the web.
- **The draft is not visible before approval.** The API returns `result: null` while a task waits.
- **Paused runs live in the memory of one worker process.** They are lost when the worker restarts, and with several worker processes a resume can reach one that does not have the paused run.
- **Feedback does not change the draft.** There is no revision step.
- **No live updates.** The WebSocket endpoint accepts connections but does not send status changes, so clients poll.
- **No authentication or rate limiting.**
- **Some tests are out of date** and do not match the current tools.

## More detail

[ARCHITECTURE.md](ARCHITECTURE.md) has more diagrams. Its WebSocket updates, `web_search` tool and production readiness section do not match the code.

## License

[MIT](LICENSE)
