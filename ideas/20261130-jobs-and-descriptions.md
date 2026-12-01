# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-11-30

## Summary

- **Postings listed:** 79 rows.
- **Full descriptions read:** 32 (31 LinkedIn, 1 Greenhouse). All skill and experience counts use n=32, so one posting is about 3.1 points. All 32 published a pay range.
- **Sources used:**
  - **LinkedIn guest-search CLI:** about 15 distinct keyword and location queries (last 7 days, one page of 10 each). One query timed out and was retried. I re-ran 9 of the queries in JSON to get tool-returned URLs.
  - **Greenhouse CLI:** 5 searches across 24 curated boards (`10xgenomics` not found).
  - **Ashby CLI:** the 12-board search timed out on every board that returned a status (11 reported). A retry on Benchling, insitro and Chai returned 1 role. Modal, SF Compute, Suno and Latent Labs returned none. OpenAI returned 5 roles with no seniority in the title, which I left out.
  - **Lever CLI:** its only result was in Tel Aviv, so I excluded it.
  - **Workday CLI:** Roche/Genentech, Gilead and Illumina searches gave nothing I could confirm as a relevant Bay Area role.
  - **Built In CLI:** 2 searches. I left these out of the table because I did not verify their posting dates.
  - **Not used:** Levels.fyi, WebSearch.
- **Sample bias:** I chose which descriptions to read. I deliberately included biotech (8 of 32) and AI/agent roles, so Python, agent and biotech shares are probably higher than in a neutral sample. This is a sample, not a census.
- **Headline findings:**
  - Cloud (75%), Python (63%), observability (59%) and distributed systems (59%) lead. AWS is named in 47%, ahead of GCP at 28%.
  - LLM or agent work is central or required in 15 of 32 (47%).
  - 7 of 32 (22%) expect candidates to use AI coding tools or work AI-natively. Genentech's lab automation posting names **Claude Code**.
  - Median pay midpoint: Senior about $213K (n=12), Staff about $255K (n=10), Principal about $258K (n=3).

## Change since last report (2026-11-21)

- The last report was 9 days ago. It had 101 rows and 26 full descriptions.
- By matching job IDs, 2 listings in this table also appeared on 11-21: Salesforce IAM Device Trust and Commure Infrastructure (SF). This does not catch roles reposted under a new ID.
- The shifts below are **not like-for-like**. The queries and sample selection differ, and I made the evaluation definition stricter.

| Signal | 11-21 (n=26) | 11-30 (n=32) |
|---|---|---|
| Python | 69% | 63% |
| Public cloud, any | 46% | 75% |
| AWS named | 31% | 47% |
| Distributed systems | 38% | 59% |
| Observability | 42% | 59% |
| Kubernetes | 35% | 44% |
| Go | 35% | 41% |
| LLM/agents central to the role | 38% | 47% |
| MCP named | 15% | 16% |
| LLM/agent evals | 31% | 16% (stricter definition) |

- **New or stronger this time:** agent sandbox and runtime infrastructure (Docker, NVIDIA), gateways that control how AI tools reach production systems (Zipline, Docker), and a Genentech posting that names Claude Code.
- **Correction to the 11-21 fit notes:** they said MCP was not in your profile. The candidate profile lists a "Model Context Protocol (MCP) Mastery Course". It lists no MCP server you have built.

## Top 20 technical skills (n=32)

Counts include required and preferred mentions. I tallied them by hand from the full text, so treat differences of 1–2 postings as noise. Company descriptions alone don't count.

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Public cloud, any | 24 | 75% |
| 2 | Python | 20 | 63% |
| 3 | Observability / monitoring / tracing / SLOs | 19 | 59% |
| 4 | Distributed systems | 19 | 59% |
| 5 | AWS (named) | 15 | 47% |
| 6 | LLM / agent work central or required | 15 | 47% |
| 7 | Kubernetes | 14 | 44% |
| 8 | Go | 13 | 41% |
| 9 | Java / Kotlin / Scala | 13 | 41% |
| 10 | CI/CD | 13 | 41% |
| 11 | Security / identity / auth / access control | 11 | 34% |
| 12 | SQL / databases (Postgres, MySQL, etc.) | 10 | 31% |
| 13 | C / C++ / Rust (often one language option) | 9 | 28% |
| 14 | GCP (named) | 9 | 28% |
| 15 | Docker / containers | 9 | 28% |
| 16 | Terraform / infrastructure as code (Terraform named in 7) | 9 | 28% |
| 17 | Streaming, data processing, orchestration (Kafka, Spark, Ray, Airflow, Argo) | 9 | 28% |
| 18 | Biotech / pharma employer or domain | 8 | 25% |
| 19 | AI coding tools / AI-native workflow expected | 7 | 22% |
| 20 | TypeScript / React / full-stack UI | 6 | 19% |

Also seen: GPU/AI training or inference infrastructure 6 (19%); MCP 5 (16%); LLM/agent evals 5 (16%); regulated compliance (GxP, FDA, CLIA, HIPAA, SOC 2, SOX) 5 (16%); RAG, embeddings or retrieval 4; agent frameworks 4; Argo, ArgoCD or GitOps 4; Claude Code named 2 (Genentech, NVIDIA agent platform).

## Top 10 experience requirements (n=32)

Items judged from prose (2, 4, 5, 7, 9) are approximate.

1. **A stated years-of-experience figure:** 29 (91%). The exceptions are Cohere, Anthropic Bioinformatics and ClickHouse.
2. **Cross-functional partnership:** about 25 (78%).
3. **CS or technical degree mentioned** (often "or equivalent"): 18 (56%).
4. **Technical direction or architecture ownership:** about 17 (53%).
5. **Mentoring other engineers:** about 15 (47%).
6. **System design for distributed systems** (the skills row above): 19 (59%).
7. **End-to-end ownership, design through production:** about 13 (41%).
8. **On-call or incident response, stated explicitly:** 12 (38%).
9. **Comfort with ambiguity or zero-to-one work:** about 12 (38%).
10. **Having built AI agents or AI-powered applications:** 7 (22%) require it (NVIDIA agent platform, Workday, Salesforce Qualified, Genentech, Rubrik, Google, Robinhood SupportX). Workday asks for 3+ years and Rubrik for about 2+.

**Work arrangement:** 6 of 32 are remote-first, remote-friendly or offer a remote option (Docker x2, Affirm, Cohere, ClickHouse, Stripe). Stripe's remote option applies to people living 35+ miles from an office. GM says it will not sponsor visas, and CoreWeave has export-control eligibility rules.

## Senior vs Staff vs Principal

The sample has 13 Senior, 11 Staff or Senior Staff, 3 Principal, 4 multi-level and 1 unlevelled posting (insitro LIMS, which asks only 2–4+ years).

| | Senior | Staff / Senior Staff | Principal |
|---|---|---|---|
| Years asked | Usually 5–7; median 5 of the 11 with a figure (BS track). NVIDIA CUDA asks 8+ | Median 8; range 5+ (LinkedIn, 10+ preferred) to 12+ (NVIDIA) | 10+ (Docker, Walmart) to 12+ (Workday). Walmart's formal minimum is lower (5 years with a BS) |
| Scope | Own components or projects end to end, including on-call | Multi-quarter, cross-team work; set technical strategy | Define a product or architecture direction across teams |
| Typical wording | "Own one or more platform components" (CoreWeave) | "Technical strategy... on a year-long time scale" (Affirm); "lead multi-quarter efforts across teams" (Stripe) | "Technical leadership across multiple teams or domains" (Docker) |
| AI angle | Build agents and use coding agents | Set guardrails, evals and the supported path (Zipline, Stripe, Robinhood) | Shape AI products or AI-native engineering practice (Docker, Workday, Walmart) |

- Levels don't line up across companies. Anthropic's "Senior Engineer, Bioinformatics" pays $300K–$320K, above most Staff bands here.
- Lila's posting is titled "Staff Engineer" but its body calls it "a hands-on Principal Engineer role".
- PhD credit helps in some places: Calico asks BS/MS with 7+ years or PhD with 4+, and Natera asks BS 6 / MS 3 / PhD 2 industry years.

## Emerging / rising signals

- **Coding agents as a hiring bar:**
  - [Genentech Lab Automation](https://www.linkedin.com/jobs/view/senior-software-engineer-lab-automation-at-genentech-4487053912): "coding agents such as Claude Code, Codex", including how you give context, decompose problems and validate results.
  - [Anthropic Bioinformatics](https://www.linkedin.com/jobs/view/senior-engineer-bioinformatics-at-anthropic-4485782668): show how you verify code you did not write by hand.
  - [Walmart Principal](https://www.linkedin.com/jobs/view/usa-principal-software-engineer-at-walmart-global-tech-4485548871): AI taken "beyond proof of concept into production".
- **Agent runtime and platform infrastructure:**
  - [NVIDIA AI Agent Platform](https://www.linkedin.com/jobs/view/senior-staff-software-engineer-ai-agent-platform-at-nvidia-4479904556): agent lifecycle, multi-tenant Kubernetes, memory, OTEL instrumentation, OAuth and Vault.
  - [Docker Cloud Sandboxes](https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-sandboxes-seattle-or-sf-bay-area-at-docker-inc-4438887041): microVM orchestration for agent workloads.
- **MCP, agent identity and governance:**
  - [Docker Principal, AI Tools and Security](https://www.linkedin.com/jobs/view/principal-software-engineer-ai-tools-and-security-seattle-or-sf-bay-area-at-docker-inc-4455353964): MCP Gateway product.
  - [Snowflake Identity](https://www.linkedin.com/jobs/view/senior-software-engineer-identity-data-security-and-trust-at-snowflake-4440856852): MCP security, agent identity, audited agent workflows.
  - [Zipline AI Enablement](https://www.linkedin.com/jobs/view/4443939895): decides how AI-built tools may connect to production systems.
- **LLM and agent evals:** [Genentech](https://www.linkedin.com/jobs/view/senior-software-engineer-lab-automation-at-genentech-4487053912), [Rubrik](https://www.linkedin.com/jobs/view/senior-ai-engineer-agentic-systems-at-rubrik-4478558763) and [Robinhood SupportX](https://boards.greenhouse.io/robinhood/jobs/8381244?t=gh_src=&gh_jid=8381244) require them. [Stripe](https://www.linkedin.com/jobs/view/staff-software-engineer-batch-compute-at-stripe-4495202871) prefers eval and backtesting experience for agent tools.
- **Agentic operations:** Stripe wants agents that diagnose failed Spark jobs, with CI gating and human approval. Uber wants to "agentify" database self-service.
- **Agents in science and regulated work:**
  - [Formation Bio](https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4461296729): auditable, human-in-the-loop agents in GxP-relevant trial systems.
  - [insitro](https://www.linkedin.com/jobs/view/full-stack-software-engineer-lab-platform-lims-at-insitro-4468507766): every lab action should be agent-accessible and human-verifiable.
  - [Lila Sciences](https://www.linkedin.com/jobs/view/4469931592): MCP and agent-facing APIs; GxP and ALCOA+ are bonus items.
- **GPU and inference infrastructure:** CoreWeave, Inworld, Cohere, LinkedIn, Calico and NVIDIA CUDA.

## Salary (posted ranges, from the 32 full descriptions)

| Level (single-level postings) | n | Lowest low – highest high | Median of range midpoints |
|---|---|---|---|
| Senior | 12 | $125.8K – $320K | ~$213K |
| Staff / Senior Staff | 10 | $170.35K – $400K | ~$255K |
| Principal | 3 | $143K – $319K | ~$258K |

- **Left out of the medians:**
  - NVIDIA CUDA Python: $187.5K–$364K (L4) and $232.5K–$442K (L5).
  - NVIDIA Agent Platform: $217.5K–$416K (L5) and $262.5K–$507K (L6).
  - Cohere (Senior/Staff): $205K–$315K.
  - Inworld (Staff/Principal): $280K–$350K.
  - Salesforce Qualified (Senior to Principal): $178.9K–$344.7K in select SF-area and NYC-area cities.
  - Calico (Senior/Staff): $220K–$290K.
  - insitro (unlevelled): $139K–$178K.
- **Biotech varies widely:** Natera $125.8K–$157.2K; Genentech $142.5K–$264.7K; Exelixis $190K–$239.5K; Lila $192K–$288K; Formation Bio $213.5K–$267K; Anthropic Bioinformatics $300K–$320K.
- **Methods:** These are mostly base ranges; some postings say "cash" or "total compensation range". Location-tiered postings use the Bay Area or top-tier figure where stated. Medians are my own arithmetic on small samples.

## Fit for Jerry

**Strengths that match demand:** Python (63%), AWS (47%), Docker and Terraform (28% each), agent work (47%), AI coding tools (22%, with Claude Code a direct match) and GxP or biotech domain experience.

**Top skill gaps** (compared with the candidate profile):

1. **Kubernetes (44%):** not in the profile. This is probably the most useful gap to close; GitOps tools such as ArgoCD and Helm go with it.
2. **Distributed systems at scale and on-call (59% and 38%):** the profile shows cloud pipelines and platforms, but no high-throughput service ownership or on-call.
3. **Go or JVM languages (41% each):** the profile lists Python, R, SQL and early-career Java.
4. **Observability tooling (59%):** no OpenTelemetry, Prometheus or Grafana listed.
5. **Production agent evals and MCP:** the profile shows agent building, RAG and agentic AI coursework and an MCP course. It doesn't describe an eval harness or an MCP server. If you have built either, add it to the profile.
6. **TypeScript/React (19% overall):** it matters more than the share suggests because the top match below requires it. Security and identity engineering (34%) is also thin.

**Five best matches.** None is in your preferred South Bay cities, and none is confirmed as fully remote.

1. **[Genentech — Senior Software Engineer, Lab Automation](https://www.linkedin.com/jobs/view/senior-software-engineer-lab-automation-at-genentech-4487053912)** (South SF, 11-25, $142.5K–$264.7K)
   - **Match:** 5+ years, Python, SQL, AWS, Claude Code, agent evals; LIMS and lab experience preferred. You are already at Genentech, so this could be an internal move.
   - **Gap:** hands-on React and TypeScript is required.
   - **Note:** a second listing with the same title appeared in search (ID 4487715034, 11-26); I did not read it.
2. **[Natera — Senior Bioinformatics & Genomics Data System Engineer](https://www.linkedin.com/jobs/view/senior-bioinformatics-genomics-data-system-engineer-at-natera-4482563490)** (San Carlos, 11-28, $125.8K–$157.2K)
   - **Match:** the closest on skills: Python, AWS Batch/ECS/S3, NGS file formats, MySQL/Postgres, verification and validation documents, CLIA/FDA settings; Terraform preferred.
   - **Gap:** check that your regulated experience meets the 3-year minimum. The pay suggests a step down.
3. **[Anthropic — Senior Engineer, Bioinformatics](https://www.linkedin.com/jobs/view/senior-engineer-bioinformatics-at-anthropic-4485782668)** (SF, 11-24, $300K–$320K)
   - **Match:** genomics, Python, cloud, AI coding agents; offices at least 25% of the time (some roles need more).
   - **Gap:** it **requires** biology software that outside researchers use, with evidence of adoption. The profile doesn't show this, so it is a stretch unless you have that evidence. Rust or C++ is preferred.
4. **[Formation Bio — Senior Software Engineer II, Trial Engine](https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4461296729)** (SF listing, 11-24, $213.5K–$267K)
   - **Match:** GxP, computer system validation, 21 CFR Part 11, daily agentic AI use, cross-functional work with QA.
   - **Gap:** it asks for hands-on experience shipping software used in a clinical trial. Your GxP work in the profile is clinical manufacturing.
   - **Location:** it prioritizes NYC and Boston with 3 office days a week. Bay Area applicants "may also be considered", so confirm the arrangement first.
5. **[Exelixis — Senior Staff Engineer, Cloud Platform](https://www.linkedin.com/jobs/view/4477493024)** (Alameda, 11-27, $190K–$239.5K)
   - **Match:** AWS, Terraform, scripting such as Python, CI/CD; FDA-regulated experience is a plus.
   - **Gap:** 7+ years of cloud infrastructure in highly available production, plus Jenkins and Ansible. The posting doesn't state the office schedule.

**Other options:**
- [Calico Senior/Staff Cloud Platform](https://www.linkedin.com/jobs/view/4470676607): Python, Terraform and Docker, with PhD + 4 years accepted. It needs GCP and Kubernetes, and 4+ days on site in South SF. $220K–$290K.
- **Closer to home:** [Rubrik Agentic Systems](https://www.linkedin.com/jobs/view/senior-ai-engineer-agentic-systems-at-rubrik-4478558763) (Palo Alto; 7+ years with 2+ on agents; full stack; lists algorithms and data structures). [NVIDIA AI Agent Platform](https://www.linkedin.com/jobs/view/senior-staff-software-engineer-ai-agent-platform-at-nvidia-4479904556) (Santa Clara; names Claude Code, but asks 12+ years and deep Kubernetes).

**Algorithm flags to check before applying:**
- NVIDIA CUDA Python: GPU algorithms plus required C/C++.
- GM Commercial and Snowflake Identity: data structures and algorithms listed as fundamentals.
- LinkedIn AI Infrastructure: algorithm-related experience.
- Google Agentic Automations: 3 years of end-to-end ML and 3 years in an ML specialty.
- Rubrik: algorithms and data structures listed.

## All postings

- "✓" in **Read** means I read the full description. Other levels and locations come from search results only.
- "—" means I did not read pay data, not that none was posted.
- Dates are as the tools returned them and may include reposts.
- "Unlevelled" means the title shows no level.

| Company | Title | Level | Location | Posted | Salary | Link | Read |
|---|---|---|---|---|---|---|---|
| Genentech | Senior Software Engineer - Lab Automation | Senior | South San Francisco | 11-25 | $142.5K–$264.7K | https://www.linkedin.com/jobs/view/senior-software-engineer-lab-automation-at-genentech-4487053912 | ✓ |
| Natera | Senior Bioinformatics & Genomics Data System Engineer | Senior | San Carlos | 11-28 | $125.8K–$157.2K | https://www.linkedin.com/jobs/view/senior-bioinformatics-genomics-data-system-engineer-at-natera-4482563490 | ✓ |
| Anthropic | Senior Engineer, Bioinformatics | Senior | San Francisco | 11-24 | $300K–$320K | https://www.linkedin.com/jobs/view/senior-engineer-bioinformatics-at-anthropic-4485782668 | ✓ |
| Formation Bio | Senior Software Engineer II, Trial Engine | Senior | San Francisco | 11-24 | $213.5K–$267K | https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4461296729 | ✓ |
| Exelixis | Senior Staff Engineer - Cloud Platform | Senior Staff | Alameda | 11-27 | $190K–$239.5K | https://www.linkedin.com/jobs/view/4477493024 | ✓ |
| Calico | Senior / Staff Cloud Platform Engineer (ML) | Senior/Staff | South San Francisco | 11-25 | $220K–$290K | https://www.linkedin.com/jobs/view/4470676607 | ✓ |
| insitro | Full Stack Software Engineer, Lab Platform (LIMS) | Unlevelled (2–4+ yrs) | South San Francisco | 11-26 | $139K–$178K | https://www.linkedin.com/jobs/view/full-stack-software-engineer-lab-platform-lims-at-insitro-4468507766 | ✓ |
| Lila Sciences | Staff Engineer, Enterprise Externalization | Staff | San Francisco | 11-26 | $192K–$288K | https://www.linkedin.com/jobs/view/4469931592 | ✓ |
| NVIDIA | Senior Staff SWE - AI Agent Platform | Senior Staff | Santa Clara | 11-29 | $217.5K–$507K (L5–L6) | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-ai-agent-platform-at-nvidia-4479904556 | ✓ |
| NVIDIA | Senior SWE, CUDA Python Core Libraries | Senior | Santa Clara | 11-26 | $187.5K–$442K (L4–L5) | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-python-core-libraries-at-nvidia-4494993572 | ✓ |
| CoreWeave | Senior SWE II – AI Workload Orchestration | Senior | Sunnyvale | 11-30 | $182K–$242K | https://www.linkedin.com/jobs/view/senior-software-engineer-ii-ic4-%E2%80%93-ai-workload-orchestration-at-coreweave-4461819401 | ✓ |
| Uber | Senior SWE, Distributed Storage | Senior | Sunnyvale | 11-24 | $202K–$224K | https://www.linkedin.com/jobs/view/senior-software-engineer-distributed-storage-docstore-tidb-at-uber-4494122078 | ✓ |
| General Motors | Senior Backend SWE - Commercial Software | Senior | Sunnyvale | 11-28 | $153.2K–$269.2K | https://www.linkedin.com/jobs/view/senior-backend-software-engineer-commercial-software-at-general-motors-4471624142 | ✓ |
| Robinhood | Senior Backend Engineer, Growth | Senior | Menlo Park | 11-27 | $196K–$230K | https://www.linkedin.com/jobs/view/senior-backend-engineer-growth-at-robinhood-4485866597 | ✓ |
| Cohere | Senior/Staff SWE (Back-End), Inference | Senior/Staff | San Francisco (remote-friendly) | 11-27 | $205K–$315K | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-back-end-inference-at-cohere-4479127810 | ✓ |
| Snowflake | Senior SWE - Identity, Data Security and Trust | Senior | Menlo Park | 11-28 | $200K–$287.5K | https://www.linkedin.com/jobs/view/senior-software-engineer-identity-data-security-and-trust-at-snowflake-4440856852 | ✓ |
| Affirm | Staff SWE, Backend (Order Platform); also [listed in San Jose](https://www.linkedin.com/jobs/view/staff-software-engineer-backend-order-platform-at-affirm-4451426300) | Staff | Palo Alto (remote-first) | 11-27 | $230K–$290K | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-order-platform-at-affirm-4451444113 | ✓ |
| Stripe | Staff SWE, Batch Compute | Staff | San Francisco | 11-25 | $224K–$336K | https://www.linkedin.com/jobs/view/staff-software-engineer-batch-compute-at-stripe-4495202871 | ✓ |
| Docker | Staff SWE, Cloud Sandboxes | Staff | SF Bay / Seattle (remote-first) | 11-27 | $170.35K–$275.55K | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-sandboxes-seattle-or-sf-bay-area-at-docker-inc-4438887041 | ✓ |
| Rippling | Staff SWE - Cloud Infrastructure | Staff | San Francisco | 11-28 | $189K–$330.75K | https://www.linkedin.com/jobs/view/4480568310 | ✓ |
| Sentry | Staff SWE, Platform & Infrastructure | Staff | San Francisco | 11-29 | $240K–$400K | https://www.linkedin.com/jobs/view/4480536333 | ✓ |
| LinkedIn | Sr. Staff SWE, AI Infrastructure | Senior Staff | Sunnyvale (posting: Mountain View/Bellevue) | 11-30 | $198K–$326K | https://www.linkedin.com/jobs/view/sr-staff-software-engineer-ai-infrastructure-at-linkedin-4472043694 | ✓ |
| Zipline | Staff Platform SWE, AI Enablement | Staff | South San Francisco | 11-29 | $185K–$240K | https://www.linkedin.com/jobs/view/4443939895 | ✓ |
| Robinhood | Staff SWE, Customer Care Platforms (Agentic Systems) | Staff | Menlo Park | 11-25 | $230K–$270K | https://boards.greenhouse.io/robinhood/jobs/8381244?t=gh_src=&gh_jid=8381244 | ✓ |
| Docker | Principal SWE, AI Tools and Security | Principal | SF Bay / Seattle (remote-first) | 11-27 | $198K–$319K | https://www.linkedin.com/jobs/view/principal-software-engineer-ai-tools-and-security-seattle-or-sf-bay-area-at-docker-inc-4455353964 | ✓ |
| Workday | Principal SWE, Agentic UX | Principal | Pleasanton | 11-26 | $206.4K–$309.6K | https://www.linkedin.com/jobs/view/principal-software-engineer-agentic-ux-at-workday-4485541266 | ✓ |
| Walmart Global Tech | Principal Software Engineer | Principal | Sunnyvale | 11-26 | $143K–$286K | https://www.linkedin.com/jobs/view/usa-principal-software-engineer-at-walmart-global-tech-4485548871 | ✓ |
| Inworld AI | Staff / Principal SWE, Inference Platform | Staff/Principal | Mountain View | 11-25 | $280K–$350K | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-inference-platform-at-inworld-ai-4481600448 | ✓ |
| Salesforce | Senior / Lead / Principal SWE, AI – Qualified | Senior–Principal | San Francisco | 11-30 | $178.9K–$344.7K | https://www.linkedin.com/jobs/view/senior-lead-principal-software-engineer-ai-%E2%80%93-qualified-at-salesforce-4453604880 | ✓ |
| Rubrik | Senior AI Engineer, Agentic Systems | Senior | Palo Alto | 11-25 | $188.5K–$282.7K | https://www.linkedin.com/jobs/view/senior-ai-engineer-agentic-systems-at-rubrik-4478558763 | ✓ |
| ClickHouse | Senior SWE - Cloud Infrastructure | Senior | San Francisco (remote-friendly) | 11-30 | $150K–$230K | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-infrastructure-at-clickhouse-4495992315 | ✓ |
| Google | Senior SWE, Agentic Automations, Connect Sales AI | Senior | Mountain View | 11-27 | $174K–$252K | https://www.linkedin.com/jobs/view/4486754400 | ✓ |
| Salesforce | Senior SWE (SMTS), IAM - Device Trust | Senior | San Francisco | 11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-smts-identity-access-management-device-trust-at-salesforce-4484005104 | |
| Salesforce | Sr. SWE, Backend - Slack | Senior | San Francisco | 11-30 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-backend-slack-at-salesforce-4494414726 | |
| NVIDIA | Senior SWE, CUDA UMD - Graphs and GPU Sharing | Senior | Santa Clara | 11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-umd-graphs-and-gpu-sharing-at-nvidia-4395470524 | |
| Walmart Global Tech | Senior Software Engineer (Backend) | Senior | Sunnyvale | 11-24 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-walmart-global-tech-4401988622 | |
| Google | Senior SWE, Search Security Engineering | Senior | Mountain View | 11-25 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-search-security-engineering-at-google-4486362658 | |
| Robinhood | Senior SWE, Full Stack, Government Products | Senior | Menlo Park / New York | 11-24 | — | https://boards.greenhouse.io/robinhood/jobs/8355584?t=gh_src=&gh_jid=8355584 | |
| Circle | Senior Software Engineer - CLO | Senior | SF Bay Area | 11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-clo-at-circle-4450845029 | |
| Crusoe | Senior SWE, Identity & Access Management | Senior | San Francisco | 11-25 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-identity-access-management-at-crusoe-4487067898 | |
| CoreWeave | Senior SWE, Weave - Weights & Biases | Senior | Sunnyvale | 11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-weave-weights-biases-at-coreweave-4461449520 | |
| CoreWeave | Senior SWE II, Applied Training | Senior | Sunnyvale | 11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ii-applied-training-at-coreweave-4461814461 | |
| General Motors | Senior Platform Engineer – AV Cloud Engineering | Senior | Sunnyvale | 11-26 | — | https://www.linkedin.com/jobs/view/senior-platform-engineer-%E2%80%93-av-cloud-engineering-at-general-motors-4384380620 | |
| Commure | Senior SWE, Infrastructure | Senior | San Francisco | 11-25 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-at-commure-4461411311 | |
| Guidewire | Senior SWE - Cloud Platform | Senior | San Mateo | 11-26 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-platform-at-guidewire-software-4495268136 | |
| Ripple | Senior SWE, RippleX (Platform) | Senior | San Francisco | 11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ripplex-platform-at-ripple-4453588406 | |
| Rubrik | Senior SWE - Backend & Cloud Infrastructure | Senior | Palo Alto | 11-25 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-cloud-infrastructure-at-rubrik-4470200477 | |
| Mammoth Biosciences | Senior SWE I, Research Informatics | Senior | Brisbane | 11-29 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-i-research-informatics-at-mammoth-biosciences-4451267671 | |
| Reevo | Builder - Senior SWE, AI | Senior | Santa Clara | 11-26 | — | https://www.linkedin.com/jobs/view/builder-senior-software-engineer-ai-at-reevo-4450568423 | |
| Abby Care | Senior Applied AI Engineer | Senior | San Francisco | 11-26 | — | https://www.linkedin.com/jobs/view/senior-applied-ai-engineer-at-abby-care-4478840625 | |
| CrowdStrike | Sr. Engineer, Cloud Native - AI Detection and Response | Senior | Sunnyvale | 11-29 | — | https://www.linkedin.com/jobs/view/sr-engineer-cloud-native-ai-detection-and-response-aidr-hybrid-sunnyvale-at-crowdstrike-4450834769 | |
| Otter.ai | Senior SWE, AI Agent & LLM | Senior | Mountain View | 11-28 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ai-agent-llm-at-otter-ai-4444241464 | |
| Cline | Senior Agent Software Engineer | Senior | San Francisco | 11-28 | — | https://www.linkedin.com/jobs/view/senior-agent-software-engineer-at-cline-4441571671 | |
| NVIDIA | Senior System SWE - Dynamo-Triton Inference Server | Senior | Santa Clara | 11-26 | — | https://www.linkedin.com/jobs/view/senior-system-software-engineer-dynamo-triton-inference-server-at-nvidia-4468038399 | |
| NVIDIA | Senior SWE, DGX Cloud AI Infrastructure | Senior | Santa Clara | 11-24 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-dgx-cloud-ai-infrastructure-at-nvidia-4424480478 | |
| Uber | Senior SWE - ML Infra | Senior | Sunnyvale | 11-29 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ml-infra-at-uber-4454341726 | |
| Cerebras | Senior SWE, ML API – AI Inference | Senior | Sunnyvale | 11-27 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ml-api-%E2%80%93-ai-inference-at-cerebras-4484755504 | |
| Google | Senior SWE, Gemini Inference | Senior | Sunnyvale | 11-26 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-gemini-inference-at-google-4495010030 | |
| Google | Senior SWE, AI/ML, Google Cloud AI | Senior | Sunnyvale | 11-27 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ai-ml-google-cloud-ai-at-google-4425224956 | |
| Qualcomm | Senior/Staff SWE - LLM Inference Systems | Senior/Staff | Santa Clara | 11-27 | — | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-llm-inference-systems-open-source-at-qualcomm-4479118686 | |
| Palo Alto Networks | Sr/Staff AI Engineer | Senior/Staff | Santa Clara | 11-28 | — | https://www.linkedin.com/jobs/view/sr-staff-ai-engineer-at-palo-alto-networks-4486287606 | |
| Anthropic | Staff SWE, Finance Engineering | Staff | San Francisco | 11-24 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-finance-engineering-at-anthropic-4485785611 | |
| SigNoz | Staff Backend Engineer - Core | Staff | San Francisco | 11-29 | — | https://www.linkedin.com/jobs/view/staff-backend-engineer-core-at-signoz-4495603176 | |
| Robinhood | Staff SWE, Security Platform | Staff | Menlo Park | 11-24 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-security-platform-at-robinhood-4466602751 | |
| Robinhood | Staff SWE, Observability | Staff | Menlo Park | 11-24 | — | https://boards.greenhouse.io/robinhood/jobs/8412800?t=gh_src=&gh_jid=8412800 | |
| Waymo | Staff SWE, Trip Platform | Staff | Mountain View / SF | 11-24 | — | https://careers.withwaymo.com/jobs?gh_jid=8399242 | |
| Coinbase | Staff SWE, Native Mobile | Staff | Remote - USA | 11-25 | — | https://www.coinbase.com/careers/positions/8417596?gh_jid=8417596 | |
| Attentive | Staff SWE, Shopper Data Platform | Staff | San Francisco | 11-29 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-shopper-data-platform-at-attentive-4454566614 | |
| Whatnot | Staff SWE, Fulfillment Expansion | Staff | San Francisco | 11-24 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-fulfillment-expansion-at-whatnot-4486020354 | |
| CareDx | Staff Software Engineer | Staff | Brisbane | 11-24 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-caredx-inc-4424123100 | |
| Cohesity | Sr Staff Software Engineer | Senior Staff | Santa Clara | 11-29 | — | https://www.linkedin.com/jobs/view/sr-staff-software-engineer-at-cohesity-4463161097 | |
| Walmart | Staff Software Engineer | Staff | Sunnyvale | 11-30 | — | https://www.linkedin.com/jobs/view/usa-staff-software-engineer-at-walmart-4494575588 | |
| Roku | Staff SWE, Demand Bidder, Ad Serving | Staff | San Jose | 11-27 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-demand-bidder-ad-serving-platform-at-roku-4488043769 | |
| Zocdoc | Staff SWE, Appointment Management | Staff | "Silicon Valley, CA" | 11-24 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-appointment-management-at-zocdoc-4477903457 | |
| Snowflake | Staff SWE - Database Engineering | Staff | Menlo Park | 11-30 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-database-engineering-at-snowflake-4435572457 | |
| General Motors | Staff / Principal SWE, In-Vehicle AI Experiences | Staff/Principal | Mountain View | 11-29 | — | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-in-vehicle-ai-experiences-at-general-motors-4460797469 | |
| Salesforce | PMTS / Staff SWE – Agentic Operations | Staff/Principal | San Francisco | 11-30 | — | https://www.linkedin.com/jobs/view/principal-member-of-technical-staff-pmts-staff-software-engineer-%E2%80%93-agentic-operations-at-salesforce-4488044966 | |
| NVIDIA | Principal System SWE - CUDA Driver | Principal | Santa Clara | 11-27 | — | https://www.linkedin.com/jobs/view/principal-system-software-engineer-cuda-driver-at-nvidia-4478823279 | |
| NVIDIA | Principal Systems SWE, LPU | Principal | Santa Clara | 11-30 | — | https://www.linkedin.com/jobs/view/principal-systems-software-engineer-lpu-at-nvidia-4434373750 | |

## Method notes and caveats

- **Remote-US coverage is thin.** LinkedIn's remote-filtered searches mostly returned city-tagged listings outside the Bay Area, and I could not verify that they were remote. I left them out.
- **No Apple roles surfaced,** including in a Cupertino search with "Apple" as a keyword. This does not mean Apple has no openings.
- **Excluded:** non-Bay and non-US roles, embedded, flight, test and vehicle-systems roles from the broad searches, some extra same-company or multi-city listings (kept to limit the table size), and most unlevelled roles.
- **Verification:** every link came from tool output. I did not open each one in a browser or confirm that each posting is still live. Some NVIDIA postings said applications would be accepted "at least until November 29, 2026".
