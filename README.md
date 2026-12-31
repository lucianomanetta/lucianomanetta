## Luciano Manetta

Systems architect. Twenty years building technical systems inside customer organisations, and the last three building LLM systems in domains where a wrong output carries a legal consequence.

I led management and KPI system implementations on site for **Bekaert** in Belgium, **ArcelorMittal** in Mexico and **Vale** in Indonesia, with engagements at Petrobras, Gerdau, Holcim, St. Mary Cement in Canada and Grupo Votorantim. I have operated my own performance-management SaaS with paying client organisations since 2013.

Today I architect and ship multi-tenant platforms into Brazilian tax, labour and judicial compliance, where every number has to be traceable to its source. I answer for every stage: architecture, data model, integrations, infrastructure, security, the AI layer and the acceptance tests. I own the specification and the verification, and coding agents implement between the two.

### Applied AI

**A domain-specialised agent for fiscal workflows, running on a 30B model.** Natural-language understanding in Portuguese, per-session context, retrieval over a curated knowledge base with SQLite FTS5 and BM25, structured tool calling, and a deterministic rules engine held separate from the model, so authorisation never depends on generation. Meta Muse Glimmer 1.5 integrated through OpenRouter behind a replaceable inference interface, with provider and model selected explicitly per conversation and no silent fallback.

**Agent-to-agent interoperability, with A2A and the Model Context Protocol.** Capability discovery from documentation, OpenAPI and an agent card. Session negotiation and tool integration through structured contracts. Interoperation with an independent agent, with identity and authorisation boundaries preserved across the hop. The operations engine stays the single source of business rules, so they are never duplicated across agents.

**A local inference server, built and operated.** llama.cpp as the runtime, serving an HTTP interface compatible with Chat Completions, running 4-bit quantised GGUF models with context sizing and execution parameters tuned per model. Vulkan acceleration on an integrated Intel Arc GPU with full layer offload. CPU measured against GPU for load time, latency, tokens per second, shared-memory consumption and paging, with supervision that caps execution and halts inference on critical memory, disk or GPU conditions.

**Model selection decided by measurement.** A local 8B model ran twelve scripted support scenarios, scored on Brazilian Portuguese, contextual understanding, structured tool calls and resistance to instructions embedded in documents. Its errors led to evaluating the 30B model that the agent now runs on, with token spend and cost tracked per turn.

### Writing

**[Shipping regulated systems with coding agents](https://github.com/lucianomanetta/scrap/blob/main/docs/shipping-regulated-systems-with-coding-agents.md)**
The five decisions that have to leave the agent's reach before any code is written, specification as the real work, mutual-TLS integration with Brazilian federal APIs, and autonomy measured by blast radius instead of difficulty.

**[Engineering with AI agents: field notes](https://github.com/lucianomanetta/engineering-with-ai-agents)**
Ten principles for directing coding agents on work that has to hold up, and the rules agents do not arrive knowing. Programming got cheap. Knowing what must not break did not.

### Systems

| | |
|---|---|
| **[SCRAP](https://github.com/lucianomanetta/scrap)** | Multi-tenant tax intelligence over Brazil's official fiscal sources, with every finding traceable back to the record it came from. |
| **[TRANSITAX](https://github.com/lucianomanetta/transitax)** | Judicial payroll-tax compliance automation for Brazil. |

### Public data at national scale

A national tax-debt series of over eleven million rows in quarterly snapshots accumulated since 2020, joined by company registration to the federal business registry, with each new publication compared against the previous one to record what changed per entry. Source quality audited and catalogued, so a fall caused by a publication failure is never read as a real reduction. Aggregates counted by principal debtor, so one entry of a million with three co-liable parties is a million, not four.

### Working with

LLM inference and serving · llama.cpp and quantised GGUF · RAG and retrieval-quality evaluation · Model Context Protocol and A2A · provider APIs (Claude, GPT, Gemini) · prompt-injection testing · coding agents as a development layer · TypeScript · NestJS · Prisma · PostgreSQL · SQLite · React · Python · Django · Docker · mutual TLS against government APIs · multi-tenancy with row-level security · audit trails that have to hold up

---

Belo Horizonte, Minas Gerais, Brazil. Brazilian and Italian citizen. Portuguese (native), English (fluent), Spanish and Italian (professional working).

[lm.tec.br](https://www.lm.tec.br) · [LinkedIn](https://www.linkedin.com/in/luciano-manetta-45276514) · luciano@lm.tec.br
