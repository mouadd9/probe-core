# Source Code

This directory will hold the Python **FastAPI** application (`probe_core`), structured around its core modules:

- HTTP/SSE API routes
- **Alert Ingestor** — webhook authentication, normalization, and noise filtering
- **Incident Manager** — deduplication, incident lifecycle, and queries
- **Agent Run Manager** — run control, concurrency guard, async tasks, and approval tokens
- **Agent Runtime** — LangGraph Investigation & Remediation agents, LLM/MCP clients, and safety limits
- **Event Bus** — event persistence, live broadcasting, and SSE replay
- Persistence layer — database models, sessions, and repositories
