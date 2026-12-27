# SCD

**AI Systems, Data Engineering & Full-Stack** · Germany

Building self-hosted AI agent platforms with deterministic safety boundaries, production data pipelines, and end-to-end web systems. Open to engineering roles and open-source collaboration.

---

## Featured Projects

### [Magnet](https://github.com/SCD-24/magnet) — *A workspace for AI teammates*

> Run multi-agent teams on sandboxed VMs, each on the model you choose, with a separate policy service that gates every tool call and asks for approval before risky actions.

<a href="https://github.com/SCD-24/magnet">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SCD-24/magnet/main/docs/images/chat-dark.png">
    <img src="https://raw.githubusercontent.com/SCD-24/magnet/main/docs/images/chat-light.png" alt="Magnet workspace showing inter-agent handoff and human-in-the-loop tool approval" width="840">
  </picture>
</a>

- **Durable multi-agent orchestration** — One Temporal workflow per task with checkpointed model turns, idempotent tool calls, scheduled routines, and room-based delegation.
- **Defense-in-depth safety** — Dedicated Policy Guard service for tool approvals, sandboxed agent VMs, and PostgreSQL Row-Level Security isolating every boundary.
- **Extensible & self-hostable** — Pluggable MCP servers, multi-model routing, and a mobile-ready PWA.
- **Stack:** `TypeScript` · `Rust` · `PostgreSQL (RLS)` · `Temporal` · `MCP` · `Docker`

---

### [TruthCV](https://github.com/SCD-24/truthcv) — *Tailor your CV without inventing anything*

> Extracts a structured, source-tagged "truth file" from your CV and runs a deterministic guardrail over every generated draft—flagging or blocking any claim it cannot trace back to a real fact.

<a href="https://github.com/SCD-24/truthcv">
  <img src="https://raw.githubusercontent.com/SCD-24/truthcv/main/docs/assets/architecture.png" alt="TruthCV layered architecture diagram" width="840">
</a>

- **Deterministic anti-hallucination guardrail** — Every tailored bullet and cover-letter claim is diffed against verified source facts before output.
- **Enforced layered architecture** — Strict dependency contracts via `import-linter` separating adapters (HTTP & MCP), services, engines, domain models, and storage.
- **Zero-config self-hosting** — Double-click launchers for macOS, Windows, and Linux spin up the app, browser, and agent containers via Docker Compose.
- **Stack:** `Python` · `TypeScript` · `MCP` · `Docker Compose` · `import-linter`

---

## Data Engineering & Open Source

| Project | Focus | Stack |
| :--- | :--- | :--- |
| [**crypto-market-data-lake-showcase**](https://github.com/SCD-24/crypto-market-data-lake-showcase) | Modular OHLCV ingestion pipeline with parametrized DAGs and incremental backfills | `Python` · `Apache Airflow` · `PostgreSQL` · `Polars` · `Docker` |
| [**scd-example**](https://github.com/SCD-24/scd-example) | End-to-end Slowly Changing Dimensions (SCD Type 2) capture API and interactive reporting | `Python` · `FastAPI` · `PostgreSQL` · `React` · `Dash` |
| [**react-material-formik-wizard**](https://github.com/SCD-24/react-material-formik-wizard) | Published [npm](https://www.npmjs.com/package/react-material-formik-wizard) multi-step form wizard component library | `React` · `Formik` · `Material UI` |

---

## How I Engineer

- **Deterministic guardrails around probabilistic models** — Policy services, human-in-the-loop approval gates, and claim-level diffing so AI systems fail safely instead of silently.
- **Explicit architectural boundaries** — Contract-tested layers, database Row-Level Security, durable workflows, and idempotent pipelines.
- **Self-hostable by default** — Reproducible Docker setups, sensible defaults, and clear documentation so anyone can clone and run.

---

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Python, TypeScript, Rust, SQL, JavaScript |
| **AI & Agents** | Multi-agent orchestration, MCP, deterministic guardrails, tool-policy sandboxing, Temporal |
| **Data Engineering** | Apache Airflow, dbt, PostgreSQL, Polars, SCD modeling, MongoDB |
| **Web & APIs** | React, Next.js, FastAPI, Node.js, GraphQL |
| **Infrastructure** | Docker, Docker Compose, Linux, GitHub Actions |

---

<sub>Interested in **Magnet** or **TruthCV**? Try self-hosting, open an issue, or drop a ⭐. Currently open to AI / Data / Full-Stack engineering opportunities in Germany & remote.</sub>
