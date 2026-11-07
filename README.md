## Luciano Manetta

Systems architect. Twenty years building technical systems inside customer organisations, and the last three building them through AI coding agents.

I led management and KPI system implementations on site for **Bekaert** in Belgium, **ArcelorMittal** in Mexico and **Vale** in Indonesia, with engagements at Petrobras, Gerdau, Holcim, St. Mary Cement in Canada and Grupo Votorantim. I have operated my own performance-management SaaS with paying client organisations since 2013.

Today I architect and ship multi-tenant platforms into Brazilian tax, labour and judicial compliance, where a wrong output has a legal consequence and every number has to be traceable to its source. I write the architecture, the data model, the security posture and the acceptance criteria. Coding agents implement against them.

### Writing

**[An agent's report is not evidence](https://github.com/lucianomanetta/murphy/blob/main/docs/an-agents-report-is-not-evidence.md)**
Independent observability for AI coding agents: why self-report fails and how it fails, what it means to reconstruct an agent's work from outside, the four-way separation of observed fact from inference, and where divergence concentrates across more than 50,000 observed operations. Includes the productivity finding I did not expect, which is that most agent time disappears into caution that is not proportional to risk.

**[Shipping regulated systems with coding agents](https://github.com/lucianomanetta/scrap/blob/main/docs/shipping-regulated-systems-with-coding-agents.md)**
The five decisions that have to leave the agent's reach before any code is written, specification as the real work, mutual-TLS integration with Brazilian federal APIs, and autonomy measured by blast radius instead of difficulty.

**[Engineering with AI agents: field notes](https://github.com/lucianomanetta/engineering-with-ai-agents)**
Ten principles for directing coding agents on work that has to hold up, and the rules agents do not arrive knowing. Programming got cheap. Knowing what must not break did not.

### Systems

| | |
|---|---|
| **[MURPHY](https://github.com/lucianomanetta/murphy)** | Local-first Windows visibility for AI coding agents. Reconstructs on the machine what an agent actually did and compares it against what the agent reported. |
| **[murphy-mcp](https://github.com/lucianomanetta/murphy-mcp)** | An MCP server that gives a coding agent a record it did not write: what changed on disk and in git, held against what the agent said it did. |
| **[SCRAP](https://github.com/lucianomanetta/scrap)** | Multi-tenant tax intelligence over Brazil's official fiscal sources, with every finding traceable back to the record it came from. |
| **[TRANSITAX](https://github.com/lucianomanetta/transitax)** | Judicial payroll-tax compliance automation for Brazil. |

### Working with

Coding agents as a development layer · MCP servers · TypeScript · NestJS · Prisma · PostgreSQL · React · Python · Django · C# and .NET · Docker · mutual TLS against government APIs · multi-tenancy with row-level security · audit trails that have to hold up

---

Brazilian and Italian citizen. Portuguese (native), English (fluent), Spanish and Italian (professional working).

[lm.tec.br](https://www.lm.tec.br) · [LinkedIn](https://www.linkedin.com/in/luciano-manetta-45276514) · luciano@lm.tec.br
