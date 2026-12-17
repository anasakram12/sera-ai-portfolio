<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
  <img alt="SERA AI, a production AI customer-service platform designed and built end to end by Anas Akram" src="assets/banner-light.png">
</picture>

# SERA AI

**Production AI customer service for companies that need grounded answers, dependable human handover and complete operating visibility.** Each company can create, train and monitor its own agents while keeping knowledge, conversations and usage fully separated.

**Built by one person.** I designed, built, deployed and operate the product end to end: architecture, AI pipeline, backend, frontend, security and production operations. It runs live at [TechSerandib Elite Solutions](https://www.techserandib.com).

`Python` `FastAPI` `SQLAlchemy` `React` `RAG` `Embeddings` `BM25` `Function calling` `OpenAI` `REST API` `Webhooks` `pytest` `nginx`

![The dashboard of one company, with conversations, AI replies, waiting customers and token usage](assets/sera-company-dashboard.webp)

## Measured results

| Result | Under what conditions |
|---|---|
| **0 of 400 messages lost** | when the server was killed while it was answering, and started again |
| **0 customers answered twice** | in the same run, with 100 of the messages delivered twice |
| **Exactly 25 of 25 AI replies** | with a limit of 25 and 150 customers writing at once. The other 125 were handed to a person |
| **91% of questions** | had the right passage among the five the agent reads. Exact keyword search alone reached 55% |
| **0.26 seconds** | added by the platform to the time the AI model takes |

These are benchmark results on demo data, run on one ordinary PC with a stand-in for the language model. They are not customer statistics. **[How they were measured](case-studies/benchmarks.md)**

## The technology

| Area | What is inside |
|---|---|
| **Retrieval (RAG)** | BM25 keyword ranking and vector embeddings, merged with reciprocal rank fusion. Handles Sinhala and Tamil words |
| **Agent behaviour** | Function calling lets the model itself ask for a person. Company keywords, opening hours and offers shape each answer |
| **Reliability** | Durable job queue, idempotent events, retries with exponential backoff, fallback model |
| **Cost control** | Token reservation before each call, settlement after it, and limits per day and month for each company |
| **Multi-tenancy** | Data separated per company, plans with limits, five company roles and audited support access |
| **Security** | Encrypted keys with rotation, scrypt password hashing, HMAC-signed webhooks, SSRF protection, sign-in lockout |
| **Observability** | Tokens, cost, time, sources and result recorded for every AI request |

**[Read the engineering case study](case-studies/sera-ai.md)** · **[See the benchmarks](case-studies/benchmarks.md)**

## How it works

```mermaid
flowchart LR
    W["Website chat"] --> API["FastAPI<br/>REST API and webhooks"]
    I["Shared team inbox"] --> API
    M["Company software"] --> API
    P["React panel"] --> API
    API --> Q[("Durable<br/>job queue")]
    Q --> A["AI agent worker"]
    A --> R["Hybrid retrieval<br/>BM25 + embeddings"]
    R --> K[("Company<br/>knowledge")]
    A --> G["Token limits"]
    A --> L["Language model<br/>+ fallback model"]
    L -->|"asks for a person"| H["Human handover"]
    L -->|"answers"| C["Customer"]
```

## The product

| Agents, each with its own tone, languages and hours | Try an agent before customers meet it |
|---|---|
| ![The list of AI agents](assets/sera-agents.webp) | ![A test chat that shows the source and the token count](assets/sera-agent-test.webp) |
| **Knowledge from PDF, Word, Excel, CSV and web pages** | **Customers who need a person are never lost** |
| ![The knowledge base](assets/sera-knowledge.webp) | ![The human handover inbox](assets/sera-handover.webp) |
| **Tokens and cost for every company, agent and model** | **Every AI request can be traced** |
| ![Token usage and cost](assets/sera-token-usage.webp) | ![The AI request log](assets/sera-request-log.webp) |

### Sign-in, in dark and light

| Dark | Light |
|---|---|
| ![The sign-in page in the dark theme](assets/sera-login-dark.webp) | ![The sign-in page in the light theme](assets/sera-login-light.webp) |

### Platform dashboard and phone

![The platform dashboard in the dark theme](assets/sera-admin-dashboard-dark.webp)

![The panel on a phone, in light and dark themes](assets/sera-phone.webp)

## A complete product, not just an AI demo

- **Grounded answers.** Hybrid retrieval combines exact wording with semantic meaning across company documents and web content.
- **Safe handover.** Customers reach a person when they ask, when an answer fails, or when a company limit is reached.
- **Operational resilience.** Durable jobs survive restarts, repeated events are handled once, providers are retried and a fallback model is available.
- **Commercial controls.** Plans, company roles, token budgets and cost reporting are part of the same product.
- **Accountable AI.** Every request records its sources, tokens, cost, duration and outcome.
- **Production ownership.** The shipped system includes onboarding, security, automated tests, HTTPS, backups and health checks.

## Building it alone

With no team to share the work, every choice also had to be one that a single person can keep running.

- **Safety in the foundation.** Separate data per company, limits and handover are part of the core design, not settings added on top.
- **Few moving parts.** One service, one database and one panel. Each extra part would have been one more thing for me alone to keep running.
- **Tests where mistakes are expensive.** They cover double answers, limits, handover, provider failures and access between companies.
- **Written down.** Setup guides and deployment steps exist, so that a second developer could take over.

## Contact

**Anas Akram** · [github.com/anasakram12](https://github.com/anasakram12)

I am interested in technical lead and engineering lead roles, and happy to walk through the architecture or give a live demo.

---

The source code is private. Every company, person and figure in the screenshots is demo data.

© 2026 Anas Akram and TechSerandib Elite Solutions (Pvt) Ltd. The images and text may not be reused without permission.
