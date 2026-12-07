<p align="center">
  <img src="diagrams/logo-probe.png" alt="Probe logo" width="120" />
</p>

# Probe Core

## What is Probe?

**Probe** is a lightweight, self-hosted AI assistant that investigates Kubernetes incidents, explains their root causes using live cluster evidence, and helps fix them while keeping the engineer in control.

Deployed inside your Kubernetes cluster, Probe plugs directly into your existing monitoring stack and works with cloud or local LLMs with no vendor lock-in.

### The Problem

When applications on Kubernetes crash or misbehave, monitoring tools flood teams with streams of alerts. DevOps and SRE engineers spend hours filtering noise, digging through cluster symptoms, and piecing together a safe fix.

### How Probe Helps

1. **Filter** — Turn noisy alert streams into a clean list of open incidents you can review or dismiss.
2. **Investigate** — Dispatch an **Investigation Agent** on an incident to inspect live cluster state and produce an **Investigation Report** detailing the root cause and recommended fixes.
3. **Fix** — Run the suggested commands yourself, or hand off to a **Remediation Agent** that previews and applies cluster changes to fix the incident—with every action requiring your explicit approval.
4. **Close** — Verify the problem is resolved and close the incident manually.

## Architecture Overview

<p align="center">
  <img src="diagrams/probe-component-architecture.png" alt="Probe Component Architecture" width="760" />
</p>

### Components

| Component | Responsibilities |
| --- | --- |
| **Probe Core** | • Turns incoming alerts into tracked incidents and manages their lifecycle<br>• Exposes REST APIs for managing incidents and controlling investigation and remediation runs<br>• Runs the Investigation and Remediation agents via a **LangGraph** agent runtime<br>• Persists incident state, run history, and agent checkpoints<br>• Streams live run progress to the UI over SSE |
| **Web UI** | Dashboard for reviewing incidents, watching live agent progress, and approving fixes |
| **Read MCP server** | Exposes read-only MCP tools to inspect Kubernetes resources, logs, and events |
| **Write MCP server** | Exposes guarded MCP tools to preview changes (dry-run) and apply approved fixes under configured policies |
| **Alert Source** | Monitoring tool *(e.g., Alertmanager)* that sends alert webhooks |
| **Persistence layer** | Database storing incidents, agent runs, event logs, and checkpoints |
| **LLM Provider** | Cloud or local model used to analyze evidence and suggest next steps |
| **Kubernetes API Server** | Host cluster API server that enforces RBAC on requests from the two MCP servers |

## Repository Scope

This repository contains the **Probe Core** service—a Python **FastAPI** application that holds the core logic for receiving and filtering alerts, managing incident lifecycles, running the Investigation and Remediation agents, and streaming live updates.

To interact with the host cluster, `Probe Core` uses two separate MCP servers maintained in their own repositories:

- **Read MCP server** — Used to inspect cluster resources, logs, and events during investigations.
- **Write MCP server** — Used to run dry-run previews and apply approved fixes to the cluster.

Engineers access `Probe Core` through the **Web UI** (also maintained in its own repository), which connects to it via its REST API and SSE stream.

## Inside Probe Core

<p align="center">
  <img src="diagrams/probe-core-architecture.png" alt="Probe Core Architecture" width="760" />
</p>

Inside `Probe Core`, incoming alerts and engineer actions flow through five focused modules, each owning one clear part of the lifecycle:

### Alert Ingestor

`Alert Ingestor` acts as the entry point and anti-corruption layer for external monitoring tools. It authenticates incoming alert webhooks, translates vendor-specific payloads into a clean internal alert format, and filters out noise before anything reaches the core system. It does not store data itself—it simply validates, normalizes, and passes clean alerts to `Incident Manager`.

### Incident Manager

`Incident Manager` owns the lifecycle of Probe's long-lived incidents. When normalized alerts arrive, it deduplicates repeats into existing active incidents or creates new ones, while tracking the monitoring tool's firing or resolved signal separately from the incident's own status. Only an engineer can manually dismiss or resolve an incident, and `Incident Manager` enforces valid status transitions throughout.

### Agent Run Manager

While an incident can remain open for hours, each AI execution is a short-lived run. `Agent Run Manager` oversees individual investigation and remediation runs—ensuring at most one active run per incident, coordinating incident status updates with `Incident Manager`, and running jobs asynchronously in the background. When a remediation proposes a cluster change, it pauses the run, handles the engineer's approval or rejection, authorizes execution, and pushes all run events to `Event Bus`.

### Agent Runtime

`Agent Runtime` executes both AI workflows inside **LangGraph** as two separate, isolated agents that stream their steps back to `Agent Run Manager`:

- **Investigation Agent:** Inspects live cluster state through the `Read MCP server` and turns the gathered evidence into a structured **Investigation Report** with a root cause and recommended fixes—or reports insufficient evidence instead of guessing.
- **Remediation Agent:** Runs when an engineer chooses to apply a fix, working across both MCP servers to inspect live state, preview the change, pause for approval, execute the approved fix, and verify cluster recovery.

Both agents run within code-enforced execution limits so cluster data is treated strictly as evidence rather than instructions.

### Event Bus

`Event Bus` handles real-time visibility between `Probe Core` and the `Web UI`. It persists every run event received from `Agent Run Manager` before broadcasting it over `SSE` to connected browsers, allowing engineers to watch steps live and recover their timeline cleanly if they refresh or reconnect mid-run.

## Tech Stack & Repository Status

- **Backend & Streaming:** Python, FastAPI, Server-Sent Events (SSE)
- **Agents & Schemas:** LangGraph, Pydantic, cloud or local LLM providers
- **Cluster Integration:** Model Context Protocol (MCP) over Streamable HTTP
- **Persistence:** PostgreSQL / SQLite

> **Status:** `probe-core` is currently in the **architecture and design phase** ahead of implementation. Detailed module specifications, business rules, and API/database contracts will be organized under `docs/`.



