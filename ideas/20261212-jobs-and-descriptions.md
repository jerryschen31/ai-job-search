# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-12

## Summary

- **Sources used:** LinkedIn (public guest endpoints), Built In, Greenhouse. Lever and Ashby returned no matching results. Workday, Levels.fyi and WebSearch were not used.
- **Postings listed:** 105 rows (above the 40–80 target because each search page returned a full ten results). 93 from LinkedIn, 10 from Built In and 2 from Greenhouse. Salary on two LinkedIn rows (Snap, Zscaler) comes from the matching Built In listing. Every row was returned by a tool and has a link. Rows are de-duplicated by company and title.
- **Full descriptions read:** 26. 25 came from LinkedIn `detail` and 1 from Built In `detail`. No Greenhouse descriptions were fetched.
- **Level mix of the 26:** 10 Senior, 3 Senior/Staff, 7 Staff, 2 Senior Staff, 3 Principal, 1 Senior/Principal.
- **The sample is not random.** I picked it to cover all levels, with extra weight on biotech, healthcare, AI platform and infrastructure roles. Counts come from my own reading, including "preferred" items. They are approximate. Percentages are of n=26.
- **Remote-US searches were weak.** LinkedIn's "remote, United States" results were mostly office-tagged roles in other cities (Atlanta, Chicago, Seattle). I did not list them. The remote-friendly roles in the table are BioRender, MongoDB IAM and Imply.
- **Headline findings:**
  - **Python and distributed systems** lead (16 of 26, 62% each). Go and observability follow (14, 54%).
  - **Agents** appear in 46% of postings. **Security, identity and access control** appear in 46%.
  - **Agent identity and auth** (Replit, Robinhood, Okta, BioRender, Snowflake) and **agent evaluation platforms** (ServiceNow, Databricks, NVIDIA, Genentech) are the clearest new themes.
  - **Median published base midpoints** (single-level postings only): Senior about $229K (n=9), Staff about $245K (n=8), Principal about $260K (n=4, small sample).
  - **Best matches for Jerry:** two Genentech roles, 23andMe, insitro and BioRender. See "Fit for Jerry".

## Change since last report (2026-12-10)

The 12-10 report used a different, larger sample (33 descriptions, 119 rows). Skill percentages are not directly comparable. I also counted "AI-assisted development" more strictly today.

- **Up:** Python (48% → 62%), Go (45% → 54%), AWS (33% → 38%). The sample today has more infrastructure and platform roles and fewer observability-only roles.
- **Down:** observability (58% → 54%), MCP by name (6 postings → 4), AI-assisted development (45% → 27%, mostly the stricter counting).
- **Roughly stable:** agents (45% → 46%), Kubernetes (39% → 38%), Terraform (27% → 27%).
- **Salary medians:** Senior $202K → $229K, Staff $254K → $245K, Principal $235K → $260K. Today's Principal figure rests on four postings.
- **Seen again:** Genentech, 23andMe, BioRender, Robinhood AI Security, Replit, ServiceNow Agent Eval Platform, MongoDB IAM.
- **New in today's table:** Stripe Core Infrastructure, Asana LunaDb, Snowflake Cortex Tools and FoundationDB, Gusto Cloud Infrastructure, Snorkel Platform, Okta OIG, Salesforce Agentforce Operations, Cloudflare R2, insitro Imaging, Anthropic Staff+ (Greenhouse).

## Top 20 technical skills (n=26)

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Python | 16 | 62% |
| 1 | Distributed systems | 16 | 62% |
| 3 | Go | 14 | 54% |
| 3 | Observability / monitoring / tracing | 14 | 54% |
| 5 | Agents / agentic systems | 12 | 46% |
| 5 | Security / IAM / access control | 12 | 46% |
| 7 | API design (REST, gRPC, GraphQL) | 11 | 42% |
| 8 | Kubernetes | 10 | 38% |
| 8 | AWS (named) | 10 | 38% |
| 10 | Java | 9 | 35% |
| 10 | Event-driven / streaming (Kafka, CDC) | 9 | 35% |
| 12 | Terraform / infrastructure as code | 7 | 27% |
| 12 | LLMs / generative AI | 7 | 27% |
| 12 | AI-assisted development as a daily workflow | 7 | 27% |
| 12 | NoSQL, key-value, cache or vector stores | 7 | 27% |
| 16 | CI/CD | 6 | 23% |
| 16 | SQL / relational databases (Postgres) | 6 | 23% |
| 16 | TypeScript / JavaScript | 6 | 23% |
| 16 | C / C++ | 6 | 23% |
| 16 | Regulated or compliance context (HIPAA, SOC 2, FedRAMP, clinical) | 6 | 23% |

**Next:** LLM / agent evaluation (4), MCP by name (4), Docker / containers (4-5), RAG / vector search (3), workflow orchestrators such as Airflow, Argo, Temporal (3), Rust (1).

## Top 10 experience requirements (n=26)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Stated minimum years of experience | 23 | 88% |
| 2 | Cross-functional partnering | 17 | 65% |
| 3 | Setting architecture or technical direction | 12 | 46% |
| 3 | End-to-end ownership (design → production) | 12 | 46% |
| 3 | Hands-on agent or LLM work | 12 | 46% |
| 6 | Mentoring or raising the team's bar | 11 | 42% |
| 7 | Degree mentioned (usually "or equivalent") | 10 | 38% |
| 8 | In-office or hybrid attendance stated | 9 | 35% |
| 9 | On-call, incident response or operating live production | 6 | 23% |
| 9 | Regulated or compliance context | 6 | 23% |

- **Remote or remote-friendly:** 2 of 26 (BioRender, MongoDB IAM). Ambience says "remote-friendly culture" but requires 3 days a week onsite.
- **In-office patterns:** 3 days a week is most common (Genentech, insitro, Robinhood, Ambience, Asana). Replit asks for Monday, Wednesday and Friday. Verkada is fully onsite.
- **Algorithm-heavy flag:** Snowflake FoundationDB asks for "strong CS fundamentals including data structures, algorithms" with C++ and database internals. Rivian and NVIDIA GPU or CUDA roles are systems-level C++.

## Senior vs Staff vs Principal

| Level | Read | Minimum years (where stated) | What the postings emphasise |
|---|---|---|---|
| Senior | 10 | Median 5 (range 4–8, n=9) | Own a service or feature from design to production; some mentoring; strong in one language; hands-on delivery |
| Staff / Senior Staff | 9 (plus 3 Senior/Staff) | Median 8 (range 7–10, n=8) | Set direction for systems other teams depend on; lead migrations; influence across teams; on-call and incident leadership |
| Principal / Senior Principal | 4 (incl. Senior/Principal) | 5–12 (n=4, too few for a median) | Own technical direction of a whole platform; decision-maker on architecture; lead across team boundaries; set standards |

- **Genentech states the step explicitly.** For the same agentic platform role, Senior leads delivery of major workstreams. Principal "owns the platform's technical direction and outcomes" and typically has BS + 7–12 years.
- **Titles are inconsistent.** Gusto warns its titles describe craft and scope, not rank. ServiceNow and Replit use "Senior Staff". Oracle and Archer use "IC5".
- **Years do not always track title.** Genentech's Principal role asks for 5+ years, while Stripe's Staff role asks for 10+.

## Emerging and rising signals

- **Identity and permissions for AI agents.**
  - [Replit Senior Staff, Connectors Platform](https://www.linkedin.com/jobs/view/4491885723): how users, agents and services get identity and access. Bonus for MCP and Cross-App Access.
  - [Robinhood Staff, AI Security](https://www.linkedin.com/jobs/view/4474098574): platform for security teams to build and run AI agents safely, with identity, authorization and encryption primitives.
  - [Okta Staff](https://www.linkedin.com/jobs/view/4490495704): company pitch is "Secure Every Identity, from AI to Human".
  - [BioRender Staff](https://www.linkedin.com/jobs/view/4483766287): identity, permissions and MCP integrations.
- **MCP and tool governance.** [Snowflake Cortex Tools](https://www.linkedin.com/jobs/view/4499404597) says "We govern MCP, tools, and other agentic actions". Bonus for OAuth, OIDC and Cedar policy experience.
- **Agent evaluation platforms.**
  - [ServiceNow Senior Staff, Agent Eval Platform](https://builtin.com/job/senior-staff-software-engineer-agent-eval-platform/13091460): LLM judges, calibration against human labels, and stateful simulation.
  - [Databricks Ingestion Core](https://www.linkedin.com/jobs/view/4466242905): "Build Agentic SDKs with strong evaluations".
  - [NVIDIA Agentic AI](https://www.linkedin.com/jobs/view/4492567012): benchmarks and regression systems for agent workflows.
  - [Genentech AI for Drug Discovery](https://www.linkedin.com/jobs/view/4492466329): an "agentic evaluation framework" to decide which agents ship.
- **OpenTelemetry as agent tracing.** ServiceNow (span model for agent trajectories), NVIDIA (instrumentation) and Snorkel (SLOs) all name OpenTelemetry.
- **Running untrusted or model-generated code safely.** Genentech lists sandboxing, container isolation and least-privilege service accounts. Replit and Snorkel describe agent infrastructure with scoped access.
- **AI use as a hiring expectation.** Cloudflare ("leverage AI as a core part of your workflow"), Gusto ("AI is a fundamental part of how work gets done"), Snowflake ("AI-native thinkers") and Asana all say so. Rivian goes the other way and bans generative AI help during live interviews.
- **Regulated and public-sector AI.** [Salesforce Missionforce](https://www.linkedin.com/jobs/view/4499495371) builds for IL6 and classified, limited-connectivity deployments. [MongoDB IAM](https://www.linkedin.com/jobs/view/4467923282) requires US citizens for FedRAMP.

## Salary ranges (posted base, USD)

Midpoints use single-level postings only. Mixed-level ranges (for example Senior/Principal) are excluded from medians.

| Level | n | Median midpoint | Range of lows–highs seen |
|---|---|---|---|
| Senior | 9 | about $229K | $126K–$331K |
| Staff | 8 | about $245K | $152K–$343K |
| Principal / Senior Principal | 4 | about $260K | $135K–$374K |

- **Senior (9):** 23andMe, Databricks, Reddit, Snowflake FoundationDB, Snowflake Cortex Tools, Rivian, Cloudflare, MongoDB, Plaid.
- **Staff (8):** Stripe, Asana, Robinhood, Okta, Gusto (SF range), Snap Core Infrastructure, CoreWeave, Zscaler.
- **Principal (4):** Genentech Principal SWE, Genentech Principal AI Engineer, Salesforce, Archer/Oracle IC5.
- **Highest posted:** Replit Senior Staff $300K–$400K. NVIDIA Agentic AI is $187.5K–$364K at Level 4 and $232.5K–$442K at Level 5.
- **Built In ServiceNow ranges (not in the medians):** Senior Staff $191K–$334K, Staff $167K–$291K, Senior $143K–$243K.
- **Wide ranges are common.** Many postings span several levels, so the low end often belongs to a lower level than the title.
- **Not posted** for about half of the table rows.

## Fit for Jerry

**Top skill gaps** against the sampled demand:
1. **Go** (54% of postings). Jerry's primary language is Python.
2. **Kubernetes** (38%). His profile lists Docker, AWS Batch and Terraform, not Kubernetes.
3. **Production observability and on-call at scale** (54% and 23%). Strong on cloud data platforms, less evidence of tracing, SLO and incident-lead work.
4. **Event-driven and streaming systems** (Kafka, CDC; 35%).
5. **Identity, authorization and OAuth/OIDC** (46% security and IAM). Appears in most agent-platform roles.
6. **Java and TypeScript** (35% and 23%), and **Spark or Ray** for big-data roles.
7. **Named LLM evaluation and MCP production experience.** He builds agentic tools with Claude Code, but few of these postings accept that without evidence of evals, tracing or guardrails.

**Algorithm-heavy roles to avoid:** Snowflake FoundationDB (algorithms, C++ database internals), NVIDIA CUDA and GPU-kernel principal roles, and Rivian middleware (C++, real-time OS).

**Top 5 matches:**
1. **[Genentech, Senior/Principal AI Engineer, Agentic Systems](https://www.linkedin.com/jobs/view/4492466329)** (South San Francisco, $168K–$374K by level). Strong Python backend, agents, MCP, Kubernetes and IaC. Bioinformatics is preferred. His Genentech and Roche background and agentic-AI work line up. Relocation is not offered, which is not an issue for him.
2. **[Genentech, Principal Software Engineer, Early Clinical Development](https://www.linkedin.com/jobs/view/4493201712)** (South San Francisco, $185K–$344K). Python, AWS, GenAI and RAG for clinical systems. Regulated healthcare is a plus. It requires 3 days a week onsite and asks for only 5+ years.
3. **[23andMe, Senior Software Engineer](https://www.linkedin.com/jobs/view/4499051911)** (Palo Alto, hybrid, $160K–$200K). Python, Terraform on AWS and Docker are named almost verbatim in the requirements, plus CI/CD and genomics data. This is the most direct skills match. The pay is lower and the level is Senior.
4. **[insitro, Senior/Staff Software Engineer, Imaging](https://www.linkedin.com/jobs/view/4459071314)** (South San Francisco, hybrid 3 days, $191K–$233K). Python-first ML data platform, workflow orchestration (Argo, Airflow) on cloud, biological data at terabyte scale. It leans on PyTorch, Ray and Kubernetes, which are gaps.
5. **[BioRender, Staff Software Engineer](https://www.linkedin.com/jobs/view/4483766287)** (San Francisco, remote-first). MCP and agentic integrations in a life-sciences product, Terraform as a nice-to-have, remote-friendly. It asks for 10+ years, plus identity and access work (OAuth, SSO, SCIM) where he has less depth. No salary posted.

**Also worth a look:** [Snorkel Senior/Staff Platform](https://www.linkedin.com/jobs/view/4454135614) (Python, AWS, Terraform, event-driven platform, HIPAA and SOC 2 as nice-to-have, $220K–$300K). [Gusto Staff Cloud Infrastructure](https://www.linkedin.com/jobs/view/4476532720) (AWS and Terraform, but an SRE or DevOps-style role that asks for 8+ years).

## Postings table

Dates are 2026 (MM-DD) and come from LinkedIn, or from Built In and Greenhouse where noted. Titles cut off by the tool's table output end with "…". Salary is the posted base range where the posting or a tool listing showed one. "–" means none seen. Level is inferred from the title.

| Company | Title | Level | Location | Posted | Salary | Link |
|---|---|---|---|---|---|---|
| Stripe | Staff Software Engineer, Core Infrastructure | Staff | San Francisco, CA | 12-12 | $224K–$336K | [link](https://www.linkedin.com/jobs/view/4501538798) |
| Cash App | Staff Software Engineer, Financial Platform - Issuing | Staff | San Jose, CA | 12-06 | – | [link](https://www.linkedin.com/jobs/view/4463916095) |
| Whatnot | Staff Software Engineer, Discovery Platform | Staff | San Francisco, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4474999704) |
| Asana | Staff Software Engineer, Real-Time Sync Infrastructure | Staff | San Francisco, CA | 12-09 | $248K–$282K | [link](https://www.linkedin.com/jobs/view/4478647198) |
| Rippling | Staff Software Engineer - Core Experience | Staff | San Francisco, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4458526715) |
| Rippling | Staff Software Engineer - Spend Platform | Staff | San Francisco, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4458530319) |
| Snap Inc. | Staff Software Engineer, Backend, Level 6 | Staff | San Francisco, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4484209964) |
| Snap Inc. | Staff Software Engineer, Core Infrastructure | Staff | Sunnyvale, CA | 12-12 | $195K–$343K (Built In listing) | [link](https://www.linkedin.com/jobs/view/4501572065) |
| Jobot | Staff Software Engineer | Staff | San Francisco, CA | 12-06 | – | [link](https://www.linkedin.com/jobs/view/4496199476) |
| Jobot | Principal Software Engineer | Principal | San Francisco, CA | 12-06 | – | [link](https://www.linkedin.com/jobs/view/4496196476) |
| Braze | Staff Software Engineer, Canvas Logic & Execution | Staff | San Francisco, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4493203018) |
| OKX | Staff/Sr Staff Software Engineer, Payment | Staff / Senior Staff | San Jose, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4492552208) |
| Imply | Staff Software Engineer (Remote) | Staff | Burlingame, CA (remote) | 12-08 | – | [link](https://www.linkedin.com/jobs/view/4457080145) |
| Replit | Senior Staff Software Engineer, Connectors Platform | Senior Staff | Foster City, CA | 12-10 | $300K–$400K | [link](https://www.linkedin.com/jobs/view/4491885723) |
| Walmart | Staff Software Engineer - WFS & Marketplac… | Staff | Sunnyvale, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4457700411) |
| Walmart | Staff, Software Engineer | Staff | Sunnyvale, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4497923236) |
| Sigma | Staff Software Engineer - Fullstack | Staff | San Francisco, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4426760032) |
| Robinhood | Staff Software Engineer, AI Security | Staff | Menlo Park, CA | 12-10 | $230K–$270K | [link](https://www.linkedin.com/jobs/view/4474098574) |
| Snorkel AI | Senior / Staff Software Engineer — Platform | Senior / Staff | San Francisco, CA | 12-07 | $220K–$300K | [link](https://www.linkedin.com/jobs/view/4454135614) |
| Ivo | Staff Software Engineer, Fullstack | Staff | San Francisco, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4501388389) |
| Ivo | Staff Software Engineer, Backend | Staff | San Francisco, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4485370314) |
| Coinbase | Staff Software Engineer, Cash & Stablecoin | Staff | San Francisco, CA | 12-08 | – | [link](https://www.linkedin.com/jobs/view/4500046539) |
| Coinbase | Staff Software Engineer (Institutional, FC…) | Staff | San Francisco, CA | 12-06 | – | [link](https://www.linkedin.com/jobs/view/4475034680) |
| Coinbase | Senior Software Engineer (Institutional, F…) | Senior | San Francisco, CA | 12-06 | – | [link](https://www.linkedin.com/jobs/view/4475026501) |
| Okta | Staff Software Engineer | Staff | San Francisco, CA | 12-09 | $202K–$277K | [link](https://www.linkedin.com/jobs/view/4490495704) |
| Zscaler | Staff Software Engineer - Infrastructure & … | Staff | Santa Clara, CA | 12-11 | $152K–$190K (Built In listing) | [link](https://www.linkedin.com/jobs/view/4501534599) |
| Zscaler | Sr. Staff Software Development Engineer | Senior Staff | Santa Clara, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4465906539) |
| Zscaler | Staff Software Development Engineer | Staff | Santa Clara, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4476536329) |
| Gusto | Staff Software Engineer, Cloud Infrastructure | Staff | San Francisco Bay Area | 12-11 | $212K–$268K (SF) | [link](https://www.linkedin.com/jobs/view/4476532720) |
| Rivian | Staff Software Engineer, Compute & Storage… | Staff | Palo Alto, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4467165623) |
| Rivian | Sr. Software Engineer, Middleware, Autonomy | Senior | Palo Alto, CA | 12-12 | $162K–$203K | [link](https://www.linkedin.com/jobs/view/4458693649) |
| Verkada | Senior/Staff Software Engineer, Platform Infrastructure | Senior / Staff | San Mateo, CA | 12-10 | $180K–$280K | [link](https://www.linkedin.com/jobs/view/4458732700) |
| Ambience Healthcare | Staff Software Engineer, Distributed Systems | Staff | San Francisco, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4501530955) |
| Equinix | Senior Staff Engineer, Product Software | Senior Staff | Redwood City, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4499510076) |
| Circle | Staff Software Engineer | Staff | San Francisco Bay Area | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4241276224) |
| Inventure | Staff Software Engineer \| Commodity Tradin… | Staff | San Francisco, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4500169180) |
| Otter | Staff Software Engineer - Menu Platform | Staff | Mountain View, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4410855365) |
| BioRender | Staff Software Engineer | Staff | San Francisco, CA (remote-first) | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4483766287) |
| Tamarind Bio | Staff Software Engineer / Technical Lead | Staff | San Francisco, CA | 12-08 | – | [link](https://www.linkedin.com/jobs/view/4499482092) |
| insitro | Senior/ Staff Software Engineer, Imaging | Senior / Staff | South San Francisco, CA | 12-12 | $191K–$233K | [link](https://www.linkedin.com/jobs/view/4459071314) |
| Genentech | Principal Software Engineer, Early Clinical Development | Principal | South San Francisco, CA | 12-12 | $185K–$344K | [link](https://www.linkedin.com/jobs/view/4493201712) |
| Genentech | Senior/Principal AI Engineer, Agentic Systems, AI for Drug Discovery | Senior / Principal | South San Francisco, CA | 12-10 | $168K–$312K (Sr), $201K–$374K (Principal) | [link](https://www.linkedin.com/jobs/view/4492466329) |
| 23andMe | Senior Software Engineer | Senior | Palo Alto, CA | 12-08 | $160K–$200K | [link](https://www.linkedin.com/jobs/view/4499051911) |
| QIAGEN | Bioinformatics Engineer, QDI | Unspecified | Redwood City, CA | 12-06 | – | [link](https://www.linkedin.com/jobs/view/4491200517) |
| Salesforce | Principal Backend Software Engineer, Agentforce Operations | Principal | San Francisco, CA | 12-08 | $197K–$314K ($238K–$345K select SF metro) | [link](https://www.linkedin.com/jobs/view/4499495371) |
| Salesforce | Senior Software Engineer - Management Plan… | Senior | San Francisco, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4500691448) |
| Palo Alto Networks | Principal Engineer Software (DLP) | Principal | Santa Clara, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4363165173) |
| Palo Alto Networks | Principal Software Engineer (Full Stack…) | Principal | Santa Clara, CA | 12-07 | – | [link](https://www.linkedin.com/jobs/view/4496817398) |
| Amazon Web Services | Principal Engineer, Amazon \| Multiple Loca… | Principal | Sunnyvale, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4455921774) |
| Amazon | Principal Software Engineer, Amazon DSP (D…) | Principal | Palo Alto, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4456723075) |
| Archer (for Oracle) | Senior Principal Software Developer - IC5 | Senior Principal | Santa Clara, CA | 12-10 | $135K–$306K | [link](https://www.linkedin.com/jobs/view/4498374570) |
| Archer (for Oracle) | Principal Core Infrastructure Engineer | Principal | Santa Clara, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4498383386) |
| Oracle | Senior Principal Software Developer | Senior Principal | Santa Clara, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4429461044) |
| Roblox | Principal Software Engineer, WebRTC | Principal | San Mateo, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4484804145) |
| NVIDIA | Principal Engineer, CUDA UMD - GPU Kernel… | Principal | Santa Clara, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4395469533) |
| NVIDIA | Principal Block and File Storage Software… | Principal | Santa Clara, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4458321009) |
| NVIDIA | Senior Software Engineer, Agentic AI | Senior | Santa Clara, CA | 12-11 | $187.5K–$364K (L4), $232.5K–$442K (L5) | [link](https://www.linkedin.com/jobs/view/4492567012) |
| NVIDIA | Senior Software Engineer, Embedded Platfor… | Senior | Santa Clara, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4448261405) |
| NVIDIA | Senior Machine Learning Engineer, Percepti… | Senior | Santa Clara, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4475138356) |
| NVIDIA | Deep Learning Senior Engineer, End-To-End… | Senior | Santa Clara, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4475124989) |
| Snowflake | Senior Software Engineer - Foundation DB | Senior | Menlo Park, CA | 12-12 | $200K–$288K | [link](https://www.linkedin.com/jobs/view/4493236346) |
| Snowflake | Senior Software Engineer - Cortex Tools | Senior | Menlo Park, CA | 12-07 | $230K–$331K | [link](https://www.linkedin.com/jobs/view/4499404597) |
| Databricks | Sr. Software Engineer - Ingestion Core team | Senior | San Francisco, CA | 12-12 | $166K–$225K | [link](https://www.linkedin.com/jobs/view/4466242905) |
| Databricks | Senior Software Engineer - Distributed Dat… | Senior | San Francisco, CA | 12-08 | – | [link](https://www.linkedin.com/jobs/view/4297726982) |
| MongoDB | Senior Software Engineer, Identity & Acces… | Senior | San Francisco, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4467933226) |
| MongoDB | Senior Software Engineer, Identity & Access Management (FedRamp) | Senior | Palo Alto, CA (remote US) | 12-10 | $126K–$248K | [link](https://www.linkedin.com/jobs/view/4467923282) |
| Cloudflare | Senior Software Engineer, R2 Metadata | Senior | San Francisco, CA | 12-07 | $194K–$266K (Bay Area) | [link](https://www.linkedin.com/jobs/view/4481037817) |
| Reddit | Senior Software Engineer, Infrastructure Engineering | Senior | San Francisco, CA | 12-11 | $190K–$267K | [link](https://www.linkedin.com/jobs/view/4484905377) |
| Plaid | Senior Machine Learning Engineer - Fraud | Senior | San Francisco Bay Area | 12-06 | $229K–$315K | [link](https://www.linkedin.com/jobs/view/4466489132) |
| General Motors | Senior Backend Software Engineer, Commerci… | Senior | Sunnyvale, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4468300671) |
| General Motors | Senior Software Engineer - AV Data Collect… | Senior | Sunnyvale, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4493250789) |
| Clover | Senior Software Engineer | Senior | Sunnyvale, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4499624402) |
| Walmart Global Tech | Senior, Software Engineer (Sunnyvale…) | Senior | Sunnyvale, CA | 12-07 | – | [link](https://www.linkedin.com/jobs/view/4409228472) |
| Walmart | Senior Software Engineer | Senior | Sunnyvale, CA | 12-07 | – | [link](https://www.linkedin.com/jobs/view/4408433433) |
| Walmart | (USA) Senior, Machine Learning Engineer | Senior | Sunnyvale, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4481822277) |
| Rippling | Senior Software Engineer, Backend - Platfo… | Senior | San Francisco, CA | 12-08 | – | [link](https://www.linkedin.com/jobs/view/4466492101) |
| Rippling | Senior Software Engineer, Backend - IT Pro… | Senior | San Francisco, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4492235099) |
| Virta Health | Senior Software Engineer II | Senior | San Francisco, CA | 12-06 | – | [link](https://www.linkedin.com/jobs/view/4447277444) |
| Scout Motors | Sr. Software Engineer (Android)-Digital Pr… | Senior | San Ramon, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4491961770) |
| Higharc | Sr. Software Engineer, Structural | Senior | San Francisco, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4456549970) |
| Expedia Group | Senior Software Development Engineer - ML… | Senior | San Jose, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4480439446) |
| Lucid Motors | Senior Embedded Software Engineer, Platfor… | Senior | Newark, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4500135246) |
| Scribe | Senior Backend Engineer | Senior | San Francisco, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4476102997) |
| Roku | Senior Software Engineer | Senior | San Jose, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4402981141) |
| Illumio | Sr. Software Engineer - Container Security | Senior | Sunnyvale, CA | 12-11 | – | [link](https://www.linkedin.com/jobs/view/4484910376) |
| Scribd, Inc. | Senior Software Engineer, Core Infrastruct… | Senior | San Francisco, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4492844536) |
| E-Space | Senior Backend Software Engineer — IoT Pla… | Senior | Santa Clara, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4454172241) |
| MrBeast | Senior Machine Learning Engineer | Senior | San Mateo, CA | 12-08 | – | [link](https://www.linkedin.com/jobs/view/4500031426) |
| Topsort | Senior AI Engineer | Senior | San Francisco, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4501700063) |
| FloQast | Senior Machine Learning Engineer | Senior | San Jose, CA | 12-10 | – | [link](https://www.linkedin.com/jobs/view/4492232676) |
| Amazon | Sr. Machine Learning Engineer, AGI | Senior | Sunnyvale, CA | 12-09 | – | [link](https://www.linkedin.com/jobs/view/4492499539) |
| ServiceNow | Senior Staff Machine Learning Engineer - M… | Senior Staff | Santa Clara, CA | 12-08 | – | [link](https://www.linkedin.com/jobs/view/4497407784) |
| ServiceNow | Senior Machine Learning Engineer - Machine… | Senior | Mountain View, CA | 12-12 | – | [link](https://www.linkedin.com/jobs/view/4501731801) |
| ServiceNow | Senior Staff Software Engineer, Agent Eval Platform | Senior Staff | Mountain View, CA | ~12-09 (Built In: 3 days ago) | $161K–$274K | [link](https://builtin.com/job/senior-staff-software-engineer-agent-eval-platform/13091460) |
| ServiceNow | Staff Software Engineer, Developer Experience - Moveworks | Staff | Mountain View, CA | ~12-10 (2 days ago) | $167K–$291K | [link](https://builtin.com/job/staff-software-engineer-developer-experience-moveworks/13182587) |
| ServiceNow | Staff Software Engineer, Agentic AI Harness & Quality - Moveworks | Staff | Mountain View, CA | ~12-07 (5 days ago) | – | [link](https://builtin.com/job/staff-software-engineer-agentic-ai-harness-quality-moveworks/12979040) |
| ServiceNow | Senior Staff Software Engineer, Developer Experience - Moveworks | Senior Staff | Mountain View, CA (also San Diego, Kirkland) | ~12-07 (5 days ago) | $191K–$334K | [link](https://builtin.com/job/senior-staff-software-engineer-developer-experience-moveworks/12979056) |
| ServiceNow | Senior Staff Software Engineer - Agentic AI | Senior Staff | Santa Clara, CA | ~12-07 (5 days ago) | $191K–$334K | [link](https://builtin.com/job/senior-staff-software-engineer-agentic-ai/12978879) |
| ServiceNow | Senior Staff Software Engineer (Santa Clara, listing 1) | Senior Staff | Santa Clara, CA | ~12-07 (5 days ago) | $191K–$334K | [link](https://builtin.com/job/senior-staff-software-engineer/12978906) |
| ServiceNow | Senior Staff Software Engineer (Santa Clara, listing 2) | Senior Staff | Santa Clara, CA | ~12-07 (5 days ago) | $191K–$334K | [link](https://builtin.com/job/senior-staff-software-engineer/12978920) |
| ServiceNow | Staff Software Engineer - Agentic AI - Federal | Staff | Santa Clara, CA | ~12-07 (5 days ago) | $176K–$308K | [link](https://builtin.com/job/staff-software-engineer-agentic-ai-federal/12978860) |
| CoreWeave | Staff Software Engineer - Build, Test, Deployment | Staff | Sunnyvale, CA (also Bellevue, NYC, NJ) | ~12-10 (2 days ago) | $188K–$275K | [link](https://builtin.com/job/staff-software-engineer-build-test-deployment/13198936) |
| Sonar | Staff Software Engineer - Agentic Code Review (Gitar) | Staff | San Jose, Santa Clara, Fremont, Oakland, SF | ~12-08 (4 days ago) | $145K–$190K | [link](https://builtin.com/job/staff-software-engineer-agentic-code-review-gitar/13069488) |
| Anthropic | Staff+ Software Engineer, Safeguards Model Releases | Staff+ | San Francisco, CA (also NYC, Seattle) | 12-08 | – | [link](https://job-boards.greenhouse.io/anthropic/jobs/5505736008) |
| Anthropic | Staff+ Software Engineer, Multi-Agent Systems | Staff+ | San Francisco, CA (also NYC, Seattle) | 12-08 | – | [link](https://job-boards.greenhouse.io/anthropic/jobs/5505465008) |
