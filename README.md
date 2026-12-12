# Team Structure and Prompt-Injection Risk in Financial Multi-Agent Systems

> Agents that resist prompt injection alone can become easier to hijack once wired into a team. Which wiring is safest?

**Live page:** https://mas-topology-injection.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## Problem
Financial workflows (payments, trading ops, fraud review) are moving to multi-agent systems with real tool access. Prompt injection — malicious instructions hidden in data an agent reads — is a known single-agent weakness, but most benchmarks stop at one agent and report only aggregates for teams.

## Goal
Build an execution-grounded benchmark of financial workflows and injection attacks, run identical models under several team topologies (single, star/hub, sequential chain, mesh), and measure how attack success depends on structure — holding model, attack and target constant.

## Repository layout
```
docs/GUIDEBOOK.md   architecture, data, evaluation plan, milestones
site/index.html     project page served on Render (static)
src/                implementation (added milestone by milestone)
experiments/        configs and run scripts
results/            outputs, tables and figures
render.yaml         Render static-site blueprint
```

## Quick start
```bash
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .
```

## Attribution
Independent re-implementation by Allwin Steve Paul J, using public data only. Inspired by the public abstract of University of Toronto MScAC project 1406 (partner: Vanguard). Not affiliated with or endorsed by Vanguard or the original project team.
