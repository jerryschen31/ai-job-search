# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-04

## Summary

- **Postings listed:** 115 distinct rows from 5 sources (LinkedIn, Greenhouse, Ashby, Lever, Built In). 69 were not in the 12-03 report. 46 were in it (marked "seen"); they came back in today's searches, so they are still open.
- **Full descriptions read:** 28, and none of them was read in the 12-03 report. Counts use n=28, so one posting is about 3.6 points.
  - By source: 23 LinkedIn `detail`, 3 Greenhouse `detail` (Anthropic) and 2 Built In `detail` (Box, CoreWeave).
  - Pay: 27 of 28 published a range. GridCARE, posted by a recruiter, did not.
- **Sources used:**
  - **LinkedIn guest-search CLI:** 11 queries, last 7 days, 10 results each.
    - **City searches did not help.** Cupertino, Redwood City and San Mateo returned the same Bay Area results, so I switched to keyword searches.
    - **Keywords:** Senior and Staff (page 2), Principal, infra/Terraform, ML infrastructure, staff agentic AI, bioinformatics, and remote-US Python/AWS.
  - **Greenhouse CLI:** 2 searches (Senior and Staff, CA, last 7 days). **Ashby:** 1. **Lever:** 1. Ashby and Lever returned only rows already in the 12-03 report.
  - **Built In CLI:** 2 searches (Senior SWE San Francisco; Staff SWE San Jose). Built In has no age filter, so I kept only rows posted in the last 7 days. Its relative dates were converted from 12-04 ("Yesterday" = 12-03).
  - **Not used:** Workday (it returned nothing useful on 12-03), Levels.fyi, Muse, Remotive and WebSearch/WebFetch.
- **Method change:** today I tagged skills by hand for each posting instead of using regex tallies (the method up to 12-03). Broad categories therefore come out lower, especially observability and collaboration. Compare with earlier reports carefully (see the next section).
- **The sample is not random.** I chose which 28 descriptions to read, weighted toward Staff+, AI/agent infrastructure, ML infrastructure and biotech/medtech. 13 of the 28 are Staff or Staff/Senior Staff.
- **Headline findings:**
  - **Skills:** distributed systems (57%) and Python (54%) lead. Kubernetes and observability are next (36% each), then AWS (32%).
  - **Agent infrastructure is now its own job family.** Examples: sandboxed code execution and agent identity (Cohere), agentic "software factories" that land PRs (Salesforce/Slack), and model routing by cost and latency (LeanData, Cohere).
  - **"Evals as the release gate"** is stated outright by Rapid7, in both of its postings. LeanData: "we are going to ask how you made sure the systems you built work."
  - **Senior pay:** the median midpoint is about $213K (n=9).
  - **Staff pay:** the median midpoint is about $252K (n=11). Excluding Anthropic's three Staff+ roles ($320K–$625K) it is about $245K.

## Change since last report (2026-12-03)

| Signal | 12-02 (n=31) | 12-03 (n=28) | 12-04 (n=28, hand-tagged) |
|---|---|---|---|
| Python | 61% | 57% | 54% |
| Java | 23% | 46% | 7% |
| Go | 35% | 46% | 29% |
| Kubernetes | 58% | 36% | 36% |
| Observability / monitoring | 68% | 71% | 36%* |
| AWS named | 42% | 39% | 32% |
| Terraform / IaC | 39% | 25% | 21% |
| Agents / agentic | 42% | 36% | 25% |
| AI coding tools expected | 29% | 36% | 21% |
| MCP named | 10% | 11% | 4% (1: Salesforce) |
| Claude Code named (excluding Anthropic) | 3 postings | 1 posting | 0. "Claude" is named by GridCARE (an AI-tools list) and Salesforce ("Anthropic Claude Tool Use") |

\* Most of the drop in observability comes from the method change. The regex counted any "monitoring" mention; today a posting counts only if it asks for monitoring, observability or SLO work.

- **Java's fall from 46% to 7% reflects the sample, not the market.** On 12-03 I read Walmart, GM, Zscaler, Oracle and Intuit backend roles. Today's sample is mostly AI/ML infrastructure and Staff platform roles (Python, Go, Kubernetes).
- **New today:**
  - Anthropic, three Staff+ infrastructure roles: Internal Tooling, Fleet Observability, and Cloud Billing.
  - Natera, a bioinformatics data-systems role (Python, AWS Batch/HealthOmics, CLIA).
  - Formation Bio, an agentic, GxP clinical-trial engineering role.
  - Rivian, an enterprise applied AI role that includes championing AI adoption.
  - Salesforce/Slack, Agentic Operations.
  - Cohere, Agent Infrastructure.
  - LeanData, Staff Agentic AI in Santa Clara.
  - Rapid7: Staff AI and Staff MLOps.
  - Others: Quince, Uber ML Infra, Heartflow, Verkada, Okta, Addepar and Gusto.
- **Still open (in today's results):**
  - Biotech: Genentech Senior Scientific SWE and GRAIL Lab Software. Exelixis Senior Staff AI & Agentic now also appears under a second LinkedIn ID.
  - Agentic AI: Palo Alto Networks Sr/Staff AI and Hippocratic AI.
  - Others: Figure Development Productivity, the Coinbase remote wave and the NVIDIA CUDA roles.

## Top 20 technical skills (n=28)

Counts are postings that ask for the skill, required or preferred.

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Distributed systems | 16 | 57% |
| 2 | Python | 15 | 54% |
| 3 | Kubernetes / EKS | 10 | 36% |
| 4 | Observability / monitoring / SLOs (Prometheus/Grafana named by 2: Anthropic Fleet, Rapid7 MLOps) | 10 | 36% |
| 5 | AWS | 9 | 32% |
| 6 | Go | 8 | 29% |
| 7 | CI/CD | 8 | 29% |
| 8 | GCP, including BigQuery | 7 | 25% |
| 9 | LLMs (named) | 7 | 25% |
| 10 | Agents / agentic systems | 7 | 25% |
| 11 | Machine learning / MLOps (named) | 7 | 25% |
| 12 | Docker / containers | 7 | 25% |
| 13 | C / C++ | 6 | 21% |
| 14 | Terraform / IaC | 6 | 21% |
| 15 | AI coding tools expected in daily work (Formation, Zscaler, CoffeeSpace, Box, GridCARE, Gusto) | 6 | 21% |
| 16 | GPU / accelerators | 6 | 21% |
| 17 | Security / identity / cryptography | 6 | 21% |
| 18 | RAG / retrieval / vector search | 5 | 18% |
| 19 | LLM evals | 5 | 18% |
| 20 | SQL / relational DBs; TypeScript/React; APIs and event-driven design (tied) | 5 each | 18% |

**Next:**
- PyTorch: 4.
- Kafka: 3.
- Ray, Kubeflow, Argo or Airflow: 3.
- Guardrails: 3.
- Multi-cloud: 3.
- Linux: 3.
- Java, Rust, Ruby/Rails, Azure, Bazel and vLLM/SGLang: 2 each.
- MCP: 1.

## Top 10 experience requirements (n=28)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Cross-functional work / stakeholders (broad) | 27 | 96% |
| 2 | Stated minimum years (4 to 15) | 24 | 86% |
| 3 | System design / architecture ownership | 23 | 82% |
| 4 | Degree named. Natera spells out 6 years with a BS, 3 with an MS or 2 with a PhD | 16 | 57% |
| 5 | Mentoring engineers | 15 | 54% |
| 6 | Technical direction / roadmap / influence across teams | 13 | 46% |
| 7 | Regulated, audit or compliance context: CLIA/FDA (Natera), GxP/21 CFR Part 11 (Formation), SOC 2/FedRAMP (Rapid7 MLOps), financial audit controls (Anthropic Billing, Gusto, Anthropic Internal Tooling), AI governance (Rivian), audit logging (Okta), compliance revocation SLAs (Addepar) | 9 | 32% |
| 8 | On-call / incident response | 6 | 21% |
| 9 | Proven daily use of AI coding tools. Box also wants you to "share prompt patterns, workflows, and review practices" | 6 | 21% |
| 10 | Shipped production LLM or agent systems. LeanData asks for 2+ years, Rapid7 for 2+ years, Salesforce for multi-agent work | 5 | 18% |
| — | Healthcare / life-sciences domain (Natera, Formation, Heartflow, NVIDIA BioNeMo) | 4 | 14% |

## Senior vs Staff vs Principal

| Level | Read | Min years (median) | Min years (range) | Pay midpoint (median) | What the postings emphasise |
|---|---|---|---|---|---|
| Senior | 9 | 7 | 5–8 (Natera: PhD + 2) | $213K (n=9) | Owning a service or platform area end to end; hands-on coding; migrations (Heartflow, CoreWeave); domain depth such as genomics, IPC or desktop |
| Senior/Staff | 1 (GridCARE) | not stated | — | — (no range) | "Calibrate the final level and scope to the individual" |
| Staff | 11 | 8 (n=9) | 4 (LeanData) – 15+ preferred (Anthropic Internal Tooling) | $252K (n=11); $245K excluding Anthropic | Technical strategy for an area, platform architecture, mentoring, influencing other teams (Okta, Gusto); for AI roles, evals and guardrails |
| Staff/Senior Staff (one posting) | 2 (Rivian, Cohere) | Rivian 8 for Staff, 12 for Senior Staff | — | $232K / $300K | Company-wide standards for AI, governance, reuse across groups |
| Senior Staff / Principal | 5 (Zscaler, AWS, NVIDIA, CoffeeSpace, Salesforce) | 10 | 8–15 | $291K (n=5) | Org-wide architecture, "most senior ICs" (AWS), setting patterns other teams adopt (Salesforce, CoffeeSpace), deep specialisation (NVIDIA BGP/EVPN at 15 years) |

- **Level is read from the title.** Anthropic's Staff+ ranges ($320K–$625K) pull the Staff median up.
- **NVIDIA ranges are very wide:** MD Simulation spans two levels (L4 $187.5K–$364K, L5 $232.5K–$442K), and Principal Networking is $285K–$546K.

## Emerging / rising signals

- **Agentic "software factories" for engineering:**
  - **Salesforce/Slack PMTS, Agentic Operations:** "agent-driven pipelines that open, review, test, and land changes at scale". It also lists human-in-the-loop approval gates, durable execution and automated rollback.
  - The same posting names "Anthropic Claude Tool Use, OpenAI function calling, Model Context Protocol/MCP, LangGraph" and cost governance on "token budgets".
- **Agent infrastructure as a platform:**
  - **Cohere, Agent Infrastructure:** "secure execution environments for agent-generated code" (gVisor, Firecracker, Kata, WASM), identity and trust boundaries for agents, and rate limits and quotas for long-running agent workflows.
  - **Rapid7 MLOps** wants experience "supporting agentic AI workloads, including sandboxed execution and long-running workflows."
- **Evals that gate releases:**
  - **Rapid7 (both postings):** "Establish evals as the release gate" and "no model reaches production without passing quality and safety checks."
  - **LeanData (Santa Clara):** "any engineer can tell a coding agent to build things… we are going to ask how you made sure the systems you built work."
  - **Rivian:** "rigorous evaluation, guardrails, and monitoring."
- **Model routing:** LeanData asks for a "model-agnostic abstraction with routing by task, cost, and latency"; Cohere also lists model routing.
- **Agentic AI in regulated life sciences:**
  - **Formation Bio:** "the companies that figure out how to run AI inside those constraints [GxP, 21 CFR Part 11], rather than around them, will develop drugs faster." The role wants agents with "provenance, audit trails, and human review."
  - This continues the 12-03 signals from Exelixis and Genentech.
- **AI fleet cost and telemetry:**
  - **Anthropic** has two Staff+ roles on fleet occupancy and cloud-billing reconciliation; both use Python and BigQuery.
  - Rapid7 (GPU FinOps and chargeback) and Quince (GPU utilisation cost curve) ask for related work.
- **AI adoption written into job requirements:**
  - Box: "share prompt patterns, workflows, and review practices that make AI adoption safer."
  - Rivian: "Champion AI literacy, enablement, and adoption."
  - Gusto: "AI is a fundamental part of how work gets done."
  - Zscaler makes "active exploration of AI tools" a *minimum* qualification for a C systems role.
- **Counter-signal:** Rivian forbids generative-AI tools during live interviews.
- **LLM serving stack:** vLLM, SGLang and TensorRT-LLM are named by both Rapid7 postings.

## Salary (postings with a published range, n=27 of 28)

| Level | n | Median midpoint | Lowest midpoint | Highest midpoint |
|---|---|---|---|---|
| Senior | 9 | $213K | $141.5K (Natera, $125.8K–$157.2K) | $314.8K (NVIDIA MD Sim, L4–L5 $187.5K–$442K) |
| Staff | 11 | $251.5K | $180K (LeanData base, $160K–$200K) | $515K (Anthropic Internal Tooling, $405K–$625K) |
| Staff/Senior Staff | 2 | — | $232.3K (Rivian) | $300K (Cohere) |
| Senior Staff / Principal | 5 | $291.2K | $202.5K (Zscaler, $180K–$225K) | $415.5K (NVIDIA Principal Networking) |

- **Biotech and medtech pay below big tech again:**
  - Natera Senior: $125.8K–$157.2K base.
  - Heartflow Senior: $180K–$215K.
  - Formation Bio Senior II: $213.5K–$267K total comp.
  - For comparison: Uber Senior $202K–$224K base; Box Senior $198.5K–$248K.
- **Ranges mix base, OTE and total comp.**
  - Formation's range is total comp and Verkada's is OTE.
  - Most others are base only, plus equity.
  - Built In listing salaries for rows I did not read are in the table, marked "listing".

## Fit for Jerry

**Where today's demand matches the profile:**
- Python (54%), AWS (32%), Docker (25%) and Terraform (21%).
- Agents and LLMs (25% each), backed by Claude Code agent-building practice and RAG/agentic coursework.
- The regulated or audit context (32%), especially GxP/CLIA in Natera and Formation Bio.
- AI adoption leadership: Rivian, Box and Gusto, matching the AI Champion work (training about 100 employees).
- Cross-functional leadership (96%).

**Top skill gaps:**
1. **Distributed systems at scale (57%).** Most Staff roles want years of operating high-traffic services. The profile is strongest in data and genomics pipelines, which is relevant but not the same.
2. **Kubernetes (36%; 36–58% over the last three reports).** It is the most persistent infrastructure gap. Heartflow, Quince, Rapid7 MLOps and Salesforce all want EKS depth.
3. **A shipped production LLM or agent system with evals.** Every agent role read today asks for it (LeanData 2+ years, Rapid7, Salesforce, Rivian). The fix is a concrete case study with eval datasets or regression harnesses.
4. **Go (29%).** It is absent from the profile and is the main second language on platform teams (Okta, CoreWeave, Rapid7 MLOps, Google).
5. **Observability tooling and on-call (36% / 21%).** Prometheus and Grafana are named outright by Anthropic and Rapid7.
6. **ML infrastructure and GPUs (21%).** This means Ray, Kubeflow, SageMaker and GPU cost management.

**Roles to avoid (algorithm-heavy or deep systems):**
- Rapid7 Staff AI Engineer: transformer internals, LoRA/DPO/GRPO post-training, KV-cache optimisation.
- NVIDIA MD Simulation (CUDA kernels), NVIDIA Principal Networking (BGP/EVPN), and NVIDIA cuEquivariance and DL infrastructure.
- Zscaler Sr Staff (C regex/DLP engines, lockless IPC) and GM AV Frameworks (lock-free, low-latency C++).

**Five best matches from the 28 descriptions read:**

1. **Natera, Senior Bioinformatics & Genomics Data System Engineer** (San Carlos, $125.8K–$157.2K base plus bonus and equity, 11-28).
   - Why it fits: an almost point-by-point match. It asks for production bioinformatics software in Python and NGS file types (FASTQ, BAM, VCF). It wants AWS Batch, ECS, S3 and HealthOmics, and 3+ years in a CLIA/FDA setting. It also wants V&V documents and training materials, with Terraform preferred. A PhD with 2 years meets the minimum.
   - Gaps: pay is well below the other matches; the onsite policy is not stated.
   - https://www.linkedin.com/jobs/view/senior-bioinformatics-genomics-data-system-engineer-at-natera-4482563490
2. **Formation Bio, Senior Software Engineer II, Trial Engine** (SF considered, with NYC/Boston hubs; hybrid 3 days/week; $213.5K–$267K total comp; posted 12-04/05).
   - Why it fits: agents in a GxP setting. It covers computer system validation, 21 CFR Part 11 and audit trails, and partnering with QA and validation experts. It wants daily use of agentic and AI tools and cross-functional work with Clinical Ops.
   - Gaps: it requires hands-on shipping of software *for a clinical trial* (EDC, CTMS). Bay Area candidates "may be considered" and an SF office is not stated, so ask about location early.
   - https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4498842247
3. **Rivian, Staff AI Engineer, Enterprise Applied AI** (Palo Alto, $206.5K–$258.1K, 11-29).
   - Why it fits: internal enterprise AI apps across manufacturing, quality and supply chain. It asks to "champion AI literacy, enablement, and adoption", plus governance, compliance and auditability, and stakeholder translation. This matches the AI Champion and GxP manufacturing background.
   - Gaps: 8+ years of SWE with production RAG, vector search and evals. Live interviews ban AI tools.
   - https://www.linkedin.com/jobs/view/staff-ai-engineer-enterprise-applied-ai-at-rivian-4325514316
4. **LeanData, Staff Engineer, Agentic AI** (Santa Clara, in office Monday and Wednesday, $160K–$200K base plus equity, 12-03).
   - Why it fits: South Bay with only 2 office days. It needs strong Python, a founder background is a bonus (HubSeq), and it is multi-agent work with evals and guardrails.
   - Gaps: 2+ years shipping *customer-facing* LLM or agent systems, with failure stories; LangGraph or agent SDKs; Salesforce APIs are a bonus.
   - https://www.linkedin.com/jobs/view/staff-engineer-agentic-ai-at-leandata-4433593122
5. **Heartflow, Senior Platform Engineer (Compute Migration)** (San Francisco, $180K–$215K, 12-04).
   - Why it fits: medtech. AWS Lambda and ECS, Terraform, Docker and Python tooling are all core profile skills.
   - Gaps: *expert* Kubernetes/EKS, Helm and KEDA; 8+ years in platform roles with large migrations; SF location.
   - https://www.linkedin.com/jobs/view/4461928969

**Also worth a look:**
- **Salesforce/Slack PMTS, Agentic Operations (SF, $237.7K–$344.7K):** the closest match to Claude Code agent work (coding agents, MCP, Terraform, EKS). It is a stretch: 10+ years of distributed systems and production multi-agent eval harnesses.
- **Rapid7 Staff MLOps (SF):** AWS, Terraform, SageMaker/Bedrock and SOC 2, but it needs 3+ years of MLOps and GPU serving.
- **GridCARE Senior/Staff Backend (Redwood City):** Python and Docker, with AI-assisted development required (names Claude).
- **Still open from 12-03:** Genentech Senior Scientific SWE, Exelixis Senior Staff AI & Agentic, and GRAIL Lab Software.

## All postings (115)

- **Read:** ✓ marks the 28 descriptions fetched today.
- **Seen:** "seen" marks rows already listed in the 12-03 report.
- **Salary:** from the description for read rows. Otherwise it is the Built In listing figure (marked "listing"), or "—".
- **Dates:** all 2026. LinkedIn dates are as returned; Formation Bio's 12-05 is likely a time-zone effect.
- **Links:** every link was returned by a CLI. Some LinkedIn rows came from table-format searches that return only the job ID. For those I used the `https://www.linkedin.com/jobs/view/<id>` form, which the `detail` command returns.

| Company | Title | Level | Location | Posted | Salary | Read | Seen | Link |
|---|---|---|---|---|---|---|---|---|
| Natera | Senior Bioinformatics & Genomics Data System Engineer | Senior | San Carlos | 11-28 | $125.8K–$157.2K | ✓ | | https://www.linkedin.com/jobs/view/senior-bioinformatics-genomics-data-system-engineer-at-natera-4482563490 |
| Formation Bio | Senior Software Engineer II, Trial Engine | Senior | San Francisco (NYC/Boston hubs) | 12-05 | $213.5K–$267K (total comp) | ✓ | | https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4498842247 |
| Rivian | Staff AI Engineer, Enterprise Applied AI | Staff/Sr Staff | Palo Alto | 11-29 | $206.5K–$258.1K | ✓ | | https://www.linkedin.com/jobs/view/staff-ai-engineer-enterprise-applied-ai-at-rivian-4325514316 |
| LeanData | Staff Engineer, Agentic AI | Staff | Santa Clara | 12-03 | $160K–$200K base | ✓ | | https://www.linkedin.com/jobs/view/staff-engineer-agentic-ai-at-leandata-4433593122 |
| Heartflow | Senior Platform Engineer (Compute Migration) | Senior | San Francisco | 12-04 | $180K–$215K | ✓ | | https://www.linkedin.com/jobs/view/4461928969 |
| Salesforce (Slack) | Principal Member of Technical Staff (PMTS) / Staff SWE – Agentic Operations | Staff/Principal | San Francisco | 11-30 | $237.7K–$344.7K (SF) | ✓ | | https://www.linkedin.com/jobs/view/4488044966 |
| Cohere | Staff/Senior Staff Software Engineer, Agent Infrastructure | Staff/Sr Staff | San Francisco (remote-friendly) | 12-04 | $240K–$360K | ✓ | | https://www.linkedin.com/jobs/view/4481196293 |
| Rapid7 | Staff Engineer - MLOps & AI Infrastructure | Staff | San Francisco | 11-30 | $233.8K–$316.3K | ✓ | | https://www.linkedin.com/jobs/view/staff-engineer-mlops-ai-infrastructure-at-rapid7-4496203185 |
| Rapid7 | Staff AI Engineer | Staff | San Francisco | 11-30 | $233.8K–$316.3K | ✓ | | https://www.linkedin.com/jobs/view/staff-ai-engineer-at-rapid7-4495983945 |
| Anthropic | Staff+ Software Engineer, Internal Tooling Platform | Staff+ | SF / NYC / Seattle | 12-02 | $405K–$625K | ✓ (Greenhouse) | | https://job-boards.greenhouse.io/anthropic/jobs/5499334008 |
| Anthropic | Staff+ Software Engineer, Fleet Observability & Telemetry | Staff+ | SF / NYC / Seattle | 12-02 | $320K–$485K | ✓ (Greenhouse) | | https://job-boards.greenhouse.io/anthropic/jobs/5499340008 |
| Anthropic | Staff+ Software Engineer, Cloud Billing & Cost Attribution | Staff+ | SF / NYC / Seattle (4–5 days in office) | 12-02 | $320K–$485K | ✓ (Greenhouse) | | https://job-boards.greenhouse.io/anthropic/jobs/5499346008 |
| Uber | Sr Software Engineer - ML Infrastructure | Senior | San Francisco | 12-04 | $202K–$224K base | ✓ | | https://www.linkedin.com/jobs/view/sr-software-engineer-ml-infrastructure-at-uber-4490565594 |
| Quince | Staff Engineer - ML Infra / MLOps | Staff | Palo Alto | 11-30 | $218K–$285K | ✓ | | https://www.linkedin.com/jobs/view/staff-engineer-ml-infra-mlops-at-quince-4443896774 |
| GridCARE (via recruiter Fastminds) | Senior/Staff Backend Software Engineer | Senior/Staff | Redwood City | 12-01 | — (not stated) | ✓ | | https://www.linkedin.com/jobs/view/4482424345 |
| Verkada | Staff Software Engineer - Data Protection | Staff | San Mateo (onsite 5 days) | 12-04 | $200K–$300K OTE | ✓ | | https://www.linkedin.com/jobs/view/4473979733 |
| Okta | Staff Software Engineer | Staff | San Francisco | 12-04 | $194K–$267K | ✓ | | https://www.linkedin.com/jobs/view/4472187879 |
| Addepar | Staff Software Engineer - Files Platform | Staff | Mountain View | 12-03 | $158K–$248K | ✓ | | https://www.linkedin.com/jobs/view/4473038731 |
| Gusto | Staff Software Engineer, Financial Data & Payments | Staff | SF Bay Area | 12-01 | $212K–$268K (SF) | ✓ | | https://www.linkedin.com/jobs/view/4489159789 |
| Zscaler | Sr. Staff Software Development Engineer | Senior Staff | Santa Clara | 12-04 | $180K–$225K | ✓ | | https://www.linkedin.com/jobs/view/4490522621 |
| Amazon Web Services (AWS) | Principal Engineer, Amazon (Multiple Locations) | Principal | Sunnyvale | 12-04 | $230.1K–$311.2K (Sunnyvale) | ✓ | | https://www.linkedin.com/jobs/view/4455921774 |
| NVIDIA | Principal Software Engineer - Networking - DGX Cloud | Principal | Santa Clara | 12-04 | $285K–$546K | ✓ | | https://www.linkedin.com/jobs/view/4464137712 |
| CoffeeSpace (recruiter; anonymous AI GTM platform) | Staff/Principal Software Engineer | Staff/Principal | San Francisco | 12-04 | $217K–$380K base | ✓ | | https://www.linkedin.com/jobs/view/4498840089 |
| Box | Senior Software Engineer, Desktop | Senior | Redwood City | 12-04 | $198.5K–$248K | ✓ (Built In) | | https://builtin.com/job/senior-software-engineer-desktop/12891596 |
| CoreWeave (Weights & Biases) | Senior Software Engineer, ML Workflows - W&B | Senior | SF / Bellevue / NYC | 12-03 | $182K–$242K | ✓ (Built In) | | https://builtin.com/job/senior-software-engineer-ml-workflows-w-b/12881017 |
| Google | Senior Software Engineer, Network Platform Security | Senior | Sunnyvale | 12-03 | $174K–$252K | ✓ | | https://www.linkedin.com/jobs/view/senior-software-engineer-network-platform-security-at-google-4488694794 |
| NVIDIA | Senior Software Engineer — MD Simulation Engineering (BioNeMo) | Senior | Santa Clara | 12-04 | $187.5K–$442K (L4–L5) | ✓ | | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-md-simulation-engineering-at-nvidia-4418218509 |
| General Motors | Senior Software Engineer, AV Frameworks | Senior | Sunnyvale | 12-04 | $153.2K–$234.1K | ✓ | | https://www.linkedin.com/jobs/view/senior-software-engineer-av-frameworks-at-general-motors-4490584179 |
| Affirm | Staff Software Engineer, Full Stack (App Experience) | Staff | Palo Alto / remote-US | 12-04 | $204K–$290K (listing) | | | https://builtin.com/job/staff-software-engineer-full-stack-app-experience/12857606 |
| Ivo | Staff Software Engineer, Fullstack | Staff | San Francisco | 12-02 | — | | | https://www.linkedin.com/jobs/view/staff-software-engineer-fullstack-at-ivo-4485375164 |
| Ivo | Staff Software Engineer, Backend | Staff | San Francisco | 12-01 | — | | | https://www.linkedin.com/jobs/view/4485370314 |
| Storm2 (recruiter) | Staff AI Engineer | Staff | SF Bay Area | 12-01 | — | | | https://www.linkedin.com/jobs/view/staff-ai-engineer-at-storm2-4496752390 |
| Grindr | Senior Staff MLOps Engineer | Senior Staff | San Francisco / Palo Alto | 12-01 | — | | | https://www.linkedin.com/jobs/view/senior-staff-mlops-engineer-at-grindr-4345838900 |
| NVIDIA | Senior Deep Learning Software Infrastructure Engineer | Senior | Santa Clara | 11-29 | — | | | https://www.linkedin.com/jobs/view/senior-deep-learning-software-infrastructure-engineer-at-nvidia-4487629614 |
| NVIDIA | Senior Software Engineer — cuEquivariance | Senior | Santa Clara | 12-02 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-cuequivariance-at-nvidia-4417504875 |
| General Motors | Senior AI/ML Capacity Performance Engineer | Senior | Sunnyvale | 12-01 | — | | | https://www.linkedin.com/jobs/view/senior-ai-ml-capacity-performance-engineer-at-general-motors-4398991105 |
| Matterport | Senior ML Ops Engineer | Senior | Sunnyvale | 11-28 | — | | | https://www.linkedin.com/jobs/view/matterport-senior-ml-ops-engineer-at-matterport-4292068882 |
| FDE Times | Senior Machine Learning Infrastructure Engineer | Senior | San Francisco | 12-03 | — | | | https://www.linkedin.com/jobs/view/senior-machine-learning-infrastructure-engineer-at-fde-times-4495455889 |
| Skyrocket Ventures (recruiter) | Senior AI Engineer - Machine Learning - Frontier Industrial AI Startup | Senior | SF Bay Area | 11-30 | — | | | https://www.linkedin.com/jobs/view/senior-ai-engineer-machine-learning-frontier-industrial-ai-startup-at-skyrocket-ventures-4485144002 |
| Salesforce | Senior Software Engineer - Infrastructure & Distributed Systems | Senior | San Francisco | 11-30 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-distributed-systems-at-salesforce-4465361697 |
| ClickHouse | Senior Software Engineer - Cloud Operator | Senior | San Francisco | 12-01 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-operator-at-clickhouse-4496671451 |
| Robinhood | Senior Software Engineer, Government Products | Senior | Menlo Park | 12-04 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-government-products-at-robinhood-4490559866 |
| Tubi | Senior Software Engineer, iOS | Senior | SF Bay Area | 12-04 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-ios-at-tubi-4495747929 |
| Circle | Senior Software Engineer - CLO | Senior | SF Bay Area | 11-30 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-clo-at-circle-4450845029 |
| Conexess Group | Sr. Cloud Platform Engineer | Senior | Milpitas | 12-04 | — | | | https://www.linkedin.com/jobs/view/4497555889 |
| Ryan | Senior DevOps Engineer | Senior | San Jose (also Walnut Creek) | 12-04 | — | | | https://www.linkedin.com/jobs/view/4472335560 |
| Tata Consultancy Services | Senior Site Reliability Engineer, Platform | Senior | San Jose | 12-04 | — | | | https://www.linkedin.com/jobs/view/4451920200 |
| X, The Moonshot Factory | Senior Cloud Ops Engineer, Bellwether | Senior | Mountain View | 11-29 | — | | | https://www.linkedin.com/jobs/view/4479659721 |
| Pattern Energy | Senior DevOps Automation Engineer | Senior | San Francisco | 12-02 | — | | | https://www.linkedin.com/jobs/view/4489660671 |
| CoStar | Senior DevOps Engineer - Matterport | Senior | Sunnyvale | 11-29 | — | | | https://www.linkedin.com/jobs/view/4472213408 |
| CHAOS Industries | Senior Cloud Infrastructure Engineer (Azure) | Senior | San Francisco | 12-03 | — | | | https://www.linkedin.com/jobs/view/4489260475 |
| SOLTECH | Senior Python AWS Full Stack Developer | Senior | Remote-US (filter; lists Wilmington, DE) | 12-03 | — | | | https://www.linkedin.com/jobs/view/senior-python-aws-full-stack-developer-at-soltech-4495729655 |
| Apollo.io | Senior Software Engineer (Hybrid, San Francisco) | Senior | San Francisco | 12-03 | — | | | https://builtin.com/job/senior-software-engineer-hybrid-san-francisco/12872228 |
| Box | Senior Software Engineer, Partner Integrations | Senior | Redwood City | 12-03 | $199K–$248K (listing) | | | https://builtin.com/job/senior-software-engineer-partner-integrations/12823079 |
| Box | Senior Software Engineer, Identity & Security Foundation (ISF) | Senior | Redwood City | 11-30 | $199K–$248K (listing) | | | https://builtin.com/job/senior-software-engineer-identity-security-foundation-isf/12700958 |
| Box | Senior Software Engineer, Network as a Service (NaaS) | Senior | Redwood City | 11-30 | $199K–$248K (listing) | | | https://builtin.com/job/senior-software-engineer-network-service-naas/12700959 |
| Braze | Senior Software Engineer II, Ingestion Foundations Team | Senior | San Francisco | 11-30 | $156K–$306K (listing) | | | https://builtin.com/job/senior-software-engineer-ii-ingestion-foundations-team/12671989 |
| Braze | Senior Software Engineer II, BrazeAI Operator | Senior | San Francisco | 11-29 | $156K–$306K (listing) | | | https://builtin.com/job/senior-software-engineer-ii-brazeai-operator/12613652 |
| PwC | Senior Software Engineer | Senior | Bay Area (multi-city) | 12-02 | $95K–$106K (listing) | | | https://builtin.com/job/senior-software-engineer/12761343 |
| Whatnot | Senior Software Engineer | Senior | SF / Seattle / NYC / LA | 12-02 (reposted) | — | | | https://builtin.com/job/senior-software-engineer/12315326 |
| Whatnot | Senior Software Engineer, CX | Senior | San Francisco | 12-02 (reposted) | — | | | https://builtin.com/job/senior-software-engineer-cx/12315324 |
| Toast | Senior Software Engineer, Business Map | Senior | Remote-US | 12-03 (reposted) | $159K–$254K (listing) | | | https://builtin.com/job/senior-software-engineer-business-map/12115742 |
| NinjaTrader | Sr. Software Engineer II, FCM | Senior | Remote-US / Chicago | 12-03 | $96K–$192K (listing) | | | https://builtin.com/job/sr-software-engineer-ii-fcm/12845625 |
| NinjaTrader | Sr. Software Engineer I, Evaluation Services (Scala) | Senior | Remote-US / Chicago | 12-03 | $96K–$192K (listing) | | | https://builtin.com/job/sr-software-engineer-i-evaluation-services-scala/12845624 |
| Coinbase | Staff Software Engineer, Backend - FinHub (Financial & Compliance Control) | Staff | Remote-US | 12-03 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-backend-finhub-financial-compliance-control/12828714 |
| Coinbase | Staff Software Engineer, Backend - FinHub (Transfers) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-backend-finhub-transfers/12805032 |
| Coinbase | Senior Staff Software Engineer, Native Mobile | Senior Staff | Remote-US | 12-02 | $254K–$299K (listing) | | | https://builtin.com/job/senior-staff-software-engineer-native-mobile/12805012 |
| Coinbase | Staff Software Engineer, Native Mobile | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-native-mobile/12805039 |
| Coinbase | Staff Software Engineer, Frontend/Mobile (Consumer - Agentic Trading) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-frontend-mobile-consumer-agentic-trading/12805036 |
| Exelixis | Senior Staff Engineer - AI and Agentic (second LinkedIn ID) | Senior Staff | Alameda | 12-02 | $213K–$270K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/senior-staff-engineer-ai-and-agentic-at-exelixis-4497289719 |
| Genentech | Senior Scientific Software Engineer, Analytics and Workflows | Senior | South San Francisco | 12-03 | $142.5K–$264.7K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/senior-scientific-software-engineer-analytics-and-workflows-at-genentech-4490041407 |
| GRAIL | Senior or Staff Software Engineer, Lab Software #5021 | Senior/Staff | Sunnyvale | 12-02 | $136K–$224K (listing) | | seen | https://www.linkedin.com/jobs/view/senior-or-staff-software-engineer-lab-software-%235021-at-grail-4496955837 |
| Palo Alto Networks | Sr/Staff AI Engineer | Senior/Staff | Santa Clara | 11-28 | $144.2K–$233.2K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/sr-staff-ai-engineer-at-palo-alto-networks-4486287606 |
| Hippocratic AI | AI Engineer (Senior, Staff, Senior Staff, Principal) | Senior–Principal | Menlo Park | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/ai-engineer-senior-staff-senior-staff-principal-at-hippocratic-ai-4408579790 |
| Figure | Senior/Staff Software Engineer, Development Productivity | Senior/Staff | San Jose | 12-03 | $180K–$300K (read 12-03) | | seen | https://job-boards.greenhouse.io/figureai/jobs/4733823006 |
| Scale AI | Senior Quality Software Engineer, Agentic Applications | Senior | San Francisco | 12-01 | $216K–$270K (read 12-02) | | seen | https://job-boards.greenhouse.io/scaleai/jobs/4758377005 |
| Robinhood | Senior Software Engineer, Developer Infrastructure -I5 | Senior | Menlo Park | 12-01 | — | | seen | https://boards.greenhouse.io/robinhood/jobs/8329091?t=gh_src=&gh_jid=8329091 |
| Latitude AI | Senior Software Engineer - Machine Learning - Learned Autonomy Behavior | Senior | Palo Alto (+ Pittsburgh, Detroit) | 12-02 | — | | seen | https://job-boards.greenhouse.io/latitude/jobs/8439533 |
| Inworld AI | Senior Staff / Principal Software Engineer, Inference Platform | Senior Staff/Principal | Mountain View | 12-02 | $280K–$350K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4481600448 |
| Palo Alto Networks | Sr Principal Software Engineer - ADEM Agent | Principal | Santa Clara | 12-03 | — | | seen | https://www.linkedin.com/jobs/view/4385704560 |
| General Motors | Staff / Principal Software Engineer, In-Vehicle AI Experiences | Staff/Principal | Mountain View | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/4460797469 |
| NVIDIA | Principal Systems Software Engineer, LPU | Principal | Santa Clara | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4434373750 |
| Salesforce | Senior / Lead / Principal Software Engineer, AI – Qualified | Senior–Principal | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4453604880 |
| Jobgether (aggregator) | Staff / Principal Software Engineer Remote (San Francisco Bay Area) | Staff/Principal | Bay Area / remote | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/4495130890 |
| Block | Staff Software Engineer, Cards | Staff | Oakland | 12-01 | $263.6K–$395.4K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4494887430 |
| SigNoz | Staff Backend Engineer - Core | Staff | San Francisco | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/4495603176 |
| Signify Technology (recruiter) | Staff Software Engineer | Staff | San Francisco | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/4496946019 |
| Attentive | Staff Software Engineer, Shopper Data Platform | Staff | San Francisco | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/4454566614 |
| Cohesity | Sr Staff Software Engineer | Senior Staff | Santa Clara | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/4463161097 |
| EliseAI | Staff Software Engineer | Staff | San Francisco | 12-01 | — | | seen | https://www.linkedin.com/jobs/view/4491797360 |
| Salesforce | Senior Software Engineer (SMTS), Identity & Access Management | Senior | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4484005104 |
| NVIDIA | Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing | Senior | Santa Clara | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4395470524 |
| NVIDIA | Senior Software Engineer, CUDA Rust Core Libraries | Senior | Santa Clara | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/4444059035 |
| Walmart Global Tech | Senior Software Engineer- Backend | Senior | Sunnyvale | 12-01 | $117K–$234K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4416365897 |
| Walmart | Senior Software Engineer | Senior | Sunnyvale | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/4337360703 |
| Walmart Global Tech | Senior/Software Engineer III - Backend, Marketplace | Senior | Sunnyvale | 12-01 | — | | seen | https://www.linkedin.com/jobs/view/4337350291 |
| MongoDB | Senior Software Engineer, Atlas Clusters Security | Senior | Palo Alto | 12-01 | $126K–$248K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4481294931 |
| Robinhood | Senior Software Engineer, Backend | Senior | Menlo Park | 12-03 | — | | seen | https://www.linkedin.com/jobs/view/4414034567 |
| General Motors | Senior Backend Software Engineer - Commercial Software | Senior | Sunnyvale | 11-28 | $153.2K–$269.2K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4471624142 |
| Tesla | Sr. Software Engineer, Identity & Zero Trust Platform | Senior | Palo Alto | 12-02 | $140K–$252K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4497256557 |
| ClickHouse | Senior Software Engineer - Cloud Infrastructure | Senior | San Francisco | 11-30 | $150K–$230K (read 12-03) | | seen | https://www.linkedin.com/jobs/view/4495992315 |
| Affirm | Senior Software Engineer, Fullstack (Capital Orchestration) | Senior | Palo Alto / SF | 12-01 | $173K–$255K (listing) | | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-fullstack-capital-orchestration-at-affirm-4496656703 |
| SF Compute | Senior Software Engineer - Billing | Senior | San Francisco | 12-03 | $220K–$300K (read 12-03) | | seen | https://jobs.ashbyhq.com/sfcompute/d700d817-875e-4152-940f-1132d9883210 |
| Zoox | Senior / Staff Machine Learning Engineer - Planning | Senior/Staff | Foster City (+ Seattle) | 12-03 | $254K–$366K (listing) | | seen | https://jobs.lever.co/zoox/1394e247-f0fe-47eb-bafd-f2e26ac50138 |
| Zscaler | Sr Staff Software Engineer- Go/Java (Service Platform & Orchestration) | Senior Staff | Santa Clara | 12-03 | $180K–$225K (read 12-03) | | seen | https://builtin.com/job/sr-staff-software-engineer-go-java-service-platform-orchestration/12810886 |
| CoreWeave | Staff Software Engineer, Full-Stack (Security Products) | Staff | Sunnyvale / New York | 12-02 | $182K–$242K (read 12-03) | | seen | https://builtin.com/job/staff-software-engineer-full-stack-security-products/12802929 |
| Liftoff | Staff Software Engineer, Analytics Platform | Staff | Bay Area (multi-city) | 12-02 | $210K–$260K (listing) | | seen | https://builtin.com/job/staff-software-engineer-analytics-platform/12755303 |
| Snap Inc. | Staff Software Engineer, Android, Level 6 | Staff | Palo Alto / SF (+ others) | 12-02 | $195K–$343K (listing) | | seen | https://builtin.com/job/staff-software-engineer-android-level-6/12755188 |
| Snap Inc. | Staff Software Engineer, Spam and Abuse | Staff | Sunnyvale (+ others) | 11-30 (reposted) | $195K–$343K (listing) | | seen | https://builtin.com/job/staff-software-engineer-spam-and-abuse/11929509 |
| Snap Inc. | Staff Software Engineer, iOS Level 6 (Monetization, Ad Format) | Staff | Sunnyvale (+ LA) | 11-30 | $195K–$343K (listing) | | seen | https://builtin.com/job/staff-software-engineer-ios-level-6-monetization-ad-format/12701016 |
| Doximity | Senior Software Engineer | Senior | San Francisco / remote | 12-01 | $165K–$227K (listing) | | seen | https://builtin.com/job/senior-software-engineer/12752492 |
| Whatnot | Senior Software Engineer, Infrastructure Traffic | Senior | San Francisco / Seattle | 12-02 (reposted) | — | | seen | https://builtin.com/job/senior-software-engineer-infrastructure-traffic/12315320 |
| Coinbase | Senior Software Engineer, Test Infrastructure | Senior | Remote-US | 12-03 | $186K–$219K (listing) | | seen | https://builtin.com/job/senior-software-engineer-test-infrastructure/12810572 |
| Coinbase | Staff Software Engineer - Backend (Consumer - Agentic Trading) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | seen | https://builtin.com/job/staff-software-engineer-backend-consumer-agentic-trading/12805030 |
| Coinbase | Staff Software Engineer, Developer Infrastructure | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | seen | https://builtin.com/job/staff-software-engineer-developer-infrastructure/12805035 |

**Returned but not listed:**
- Rows with no level in the title: VeeAR Projects (LIMS & Lab Integration SWE), Sage Care (Member of Technical Staff), Alfa AI (Founding AI Engineer), Asage AI (Founding ML Engineer) and Xaira (BioMedical AI Research Engineer).
- Non-SWE or non-senior titles: UCSF Bioinformatics Programmer III and Genentech Sr. AI Scientist (AIBT).
- Outside the area: Thistle (Vacaville) and Isomorphic Labs Staff Agentic Platform (Cambridge, MA).
- Built In rows older than 7 days: Zocdoc Senior/Staff Care Access Network (11 days) and Zscaler Sr Staff Full-Stack (9 days).
- Coinbase remote rows for which the CLI table returned no URL: Senior Native Mobile, TRUST Network and Backend Consumer. Other Coinbase rows already listed on 12-03 (Datastores, Security Platform, Financial Engineering, Core Reliability, Certificates) were also not re-listed.
- Off-target LinkedIn remote-filter rows: Amazon (Redmond), CVS Health, Cyberobotix, Envision, IntePros, Fitch, Whisker, Kforce, and Salesforce DNS (Bellevue).
