# Project proposal: Detecting vehicle defects early with an AI agent

Working title: an agent that spots emerging vehicle defects in safety complaints before they become recalls.

## Why this project

- Covers the core AI engineering tools with an agent embedded in a workflow, not a "chat with your documents" demo.
- Uses retrieval as one tool among several (SQL, recall and investigation lookups) inside an event-driven workflow that ends in a decision a person approves.
- Has real ground truth: recalls happen after complaints build up, so history can be replayed to measure whether the agent would have flagged a defect early.
- Targets the Gothenburg job market: vehicle quality and safety signals are core work at Volvo Cars, Volvo Group, Polestar, Zenseact and their suppliers.
- Deliberately independent from my real-time train delay prediction platform: different data source, and a different kind of AI work. The platform uses an LLM as a narrow extraction step inside a pipeline. This project is an agent that chooses its own tools.

## Data sources

All from NHTSA (the US National Highway Traffic Safety Administration), Office of Defects Investigation. Free, bulk downloadable, no key.

- **Complaints (`FLAT_CMPL.zip`)**: every safety defect complaint since January 1995, tab-separated, also split into five-year files. Fields include make, model and model year, the component affected, flags for crash, fire, injury and death, dates, mileage, state, and the owner's free-text description. Field layout: `https://static.nhtsa.gov/odi/ffdd/cmpl/CMPL.txt`.
- **Recalls (`FLAT_RCL.zip`)**: every recall, updated daily, with date, component, defect summary, consequence and remedy. Field layout in `RCL.txt`. This is the main ground truth.
- **Investigations (`FLAT_INV.zip`, to confirm)**: defect investigations, which usually come between a build-up of complaints and a recall. A second, earlier label.
- **NHTSA API**: free REST endpoints, which the agent can call live as tools.
- **Mirror**: data.transportation.gov (dataset `8qbs-9p4c`) for SQL-style queries.

It is US data, but Volvo and Polestar models appear in it, so the demo can filter to them. As far as I know there is no public European equivalent: the EU's Safety Gate covers recalls only, and Transportstyrelsen does not publish consumer complaints. That gap is the answer if an interviewer asks why US data.

### To verify before building

- [ ] That `FLAT_INV.zip` exists and how investigations link to recalls.
- [ ] Current download paths (they moved from `www-odi.nhtsa.dot.gov` to `static.nhtsa.gov`) and the 2021 content change noted in `CMPL.txt`.
- [ ] Complaint volume per day, and total volume for the chosen subset.
- [ ] Current NHTSA API endpoints (from memory: `api.nhtsa.gov/complaints/complaintsByVehicle?make=…&model=…&modelYear=…` and `recallsByVehicle`).
- [ ] Whether AWS promotional credits apply to Claude on Bedrock (make a few calls, then check in Billing the next day).
- [ ] Whether Bedrock batch inference is discounted like Anthropic's Batch API.

## What it does

The key design choice is that **the agent assesses signals, not single complaints**. A defect shows up as a cluster of similar complaints about the same model and component, so each new complaint either joins an existing signal or opens a new one, and the agent works at the signal level.

```
NHTSA bulk files + daily API poll
        │
        ▼
Ingest job ──► Postgres: complaints, recalls, investigations (SQL tables)
                         + embeddings of complaint text (pgvector)
        │
        │  new complaint arrives (event)
        ▼
┌──────────────── LangGraph workflow ─────────────────┐
│ 1. Extract    structured output: component, failure  │
│               mode, severity, crash/fire/injury      │
│ 2. Match      join an existing signal or open a new  │
│ 3. Investigate (agent chooses its tools):            │
│      similar_complaints    vector + keyword search   │
│      trend_query           SQL counts by model,      │
│                            component, month vs normal│
│      recall_lookup         already recalled?         │
│      investigation_lookup  already investigated?     │
│ 4. Assess     risk score + drafted investigation note│
│ 5. Review     a person approves or dismisses         │
│               (LangGraph pauses for approval)        │
└──────────────────────────────────────────────────────┘
        │                          │
        ▼                          ▼
FastAPI + simple UI           Langfuse: traces, cost
(signal board, review         and latency for every run
 queue)
```

## Architecture

- **Data**: Postgres with pgvector holds both the structured tables for SQL and the embeddings of complaint text, so hybrid search (vector plus keyword) and SQL live in one place. RDS in the cloud, Docker locally.
- **Embeddings**: an open-source embedding model run locally, so embedding millions of complaints costs nothing.
- **Tools**: small, typed functions exposed through an MCP server. The LangGraph agent calls them, and so can Claude Desktop, which makes a good live demo.
- **Every tool takes an "as of" date** and only sees data up to it, so the backtest cannot see the future.
- **Models**: Claude via Amazon Bedrock, called through Anthropic's Python SDK and its Bedrock client. Haiku 5.5 for extraction and matching, Sonnet 5.5 for signal assessment and drafted notes. Also test Sonnet at low effort on its own as a simpler alternative to two models.
- **Agent**: LangGraph state graph with checkpointing and a pause for human approval.
- **Feedback**: reviewers' approve and dismiss decisions are stored and become new eval cases.
- **Serving and front end**: FastAPI with a simple UI showing the signal board and review queue.
- **Observability**: Langfuse traces for every run, with cost and latency per complaint and per signal.
- **Infrastructure and delivery**: Docker, Terraform and GitHub Actions, the same pattern as the platform.

## Evals

This is the part that makes the project credible.

### Backtest (headline)

Replay historical complaints in date order, with every tool limited to data up to the replay date. Measure:
- **Recall**: share of later recalls the system flagged first.
- **Lead time**: how many weeks before the recall it flagged them.
- **False alarms per week**: precision, in terms a safety team would use.
- **Cost per complaint and per signal.**

Point-in-time correctness is the same problem as late-arriving labels on the platform, which gives a theme that runs through both projects at interview.

### Evals for each step

- **Extraction**: accuracy against NHTSA's own component codes.
- **Retrieval**: whether `similar_complaints` finds the complaints that later belonged to the same recall.
- **Drafted notes**: an LLM judge, first checked against a few dozen notes I've labelled myself.

### Regression checks in CI

A small fixed set of eval cases runs in GitHub Actions on pull requests that change prompts or tools (or nightly), and fails the pull request if a metric drops.

## Tools and skills covered

| Tool or skill | Where it is used |
|---|---|
| AI APIs: OpenAI / Anthropic | Anthropic Python SDK (via Bedrock) |
| AWS Bedrock | All model calls |
| Agent frameworks: LangChain / LlamaIndex | Not needed beyond LangGraph (worth saying so at interview) |
| Graph agent frameworks: LangGraph | Workflow, checkpointing, human approval |
| Vector DBs: pgvector / Chroma | pgvector in Postgres |
| LLMops: LangSmith / Langfuse | Langfuse traces, cost and latency |
| RAG | Hybrid retrieval as one of the agent's tools |
| Embeddings | Complaint text embeddings |
| Agents | Signal investigation agent |
| Tool calling | Typed tools over MCP |
| Evals | Backtest, per-step evals, CI regression checks |
| FastAPI | Signal board and review API |
| Docker | All services |
| GitHub Actions | CI/CD and eval regression checks |
| Terraform | All infrastructure |
| AWS beyond EC2/S3/Lambda | Bedrock, RDS |

## Cost

Bedrock prices differ slightly from these Anthropic prices; check AWS's Bedrock pricing page. Estimates, not measurements.

| Workload | Rough cost |
|---|---|
| Haiku extraction | about $0.00015 per complaint; about $7–15 for a 100,000-complaint subset |
| Sonnet signal assessment (about 5 tool calls, 20,000 tokens in, 2,000 out) | about $0.03–0.06 each; about $30–60 for a 2,000-assessment backtest using batch |
| Live running | under $1 a day |
| CI eval run (50 cases) | about $2.50 |
| Embeddings | free (local model) |

### Keeping it cheap

- Don't extract all 2 million historical complaints: NHTSA already codes the component. Use the LLM only for the eval sample and live complaints.
- Scope the backtest to around 5 years and a few manufacturers (including Volvo) with enough recalls to measure; a few hundred recall cases is enough.
- Use batch inference for the backtest and any backfills.
- Cache the fixed prompt prefix (system prompt and tool definitions).
- Develop on about 20 examples; run large batches only once prompts have stopped changing.
- Set an AWS budget alert (e.g. $20, $50, $100) on day one.
- Infrastructure costs more than tokens: tear it down with Terraform when idle, and spend the AWS credits on infrastructure first.

## Interview talking points

- Why an agent instead of a fixed pipeline, and where the agent is constrained (typed tools, human approval).
- Signals rather than single complaints, and how complaints are grouped.
- Point-in-time correctness in the backtest, and how the "as of" date is enforced in every tool.
- Hybrid search compared with vector-only search, measured on retrieval recall.
- Model routing: cost and quality of Haiku plus Sonnet against Sonnet alone at low effort.
- How the LLM judge was checked against human labels before being trusted.
- Eval regressions caught in CI, and an example of a prompt change it blocked.
- Why US data, and the lack of a European equivalent.

## Build order

Each stage should be finished and presentable before starting the next.

1. Load the bulk files into Postgres, embed complaint text, and add hybrid search.
2. Build the tools (with "as of" dates) and the MCP server.
3. Extraction with structured output, evaluated against the component codes.
4. Grouping complaints into signals.
5. The LangGraph agent, with assessment and drafted notes.
6. The backtest: recalls caught early, and by how many weeks.
7. Human review, the UI and the feedback loop.
8. Langfuse, model routing and CI evals.
9. Write-up of the trade-offs and results.

Throughout: Terraform, Docker and GitHub Actions from stage 1.

## Open decisions

- Which manufacturers and years to scope the backtest to.
- Which open-source embedding model to use.
- Whether signals are defined by clustering, by make/model/component rules, or a mix.
- How to present the results: lead with the backtest result (recalls flagged early, by how many weeks).
- Whether the UI is public (with a fixed replay) or only shown in a demo.
