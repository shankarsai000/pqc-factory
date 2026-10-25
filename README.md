# Production-Qualified Change (PQC) Factory

**Multi-agent system that turns a high-level ticket into a Production-Qualified Change**  
using **Nebius Token Factory Sandboxes** + **NVIDIA Nemotron** models.

> Built for the **Nebius × NVIDIA Global AI Hackathon** — *Coding & Agentic Engineering Track*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/shankarsai000/badge.svg)](https://hub.xerj.org/contributors/shankarsai000)

---

## Problem

Coding agents stop at “code that compiles.”  
The real cost is the **verification tax**: tests, security, performance, risk, rollback, and proof the change did not regress.

## Solution

PQC Factory is an orchestrated multi-agent pipeline that:

1. Accepts a natural-language **ticket**
2. Plans **2–3 alternative approaches**
3. Forks isolated **Token Factory Sandbox** branches
4. Runs **Implementer ↔ Verifier** loops on each branch
5. Runs **Security** and **Performance** gates
6. Captures **baseline delta** (before → after)
7. Applies **deterministic quality gates** (merge blockers)
8. Scores branches, selects a winner, emits a **PQC Report** + **PR package**

---

## Architecture

```
Ticket
  ↓
Orchestrator (plan + coordinate)
  ↓
┌──────────────┬──────────────┬──────────────┐
│  Branch A    │  Branch B    │  Branch C    │  ← Nebius sandboxes
│  Implementer │  Implementer │  Implementer │     (fork / isolate / rollback)
│  Verifier    │  Verifier    │  Verifier    │
│  Security    │  Security    │  Security    │
│  Performance │  Performance │  Performance │
└──────────────┴──────────────┴──────────────┘
  ↓
Baseline delta → Quality gates → Score → PQC Report → PR package
```

### Differentiating features

| Feature | What it solves |
|---------|----------------|
| **Baseline delta** | Before/after tests, security, probe latency — blocks merge on regression |
| **Deterministic quality gates** | Real evidence (tests, AC coverage, static risk) — not LLM self-grading alone |
| **Token budget** | Guardrails against unbounded agent spend |
| **Parallel sandbox exploration** | Multiple approaches compete; best score wins |
| **PQC Report** | Risk score, rollback plan, PR-ready package, decision log |

---

## Quick start

```bash
git clone https://github.com/shankarsai000/pqc-factory.git
cd pqc-factory
pip install -e ".[dev]"

# Optional: Nebius Token Factory + Tavily
cp .env.example .env

# Offline end-to-end demo (local sandboxes)
python scripts/run_demo.py

# CLI
python -m pqc_factory.cli.main run --ticket pqc_factory/examples/sample_ticket.json -v
```

| Mode | Behavior | Use when |
|------|----------|----------|
| `local` (default) | Filesystem sandboxes + agents | Dev, tests, offline demo |
| `contree` | Nebius Token Factory Sandboxes | Live demo / production path |

### Environment

See `.env.example`:

- `NEBIUS_API_KEY` / Token Factory base URL — NVIDIA open models (Nemotron)
- `SANDBOX_MODE=local|contree`
- `TAVILY_API_KEY` — optional CVE/security enrichment

---

## Sample output

```
Status:     production_qualified
Score:      91.2/100
Risk:       25/100
Baseline:   improved | no_regression | regression
PR ready:   True
```

Markdown **PQC Report** includes summary, tests, security, performance, **baseline delta table**, risk justification, rollback plan, and next steps.

---

## How we use Nebius + NVIDIA

- **Nebius Token Factory Sandboxes** — isolated branches (fork, execute, rollback); parallel exploration is first-class
- **Nemotron models** — planning + specialist agents via OpenAI-compatible Token Factory API
- **Serverless-ready** — client targets Token Factory endpoints; FastAPI + Docker included
- **Decision log** — every agent step written to JSONL for auditability

---

## Project layout

```
pqc_factory/
├── models/           # Ticket, Metrics, PQCReport, Agent I/O
├── llm/              # Nebius Token Factory client
├── sandbox/          # Local + Contree adapters, decision logger
├── agents/           # Implementer, Verifier, Security, Performance, Documentation
├── orchestrator/     # Engine, planner, scorer, LangGraph wiring
├── gates/            # Deterministic quality gates
├── eval/             # Baseline delta + token budget
├── policy/           # YAML policy packs
├── pr/               # PR package builder
├── hitl/             # Human-in-the-loop gates
├── memory/           # Run memory store
├── security/         # Tavily client
├── cli/              # Branded Typer CLI
├── api.py            # FastAPI (/health, /v1/run)
├── examples/         # Sample ticket + default policy
└── tests/
scripts/run_demo.py
Dockerfile
```

## Tests

```bash
pytest pqc_factory/tests/ -v
```

## Recognition

Selected for the **[XERJ Corpus Hub](https://hub.xerj.org/contributors/shankarsai000)**  
(*Add deterministic quality gates + token budget*).

## Judging alignment

| Criterion | How PQC Factory addresses it |
|-----------|------------------------------|
| Technological Implementation | Token Factory sandboxes + Nemotron routing + multi-agent pipeline |
| Design | End-to-end product: ticket → parallel exploration → gates → baseline → report |
| Potential Impact | Attacks the verification tax after code generation |
| Quality of Idea | Explicit “production-qualified” definition + measurable before/after proof |

## License

MIT — see [LICENSE](LICENSE)
