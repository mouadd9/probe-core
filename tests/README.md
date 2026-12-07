# Tests

This directory will hold the automated test suite for `probe-core`:

- **Unit tests:** Alert filtering, state transitions, approval token signing, and execution guardrails.
- **Integration tests:** Concurrent run guards, SSE reconnect replay, and LangGraph pause/resume cycles with mocked LLM and MCP servers.
- **End-to-end tests:** Fault scenarios validated against a local cluster and the Read/Write MCP servers.
