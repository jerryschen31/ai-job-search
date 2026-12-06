# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-05

## Summary

- **Postings listed:** 124 distinct rows. 74 were not in the 12-04 report; 50 were (marked "seen") and came back in today's searches, so they are still open.
- **Full descriptions read:** 29, none of them read in an earlier report. Counts below use n=29, so one posting is about 3.4 points.
  - All 29 came from the LinkedIn `detail` command.
  - Pay: 26 of 29 published a range. Plenful, Ambience Healthcare and Hippocratic AI did not.
  - Levels: 15 Senior, 10 Staff, 2 Senior Staff, 2 Principal.
- **Sources used:**
  - **LinkedIn guest-search CLI:** 12 queries, 10 results each. Senior, Staff and Principal over the last 7 days. Senior and Staff over the last 24 hours (pages 1–2), to surface postings that were not in the 12-04 report. Plus keyword searches: agentic AI, platform/AWS/Terraform, biotech, Staff ML infrastructure, and remote-US Python/AWS.
  - **Greenhouse CLI:** 2 searches (Staff, CA, 7 days; Senior, CA, 3 days). Both returned only rows already in the 12-04 report.
  - **Ashby CLI:** 1 search. Only SF Compute, already listed.
  - **Built In CLI:** 1 search (Staff SWE, San Jose), run once as a table and once as JSON to get URLs and dates. Built In has no age filter, so rows older than 7 days were dropped. Relative dates were converted from 12-05 ("3 Days Ago" = 12-02).
  - **Not used:** Lever, Workday, Levels.fyi, Muse, Remotive, WebSearch/WebFetch.
- **Method:** skills were tagged by hand for each posting, as on 12-04. Counts include required and preferred items.
- **The sample is not random.** I chose the 29 descriptions to read, mostly from the last-24-hour results, plus agentic AI, infrastructure and healthcare roles. It has fewer AI-lab and ML-infra roles than 12-04 and more fintech and healthcare.
- **Headline findings:**
  - **Skills:** observability (48%) and Python (45%) lead. Kubernetes and AI coding tools are tied next (41% each), then relational databases (38%) and distributed systems (34%).
  - **Using AI coding tools is now a common job requirement: 41%, up from 21% on 12-04.** Stripe makes daily use of coding agents a *minimum* requirement. Two non-Anthropic postings name **Claude Code**: Fivetran and NVIDIA Applied AI.
  - **Healthcare AI startups are hiring infrastructure and backend engineers.** 6 of the 29 roles are in healthcare (21%): Rad AI, Ambience, Hippocratic AI, Develop Health, Plenful and Verana.
  - **Senior pay:** the median midpoint is about $207K (n=13). **Staff:** about $249K (n=9).

## Change since last report (2026-12-04)

| Signal | 12-03 (n=28, regex) | 12-04 (n=28, hand-tagged) | 12-05 (n=29, hand-tagged) |
|---|---|---|---|
| Python | 57% | 54% | 45% |
| Java | 46% | 7% | 24% |
| Go | 46% | 29% | 24% |
| Kubernetes | 36% | 36% | 41% |
| Observability / monitoring / SLOs | 71% | 36% | 48% |
| AWS named | 39% | 32% | 28% |
| Terraform / IaC | 25% | 21% | 17% |
| Agents / agentic (as a skill) | 36% | 25% | 17% |
| AI coding tools expected | 36% | 21% | **41%** |
| MCP named | 11% | 4% | 3% (1: NVIDIA Applied AI) |
| Claude Code named (excluding Anthropic) | 1 posting | 0 | **2** (Fivetran, NVIDIA Applied AI) |
| Healthcare / life-sciences domain | — | 14% | 21% |

- **AI coding tools rose for a real reason, not a method change.** The method was the same as 12-04. Today's sample has more general backend and platform roles, and most of them now ask for AI tool use (Stripe ×2, Cash App, CoreWeave, Fivetran, Braze, Develop Health, Plenful, Verana, Oracle, Gusto, NVIDIA).
- **Java's rebound (7% → 24%) reflects the sample.** Fivetran Oracle CDC, Databricks, Verana (Spring Boot), Waymo and Intuit are Java-family roles.
- **Agents as a required skill fell (25% → 17%).** Today's sample has fewer AI-platform roles. Agentic work still appears as the context of the job: agents as users of source control (Stripe), state machines coordinating agents (Develop Health), and the Scribe product.
- **New today:**
  - NVIDIA: two internal agentic-AI roles (Applied AI for chip design; AI Infrastructure Solutions for GPU validation) and a Principal employee-productivity role.
  - Stripe: Code Forge and ML Platform.
  - Healthcare infrastructure: Rad AI, Ambience, Hippocratic AI.
  - Others: Shield AI (air-gapped AI Factory), Earnest, ServiceNow/Moveworks, Fivetran (×2), Intuit, CoreWeave Storage, Scribe and Cash App.
- **Still open (in today's results):**
  - Biotech: Formation Bio, GRAIL Lab Software, Genentech Senior Scientific SWE and Exelixis Senior Staff AI & Agentic.
  - Heartflow and the Coinbase remote wave.
  - Natera (the #1 match on 12-04) did **not** reappear in today's searches. This does not show it has closed; check the link directly.

## Top 20 technical skills (n=29)

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Observability / monitoring / SLOs (Prometheus/Grafana named by CoreWeave, Shield, Rad AI; Datadog by Fivetran, Verana; OpenTelemetry by Rad AI, Verana, Shield) | 14 | 48% |
| 2 | Python | 13 | 45% |
| 3 | Kubernetes / EKS | 12 | 41% |
| 4 | AI coding tools expected in daily work | 12 | 41% |
| 5 | SQL / relational DBs (Postgres, MySQL, Oracle) and query tuning | 11 | 38% |
| 6 | Distributed systems | 10 | 34% |
| 7 | AWS | 8 | 28% |
| 8 | LLMs (named) | 8 | 28% |
| 9 | APIs / microservices design | 8 | 28% |
| 10 | Go | 7 | 24% |
| 11 | Java (incl. Spring Boot) | 7 | 24% |
| 12 | C / C++ | 7 | 24% |
| 13 | Docker / containers | 7 | 24% |
| 14 | Security (app security, IAM, PKI/crypto, OWASP/OAuth) | 7 | 24% |
| 15 | CI/CD | 6 | 21% |
| 16 | Terraform / IaC (CDK, Pulumi, OpenTofu, CloudFormation) | 5 | 17% |
| 17 | GCP | 5 | 17% |
| 18 | Agents / agentic systems | 5 | 17% |
| 19 | RAG / vector search | 5 | 17% |
| 20 | GPU / accelerators; ML infrastructure / MLOps; Spark; networking; TypeScript/React (tied) | 5 each | 17% |

**Next:**
- LLM evals, Ray, Linux and storage systems: 4 each.
- Rust and NoSQL: 3 each.
- Ruby/Rails, Scala, Azure, PyTorch, Kafka, Helm, Snowflake, ClickHouse and Datadog: 2 each.
- MCP: 1.

## Top 10 experience requirements (n=29)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Stated minimum years (3 to 15) | 27 | 93% |
| 2 | Cross-functional work with product, research, ops or other teams | 25 | 86% |
| 3 | System design / architecture ownership | 21 | 72% |
| 4 | Mentoring engineers | 16 | 55% |
| 5 | Degree named. NVIDIA Applied AI *requires* an MS or higher; LinkedIn AI Platform spells out 8 years with a BS, 7 with an MS or 4 with a PhD | 13 | 45% |
| 6 | Production ownership: on-call, incidents, uptime targets or production support. Explicit on-call or incident response: 5 (Cash App, Fivetran, Rad AI, Earnest, Braze) | 10 | 34% |
| 7 | Technical direction across teams / multi-team initiatives | 9 | 31% |
| 8 | Regulated or high-correctness context: card-network certification (Cash App), financial compliance (Gusto), SOC 2/PCI (Earnest), HIPAA/PHI (Rad AI, Develop Health, Hippocratic), compliance-critical pharmacy (Plenful), healthcare multi-tenancy (Ambience), real-world clinical data (Verana) | 9 | 31% |
| 9 | Healthcare / life-sciences domain | 6 | 21% |
| 10 | Shipped production LLM or agent systems (Intuit 2+ years, Google 2 years GenAI, NVIDIA ×2) | 4 | 14% |
| — | "Data structures and algorithms" named outright (Databricks, Braze, Verana; Stripe Code Forge prefers graph algorithms) | 4 | 14% |

## Senior vs Staff vs Principal

| Level | Read | Min years (median) | Min years (range) | Pay midpoint (median) | What the postings emphasise |
|---|---|---|---|---|---|
| Senior | 15 | 5 | 3 (ServiceNow) – 7 (Plenful, Waymo) | $207K (n=13) | Owning a feature area or service end to end, hands-on coding, testing, mentoring juniors; often a domain (healthcare, payments, security) |
| Staff | 10 | 8 (n=9) | 4 (LinkedIn, deep-learning systems) – 10 (Stripe ×2) | $249K (n=9) | Technical direction for an area, leading multi-engineer projects, setting standards (Cash App: "durable technical leverage"), cross-team alignment, mentoring |
| Senior Staff | 2 (Fivetran, Shield AI) | 10 (Fivetran) | — | $261K / $352K | Owning architecture that several teams build on; reference architectures deployed to customers (Shield) |
| Principal | 2 (NVIDIA, Oracle) | 8 (Oracle) / 15 (NVIDIA) | — | $175K (Oracle) / $385K (NVIDIA) | Org-wide technical roadmap (NVIDIA, 3+ years already at Staff or Principal level); owning a substantial component and its interfaces (Oracle) |

- **Level is read from the title.** Stripe and Fivetran state that their ranges may span several career levels.
- **"Principal" means different things at Oracle and NVIDIA.** Oracle's Principal range ($114.6K–$234.6K) sits below most Senior ranges in the sample, while NVIDIA's ($262.5K–$507K) is the highest.
- **Staff roles add "multiplier" work.** Common items are frameworks, standards and tooling that other teams adopt (Cash App, Fivetran Sr Staff), user-research-driven platform strategy (Stripe Code Forge), and advising senior leadership (Stripe ML Platform).

## Emerging / rising signals

- **Using AI coding tools has moved into minimum qualifications.**
  - Stripe Code Forge, minimum requirement: "Experience using AI coding agents in your daily work to write, test, and understand software." Stripe ML Platform: "Hands-on experience using AI tools to accelerate how you work."
  - Develop Health: "You work with coding agents every day and hold their code to the same bar as your own."
  - Cash App: "sound judgment in evaluating and applying AI-generated output."
  - Oracle (a C/C++ DPU role): "Validate AI-assisted work and help the team adopt effective coding, testing, debugging, and documentation practices."
  - Fivetran names the tools: "coding agents like Claude Code", including for TDDs, PRDs, post-mortems and test plans.
  - Braze: the team uses "agentic tools to navigate our large Ruby monolith."
- **Infrastructure that treats AI agents as first-class users.**
  - Stripe Code Forge builds source control for "engineers who write and review code, AI agents that work in parallel, and CI jobs". It works with Code Review "so that humans and agents can move changes through review."
- **Guardrails for agent-speed development.**
  - Develop Health: "We ship quickly with coding agents. You'll enhance the automated QA, deploy safeguards, and PR review that keep quality up as we go faster."
- **Internal agentic automation in hardware companies.**
  - NVIDIA Applied AI (chip design): agents that "reason, plan, call tools and code just like human engineers". It names "Claude Code, OpenAI Codex, Cursor, GitHub Copilot" and "MCP, Skills".
  - NVIDIA AI Infrastructure Solutions: agentic AI to automate "silicon bring-up, test and validation frameworks, debugging". It also asks for "evaluation, observability, security, and reliability practices for AI systems."
- **Small-model fine-tuning as product engineering.**
  - Intuit (document comprehension): LoRA/QLoRA/PEFT and AWQ/GPTQ/GGUF quantization. It wants evaluation harnesses that track "hallucination rates" and serving on vLLM, TensorRT-LLM or Triton.
- **Sovereign and air-gapped AI platforms.**
  - Shield AI's "AI Factory Reference Architecture" is deployed into "commercial cloud, on-premise infrastructure, sovereign deployments, and fully air-gapped systems". It uses KAI GPU scheduling on Kubernetes, plus Terraform and Helm.
- **Healthcare AI infrastructure.**
  - Ambience: "Multi-tenancy has compliance implications. Caching patient data requires thinking about retention and access controls."
  - Rad AI: AWS (ECS, Lambda, EC2) and Kubernetes, with HIPAA a plus.
  - Hippocratic AI: 99.9%+ uptime for agents "working inside real hospitals".
- **Counter-signals:**
  - Hippocratic AI requires 5 days a week in the Menlo Park office; Rad AI wants 4 days in SF (or US-remote).
  - Verana and Databricks still name data structures and algorithms explicitly.

## Salary (postings with a published range, n=26 of 29)

| Level | n | Median midpoint | Lowest midpoint | Highest midpoint |
|---|---|---|---|---|
| Senior | 13 | $207K (Earnest) | $168.3K (Verana, $149.6K–$187K) | $260.8K (NVIDIA Applied AI, L3–L4 $157.5K–$364K) |
| Staff | 9 | $249K (Braze base) | $226K (Databricks, $192K–$260K) | $329.5K (Cash App, $263.6K–$395.4K) |
| Senior Staff | 2 | — | $261.4K (Fivetran, $232.3K–$290.4K) | $352.3K (Shield AI, $281.9K–$422.8K) |
| Principal | 2 | — | $174.6K (Oracle, $114.6K–$234.6K) | $384.8K (NVIDIA, $262.5K–$507K) |

- **The medians are close to 12-04:** Senior $213K → $207K, Staff $252K → $249K.
- **Healthcare startups pay below big tech.**
  - Healthcare startups: Rad AI $150K–$224K, Develop Health $150K–$220K base, Verana $149.6K–$187K.
  - Big tech and fintech, for comparison: Waymo $213K–$263K, Plaid $190.8K–$262.8K.
- **Ranges mix base, OTE and bonus targets.** Braze gives both base ($184K–$314K) and OTE ($204K–$348K). Google adds a 15% bonus target. Gusto's SF range ($212K–$268K) is above its remote range ($180K–$228K).
- Built In listing salaries for rows I did not read are in the table, marked "listing".

## Fit for Jerry

**Where today's demand matches the profile:**
- Python (45%), AWS (28%), Docker (24%), Terraform/IaC (17%) and CI/CD (21%).
- **AI coding tools (41%).** This is the strongest match today. Two postings name Claude Code, and the AI Champion work (training about 100 employees and building agentic tools with Claude Code) maps directly onto requirements like "help establish effective patterns for broader team use" (Cash App), "help the team adopt effective... practices" (Oracle) and "share best practices... to scale AI use safely across teams" (Gusto).
- Regulated contexts (31%) and healthcare (21%). The GxP validation background is closest to HIPAA, PHI and SOC 2 work.
- Cross-functional leadership (86%) and mentoring (55%).

**Top skill gaps:**
1. **Kubernetes (41%, between 36% and 58% for four reports in a row).** Rad AI wants "extensive" production Kubernetes experience; Earnest, ServiceNow, Shield and CoreWeave also want it. It remains the most persistent infrastructure gap.
2. **Observability, SLOs and on-call (48%; explicit on-call 17%).** Earnest wants SLO and incident-response frameworks; Rad AI wants alert strategy and blameless post-incident reviews.
3. **Relational database performance (38%).** Ambience, Scribe and Plaid want query optimization, indexing and caching depth.
4. **Distributed systems at scale (34%).** Staff roles at Stripe, Databricks and CoreWeave want 8–10+ years.
5. **A second backend language: Go or Java (24% each).**
6. **A shipped production LLM or agent system with evals (14%).** NVIDIA, Intuit and Google ask for it. The fix is a written case study of a Genentech Claude Code agent with its evaluation approach.

**Roles to avoid (algorithm-heavy or deep systems):**
- Databricks Staff (Spark internals; "strong foundation in algorithms and data structures").
- Oracle Principal DPU (C packet processing) and Fivetran Senior Staff (Oracle redo-log internals).
- Intuit Senior AI (LoRA/quantization model work) and Google Gemini Enterprise ("design optimization algorithms").
- Waymo Security (PKI/HSM cryptography) and Cash App Issuing (ISO 8583 card-network expertise).

**Five best matches from the 29 descriptions read:**

1. **NVIDIA, Senior Applied AI Engineer (chip-design agents)** (Santa Clara; L3 $157.5K–$299K, L4 $187.5K–$364K; 12-02).
   - Why it fits: South Bay. It is an almost direct description of the AI Engineer work: build LLM agents and agentic workflows, with "hands-on use of Claude Code" named. It also asks to "identify repetitive, high-friction, or knowledge-intensive workflows and turn them into practical AI-enabled tools", with MCP/Skills a plus. Strong Python is preferred, and an MS or higher is required (the PhD meets this).
   - Gaps: chip-design domain; "shipping AI/LLM-powered applications... into real production environments" needs a concrete example.
   - https://www.linkedin.com/jobs/view/4497603308
2. **NVIDIA, Senior Software Engineer, AI Infrastructure Solutions** (Santa Clara, $157.5K–$299K, 12-05).
   - Why it fits: agentic automation of engineering workflows (GPU validation), reusable AI platforms, and cross-team discovery of use cases ("define requirements, develop prototypes, and deploy"). It also covers evals and observability for AI systems. 5+ years.
   - Gaps: Python **and C/C++** are both required; GPU or silicon background is a plus.
   - https://www.linkedin.com/jobs/view/4482307071
3. **Fivetran (dbt), Senior Software Engineer, Orchestration** (fully remote, Oakland range $174.9K–$209.9K, 12-05).
   - Why it fits: remote. The team owns a scheduler and execution harness, which is close to workflow-management work (HubSeq, genomics pipelines). Python, Docker, Kubernetes and AWS, and it names Claude Code for daily work and SDLC documents.
   - Gaps: Rust/GraphQL/Kafka in the stack, Kubernetes depth, on-call, dbt ecosystem.
   - https://www.linkedin.com/jobs/view/4474524555
4. **Rad AI, Senior Software Engineer, Infrastructure** (SF 4 days onsite **or US-remote**, $150K–$224K, 12-02).
   - Why it fits: healthcare AI. AWS (ECS, Lambda, EC2), Python preferred, Terraform/CDK, HIPAA a plus, and cross-functional work with ML and data science.
   - Gaps: "extensive experience operating Kubernetes in production", on-call, and 6+ years of hands-on infrastructure work.
   - https://www.linkedin.com/jobs/view/4495132886
5. **Earnest, Senior Cloud Engineer** (US-based, listed in San Francisco; $184K–$230K plus bonus and equity; 12-05).
   - Why it fits: AWS multi-account foundations, Terraform/OpenTofu, embedding regulatory controls into the cloud lifecycle (SOC 2/PCI, analogous to GxP), FinOps and mentoring.
   - Gaps: Kubernetes in production, SLO and incident-response leadership, fintech.
   - Ask whether "based in the US" means remote.
   - https://www.linkedin.com/jobs/view/4490737977

**Also worth a look:**
- **ServiceNow/Moveworks Senior SWE, DevOps (Mountain View, $143.2K–$243K):** AWS IAM/VPC, Terraform, Helm and Kubernetes/Istio. It needs only 3+ years, so it may level low.
- **Develop Health Senior SWE (Menlo Park or SF, 3 days onsite; $150K–$220K base):** AI agents for prior authorization, state machines that coordinate agents and people, and daily coding-agent use. It is full-stack.
- **Still open from earlier reports:** Formation Bio Trial Engine, Genentech Senior Scientific SWE, GRAIL Lab Software and Exelixis Senior Staff AI & Agentic. Natera was not returned today.

## All postings (124)

- **Read:** ✓ marks the 29 descriptions fetched today (all via LinkedIn `detail`).
- **Seen:** "seen" marks rows already listed in the 12-04 report.
- **Titles:** LinkedIn table output cuts titles at about 42 characters. Unread rows ending in "…" are shown as returned.
- **Salary:** from the description for read rows. Otherwise it is the Built In listing figure (marked "listing"), a figure from an earlier report's reading (marked with that date), or "—".
- **Dates:** all 2026, as returned by the tool.
- **Links:** every link was returned by a CLI. For LinkedIn rows from table searches, the `https://www.linkedin.com/jobs/view/<id>` form is the one the `detail` command returns.

| Company | Title | Level | Location | Posted | Salary | Read | Seen | Link |
|---|---|---|---|---|---|---|---|---|
| NVIDIA | Senior Applied AI Engineer | Senior | Santa Clara | 12-02 | $157.5K–$299K (L3); $187.5K–$364K (L4) | ✓ | | https://www.linkedin.com/jobs/view/4497603308 |
| NVIDIA | Senior Software Engineer, AI Infrastructure Solutions | Senior | Santa Clara | 12-05 | $157.5K–$299K | ✓ | | https://www.linkedin.com/jobs/view/4482307071 |
| Fivetran | Senior Software Engineer (Orchestration) | Senior | Remote-US (Oakland range) | 12-05 | $174.9K–$209.9K | ✓ | | https://www.linkedin.com/jobs/view/4474524555 |
| Rad AI | Senior Software Engineer, Infrastructure | Senior | San Francisco (4 days) / US-remote | 12-02 | $150K–$224K | ✓ | | https://www.linkedin.com/jobs/view/4495132886 |
| Earnest | Senior Cloud Engineer | Senior | San Francisco / US-based | 12-05 | $184K–$230K | ✓ | | https://www.linkedin.com/jobs/view/4490737977 |
| ServiceNow (Moveworks) | Senior Software Engineer, DevOps - Moveworks | Senior | Mountain View | 12-04 | $143.2K–$243K | ✓ | | https://www.linkedin.com/jobs/view/4498176570 |
| Develop Health | Senior Software Engineer | Senior | Menlo Park / SF (3 days) | 12-03 | $150K–$220K base | ✓ | | https://www.linkedin.com/jobs/view/4482792068 |
| Plenful | Senior Full-Stack Engineer | Senior | SF (hybrid M/W) / Chicago remote | 12-05 | — | ✓ | | https://www.linkedin.com/jobs/view/4443621839 |
| Verana Health | Senior Software Engineer (Hybrid - NYC or SF) | Senior | San Francisco | 12-02 | $149.6K–$187K | ✓ | | https://www.linkedin.com/jobs/view/4470810999 |
| Hippocratic AI | Senior Software Engineer | Senior | Menlo Park (5 days) | 12-05 | — | ✓ | | https://www.linkedin.com/jobs/view/4472776651 |
| Ambience Healthcare | Staff Software Engineer, Distributed Systems | Staff | San Francisco (3 days) | 12-05 | — | ✓ | | https://www.linkedin.com/jobs/view/4368440772 |
| Intuit | Senior Software Engineer – AI | Senior | Mountain View | 12-02 | $171K–$231.5K base | ✓ | | https://www.linkedin.com/jobs/view/4497800471 |
| Google | Senior Software ML Engineer, AI/ML GenAI, Gemini Enterprise | Senior | Sunnyvale | 12-04 | $174K–$252K + 15% bonus | ✓ | | https://www.linkedin.com/jobs/view/4481135601 |
| Plaid | Senior Software Engineer, Backend | Senior | SF Bay Area | 12-05 | $190.8K–$262.8K | ✓ | | https://www.linkedin.com/jobs/view/4410255594 |
| Waymo | Senior Backend Engineer, Security | Senior | San Francisco | 12-05 | $213K–$263K | ✓ | | https://www.linkedin.com/jobs/view/4497716468 |
| Amazon Web Services (AWS) | Senior SDE, OpenSearch, AWS OpenSearch | Senior | Santa Clara | 12-05 | $193.3K–$261.5K | ✓ | | https://www.linkedin.com/jobs/view/4482738350 |
| Stripe | Staff Software Engineer, Code Forge | Staff | San Francisco / remote-US | 12-05 | $224K–$336K | ✓ | | https://www.linkedin.com/jobs/view/4491041439 |
| Stripe | Staff Engineer, ML Platform | Staff | San Francisco / remote-US | 12-04 | $203.6K–$305.4K | ✓ | | https://www.linkedin.com/jobs/view/4498808823 |
| Scribe | Staff Backend Engineer | Staff | San Francisco (3 days) | 12-05 | $230K–$350K | ✓ | | https://www.linkedin.com/jobs/view/4472371702 |
| Cash App | Staff Software Engineer, Financial Platform - Issuing | Staff | Oakland (also SF listing below) | 12-05 | $263.6K–$395.4K | ✓ | | https://www.linkedin.com/jobs/view/4463493703 |
| CoreWeave | Staff Engineer, Storage Engine | Staff | Sunnyvale | 12-05 | $188K–$275K | ✓ | | https://www.linkedin.com/jobs/view/4463042873 |
| Gusto | Staff Software Engineer, Retirement Financial Platform | Staff | SF Bay Area / remote | 12-05 | $212K–$268K (SF); $180K–$228K (remote) | ✓ | | https://www.linkedin.com/jobs/view/4474578481 |
| LinkedIn | Staff Software Engineer - AI Platform | Staff | Mountain View | 12-05 | $175K–$287K | ✓ | | https://www.linkedin.com/jobs/view/4446130010 |
| Databricks | Staff Software Engineer - Distributed Data Systems | Staff | San Francisco | 12-05 | $192K–$260K | ✓ | | https://www.linkedin.com/jobs/view/4297744074 |
| Braze | Staff Software Engineer, User Targeting | Staff | San Francisco | 12-05 | $184K–$314.1K base | ✓ | | https://www.linkedin.com/jobs/view/4474786937 |
| Fivetran | Senior Staff Software Engineer (Oracle CDC) | Senior Staff | Oakland (hybrid) | 12-05 | $232.3K–$290.4K | ✓ | | https://www.linkedin.com/jobs/view/4498832206 |
| Shield AI | Senior Staff Engineer, ML Ops (R4941) | Senior Staff | San Francisco | 12-05 | $281.9K–$422.8K | ✓ | | https://www.linkedin.com/jobs/view/4491043441 |
| NVIDIA | Principal Software Engineer - Employee Productivity | Principal | Santa Clara | 12-05 | $262.5K–$507K | ✓ | | https://www.linkedin.com/jobs/view/4446883704 |
| Oracle | Principal Software Engineer, Core Infrastructure | Principal | Santa Clara | 12-05 | $114.6K–$234.6K | ✓ | | https://www.linkedin.com/jobs/view/4498871768 |
| Cash App | Staff Software Engineer, Financial Platfor… (SF listing of read role) | Staff | San Francisco | 12-05 | (see Oakland row) | | | https://www.linkedin.com/jobs/view/4463495624 |
| Oracle | Senior Principal Platform Software Enginee… | Principal | Santa Clara | 12-05 | — | | | https://www.linkedin.com/jobs/view/4498881124 |
| NVIDIA | Senior Storage Software Engineer, DGXC Dat… | Senior | Santa Clara | 12-05 | — | | | https://www.linkedin.com/jobs/view/4436254969 |
| Tesla | Sr. Software Engineer, Frontend, Vehicle D… | Senior | Fremont | 12-05 | — | | | https://www.linkedin.com/jobs/view/4498827817 |
| Affirm | Senior Software Engineer, Backend (Online … | Senior | San Jose | 12-05 | — | | | https://www.linkedin.com/jobs/view/4472378371 |
| Affirm | Senior Software Engineer, Backend (ML Feat… | Senior | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4489262381 |
| Affirm | Staff Software Engineer, Fullstack (Auth E… | Staff | San Jose (also Palo Alto ID 4489591213) | 12-05 | — | | | https://www.linkedin.com/jobs/view/4489585310 |
| StubHub | Senior Software Engineer - Core Platform - … | Senior | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4483133537 |
| Uber | Sr Software Engineer - Engineer | Senior | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4498864428 |
| Jack | Staff Software Engineer | Staff | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4497720876 |
| Crusoe | Senior Software Engineer, Storage | Senior | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4491001868 |
| Crusoe | Senior Software Engineer, Cloud Customer T… | Senior | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4483161670 |
| Hippocratic AI | Senior Fullstack Engineer, Reinforced Lear… | Senior | Menlo Park | 12-05 | — | | | https://www.linkedin.com/jobs/view/4473573062 |
| Google | Senior Software Engineer, AI/ML, AI and In… | Senior | Sunnyvale | 12-05 | — | | | https://www.linkedin.com/jobs/view/4455635350 |
| Rippling | Senior Software Engineer, Backend - Fintec… | Senior | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4482860300 |
| Cloudflare | Senior Software Engineer, Cloudflare Queue… | Senior | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4481010405 |
| Verkada | Senior Backend Engineer - Access Control | Senior | San Mateo | 12-05 | — | | | https://www.linkedin.com/jobs/view/4483125204 |
| Early Warning | Upcoming Opportunity - Staff Software Engi… | Staff | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4446552235 |
| Rivian | Staff ML Engineer, Perception Scene Unders… | Staff | Palo Alto | 12-05 | — | | | https://www.linkedin.com/jobs/view/4446707226 |
| General Motors | Staff Software Engineer, Simulation | Staff | Sunnyvale | 12-05 | — | | | https://www.linkedin.com/jobs/view/4446878041 |
| Walmart Global Tech | (USA) Staff, Software Engineer | Staff | Sunnyvale | 12-05 | — | | | https://www.linkedin.com/jobs/view/4463074347 |
| Arlo Technologies | Staff Backend Engineer | Staff | Milpitas | 12-05 | — | | | https://www.linkedin.com/jobs/view/4452582927 |
| Scowtt | Staff Software Engineer | Staff | San Francisco | 12-05 | — | | | https://www.linkedin.com/jobs/view/4496172286 |
| F5 | Senior Principal DevOps Engineer | Principal | SF Bay Area | 12-05 | — | | | https://www.linkedin.com/jobs/view/4473920245 |
| Wells Fargo | Senior Software engineer - Python | Senior | Concord | 12-05 | — | | | https://www.linkedin.com/jobs/view/4497726141 |
| SpaceX Super Intelligence | Sr. Software Engineer, Real-Time Storage | Senior | Palo Alto | 12-02 | — | | | https://www.linkedin.com/jobs/view/4497692308 |
| Skyrocket Ventures (recruiter) | Senior Software Engineer - LLM and Agentic… | Senior | SF Bay Area | 12-03 | — | | | https://www.linkedin.com/jobs/view/4496994436 |
| Flow Engineering | Senior Product Engineer | Senior | San Francisco | 12-03 | — | | | https://www.linkedin.com/jobs/view/4473737086 |
| Salesforce | Senior Software Engineer, Human Agent Inte… | Senior | San Francisco | 11-30 | — | | | https://www.linkedin.com/jobs/view/4487997476 |
| Scale | Senior Frontier Agents Engineer (Applied A… | Senior | SF Bay Area | 12-02 | — | | | https://www.linkedin.com/jobs/view/4481290868 |
| Develop Health | Senior Full Stack Engineer | Senior | San Francisco | 12-03 | — | | | https://www.linkedin.com/jobs/view/4482725264 |
| Lumos | Senior Software Engineer — Expert Platform | Senior | San Francisco | 11-29 | — | | | https://www.linkedin.com/jobs/view/4479370332 |
| Lumos | Senior Software Engineer — RL Environments | Senior | San Francisco | 11-29 | — | | | https://www.linkedin.com/jobs/view/4479363607 |
| RheoSense | Senior Software Engineer | Senior | San Ramon | 12-04 | — | | | https://www.linkedin.com/jobs/view/4498527396 |
| Atoms | Staff Machine Learning Infrastructure Engi… | Staff | San Francisco | 11-29 | — | | | https://www.linkedin.com/jobs/view/4434698620 |
| LinkedIn | Sr. Staff Software Engineer, AI Infrastruc… | Senior Staff | Sunnyvale | 11-30 | — | | | https://www.linkedin.com/jobs/view/4472043694 |
| Block | Staff Software Engineer, Cards (San Jose listing) | Staff | San Jose | 12-01 | — | | | https://www.linkedin.com/jobs/view/4494876947 |
| Coinbase | Staff Software Engineer, Infrastructure (Datastores) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-infrastructure-datastores/12805038 |
| Coinbase | Staff Software Engineer (Platform - Financial Engineering) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-platform-financial-engineering/12805042 |
| Coinbase | Staff Software Engineer, Security Platform | Staff | Remote-US | 12-02 | — | | | https://builtin.com/job/staff-software-engineer-security-platform/12805046 |
| Coinbase | Staff Software Engineer, TRUST Network | Staff | Remote-US | 12-02 | $218K–$256K (listing) | | | https://builtin.com/job/staff-software-engineer-trust-network/12805045 |
| Coinbase | Staff Software Engineer, AI Developer Productivity | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-ai-developer-productivity/12805033 |
| Coinbase | Staff Software Engineer, Mobile QA | Staff | Remote-US | 12-02 | $218K–$287K (listing) | | | https://builtin.com/job/staff-software-engineer-mobile-qa/12805041 |
| Coinbase | Staff Software Engineer, Native Mobile (second ID) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-native-mobile/12805040 |
| Coinbase | Senior Staff Software Engineer, Native Mobile (second ID) | Senior Staff | Remote-US | 12-02 | $254K–$299K (listing) | | | https://builtin.com/job/senior-staff-software-engineer-native-mobile/12805010 |
| Formation Bio | Senior Software Engineer II, Trial Engine | Senior | San Francisco (NYC/Boston hubs) | 12-05 | $213.5K–$267K total comp (read 12-04) | | seen | https://www.linkedin.com/jobs/view/4498842247 |
| GRAIL | Senior or Staff Software Engineer, Lab Software #5021 | Senior/Staff | Sunnyvale | 12-02 | $136K–$224K (listing) | | seen | https://www.linkedin.com/jobs/view/4496955837 |
| Genentech | Senior Scientific Software Engineer, Analytics and Workflows | Senior | South San Francisco | 12-03 | $142.5K–$264.7K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4490041407 |
| Exelixis | Senior Staff Engineer - AI and Agentic | Senior Staff | Alameda | 12-02 | $213K–$270K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4497289718 |
| Hippocratic AI | AI Engineer (Senior, Staff, Senior Staff, Principal) | Senior–Principal | Menlo Park | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/4408579790 |
| Heartflow | Senior Platform Engineer (Compute Migration) | Senior | San Francisco | 12-04 | $180K–$215K (read 12-04) | | seen | https://www.linkedin.com/jobs/view/4461928969 |
| Quince | Staff Engineer - ML Infra / MLOps | Staff | Palo Alto | 11-30 | $218K–$285K (read 12-04) | | seen | https://www.linkedin.com/jobs/view/4443896774 |
| Rapid7 | Staff Engineer - MLOps & AI Infrastructure | Staff | San Francisco | 11-30 | $233.8K–$316.3K (read 12-04) | | seen | https://www.linkedin.com/jobs/view/4496203185 |
| Grindr | Senior Staff MLOps Engineer | Senior Staff | San Francisco (also Palo Alto ID 4345971912) | 12-01 | — | | seen | https://www.linkedin.com/jobs/view/4345838900 |
| Salesforce | Senior Software Engineer (SMTS), Identity & Access Management | Senior | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4484005104 |
| Salesforce | Senior / Lead / Principal Software Engineer, AI – Qualified | Senior–Principal | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4453604880 |
| Walmart Global Tech | Senior Software Engineer- Backend | Senior | Sunnyvale | 12-01 | $117K–$234K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4416365897 |
| Walmart | Senior Software Engineer | Senior | Sunnyvale | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/4337360703 |
| Walmart Global Tech | Senior/Software Engineer III - Backend, Marketplace | Senior | Sunnyvale | 12-01 | — | | seen | https://www.linkedin.com/jobs/view/4337350291 |
| NVIDIA | Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing | Senior | Santa Clara | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4395470524 |
| NVIDIA | Senior Software Engineer, CUDA Rust Core Libraries | Senior | Santa Clara | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4444059035 |
| NVIDIA | Principal Systems Software Engineer, LPU | Principal | Santa Clara | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4434373750 |
| Robinhood | Senior Software Engineer, Backend | Senior | Menlo Park | 12-03 | — | | seen | https://www.linkedin.com/jobs/view/4414034567 |
| MongoDB | Senior Software Engineer, Atlas Clusters Security | Senior | Palo Alto | 12-01 | $126K–$248K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4481294931 |
| General Motors | Senior Software Engineer, AV Frameworks | Senior | Sunnyvale | 12-04 | $153.2K–$234.1K (read 12-04) | | seen | https://www.linkedin.com/jobs/view/4490584179 |
| General Motors | Staff / Principal Software Engineer, In-Vehicle AI Experiences | Staff/Principal | Mountain View | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/4460797469 |
| Block | Staff Software Engineer, Cards | Staff | Oakland | 12-01 | $263.6K–$395.4K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4494887430 |
| SigNoz | Staff Backend Engineer - Core | Staff | San Francisco | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/4495603176 |
| Signify Technology (recruiter) | Staff Software Engineer | Staff | San Francisco | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/4496946019 |
| Affirm | Staff Software Engineer, Full Stack (App Experience) | Staff | Palo Alto (also San Jose ID 4497570715; Built In 12857606) | 12-04 | $204K–$290K (listing) | | seen | https://www.linkedin.com/jobs/view/4497566851 |
| Jobgether (aggregator) | Staff / Principal Software Engineer Remote (San Francisco Bay Area) | Staff/Principal | Bay Area / remote | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/4495130890 |
| Amazon Web Services (AWS) | Principal Engineer, Amazon (Multiple Locations) | Principal | Sunnyvale | 12-04 | $230.1K–$311.2K (read 12-04) | | seen | https://www.linkedin.com/jobs/view/4455921774 |
| Palo Alto Networks | Sr Principal Software Engineer - ADEM Agent | Principal | Santa Clara | 12-03 | — | | seen | https://www.linkedin.com/jobs/view/4385704560 |
| CoffeeSpace (recruiter) | Staff/Principal Software Engineer | Staff/Principal | San Francisco | 12-04 | $217K–$380K base (read 12-04) | | seen | https://www.linkedin.com/jobs/view/4498840089 |
| Tata Consultancy Services | Senior Site Reliability Engineer, Platform | Senior | San Jose | 12-04 | — | | seen | https://www.linkedin.com/jobs/view/4451920200 |
| ClickHouse | Senior Software Engineer - Cloud Infrastructure | Senior | San Francisco | 11-30 | $150K–$230K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4495992315 |
| Ryan | Senior DevOps Engineer | Senior | San Jose (also SF 4472330703, Walnut Creek 4472323951) | 12-04 | — | | seen | https://www.linkedin.com/jobs/view/4472335560 |
| Anthropic | Staff+ Software Engineer, Internal Tooling Platform | Staff+ | SF / NYC / Seattle | 12-02 | $405K–$625K (read 12-04) | | seen | https://job-boards.greenhouse.io/anthropic/jobs/5499334008 |
| Anthropic | Staff+ Software Engineer, Fleet Observability & Telemetry | Staff+ | SF / NYC / Seattle | 12-02 | $320K–$485K (read 12-04) | | seen | https://job-boards.greenhouse.io/anthropic/jobs/5499340008 |
| Anthropic | Staff+ Software Engineer, Cloud Billing & Cost Attribution | Staff+ | SF / NYC / Seattle | 12-02 | $320K–$485K (read 12-04) | | seen | https://job-boards.greenhouse.io/anthropic/jobs/5499346008 |
| Figure | Senior/Staff Software Engineer, Development Productivity | Senior/Staff | San Jose | 12-03 | $180K–$300K (read 12-03) | | seen | https://job-boards.greenhouse.io/figureai/jobs/4733823006 |
| SF Compute | Senior Software Engineer - Billing | Senior | San Francisco | 12-03 | $220K–$300K (read 12-03) | | seen | https://jobs.ashbyhq.com/sfcompute/d700d817-875e-4152-940f-1132d9883210 |
| Zscaler | Sr Staff Software Engineer- Go/Java (Service Platform & Orchestration) | Senior Staff | Santa Clara | 12-03 | $180K–$225K (read 12-03) | | seen | https://builtin.com/job/sr-staff-software-engineer-go-java-service-platform-orchestration/12810886 |
| CoreWeave | Staff Software Engineer, Full-Stack (Security Products) | Staff | Sunnyvale / New York | 12-02 | $182K–$242K (read 12-03) | | seen | https://builtin.com/job/staff-software-engineer-full-stack-security-products/12802929 |
| Liftoff | Staff Software Engineer, Analytics Platform | Staff | Bay Area (multi-city) | 12-02 | $210K–$260K (listing) | | seen | https://builtin.com/job/staff-software-engineer-analytics-platform/12755303 |
| Snap Inc. | Staff Software Engineer, Android, Level 6 | Staff | Palo Alto / SF (+ others) | 12-02 | $195K–$343K (listing) | | seen | https://builtin.com/job/staff-software-engineer-android-level-6/12755188 |
| Snap Inc. | Staff Software Engineer, Spam and Abuse | Staff | Sunnyvale (+ others) | 11-30 (reposted) | $195K–$343K (listing) | | seen | https://builtin.com/job/staff-software-engineer-spam-and-abuse/11929509 |
| Snap Inc. | Staff Software Engineer, iOS Level 6 (Monetization, Ad Format) | Staff | Sunnyvale (+ LA) | 11-30 | $195K–$343K (listing) | | seen | https://builtin.com/job/staff-software-engineer-ios-level-6-monetization-ad-format/12701016 |
| Coinbase | Staff Software Engineer, Backend - FinHub (Financial & Compliance Control) | Staff | Remote-US | 12-03 | $218K–$257K (listing) | | seen | https://builtin.com/job/staff-software-engineer-backend-finhub-financial-compliance-control/12828714 |
| Coinbase | Staff Software Engineer, Backend - FinHub (Transfers) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | seen | https://builtin.com/job/staff-software-engineer-backend-finhub-transfers/12805032 |
| Coinbase | Senior Staff Software Engineer, Native Mobile | Senior Staff | Remote-US | 12-02 | $254K–$299K (listing) | | seen | https://builtin.com/job/senior-staff-software-engineer-native-mobile/12805012 |
| Coinbase | Staff Software Engineer, Native Mobile | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | seen | https://builtin.com/job/staff-software-engineer-native-mobile/12805039 |
| Coinbase | Staff Software Engineer - Backend (Consumer - Agentic Trading) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | seen | https://builtin.com/job/staff-software-engineer-backend-consumer-agentic-trading/12805030 |
| Coinbase | Staff Software Engineer, Frontend/Mobile (Consumer - Agentic Trading) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | seen | https://builtin.com/job/staff-software-engineer-frontend-mobile-consumer-agentic-trading/12805036 |
| Coinbase | Staff Software Engineer, Developer Infrastructure | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | seen | https://builtin.com/job/staff-software-engineer-developer-infrastructure/12805035 |

**Returned but not listed:**
- No level in the title: Synthires (Member of Technical Staff – ML Infrastructure).
- Outside the area: Isomorphic Labs Staff Agentic Platform (Cambridge, MA). Off-target remote-filter rows: Amazon (Redmond), Wells Fargo (Charlotte, Irving), CVS Health, Sphinx Defense, Cyberobotix, Epsilon, Envision and Fitch.
- Built In rows older than 7 days: Zscaler Sr Staff Full-Stack (10 days) and Zocdoc Staff Care Access Network (12 days).
