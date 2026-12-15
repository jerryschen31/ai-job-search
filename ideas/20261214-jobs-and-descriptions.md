# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-14

## Summary

- **Sources used:** LinkedIn public guest endpoints (`search` and `detail`), Built In (`search`, two queries), Greenhouse (`search`, Anthropic only). Lever, Ashby, Workday and Levels.fyi were not run. WebSearch and WebFetch were not needed.
- **Postings listed:** 103 rows (95 LinkedIn, 6 Built In, 2 Greenhouse). That is above the 40–80 target, because each LinkedIn page returns ten results and the city searches overlap. Rows are de-duplicated by posting ID. Every link is a URL returned by a tool, or the LinkedIn `/jobs/view/<id>` URL for an ID returned by `search`.
- **Full descriptions read:** 25, all via LinkedIn `detail` and all read in full this run. The sample is not random. I chose it to cover every level and to weight AI-agent, platform/infrastructure and biotech roles, because those are most relevant to Jerry. Counts are my own reading of each description and include "preferred" items. They are approximate. Percentages are of n=25.
- **Level mix of the 25:** 12 Senior, 1 Senior/Principal (Genentech), 1 Senior/Staff (insitro), 3 Staff, 1 Staff/Principal (Lila), 1 Senior Staff (Tempus), 6 Principal.
- **Location filtering:** City searches for San Jose, Sunnyvale, Mountain View, Palo Alto, Santa Clara, South San Francisco, Cupertino and the "San Francisco Bay Area" returned mostly Bay Area roles. The "United States, remote" search returned only out-of-area office roles (Missouri, Texas, Utah and others), so I listed none of them. Imply (Burlingame) is tagged "Remote" in its title. Tempus lists a "Remote - USA" pay band.
- **Recency:** LinkedIn rows are limited to the last 7 days (`--jobage 7`). Built In shows relative dates only. The 6 Built In rows shown were "Yesterday" to "5 Days Ago". Built In has no age filter, and I did not page deeper.
- **Headline findings:**
  - **Kubernetes, Python and distributed systems** each appear in 15 of 25 postings (60%). Observability follows at 56%. AWS and agents/agentic systems tie at 52%.
  - **Agentic AI is now a majority theme in this sample (52%)**, partly because I weighted the sample toward it. Sandboxing, identity for agents, and evals as a release gate are the sharpest asks. NVIDIA names Claude Code in its Lead Principal posting.
  - **Posted base pay midpoints:** Senior about $211K (n=12, with several very wide bands). Staff about $280K (n=4). Principal about $291K (n=7).
  - **Best matches for Jerry:** Genentech Senior/Principal AI Engineer (agentic platform), Xaira Senior Backend (X-Scientist), 23andMe Senior SWE, insitro Senior/Staff Imaging, and Lila Sciences Staff/Principal Search & Retrieval.

## Change since last report (2026-12-13)

Each report uses a different, hand-picked sample (n=25 both times), so shifts are mostly sampling effects, not market moves.

- **Higher shares today:** Python 36% → 60%. Kubernetes 40% → 60%. Distributed systems 48% → 60%. AWS 24% → 52%. Agents 36% → 52%. Observability 36% → 56%. Go 24% → 40%. IaC/Terraform 16% → 36%. Today's sample has more infrastructure and AI-platform roles and fewer Java, C/C++ systems roles (only 4 each).
- **Salaries:** Senior midpoint about $205K → about $211K. Staff about $230K → about $280K. Principal had one data point yesterday and has seven today. Staff is higher because today's Staff set is Snap, Stripe, Robinhood and Lila at $224K+ lower bounds.
- **Seen again:** Genentech, 23andMe, insitro, Tempus AI, Stripe, Databricks, Sentry, Brex, MongoDB, Salesforce, Snap, Robinhood-style fintech infra, Oracle, Roblox, Zscaler, CoreWeave, ServiceNow, Anthropic, Replit, Reddit, Rippling.
- **New to the read sample today:** Formation Bio, Xaira Therapeutics, Lila Sciences, Rapid7, AppFolio, ClickHouse, Nextdoor, ByteDance, Supermicro, Robinhood, NVIDIA Lead Principal (Enterprise Agentic AI), AWS Principal Engineer.

## Top 20 technical skills (n=25)

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Kubernetes | 15 | 60% |
| 1 | Python | 15 | 60% |
| 1 | Distributed systems | 15 | 60% |
| 4 | Observability / monitoring / tracing | 14 | 56% |
| 5 | AWS (named) | 13 | 52% |
| 5 | Agents / agentic systems | 13 | 52% |
| 7 | Go | 10 | 40% |
| 7 | Docker / containers | 10 | 40% |
| 7 | Security, identity, sandboxing | 10 | 40% |
| 10 | Terraform / infrastructure as code | 9 | 36% |
| 11 | LLMs / generative AI | 8 | 32% |
| 11 | AI coding tools in the workflow | 8 | 32% |
| 13 | CI/CD | 6 | 24% |
| 13 | LLM / agent evaluation | 6 | 24% |
| 13 | RAG / retrieval | 6 | 24% |
| 16 | Kafka / streaming / queues | 5 | 20% |
| 16 | SQL / Postgres / Aurora | 5 | 20% |
| 16 | Regulated or compliance context (GxP, HIPAA, SOC 2, FedRAMP, IL6, PCI) | 5 | 20% |
| 19 | Java | 4 | 16% |
| 19 | C / C++ | 4 | 16% |

**Next:** workflow orchestrators (Argo, Airflow, Temporal, durable execution) 4 (16%). Rust 2. TypeScript 2. Datadog/Prometheus/Grafana by name 2. **MCP by name:** 2 (Genentech, Rapid7). **GPU inference:** 1 (NVIDIA Lead Principal). Counting rules: "Python" includes "Go or Python" wording. "AWS" includes Aurora/EKS/CDK when named with AWS. "AI coding tools" counts roles that expect daily AI-assisted coding.

## Top 10 experience requirements (n=25)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Stated minimum years of experience | 23 | 92% |
| 2 | Cross-functional partnering | 17 | 68% |
| 3 | Hands-on agent or LLM work | 13 | 52% |
| 4 | Mentoring / raising the team's bar | 11 | 44% |
| 4 | Setting architecture or technical direction | 11 | 44% |
| 4 | End-to-end ownership (design → production) | 11 | 44% |
| 7 | Degree mentioned | 10 | 40% |
| 7 | In-office or hybrid attendance stated | 10 | 40% |
| 9 | On-call, incident response or production operation | 8 | 32% |
| 9 | Daily use of AI tools expected | 8 | 32% |

- **In-office rules:** Snap says 4+ days a week. Formation Bio (hybrid 3 days, primarily New York and Boston hubs, Bay Area "may also be considered"), Robinhood, Sentry, insitro and Brex say three days. Stripe says at least 50% in office, or remote if you live 35+ miles from an office. MongoDB IAM is the only remote role in the sample, and it requires US citizenship on US soil (FedRAMP).
- **Degree rules:** AppFolio requires a Master's or Ph.D. in CS or ML. Genentech accepts "BS + 4–7 years, MS + 3–5, or PhD + 0–2" for Senior.
- **Algorithm- or systems-heavy flags:** Oracle Principal (DPU packet processing in C/C++), ByteDance (edge traffic infrastructure in Go/C/C++/Rust and Linux internals), ClickHouse (Linux storage, CoW filesystems, Postgres internals in Go/C/Rust), and by title only NVIDIA CUDA UMD Principal. Jerry should skip these.
- **AI as a hiring signal:** Nextdoor says it expects staff to use "Claude, Gemini, ChatGPT, and Glean" and to take ownership of AI-assisted output. Snap and Formation Bio ask for AI-assisted development with validation of the output.

## Senior vs Staff vs Principal

| Level | Read | Minimum years (where stated) | What the postings emphasise |
|---|---|---|---|
| Senior | 12 (plus Genentech Sr/Principal and insitro Sr/Staff) | Median 5 (2, 4, 4, 5, 5, 5, 5, 5, 5, 7, 8; n=11; ByteDance states none) | Own a service or feature from design to production; strong in one language; operate what you ship; some mentoring |
| Staff | 3 (plus Lila Staff/Principal and Tempus Senior Staff) | 8, 9, 10 (Snap, Robinhood, Stripe), median 9; Lila 8+, insitro 6+ | Operate highly available systems at scale; lead roadmap; incident response; influence across teams |
| Principal | 6 | Median 11 (8, 8, 10, 12, 13, 15; n=6) | Set technical direction for a platform; multi-team architecture; mentor seniors; be "hands-on builder", not strategy only |

- **Genentech states the step explicitly.** Senior "leads delivery of major platform workstreams" (typically BS + 4–7 years). Principal "owns technical direction and outcomes for the platform as a whole", is "the group's go-to decision maker on architecture" and sets standards other teams adopt (typically BS + 7–12 years).
- **Years do not track title.** NVIDIA Lead Principal asks for 15+. Rapid7 Principal asks for 13+. Oracle and Salesforce Principals ask for 8+. Sentry's Senior role pays up to $400K.
- **Title labels differ.** Salesforce uses "Principal Member of Technical Staff". NVIDIA uses "Lead Principal" and Level 4/Level 5. AWS posts "Principal, Senior, Distinguished Engineer" as one requisition.
- **Principal postings insist on hands-on work.** NVIDIA: "This is not a strategy-only or governance-only role." Rapid7: "stay hands-on with the hardest problems."

## Emerging and rising signals

- **Running agents safely (sandboxing, identity, graduated autonomy).**
  - [Rapid7 Principal AI Engineer, Agentic Platform](https://www.linkedin.com/jobs/view/4499377650): sandboxed tool execution (gVisor, Firecracker), per-agent identities, scoped short-lived tokens, "recommend-only, approve-to-act, and autonomous modes", kill switch, and "evals as the release gate for every agent we ship". Names MCP.
  - [Genentech Senior/Principal AI Engineer](https://www.linkedin.com/jobs/view/4492466329): evaluate agents with an agentic evaluation framework, then deploy via "sandboxing, scoped permissions, monitoring, and rollback". Names Model Context Protocol and "running untrusted or model-generated code safely".
  - [Robinhood Staff SWE, AI Security](https://www.linkedin.com/jobs/view/4474098574): platform and guardrails so security teams can build and operate AI agents.
- **Enterprise agent platforms that name Claude Code.** [NVIDIA Lead Principal Engineer, Enterprise Agentic AI Platform](https://www.linkedin.com/jobs/view/4499795955): prototypes with "Cursor, Claude Code, and Claude Cowork", multi-agent orchestration with LangChain/LangGraph, persistent agent memory, data flywheels, and GPU inference. Pay $285K–$546K.
- **Agent and tool backends for scientists.** [Xaira Senior Backend](https://www.linkedin.com/jobs/view/4467135084) (tool-calling infrastructure, long-running workflow runtimes, provenance, idempotency), [insitro Imaging](https://www.linkedin.com/jobs/view/4459071314) ("agentic analysis" in drug discovery) and [Tempus Senior Staff](https://www.linkedin.com/jobs/view/4492841549) (oncology foundation models plus agentic platforms with human-in-the-loop safety).
- **Scientific retrieval and GraphRAG.** [Lila Sciences Staff/Principal, Search & Retrieval](https://www.linkedin.com/jobs/view/4483706444): hybrid lexical/vector retrieval, knowledge graph, "agentic search", and retrieval-quality evaluation (recall, groundedness, citation accuracy). It lists GxP and ALCOA+ data integrity as a bonus.
- **Infrastructure that humans and AI agents both drive.** [NVIDIA DSX OS Control Plane](https://www.linkedin.com/jobs/view/4493174013) (APIs "that enable humans and AI agents to provision and handle compute, networking, and infrastructure"). [Sentry Developer Infrastructure](https://www.linkedin.com/jobs/view/4477891345) (environments and CI that give AI coding agents context and access). [ClickHouse Managed Postgres Branching](https://www.linkedin.com/jobs/view/4499612814) ("powers ... AI coding agents").
- **AI-native engineering as a baseline.** [Formation Bio Senior SWE](https://www.linkedin.com/jobs/view/4469190568): "This is an AI-native engineering role", with daily use of LLMs and agentic coding systems. [Nextdoor](https://www.linkedin.com/jobs/view/4492763017) and [Snap](https://www.linkedin.com/jobs/view/4493697409) set similar expectations.
- **Public-sector and classified deployments.** [Salesforce Missionforce Operations](https://www.linkedin.com/jobs/view/4499495371): IL6, data sovereignty, limited-connectivity deployments.
- **Reinforcement learning on agent policies.** [AppFolio Principal ML Engineer](https://www.linkedin.com/jobs/view/4501317459): RL over agent action policies, LLM post-training (SFT, RLHF, DPO). It requires a Master's or Ph.D.

## Salary ranges (posted base, USD)

Midpoints use one posting per company and the stated range for the stated location. Many ranges span several levels, so a low end may belong to a lower level than the title. Formation Bio labels its range "Total Compensation Range".

| Level | n | Median midpoint | Median low / high | Notes |
|---|---|---|---|---|
| Senior | 12 | about $211K | about $178K / about $239K | Xaira $205K–275K, Nextdoor $187K–238K, Brex $192K–240K, ClickHouse $170K–250K, Formation $185.5K–232K, Databricks $159.9K–219.9K, 23andMe $160K–200K, Supermicro $160K–200K, MongoDB $126K–248K, Sentry $190K–400K, NVIDIA DSX L4 $187.5K–364K, ByteDance $162K–387.6K |
| Staff | 4 | about $280K | n/a | Snap $229K–343K (Zone A), Stripe $224K–336K, Lila $224K–336K (Staff/Principal), Robinhood $230K–270K (Menlo Park). Not in the median: insitro Senior/Staff $191K–233K, Tempus Senior Staff $230K–290K |
| Principal | 7 | about $291K | n/a | NVIDIA Lead Principal $285K–546K, Rapid7 $276.3K–373.8K, AppFolio $264K–363K, Salesforce $197.3K–313.7K ($237.7K–344.7K in select SF-area cities), Genentech Principal $201.3K–373.8K, AWS Sunnyvale $230.1K–311.2K, Oracle $114.6K–234.6K (spans levels) |

- **Genentech Senior** posts $168.1K–312.3K for the same role.
- **Built In ranges** (not in the medians): Snap Staff ML Infra Data $195K–343K, Zscaler Staff $152K–190K, CoreWeave Staff $188K–275K, ServiceNow Staff $167K–291K, ServiceNow Senior Staff Agent Eval $161K–274K.
- **Not captured:** most of the roughly 75 rows I did not open. Their salary column says "—".

## Fit for Jerry

Based on `CLAUDE.md` and `.claude/skills/job-application-assistant/01-candidate-profile.md`.

**Top skill gaps against today's demand:**
- **Go (40%)** and **Kubernetes depth (60%).** Jerry's profile lists Docker, AWS Batch and Terraform, not running Kubernetes clusters.
- **Observability stacks (56%)** such as Datadog, Prometheus and Grafana, and **Kafka/streaming (20%).** Neither is in the profile.
- **Large-scale distributed systems and on-call (60% and 32%).** Jerry's strength is 0-to-1 cloud data platforms, GxP validation and cross-functional leadership, not internet-scale services.
- **Security, identity and sandboxing (40%).** No direct experience listed, and it is the core of the agent-platform roles at Rapid7, Robinhood and Genentech's preferred list.
- **LLM evals and MCP by name.** Jerry has Claude Code and agentic AI experience, but evals and MCP are explicit asks (24% and 2 postings).
- **Hard no:** Oracle DPU, ByteDance edge traffic, ClickHouse storage internals, and NVIDIA CUDA (by title). Also AppFolio, which needs a Master's or Ph.D. with LLM post-training and RL.

**Five best matches:**

1. **[Genentech, Senior/Principal AI Engineer, Agentic Systems, AI for Drug Discovery](https://www.linkedin.com/jobs/view/4492466329)** (South San Francisco). Python backend and agentic platform for drug discovery, with workflow state, evals, MCP and bioinformatics listed as preferred. Salary $168.1K–312.3K (Senior) or $201.3K–373.8K (Principal). It is at Jerry's current employer, so it would be an internal move. Relocation is not offered, which is fine.
2. **[Xaira Therapeutics, Senior Software Engineer, Backend](https://www.linkedin.com/jobs/view/4467135084)** (Bay Area, text says South San Francisco). Strong Python, tool-calling infrastructure, long-running workflows, provenance and a biology background that is "optional". Base $205K–275K. Needs 4+ years, so it may sit below Jerry's level. Temporal is a plus.
3. **[23andMe, Senior Software Engineer](https://www.linkedin.com/jobs/view/4499051911)** (Palo Alto, hybrid). Python, Terraform on AWS, Docker and CI/CD on genomics data pipelines. The closest match on stack and domain. Base $160K–200K and 4+ years, so it is a level below Jerry's.
4. **[insitro, Senior/Staff Software Engineer, Imaging](https://www.linkedin.com/jobs/view/4459071314)** (South San Francisco, hybrid 3 days). Python-first ML platform for terabyte-scale biological data, with Argo or Airflow, Kubernetes and "agentic analysis". Base $191K–233K. PyTorch, Ray and Dask are gaps.
5. **[Lila Sciences, Staff/Principal Engineer, Search & Retrieval](https://www.linkedin.com/jobs/view/4483706444)** (San Francisco). Python, FastAPI, Kubernetes, Terraform and AWS, with GxP, ALCOA+, LIMS and bioinformatics listed as bonuses. Base $224K–336K and 8+ years. It requires production RAG or knowledge-graph ownership, which Jerry would have to show through his agentic work. It is in San Francisco, not the South Bay.

**Honourable mentions:** [Formation Bio Senior SWE](https://www.linkedin.com/jobs/view/4469190568) (AI-native, pharma domain, $185.5K–232K, but hiring is primarily in New York and Boston and the Bay Area is "may also be considered"). [Sentry Developer Infrastructure](https://www.linkedin.com/jobs/view/4477891345) (Python, Docker, CI/CD and an AI coding agent angle, San Francisco, hybrid, $190K–400K, no biotech). [Tempus Senior Staff](https://www.linkedin.com/jobs/view/4492841549) (Redwood City, agentic platform, but it includes foundation-model training, which is closer to ML research). [NVIDIA Lead Principal, Enterprise Agentic AI](https://www.linkedin.com/jobs/view/4499795955) (Santa Clara, names Claude Code, but asks for 15+ years and expert Kubernetes).

## All postings (103)

Level is taken from the title. LinkedIn "Posted" dates come from the tool (ISO dates). Built In shows relative dates as of 2026-12-14. Titles ending in "…" were cut off by the table output. Salary "—" means not captured. Rows marked * were read in full.

| Company | Title | Level | Location | Posted | Salary | Link |
|---|---|---|---|---|---|---|
| Rivian | Sr. Software Engineer, Middleware, Autonom… | Senior | Palo Alto, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4458693649) |
| Reddit | Senior Software Engineer - Messaging | Senior | San Francisco, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4449070683) |
| Clover | Senior Software Engineer | Senior | Sunnyvale, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499624402) |
| General Motors | Senior Backend Software Engineer, Commerci… | Senior | Sunnyvale, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4468300671) |
| Rippling | Senior Software Engineer, Backend Full Sta… | Senior | San Francisco, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4460339250) |
| NVIDIA* | Senior Software Engineer, DSX OS Control Plane | Senior | Santa Clara, CA | 2026-12-13 | $187.5K–364K (L4) | [LinkedIn](https://www.linkedin.com/jobs/view/4493174013) |
| Rippling | Senior Software Engineer, Backend - Emergi… | Senior | San Francisco, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4460326452) |
| Snowflake | Senior Software Engineer - Foundation DB | Senior | Menlo Park, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4493236346) |
| NVIDIA | Senior Software Engineer, Embedded Platfor… | Senior | Santa Clara, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4448261405) |
| Intuitive | Senior Software Engineer - Video Display P… | Senior | Sunnyvale, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4468678839) |
| Snap Inc.* | Staff Software Engineer, Backend, Level 6 | Staff | Sunnyvale, CA | 2026-12-14 | $229K–343K (Zone A) | [LinkedIn](https://www.linkedin.com/jobs/view/4493697409) |
| OKX | Staff/Sr Staff Software Engineer, Payment… | Staff/Senior Staff | San Jose, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492552208) |
| Snap Inc. | Staff Software Engineer, Ads Signals and M… | Staff | Sunnyvale, CA | 2026-12-14 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4493906130) |
| Walmart | Staff, Software Engineer -WFS & Marketplac… | Staff | Sunnyvale, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4457700411) |
| Walmart | Staff, Software Engineer - Backend/ML | Staff | Sunnyvale, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4454181001) |
| Robinhood* | Staff Software Engineer, AI Security | Staff | Menlo Park, CA | 2026-12-10 | $230K–270K | [LinkedIn](https://www.linkedin.com/jobs/view/4474098574) |
| Walmart Global Tech | (USA) Staff, Software Engineer | Staff | Sunnyvale, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4475290726) |
| Zscaler | Sr. Staff Software Development Engineer | Senior Staff | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4465906539) |
| Equinix | Senior Staff Engineer, Product Software | Senior Staff | Redwood City, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499510076) |
| Zscaler | Staff Software Development Engineer | Staff | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4476536329) |
| Salesforce* | Principal Backend Software Engineer, Agentforce Operations | Principal | San Francisco, CA | 2026-12-08 | $197.3K–313.7K ($237.7K–344.7K select SF cities) | [LinkedIn](https://www.linkedin.com/jobs/view/4499495371) |
| Palo Alto Networks | Principal Engineer Software (DLP) | Principal | Santa Clara, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4363165173) |
| AWS* | Principal Engineer, Amazon (Multiple Locations) | Principal | Sunnyvale, CA | 2026-12-09 | $230.1K–311.2K (Sunnyvale) | [LinkedIn](https://www.linkedin.com/jobs/view/4455921774) |
| Oracle | Senior Principal Software Developer | Principal | Santa Clara, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4429461044) |
| Roblox | Principal Software Engineer, WebRTC | Principal | San Mateo, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4484804145) |
| Amazon | Principal Software Engineer, Amazon DSP (D… | Principal | Palo Alto, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4456723075) |
| Oracle* | Principal Software Engineer, Core Infrastructure | Principal | Santa Clara, CA | 2026-12-11 | $114.6K–234.6K | [LinkedIn](https://www.linkedin.com/jobs/view/4499120335) |
| NVIDIA | Principal Engineer, CUDA UMD - GPU Kernel… | Principal | Santa Clara, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4395469533) |
| Palo Alto Networks | Sr Principal Engineer Software | Principal | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4491342406) |
| AWS | Principal Software Engineer | Principal | Santa Clara, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4481565650) |
| Whatnot | Staff Software Engineer, Discovery Platfor… | Staff | San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4474999704) |
| Stripe* | Staff Software Engineer, Core Infrastructure | Staff | San Francisco, CA | 2026-12-12 | $224K–336K | [LinkedIn](https://www.linkedin.com/jobs/view/4501538798) |
| Asana | Staff Software Engineer, Real-Time Sync In… | Staff | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4478647198) |
| Snap Inc. | Staff Software Engineer, Backend, Level 6 | Staff | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4484209964) |
| Rippling | Staff Software Engineer - Core Experience… | Staff | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4458526715) |
| Braze | Staff Software Engineer, Canvas Logic & Ex… | Staff | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4493203018) |
| Replit | Senior Staff Software Engineer, Connectors… | Senior Staff | Foster City, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4491885723) |
| Imply | Staff Software Engineer (Remote) | Staff | Burlingame, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4457080145) |
| Databricks | Sr. Software Engineer - Ingestion Core tea… | Senior | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4466242905) |
| MongoDB* | Senior Software Engineer, Identity & Access Management (FedRamp) | Senior | San Francisco, CA (remote US) | 2026-12-11 | $126K–248K | [LinkedIn](https://www.linkedin.com/jobs/view/4467933226) |
| Higharc | Sr. Software Engineer, Structural | Senior | San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4456549970) |
| Lucid Motors | Senior Embedded Software Engineer, Platfor… | Senior | Newark, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4500135246) |
| Philo | Sr. Backend Software Engineer (Ad Engineer… | Senior | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4478804781) |
| Intel | Senior AI Software Development Engineer | Senior | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4500636450) |
| NVIDIA | Senior Context Fusion AI Engineer - Autono… | Senior | Santa Clara, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4468029703) |
| NVIDIA | Senior Software Engineer - AI Inference Pe… | Senior | Santa Clara, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4471576327) |
| Salesforce | Senior Member of Technical Staff - AI Rese… | Senior | Palo Alto, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4500479151) |
| Supermicro* | Sr. Software Engineer - AI Agent and LLM Applications | Senior | San Jose, CA | 2026-12-10 | $160K–200K | [LinkedIn](https://www.linkedin.com/jobs/view/4467900194) |
| LandingAI | Senior Software Engineer - ML Services | Senior | Mountain View, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4410897251) |
| Snowflake | Senior Software Engineer | Senior | Menlo Park, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4500226738) |
| Google | Senior Software Engineer, AI/ML, Google Cl… | Senior | Sunnyvale, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4491842594) |
| Applied Intuition | Senior Software Engineer - Neural Simulati… | Senior | Sunnyvale, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4474990761) |
| AMD | Senior Software Engineer - Efficient GenAI… | Senior | San Jose, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4491696177) |
| ClickHouse* | Senior Platform Engineer, Postgres Branching | Senior | San Francisco, CA | 2026-12-09 | $170K–250K | [LinkedIn](https://www.linkedin.com/jobs/view/4499612814) |
| Databricks* | Sr Software Engineer, Infrastructure | Senior | San Francisco, CA | 2026-12-14 | $159.9K–219.9K | [LinkedIn](https://www.linkedin.com/jobs/view/4402400050) |
| Nextdoor* | Senior Software Engineer, Cloud Engineering | Senior | San Francisco, CA | 2026-12-11 | $187K–238K | [LinkedIn](https://www.linkedin.com/jobs/view/4492763017) |
| Brex* | Senior Software Engineer, Cloud Infrastructure | Senior | San Francisco, CA | 2026-12-11 | $192K–240K | [LinkedIn](https://www.linkedin.com/jobs/view/4501544754) |
| Scribd | Senior Software Engineer, Core Infrastruct… | Senior | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492844536) |
| Sekai | Senior Backend & Cloud Infrastructure Engi… | Senior | San Mateo, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4497415506) |
| NVIDIA | Senior Software Engineer - DGX Cloud | Senior | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4483810971) |
| Roblox | Senior Software Engineer - Compute Cells R… | Senior | San Mateo, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499074400) |
| Altruist | Senior Software Engineer, Cloud Infrastruc… | Senior | San Francisco, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4467432263) |
| Sentry* | Senior Software Engineer, Developer Infrastructure | Senior | San Francisco, CA | 2026-12-13 | $190K–400K | [LinkedIn](https://www.linkedin.com/jobs/view/4477891345) |
| Reddit | Senior Software Engineer, Infrastructure E… | Senior | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4484905377) |
| ByteDance* | Senior Software Engineer - Global Traffic Infrastructure | Senior | San Jose, CA | 2026-12-11 | $162K–387.6K | [LinkedIn](https://www.linkedin.com/jobs/view/4500181835) |
| Rippling | Senior Software Engineer, Backend - Infras… | Senior | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492750352) |
| Oracle | Senior Software Engineer, Core Infrastruct… | Senior | Santa Clara, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4434524864) |
| Google | Senior Software Engineer, Infrastructure,… | Senior | Sunnyvale, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4464516388) |
| Rivian | Sr. Staff ML Engineer, Model Pre-training,… | Senior Staff | Palo Alto, CA | 2026-12-14 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4441151578) |
| DoorDash | Senior Staff Machine Learning Engineer, Ad… | Senior Staff | Sunnyvale, CA | 2026-12-14 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4420161595) |
| Pinterest | Staff Machine Learning Engineer, Ads Light… | Staff | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492755242) |
| Reddit | Staff Machine Learning Engineer, Ads Forec… | Staff | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4484999376) |
| Reddit | Senior Staff Machine Learning Engineer, Ad… | Senior Staff | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492751070) |
| Google | Staff Software Engineer, Applied ML Modeli… | Staff | Mountain View, CA | 2026-12-14 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4500966910) |
| EvenUp | Staff Machine Learning Engineer | Staff | San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4439800403) |
| Rivian | Senior Staff ML Research Engineer, Percept… | Senior Staff | Palo Alto, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4441161274) |
| PayPal | Staff Machine Learning Engineer | Staff | San Jose, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4491525957) |
| DoorDash | Senior/Staff Deep Reinforcement Learning E… | Senior/Staff | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4390081081) |
| insitro* | Senior/ Staff Software Engineer, Imaging | Senior/Staff | South San Francisco, CA | 2026-12-12 | $191K–233K | [LinkedIn](https://www.linkedin.com/jobs/view/4459071314) |
| 23andMe* | Senior Software Engineer | Senior | Palo Alto, CA | 2026-12-08 | $160K–200K | [LinkedIn](https://www.linkedin.com/jobs/view/4499051911) |
| Xaira Therapeutics* | Senior Software Engineer, Backend | Senior | San Francisco Bay Area (text: South San Francisco) | 2026-12-14 | $205K–275K | [LinkedIn](https://www.linkedin.com/jobs/view/4467135084) |
| Genentech* | Senior/Principal AI Engineer, Agentic Systems, AI for Drug Discovery | Senior/Principal | South San Francisco, CA | 2026-12-10 | $168.1K–312.3K (Sr); $201.3K–373.8K (Principal) | [LinkedIn](https://www.linkedin.com/jobs/view/4492466329) |
| Genentech | Senior ML Engineer, Small Molecule Drug Di… | Senior | South San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492224092) |
| Tempus AI* | Senior Staff AI Scientist / Engineer – Oncology Foundation Models & Agentic Platforms | Senior Staff | Redwood City, CA | 2026-12-12 | $230K–290K (CA) | [LinkedIn](https://www.linkedin.com/jobs/view/4492841549) |
| Formation Bio* | Senior Software Engineer | Senior | San Francisco, CA | 2026-12-13 | $185.5K–232K (total comp range) | [LinkedIn](https://www.linkedin.com/jobs/view/4469190568) |
| Lila Sciences* | Staff/Principal Engineer, Search & Retrieval | Staff/Principal | San Francisco, CA | 2026-12-09 | $224K–336K | [LinkedIn](https://www.linkedin.com/jobs/view/4483706444) |
| NVIDIA* | Lead Principal Engineer, Enterprise Agentic AI Platform | Principal | Santa Clara, CA | 2026-12-11 | $285K–546K | [LinkedIn](https://www.linkedin.com/jobs/view/4499795955) |
| AppFolio* | Principal Machine Learning Engineer | Principal | San Francisco, CA | 2026-12-11 | $264K–363K | [LinkedIn](https://www.linkedin.com/jobs/view/4501317459) |
| Prudentia Sciences | Principal AI/ML Engineer | Principal | San Francisco, CA | 2026-12-14 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4500351061) |
| Palo Alto Networks | Principal/Sr. Principal AI Engineer - IT B… | Principal | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4455870897) |
| AWS | Principal, Senior, Distinguished Engineer, … | Principal | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4455928293) |
| AWS | Principal, Senior, Distinguished Engineer, … | Principal | Palo Alto, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4455921433) |
| Palo Alto Networks | Sr Principal Machine Learning Engineer (Ad… | Principal | Santa Clara, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4490824205) |
| ServiceNow | Principal Machine Learning Engineer - Mach… | Principal | Mountain View, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4501750072) |
| Rapid7* | Principal AI Engineer - Agentic Platform | Principal | San Francisco, CA | 2026-12-09 | $276.3K–373.8K | [LinkedIn](https://www.linkedin.com/jobs/view/4499377650) |
| Snap Inc. | Staff Software Engineer, ML Infra Data, Level 6 | Staff | Sunnyvale, CA (and others) | Yesterday | $195K–343K | [Built In](https://builtin.com/job/staff-software-engineer-ml-infra-data-level-6/13345940) |
| Zscaler | Staff Software Engineer - Infrastructure & Cloud Platform | Staff | Santa Clara, CA (also Bellevue, WA) | 4 days ago | $152K–190K | [Built In](https://builtin.com/job/staff-software-engineer-infrastructure-cloud-platform/13202249) |
| Snap Inc. | Staff Software Engineer, Core Infrastructure | Staff | Sunnyvale, CA (and others) | 4 days ago | $195K–343K | [Built In](https://builtin.com/job/staff-software-engineer-core-infrastructure/13202032) |
| CoreWeave | Staff Software Engineer - Build, Test, Deployment | Staff | Sunnyvale, CA (and others) | 4 days ago | $188K–275K | [Built In](https://builtin.com/job/staff-software-engineer-build-test-deployment/13198936) |
| ServiceNow | Staff Software Engineer, Developer Experience - Moveworks | Staff | Mountain View, CA (and others) | 4 days ago | $167K–291K | [Built In](https://builtin.com/job/staff-software-engineer-developer-experience-moveworks/13182587) |
| ServiceNow | Senior Staff Software Engineer, Agent Eval Platform | Senior Staff | Mountain View, CA | 5 days ago | $161K–274K | [Built In](https://builtin.com/job/senior-staff-software-engineer-agent-eval-platform/13091460) |
| Anthropic | Staff+ Software Engineer, Safeguards Model Releases | Staff+ | New York / San Francisco / Seattle | 2026-12-08 | — | [Greenhouse](https://job-boards.greenhouse.io/anthropic/jobs/5505736008) |
| Anthropic | Staff+ Software Engineer, Multi-Agent Systems | Staff+ | New York / San Francisco / Seattle | 2026-12-08 | — | [Greenhouse](https://job-boards.greenhouse.io/anthropic/jobs/5505465008) |
