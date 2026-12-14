# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-13

## Summary

- **Sources used:** LinkedIn (public guest endpoints: `search` and `detail`), Built In (`search` only), Greenhouse (`search` only). Lever, Ashby, Workday and Levels.fyi were not run. WebSearch and WebFetch were not needed.
- **Postings listed:** 96 rows, above the 40–80 target. Each LinkedIn search page returns ten results, and the Bay Area city searches overlap heavily. 80 are from LinkedIn, 14 from Built In and 2 from Greenhouse. Rows are de-duplicated by company and title, so Trade Desk and Deloitte each appear once even though they list two cities. Every link is a URL returned by a tool, or the LinkedIn `/jobs/view/<id>` URL for an ID returned by `search`.
- **Full descriptions read:** 25, all via LinkedIn `detail`. I read about the first 3,000–4,500 characters of each, so some "preferred" lists and salary lines were cut off. Where the salary was cut off, the table says so. No Built In or Greenhouse descriptions were fetched.
- **Level mix of the 25:** 10 Senior, 2 Senior/Staff or Senior/Principal, 5 Staff, 3 Senior Staff, 5 Principal.
- **The sample is not random.** I picked it to cover all levels, with extra weight on AI, platform and infrastructure roles and on biotech and healthcare roles. Counts are my own reading and include "preferred" items. They are approximate, and percentages are of n=25.
- **Location filtering is loose.** LinkedIn's city searches return many of the same San Francisco and Peninsula roles. The "remote, United States" search returned mostly office-tagged roles in Atlanta, Seattle, Chicago and similar cities, so I did not list them. The one clearly remote role in the sample is MongoDB IAM, which says "based remotely in the United States". It also requires US citizenship for FedRAMP. Tempus lists a "Remote - USA" pay band.
- **Recency:** LinkedIn rows are limited to the last 7 days (`--jobage 7`). Built In shows only relative dates. I dropped Built In rows older than 7 days (Box, CoreWeave W&B, Apollo.io and Whatnot Infrastructure Traffic).
- **Headline findings:**
  - **Distributed systems** lead (12 of 25, 48%). Kubernetes follows (10, 40%). Python, agents and observability tie for third (9 each, 36%).
  - **Agentic AI** shows up in 36% of the sample. Evaluation work (Databricks, Genentech, Intuit) and MCP (Intuit) are the sharpest new asks.
  - **Estimated base midpoints** for Senior are about $205K (n=10). Staff and Senior Staff are about $230K (n=6, one posting per company). Principal has one usable data point, Roblox at about $320K.
  - **Best matches for Jerry:** Genentech Senior/Principal AI Engineer (agentic platform), Intuit Senior Staff Agentic AI, 23andMe Senior SWE, insitro Senior/Staff Imaging and Sentry Developer Infrastructure. See "Fit for Jerry".

## Change since last report (2026-12-12)

The last report used a different sample (n=26, 105 rows). Percentages are therefore not directly comparable. Treat the shifts as sampling effects, not market moves. No report exists for 12-11.

- **Lower shares:** Python 62% → 36%. Go 54% → 24%. Observability 54% → 36%. AWS 38% → 24%. Terraform 27% → 16%. Agents 46% → 36%. Today's sample has more Java, C/C++ and systems roles (Oracle, Roblox, PANW, Snowflake) and fewer Go and Python platform roles.
- **Roughly stable:** Kubernetes (38% → 40%) and distributed systems (62% → 48%, still first).
- **Salaries:** Senior median about $229K → about $205K, and Staff about $245K → about $230K. Today's Senior set includes many Built In ranges with wide bands. Principal has too few data points to compare.
- **Seen again:** Genentech, 23andMe, insitro, Stripe, Replit, Reddit, Databricks, MongoDB IAM, Snowflake, Rippling, Salesforce Missionforce, Anthropic Staff+ (Greenhouse), ServiceNow, Oracle, Archer.
- **New to the table (not in the 12-12 table):** Intuit Agentic AI, Hippocratic AI SRE, Tempus AI, Sentry, Brex, Harvey, Pinterest, Clover, Whatnot, Braze, Crunchyroll, Atlassian, Airwallex, GSK.

## Top 20 technical skills (n=25)

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Distributed systems | 12 | 48% |
| 2 | Kubernetes | 10 | 40% |
| 3 | Python | 9 | 36% |
| 3 | Agents / agentic systems | 9 | 36% |
| 3 | Observability / monitoring / tracing | 9 | 36% |
| 6 | Java | 7 | 28% |
| 6 | Security / IAM / auth | 7 | 28% |
| 8 | Go | 6 | 24% |
| 8 | C / C++ | 6 | 24% |
| 8 | AWS (named) | 6 | 24% |
| 8 | LLMs / generative AI | 6 | 24% |
| 8 | Regulated or compliance context (HIPAA, FedRAMP, IL6, data protection) | 6 | 24% |
| 13 | Event-driven / streaming (Kafka, NATS, Pub/Sub, CDC) | 5 | 20% |
| 13 | API design (REST, gRPC) | 5 | 20% |
| 13 | AI-assisted development / AI tools in the workflow | 5 | 20% |
| 16 | Terraform / infrastructure as code | 4 | 16% |
| 16 | Docker / containers | 4 | 16% |
| 16 | CI/CD | 4 | 16% |
| 16 | NoSQL, key-value or search stores | 4 | 16% |
| 20 | SQL / relational databases (Postgres, Aurora) | 3 | 12% |

**Next (3 each, 12%):** TypeScript / React, workflow orchestrators (Airflow, Argo), RAG, LLM / agent evaluation. **MCP by name:** 1 (Intuit). **GPU fleets:** 1 (Hippocratic AI). **Rust:** 0.

## Top 10 experience requirements (n=25)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Stated minimum years of experience | 20 | 80% |
| 2 | Cross-functional partnering | 16 | 64% |
| 3 | Mentoring / raising the team's bar | 15 | 60% |
| 4 | End-to-end ownership (design → production) | 13 | 52% |
| 5 | Setting architecture or technical direction | 10 | 40% |
| 6 | Degree mentioned | 9 | 36% |
| 6 | Hands-on agent or LLM work | 9 | 36% |
| 8 | On-call, incident response or running live production | 8 | 32% |
| 9 | In-office or hybrid attendance stated | 7 | 28% |
| 10 | Regulated or compliance context | 6 | 24% |

- **In-office:** three days a week appears at Rippling, PANW, insitro, Sentry, Brex and Roblox (Tuesday to Thursday). Clover is on-site Monday to Friday.
- **Remote:** MongoDB IAM is the only remote role in the sample.
- **Algorithm-heavy flags:** Rippling Senior Backend lists "deep understanding of CS/algorithms fundamentals". Snowflake FoundationDB lists "strong CS fundamentals including data structures, algorithms" with C++ and database internals. Oracle Core Infrastructure is packet-processing C/C++. Roblox WebRTC is C++ performance work.
- **Notable degree rule:** Hippocratic AI says "Computer Science Degree Required from a top CS program".
- **Notable visa rule:** Clover says it will not consider candidates who need sponsorship now or later.

## Senior vs Staff vs Principal

| Level | Read | Minimum years (where stated) | What the postings emphasise |
|---|---|---|---|
| Senior | 10 (plus 2 Senior/Staff or Senior/Principal) | Median 5 (range 4–10, n=10) | Own a service or feature from design to production; hands-on delivery; some mentoring; strong in one language |
| Staff / Senior Staff | 8 | Median 10 (8, 10, 10, 15; n=4) | Set direction for systems other teams rely on; lead roadmap; operate on-call; cross-team influence |
| Principal | 5 | Median 9 (8, 8, 10, 12; n=4) | Technical leader across multiple teams; architecture decisions; set standards; mentor other seniors |

- **Genentech states the step explicitly.** For the same agentic platform role, Senior "leads delivery of major platform workstreams". Principal also "owns technical direction and outcomes for the platform as a whole" and is the "go-to decision maker on architecture". Typical experience is BS + 4–7 years.
- **Years do not track title.** AWS Principal asks for 12+. Roblox Principal asks for 8+. CoreWeave Staff asks for 15+, while Genentech Principal sits at BS + 4–7.
- **Title labels differ.** Oracle uses "Principal" and "Senior Principal". Archer uses IC5. Salesforce uses "Principal Member of Technical Staff". Several companies pair levels, such as "Senior/Staff" and "Staff/Sr Staff".

## Emerging and rising signals

- **Agent evaluation and quality gates.**
  - [Intuit Senior Staff Agentic AI](https://www.linkedin.com/jobs/view/4500427608): gold datasets, LLM judges validated against human labels, used to gate prompt, model and pipeline changes. Also asks for MCP servers.
  - [Databricks Ingestion Core](https://www.linkedin.com/jobs/view/4466242905): "Build Agentic SDKs with strong evaluations" and "defining effective evals to shorten the development loop".
  - [Genentech Senior/Principal AI Engineer](https://www.linkedin.com/jobs/view/4492466329): evaluate new agents with an agentic evaluation framework, then deploy via sandboxing, scoped permissions, monitoring and rollback.
- **Identity and credentials for agents.** [Replit Senior Staff, Connectors](https://www.linkedin.com/jobs/view/4491885723) covers how users, agents and services get identity and access. It names OAuth 2.0, token refresh, credential proxies and agent execution.
- **Infrastructure that agents drive.**
  - [NVIDIA DSX OS](https://www.linkedin.com/jobs/view/4493174013): APIs and workflows "that enable humans and AI agents to provision and handle compute, networking, and infrastructure resources".
  - [Sentry Developer Infrastructure](https://www.linkedin.com/jobs/view/4477891345): environments, CI and deployment systems that give AI coding agents the context and access they need.
- **GPU and inference fleet management.** [Hippocratic AI Staff SRE](https://www.linkedin.com/jobs/view/4468853034): scheduling, admission control and autoscaling across about 30 models on heterogeneous hardware. It also asks for HIPAA and SOC 2.
- **Healthcare and oncology agent platforms.** [Tempus Senior Staff](https://www.linkedin.com/jobs/view/4492841549): agentic frameworks with human-in-the-loop safety, plus oncology foundation models. Genentech's role sits in the same space.
- **Public-sector and classified AI.** [Salesforce Missionforce](https://www.linkedin.com/jobs/view/4499495371) builds for IL6 and limited-connectivity deployments.
- **AI use as a hiring expectation.** Pinterest says it will explore "how you collaborate with AI" in interviews. 23andMe and Oracle name AI-assisted development in the responsibilities. Several ServiceNow (Moveworks) and Sonar roles in the table are agentic-AI themed, but I did not read their descriptions.

## Salary ranges (posted base, USD)

Midpoints use single-level or clearly bounded ranges, one posting per company. Many ranges span several levels, so the low end often belongs to a lower level than the title.

| Level | n | Median midpoint | Notes |
|---|---|---|---|
| Senior | 10 | about $205K | Reddit $190.8K–267.1K, Databricks $166K–225K, 23andMe $160K–200K, Clover $146K–228K, Crunchyroll $203K–235K, Atlassian $207K–235K, Airwallex $158K–226K, Box $199K–248K, CoreWeave $182K–242K, Braze $129K–234K |
| Staff / Senior Staff | 6 | about $230K | Zscaler $152K–190K, Snap $195K–343K, CoreWeave $188K–275K, ServiceNow $167K–291K, Sonar $145K–190K, Tempus $230K–290K |
| Principal | 1 | n/a (single point) | Roblox $295,250–345,040 |

- **Other posted ranges, not in the medians:**
  - insitro Senior/Staff: $191K–233K.
  - NVIDIA DSX: $187.5K–364K at Level 4 and $232.5K–442K at Level 5.
  - ServiceNow Senior Staff: $191K–334K. The Agent Eval role is $161K–274K.
  - Intuit Senior Staff: $220.5K+ in Mountain View. The upper bound was cut off in my read.
- **Not captured:** Genentech, Stripe, Rippling, Replit and most other roles. The posting text was cut off or has no range.

## Fit for Jerry

Based on `CLAUDE.md` and `.claude/skills/job-application-assistant/01-candidate-profile.md`.

**Top skill gaps against today's demand:**
- **Go (24%), Java (28%) and C/C++ (24%).** Jerry's profile is Python-first, with Java as a secondary skill.
- **Deep Kubernetes (40%).** The profile lists Docker, AWS Batch and Terraform, not Kubernetes operation.
- **Kafka and streaming (20%), plus observability stacks such as Datadog, Grafana and OpenTelemetry (36%).** Neither appears in the profile.
- **Large-scale distributed systems and on-call (48% and 32%).** Jerry's strengths are 0-to-1 cloud data platforms, GxP validation and cross-functional leadership, not internet-scale services.
- **Security, identity and auth (28%).** No direct experience listed.
- **Algorithm-heavy roles** (Snowflake FoundationDB, Rippling Backend, Oracle and Roblox systems roles) are a hard no for Jerry. Skip them.

**Five best matches:**

1. **[Genentech, Senior/Principal AI Engineer, Agentic Systems](https://www.linkedin.com/jobs/view/4492466329)** (South San Francisco). Strong Python backend and agentic platform role for drug discovery. Fits Jerry's Genentech context, AI engineering and cross-functional work with scientists. Open as Senior or Principal. Salary was not captured.
2. **[Intuit, Senior Staff Agentic AI Engineer](https://www.linkedin.com/jobs/view/4500427608)** (Mountain View, South Bay). Python-first, with agents, RAG, MCP servers and evals. Matches Jerry's Claude Code and agentic AI work. Needs 8+ years. Check how much of the role is hands-on ML versus platform.
3. **[23andMe, Senior Software Engineer](https://www.linkedin.com/jobs/view/4499051911)** (Palo Alto). Python, Terraform on AWS, Docker, CI/CD and genomics data pipelines. The closest match on stack and domain. Pay is $160K–200K. It asks for 4+ years, so it may sit below Jerry's level.
4. **[insitro, Senior/Staff Software Engineer, Imaging](https://www.linkedin.com/jobs/view/4459071314)** (South San Francisco, hybrid 3 days). Python-first ML platform with Kubernetes, Argo and Airflow for terabyte-scale biological data. Pay is $191K–233K. It leans on Ray, Dask and PyTorch, which are gaps.
5. **[Sentry, Senior Software Engineer, Developer Infrastructure](https://www.linkedin.com/jobs/view/4477891345)** (San Francisco, hybrid 3 days). Python, Docker, AWS, CI/CD, Kubernetes and IaC, with an AI coding agent angle. It is outside the South Bay and not biotech, so it is a stack match only.

**Honourable mentions:** [Hippocratic AI Staff SRE](https://www.linkedin.com/jobs/view/4468853034) (Menlo Park) matches on Terraform, AWS, Docker and HIPAA, but it asks for 10+ years of SRE and Go. [Tempus Senior Staff AI](https://www.linkedin.com/jobs/view/4492841549) (Redwood City, $230K–290K) is agentic, but it includes foundation model training, which is closer to ML research. I did not read the [Genentech Senior ML Engineer, Small Molecule](https://www.linkedin.com/jobs/view/4492224092) description, so I cannot say if it fits.

## All postings (96)

Level is taken from the title. LinkedIn "Posted" dates come from the tool. Built In shows relative dates. Titles ending in "…" were cut off by the table output. Salary "—" means not captured or not stated.

| Company | Title | Level | Location | Posted | Salary | Link |
|---|---|---|---|---|---|---|
| Whatnot | Staff Software Engineer, Discovery Platfor… | Staff | San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4474999704) |
| Stripe | Staff Software Engineer, Core Infrastructure | Staff | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4501538798) |
| Asana | Staff Software Engineer, Real-Time Sync In… | Staff | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4478647198) |
| Snap Inc. | Staff Software Engineer, Backend, Level 6 | Staff | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4484209964) |
| Rippling | Staff Software Engineer - Core Experience… | Staff | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4458526715) |
| OKX | Staff/Sr Staff Software Engineer, Payment… | Staff/Senior Staff | San Jose, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492552208) |
| Braze | Staff Software Engineer, Canvas Logic & Ex… | Staff | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4493203018) |
| Replit | Senior Staff Software Engineer, Connectors… | Senior Staff | Foster City, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4491885723) |
| Walmart | Staff, Software Engineer -WFS & Marketplac… | Staff | Sunnyvale, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4457700411) |
| Jobot | Staff Software Engineer | Staff | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499552329) |
| Rivian | Sr. Software Engineer, Middleware, Autonomy | Senior | Palo Alto, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4458693649) |
| Reddit | Senior Software Engineer - Messaging | Senior | San Francisco, CA | 2026-12-13 | $190.8K–267.1K | [LinkedIn](https://www.linkedin.com/jobs/view/4449070683) |
| Clover | Senior Software Engineer | Senior | Sunnyvale, CA | 2026-12-09 | $146K–228K | [LinkedIn](https://www.linkedin.com/jobs/view/4499624402) |
| General Motors | Senior Backend Software Engineer, Commerci… | Senior | Sunnyvale, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4468300671) |
| Rippling | Senior Software Engineer, Backend Full Sta… | Senior | San Francisco, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4460339250) |
| Walmart Global Tech | Senior, Software Engineer (Sunnyvale - On-… | Senior | Sunnyvale, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4409228472) |
| NVIDIA | Senior Software Engineer, DSX OS Control P… | Senior | Santa Clara, CA | 2026-12-13 | $187.5K–364K (L4); $232.5K–442K (L5) | [LinkedIn](https://www.linkedin.com/jobs/view/4493174013) |
| Rippling | Senior Software Engineer, Backend - Emergi… | Senior | San Francisco, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4460326452) |
| Snowflake | Senior Software Engineer - Foundation DB | Senior | Menlo Park, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4493236346) |
| NVIDIA | Senior Software Engineer, Embedded Platfor… | Senior | Santa Clara, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4448261405) |
| Intuitive | Senior Software Engineer - Video Display P… | Senior | Sunnyvale, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4468678839) |
| General Motors | Senior Software Engineer - AV Data Collect… | Senior | Sunnyvale, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4493250789) |
| Walmart | Senior Software Engineer | Senior | Sunnyvale, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4408433433) |
| Databricks | Sr. Software Engineer - Ingestion Core tea… | Senior | San Francisco, CA | 2026-12-12 | $166K–225K | [LinkedIn](https://www.linkedin.com/jobs/view/4466242905) |
| MongoDB | Senior Software Engineer, Identity & Acces… | Senior | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4467933226) |
| Higharc | Sr. Software Engineer, Structural | Senior | San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4456549970) |
| MongoDB | Senior Software Engineer, Identity & Acces… (remote US) | Senior | Palo Alto, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4467923282) |
| Snowflake | Senior Software Engineer - Cortex Tools | Senior | Menlo Park, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499404597) |
| Salesforce | Principal Backend Software Engineer, Agent… | Principal | San Francisco, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499495371) |
| Palo Alto Networks | Principal Engineer Software (DLP) | Principal | Santa Clara, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4363165173) |
| Amazon Web Services (AWS) | Principal Engineer, Amazon \| Multiple Loca… | Principal | Sunnyvale, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4455921774) |
| Palo Alto Networks | Principal Software Engineer (Full Stack- P… | Principal | Santa Clara, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4496817398) |
| Oracle | Senior Principal Software Developer | Senior Principal | Santa Clara, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4429461044) |
| Roblox | Principal Software Engineer, WebRTC | Principal | San Mateo, CA | 2026-12-12 | $295,250–345,040 | [LinkedIn](https://www.linkedin.com/jobs/view/4484804145) |
| Archer | Senior Principal Software Developer - IC5 | Senior Principal | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4498374570) |
| Amazon | Principal Software Engineer, Amazon DSP (D… | Principal | Palo Alto, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4456723075) |
| Oracle | Principal Software Engineer, Core Infrastr… | Principal | Santa Clara, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499123247) |
| NVIDIA | Principal Engineer, CUDA UMD - GPU Kernel… | Principal | Santa Clara, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4395469533) |
| Pinterest | Staff Machine Learning Engineer, Ads Light… | Staff | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492755242) |
| Reddit | Staff Machine Learning Engineer, Ads Forec… | Staff | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4484999376) |
| Reddit | Senior Staff Machine Learning Engineer, Ad… | Senior Staff | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492751070) |
| EvenUp | Staff Machine Learning Engineer | Staff | San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4439800403) |
| Discord | Staff Software Engineer, Machine Learning… | Staff | San Francisco, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4475340395) |
| Rivian | Senior Staff ML Research Engineer, Percept… | Senior Staff | Palo Alto, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4441161274) |
| PayPal | Staff Machine Learning Engineer | Staff | San Jose, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4491525957) |
| DoorDash | Senior/Staff Deep Reinforcement Learning E… | Senior/Staff | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4390081081) |
| Latitude AI | Senior / Staff Software Engineer- Unified… | Senior/Staff | Palo Alto, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4419547585) |
| NVIDIA | Senior Staff AI Engineer – Finance | Senior Staff | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4483814900) |
| ClickHouse | Senior Platform Engineer, Postgres Branchi… | Senior | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499612814) |
| Nextdoor | Senior Software Engineer, Cloud Engineerin… | Senior | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492763017) |
| Brex | Senior Software Engineer, Cloud Infrastruc… | Senior | San Francisco, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4501544754) |
| Scribd, Inc. | Senior Software Engineer, Core Infrastruct… | Senior | San Francisco, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492844536) |
| Sekai | Senior Backend & Cloud Infrastructure Engi… | Senior | San Mateo, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4497415506) |
| Roblox | Senior Software Engineer - Compute Cells R… | Senior | San Mateo, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499074400) |
| Heartflow | Senior Platform Engineer (Compute Migratio… | Senior | San Francisco, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4461928969) |
| Altruist | Senior Software Engineer, Cloud Infrastruc… | Senior | San Francisco, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4467432263) |
| Sentry | Senior Software Engineer, Developer Infras… | Senior | San Francisco, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4477891345) |
| Archer | Principal Core Infrastructure Engineer | Principal | Santa Clara, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4498383386) |
| Harvey | Staff Software Engineer, Production Engine… | Staff | San Francisco, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4485173340) |
| Oracle | Principal Core Infrastructure Engineer | Principal | Santa Clara, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499536308) |
| Rivian | Staff Software Engineer, Compute & Storage | Staff | Palo Alto, CA | 2026-12-12 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4467165623) |
| Hippocratic AI | Staff Site Reliability Engineer | Staff | Menlo Park, CA | 2026-12-13 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4468853034) |
| Oracle | Principal Core Infrastructure Engineer | Principal | Redwood City, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4497926158) |
| Pinterest | Staff Software Engineer, Delivery Infrastr… | Staff | San Francisco, CA | 2026-12-08 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4490977257) |
| CoreWeave | Staff Engineer, Data Infrastructure Servic… | Staff | Sunnyvale, CA | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4474838890) |
| The Trade Desk | Sr AI Software Engineer (also listed in San Jose) | Senior | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4491434324) |
| Deloitte | Senior Agentic AI Engineer — Healthcare AI (also listed in San Jose) | Senior | San Francisco, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4475048873) |
| T:0 | Staff / Senior AI Engineer | Staff/Senior | San Francisco Bay Area | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499612465) |
| Intuit | Senior Staff Agentic AI Engineer | Senior Staff | Mountain View, CA | 2026-12-09 | $220.5K+ (upper bound not captured) | [LinkedIn](https://www.linkedin.com/jobs/view/4500427608) |
| Skyrocket Ventures | Senior Software Engineer - LLM and Agentic… | Senior | San Francisco Bay Area | 2026-12-11 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4496994436) |
| Flow Engineering | Senior Software Engineer | Senior | San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4371732707) |
| Sonatus | Senior Staff AI Engineer - Office of the C… | Senior Staff | Sunnyvale, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4394743349) |
| Google | Senior Software Engineer, AI/ML, Google La… | Senior | Mountain View, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4499343922) |
| insitro | Senior/ Staff Software Engineer, Imaging | Senior/Staff | South San Francisco, CA | 2026-12-12 | $191K–233K | [LinkedIn](https://www.linkedin.com/jobs/view/4459071314) |
| 23andMe | Senior Software Engineer | Senior | Palo Alto, CA | 2026-12-08 | $160K–200K | [LinkedIn](https://www.linkedin.com/jobs/view/4499051911) |
| Genentech | Senior/Principal AI Engineer, Agentic Syst… | Senior/Principal | South San Francisco, CA | 2026-12-10 | — (not captured) | [LinkedIn](https://www.linkedin.com/jobs/view/4492466329) |
| GSK | Senior AI/ML Engineer - World Models | Senior | San Francisco, CA | 2026-12-09 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4498319813) |
| Genentech | Senior ML Engineer, Small Molecule Drug Di… | Senior | South San Francisco, CA | 2026-12-10 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4492224092) |
| Tempus AI | Senior Staff AI Scientist / Engineer – Onc… | Senior Staff | Redwood City, CA | 2026-12-12 | $230K–290K (CA) | [LinkedIn](https://www.linkedin.com/jobs/view/4492841549) |
| GSK | Staff AI/ML Engineer, Human Physiology Mod… | Staff | San Francisco, CA | 2026-12-07 | — | [LinkedIn](https://www.linkedin.com/jobs/view/4496819341) |
| Zscaler | Staff Software Engineer - Infrastructure & Cloud Platform | Staff | Santa Clara, CA (also Bellevue, WA) | 3 days ago | $152K–190K | [Built In](https://builtin.com/job/staff-software-engineer-infrastructure-cloud-platform/13202249) |
| Snap Inc. | Staff Software Engineer, Core Infrastructure | Staff | Sunnyvale, CA (and others) | 3 days ago | $195K–343K | [Built In](https://builtin.com/job/staff-software-engineer-core-infrastructure/13202032) |
| CoreWeave | Staff Software Engineer - Build, Test, Deployment | Staff | Sunnyvale, CA (and others) | 3 days ago | $188K–275K | [Built In](https://builtin.com/job/staff-software-engineer-build-test-deployment/13198936) |
| ServiceNow | Staff Software Engineer, Developer Experience - Moveworks | Staff | Mountain View, CA (and others) | 3 days ago | $167K–291K | [Built In](https://builtin.com/job/staff-software-engineer-developer-experience-moveworks/13182587) |
| ServiceNow | Senior Staff Software Engineer, Agent Eval Platform | Senior Staff | Mountain View, CA | 4 days ago | $161K–274K | [Built In](https://builtin.com/job/senior-staff-software-engineer-agent-eval-platform/13091460) |
| Sonar | Staff Software Engineer - Agentic Code Review (Gitar) | Staff | San Jose / Santa Clara / SF / Oakland / Fremont, CA | 5 days ago | $145K–190K | [Built In](https://builtin.com/job/staff-software-engineer-agentic-code-review-gitar/13069488) |
| ServiceNow | Staff Software Engineer, Agentic AI Harness & Quality - Moveworks | Staff | Mountain View, CA | 6 days ago | — | [Built In](https://builtin.com/job/staff-software-engineer-agentic-ai-harness-quality-moveworks/12979040) |
| ServiceNow | Senior Staff Software Engineer, Developer Experience - Moveworks | Senior Staff | Mountain View, CA (and others) | 6 days ago | $191K–334K | [Built In](https://builtin.com/job/senior-staff-software-engineer-developer-experience-moveworks/12979056) |
| ServiceNow | Senior Staff Software Engineer - Agentic AI | Senior Staff | Santa Clara, CA | 6 days ago | $191K–334K | [Built In](https://builtin.com/job/senior-staff-software-engineer-agentic-ai/12978879) |
| ServiceNow | Senior Staff Software Engineer | Senior Staff | Santa Clara, CA | 6 days ago | $191K–334K | [Built In](https://builtin.com/job/senior-staff-software-engineer/12978906) |
| Braze | Senior Software Engineer I, Product Partnerships | Senior | San Francisco, CA | 4 days ago | $129K–234K | [Built In](https://builtin.com/job/senior-software-engineer-i-product-partnerships/13133690) |
| Crunchyroll | Senior Software Engineer, Manga (Mobile) | Senior | San Francisco, CA | 3 days ago | $203K–235K | [Built In](https://builtin.com/job/senior-software-engineer-manga-mobile/13167495) |
| Atlassian | Senior Software Engineer | Senior | San Francisco, CA | 4 days ago | $207K–235K | [Built In](https://builtin.com/job/senior-software-engineer/13081092) |
| Airwallex | Senior Software Engineer, Spend | Senior | San Francisco, CA | 5 days ago | $158K–226K | [Built In](https://builtin.com/job/senior-software-engineer-spend/13014891) |
| Anthropic | Staff+ Software Engineer, Safeguards Model Releases | Staff+ | New York / San Francisco / Seattle | 2026-12-08 | — | [Greenhouse](https://job-boards.greenhouse.io/anthropic/jobs/5505736008) |
| Anthropic | Staff+ Software Engineer, Multi-Agent Systems | Staff+ | New York / San Francisco / Seattle | 2026-12-08 | — | [Greenhouse](https://job-boards.greenhouse.io/anthropic/jobs/5505465008) |
