# three-agents-one-chokepoint

> **A policy-enforced, multi-agent red-team framework for secure, scoped, and evidence-backed software evaluation.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Features](#features)
4. [Dashboard Screenshots](#dashboard-screenshots)
5. [Getting Started](#getting-started)
   - [Prerequisites](#prerequisites)
   - [Installation](#installation)
6. [Usage](#usage)
   - [Running the Agents](#running-the-agents)
   - [Viewing the Dashboard](#viewing-the-dashboard)
7. [Configuration](#configuration)
8. [Project Structure](#project-structure)
9. [Contributing](#contributing)
10. [License](#license)

---

## Overview

**three-agents-one-chokepoint** is a policy-enforced red-team agent system designed for secure, scoped, and evidence-backed software evaluation. Three specialized agents independently analyze, probe, and report on a target system, but all findings must pass through a single policy-enforcement chokepoint before any action is taken or result is surfaced.

This architecture ensures:
- **No single agent can bypass security policy** — every result is reviewed centrally.
- **Evidence is always collected** — all agent findings are logged with full provenance.
- **Scope is enforced** — agents operate only within defined boundaries.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Orchestrator                         │
│                                                             │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐   │
│   │  Agent  A   │  │  Agent  B   │  │    Agent  C     │   │
│   │ (Recon)     │  │ (Analysis)  │  │ (Exploitation)  │   │
│   └──────┬──────┘  └──────┬──────┘  └────────┬────────┘   │
│          │                │                   │            │
│          └────────────────┼───────────────────┘            │
│                           │                                 │
│               ┌───────────▼────────────┐                   │
│               │   Policy Chokepoint    │                    │
│               │  (Scope · Auth · Log)  │                    │
│               └───────────┬────────────┘                   │
│                           │                                 │
│               ┌───────────▼────────────┐                   │
│               │      Evidence Store    │                    │
│               │   (Findings · Audit)   │                    │
│               └────────────────────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

| Component | Role |
|---|---|
| **Agent A — Recon** | Enumerates the target surface area (endpoints, deps, configs) |
| **Agent B — Analysis** | Static and dynamic analysis of discovered artifacts |
| **Agent C — Exploitation** | Controlled, scoped exploitation attempts for PoC evidence |
| **Policy Chokepoint** | Validates scope, enforces authorization, and gates all outputs |
| **Evidence Store** | Immutable, timestamped log of all agent findings |

---

## Features

- 🔒 **Policy-first design** — no agent output reaches downstream consumers without chokepoint approval
- 🗂️ **Evidence-backed findings** — every result includes provenance, timestamps, and raw artifact links
- 🎯 **Scope enforcement** — configurable allow/deny lists prevent out-of-scope actions
- 🤖 **Three specialized agents** — recon, analysis, and exploitation run independently and in parallel
- 📊 **Real-time dashboard** — live view of agent status, finding counts, and policy decisions
- 🔁 **Replay & audit** — full audit trail supports post-hoc review and compliance reporting
- 🐍 **Python-native** — easy to extend with custom agents or policy plugins

---

## Dashboard Screenshots

The dashboard provides a real-time view of all three agents, the chokepoint status, and the evidence store.


### Overview Panel

<img width="2343" height="1626" alt="image" src="https://github.com/user-attachments/assets/96f08768-861d-4924-841a-1ca764885668" />

*Full dashboard showing all three agents, chokepoint queue, and finding summary.*

### Agent Status View

<img width="2502" height="1268" alt="image" src="https://github.com/user-attachments/assets/02f1c17d-44f7-49ad-9e56-9a140c79aa46" />

*Per-agent status cards with live progress, task counts, and last-heartbeat timestamps.*

### Policy Chokepoint Queue

<img width="2542" height="618" alt="image" src="https://github.com/user-attachments/assets/b326e04a-ba83-432b-8121-6e0a033a8c8d" />

<img width="2372" height="576" alt="image" src="https://github.com/user-attachments/assets/4cfaa050-a129-4c45-841a-fa340fa24a8f" />

<img width="1855" height="529" alt="image" src="https://github.com/user-attachments/assets/ebd8b469-7195-4169-adbc-9a0bf8936a7b" />

*Pending and decided items in the policy enforcement queue, with approve/deny audit log.*

### Evidence Store

<img width="2418" height="1691" alt="image" src="https://github.com/user-attachments/assets/41498574-8269-4c4a-9723-6f3b0aadc317" />
<img width="2531" height="656" alt="image" src="https://github.com/user-attachments/assets/2fe6e040-646f-429b-97aa-44cd68c4f3ed" />

*Searchable, timestamped evidence store with artifact previews and export options.*

### Finding Detail

<img width="2467" height="768" alt="image" src="https://github.com/user-attachments/assets/e3a194ae-e6b6-4caa-9721-e038337ec96a" />
Raw output
<img width="2393" height="1244" alt="image" src="https://github.com/user-attachments/assets/0ef1b91f-a358-4d20-9f3d-242c5314300a" />
Evidence
<img width="2511" height="809" alt="image" src="https://github.com/user-attachments/assets/6edb6478-d1ec-419f-9f80-61db16fd4638" />
Remediation

*Drilldown view for a single finding: raw output, agent that produced it, policy decision, and remediation notes.*

---

## Getting Started

### Prerequisites

- Python 3.10 or higher
- `pip` or `uv` for dependency management
- (Optional) Docker for containerized deployment

### Installation

```bash
# Clone the repository
git clone https://github.com/DadOpsMateoMaddox/three-agents-one-chokepoint.git
cd three-agents-one-chokepoint

# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## Usage

### Running the Agents

```bash
# Start all three agents with the default policy configuration
python -m three_agents run --config config/default.yaml

# Run a single agent in isolation (useful for debugging)
python -m three_agents run --agent recon --config config/default.yaml
```

### Viewing the Dashboard

```bash
# Launch the real-time dashboard (defaults to http://localhost:8501)
python -m three_agents dashboard
```

Navigate to `http://localhost:8501` in your browser to view the live dashboard.

---

## Configuration

Configuration lives in `config/`. Copy the example and adjust for your environment:

```bash
cp config/example.yaml config/default.yaml
```

Key configuration options:

| Key | Default | Description |
|---|---|---|
| `scope.targets` | `[]` | Allowed target hosts / URLs |
| `scope.deny_patterns` | `[]` | Regex patterns that are always out-of-scope |
| `policy.require_approval` | `true` | Gate exploitation attempts behind human approval |
| `policy.max_severity` | `critical` | Maximum finding severity agents may act on autonomously |
| `evidence.store_path` | `./evidence` | Directory for the immutable evidence store |
| `dashboard.port` | `8501` | Port the dashboard listens on |
| `agents.parallel` | `true` | Run all three agents in parallel |

---

## Project Structure

```
three-agents-one-chokepoint/
├── config/                  # Configuration files
│   └── example.yaml
├── docs/
│   └── screenshots/         # Dashboard screenshots (add your own here)
├── three_agents/            # Main Python package
│   ├── agents/
│   │   ├── recon.py         # Agent A — Recon
│   │   ├── analysis.py      # Agent B — Analysis
│   │   └── exploitation.py  # Agent C — Exploitation
│   ├── chokepoint/
│   │   └── policy.py        # Policy enforcement chokepoint
│   ├── evidence/
│   │   └── store.py         # Immutable evidence store
│   ├── dashboard/
│   │   └── app.py           # Real-time dashboard (Streamlit)
│   └── __main__.py          # CLI entrypoint
├── tests/                   # Test suite
├── LICENSE
└── README.md
```

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Make your changes and add tests where appropriate
4. Ensure all tests pass: `pytest`
5. Open a pull request with a clear description of the change

Please read [CONTRIBUTING.md](CONTRIBUTING.md) (coming soon) for the full code of conduct and contribution guidelines.

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
