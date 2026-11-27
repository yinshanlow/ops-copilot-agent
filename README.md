# Ops Copilot — Multi-Agent Orchestration over RetailPulse

## At a glance

One chat "front door" for a fictional company's staff. You ask a question, and an
orchestrator decides which backend system should answer it: the HR/IT policy assistant
from [`genai-power-platform-agent`](https://github.com/yinshanlow/genai-power-platform-agent)
or the customer analytics from [`sg-data-ai-demo`](https://github.com/yinshanlow/sg-data-ai-demo).

| | |
|---|---|
| **What it shows** | Integration and orchestration across existing systems, not one more standalone chatbot |
| **Routing** | Live mode: real Claude tool-use (default model `claude-haiku-4-5-20251001`). Mock mode (default, no API key): rule-based keyword router |
| **Tools** | 4 typed tools: `ask_hr_it_policy`, `get_customer_churn_risk`, `get_country_kpis`, `get_churn_risk_drivers` |
| **Interfaces** | Streamlit chat UI with a tool-call trace, FastAPI `POST /ask` service, Power Automate / Teams flow stub (not deployed) |
| **Evaluation** | 20 questions across 8 categories. Mock mode: 90% routing accuracy, 88% keyword grounding, 0 hallucination flags, 0% on compound questions (a known limit, explained below) |
| **Stack** | Python, Anthropic SDK, FastAPI, Streamlit, pandas, LangChain + Chroma (embedded policy fallback) |
| **Cost to try** | Zero. Everything runs in mock mode without an API key |

**Run it** (clone the three repos side by side, then):

```bash
cd ops-copilot-agent
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m eval.run_eval              # 20-question eval, mock mode, no API key
streamlit run app/streamlit_app.py   # chat UI
```

Full setup, including the optional second service, is in [Quick start](#quick-start-no-api-key-needed).

---

## Why this exists

This is the third portfolio project, and it deliberately does **not** stand alone. It is
an orchestrator that routes between the other two projects using real Claude tool-use,
not a hardcoded if/else classifier.

- **Project 1** ([`sg-data-ai-demo`](https://github.com/yinshanlow/sg-data-ai-demo)) proves SQL/Python/ML fundamentals.
- **Project 2** ([`genai-power-platform-agent`](https://github.com/yinshanlow/genai-power-platform-agent)) proves GenAI + Power Platform integration.
- **This project** joins them. Real enterprise "agentic AI" pitches in 2026 aren't about a
  single chatbot — they're about one front door that intelligently dispatches across a
  company's existing systems. This is that pattern, built small enough to actually run
  and test end to end.

The point is to demonstrate **integration and orchestration thinking**, the skill that
separates a Solutions Architect trajectory from "can build one more PoC."

### How the three repos connect

```mermaid
flowchart LR
    subgraph P3["ops-copilot-agent (this repo)"]
        ORCH["Orchestrator<br/>orchestrator/agent.py"]
        PT["tools/policy.py"]
        AT["tools/analytics.py"]
        ORCH --> PT
        ORCH --> AT
    end
    subgraph P2["genai-power-platform-agent (Project 2)"]
        API2["rag/api.py<br/>FastAPI on port 8000"]
        RAG["rag/pipeline.py<br/>RAGPipeline"]
        DOCS[("data/policies/<br/>HR/IT policy docs")]
        API2 --> RAG --> DOCS
    end
    subgraph P1["sg-data-ai-demo (Project 1)"]
        CSV[("data/processed/<br/>customer_scored.csv")]
        ART[("ml/artifacts/<br/>feature_importance.csv<br/>model_metrics.json")]
    end
    PT -->|"preferred: HTTP POST /ask"| API2
    PT -.->|"fallback: in-process import"| RAG
    AT -->|"read-only pandas lookups"| CSV
    AT --> ART
```

By default each sibling repo is expected next to this one. If they live elsewhere, set
`SG_DATA_AI_DEMO_DIR` and `GENAI_AGENT_DIR`.

---

## The business narrative

> RetailPulse (same fictional e-commerce company as Project 1) rolls out an internal
> "Ops Copilot."
>
> - A regional manager asks *"what's the churn risk for CUST100005?"* It is routed to the
>   analytics tools, which query the actual scored customer data from Project 1.
> - An employee asks *"how many days of annual leave do I get?"* It is routed to the
>   HR/IT policy service from Project 2.
>
> The copilot doesn't know in advance which kind of question is coming. An orchestrator
> decides, live, using Claude's tool-use API — the same mechanism a production "agentic
> AI" deployment would use.

---

## Architecture

```mermaid
flowchart TB
    U["User question"] --> O["Orchestrator<br/>Claude tool-use, or a<br/>rule-based router in mock mode"]
    O -->|ask_hr_it_policy| A1["HR/IT Policy Tool<br/>HTTP call to Project 2's rag/api.py"]
    O -->|get_customer_churn_risk| A2["Analytics Tool<br/>reads RetailPulse's customer_scored.csv"]
    O -->|get_country_kpis| A3["Analytics Tool<br/>country-level aggregates"]
    O -->|get_churn_risk_drivers| A4["Analytics Tool<br/>feature importance + model metrics"]
    O -->|no matching tool| F["Honest fallback:<br/>#quot;outside what this copilot covers#quot;"]
    A1 --> R["Tool results"]
    A2 --> R
    A3 --> R
    A4 --> R
    R --> O
    O --> S["Final answer +<br/>full tool-call trace"]
    S --> UI["Streamlit chat UI"]
    S --> API["orchestrator/api.py FastAPI /ask"]
    API --> PA["Power Automate / Teams stub"]
```

### One question, end to end (live mode)

This is the tool-use loop in `orchestrator/agent.py::run_live`. Claude can request
several tools in one turn, and the loop runs for at most 4 rounds
(`MAX_TOOL_ITERATIONS`).

```mermaid
sequenceDiagram
    actor User
    participant UI as Streamlit UI or POST /ask
    participant Agent as Orchestrator (run_live)
    participant Claude as Claude Messages API
    participant Tools as Tool functions

    User->>UI: "What's the churn risk for CUST100005?"
    UI->>Agent: agent.ask(question)
    loop While Claude asks for tools, max 4 rounds
        Agent->>Claude: question + system prompt + 4 tool schemas
        Claude-->>Agent: stop_reason = tool_use, get_customer_churn_risk
        Agent->>Tools: execute_tool(name, input)
        Tools-->>Agent: JSON result, or an error returned as data
        Agent->>Claude: tool_result
    end
    Claude-->>Agent: final text answer (stop_reason is not tool_use)
    Agent-->>UI: answer + tool_calls trace + mode_used
    UI-->>User: Answer, with an expandable "Tool calls" panel
```

A tool that throws is caught in `execute_tool` and handed back to Claude as data, so one
failing backend does not crash the whole answer.

### Design decisions worth calling out

**1. Four granular tools, not two "mega" specialist agents.**
- The original spec framed this as "an HR/IT agent and an analytics agent."
- In practice, exposing Claude to four small, precisely-scoped tools
  (`ask_hr_it_policy`, `get_customer_churn_risk`, `get_country_kpis`,
  `get_churn_risk_drivers`) produces better real tool-use than collapsing three
  different analytics lookups behind one dispatcher.
- Claude's native tool selection *is* the router, so there's no reason to build a
  second, hidden router inside a single "analytics" tool.

**2. The HR/IT policy tool prefers an HTTP call to Project 2's real FastAPI service, with an embedded fallback.**
- Project 2's `rag/api.py` was built specifically so more than one caller could reuse it
  (that was the whole premise of its Power Automate stub). This project is the second
  real caller, and calling it over HTTP is proof that service boundary was worth
  building, not just decoration.
- Streamlit Community Cloud only runs one process per app, so there's no way to also run
  Project 2's service alongside this one when hosted.
- Rather than ship a hosted demo where every HR/IT question silently fails,
  `tools/policy.py` checks whether the HTTP service is reachable. If not, it imports
  Project 2's RAG pipeline directly in the same process, from the sibling
  `genai-power-platform-agent` clone.
- Local multi-service development still prefers HTTP (see [Quick start](#quick-start-no-api-key-needed)).
  The fallback is a deliberate, documented adaptation to a single-process hosting
  constraint, not a silent reversal of the design.

```mermaid
flowchart LR
    Q["ask_hr_it_policy(question)"] --> H{"GET /health on<br/>POLICY_SERVICE_URL<br/>returns 200?"}
    H -->|yes| HTTP["POST /ask to Project 2's service"]
    HTTP -->|success| OK["Answer + citations"]
    HTTP -->|request fails| EMB
    H -->|no| EMB["Import Project 2's RAGPipeline<br/>in-process"]
    EMB -->|success| OK
    EMB -->|fails too| ERR["Error returned as tool data,<br/>with the command to start the service"]
```

**3. Analytics tools are a small fixed set of typed functions, not open text-to-SQL.**
- Same reasoning as Project 2's grounding gate: an LLM (or a mock-mode regex) freely
  constructing queries against customer data is a real injection/hallucination surface
  for a project this size.
- `get_customer_churn_risk`, `get_country_kpis`, and `get_churn_risk_drivers` cover the
  realistic query shapes without that risk.

---

## Quick start (no API key needed)

**1. Clone all three repos side by side** so this one can find the other two:

```bash
git clone https://github.com/yinshanlow/ops-copilot-agent.git
git clone https://github.com/yinshanlow/sg-data-ai-demo.git
git clone https://github.com/yinshanlow/genai-power-platform-agent.git
```

If they live elsewhere, set `SG_DATA_AI_DEMO_DIR` and `GENAI_AGENT_DIR` to their paths.

**2. Run it.** This works standalone: the embedded fallback described above means you
don't strictly need Project 2's service running. But running both is the more realistic
architecture to demo (a real HTTP call between two services, not an in-process shortcut):

```bash
# Terminal 1 — Project 2's policy service (optional but recommended)
cd genai-power-platform-agent
source .venv/bin/activate            # see that project's README to set it up first
uvicorn rag.api:app --port 8000

# Terminal 2 — this project
cd ops-copilot-agent
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

python -m eval.run_eval              # runs the 20-question eval set, mock mode, no API key
streamlit run app/streamlit_app.py
```

- **If you skip Terminal 1**, everything still works. The sidebar shows the embedded
  fallback is active instead of a connected HTTP service.
- **Mock mode is the default.** It is a rule-based keyword router with zero API calls
  and zero cost, the same zero-cost-by-default philosophy as Project 2.
- **To call it over HTTP**, run `uvicorn orchestrator.api:app --port 8100` and `POST`
  to `/ask` (example in [`power_automate/README.md`](power_automate/README.md)).

### Enabling live mode (optional)

```bash
cp .env.example .env
# then set ANTHROPIC_API_KEY=sk-ant-... in .env
```

With a key set, the orchestrator uses real Claude tool-use to decide routing. That
includes handling compound questions across both domains in one turn, which mock mode
cannot do (see the [honest failure case](#honest-failure-case--what-i-caught-and-fixed-and-whats-a-real-remaining-limitation) below).

---

## Evaluation

`eval/eval_questions.json` has 20 questions across 8 categories:

| Category | Questions | What it tests |
|---|---|---|
| `hr_it` | 6 | Policy questions for the HR/IT tool |
| `customer_lookup` | 3 | Single-customer churn lookups by ID |
| `country_kpi` | 3 | Market-level KPIs |
| `churn_drivers` | 2 | Model feature importance and accuracy |
| `out_of_scope` | 2 | Should be refused, with no tool called |
| `compound` | 2 | Needs two tools in one answer |
| `invalid_customer` | 1 | Hallucination check: a customer ID that doesn't exist |
| `ambiguous` | 1 | Sounds like analytics, but only the policy tool can actually answer it |

```mermaid
pie showData
    title Eval questions by category (20 total)
    "hr_it" : 6
    "customer_lookup" : 3
    "country_kpi" : 3
    "churn_drivers" : 2
    "out_of_scope" : 2
    "compound" : 2
    "invalid_customer" : 1
    "ambiguous" : 1
```

**Latest run (mock mode):**

| Metric | Result |
|---|---|
| Routing accuracy (expected tool(s) called) | 90% (18/20) |
| Keyword grounding accuracy | 88% (15/17) |
| Hallucination flags | 0 |
| Correct refusal rate (out-of-scope) | 100% (2/2) |
| Compound-question full-success rate | 0% (0/2) |

Full per-question table: [`eval/eval_results.md`](eval/eval_results.md).

The 10% routing gap and the 12% keyword gap are the exact same two questions. Both are
the deliberately compound ones, discussed below, not scattered failures.

---

## Honest failure case — what I caught and fixed, and what's a real remaining limitation

### Caught and fixed (real bugs, not intentional trade-offs)

The first version of the mock router had two over-eager rules:

| Rule | Question it got wrong | Where it went |
|---|---|---|
| The bare word `"policy"` counted as an HR/IT signal | *"What's Meridian Holdings' stock buyback policy for shareholders?"* | HR/IT policy tool, purely because it contains "policy" |
| Country names matched as plain substrings | *"What's the weather like in Singapore today?"* | `get_country_kpis`, purely because it mentions Singapore |

Neither question has anything to do with either tool's actual purpose.

**Fix:**
- Dropped the generic `"policy"` keyword in favour of specific policy-domain terms.
- Required a country match to co-occur with an actual analytics-context word (customer,
  revenue, churn, KPI, etc.) before routing to `get_country_kpis`.

**Result after re-running the eval:** correct refusal rate on out-of-scope questions went
from 0% → 100%, and routing accuracy improved from 75% → 90% overall.

### The honest limitation that remains

Mock mode's router picks exactly one tool per question, by design. It's a simple
rule-based classifier, not a reasoning system. The checks run in a fixed order and the
first match wins:

```mermaid
flowchart TD
    Q["Question"] --> C1{"Contains a<br/>customer ID like CUST100123?"}
    C1 -->|yes| T1["get_customer_churn_risk"]
    C1 -->|no| C2{"Country name AND an<br/>analytics word?"}
    C2 -->|yes| T2["get_country_kpis"]
    C2 -->|no| C3{"Churn-driver or<br/>model-accuracy phrase?"}
    C3 -->|yes| T3["get_churn_risk_drivers"]
    C3 -->|no| C4{"HR/IT keyword?<br/>leave, expense, laptop..."}
    C4 -->|yes| T4["ask_hr_it_policy"]
    C4 -->|no| N["Not handled:<br/>polite refusal, no tool called"]
```

- On the two deliberately compound questions in the eval set (e.g. *"How many days of
  annual leave do I get, and what's the churn risk for CUST100000?"*), mock mode
  answers only the half it matches first and silently drops the other half.
- This is not a bug to patch with more keyword rules. It's the actual capability gap
  between a keyword router and real LLM tool-use.
- It's the clearest evidence for why live mode's tool-use loop (which can call multiple
  tools in one turn and synthesize both results) is the real product here, not the free
  fallback.

> **Live mode was implemented but not benchmarked against a real Anthropic API key while
> building it** (no key was used, to avoid incurring cost). If you add one via `.env`,
> running `python -m eval.run_eval --mode live` and comparing the compound-question
> success rate against mock mode's 0% is the single most interesting thing to check.

---

## Power Automate integration

See [`power_automate/README.md`](power_automate/README.md) and
[`power_automate/ops_copilot_flow_definition.json`](power_automate/ops_copilot_flow_definition.json).

- Same integration pattern as Project 2: a Teams/Copilot Studio flow calling a FastAPI
  `/ask` endpoint.
- Now proven to reuse cleanly across a copilot spanning two domains instead of one.
- Still explicitly **not deployed** (no licensed Power Platform environment available).

---

## Repo layout

| Path | What's in it |
|---|---|
| `orchestrator/agent.py` | Live-mode tool-use loop and mock-mode keyword router |
| `orchestrator/tool_schemas.py` | The 4 tool schemas and the system prompt |
| `orchestrator/api.py` | FastAPI wrapper: `GET /health`, `POST /ask` |
| `tools/policy.py` | HR/IT policy tool: HTTP call with embedded-pipeline fallback |
| `tools/analytics.py` | Read-only lookups over RetailPulse's scored customer data |
| `app/streamlit_app.py` | Chat UI with mode switch, policy-service status and tool-call trace |
| `eval/` | Question set, eval runner and latest results |
| `power_automate/` | Hand-written flow definition and its README |

---

## Skills demonstrated

| Core competency | Where it's shown here |
|---|---|
| Agentic AI / multi-agent orchestration | `orchestrator/agent.py`'s live-mode tool-use loop |
| Experience with LLM tool-use / function calling | `orchestrator/tool_schemas.py`, `orchestrator/agent.py` |
| Ability to design system integrations across existing platforms — a Solutions Architect-level skill | The HTTP-reuse decision documented above; `tools/policy.py` |
| Evaluation and testing discipline for agentic systems, not just single-turn chatbots | `eval/run_eval.py`'s routing-accuracy + compound-question breakout |
| Can communicate trade-offs and limitations to both technical and business stakeholders | The honest failure case section above |

---

## What's not done / possible extensions

- **Live mode is unbenchmarked.** Its compound-question handling is implemented but
  untested against a real key (see above). This is the most valuable next step if a key
  becomes available.
- **No conversation memory**, same as Project 2. Each question is independent.
- **The mock router's keyword list is inherently brittle.** It's a deliberately simple
  fallback, not a second real classifier. It will keep needing small fixes as new edge
  cases turn up. That's expected of a keyword heuristic, not a sign the design is wrong.
- **Natural extension: multi-turn conversation.** A follow-up like "show me CUST100005's
  risk" → "now show me Malaysia's KPIs for comparison" would need session-level memory
  in the orchestrator, not just per-question routing.

---

## Disclaimer

All company names, customer data, and evaluation questions in this repository are
synthetic or reused from this repo's own earlier synthetic datasets. No real company,
employer, or customer data is used anywhere in this project.
