# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-11-21

## Summary

- **Sources used:**
  - Greenhouse CLI: 2 keyword searches ("software engineer" with location "CA" and "Remote", last 7 days) across 24 curated boards, plus 1 "senior engineer" table search. `10xgenomics` returned not-found.
  - Ashby CLI: 1 search ("engineer", San Francisco, last 7 days) across 12 boards. `fireworksai` returned not-found.
  - LinkedIn guest-search CLI: 9 searches (10 results per page, last 7 days): senior SWE (San Jose), senior SWE (Bay Area, page 2), staff SWE (Bay Area, pages 1-2), principal SWE, senior platform, biotech/genomics, AI/LLM agents, and staff SWE (Remote).
  - Not used this run, to keep request volume low: Lever, Builtin, Workday, Levels.fyi, WebSearch.
- **Postings listed: 101 distinct rows** (12 Greenhouse, 11 Ashby, 78 LinkedIn). Every link is a URL returned by a tool. I excluded sales, solutions, QA, mechanical, management/director roles, non-US roles, and postings outside the Bay Area. The LinkedIn "Remote" query returned only out-of-Bay or non-US offices (Atlanta, Chicago, Seattle, Boston, Singapore, etc.), so none were kept; genuinely remote-flagged rows come from Coinbase (Remote-USA), Anthropic (remote-friendly), ClickHouse and Imply.
- **Descriptions read in full: 26** (all via LinkedIn `detail`; 26 separate fetches). Counts below are of these 26 postings, so each posting is 3.8 percentage points.
- **Sample bias (important):** I deliberately pulled biotech and AI/agent queries this time, so the 26 include 7 biotech/pharma postings and about 9 AI/agent-centred postings. Python, LLM and biotech counts are therefore inflated compared with a neutral sample of Bay Area SWE roles. Coverage is a sample, not a census (LinkedIn returns 10 per page), and SF companies are over-represented relative to the South Bay.
- **Headline findings:**
  - Python is the most common language in this sample (18 of 26), ahead of TypeScript/JS (10) and Go (9). Public cloud (12), observability (11), distributed systems (10), and LLM/agent work (10) lead the non-language skills.
  - Agentic AI is now a platform-engineering job: MCP servers, sandboxed agent execution, agent guardrails, and agent evaluation appear in postings from Genentech, Skydio, Trade Desk, NVIDIA and Deloitte.
  - 24 of 26 postings state a years-of-experience floor; Staff floors are 8-10+ years, and Genentech's "Principal" SWE role asks for only 5+, so levels are not comparable across companies.
  - Pay posted in this sample: Senior median of range midpoints about $212K, Staff about $255K, Principal about $265K.
  - Two Genentech postings (Senior/Principal AI Engineer for agentic drug-discovery systems; Principal SWE for early clinical development) match Jerry's profile closely.

| Level | Postings with pay | Median of range midpoints |
|---|---|---|
| Senior | 12 | ~$212K |
| Staff | 6 | ~$255K |
| Principal | 3 | ~$265K |

## Change since last report (2026-11-20)

- Yesterday: 94 postings, 27 descriptions. Today: 101 postings, 26 descriptions.
- Overlap by role: about 65 of today's 101 rows were already in yesterday's table (counted by eye against the previous table, not a scripted diff), so about 36 are new. About 29 of yesterday's rows did not re-surface today (different query mix or aged out; not verified).
- New today: Genentech x2 (Senior/Principal AI Engineer, Agentic Systems; Principal SWE Early Clinical Development), insitro Imaging, Curve Biosciences LIMS, Prolific Machines Data Infrastructure, Personalis (LIMS), GSK, Siemens Healthineers; Skydio "AI Infrastructure Development Platform"; Trade Desk "Sr AI Software Engineer" (SF and San Jose); Deloitte "Senior Agentic AI Engineer, Healthcare AI" (SF and San Jose); Docusign "Senior SWE - AI"; Sonatus "Senior Staff AI Engineer"; Rivian Middleware (Senior and Staff); Reddit Messaging; Roblox Compute Cell Platform; Databricks Ingestion Core; Robinhood Event Contracts; Stripe Link; Ivo.
- Skill shares moved, but today's sample was built differently (biotech and AI queries added), so these are **not like-for-like**:

| Skill | 11-20 (n=27) | 11-21 (n=26) |
|---|---|---|
| Python | 44% | 69% |
| Distributed systems | 63% | 38% |
| Kubernetes | 44% | 35% |
| Go | 33% | 35% |
| AWS specifically | 33% | 31% |
| Security/IAM/auth | 37% | 27% |
| LLM/agent as core of role | 22% | 38% |

- Same stories as yesterday: agent identity and security (Stripe IAM now says "IAM primitives to securely power AI-driven agentic experiences"; OpenAI Agent Identity), AI-fluency as a hiring expectation (Snap, Nextdoor, Databricks), and Staff bands of roughly $230K-$340K. New today: agentic platforms inside regulated healthcare/pharma (Genentech, Deloitte, GSK) and internal "AI enablement" roles (Trade Desk, Skydio).

## Top 20 technical skills (n=26 sampled descriptions)

Counts include "required" and "preferred" mentions unless noted. Lower bounds are not an issue this time because I read the full text, but one posting can match several rows.

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Python | 18 | 69% |
| 2 | Public cloud, any (AWS/GCP/Azure/"cloud infrastructure") | 12 | 46% |
| 3 | Observability / monitoring / tracing | 11 | 42% |
| 4 | Distributed systems (explicit) | 10 | 38% |
| 5 | LLM / agents / RAG as core of the role | 10 | 38% |
| 6 | TypeScript / JavaScript / React / Vue | 10 | 38% |
| 7 | Go | 9 | 35% |
| 8 | Kubernetes | 9 | 35% |
| 9 | CI/CD | 9 | 35% |
| 10 | AWS specifically | 8 | 31% |
| 11 | RAG (explicit) | 8 | 31% |
| 12 | LLM / agent evaluation (evals, benchmarks, trajectory analysis) | 8 | 31% |
| 13 | C / C++ / Rust (named among languages) | 8 | 31% |
| 14 | SQL / relational DB (Postgres, MySQL) | 7 | 27% |
| 15 | Security / identity / auth / guardrails | 7 | 27% |
| 16 | Biotech / pharma / lab domain | 7 | 27% |
| 17 | Java / Kotlin / Scala | 6 | 23% |
| 18 | Data pipelines / orchestration (Spark, Airflow, Argo, Ray) | 6 | 23% |
| 19 | Docker / containers | 6 | 23% |
| 20 | Regulated-industry compliance (GxP, HIPAA, CLIA) | 5 | 19% |

Notes:
- Just below the cut: vector databases 5 (19%); Kafka/streaming 4; Terraform/IaC 4 (explicit "Terraform" named in only 2: Docusign, Nextdoor); MCP 4 (Genentech, Skydio, Deloitte, Trade Desk); LangChain/LangGraph/CrewAI-style frameworks 4 (Genentech Principal SWE, Docusign, Deloitte, Snorkel).
- "C/C++/Rust" is mostly "pick one of several languages" (Databricks, Reddit, Skydio list C++ among options); it is a hard requirement in only Rivian, ClickHouse Postgres and (Rust/Python/Go/Node) NVIDIA.
- Python's 69% is inflated by the biotech and AI queries. In yesterday's more neutral sample it was 44%.

## Top 10 experience requirements (n=26)

1. **Explicit years-of-experience floor:** 24 of 26 (92%). Exceptions: Deloitte ("depth, not years") and Sonatus.
2. **Cross-functional partnership** (scientists, product, clinical, business): about 15 (58%).
3. **CS/engineering degree (or equivalent):** 16 (62%).
4. **Mentoring other engineers:** 11 (42%).
5. **Technical direction / architecture / roadmap ownership:** about 11 (42%).
6. **End-to-end ownership, design through production:** 9 (35%).
7. **Operating production systems with reliability accountability:** 7 (27%); explicit on-call or incident response only in Snap and Whatnot.
8. **AI-tool fluency expected of the engineer:** 5 (19%): Snap ("audit generated output"), Nextdoor ("AI-first environment... Claude, Gemini, ChatGPT, Glean"), Databricks ("defining effective evals"), Skydio, Trade Desk.
9. **In-office expectation stated:** about 15 postings. Genentech 3 days/week at South San Francisco, insitro 3, Curve 3, Personalis 3 (Mon/Tue/Thu), Robinhood 3, Snap 4+, GM 3, Roblox Tue-Thu, Docusign 2, Stripe 50%, Prolific mostly on-site. None of the 26 is fully remote.
10. **Ambiguity tolerance / set direction in new problem spaces:** 6 (Stripe, Deloitte, Sonatus, Whatnot, Prolific, Genentech).

Also seen: algorithms/CS-fundamentals asks in GM Commercial ("data structures, algorithms") and Docusign (NLP algorithms, SFT/RLHF); a "no H-1B sponsorship" restriction in Roblox and GM.

## Senior vs Staff vs Principal

- **Senior** (4-8 years; most 5-7): hands-on delivery within a stack.
  - Curve 4+, Personalis 5, Skydio 5, Databricks 5, Reddit 5, GM 5, insitro 6+, Docusign 6-8 (MS 6/BS 8), Trade Desk 6-8, Roblox 7, Nextdoor 7, Prolific (MS+5/BS+7), NVIDIA 8+ (outlier), Genentech Senior (BS+4-7, MS+3-5, PhD+0-2).
- **Staff** (8-10+ years): set direction, own a roadmap, mentor.
  - Whatnot 8+, Robinhood AI Security 8+ (with 6+ in distributed systems), Rivian 8+, Snap 9+ (MS 8+, PhD 5+) plus 1+ year of technical leadership, Stripe 10+, Robinhood Event Contracts 10+ (explicitly "IC6 / Staff scope").
- **Principal / Senior Staff:**
  - Genentech Principal AI Engineer: BS+7-12, MS+5-10, PhD+2-7; owns platform direction across teams.
  - Genentech Principal SWE (Early Clinical Development): only 5+ years.
  - ClickHouse Principal (Postgres internals): 10+ years of C/C++/Rust systems.
  - Sonatus Senior Staff AI: MS/PhD, leads AI initiatives from loose customer problems.
  - Genentech's PhD-credit ladder (PhD counts as several years) is unusually favorable to a candidate with a Ph.D. plus a postdoc.
- Levels are not comparable across companies (Genentech Principal SWE asks 5+, Snap Staff asks 9+).

## Emerging / rising signals

- **Agentic AI platforms in regulated science:**
  - Genentech "Senior/Principal AI Engineer, Agentic Systems, AI for Drug Discovery": backend for an "agentic molecule design platform", an internal "agentic evaluation framework", sandboxing, scoped permissions, MCP, human-in-the-loop, retries/checkpointing.
  - Deloitte "Senior Agentic AI Engineer, Healthcare AI": LangGraph/LangChain, trajectory-level agent evals, MCP-style interfaces, HIPAA; posting says it hires on "demonstrated depth, not years".
  - GSK "Senior AI/ML Engineer, Human Physiology Modeling": LLM/agentic tooling listed as useful.
- **Internal AI enablement / agent platforms:**
  - Skydio "AI Infrastructure Development Platform": "agentic coding platform: agent integrations, MCP servers, and sandboxed execution", guardrails (permissions, secrets, auditability), and driving adoption across hundreds of engineers.
  - Trade Desk "Sr AI Software Engineer": custom MCP servers, enterprise Anthropic Claude rollouts, training/office hours/playbooks, prompt-injection defenses, and least-privilege scoping.
  - Docusign "Senior SWE - AI": LangGraph/CrewAI multi-agent frameworks, RAG, eval pipelines, "Cursor/Copilot" experience.
- **Agent frameworks and libraries as the product:** NVIDIA "Senior SWE, Agentic AI" (open-source libraries for agent harnesses; evaluation/benchmarking is a "stand out" item); Databricks Ingestion Core ("Agentic SDKs with strong evaluations"; "comfortable using AI tools and defining effective evals").
- **Agent identity and security:** Stripe Staff IAM ("IAM primitives to securely power AI-driven agentic experiences"), Robinhood Staff AI Security (platform for teams to build and operate security agents safely), OpenAI Agent Identity.
- **AI-first working norms:** Nextdoor's posting says every team member is expected to actively use AI tools "like Claude, Gemini, ChatGPT, and Glean"; Snap asks for the judgment to audit AI-generated output.
- **MCP / LLM evals:** MCP named in 4 of 26 (Genentech, Skydio, Deloitte, Trade Desk); evaluation work named in 8 of 26.

## Salary (posted base ranges seen in today's tool output; ranges may span levels)

| Level | Postings (pay seen) | Range of posted lows-highs | Median of range midpoints |
|---|---|---|---|
| Senior (n=12) | Curve, Prolific, Skydio, Databricks Ingestion, Docusign, Roblox Compute Cell, Personalis, Nextdoor, Reddit Messaging, GM Commercial, Trade Desk, GSK | $124.9K-$295.3K | ~$212K |
| Staff (n=6) | Snap (Zone A), Whatnot, Robinhood AI Security, Robinhood Event Contracts, Stripe IAM, Rivian | $206K-$343K | ~$255K |
| Principal (n=3) | ClickHouse Postgres, Genentech Principal SWE, Genentech Principal AI Eng | $185.2K-$373.8K | ~$265K |

- Multi-level or unlevelled ranges, not in the medians: Genentech Senior AI Engineer $168.1K-$312.3K; NVIDIA L4 $187.5K-$364K and L5 $232.5K-$442K; insitro Senior/Staff $191K-$233K; Sonatus Senior Staff $227K-$313K; Snorkel Senior/Staff Applied AI $200K-$360K OTE; Deloitte $110.7K-$372.9K (all-level, not location-adjusted).
- Ashby (company-published): OpenAI unlevelled software roles $347K-$405K; Suno Senior/Staff $229K-$363.5K; Benchling $136.4K-$166.8K (Big Data Infrastructure, CDC), $154K-$208K (Data Engineer), $173.4K-$234.6K (Full Stack).
- Biotech SWE pay is lower than Big Tech at the same title: Curve $150K-$170K, Personalis $150K-$175K, Prolific $160K-$210K, insitro $191K-$233K (Senior/Staff). The exception is Genentech, whose top-of-range is $343.9K-$373.8K at Principal.
- Midpoints and medians are my arithmetic on posted ranges, with small samples. Roblox, Reddit, Snap and Robinhood pay zones are the California/Zone-1 figures.

## Fit for Jerry

**Top skill gaps relative to what postings ask**

1. Go (35%) and C++/Rust (31%): the profile is Python/R-centered.
2. Kubernetes (35%; Helm/Argo/GitOps): the profile shows Docker and Terraform but no Kubernetes.
3. Internet-scale distributed systems (38%) and on-call ownership at that scale; Staff floors of 8-10+ years often assume a pure-software-engineering career, whereas Jerry's track is bioinformatics/software-infrastructure for biotech (the Genentech PhD-credit ladder is friendlier to that background).
4. TypeScript/JavaScript front end (38%; React/Vue).
5. Observability stack (Prometheus/Grafana/OpenTelemetry; 42% mention observability).
6. Security/identity engineering (OAuth/OIDC/IAM, 27%) and MCP server building (4 postings; not listed in the profile).

Strengths that match demand: Python (69%), AWS (31%), Docker, Terraform (explicit in only a couple of postings but IaC in 15%), LLM/agent work (38%), regulated GxP/HIPAA/CLIA domains (19%), and AI-adoption/training experience (Skydio, Trade Desk).

**Algorithm/data-structure-heavy flags (avoid):** Snowflake "Senior SWE - Foundation DB" (title only; read yesterday, C++ systems with algorithms asks); ClickHouse Principal Postgres (database internals in C/C++/Rust); NVIDIA Principal CUDA UMD GPU Kernel Scheduling (title only); Roblox Principal WebRTC (title only); GM Senior Backend Commercial ("strong CS fundamentals, including data structures, algorithms"); Docusign Senior SWE - AI (NLP algorithms, SFT/RLHF, model weights); Rivian Middleware (C++ safety-critical).

**Five best matches** (Python/AWS/Terraform/regulated/agentic; South Bay or remote preferred)

1. **Genentech, Senior/Principal AI Engineer, Agentic Systems, AI for Drug Discovery**, South San Francisco, posted 2026-11-19, $168.1K-$312.3K (Senior) / $201.3K-$373.8K (Principal). Python backend for an agentic molecule-design platform; asks for asynchronous workflows, evaluation, MCP, sandboxing, containers/Kubernetes/IaC; computational biology and bioinformatics experience are listed as preferred. Closest to Jerry's Claude Code, agentic-AI and Genentech context (he is already at Genentech/Roche, so this is an internal-transfer angle). Gaps: distributed-systems depth, Kubernetes/Helm, horizontal scaling and sticky-session failure modes. Principal asks BS+7-12 / MS+5-10 / PhD+2-7 years. Relocation is not offered; on-site is South San Francisco.
2. **Genentech, Principal Software Engineer, Early Clinical Development**, South San Francisco, posted 2026-11-20, $185.2K-$343.9K. 5+ years, Python/JS/TS, LLM/RAG/agents, AWS/Snowflake/PostgreSQL, clinical data, regulated pharma preferred; 3 days/week on-site. Gaps: TypeScript/full-stack and EDC/Veeva-type systems.
3. **Skydio, Senior Software Engineer, AI Infrastructure Development Platform**, San Mateo, posted 2026-11-20, $190K-$250K. Builds the agentic coding platform (MCP servers, sandboxed execution, guardrails) and drives AI-tool adoption for hundreds of engineers, matching Jerry's department AI Champion work. 5+ years; Python/Go/TypeScript/C++, CI/CD, AWS/GCP. Gaps: security-sensitive monorepo experience; drone/robotics domain is unrelated to biotech.
4. **insitro, Senior/Staff Software Engineer, Imaging**, South San Francisco, posted 2026-11-20, $191K-$233K. Python data/ML platform for imaging screens at terabyte-per-day scale; mentions agentic analysis; scientist-facing. 6+ years. Gaps: PyTorch/Ray/Dask and workflow engines (Argo/Airflow/redun); hybrid 3 days/week; commuter bus is provided.
5. **Prolific Machines, Senior Software Engineer, Data Infrastructure**, Emeryville, posted 2026-11-19, $160K-$210K. First dedicated data-infrastructure hire; Python and SQL, infrastructure as code, cloud ownership, explicit GxP/ALCOA+ data-integrity practices, LIMS/ELN. MS+5 or BS+7 years. Gaps: time-series/historian stack and instrument interfacing; East Bay location is outside the preferred South Bay; mostly on-site.

Honorable mentions: Trade Desk "Sr AI Software Engineer" (SF/San Jose; custom MCP servers and Claude enablement, $124.9K-$228.9K; ad-tech domain); NVIDIA "Senior SWE, Agentic AI" (Santa Clara; 8+ years in Rust/Python/Go/Node); Personalis "Sr. SWE, Clinical Software" (Fremont; Python/Java, AWS, regulated LIMS, $150K-$175K, below Jerry's level); Curve Biosciences LIMS (San Mateo, $150K-$170K, below level); Deloitte "Senior Agentic AI Engineer, Healthcare AI" (SF/San Jose; $110.7K-$372.9K).

## All postings

Dates are as returned by each tool. Salary "—" means none was seen in today's tool output (many postings carry pay in text I did not read). "Unlevelled" means no level in the title. Rows appear grouped by source.

| Company | Title | Level | Location | Posted | Salary | Link |
|---|---|---|---|---|---|---|
| Anthropic | Staff+ Software Engineer, Capacity Engineering | Staff+ | San Francisco, CA | 2026-11-20 | — | https://job-boards.greenhouse.io/anthropic/jobs/5490979008 |
| Waymo | Staff Software Engineer, Field Response | Staff | Mountain View, CA | 2026-11-18 | — | https://careers.withwaymo.com/jobs?gh_jid=8396989 |
| Databricks | Staff Software Engineer - Threat and Abuse Defense | Staff | Mountain View, CA | 2026-11-18 | — | https://databricks.com/company/careers/open-positions/job?gh_jid=8950673002 |
| Waymo | Senior Software Engineer, Simulator Platform | Senior | Mountain View / San Francisco, CA | 2026-11-17 | — | https://careers.withwaymo.com/jobs?gh_jid=8394788 |
| Latitude AI | Senior Embedded Software Engineer (C++) - Hardware Safety | Senior | Palo Alto, CA (+Remote) | 2026-11-17 | — | https://job-boards.greenhouse.io/latitude/jobs/8395533 |
| Robinhood | Software Engineer, Backend - Government Products | Unlevelled | Menlo Park, CA | 2026-11-16 | — | https://boards.greenhouse.io/robinhood/jobs/8385931?t=gh_src=&gh_jid=8385931 |
| Latitude AI | Senior Software Engineer (C++) - Sensor Pipelines | Senior | Palo Alto, CA | 2026-11-16 | — | https://job-boards.greenhouse.io/latitude/jobs/8393140 |
| Coinbase | Senior Software Engineer, Financial Integrity | Senior | Remote - USA | 2026-11-17 | — | https://www.coinbase.com/careers/positions/8395582?gh_jid=8395582 |
| Anthropic | Software Engineer, Datacenter Server Lifecycle | Unlevelled | Remote-friendly, US | 2026-11-16 | — | https://job-boards.greenhouse.io/anthropic/jobs/5484171008 |
| Coinbase | Staff Software Engineer, Infrastructure (Datastores) | Staff | Remote - USA | 2026-11-16 | — | https://www.coinbase.com/careers/positions/8286487?gh_jid=8286487 |
| Coinbase | Senior Software Engineer, Core Reliability | Senior | Remote - USA | 2026-11-16 | — | https://www.coinbase.com/careers/positions/8237493?gh_jid=8237493 |
| Coinbase | Senior Software Engineer, TRUST Network | Senior | Remote - USA | 2026-11-16 | — | https://www.coinbase.com/careers/positions/8368463?gh_jid=8368463 |
| Benchling | Software Engineer, Full Stack (Core Admin) | Unlevelled | San Francisco, CA | 2026-11-20 | $173.4K-$234.6K | https://jobs.ashbyhq.com/benchling/0ad40d59-6e70-4081-8123-4864fc1b12d8 |
| Suno | Senior/Staff Software Engineer, Bots + Fraud | Senior/Staff | San Francisco, CA | 2026-11-20 | $229K-$363.5K | https://jobs.ashbyhq.com/suno/84af340c-efff-42b6-9861-4baee60b7405 |
| OpenAI | Software Engineer, Agent Identity | Unlevelled | San Francisco / Mountain View, CA | 2026-11-18 | $350K-$405K | https://jobs.ashbyhq.com/openai/a9a5a979-06a5-49af-95f3-7c537e3105c0 |
| Benchling | Data Engineer | Unlevelled | San Francisco, CA | 2026-11-18 | $154K-$208K | https://jobs.ashbyhq.com/benchling/c97e5668-29ee-4810-b7cc-35331ac123f5 |
| SF Compute | Senior Product Engineer | Senior | San Francisco, CA | 2026-11-18 | — | https://jobs.ashbyhq.com/sfcompute/d12268a2-7e2b-4ef3-b53b-0808c648c427 |
| OpenAI | Full Stack Software Engineer, DotCom | Unlevelled | San Francisco / New York City | 2026-11-17 | $347K-$385K | https://jobs.ashbyhq.com/openai/60f8bcbc-3ca5-42f4-a73b-e864a6340a16 |
| OpenAI | Full Stack Software Engineer, Dots for Companies | Unlevelled | San Francisco, CA | 2026-11-17 | $347K-$385K | https://jobs.ashbyhq.com/openai/7447dd43-9bf5-445f-bb8c-ba57756c8d04 |
| Benchling | Software Engineer, Big Data Infrastructure | Unlevelled | San Francisco, CA | 2026-11-17 | $136.4K-$166.8K | https://jobs.ashbyhq.com/benchling/6183438d-1ff6-4389-aff9-a0128ff3a407 |
| Benchling | Software Engineer, CDC | Unlevelled | San Francisco, CA | 2026-11-17 | $136.4K-$166.8K | https://jobs.ashbyhq.com/benchling/baa78673-4c25-4d61-8888-2eac4c63d8c5 |
| OpenAI | Software Engineer, Presence | Unlevelled | San Francisco, CA | 2026-11-17 | $347K-$385K | https://jobs.ashbyhq.com/openai/1327d083-c932-4aed-aadc-57586521ee60 |
| OpenAI | Full Stack Software Engineer, Travel | Unlevelled | San Francisco, CA | 2026-11-15 | $347K-$385K | https://jobs.ashbyhq.com/openai/2320fe69-df26-4d1d-ada6-d1a46c0e68a1 |
| Salesforce | Senior Software Engineer (SMTS), Identity & Access Management - Device Trust | Senior | San Francisco, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-smts-identity-access-management-device-trust-at-salesforce-4484005104 |
| General Motors | Senior Backend Software Engineer - GM Energy | Senior | Sunnyvale, CA | 2026-11-17 | — | https://www.linkedin.com/jobs/view/senior-backend-software-engineer-gm-energy-at-general-motors-4491700464 |
| Rivian | Sr. Software Engineer, Middleware, Autonomy | Senior | Palo Alto, CA | 2026-11-21 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-middleware-autonomy-at-rivian-4458693649 |
| Zoox | Senior Software Engineer, C++ Vehicle Experience | Senior | Foster City, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-c%2B%2B-vehicle-experience-at-zoox-4485236810 |
| Reddit | Senior Software Engineer - Messaging | Senior | San Francisco, CA | 2026-11-21 | $190.8K-$267.1K | https://www.linkedin.com/jobs/view/senior-software-engineer-messaging-at-reddit-inc-4449070683 |
| ClickHouse | Senior Software Engineer - ClickHouse Private (Remote) | Senior | San Francisco, CA | 2026-11-19 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-clickhouse-private-remote-at-clickhouse-4492523189 |
| Guidewire Software | Senior Software Engineer - Application Platform | Senior | San Mateo, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-application-platform-at-guidewire-software-4468297910 |
| Rippling | Senior Software Engineer, Backend Full Stack - Emerging Products | Senior | San Francisco, CA | 2026-11-21 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-full-stack-emerging-products-at-rippling-4460339250 |
| General Motors | Senior Backend Software Engineer, Commercial Software & Services | Senior | Sunnyvale, CA | 2026-11-21 | $153.2K-$269.1K | https://www.linkedin.com/jobs/view/senior-backend-software-engineer-commercial-software-services-at-general-motors-4468300671 |
| Walmart Global Tech | Senior, Software Engineer (Sunnyvale - On-Site Hiring Event) | Senior | Sunnyvale, CA | 2026-11-15 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-sunnyvale-on-site-hiring-event-at-walmart-global-tech-4409228472 |
| Rivian | Staff Software Engineer, Middleware, Autonomy | Staff | Palo Alto, CA | 2026-11-21 | $206K-$258K | https://www.linkedin.com/jobs/view/staff-software-engineer-middleware-autonomy-at-rivian-4458697089 |
| Whatnot | Staff Software Engineer, Discovery Platform | Staff | San Francisco, CA | 2026-11-18 | $230K-$290K | https://www.linkedin.com/jobs/view/staff-software-engineer-discovery-platform-at-whatnot-4474999704 |
| Stripe | Staff Software Engineer, IAM Control Plane | Staff | San Francisco, CA | 2026-11-20 | $224K-$336K | https://www.linkedin.com/jobs/view/staff-software-engineer-iam-control-plane-at-stripe-4481782231 |
| Replit | Senior / Staff Software Engineer, Connectors Platform | Senior/Staff | Foster City, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-connectors-platform-at-replit-4491885723 |
| Cloudflare | Staff/Principal Software Engineer - Security Platform | Staff/Principal | San Francisco, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-security-platform-at-cloudflare-4458045210 |
| Rippling | Staff Software Engineer - Core Experience | Staff | San Francisco, CA | 2026-11-19 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-core-experience-at-rippling-4458526715 |
| Snap Inc. | Staff Software Engineer, Backend, Level 6 | Staff | Palo Alto, CA | 2026-11-18 | $229K-$343K (Zone A) | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-level-6-at-snap-inc-4484228122 |
| Snap Inc. | Staff Software Engineer, Backend, Level 6 | Staff | San Francisco, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-level-6-at-snap-inc-4484209964 |
| EliseAI | Staff Software Engineer | Staff | San Francisco, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-eliseai-4491797360 |
| Braze | Staff Software Engineer, Canvas Logic & Execution | Staff | San Francisco, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-canvas-logic-execution-at-braze-4493203018 |
| Palo Alto Networks | Principal Engineer Software (DLP) | Principal | Santa Clara, CA | 2026-11-17 | — | https://www.linkedin.com/jobs/view/principal-engineer-software-dlp-at-palo-alto-networks-4363165173 |
| Roblox | Principal Software Engineer, WebRTC | Principal | San Mateo, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/principal-software-engineer-webrtc-at-roblox-4484804145 |
| NVIDIA | Principal Engineer, CUDA UMD - GPU Kernel Scheduling | Principal | Santa Clara, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/principal-engineer-cuda-umd-gpu-kernel-scheduling-at-nvidia-4395469533 |
| Amazon | Principal Software Engineer, Amazon DSP (Demand-Side Platform) - Advertising | Principal | Palo Alto, CA | 2026-11-15 | — | https://www.linkedin.com/jobs/view/principal-software-engineer-amazon-dsp-demand-side-platform-%E2%80%94-advertising-at-amazon-4456723075 |
| NVIDIA | Principal Block and File Storage Software Engineer, Linux - DGX Cloud | Principal | Santa Clara, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/principal-block-and-file-storage-software-engineer-linux-dgx-cloud-at-nvidia-4458321009 |
| Oracle | Senior Principal Software Developer | Principal | Santa Clara, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/senior-principal-software-developer-at-oracle-4429461044 |
| Collins Aerospace | Principal Software Engineer | Principal | San Jose, CA | 2026-11-17 | — | https://www.linkedin.com/jobs/view/principal-software-engineer-at-collins-aerospace-4491105336 |
| Palo Alto Networks | Sr Principal Engineer Software | Principal | Santa Clara, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/sr-principal-engineer-software-at-palo-alto-networks-4491342406 |
| Collins Aerospace | Principal Software Engineer - Front-end Developer | Principal | San Jose, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/principal-software-engineer-%E2%80%93-front-end-developer-at-collins-aerospace-4484419461 |
| ClickHouse | Principal Software Engineer - Postgres | Principal | San Francisco, CA | 2026-11-18 | $220K-$310K | https://www.linkedin.com/jobs/view/principal-software-engineer-postgres-at-clickhouse-4491836064 |
| ClickHouse | Senior Software Engineer, Infrastructure Automation | Senior | San Francisco, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-automation-at-clickhouse-4492837939 |
| Commure | Senior Software Engineer, Infrastructure | Senior | San Francisco, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-at-commure-4461411311 |
| Commure | Senior Software Engineer, Infrastructure | Senior | Mountain View, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-at-commure-4461196703 |
| Nextdoor | Senior Software Engineer, Cloud Engineering | Senior | San Francisco, CA | 2026-11-20 | $187K-$238K | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-engineering-at-nextdoor-4492763017 |
| Roblox | Senior Software Engineer, Compute Cell Platform | Senior | San Mateo, CA | 2026-11-19 | $243.3K-$295.3K | https://www.linkedin.com/jobs/view/senior-software-engineer-compute-cell-platform-at-roblox-4466144231 |
| Scribd | Senior Software Engineer, Core Infrastructure | Senior | San Francisco, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-core-infrastructure-at-scribd-inc-4492844536 |
| Skydio | Senior Software Engineer, AI Infrastructure Development Platform | Senior | San Mateo, CA | 2026-11-20 | $190K-$250K | https://www.linkedin.com/jobs/view/senior-software-engineer-ai-infrastructure-development-platform-at-skydio-4484978559 |
| Heartflow | Senior Platform Engineer (Compute Migration) | Senior | San Francisco, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/senior-platform-engineer-compute-migration-at-heartflow-4461928969 |
| Workday | Sr Software Development Engineer - Core Platform Integration | Senior | Pleasanton, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/sr-software-development-engineer-core-platform-integration-at-workday-4422777056 |
| NVIDIA | Senior Software Engineer, Agentic AI | Senior | Santa Clara, CA | 2026-11-20 | $187.5K-$364K (L4); $232.5K-$442K (L5) | https://www.linkedin.com/jobs/view/senior-software-engineer-agentic-ai-at-nvidia-4492567012 |
| NVIDIA | Senior Software Engineer, Embedded Platform Middleware - Automotive and Robotics | Senior | Santa Clara, CA | 2026-11-19 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-embedded-platform-middleware-%E2%80%94-automotive-and-robotics-at-nvidia-4448261405 |
| Rippling | Senior Software Engineer, Backend - Platform | Senior | San Francisco, CA | 2026-11-16 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-platform-at-rippling-4466492101 |
| Snowflake | Senior Software Engineer - Foundation DB | Senior | Menlo Park, CA | 2026-11-21 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-foundation-db-at-snowflake-4493236346 |
| Virta Health | Senior Software Engineer II | Senior | San Francisco, CA | 2026-11-15 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ii-at-virta-health-4447277444 |
| Intuitive | Senior Software Engineer - Video Display Performance | Senior | Sunnyvale, CA | 2026-11-21 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-video-display-performance-at-intuitive-4468678839 |
| Google | Senior Software Engineer, Embedded, Pixel Graphics | Senior | Mountain View, CA | 2026-11-17 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-embedded-pixel-graphics-at-google-4483602654 |
| Databricks | Sr. Software Engineer - Ingestion Core team | Senior | San Francisco, CA | 2026-11-21 | $166K-$225K | https://www.linkedin.com/jobs/view/sr-software-engineer-ingestion-core-team-at-databricks-4466242905 |
| MongoDB | Senior Software Engineer, Identity & Access Management (FedRamp) | Senior | San Francisco, CA | 2026-11-19 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-identity-access-management-fedramp-at-mongodb-4467933226 |
| Reddit | Senior Software Engineer, Infrastructure Engineering | Senior | San Francisco, CA | 2026-11-19 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-engineering-at-reddit-inc-4484905377 |
| OKX | Staff/Sr Staff Software Engineer, Payment | Staff | San Jose, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/staff-sr-staff-software-engineer-payment-at-okx-4492552208 |
| Imply | Staff Software Engineer (Remote) | Staff | Burlingame, CA (remote) | 2026-11-16 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-remote-at-imply-4457080145 |
| Walmart | Staff, Software Engineer - WFS & Marketplace | Staff | Sunnyvale, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-wfs-marketplace-at-walmart-4457700411 |
| ServiceNow | Staff Data Platform Software Engineer - Veza | Staff | Santa Clara, CA | 2026-11-16 | — | https://www.linkedin.com/jobs/view/staff-data-platform-software-engineer-veza-at-servicenow-4490791386 |
| Stripe | Staff Full Stack Software Engineer, Link - Consumer Preference | Staff | San Francisco, CA | 2026-11-20 | — | https://www.linkedin.com/jobs/view/staff-full-stack-software-engineer-link-consumer-preference-at-stripe-4485369693 |
| Robinhood | Staff Software Engineer, Event Contracts | Staff | Menlo Park, CA | 2026-11-21 | $230K-$270K (Zone 1) | https://www.linkedin.com/jobs/view/staff-software-engineer-event-contracts-at-robinhood-4466669082 |
| Sigma | Staff Software Engineer - Fullstack | Staff | San Francisco, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-fullstack-at-sigma-4426760032 |
| Robinhood | Staff Software Engineer, AI Security | Staff | Menlo Park, CA | 2026-11-18 | $230K-$270K (Zone 1) | https://www.linkedin.com/jobs/view/staff-software-engineer-ai-security-at-robinhood-4474098574 |
| Snorkel AI | Senior / Staff Software Engineer - Platform | Senior/Staff | San Francisco, CA | 2026-11-15 | — | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-%E2%80%94-platform-at-snorkel-ai-4454135614 |
| Ivo | Staff Software Engineer, Fullstack | Staff | San Francisco, CA | 2026-11-18 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-fullstack-at-ivo-4485375164 |
| Personalis | Sr. Software Engineer, Clinical Software | Senior | Fremont, CA | 2026-11-17 | $150K-$175K | https://www.linkedin.com/jobs/view/sr-software-engineer-clinical-software-at-personalis-inc-4456469245 |
| insitro | Senior/ Staff Software Engineer, Imaging | Senior/Staff | South San Francisco, CA | 2026-11-20 | $191K-$233K | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-imaging-at-insitro-4459071314 |
| Curve Biosciences | Senior Software Engineer — LIMS & Laboratory Automation | Senior | San Mateo, CA | 2026-11-16 | $150K-$170K | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-lims-laboratory-automation-at-curve-biosciences-4490651542 |
| Prolific Machines | Senior Software Engineer, Data Infrastructure | Senior | Emeryville, CA | 2026-11-19 | $160K-$210K | https://www.linkedin.com/jobs/view/senior-software-engineer-data-infrastructure-at-prolific-machines-4492490558 |
| Genentech | Senior/Principal AI Engineer, Agentic Systems, AI for Drug Discovery | Senior/Principal | South San Francisco, CA | 2026-11-19 | $168.1K-$312.3K (Sr); $201.3K-$373.8K (Principal) | https://www.linkedin.com/jobs/view/senior-principal-ai-engineer-agentic-systems-ai-for-drug-discovery-at-genentech-4492466329 |
| Genentech | Principal Software Engineer, Early Clinical Development | Principal | South San Francisco, CA | 2026-11-20 | $185.2K-$343.9K | https://www.linkedin.com/jobs/view/principal-software-engineer-early-clinical-development-at-genentech-4493201712 |
| Siemens Healthineers | Sr Software Engineer | Senior | Palo Alto, CA | 2026-11-15 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-at-siemens-healthineers-4489702175 |
| GSK | Senior AI/ML Engineer, Human Physiology Modeling | Senior | San Francisco, CA | 2026-11-17 | $160.05K-$266.75K | https://www.linkedin.com/jobs/view/senior-ai-ml-engineer-human-physiology-modeling-at-gsk-4490181932 |
| Benchling | Software Engineer, Full Stack (Enterprise Lifecycle) (High Seniority) | Unlevelled (high seniority) | San Francisco, CA | 2026-11-16 | — | https://www.linkedin.com/jobs/view/software-engineer-full-stack-enterprise-lifecycle-high-seniority-at-benchling-4370925612 |
| Docusign | Senior Software Engineer - AI | Senior | San Francisco, CA | 2026-11-15 | $164.7K-$266K | https://www.linkedin.com/jobs/view/senior-software-engineer-ai-at-docusign-4465111236 |
| The Trade Desk | Sr AI Software Engineer | Senior | San Francisco, CA | 2026-11-17 | $124.9K-$228.9K | https://www.linkedin.com/jobs/view/sr-ai-software-engineer-at-the-trade-desk-4491434324 |
| Deloitte | Senior Agentic AI Engineer — Healthcare AI | Senior | San Francisco, CA | 2026-11-15 | $110.7K-$372.9K (all levels, unadjusted) | https://www.linkedin.com/jobs/view/senior-agentic-ai-engineer-%E2%80%94-healthcare-ai-at-deloitte-4475048873 |
| The Trade Desk | Sr AI Software Engineer | Senior | San Jose, CA | 2026-11-17 | — | https://www.linkedin.com/jobs/view/sr-ai-software-engineer-at-the-trade-desk-4491434325 |
| Deloitte | Senior Agentic AI Engineer — Healthcare AI | Senior | San Jose, CA | 2026-11-15 | — | https://www.linkedin.com/jobs/view/senior-agentic-ai-engineer-%E2%80%94-healthcare-ai-at-deloitte-4475068100 |
| Evolver | Senior GenAI Engineer | Senior | Palo Alto, CA | 2026-11-19 | — | https://www.linkedin.com/jobs/view/senior-genai-engineer-at-evolver-4492269378 |
| Lendistry | Sr AI/Agentic Engineer | Senior | Santa Clara, CA | 2026-11-16 | — | https://www.linkedin.com/jobs/view/sr-ai-agentic-engineer-at-lendistry-4490669836 |
| Sonatus | Senior Staff AI Engineer - Office of the CTO | Senior Staff | Sunnyvale, CA | 2026-11-18 | $227K-$313K | https://www.linkedin.com/jobs/view/senior-staff-ai-engineer-office-of-the-cto-at-sonatus-4394743349 |
| Flow Engineering | Senior Software Engineer | Senior | San Francisco, CA | 2026-11-19 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-flow-engineering-4371732707 |
| Snorkel AI | Senior/Staff Applied AI Engineer - Enterprise AI Solutions | Senior/Staff | San Francisco, CA | 2026-11-18 | $200K-$360K OTE | https://www.linkedin.com/jobs/view/senior-staff-applied-ai-engineer-enterprise-ai-solutions-at-snorkel-ai-4474023310 |

## Method notes and caveats

- **Remote-US coverage is thin.** LinkedIn's "Staff SWE, Remote" query returned only out-of-Bay or non-US offices, so I kept none of those rows. Remote-flagged rows in the table are Coinbase (Remote-USA), ClickHouse Private, Imply and Anthropic Datacenter Server Lifecycle (remote-friendly).
- **Not in the table:** non-Bay or non-US variants (Coinbase Singapore, Stripe Code Forge Atlanta/Chicago, Rippling Ledger Seattle/Boston, Cloudflare Atlanta, OKX Singapore, Cresta Romania, and others), non-software roles surfaced by the broad "engineer" queries (Natera QA, Ultima/Vaxcyte quality and equipment engineers, OpenAI mechanical and consumer-device test/OS roles, managers and directors), and Ansa Biotechnologies "Lab Systems Software Engineer" (no seniority stated).
- **Dropped for lack of a URL:** Greenhouse `--format table` output carries no URL column, so I listed only rows whose URL I saw in JSON output. That excluded Waymo "Senior Machine Learning Engineer, Driver Refinement & Validation" and Robinhood "Senior Client Platform Engineer" this run.
- **Level labels:** "Unlevelled" rows (OpenAI, Benchling, Robinhood Backend Gov, Anthropic Datacenter) are software roles without a level in the title; they appear because the tools returned them for the search window, and their seniority is not confirmed.
- **Robinhood Event Contracts** shows "Employment: Contract" in the LinkedIn metadata while the body describes a Staff Backend Engineer role; I kept it as returned.
- **Date quirk:** several LinkedIn rows are dated 2026-11-21 (today), as returned by the tool.
- **Possible duplicates kept as separate entries:** same-title postings in different cities (Snap, Commure, Trade Desk, Deloitte) are distinct listings.
- **Counts** come from 26 full descriptions; each posting can match several skills, and "preferred" mentions are counted alongside "required". Sample composition was skewed toward biotech and AI/agent roles by my query choices.
- Salary figures are copied from postings or tool output. Midpoints and medians are my own arithmetic on posted ranges; multi-level ranges are excluded from medians.
