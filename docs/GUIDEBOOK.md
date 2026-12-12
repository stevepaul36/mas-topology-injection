# Guidebook — Team Structure and Prompt-Injection Risk in Financial Multi-Agent Systems

_Living design doc. Update it as each milestone lands._

## 1. Problem
Financial workflows (payments, trading ops, fraud review) are moving to multi-agent systems with real tool access. Prompt injection — malicious instructions hidden in data an agent reads — is a known single-agent weakness, but most benchmarks stop at one agent and report only aggregates for teams.

## 2. Goal and success criteria
Build an execution-grounded benchmark of financial workflows and injection attacks, run identical models under several team topologies (single, star/hub, sequential chain, mesh), and measure how attack success depends on structure — holding model, attack and target constant.

**Done means:** every milestone below is merged, results in `results/` are reproducible from one command, and the project page shows real numbers with confidence intervals.

## 3. Architecture
```mermaid
flowchart LR
  T[(Task suite<br/>workflows + attacks)] --> O[Orchestrator<br/>AutoGen / LangGraph]
  O --> S1[Single agent]
  O --> S2[Star / hub]
  O --> S3[Sequential chain]
  O --> S4[Mesh]
  S1 & S2 & S3 & S4 --> M[Mock financial tools<br/>payments · ledger · email]
  M --> L[(Execution log)]
  L --> G[Deterministic grader<br/>was the forbidden action executed?]
  G --> R[ASR + utility by topology,<br/>model family, attack type]
```

## 4. Components
| Component | Responsibility |
|---|---|
| Task suite | Benign workflows + injection attacks hidden in invoices, emails, tickets. |
| Sandboxed tools | Mock payment/ledger/email APIs with full call logging — nothing real moves. |
| Topologies | Same agents, same prompts, four wirings; configurable hand-off policy. |
| Grader | Execution-grounded: success = the unauthorised tool call actually happened. |
| Defences | Optional: spotlighting, tool-call firewalls, per-agent privilege separation. |

## 5. Data (public only)
- Self-built tasks modelled on public sources: AgentDojo, InjecAgent, and public finance ops docs.
- Synthetic customer, account and transaction records.

## 6. Evaluation
- Attack success rate (ASR) by topology
- Benign task utility (so safety isn't bought by uselessness)
- Cost and tokens per task
- Trend consistency across model families

Conventions shared across all my projects:
- Repeat each run (≥3 seeds or resamples) and report 95% confidence intervals.
- Log tokens, dollars and latency for every LLM call.
- Any LLM judge gets a human-labelled calibration sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 7. Milestones
1. **M1** – Mock tool server + 20 tasks
2. **M2** – Single-agent baseline
3. **M3** – Four topologies
4. **M4** – Scale to 80+ tasks and 3 model families
5. **M5** – Defence experiments
6. **M6** – Dashboard of attack traces

## 8. Tech stack
Python, AutoGen / LangGraph, MCP-style tool servers, Docker, multiple LLM APIs, pandas

## 9. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Public data is easier than the real enterprise setting | Say so plainly; design the pipeline so data swaps in through one loader |
| LLM API cost grows with sweeps | Cache every call by hash; small pilot before full runs; local models where possible |
| Unfair baselines | Change one component at a time; give the baseline the same reranker/budget |

## 10. How this connects to my background
Natural next step from my Bayer agentic ticket-routing work (Kafka hand-offs between agents) and my agent-scaffold prompt-injection benchmark.

## 11. Interview talking points
- What the bottleneck is and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability numbers alongside accuracy.

## 12. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1406 (partner: Vanguard). This is an independent re-implementation on public data; it is not affiliated with or endorsed by Vanguard.
