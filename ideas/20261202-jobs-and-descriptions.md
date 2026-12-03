# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-02

## Summary

- **Postings listed:** 121 distinct rows. 95 from LinkedIn, 7 from Greenhouse and 19 from Built In. 57 of the 95 LinkedIn rows were already in the 12-01 report (matched by job ID). All Greenhouse and Built In rows are new sources this time.
- **Full descriptions read:** 31, all new today: 18 from LinkedIn `detail`, 6 from Greenhouse `detail` and 7 from Built In `detail`. None were read in the 12-01 report. Skill and experience counts use n=31, so one posting is about 3.2 points. 29 of the 31 published a pay range (Hippocratic AI did not; the AWS Principal range did not appear in the text the tool returned).
- **Sources used:**
  - **LinkedIn guest-search CLI:** 15 queries (last 7 days, 10 results each). Locations were "San Francisco Bay Area", San Jose, South San Francisco. Titles were Senior, Staff and Principal Software Engineer, Senior Backend, Senior Platform, Staff Infrastructure, Senior ML, Senior AI and Staff AI Engineer, plus one bioinformatics query. Several queries timed out and had to be re-run. Page 2 of the Senior query and the Sunnyvale, Mountain View, Santa Clara and remote-US queries were not run.
  - **Greenhouse CLI:** 2 searches over the curated boards ("senior engineer" and "staff engineer", CA, last 7 days).
  - **Built In CLI:** 3 searches (Senior SWE around San Jose, Staff SWE around San Francisco, Senior SWE remote). Built In has no age filter, so I kept only rows it dated 7 days old or newer.
  - **Not used:** Ashby, Lever, Workday, Levels.fyi, Muse, Remotive, WebSearch/WebFetch.
- **Limits:**
  - **Counts are regex tallies over the description text.** Broad terms are inflated by boilerplate: "security" and "compliance" match EEO and privacy text, and "evaluation" matches generic wording. "Go" is matched only as a standalone word or "Golang". Differences of 1–2 postings are noise.
  - **The sample is not random.** I picked the 31 descriptions to read: postings not read on 12-01, weighted toward infrastructure, AI and biotech. Four of the 31 are Anthropic roles from Greenhouse, which raises the Staff pay figures.
  - **Remote-US coverage comes only from Built In** (8 remote rows). LinkedIn remote searches were not run today.
- **Headline findings:**
  - APIs and services (71%), observability and monitoring (68%), Python (61%) and Kubernetes (58%) lead the concrete skills. A named public cloud (AWS, GCP or Azure) appears in 42%, and AWS is in every one of those.
  - Agent or agentic work is mentioned in 13 of 31 (42%). 9 postings (29%) expect engineers to use AI-assisted development tools. Claude Code is named in 3 non-Anthropic postings (Scale AI, NVIDIA, Revolution Medicines), and MCP in 3 (CrowdStrike, Scale AI, NVIDIA).
  - Median midpoint of posted ranges: Senior about $214K (n=12), Staff about $261K (n=14; about $238K without the 4 Anthropic roles).

## Change since last report (2026-12-01)

- The 12-01 report listed 96 rows and read 30 LinkedIn descriptions. Today lists 121 rows and reads 31 new descriptions from three sources, so **the comparison is not like-for-like.**

| Signal | 12-01 (n=30) | 12-02 (n=31) |
|---|---|---|
| Python | 57% | 61% |
| Kubernetes | 47% | 58% |
| Observability / monitoring | 50% | 68% |
| AWS named | 53% | 42% |
| Distributed systems | 63% | 42% |
| Go | 43% | 35% |
| Java | 33% | 23% |
| Terraform / IaC | 30% | 39% |
| Agents / agentic | 33% | 42% |
| MCP named | 10% | 10% |
| Claude named (excluding Anthropic's own postings) | 3 postings | 4 postings |

- **Stable:** the same core of Python, Kubernetes, observability, cloud and Go. Agent mentions sit at roughly a third to two-fifths of postings.
- **New this time:**
  - Biotech infrastructure roles naming Claude Code (Revolution Medicines) and GxP lab software (GRAIL, posted 12-02).
  - An Anthropic Staff Forward Deployed Engineer role for life sciences.
  - AI-assisted development listed as an expectation, not a perk (GRAIL, Taskrabbit, Robinhood, GM, Gusto).
  - More GPU and inference infrastructure roles (Cerebras, Groq, SpaceX, Quince).
- **Genentech's Lab Automation role reappeared under a new LinkedIn ID** (4487715034, dated 11-26). The 12-01 report had 4487053912.

## Top 20 technical skills (n=31)

Counts are postings with at least one mention, required or preferred.

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | APIs / microservices / gRPC / REST | 22 | 71% |
| 2 | Observability / monitoring / SLOs | 21 | 68% |
| 3 | Python | 19 | 61% |
| 4 | Kubernetes (incl. EKS/GKE) | 18 | 58% |
| 5 | Docker / containers | 14 | 45% |
| 6 | AWS (and any public cloud named) | 13 | 42% |
| 7 | Distributed systems | 13 | 42% |
| 8 | Agents / agentic AI | 13 | 42% |
| 9 | CI/CD | 13 | 42% |
| 10 | Terraform / IaC | 12 | 39% |
| 11 | Go / Golang | 11 | 35% |
| 12 | Machine learning (named) | 11 | 35% |
| 13 | AI-assisted development tools (Claude Code, Copilot, Cursor, "AI-assisted") expected | 9 | 29% |
| 14 | SQL / Postgres / MySQL | 8 | 26% |
| 15 | GCP | 8 | 26% |
| 16 | Java | 7 | 23% |
| 17 | Azure | 7 | 23% |
| 18 | TypeScript | 7 | 23% |
| 19 | LLM (named) | 6 | 19% |
| 20 | GPU / accelerators | 6 | 19% |

Next: C++ (4), Kafka (4), Rust (3), MCP (3), RAG (3), Spark (3), Airflow (2), React (2), Databricks (1). "Evals/evaluation" matched 11 postings, but most of those are generic wording, so it is left out of the table.

## Top 10 experience requirements (n=31)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Stated minimum years of experience (5 to 15) | 23 | 74% |
| 2 | Cross-functional work / stakeholders | 22 | 71% |
| 3 | Observability and production reliability | 21 | 68% |
| 4 | Mentoring other engineers | 19 | 61% |
| 5 | System design / architecture | 19 | 61% |
| 6 | Technical direction / leadership / influence | 17 | 55% |
| 7 | Bachelor's degree or equivalent experience | 16 | 52% |
| 8 | On-call / incident response | 15 | 48% |
| 9 | Healthcare or life-sciences domain (GRAIL, Revolution Medicines, Anthropic FDE, Notable, Rad AI, Hippocratic AI, Doximity) | 7 | 23% |
| 10 | Regulated environment named: GxP, HIPAA, SOC 2 or FedRAMP (GRAIL, Scale AI, Rad AI) | 3 | 10% |

## Senior vs Staff vs Principal

Minimum years are the smallest main "N+ years" figure each posting stated. Pay midpoints are the midpoint of the full posted range.

| Level | Read | Min years (median) | Min years (range) | Pay midpoint (median) | What the postings emphasise |
|---|---|---|---|---|---|
| Senior | 12 | 6 (n=11) | 5–10 | $214K (n=12) | Building and running services; Python or Go; Kubernetes and cloud; on-call for owned systems |
| Senior/Staff (one posting, levelled at offer) | 2 (GRAIL, Hippocratic AI) | 5 (Hippocratic) | — | GRAIL: Senior $158K, Staff $196.5K | Domain-heavy platforms (lab software, healthcare agents) |
| Staff (incl. Anthropic Staff+ and Groq Staff/Sr Staff) | 14 | 8 (n=9) | 6–15 | $261K (n=14; $238K without Anthropic) | Owning a platform area, setting technical direction, mentoring, cross-team design reviews |
| Senior Staff / Principal / Distinguished | 3 (NVIDIA, GM, AWS) | 8–12 (AWS lists several; NVIDIA 12) | 8–15 | too few: NVIDIA $217.5K–$507K (two levels), GM $189.3K–$365.7K; Groq's Sr Staff tier is $341.4K–$401.6K | Organisation-wide architecture; AI agent platforms (NVIDIA), SaaS and cloud platform (GM) |

- Levels are assigned by the seniority word in the title. Groq (Staff/Sr. Staff) is counted as Staff using its Staff tier; GRAIL and Hippocratic AI are kept separate.
- **Staff vs Senior in practice:** Staff postings use the same tools but add scope. Taskrabbit's Staff Architecture role pairs with teams on platform modernisation. Peregrine and Notable ask for 8+ years of platform ownership. Anthropic's Staff+ roles state $320K–$625K and ask for deep infrastructure experience (the Internal Tooling role says 15+ years).

## Emerging / rising signals

- **AI-assisted development is now a job requirement:**
  - Revolution Medicines Staff Cloud Infrastructure (preferred): "AI-assisted coding tools such as **Claude Code**, OpenAI Codex… for cloud infrastructure, infrastructure-as-code… and agentic engineering."
  - Scale AI Senior Quality SWE, Agentic Applications: "MCP servers and **Claude Code** skills and hooks", plus Claude Agent SDK and LangGraph.
  - NVIDIA Senior Staff AI Agent Platform: "AI agents in production using frameworks like **Claude Code**, Codex, or LangGraph", plus MCP and A2A.
  - GM Senior SWE Virtual Cloud Platform: Copilot, Cursor, Glean and "Claude-based coding workflows".
  - GRAIL, Taskrabbit ("Spec-Driven Development"), Robinhood Developer Infrastructure and Gusto ("AI-assisted on-call support") also list it.
- **MCP and agent protocols:** CrowdStrike ("MCP servers, verification/validation gates"), Scale AI and NVIDIA (MCP, A2A).
- **GPU and inference infrastructure:** Cerebras Inference Cloud, Groq Kubernetes Infrastructure (GroqMetal), SpaceX AI Infrastructure (Starshield), Quince ML Infra/MLOps, Anthropic Fleet Observability.
- **Agent sandboxes and AI platform teams:** Docker Staff Cloud Sandboxes, Sentry Staff AI Platform, Hippocratic AI (healthcare agents).
- **Cost and FinOps:** Anthropic Cloud Billing & Cost Attribution; Revolution Medicines lists cloud financial management.
- **Life sciences meets frontier AI:** Anthropic's Staff FDE, Life Sciences asks for bioinformatics or computational biology background and knowledge of pharma R&D "from discovery through clinical development."

## Salary (postings with a published range, n=29 of 31)

Ranges are as posted. Many span levels or location tiers. Robinhood uses its Zone 1 (Menlo Park) range, Gusto its San Francisco range, and Salesforce its SF Bay Area range.

| Level | n | Median midpoint | Lowest midpoint | Highest midpoint |
|---|---|---|---|---|
| Senior | 12 | $214K | $163.9K (GM Virtual Cloud Platform) | $261.8K (Salesforce SRE, Senior/Lead) |
| Senior/Staff (GRAIL) | 1 | Senior $158K / Staff $196.5K | — | — |
| Staff (incl. Groq Staff tier) | 14 | $261K | $184.5K (Revolution Medicines) | $515K (Anthropic Internal Tooling, Staff+) |
| Staff, excluding Anthropic | 10 | $238K | $184.5K (Revolution Medicines) | $320K (Sentry AI Platform) |
| Senior Staff / Distinguished | 3 | — | $277.5K (GM) | $371.5K (Groq Sr Staff) |

Built In also showed salaries for unread rows (in the table below, marked as the Built In listing figure).

## Fit for Jerry

**Strengths that match demand:** Python (61%), AWS (42%), Terraform/IaC (39%), Docker (45%), AI-assisted and agentic development with Claude Code (29% expect it; 3 postings name Claude Code), and biotech or regulated experience (GxP is named by GRAIL and Scale AI).

**Top skill gaps** (compared with the candidate profile):

1. **Kubernetes (58%):** not in the profile, and now in most infrastructure postings, including both biotech infrastructure roles (GRAIL, Revolution Medicines). The most useful gap to close.
2. **Observability tooling (68%):** no Prometheus, Grafana or OpenTelemetry in the profile.
3. **On-call / SRE practice for high-traffic services (48%):** the profile shows platforms and pipelines, not service ownership with incident response.
4. **Go (35%) and TypeScript/React (23%):** GRAIL asks for React and TypeScript.
5. **Production MCP servers and agent evals:** the profile shows agent building and MCP coursework. Scale AI and NVIDIA want shipped MCP servers and evaluation work.
6. **Staff-level years and scope:** Staff postings want a median of 8+ years of platform ownership.

**Roles to avoid (algorithm-heavy):** NVIDIA CUDA, LPU and cuEquivariance roles; Groq's consensus and scheduling work; ML modelling roles (Airbnb Trust, Uber, Lyft, PlusAI, Zoox Learned Trajectory, Latitude AI); SpaceX Real-Time Storage (C++/Rust storage internals).

**Five best matches from this sample** (all from the 31 descriptions read):

1. **GRAIL, Senior or Staff Software Engineer, Lab Software #5021** (Sunnyvale, $136K–$180K Senior / $169K–$224K Staff, posted 12-02). The closest match: GxP-compliant LIMS and lab workflow platform, NGS, Python, AWS, AI-assisted development, close to home. Gaps: React/TypeScript, Kubernetes; 60% on-site (Tue/Thu required). https://www.linkedin.com/jobs/view/senior-or-staff-software-engineer-lab-software-%235021-at-grail-4496955837
2. **Revolution Medicines, Scientific Computer Engineer, Staff Cloud Infrastructure** (Redwood City HQ, $164K–$205K, 11-26). AWS, Terraform, Docker and Claude Code (preferred) in a biotech. Gaps: Kubernetes in production, SRE, Databricks, FinOps; 8+ years. https://www.linkedin.com/jobs/view/scientific-computer-engineer-staff-cloud-infrastructure-at-revolution-medicines-4478836341
3. **Anthropic, Staff Forward Deployed Engineer, Life Sciences** (San Francisco or NYC, $320K–$405K, 12-01). Asks for bioinformatics or computational biology background, pharma R&D knowledge, Python and daily use of AI coding tools, all of which match. Gaps: Staff-level customer-facing production deployments; SF commute. https://job-boards.greenhouse.io/anthropic/jobs/5495262008
4. **Scale AI, Senior Quality Software Engineer, Agentic Applications** (San Francisco, $216K–$270K, 12-01). Names GxP, Claude Code skills and hooks, MCP servers, Python and AWS. Gaps: the role is quality and test-automation focused; TypeScript; 6+ years. https://job-boards.greenhouse.io/scaleai/jobs/4758377005
5. **Notable, Staff Software Engineer – Cloud Infrastructure and Applications** (San Mateo, 3 days/week in office or remote, $182K–$229K, 12-02). Healthcare AI, AWS, Terraform, Python. Gaps: Kubernetes, networking and DNS, 8+ years. https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-and-applications-at-notable-4386877210

Also worth a look: Genentech Senior SWE – Lab Automation (relisted under a new ID; read on 12-01), Natera Senior Bioinformatics & Genomics Data System Engineer (still listed), NVIDIA Senior Staff AI Agent Platform (Claude Code and MCP, but 12+ years and deep Kubernetes) and Hippocratic AI (healthcare agents, Menlo Park).

## All postings (121)

"Read" marks the 31 postings whose full description I fetched. Salary comes from the description for read rows, and from the Built In listing for unread Built In rows ("BI listing"). Dates are 2026. Built In relative dates ("2 Days Ago") were converted from 12-02.

| Company | Title | Level | Location | Posted | Salary | Read | Link |
|---|---|---|---|---|---|---|---|
| SpaceX Super Intelligence | Sr. Software Engineer, Real-Time Storage | Senior | Palo Alto | 12-02 | $180K–$330K | ✓ | https://www.linkedin.com/jobs/view/sr-software-engineer-real-time-storage-at-spacex-super-intelligence-4497692308 |
| SpaceX | Sr. Software Engineer, AI Infrastructure (Starshield) | Senior | Palo Alto | 12-02 | $165K–$265K | ✓ | https://www.linkedin.com/jobs/view/sr-software-engineer-ai-infrastructure-starshield-at-spacex-4497801087 |
| Cerebras | Senior Backend Engineer, Inference Cloud | Senior | Sunnyvale | 11-27 | $187K–$236.5K | ✓ | https://www.linkedin.com/jobs/view/senior-backend-engineer-inference-cloud-at-cerebras-4467770943 |
| Rad AI | Senior Software Engineer, Infrastructure | Senior | San Francisco | 12-02 | $150K–$224K | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-at-rad-ai-4495132886 |
| Guidewire Software | Senior Software Engineer - Cloud Platform | Senior | San Mateo | 11-26 | $160K–$271K | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-platform-at-guidewire-software-4495268136 |
| Salesforce | Senior/Lead Software Engineer, Site Reliability (Agentforce Operations) | Senior | San Francisco | 11-30 | $178.9K–$344.7K (SF Bay) | ✓ | https://www.linkedin.com/jobs/view/senior-lead-software-engineer-site-reliability-agentforce-operations-at-salesforce-4475076088 |
| Robinhood | Senior Software Engineer, Developer Infrastructure -I5 | Senior | Menlo Park | 12-02 | $196K–$230K (Zone 1) | ✓ (Greenhouse) | https://www.linkedin.com/jobs/view/senior-software-engineer-developer-infrastructure-i5-at-robinhood-4495138128 |
| Scale AI | Senior Quality Software Engineer, Agentic Applications | Senior | San Francisco | 12-01 | $216K–$270K | ✓ | https://job-boards.greenhouse.io/scaleai/jobs/4758377005 |
| Box | Senior Software Engineer, Identity & Security Foundation (ISF) | Senior | Redwood City | 11-30 | $198.5K–$248K | ✓ | https://builtin.com/job/senior-software-engineer-identity-security-foundation-isf/12700958 |
| CrowdStrike | Sr. Software Engineer - Exposure Management (Hybrid, Sunnyvale) | Senior | Sunnyvale | 11-30 | $140K–$220K | ✓ | https://builtin.com/job/sr-software-engineer-exposure-management-hybrid-sunnyvale/12629376 |
| General Motors | Senior Software Engineer - Virtual Cloud Platform | Senior | Mountain View (+ Austin, Warren, Milford) | 11-30 | $129.4K–$198.4K | ✓ | https://builtin.com/job/senior-software-engineer-virtual-cloud-platform/12628027 |
| Doximity | Senior Software Engineer | Senior | San Francisco / remote | 12-01 | $165K–$227K | ✓ | https://builtin.com/job/senior-software-engineer/12752492 |
| GRAIL | Senior or Staff Software Engineer, Lab Software #5021 | Senior/Staff | Sunnyvale | 12-02 | $136K–$180K (Sr) / $169K–$224K (Staff) | ✓ | https://www.linkedin.com/jobs/view/senior-or-staff-software-engineer-lab-software-%235021-at-grail-4496955837 |
| Hippocratic AI | AI Engineer (Senior, Staff, Senior Staff, Principal) | Senior–Principal | Menlo Park | 12-02 | — (not stated) | ✓ | https://www.linkedin.com/jobs/view/ai-engineer-senior-staff-senior-staff-principal-at-hippocratic-ai-4408579790 |
| Peregrine | Staff Software Engineer, Platform | Staff | San Francisco | 11-30 | $240K–$300K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-platform-at-peregrine-4492519894 |
| Notable | Staff Software Engineer - Cloud Infrastructure and Applications | Staff | San Mateo | 12-02 | $182K–$229K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-and-applications-at-notable-4386877210 |
| Revolution Medicines | Scientific Computer Engineer, Staff Cloud Infrastructure | Staff | San Francisco Bay Area (Redwood City HQ) | 11-26 | $164K–$205K | ✓ | https://www.linkedin.com/jobs/view/scientific-computer-engineer-staff-cloud-infrastructure-at-revolution-medicines-4478836341 |
| Quince | Staff Engineer - ML Infra / MLOps | Staff | Palo Alto | 11-30 | $218K–$285K | ✓ | https://www.linkedin.com/jobs/view/staff-engineer-ml-infra-mlops-at-quince-4443896774 |
| Groq | Staff/Sr. Staff Platform Engineer, Kubernetes Infrastructure (GroqMetal) | Staff/Senior Staff | San Francisco Bay Area | 11-26 | $270.4K–$365K (Staff) / $341.4K–$401.6K (Sr Staff) | ✓ | https://www.linkedin.com/jobs/view/staff-sr-staff-platform-engineer-kubernetes-infrastructure-groqmetal-at-groq-4479737458 |
| Sentry | Staff Software Engineer, AI Platform | Staff | San Francisco | 12-02 | $240K–$400K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-ai-platform-at-sentry-4233821944 |
| Docker, Inc | Staff Software Engineer, Cloud Sandboxes (Seattle or SF Bay Area) | Staff | San Francisco | 11-27 | $170.35K–$275.55K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-sandboxes-seattle-or-sf-bay-area-at-docker-inc-4438887041 |
| Liftoff | Staff Software Engineer, Analytics Platform | Staff | Bay Area (multi-city) | 12-02 | $210K–$260K | ✓ | https://builtin.com/job/staff-software-engineer-analytics-platform/12755303 |
| Gusto | Staff Software Engineer, Compliance Intelligence | Staff | San Francisco / New York | 12-01 | $212K–$269K (SF) | ✓ | https://builtin.com/job/staff-software-engineer-compliance-intelligence/12752587 |
| Taskrabbit | Staff Software Engineer - Architecture | Staff | San Francisco / New York | 11-30 | $160K–$235K | ✓ | https://builtin.com/job/staff-software-engineer-architecture/12617383 |
| Anthropic | Staff+ Software Engineer, Fleet Observability & Telemetry | Staff | San Francisco / NYC / Seattle | 12-02 | $320K–$485K | ✓ | https://job-boards.greenhouse.io/anthropic/jobs/5499340008 |
| Anthropic | Staff+ Software Engineer, Cloud Billing & Cost Attribution | Staff | San Francisco / NYC / Seattle | 12-02 | $320K–$485K | ✓ | https://job-boards.greenhouse.io/anthropic/jobs/5499346008 |
| Anthropic | Staff+ Software Engineer, Internal Tooling Platform | Staff | San Francisco / NYC / Seattle | 12-02 | $405K–$625K | ✓ | https://job-boards.greenhouse.io/anthropic/jobs/5499334008 |
| Anthropic | Staff Forward Deployed Engineer, Life Sciences | Staff | San Francisco / NYC | 12-01 | $320K–$405K | ✓ | https://job-boards.greenhouse.io/anthropic/jobs/5495262008 |
| NVIDIA | Senior Staff Software Engineer - AI Agent Platform | Senior Staff | Santa Clara | 11-29 | $217.5K–$416K (L5) / $262.5K–$507K (L6) | ✓ | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-ai-agent-platform-at-nvidia-4479904556 |
| General Motors | Distinguished Engineer / Staff, SaaS & Cloud Platform | Staff/Distinguished | Mountain View | 12-02 | $189.3K–$365.7K | ✓ | https://www.linkedin.com/jobs/view/distinguished-engineer-staff-saas-cloud-platform-at-general-motors-4497859338 |
| Amazon Web Services (AWS) | Principal Software Engineer | Principal | Santa Clara | 12-02 | — (not in returned text) | ✓ | https://www.linkedin.com/jobs/view/principal-software-engineer-at-amazon-web-services-aws-4481565650 |
| Salesforce | Senior Software Engineer (SMTS), Identity & Access Management - Device Trust | Senior | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-smts-identity-access-management-device-trust-at-salesforce-4484005104 |
| Salesforce | Senior Software Engineer (SMTS), Internal Developer Platform | Senior | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-smts-internal-developer-platform-at-salesforce-4489498424 |
| Salesforce | Sr. Software Engineer, DNS and Cloud Infrastructure | Senior | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/sr-software-engineer-dns-and-cloud-infrastructure-at-salesforce-4489155051 |
| Walmart Global Tech | Senior Software Engineer- Backend | Senior | Sunnyvale | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-walmart-global-tech-4416365897 |
| Walmart Global Tech | Senior/Software Engineer III - Backend, Marketplace | Senior | Sunnyvale | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-iii-backend-marketplace-at-walmart-global-tech-4337350291 |
| Walmart | Senior Software Engineer | Senior | Sunnyvale | 12-02 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-at-walmart-4337360703 |
| NVIDIA | Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing | Senior | Santa Clara | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-umd-graphs-and-gpu-sharing-at-nvidia-4395470524 |
| NVIDIA | Senior Software Engineer, CUDA Python Core Libraries | Senior | Santa Clara | 11-26 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-python-core-libraries-at-nvidia-4494993572 |
| NVIDIA | Senior Software Engineer — cuEquivariance | Senior | Santa Clara | 12-02 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-cuequivariance-at-nvidia-4417504875 |
| NVIDIA | Senior Machine Learning Engineer, Prediction - Autonomous Driving | Senior | Santa Clara | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-prediction-autonomous-driving-at-nvidia-4479646339 |
| NVIDIA | Senior Machine Learning Engineer, Accelerated Apache Spark | Senior | Santa Clara | 11-26 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-accelerated-apache-spark-at-nvidia-4460680708 |
| NVIDIA | Senior Perception AI Engineer - Autonomous Vehicles | Senior | Santa Clara | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-perception-ai-engineer-autonomous-vehicles-at-nvidia-4489427313 |
| MongoDB | Senior Software Engineer, Atlas Clusters Security | Senior | Palo Alto | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-atlas-clusters-security-at-mongodb-4481294931 |
| General Motors | Senior Backend Software Engineer - Commercial Software | Senior | Sunnyvale | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-backend-software-engineer-commercial-software-at-general-motors-4471624142 |
| General Motors | Senior Platform Engineer – AV Cloud Engineering | Senior | Sunnyvale | 11-26 | — | | https://www.linkedin.com/jobs/view/senior-platform-engineer-%E2%80%93-av-cloud-engineering-at-general-motors-4384380620 |
| Tesla | Sr. Software Engineer, Identity & Zero Trust Platform | Senior | Palo Alto | 12-02 | — | | https://www.linkedin.com/jobs/view/sr-software-engineer-identity-zero-trust-platform-at-tesla-4497256557 |
| Robinhood | Senior Backend Engineer, Growth | Senior | Menlo Park | 11-27 | — | | https://www.linkedin.com/jobs/view/senior-backend-engineer-growth-at-robinhood-4485866597 |
| Skyrocket Ventures | Sr. Backend Software Engineer - Hypergrowth Conversational AI Startup | Senior | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/sr-backend-software-engineer-hypergrowth-conversational-ai-startup-at-skyrocket-ventures-4489262494 |
| Taskrabbit | Sr. Backend Engineer - Commerce | Senior | San Francisco Bay Area | 11-30 | — | | https://www.linkedin.com/jobs/view/sr-backend-engineer-commerce-at-taskrabbit-4491748055 |
| Rippling | Senior Software Engineer, Backend - Financial Product | Senior | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-financial-product-at-rippling-4463338514 |
| Moody's Corporation | Backend - Senior Software Engineer | Senior | Newark, CA | 11-28 | — | | https://www.linkedin.com/jobs/view/backend-senior-software-engineer-at-moody-s-corporation-4459600433 |
| ClickHouse | Senior Software Engineer - Cloud Infrastructure | Senior | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-infrastructure-at-clickhouse-4495992315 |
| ClickHouse | Senior Software Engineer - Cloud Operator | Senior | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-operator-at-clickhouse-4496671451 |
| Ripple | Senior Software Engineer, RippleX (Platform) | Senior | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-ripplex-platform-at-ripple-4453588406 |
| Affirm | Senior Software Engineer, Fullstack (Capital Orchestration) | Senior | Palo Alto | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-fullstack-capital-orchestration-at-affirm-4496656703 |
| Affirm | Senior Software Engineer, Fullstack (Capital Orchestration) | Senior | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-fullstack-capital-orchestration-at-affirm-4496666349 |
| Uber | Sr Software Engineer, MLE - AV Labs | Senior | Sunnyvale | 11-30 | — | | https://www.linkedin.com/jobs/view/sr-software-engineer-mle-av-labs-at-uber-4450688320 |
| Uber | Sr Machine Learning Engineer- Delivery Marketplace | Senior | Sunnyvale | 11-30 | — | | https://www.linkedin.com/jobs/view/sr-machine-learning-engineer-delivery-marketplace-at-uber-4496539849 |
| Airbnb | Senior Machine Learning Engineer, Trust | Senior | San Francisco | 12-02 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-trust-at-airbnb-4471842229 |
| Lyft | Senior Machine Learning Engineer, Recommendations | Senior | San Francisco County | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-recommendations-at-lyft-4376106619 |
| MrBeast | Senior Machine Learning Engineer | Senior | San Mateo | 12-02 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-at-mrbeast-4497819697 |
| Iterable | Senior Machine Learning Engineer, Nova Intelligence | Senior | San Francisco | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-nova-intelligence-at-iterable-4488461277 |
| Avathon | Senior AI Engineer | Senior | Pleasanton | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-ai-engineer-at-avathon-4368396986 |
| Reevo | Builder - Senior Software Engineer, AI | Senior | Santa Clara | 11-26 | — | | https://www.linkedin.com/jobs/view/builder-senior-software-engineer-ai-at-reevo-4450568423 |
| Abby Care | Senior Applied AI Engineer | Senior | San Francisco | 11-26 | — | | https://www.linkedin.com/jobs/view/senior-applied-ai-engineer-at-abby-care-4478840625 |
| Cerence AI | Sr. Software Engineer – Robot Applications & Voice AI | Senior | San Francisco Bay Area | 11-30 | — | | https://www.linkedin.com/jobs/view/sr-software-engineer-%E2%80%93-robot-applications-voice-ai-at-cerence-ai-4486262052 |
| Cohere | Senior Member of Technical Staff, Multimodal AI | Senior | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/senior-member-of-technical-staff-multimodal-ai-at-cohere-4088517379 |
| Genentech | Senior Software Engineer - Lab Automation (new ID) | Senior | South San Francisco | 11-26 | — (read 12-01: $142.5K–$264.7K) | | https://www.linkedin.com/jobs/view/senior-software-engineer-lab-automation-at-genentech-4487715034 |
| Natera | Senior Bioinformatics & Genomics Data System Engineer | Senior | San Carlos | 11-28 | — (read 12-01: $125.8K–$157.2K) | | https://www.linkedin.com/jobs/view/senior-bioinformatics-genomics-data-system-engineer-at-natera-4482563490 |
| Tempus AI | Senior Data Engineer | Senior | Redwood City | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-data-engineer-at-tempus-ai-4479191370 |
| Latitude AI | Senior Software Engineer - Machine Learning - Learned Autonomy Behavior | Senior | Palo Alto (+ Pittsburgh, Detroit) | 12-02 | — | | https://job-boards.greenhouse.io/latitude/jobs/8439533 |
| Waymo | Senior Android Engineer, Booking | Senior | Mountain View | 11-30 | — | | https://careers.withwaymo.com/jobs?gh_jid=8373925 |
| Box | Senior Software Engineer, Network as a Service (NaaS) | Senior | Redwood City | 11-30 | $199K–$248K (BI listing) | | https://builtin.com/job/senior-software-engineer-network-service-naas/12700959 |
| Toast | Senior Software Engineer | Senior | Remote (US) | 12-01 (reposted) | $159K–$254K (BI listing) | | https://builtin.com/job/senior-software-engineer/11422336 |
| Affirm | Senior Software Engineer, Fullstack (Capital Orchestration) — remote listing | Senior | Remote (US) | 11-30 | $173K–$255K (BI listing) | | https://builtin.com/job/senior-software-engineer-fullstack-capital-orchestration/12687139 |
| Affirm | Senior Software Engineer, Backend (Trust Infra) | Senior | Remote (US) | 11-26 | $173K–$255K (BI listing) | | https://builtin.com/job/senior-software-engineer-backend-trust-infra/12550044 |
| Vetcove | Senior Software Engineer | Senior | Remote (US) | 11-30 | $115K–$180K (BI listing) | | https://builtin.com/job/senior-software-engineer/12620900 |
| Forward Financing | Senior Software Engineer, Security | Senior | Remote (US) | 11-25 | $150K–$170K (BI listing) | | https://builtin.com/job/senior-software-engineer-security/12486550 |
| Cohere | Senior/Staff Software Engineer (Back-End), Inference | Senior/Staff | San Francisco | 11-27 | — | | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-back-end-inference-at-cohere-4479143360 |
| Cohere | Senior/Staff Software Engineer (Back-End), Inference | Senior/Staff | San Francisco | 11-27 | — | | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-back-end-inference-at-cohere-4479127810 |
| Zoox | Senior/Staff Software Engineer - Ride and Fleet Services | Senior/Staff | Foster City | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-ride-and-fleet-services-at-zoox-4361235241 |
| Zoox | Senior / Staff Software Engineer - Learned Trajectory Machine Learning Engineer | Senior/Staff | Foster City | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-learned-trajectory-machine-learning-engineer-at-zoox-4463694585 |
| PlusAI | Senior/Staff Machine Learning Engineer, Motion Planning | Senior/Staff | Santa Clara | 11-26 | — | | https://www.linkedin.com/jobs/view/senior-staff-machine-learning-engineer-motion-planning-at-plusai-4459594273 |
| Zipline | Senior/Staff Cloud Infrastructure Engineer | Senior/Staff | South San Francisco | 12-01 | — (read 12-01: $258K) | | https://www.linkedin.com/jobs/view/senior-staff-cloud-infrastructure-engineer-at-zipline-4489172692 |
| Block | Staff Software Engineer, Cards | Staff | Oakland | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-cards-at-block-4494887430 |
| Block | Staff Software Engineer, Cards | Staff | San Jose | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-cards-at-block-4494876947 |
| Affirm | Staff Software Engineer, Backend (Order Platform) | Staff | Palo Alto | 11-27 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-order-platform-at-affirm-4451444113 |
| Affirm | Staff Software Engineer, Backend (Order Platform) | Staff | San Francisco | 11-27 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-order-platform-at-affirm-4451435189 |
| SigNoz | Staff Backend Engineer - Core | Staff | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/staff-backend-engineer-core-at-signoz-4495603176 |
| Cohesity | Staff Software Engineer | Staff | Santa Clara | 12-02 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-at-cohesity-4488613799 |
| Cohesity | Sr Staff Software Engineer | Senior Staff | Santa Clara | 11-29 | — | | https://www.linkedin.com/jobs/view/sr-staff-software-engineer-at-cohesity-4463161097 |
| Signify Technology (recruiter) | Staff Software Engineer | Staff | San Francisco | 12-02 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-at-signify-technology-4496946019 |
| EliseAI | Staff Software Engineer | Staff | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-at-eliseai-4491797360 |
| Attentive | Staff Software Engineer, Shopper Data Platform | Staff | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-shopper-data-platform-at-attentive-4454566614 |
| Sentry | Staff Software Engineer, Platform & Infrastructure | Staff | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-platform-infrastructure-at-sentry-4480536333 |
| Rippling | Staff Software Engineer - Cloud Infrastructure | Staff | San Francisco | 11-28 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-at-rippling-4480568310 |
| Rippling | Staff Machine Learning Engineer - AI Cloud | Staff | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-ai-cloud-at-rippling-4497237534 |
| Rivian | Staff Software Engineer, Cloud Infrastructure, Autonomy | Staff | Palo Alto | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-autonomy-at-rivian-4369181179 |
| Rivian | Staff AI Engineer, Enterprise Applied AI | Staff | Palo Alto | 11-29 | — | | https://www.linkedin.com/jobs/view/staff-ai-engineer-enterprise-applied-ai-at-rivian-4325514316 |
| Rapid7 | Staff AI Engineer | Staff | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/staff-ai-engineer-at-rapid7-4495983945 |
| Niantic Spatial | Staff Engineer - Robot Learning, Embodied AI | Staff | San Francisco | 11-28 | — | | https://www.linkedin.com/jobs/view/staff-engineer-robot-learning-embodied-ai-at-niantic-spatial-inc-4475054896 |
| Grindr | Staff ML Engineer | Staff | Palo Alto | 11-26 | — | | https://www.linkedin.com/jobs/view/staff-ml-engineer-at-grindr-4205333962 |
| Grindr | Staff ML Engineer | Staff | San Francisco | 11-27 | — | | https://www.linkedin.com/jobs/view/staff-ml-engineer-at-grindr-4205335950 |
| Pinterest | Staff Machine Learning Engineer, Shopping Ads | Staff | San Francisco | 11-26 | — | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-shopping-ads-at-pinterest-4470493061 |
| Snap Inc. | Staff Software Engineer, Android, Level 6 | Staff | Palo Alto / SF (+ NY, Bellevue, LA) | 12-02 | $195K–$343K (BI listing) | | https://builtin.com/job/staff-software-engineer-android-level-6/12755188 |
| Nourish | Staff Software Engineer | Staff | San Francisco | 11-29 | — | | https://builtin.com/job/staff-software-engineer/12606247 |
| Cohere Health | Staff Software Engineer | Staff | Remote (US) | 12-01 (reposted) | $185K–$225K (BI listing) | | https://builtin.com/job/staff-software-engineer-payment-solutions/10712089 |
| Toast | Staff Software Engineer, Orders | Staff | Remote (US) | 11-30 (reposted) | $193K–$309K (BI listing) | | https://builtin.com/job/staff-software-engineer-orders/11927593 |
| Vetcove | Staff Software Engineer | Staff | Remote (US) | 11-30 | $170K–$230K (BI listing) | | https://builtin.com/job/staff-software-engineer/12620906 |
| Liftoff | Staff Software Engineer, Bid Shading | Staff | Remote (US) | 11-25 | $225K–$290K (BI listing) | | https://builtin.com/job/staff-software-engineer-bid-shading-team/12512988 |
| General Motors | Staff / Principal Software Engineer, In-Vehicle AI Experiences | Staff/Principal | Mountain View | 11-29 | — | | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-in-vehicle-ai-experiences-at-general-motors-4460797469 |
| Jobgether (aggregator) | Staff / Principal Software Engineer Remote (San Francisco Bay Area) | Staff/Principal | San Francisco Bay Area (remote) | 12-02 | — | | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-remote-san-francisco-bay-area-at-jobgether-4495130890 |
| Docker, Inc | Principal Software Engineer, AI Tools and Security (Seattle or SF Bay Area) | Principal | San Francisco | 11-27 | — | | https://www.linkedin.com/jobs/view/principal-software-engineer-ai-tools-and-security-seattle-or-sf-bay-area-at-docker-inc-4455353964 |
| Salesforce | Senior / Lead / Principal Software Engineer, AI – Qualified | Senior–Principal | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-lead-principal-software-engineer-ai-%E2%80%93-qualified-at-salesforce-4453604880 |
| Walmart Global Tech | (USA) Principal Software Engineer | Principal | Sunnyvale | 11-26 | — | | https://www.linkedin.com/jobs/view/usa-principal-software-engineer-at-walmart-global-tech-4485548871 |
| NVIDIA | Principal System Software Engineer - CUDA Driver | Principal | Santa Clara | 11-27 | — | | https://www.linkedin.com/jobs/view/principal-system-software-engineer-cuda-driver-at-nvidia-4478823279 |
| NVIDIA | Principal Systems Software Engineer, LPU | Principal | Santa Clara | 11-30 | — | | https://www.linkedin.com/jobs/view/principal-systems-software-engineer-lpu-at-nvidia-4434373750 |
| Oracle | Senior Principal Software Engineer, Core Infrastructure | Principal (Senior Principal) | Santa Clara | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-principal-software-engineer-core-infrastructure-at-oracle-4487434156 |
| Intuitive Machines | Principal Flight Software Engineer | Principal | Palo Alto | 11-26 | — | | https://www.linkedin.com/jobs/view/principal-flight-software-engineer-at-intuitive-machines-4487568445 |
| insitro | Full Stack Software Engineer, Lab Platform (LIMS) | Unspecified | South San Francisco | 11-26 | — (read 12-01: $139K–$178K) | | https://www.linkedin.com/jobs/view/full-stack-software-engineer-lab-platform-lims-at-insitro-4468507766 |
