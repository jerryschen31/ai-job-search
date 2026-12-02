# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-01

## Summary

- **Postings listed:** 96 distinct Bay Area rows (de-duplicated by LinkedIn job ID). 35 of them also appeared in the 11-30 report.
- **Full descriptions read:** 30, all from LinkedIn `detail`. Skill and experience counts use n=30, so one posting is about 3.3 points. 27 of the 30 published a pay range (Docker, Cohere and ClickHouse did not).
- **Sources used:**
  - **LinkedIn guest-search CLI:** about 24 queries (last 7 days, one page of 10 each). Locations were "San Francisco Bay Area", San Jose, South San Francisco and Sunnyvale. Titles were Senior, Staff and Principal Software Engineer, Backend, Platform, Infrastructure, ML and AI Engineer, plus one bioinformatics/cloud query.
  - **Greenhouse CLI:** 1 search across the curated boards (California, last 7 days). It returned 1 role, a Waymo ML role with no usable URL in the table output, so I left it out.
  - **Ashby CLI:** 1 search (San Francisco, last 7 days). It returned insitro (already listed from LinkedIn), OpenAI sales roles and Modal "Customer Engineer". None of these are senior SWE roles, so I left them out.
  - **Lever CLI:** 1 search, no results.
  - **Not used:** Workday, Built In, Levels.fyi, Muse, Remotive, WebSearch/WebFetch.
- **Limits:**
  - **Remote-US coverage is weak.** LinkedIn's "remote" searches returned mostly non-Bay Area or non-US roles, so I listed only Bay Area locations. Treat remote coverage as missing.
  - **Keyword counts are regex tallies.** I ran them over the description text and mapped each posting by hand. Company boilerplate can inflate counts (for example "Docker" in Docker's own posting, "security" in identity roles). "Go" is matched only as a standalone word or "Golang", so it may be undercounted. Differences of 1–2 postings are noise.
  - **The sample is not random.** I picked the descriptions to read. I included 5 biotech roles on purpose, and these over-represent AI and infrastructure.
  - **The 12-02 date on the Tesla row** is as the LinkedIn tool returned it.
- **Headline findings:**
  - AI shows up in 21 of 30 postings (70%). Cloud (67%), distributed systems (63%) and Python (57%) lead the concrete skills. AWS (53%) is ahead of GCP (33%) and Azure (23%).
  - Agentic or "agents" work is mentioned in 10 of 30 (33%). Claude is named in 3 (DoorDash Senior Backend, Roku Staff, Genentech Lab Automation) and MCP in 3 (Docker, Slack, Roku).
  - Median midpoint of posted ranges: Senior-titled about $194K (n=12), Staff-titled about $290K (n=8), Principal-titled about $232K (n=2, too few to trust).

## Change since last report (2026-11-30)

- The last report had 79 rows and 32 descriptions read. By LinkedIn job ID, 35 of today's 96 rows were already listed on 11-30. This does not catch roles reposted under a new ID.
- **The comparison is not like-for-like.** The queries, sample and tally method differ (today is a regex tally over n=30; the 11-30 report tallied by hand over n=32).

| Signal | 11-30 (n=32) | 12-01 (n=30) |
|---|---|---|
| Public cloud, any | 75% | 67% |
| Python | 63% | 57% |
| Distributed systems | 59% | 63% |
| Observability | 59% | 50% |
| AWS named | 47% | 53% |
| Kubernetes | 44% | 47% |
| Go | 41% | 43% |
| Java/Kotlin/Scala | 41% | 33% (Java 33%, Kotlin/Scala 7%) |
| MCP named | 16% | 10% |
| LLM/agents central vs. any agent mention | 47% (central) | 33% (any mention; not the same definition) |

- **Stable:** the same core of cloud, Python, distributed systems, AWS, Kubernetes and Go, with similar shares.
- **New this time:** agentic work shows up in Workday ("Agentic UX"), Slack Data Infrastructure and Rippling. GPU and inference platform roles are visible at Inworld, Crusoe and Cohere. Roku's Staff ad-serving role names Claude and MCP.

## Top 20 technical skills (n=30)

Counts are postings with at least one mention, required or preferred.

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | AI (any mention of AI) | 21 | 70% |
| 2 | Public cloud, any | 20 | 67% |
| 3 | Distributed systems | 19 | 63% |
| 4 | Python | 17 | 57% |
| 5 | AWS | 16 | 53% |
| 6 | Observability / monitoring / SLOs | 15 | 50% |
| 7 | Kubernetes | 14 | 47% |
| 8 | Security / identity / auth | 14 | 47% |
| 9 | Go / Golang | 13 | 43% |
| 10 | CI/CD | 12 | 40% |
| 11 | Java | 10 | 33% |
| 12 | GCP | 10 | 33% |
| 13 | SQL | 10 | 33% |
| 14 | Agents / agentic AI | 10 | 33% |
| 15 | Terraform | 9 | 30% |
| 16 | C++ | 7 | 23% |
| 17 | Azure | 7 | 23% |
| 18 | Docker | 6 | 20% |
| 19 | Rust | 6 | 20% |
| 20 | Machine learning (named) | 6 | 20% |

Next: GPU (5), LLM (5), TypeScript (4), React (4), Kafka (3), Spark (3), MCP (3), Claude (3), Kotlin/Scala (2), evals (1).

## Top 10 experience requirements (n=30)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Mentoring / raising the bar for other engineers | 19 | 63% |
| 2 | Distributed systems experience | 19 | 63% |
| 3 | Cloud platform experience | 20 | 67% |
| 4 | Stated minimum years of experience (3 to 12; see the Senior/Staff/Principal table below) | 28 | 93% |
| 5 | Observability / SLOs | 15 | 50% |
| 6 | Security, identity or compliance work | 14 | 47% |
| 7 | CI/CD and delivery practices | 12 | 40% |
| 8 | On-call / production ownership | 8 | 27% |
| 9 | Biotech or scientific domain (Genentech, Natera, Calico, insitro, Mammoth) | 5 | 17% |
| 10 | Explicit "system design" wording | 3 | 10% |

On #4: 28 of the 30 descriptions stated a minimum number of years (ClickHouse and Cohere did not). It is a poor discriminator on its own, because the values run from 3 to 12.

## Senior vs Staff vs Principal

Minimum years are the smallest "N+ years" figure each posting stated.

| Level | Postings read | Min years (median) | Min years (range) | Pay midpoint (median) | What the postings emphasise |
|---|---|---|---|---|---|
| Senior (title says Senior only) | 14 | 5 (n=13; ClickHouse stated none) | 3–8 | $194K (n=12) | Building and owning services or features; AWS/GCP, Python or Go; CI/CD |
| Senior/Staff (mixed title) | 4 | 7–10 (Calico 7, Zipline 6, Slack 10; Cohere none) | 6–10 | $258K (n=3) | Platform and infrastructure scope at the Staff end |
| Staff (incl. Inworld Staff/Principal) | 8 | 8 | 5–10 | $290K (n=8) | Distributed systems, observability, on-call, mentoring; platform scope (Slack, Sentry, Stripe, Inworld) |
| Principal / Senior Principal | 3 | 10 | 7–12 (Workday lists several figures) | $232K (n=2) | 10+ years; Docker's role centres on AI tooling, MCP and security; Oracle's on core infrastructure |

The 30th posting read, insitro (Full Stack, LIMS), carries no seniority word.

- **How I assigned levels:** by the seniority word in the title. Block's Staff posting lists 5, 8 and 12 years for different levels, and I used 5.
- **Pay midpoints:** each is the midpoint of the full posted range. Many ranges span several levels or location tiers (NVIDIA CUDA Python runs $187.5K–$442K, Sentry $200K–$400K). Midpoints are therefore rough, and the Principal figure rests on two postings.
- **Staff vs Senior in practice:** Staff postings add scope language on top of the same tools. Inworld asks the engineer to "lead design reviews and write the technical direction for the platform", and several Staff postings (Slack, Stripe, Roku) ask for 10+ years.

## Emerging / rising signals

- **Agentic AI and AI-native engineering:**
  - Genentech Senior Software Engineer, Lab Automation: wants an "AI-native software engineer" using coding agents such as **Claude Code**, plus agent evals.
  - Roku Staff Software Engineer (ad serving): names Claude, MCP and agentic work.
  - Slack Senior/Staff Data Infrastructure: MCP, agents.
  - Docker Principal, AI Tools and Security: MCP, agents, LLM.
  - Workday Principal, Agentic UX.
  - DoorDash Senior Backend (Sunnyvale and SF): names Claude.
- **GPU and inference infrastructure:** Inworld Staff/Principal Inference Platform (GPU scheduling, Go, Rust), Crusoe Senior Backend (cloud/GPU), Cohere Senior/Staff Inference, NVIDIA CUDA roles.
- **Identity and zero trust:** Salesforce Senior Identity and Access Management (Device Trust), Tesla Identity & Zero Trust Platform.
- **Rust at the edges:** Scribd Staff Backend (Rust) is titled for it. It also appears as one of several languages at Docker, Cohere, Inworld, Crusoe and Tesla.
- **Lab-platform software in biotech:** Genentech, insitro (LIMS), Arc Institute and Mammoth (research informatics) all hire software engineers for lab and data platforms.

## Salary (postings with a published range, n=27 of 30)

Ranges are as posted and often span levels or location tiers. The median is of range midpoints.

| Level | n | Median midpoint | Lowest midpoint | Highest midpoint |
|---|---|---|---|---|
| Senior | 12 | $194K | $141.5K (Natera) | $213K (Uber) |
| Senior/Staff | 3 | $258K | $255K (Calico) | $271K (Slack) |
| Staff (incl. Inworld) | 8 | $290K | $232K (Rivian) | $330K (Block) |
| Principal-titled | 2 | $232K | $222K (Oracle) | $242K (Workday) |

Not counted: NVIDIA CUDA Python (spans several levels; $187.5K–$442K) and insitro (no seniority in the title; $139K–$178K). Zipline is a single posted figure of $258K, used as its own midpoint.

## Fit for Jerry

**Strengths that match demand:** Python (57%), AWS (53%), Terraform (30%), Docker (20%), agent and Claude Code work (the Genentech role names it), and biotech or regulated-domain experience.

**Top skill gaps** (compared with the candidate profile):

1. **Kubernetes (47%):** not in the profile. Probably the most useful gap to close.
2. **Distributed systems at scale and on-call (63% and 27%):** the profile shows cloud pipelines and platforms, but no high-throughput service ownership.
3. **Go (43%), Java at depth (33%), C++/Rust (20–23%):** the profile lists Python, R, SQL and secondary Java.
4. **Observability tooling (50%):** no OpenTelemetry, Prometheus or Grafana listed.
5. **TypeScript/React:** only 13% overall, but the Genentech role below asks for it.
6. **Production agent evals and MCP servers:** the profile shows agent building and MCP coursework, not an eval harness or a server you shipped.
7. **Years and scope at Staff level:** most Staff postings ask for 8+ years of platform ownership.

**Roles to avoid (algorithm-heavy):** the NVIDIA CUDA, LPU and driver roles and the ML-research roles (Uber, Pinterest, Wayve, PlusAI) fit the hard no.

**Five best matches from this sample** (all from the 30 descriptions read):

1. **Genentech, Senior Software Engineer – Lab Automation** (South San Francisco, $142.5K–$264.7K, posted 11-25). Same employer family, Python and AWS, and the posting names Claude Code. Gaps: React/TypeScript, 5+ years of production software and agent evals. https://www.linkedin.com/jobs/view/senior-software-engineer-lab-automation-at-genentech-4487053912
2. **Calico Life Sciences, Senior / Staff Cloud Platform Engineer (ML)** (South San Francisco, $220K–$290K, 11-25). Terraform, Python and Docker match. Gaps: GCP rather than AWS, Kubernetes, GPU platforms, 7+ years. https://www.linkedin.com/jobs/view/senior-staff-cloud-platform-engineer-ml-at-calico-life-sciences-4470676607
3. **Natera, Senior Bioinformatics & Genomics Data System Engineer** (San Carlos, $125.8K–$157.2K, 11-28). Strongest domain match: genomics data, AWS, Terraform, Python. The pay range is the lowest of the five. https://www.linkedin.com/jobs/view/senior-bioinformatics-genomics-data-system-engineer-at-natera-4482563490
4. **Mammoth Biosciences, Senior Software Engineer I, Research Informatics** (Brisbane, $142K–$178K, 11-29). Python, AWS, Terraform, Docker, SQL and React. Gap: 7+ years stated. https://www.linkedin.com/jobs/view/senior-software-engineer-i-research-informatics-at-mammoth-biosciences-4451267671
5. **insitro, Full Stack Software Engineer, Lab Platform (LIMS)** (South San Francisco, $139K–$178K, 11-26). Python, AWS, Docker, agentic work. Gaps: full-stack TypeScript/React; the posting is not titled Senior. https://www.linkedin.com/jobs/view/full-stack-software-engineer-lab-platform-lims-at-insitro-4468507766

Also worth a look: Zipline Senior/Staff Cloud Infrastructure Engineer (South San Francisco, $258K; AWS, Kubernetes, Kafka, on-call), the Docker Principal role (MCP, AI tooling) and Lila Sciences Staff Engineer (not read in full).

## All postings (96)

"Read" marks the 30 postings whose full description I fetched. Salary is shown only for those. Dates are the LinkedIn posting dates (2026) as returned by the tool.

| Company | Title | Level | Location | Posted | Salary | Read | Link |
|---|---|---|---|---|---|---|---|
| Salesforce | Senior Software Engineer (SMTS), Identity & Access Management - Device Trust | Senior | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-smts-identity-access-management-device-trust-at-salesforce-4484005104 |
| Salesforce | Senior Software Engineer (SMTS), Internal Developer Platform | Senior | San Francisco | 11-30 | $148.5K–$246K | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-smts-internal-developer-platform-at-salesforce-4489498424 |
| Salesforce | Sr. Software Engineer, DNS and Cloud Infrastructure | Senior | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/sr-software-engineer-dns-and-cloud-infrastructure-at-salesforce-4489155051 |
| Walmart Global Tech | Senior Software Engineer- Backend | Senior | Sunnyvale | 12-01 | $117K–$234K | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-walmart-global-tech-4416365897 |
| Walmart Global Tech | Senior/Software Engineer III - Backend, Marketplace | Senior | Sunnyvale | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-iii-backend-marketplace-at-walmart-global-tech-4337350291 |
| NVIDIA | Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing | Senior | Santa Clara | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-umd-graphs-and-gpu-sharing-at-nvidia-4395470524 |
| NVIDIA | Senior Software Engineer, CUDA Python Core Libraries | Senior | Santa Clara | 11-26 | $187.5K–$442K (multi-level) | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-python-core-libraries-at-nvidia-4494993572 |
| NVIDIA | Senior Platform Engineer, Network Infrastructure - DGX Cloud | Senior | Santa Clara | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-platform-engineer-network-infrastructure-dgx-cloud-at-nvidia-4496298775 |
| NVIDIA | Senior Machine Learning Engineer, Prediction - Autonomous Driving | Senior | Santa Clara | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-prediction-autonomous-driving-at-nvidia-4479646339 |
| NVIDIA | Senior Machine Learning Engineer, Accelerated Apache Spark | Senior | Santa Clara | 11-26 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-accelerated-apache-spark-at-nvidia-4460680708 |
| MongoDB | Senior Software Engineer, Atlas Clusters Security | Senior | Palo Alto | 12-01 | $126K–$248K | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-atlas-clusters-security-at-mongodb-4481294931 |
| General Motors | Senior Backend Software Engineer - Commercial Software | Senior | Sunnyvale | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-backend-software-engineer-commercial-software-at-general-motors-4471624142 |
| General Motors | Senior Platform Engineer – AV Cloud Engineering | Senior | Sunnyvale | 11-26 | $170K–$230K | ✓ | https://www.linkedin.com/jobs/view/senior-platform-engineer-%E2%80%93-av-cloud-engineering-at-general-motors-4384380620 |
| Tesla | Sr. Software Engineer, Identity & Zero Trust Platform | Senior | Palo Alto | 12-02 | $140K–$252K | ✓ | https://www.linkedin.com/jobs/view/sr-software-engineer-identity-zero-trust-platform-at-tesla-4497256557 |
| Robinhood | Senior Backend Engineer, Growth | Senior | Menlo Park | 11-27 | $153K–$230K | ✓ | https://www.linkedin.com/jobs/view/senior-backend-engineer-growth-at-robinhood-4485866597 |
| Robinhood | Senior Software Engineer, Full Stack, Government Products | Senior | Menlo Park | 11-25 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-full-stack-government-products-at-robinhood-4493077837 |
| DoorDash | Senior Software Engineer, Backend (All Teams) | Senior | San Francisco | 11-25 | $159.8K–$235K | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-all-teams-at-doordash-4476478584 |
| DoorDash | Senior Software Engineer, Backend (All Teams) | Senior | Sunnyvale | 11-25 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-all-teams-at-doordash-4476480430 |
| Taskrabbit | Sr. Backend Engineer - Commerce | Senior | San Francisco Bay Area | 11-30 | — | | https://www.linkedin.com/jobs/view/sr-backend-engineer-commerce-at-taskrabbit-4491748055 |
| Crusoe | Senior Backend Software Engineer - Core Backend, Cloud Customer Experience | Senior | San Francisco | 11-25 | $170K–$205K | ✓ | https://www.linkedin.com/jobs/view/senior-backend-software-engineer-core-backend-cloud-customer-experience-at-crusoe-4461505539 |
| Rippling | Senior Software Engineer, Backend - Financial Product | Senior | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-financial-product-at-rippling-4463338514 |
| Affirm | Senior Software Engineer, Fullstack (Capital Orchestration) | Senior | Palo Alto | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-fullstack-capital-orchestration-at-affirm-4496656703 |
| Affirm | Senior Software Engineer, Fullstack (Capital Orchestration) | Senior | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-fullstack-capital-orchestration-at-affirm-4496666349 |
| Affirm | Senior Software Engineer, Fullstack (Capital Orchestration) | Senior | San Jose | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-fullstack-capital-orchestration-at-affirm-4496664442 |
| Archer | Senior Software Engineer, Backend | Senior | San Jose | 11-26 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-archer-4468027755 |
| Google | Senior Software Engineer, Search Security Engineering | Senior | Mountain View | 11-25 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-search-security-engineering-at-google-4486362658 |
| Circle | Senior Software Engineer - CLO | Senior | San Francisco Bay Area | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-clo-at-circle-4450845029 |
| CoreWeave | Senior Software Engineer, Weave - Weights & Biases | Senior | Sunnyvale | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-weave-weights-biases-at-coreweave-4461449520 |
| CoreWeave | Senior Software Engineer, Weave - Weights & Biases | Senior | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-weave-weights-biases-at-coreweave-4461445549 |
| ClickHouse | Senior Software Engineer - Cloud Infrastructure | Senior | San Francisco | 11-30 | — (not stated) | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-infrastructure-at-clickhouse-4495992315 |
| ClickHouse | Senior Software Engineer - Cloud Operator | Senior | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-operator-at-clickhouse-4496671451 |
| Commure | Senior Software Engineer, Infrastructure | Senior | San Francisco | 11-25 | — | | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-at-commure-4461411311 |
| Kaiser Permanente | Senior Engineer - Containers, Kubernetes | Senior | Pleasanton | 11-25 | — | | https://www.linkedin.com/jobs/view/senior-engineer-containers-kubernetes-at-kaiser-permanente-4494917307 |
| Fandom | Senior Cloud Engineer | Senior | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/senior-cloud-engineer-at-fandom-4480390802 |
| Uber | Sr Software Engineer, MLE - AV Labs | Senior | Sunnyvale | 11-30 | $202K–$224K | ✓ | https://www.linkedin.com/jobs/view/sr-software-engineer-mle-av-labs-at-uber-4450688320 |
| Uber | Sr Machine Learning Engineer | Senior | Sunnyvale | 11-25 | — | | https://www.linkedin.com/jobs/view/sr-machine-learning-engineer-at-uber-4494486018 |
| Lyft | Senior Machine Learning Engineer, Recommendations | Senior | San Francisco County | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-recommendations-at-lyft-4376106619 |
| Iterable | Senior Machine Learning Engineer, Nova Intelligence | Senior | San Francisco | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-nova-intelligence-at-iterable-4488461277 |
| Xnurta | Senior AI Engineer / Senior Algorithm Engineer | Senior | Campbell | 11-25 | — | | https://www.linkedin.com/jobs/view/senior-ai-engineer-senior-algorithm-engineer-at-xnurta-4494969350 |
| Avathon | Senior AI Engineer | Senior | Pleasanton | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-ai-engineer-at-avathon-4368396986 |
| Wayve | Senior Machine Learning Engineer, Driving Product | Senior | Sunnyvale | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-driving-product-at-wayve-4487131361 |
| Genentech | Senior Software Engineer - Lab Automation | Senior | South San Francisco | 11-25 | $142.5K–$264.7K | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-lab-automation-at-genentech-4487053912 |
| Natera | Senior Bioinformatics & Genomics Data System Engineer | Senior | San Carlos | 11-28 | $125.8K–$157.2K | ✓ | https://www.linkedin.com/jobs/view/senior-bioinformatics-genomics-data-system-engineer-at-natera-4482563490 |
| Mammoth Biosciences | Senior Software Engineer I, Research Informatics | Senior | Brisbane | 11-29 | $142K–$178K | ✓ | https://www.linkedin.com/jobs/view/senior-software-engineer-i-research-informatics-at-mammoth-biosciences-4451267671 |
| Tempus AI | Senior Data Engineer | Senior | Redwood City | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-data-engineer-at-tempus-ai-4479191370 |
| Calico Life Sciences | Senior / Staff Cloud Platform Engineer (ML) | Senior/Staff | South San Francisco | 11-25 | $220K–$290K | ✓ | https://www.linkedin.com/jobs/view/senior-staff-cloud-platform-engineer-ml-at-calico-life-sciences-4470676607 |
| Zipline | Senior/Staff Cloud Infrastructure Engineer | Senior/Staff | South San Francisco | 12-01 | $258K (single figure) | ✓ | https://www.linkedin.com/jobs/view/senior-staff-cloud-infrastructure-engineer-at-zipline-4489172692 |
| Cohere | Senior/Staff Software Engineer (Back-End), Inference | Senior/Staff | San Francisco | 11-27 | — (not stated) | ✓ | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-back-end-inference-at-cohere-4479143360 |
| Cohere | Senior/Staff Software Engineer (Back-End), Inference | Senior/Staff | San Francisco | 11-27 | — | | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-back-end-inference-at-cohere-4479127810 |
| Slack | Senior/Staff Software Engineer, Data Infrastructure | Senior/Staff | San Francisco | 11-30 | $197.3K–$344.7K | ✓ | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-data-infrastructure-at-slack-4478744982 |
| GridCARE | Senior/Staff Backend Software Engineer | Senior/Staff | Redwood City | 12-01 | — | | https://www.linkedin.com/jobs/view/senior-staff-backend-software-engineer-at-gridcare-4482424345 |
| Zoox | Senior / Staff Software Engineer - Learned Trajectory Machine Learning Engineer | Senior/Staff | Foster City | 11-28 | — | | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-learned-trajectory-machine-learning-engineer-at-zoox-4463694585 |
| PlusAI | Senior/Staff Machine Learning Engineer, Motion Planning | Senior/Staff | Santa Clara | 11-26 | — | | https://www.linkedin.com/jobs/view/senior-staff-machine-learning-engineer-motion-planning-at-plusai-4459594273 |
| Block | Staff Software Engineer, Cards | Staff | Oakland | 12-01 | $263.6K–$395.4K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-cards-at-block-4494887430 |
| Block | Staff Software Engineer, Cards | Staff | San Jose | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-cards-at-block-4494876947 |
| Affirm | Staff Software Engineer, Backend (Order Platform) | Staff | Palo Alto | 11-27 | $204K–$290K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-order-platform-at-affirm-4451444113 |
| Affirm | Staff Software Engineer, Backend (Order Platform) | Staff | San Francisco | 11-27 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-order-platform-at-affirm-4451435189 |
| Affirm | Staff Software Engineer, Fullstack (Account Management) | Staff | Palo Alto | 11-27 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-fullstack-account-management-at-affirm-4486954824 |
| SigNoz | Staff Backend Engineer - Core | Staff | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/staff-backend-engineer-core-at-signoz-4495603176 |
| EliseAI | Staff Software Engineer | Staff | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-at-eliseai-4491797360 |
| Attentive | Staff Software Engineer, Shopper Data Platform | Staff | San Francisco | 11-29 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-shopper-data-platform-at-attentive-4454566614 |
| Stripe | Staff Software Engineer, Batch Compute | Staff | San Francisco | 11-25 | $224K–$336K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-batch-compute-at-stripe-4495202871 |
| Sentry | Staff Software Engineer, Platform & Infrastructure | Staff | San Francisco | 11-29 | $200K–$400K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-platform-infrastructure-at-sentry-4480536333 |
| Sentry | Senior Staff Software Engineer, Platform | Staff (Senior Staff) | San Francisco | 11-27 | — | | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-platform-at-sentry-4470640638 |
| Rippling | Staff Software Engineer - Cloud Infrastructure | Staff | San Francisco | 11-28 | $189K–$330.75K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-at-rippling-4480568310 |
| Rippling | Staff Machine Learning Engineer - AI Cloud | Staff | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-ai-cloud-at-rippling-4497237534 |
| Rivian | Staff Software Engineer, Cloud Infrastructure, Autonomy | Staff | Palo Alto | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-autonomy-at-rivian-4369181179 |
| Rivian | Staff AI Engineer, Enterprise Applied AI | Staff | Palo Alto | 11-29 | $206.5K–$258.1K | ✓ | https://www.linkedin.com/jobs/view/staff-ai-engineer-enterprise-applied-ai-at-rivian-4325514316 |
| Scribd | Staff Backend Engineer (Rust), Content Library | Staff | San Francisco | 11-25 | — | | https://www.linkedin.com/jobs/view/staff-backend-engineer-rust-content-library-at-scribd-inc-4494951655 |
| Snowflake | Staff Software Engineer - FDB Platform | Staff | Menlo Park | 11-30 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-fdb-platform-at-snowflake-4436128512 |
| Patreon | Staff Software Engineer, Backend Platform | Staff | San Francisco | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-platform-at-patreon-4472848450 |
| Cohesity | Sr Staff Software Engineer | Staff (Senior Staff) | Santa Clara | 11-29 | — | | https://www.linkedin.com/jobs/view/sr-staff-software-engineer-at-cohesity-4463161097 |
| Walmart | (USA) Staff, Software Engineer | Staff | Sunnyvale | 11-30 | — | | https://www.linkedin.com/jobs/view/usa-staff-software-engineer-at-walmart-4494575588 |
| Walmart | Staff, Software Engineer - Java Backend | Staff | Sunnyvale | 12-01 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-java-backend-at-walmart-4457700418 |
| Roku | Staff Software Engineer, Demand Bidder, Ad Serving Platform | Staff | San Jose | 11-27 | $195K–$408K | ✓ | https://www.linkedin.com/jobs/view/staff-software-engineer-demand-bidder-ad-serving-platform-at-roku-4488043769 |
| DoorDash | Staff Software Engineering, Backend (All Teams) | Staff | Sunnyvale | 11-25 | — | | https://www.linkedin.com/jobs/view/staff-software-engineering-backend-all-teams-at-doordash-4476473724 |
| Rapid7 | Staff AI Engineer | Staff | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/staff-ai-engineer-at-rapid7-4495983945 |
| Niantic Spatial | Staff Engineer - Robot Learning, Embodied AI | Staff | San Francisco | 11-28 | — | | https://www.linkedin.com/jobs/view/staff-engineer-robot-learning-embodied-ai-at-niantic-spatial-inc-4475054896 |
| Pinterest | Staff Machine Learning Engineer, Shopping Ads | Staff | Palo Alto | 11-25 | — | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-shopping-ads-at-pinterest-4470478764 |
| Pinterest | Staff Machine Learning Engineer, Shopping Ads | Staff | San Francisco | 11-26 | — | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-shopping-ads-at-pinterest-4470493061 |
| Grindr | Staff ML Engineer | Staff | Palo Alto | 11-26 | — | | https://www.linkedin.com/jobs/view/staff-ml-engineer-at-grindr-4205333962 |
| Scowtt | Senior Staff Machine Learning Engineer | Staff (Senior Staff) | San Francisco | 11-25 | — | | https://www.linkedin.com/jobs/view/senior-staff-machine-learning-engineer-at-scowtt-4355916875 |
| Lila Sciences | Staff Engineer, Enterprise Externalization | Staff | San Francisco | 11-26 | — | | https://www.linkedin.com/jobs/view/staff-engineer-enterprise-externalization-at-lila-sciences-4469931592 |
| Storm3 | Staff Software Engineer | Staff | San Francisco | 11-26 | — | | https://www.linkedin.com/jobs/view/staff-software-engineer-at-storm3-4495506427 |
| General Motors | Staff / Principal Software Engineer, In-Vehicle AI Experiences | Staff/Principal | Mountain View | 11-29 | — | | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-in-vehicle-ai-experiences-at-general-motors-4460797469 |
| Inworld AI | Staff / Principal Software Engineer, Inference Platform | Staff/Principal | Mountain View | 12-01 | $280K–$350K | ✓ | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-inference-platform-at-inworld-ai-4481600448 |
| Docker, Inc | Principal Software Engineer, AI Tools and Security (Seattle or SF Bay Area) | Principal | San Francisco | 11-27 | — (not stated) | ✓ | https://www.linkedin.com/jobs/view/principal-software-engineer-ai-tools-and-security-seattle-or-sf-bay-area-at-docker-inc-4455353964 |
| Salesforce | Senior / Lead / Principal Software Engineer, AI – Qualified | Senior–Principal | San Francisco | 11-30 | — | | https://www.linkedin.com/jobs/view/senior-lead-principal-software-engineer-ai-%E2%80%93-qualified-at-salesforce-4453604880 |
| Walmart Global Tech | (USA) Principal Software Engineer | Principal | Sunnyvale | 11-26 | — | | https://www.linkedin.com/jobs/view/usa-principal-software-engineer-at-walmart-global-tech-4485548871 |
| NVIDIA | Principal System Software Engineer - CUDA Driver | Principal | Santa Clara | 11-27 | — | | https://www.linkedin.com/jobs/view/principal-system-software-engineer-cuda-driver-at-nvidia-4478823279 |
| NVIDIA | Principal Systems Software Engineer, LPU | Principal | Santa Clara | 11-30 | — | | https://www.linkedin.com/jobs/view/principal-systems-software-engineer-lpu-at-nvidia-4434373750 |
| Oracle | Senior Principal Software Engineer, Core Infrastructure | Principal (Senior Principal) | Santa Clara | 12-01 | $136.5K–$306.4K | ✓ | https://www.linkedin.com/jobs/view/senior-principal-software-engineer-core-infrastructure-at-oracle-4487434156 |
| Workday | Principal Software Engineer, Agentic UX | Principal | Pleasanton | 11-26 | $173.3K–$309.6K | ✓ | https://www.linkedin.com/jobs/view/principal-software-engineer-agentic-ux-at-workday-4485541266 |
| Intuitive Machines | Principal Flight Software Engineer | Principal | Palo Alto | 11-26 | — | | https://www.linkedin.com/jobs/view/principal-flight-software-engineer-at-intuitive-machines-4487568445 |
| insitro | Full Stack Software Engineer, Lab Platform (LIMS) | Unspecified | South San Francisco | 11-26 | $139K–$178K | ✓ | https://www.linkedin.com/jobs/view/full-stack-software-engineer-lab-platform-lims-at-insitro-4468507766 |
| Arc Institute | Software Engineer, Lab Platform | Unspecified | Palo Alto | 11-25 | — | | https://www.linkedin.com/jobs/view/software-engineer-lab-platform-at-arc-institute-4477927611 |
