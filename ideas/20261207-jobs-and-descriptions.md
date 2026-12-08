# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-07

## Summary

- **Postings listed:** 136 rows from LinkedIn, Built In, Greenhouse, Lever, Ashby and Workday. I merged the repeats I spotted. Built In rows for Coinbase may include some listed elsewhere under a slightly different title.
- **Full descriptions read:** 32, all read in full. Level mix: 14 Senior, 3 "Senior/Staff", 9 Staff (including 1 Senior Staff and 1 "Staff+"), 6 Principal. One posting is about 3 points.
- **The sample is not random.** I picked descriptions to cover levels, with extra weight on biotech, healthcare, infrastructure and agentic AI roles. Regulated-domain figures are higher than the market as a whole.
- **Headline findings:**
  - **Operations skills lead:** observability (63%), Kubernetes (56%), Python (56%) and distributed systems (53%).
  - **Agents are now mainstream in this sample:** 13 of 32 (41%) mention agent work. MCP appears in 4, and a Roche posting in Santa Clara names Claude and MCP.
  - **Pay is published in 30 of 32.** Median base midpoint: Senior $230K, Staff $254K, Principal $238K. Title alone does not predict pay.
  - **Good week for Jerry:** Exelixis (agentic AI, GxP preferred), GRAIL (Sunnyvale, GxP) and two Roche/Genentech internal roles.

## Change since last report (2026-12-06)

| Signal | 12-06 (n=25) | 12-07 (n=32) |
|---|---|---|
| Python | 56% | 56% |
| Distributed systems | 60% | 53% |
| AWS | 44% | 41% |
| Kubernetes | 36% | 56% |
| Observability / monitoring | 36% | 63% |
| Terraform / IaC | 16% | 31% |
| Agents / agentic | 20% | 41% |
| AI tools expected in daily work | 16% | 28% |
| MCP named | 0 | 4 (13%) |
| Claude named (excluding Anthropic) | 0 | 1 |

- **Do not read these as trends.** The 12-06 report read only parts of each description, so its counts were low. The samples also differ.
- **Seen again today:** Genentech Senior Scientific SWE, GRAIL, Formation Bio, Docusign, Stripe Code Forge, Scribe, Orb, Notable.
- **GRAIL is now confirmed:** $136K–$180K (Senior) or $169K–$224K (Staff); Python or Go, React/TypeScript, AWS, Kubernetes.
- **Not in yesterday's table:** Exelixis, Roche Principal DevOps, Snowflake Cortex Tools, Lila Sciences, Cloudflare R2, Snorkel AI, Roku, Applied Intuition, Cohere.

## Top 20 technical skills (n=32)

Keyword matches over the full text, including "nice to have" items. I removed matches I recognised as company boilerplate, so treat the counts as close but not exact.

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Observability / monitoring / alerting | 20 | 63% |
| 2 | Python | 18 | 56% |
| 2 | Kubernetes | 18 | 56% |
| 4 | Distributed systems | 17 | 53% |
| 5 | Agents / agentic systems | 13 | 41% |
| 5 | AWS | 13 | 41% |
| 7 | API design (REST, gRPC) | 12 | 38% |
| 8 | Go | 11 | 34% |
| 8 | CI/CD | 11 | 34% |
| 8 | Docker / containers | 11 | 34% |
| 11 | TypeScript | 10 | 31% |
| 11 | Terraform / IaC | 10 | 31% |
| 11 | Security / IAM / authentication | 10 | 31% |
| 14 | GCP | 9 | 28% |
| 14 | SQL / relational databases | 9 | 28% |
| 14 | AI tools expected in daily work | 9 | 28% |
| 17 | LLMs | 8 | 25% |
| 17 | RAG / retrieval / vector search | 8 | 25% |
| 17 | Event-driven / messaging (Kafka, Pub/Sub, SQS) | 8 | 25% |
| 20 | Java / Kotlin | 7 | 22% |

**Next:** LLM or agent evals (5), React (5), algorithms named (5), MCP (4), Linux (4).

## Top 10 experience requirements (n=32)

Items 1, 2, 4, 6, 7, 8 and 10 are my own reading of each posting rather than keyword counts.

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | System design or architecture ownership | 30 | 94% |
| 2 | Stated years of experience | 25 | 78% |
| 3 | Mentoring or coaching | 18 | 56% |
| 4 | Degree named (usually "or equivalent") | 18 | 56% |
| 5 | Distributed or large-scale systems | 17 | 53% |
| 6 | Technical leadership across teams | 15 | 47% |
| 7 | Healthcare, GxP or safety-critical context (required or preferred) | 11 | 34% |
| 8 | Office attendance stated (25% to 5 days) | 11 | 34% |
| 9 | On-call or incident work | 8 | 25% |
| 10 | Production LLM, agent or applied-AI experience as a requirement | 6 | 19% |

- **Explicit GxP:** 3 postings (GRAIL, Formation Bio, Exelixis).
- **Remote-eligible among those read:** Affirm, Freenome, Natera, Cohere, Rad AI (prefers San Francisco on-site).

## Senior vs Staff vs Principal

| Level | Read | Min years (median) | Base midpoint (median) | What the postings emphasise |
|---|---|---|---|---|
| Senior | 14 | 5 (range 5–8, n=10) | $230K (n=13) | Own a service or project end to end; ship and operate it; some mentoring |
| Staff | 9 | 8 (range 8–12, n=7) | $254K (n=9) | Set a team or area's technical strategy; lead work across teams |
| Principal | 6 | 10 (range 6–15, n=5) | $238K (n=6) | Architecture and standards for a platform or product, still hands-on |

- **Staff scope in their words:** Affirm asks for "technical strategy for your team on a year-long time scale". GRAIL says Staff leads "across multiple systems and teams" and "multi-quarter initiatives", while Senior owns "significant technical initiatives".
- **Principal scope:** AWS (AgentCore) wants 12+ years and 8+ leading design; NVIDIA wants 15+ years with 3+ at staff or principal level.
- **"Principal" varies by company.** Palo Alto Networks accepts 6 years with a bachelor's degree. Oracle's range starts at $114.6K. This is why the Principal median sits below Staff.
- **Excluded from this table:** GRAIL, Snorkel AI and Seer (hired at Senior or Staff). Genentech's degree-based minimum is left out of the Senior years figure.

## Emerging / rising signals

- **Building the platform agents run on.**
  - Snowflake Cortex Tools: governs "MCP, tools, and other agentic actions", including authorization and validation.
  - AWS: Principal Engineer for AgentCore (runtime, memory, identity, gateway, observability).
  - Applied Intuition: "sandboxed execution environments for agentic and untrusted workloads".
  - Snorkel AI: moving to an "agent first platform".
- **Agent evaluation.** Deloitte wants trajectory and task-level evals with "deployment eval gates". Exelixis wants automated tests for tool use, agent behavior and safety. Rippling wants evaluation systems for generative AI.
- **Agents inside regulated work.** Formation Bio wants provenance, audit trails and human review. Exelixis lists auditability and "measurable autonomy". Ambry/Tempus runs agents beside a clinical rules engine.
- **AI-assisted development as an expectation.** Lila: "Hands on experience using AI coding assistants … is required." Cloudflare: "Use AI tools extensively". Formation Bio: "a core part of the role". GRAIL and Roche ask for it too.
- **MCP by name:** Snowflake, Deloitte, Exelixis, Roche.
- **GPU and AI infrastructure:** Cohere (petabyte storage feeding thousands of GPUs), Roku (self-hosted LLM inference), Applied Intuition (GPU workloads, nice to have).

## Salary (base ranges, 30 of 32 read)

| Level | n | Median midpoint | Lowest midpoint | Highest midpoint |
|---|---|---|---|---|
| Senior | 13 | $230K | $180K (Ambry) | $365K (Roku, $350K–$380K) |
| Staff | 9 | $254K (Google) | $219K (Imperative Care) | $515K (Anthropic, $405K–$625K) |
| Principal | 6 | $238K | $175K (Oracle, $114.6K–$234.6K) | $385K (NVIDIA, $262.5K–$507K) |
| Senior/Staff | 2 | n/a | GRAIL ($136K–$224K across both levels) | Snorkel AI ($220K–$300K) |

- **No range:** Natera, Seer.
- Midpoints are of published ranges, not offers. Some ranges are very wide (Deloitte $110.7K–$372.9K).

## Fit for Jerry

**What matches:** Python (56%), AWS (41%), Docker (34%), Terraform/IaC (31%), agentic AI (41%) and AI-assisted development (28%). The healthcare and GxP roles reward the validation background.

**Top skill gaps:**
1. **Kubernetes (56%).** The biggest gap. GRAIL, Roche, Lila, Heartflow and Rad AI all want it.
2. **Observability and on-call (63% / 25%).** Prometheus, Grafana and OpenTelemetry come up repeatedly.
3. **Go or TypeScript (34% / 31%).** GRAIL also wants React.
4. **Distributed systems at scale (53%).** The 7,000+ sample genomics pipeline is the best evidence; frame it around scale, failure handling and cost.
5. **Agent evals and MCP in production (16% / 13%).** A short write-up of a Claude Code agent built at Genentech, with how it was tested, would help. The profile lists an MCP course.

**Five best matches:**

| # | Posting | Why | Watch out for |
|---|---|---|---|
| 1 | [Exelixis — Senior Staff Engineer, AI and Agentic](https://www.linkedin.com/jobs/view/senior-staff-engineer-ai-and-agentic-at-exelixis-4497289718) (Alameda, $213K–$270K) | Agent platforms, MCP, coding agents, evals; GxP and 21 CFR Part 11 preferred | East Bay commute; the posting does not state office days |
| 2 | [GRAIL — Senior or Staff, Lab Software](https://www.linkedin.com/jobs/view/senior-or-staff-software-engineer-lab-software-%235021-at-grail-4496955837) (Sunnyvale, 60% on-site) | South Bay; GxP, LIMS, NGS lab, Python, AWS, AI tools | Kubernetes, React, on-call; lower pay band |
| 3 | [Roche Sequencing — Principal DevOps Engineer](https://roche.wd3.myworkdayjobs.com/roche-ext/job/Santa-Clara/Principal-DevOps-Engineer_202611-129917) (Santa Clara, $143.8K–$267K) | Internal move; genomics, Python, IaC, Claude and MCP, regulated domain | Wants deep Linux, Kubernetes, networking and bare-metal skills; tier-3 on-call |
| 4 | [Genentech — Senior Scientific SWE, Analytics and Workflows](https://www.linkedin.com/jobs/view/senior-scientific-software-engineer-analytics-and-workflows-at-genentech-4490041407) (South San Francisco, 3 days, $142.5K–$264.7K) | Internal move; Python, R, genomics, agentic tooling | Longer commute; Senior level, not a step up in title |
| 5 | [Freenome — Staff Software Engineer](https://job-boards.greenhouse.io/freenome/jobs/8950631002) (remote, $188K–$270K) | Remote; Python, Terraform/Pulumi, regulated diagnostics | "Typically 12 years" of software development; frontend and backend work |

**Also worth a look:**
- [Formation Bio](https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4498842247): strong GxP and agentic fit, but it asks for experience shipping software used in a clinical trial, which the profile does not show. It also prioritises New York and Boston.
- [Lila Sciences](https://www.linkedin.com/jobs/view/senior-software-engineer-data-at-lila-sciences-4419451247): AWS, Terraform, Python and scientific data; Kubernetes and React; San Francisco.

**Skip:** Imperative Care (requires robotics algorithm development). Amazon DSP, Databricks and Rippling HR name algorithms as a requirement; Google lists it as preferred.

## Sources and limits

- **LinkedIn guest-search CLI:** 13 queries (Senior, Staff, Principal, platform, infrastructure, agentic AI, ML, bioinformatics, GxP, two remote-US), with 11 re-run to collect links. The two remote-US queries returned mostly out-of-area listings, which I left out.
- **Built In:** 1 search (San Jose). **Greenhouse:** 2 searches (the 10x Genomics board was not found). **Ashby:** 2 searches (the `cursor` and `fireworksai` boards were not found). **Lever:** 1 search. **Workday:** pharma and biotech searches.
- **Levels.fyi:** failed with HTTP 405. WebSearch was not used.
- **I did not open links to confirm postings are still live.**
- **Possibly stale:** the Deloitte description says "Recruiting for this role ends on 8/31/2026" although the search dates it 2026-12-07.
- **Date quirk:** LinkedIn dates the Ambry posting 2026-12-08, a day after this report.

## All postings

Level is read from the title. Salary is shown where I read it in the description or the source listed it; "—" means not read or not published. Built In dates are the site's relative wording.

| Company | Title | Level | Location | Posted | Salary | Link |
|---|---|---|---|---|---|---|
| Genentech | Senior Scientific Software Engineer, Analytics and Workflows | Senior | South San Francisco | 2026-12-03 | $142.5K–$264.7K | https://www.linkedin.com/jobs/view/senior-scientific-software-engineer-analytics-and-workflows-at-genentech-4490041407 |
| Genentech | Sr. AI Scientist, Agentic Science/Generative Models | Senior (scientist) | South San Francisco | 2026-12-04 | — | https://www.linkedin.com/jobs/view/sr-ai-scientist-agentic-science-generative-models-ai-for-biology-translation-aibt-at-genentech-4451550391 |
| Roche / Genentech | Principal DevOps Engineer | Principal | Santa Clara | 2026-12-04 | $143.8K–$267K | https://roche.wd3.myworkdayjobs.com/roche-ext/job/Santa-Clara/Principal-DevOps-Engineer_202611-129917 |
| GRAIL | Senior or Staff Software Engineer, Lab Software | Senior/Staff | Sunnyvale | 2026-12-02 | $136K–$224K | https://www.linkedin.com/jobs/view/senior-or-staff-software-engineer-lab-software-%235021-at-grail-4496955837 |
| Exelixis | Senior Staff Engineer - AI and Agentic | Sr Staff | Alameda | 2026-12-02 | $213K–$270K | https://www.linkedin.com/jobs/view/senior-staff-engineer-ai-and-agentic-at-exelixis-4497289718 |
| Formation Bio | Senior Software Engineer II, Trial Engine | Senior | San Francisco | 2026-12-05 | $213.5K–$267K | https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4498842247 |
| Ambry Genetics / Tempus AI | Senior Software Engineer, Eval Engine (also [Tempus listing](https://www.linkedin.com/jobs/view/senior-software-engineer-eval-engine-at-tempus-ai-4446434863)) | Senior | Redwood City | 2026-12-08 | $160K–$200K | https://www.linkedin.com/jobs/view/senior-software-engineer-eval-engine-at-ambry-genetics-4498675114 |
| Lila Sciences | Senior Software Engineer, Data | Senior | San Francisco | 2026-12-05 | $144K–$270K | https://www.linkedin.com/jobs/view/senior-software-engineer-data-at-lila-sciences-4419451247 |
| Natera | Senior Software Engineer, Test Automation | Senior | US remote | 2026-12-01 | — | https://job-boards.greenhouse.io/natera/jobs/6272204004 |
| Freenome | Staff Software Engineer | Staff | Remote | 2026-12-02 | $188.3K–$270.4K | https://job-boards.greenhouse.io/freenome/jobs/8950631002 |
| Heartflow | Senior Platform Engineer (Compute Migration) | Senior | San Francisco | 2026-12-07 | $180K–$215K | https://www.linkedin.com/jobs/view/senior-platform-engineer-compute-migration-at-heartflow-4461928969 |
| Rad AI | Senior Software Engineer, Infrastructure | Senior | San Francisco / US remote | 2026-12-02 | $150K–$224K | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-at-rad-ai-4495132886 |
| Imperative Care | Staff Software Engineer, Robotics | Staff | Campbell | 2026-12-07 | $207K–$230K | https://www.linkedin.com/jobs/view/staff-software-engineer-robotics-at-imperative-care-4427903190 |
| Ambience Healthcare | Staff Software Engineer, Distributed Systems | Staff | San Francisco | 2026-12-07 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-distributed-systems-at-ambience-healthcare-4368440772 |
| Siemens Healthineers | Sr Software Engineer | Senior | Palo Alto | 2026-12-07 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-at-siemens-healthineers-4489702175 |
| Plenful | Senior Full-Stack Engineer | Senior | SF Bay Area | 2026-12-05 | — | https://www.linkedin.com/jobs/view/senior-full-stack-engineer-at-plenful-4443621839 |
| Hippocratic AI | AI Engineer (Senior to Principal) | Senior–Principal | Menlo Park | 2026-12-02 | — | https://www.linkedin.com/jobs/view/ai-engineer-senior-staff-senior-staff-principal-at-hippocratic-ai-4408579790 |
| Deloitte | Senior Agentic AI Engineer — Healthcare AI (also [San Jose](https://www.linkedin.com/jobs/view/senior-agentic-ai-engineer-%E2%80%94-healthcare-ai-at-deloitte-4475068100)) | Senior | San Francisco | 2026-12-07 | $110.7K–$372.9K | https://www.linkedin.com/jobs/view/senior-agentic-ai-engineer-%E2%80%94-healthcare-ai-at-deloitte-4475048873 |
| Snowflake | Senior Software Engineer - Cortex Tools | Senior | Menlo Park | 2026-12-07 | $230K–$330.6K | https://www.linkedin.com/jobs/view/senior-software-engineer-cortex-tools-at-snowflake-4499404597 |
| Cloudflare | Senior Software Engineer, R2 Metadata | Senior | San Francisco | 2026-12-07 | $194K–$266K | https://www.linkedin.com/jobs/view/senior-software-engineer-r2-metadata-at-cloudflare-4481037817 |
| Databricks | Senior Software Engineer - Backend | Senior | San Francisco | 2026-12-07 | $166K–$225K | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-databricks-4297739861 |
| Databricks | Senior Software Engineer - Backend | Senior | Mountain View | 2026-12-07 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-databricks-4297756001 |
| Databricks | Senior Software Engineer - Infrastructure and Tools | Senior | San Francisco | 2026-12-05 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-and-tools-at-databricks-4297760007 |
| Applied Intuition | Senior Software Engineer - Cloud Infrastructure | Senior | Sunnyvale | 2026-12-04 | $190K–$270K | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-infrastructure-at-applied-intuition-4463589035 |
| Roku | Senior Software Engineer, Entertainment Assistant AI/ML Platform | Senior | San Jose | 2026-12-07 | $350K–$380K | https://www.linkedin.com/jobs/view/senior-software-engineer-roku-entertainment-assistant-ai-ml-platform-at-roku-4499428587 |
| Rippling | Senior Software Engineer, Backend Full Stack - HR | Senior | San Francisco | 2026-12-07 | $180K–$280K | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-full-stack-hr-product-at-rippling-4499459576 |
| Rippling | Senior Software Engineer, Backend - HR | Senior | San Francisco | 2026-12-07 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-hr-product-at-rippling-4499448820 |
| Rippling | Staff Machine Learning Engineer - AI Cloud | Staff | San Francisco | 2026-12-01 | $198K–$330K | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-ai-cloud-at-rippling-4497237534 |
| Okta | Staff Software Engineer, Core Infrastructure | Staff | San Francisco | 2026-12-07 | $194K–$267K | https://www.linkedin.com/jobs/view/staff-software-engineer-core-infrastructure-at-okta-4496813368 |
| Snorkel AI | Senior / Staff Software Engineer — Platform | Senior/Staff | San Francisco | 2026-12-07 | $220K–$300K | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-%E2%80%94-platform-at-snorkel-ai-4454135614 |
| Seer (staffing) | Senior/Staff Cloud Infrastructure Engineer | Senior/Staff | San Francisco | 2026-12-07 | — | https://www.linkedin.com/jobs/view/senior-staff-cloud-infrastructure-engineer-at-seer-4499261907 |
| Cohere | Staff Software Engineer, Data Infrastructure | Staff | San Francisco | 2026-12-07 | $245K–$335K | https://www.linkedin.com/jobs/view/staff-software-engineer-data-infrastructure-at-cohere-4489756366 |
| Google | Staff Software Engineer, Infrastructure, Cloud AI | Staff | San Francisco / Sunnyvale | 2026-12-07 | $207K–$300K | https://www.linkedin.com/jobs/view/staff-software-engineer-infrastructure-google-cloud-ai-at-google-4498420342 |
| Google | Staff Software Engineer, Infrastructure, Cloud Runtimes | Staff | Sunnyvale | 2026-12-03 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-infrastructure-google-cloud-runtimes-at-google-4489059527 |
| Google | Staff Software Engineer, Pixel Graphics GPU | Staff | Mountain View | 2026-12-07 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-pixel-graphics-gpu-software-at-google-4498465684 |
| Google | Senior Software ML Engineer, GenAI, Gemini Enterprise | Senior | Sunnyvale | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-ml-engineer-ai-ml-genai-gemini-enterprise-at-google-4481135601 |
| Affirm | Staff Software Engineer, Backend (Identity Decisioning) | Staff | Palo Alto (remote-first) | 2026-12-05 | $230K–$290K | https://www.linkedin.com/jobs/view/4471539288 |
| Affirm | Staff Software Engineer, Full Stack (App Experience) (also [San Jose](https://www.linkedin.com/jobs/view/staff-software-engineer-full-stack-app-experience-at-affirm-4497570715)) | Staff | Palo Alto | 2026-12-04 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-full-stack-app-experience-at-affirm-4497566851 |
| Anthropic | Staff+ Software Engineer, Internal Tooling Platform | Staff+ | San Francisco | 2026-12-02 | $405K–$625K | https://job-boards.greenhouse.io/anthropic/jobs/5499334008 |
| Palo Alto Networks | Principal Software Engineer (Full Stack, Prisma Browser) | Principal | Santa Clara | 2026-12-07 | $156.4K–$253K | https://www.linkedin.com/jobs/view/principal-software-engineer-full-stack-prisma-browser-at-palo-alto-networks-4496817398 |
| Palo Alto Networks | Sr Principal Software Engineer - ADEM Agent | Sr Principal | Santa Clara | 2026-12-03 | — | https://www.linkedin.com/jobs/view/sr-principal-software-engineer-adem-agent-client-endpoint-focus-at-palo-alto-networks-4385704560 |
| Amazon | Principal Software Engineer, Amazon DSP | Principal | Palo Alto | 2026-12-07 | $230.1K–$311.2K | https://www.linkedin.com/jobs/view/principal-software-engineer-amazon-dsp-demand-side-platform-%E2%80%94-advertising-at-amazon-4456723075 |
| AWS | Principal Software Engineer (AgentCore) | Principal | Santa Clara | 2026-12-02 | $230.1K–$311.2K | https://www.linkedin.com/jobs/view/principal-software-engineer-at-amazon-web-services-aws-4481565650 |
| AWS | Principal Engineer, multiple locations | Principal | Sunnyvale | 2026-12-04 | — | https://www.linkedin.com/jobs/view/principal-engineer-amazon-multiple-locations-usa-global-specialty-recruiting-team-at-amazon-web-services-aws-4455921774 |
| Oracle | Principal Software Engineer, Core Infrastructure | Principal | Santa Clara | 2026-12-03 | $114.6K–$234.6K | https://www.linkedin.com/jobs/view/principal-software-engineer-core-infrastructure-at-oracle-4478698820 |
| Oracle | Principal Software Engineer, Core Infrastructure | Principal | Santa Clara | 2026-12-05 | — | https://www.linkedin.com/jobs/view/principal-software-engineer-core-infrastructure-at-oracle-4498871768 |
| Oracle | Senior Principal Platform Software Engineer | Sr Principal | Santa Clara | 2026-12-05 | — | https://www.linkedin.com/jobs/view/senior-principal-platform-software-engineer-at-oracle-4498881124 |
| NVIDIA | Principal Software Engineer - Employee Productivity | Principal | Santa Clara | 2026-12-05 | $262.5K–$507K | https://www.linkedin.com/jobs/view/principal-software-engineer-employee-productivity-at-nvidia-4446883704 |
| NVIDIA | Senior Software Engineer — MD Simulation Engineering | Senior | Santa Clara | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-md-simulation-engineering-at-nvidia-4418218509 |
| NVIDIA | Senior Software Engineer — cuEquivariance | Senior | Santa Clara | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-cuequivariance-at-nvidia-4417504875 |
| NVIDIA | Senior Storage Software Engineer, DGXC Data Services | Senior | Santa Clara | 2026-12-05 | — | https://www.linkedin.com/jobs/view/senior-storage-software-engineer-dgxc-data-services-at-nvidia-4436254969 |
| SAP | Principal AI Developer, Industry AI | Principal | Palo Alto | 2026-12-06 | — | https://www.linkedin.com/jobs/view/principal-ai-developer-industry-ai-at-sap-4472585123 |
| Intuit | Senior Software Engineer – AI | Senior | Mountain View | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%93-ai-at-intuit-4497800471 |
| Docusign | Senior Software Engineer - AI | Senior | San Francisco | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ai-at-docusign-4465111236 |
| NiCE | Senior Software Engineer, AI, Actimize | Senior | Santa Clara | 2026-12-07 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ai-actimize-at-nice-4496816432 |
| Skyrocket Ventures | Senior Software Engineer - LLM and Agentic AI Applications | Senior | SF Bay Area | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-llm-and-agentic-ai-applications-profitable-ai-startup-at-skyrocket-ventures-4496994436 |
| Scale AI | Senior Quality Software Engineer, Agentic Applications | Senior | San Francisco | 2026-12-01 | — | https://job-boards.greenhouse.io/scaleai/jobs/4758377005 |
| Walmart Global Tech | Senior Software Engineer - Backend | Senior | Sunnyvale | 2026-12-01 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-walmart-global-tech-4416365897 |
| Walmart Global Tech | Senior/Software Engineer III - Backend, Marketplace | Senior | Sunnyvale | 2026-12-01 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-iii-backend-marketplace-at-walmart-global-tech-4337350291 |
| Walmart Global Tech | Senior Software Engineer (on-site hiring event) | Senior | Sunnyvale | 2026-12-07 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-sunnyvale-on-site-hiring-event-at-walmart-global-tech-4409228472 |
| Walmart Global Tech | Staff Software Engineer | Staff | Sunnyvale | 2026-12-07 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-walmart-global-tech-4454161926 |
| Walmart | Senior Software Engineer | Senior | Sunnyvale | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-walmart-4337360703 |
| Walmart | Senior Software Engineer | Senior | Sunnyvale | 2026-12-07 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-walmart-4408433433 |
| Robinhood | Senior Software Engineer, Backend | Senior | Menlo Park | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-robinhood-4414034567 |
| Robinhood | Senior Software Engineer, Developer Infrastructure | Senior | Menlo Park | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-developer-infrastructure-i5-at-robinhood-4495138128 |
| MongoDB | Senior Software Engineer, Atlas Clusters Security | Senior | Palo Alto | 2026-12-01 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-atlas-clusters-security-at-mongodb-4481294931 |
| SpaceX Super Intelligence | Sr. Software Engineer, Real-Time Storage | Senior | Palo Alto | 2026-12-02 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-real-time-storage-at-spacex-super-intelligence-4497692308 |
| SpaceX | Sr. Software Engineer, AI Infrastructure (Starshield) | Senior | Palo Alto | 2026-12-02 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-ai-infrastructure-starshield-at-spacex-4497801087 |
| General Motors | Senior Software Engineer, AV Frameworks | Senior | Sunnyvale | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-av-frameworks-at-general-motors-4490584179 |
| General Motors | Senior Software Engineer | Senior | Sunnyvale (hybrid) | 4 days ago | $171K–$261K | https://builtin.com/job/senior-software-engineer/12818341 |
| General Motors | Senior Software Engineer - Virtual Cloud Platform | Senior | Mountain View and others | 7 days ago | $129K–$198K | https://builtin.com/job/senior-software-engineer-virtual-cloud-platform/12628027 |
| General Motors | Distinguished Engineer / Staff, SaaS & Cloud Platform | Staff/Distinguished | Mountain View | 2026-12-02 | — | https://www.linkedin.com/jobs/view/distinguished-engineer-staff-saas-cloud-platform-at-general-motors-4497859338 |
| ClickHouse | Senior Software Engineer - Cloud Operator | Senior | San Francisco | 2026-12-01 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-operator-at-clickhouse-4496671451 |
| Thistle | Senior Software Engineer | Senior | Vacaville | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-thistle-4481504160 |
| Zoox | Senior Software Engineer, Continuous Deployment | Senior | Foster City | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-continuous-deployment-at-zoox-4473589568 |
| Zoox | Senior Software Engineer - Software Core Tools | Senior | Foster City / San Diego | 2026-12-03 | $191K–$240K | https://jobs.lever.co/zoox/894881b8-3b4d-405b-bb77-d11fd0ce4583 |
| Zoox | Senior Software Engineer - Simulation Data Platform | Senior | Foster City | 2026-12-03 | $230K–$277K | https://jobs.lever.co/zoox/17553007-7510-462d-b51f-be00606f7265 |
| Zoox | Senior / Staff ML Engineer - Planning | Senior/Staff | Foster City and others | 2026-12-03 | $254K–$366K | https://jobs.lever.co/zoox/1394e247-f0fe-47eb-bafd-f2e26ac50138 |
| VSCO | Senior Software Engineer, Infrastructure | Senior | San Francisco | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-at-vsco%C2%AE-4464161142 |
| Philo | Sr. Backend Software Engineer (Infrastructure / ML Ops) | Senior | San Francisco | 2026-12-04 | — | https://www.linkedin.com/jobs/view/sr-backend-software-engineer-infrastructure-ml-ops-at-philo-4484542446 |
| DTEX | Sr Platform Engineer | Senior | Fremont | 2026-12-03 | — | https://www.linkedin.com/jobs/view/sr-platform-engineer-at-dtex-4497341200 |
| ID.me | Senior Software Development Engineer - Biometrics | Senior | SF Bay Area | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-development-engineer-biometrics-and-credentials-at-idme-4489995686 |
| EngRadar | Senior Software Engineer, Digital Experiences | Senior | Menlo Park | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-digital-experiences-at-engradar-4498951120 |
| RheoSense | Senior Software Engineer | Senior | San Ramon | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-rheosense-inc-4498527396 |
| Yield Engineering Systems | Sr. Software Engineer | Senior | Fremont | 2026-12-02 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-at-yield-engineering-systems-4491760754 |
| Stripe | Staff Software Engineer, Code Forge | Staff | San Francisco | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-code-forge-at-stripe-4491041439 |
| Scribe | Staff Backend Engineer | Staff | San Francisco | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-backend-engineer-at-scribe-4472371702 |
| Orb | Staff Software Engineer, Infrastructure | Staff | San Francisco | 2026-12-04 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-infrastructure-at-orb-4497563818 |
| Notable | Staff Software Engineer - Cloud Infrastructure | Staff | San Mateo | 2026-12-02 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-and-applications-at-notable-4386877210 |
| Block | Staff Software Engineer, Cards (also [San Jose](https://www.linkedin.com/jobs/view/staff-software-engineer-cards-at-block-4494876947)) | Staff | Oakland | 2026-12-01 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-cards-at-block-4494887430 |
| Cash App | Staff Software Engineer, Financial Platform - Issuing (also [San Jose](https://www.linkedin.com/jobs/view/staff-software-engineer-financial-platform-issuing-at-cash-app-4463916095)) | Staff | Oakland | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-financial-platform-issuing-at-cash-app-4463493703 |
| Gusto | Staff Software Engineer, Retirement Financial Platform | Staff | SF Bay Area | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-retirement-financial-platform-at-gusto-4474578481 |
| Signify Technology | Staff Software Engineer | Staff | San Francisco | 2026-12-02 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-signify-technology-4496946019 |
| Jack | Staff Software Engineer | Staff | San Francisco | 2026-12-07 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-jack-4497720876 |
| Raydar | Staff Software Engineer | Staff | San Francisco | 2026-12-07 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-raydar-4499427054 |
| Ironsite | Staff Platform Engineer | Staff | San Francisco | 2026-12-07 | — | https://www.linkedin.com/jobs/view/staff-platform-engineer-at-ironsite-4499417714 |
| Rivian | Staff Software Engineer, Cloud Infrastructure, Autonomy | Staff | Palo Alto | 2026-12-01 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-autonomy-at-rivian-4369181179 |
| Rivian | Sr. Staff Software Engineer, Pose and Localization | Sr Staff | Palo Alto | 2026-12-07 | — | https://www.linkedin.com/jobs/view/sr-staff-software-engineer-pose-localization-calibration-autonomy-at-rivian-4400008594 |
| Rivian | Sr. Staff Engineer, Post-Training | Sr Staff | Palo Alto | 2026-12-04 | — | https://www.linkedin.com/jobs/view/sr-staff-engineer-post-training-at-rivian-4497384857 |
| Rivian | Staff ML Engineer - Large Driving Model | Staff | Palo Alto | 2026-12-03 | — | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-large-driving-model-ldm-motion-planning-autonomy-at-rivian-4481143187 |
| Whatnot | Sr/Staff ML Engineer, Applied AI | Senior/Staff | San Francisco | 2026-12-03 | — | https://www.linkedin.com/jobs/view/sr-staff-machine-learning-engineer-applied-ai-at-whatnot-4489033743 |
| Snap | Staff ML Engineer, Content Ranking | Staff | Palo Alto | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-content-ranking-foundation-level-6-at-snap-inc-4498831671 |
| Snap | Staff ML Engineer, Content Ranking | Staff | Sunnyvale | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-content-ranking-foundation-level-6-at-snap-inc-4498849138 |
| Reddit | Staff ML Engineer, Ads Creative Effectiveness | Staff | San Francisco | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-ads-creative-effectiveness-at-reddit-inc-4475074987 |
| Pinterest | Staff ML Engineer, Ads Bidding | Staff | San Francisco | 2026-12-02 | — | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-ads-bidding-pacing-at-pinterest-4473562720 |
| Tesla | Staff Growth Engineer, Strategy & Analysis | Staff | Palo Alto | 2026-12-04 | — | https://www.linkedin.com/jobs/view/staff-growth-engineer-strategy-analysis-robotaxi-at-tesla-4497374136 |
| Shield | Staff AI/ML Engineer, Edge Intelligence | Staff | San Francisco | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-ai-ml-engineer-edge-intelligence-r6292-at-shield-4491033835 |
| CoffeeSpace | Staff/Principal Software Engineer | Staff/Principal | San Francisco | 2026-12-04 | $217K–$380K (from title) | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-%24217k-%24380k-%2B-equity-ai-powered-go-to-market-platform-at-coffeespace-4498840089 |
| Jobgether | Staff / Principal Software Engineer (remote) | Staff/Principal | SF Bay Area | 2026-12-02 | — | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-remote-san-francisco-bay-area-at-jobgether-4495130890 |
| Figure | Senior/Staff Software Engineer, Development Productivity | Senior/Staff | San Jose | 2026-12-03 | — | https://job-boards.greenhouse.io/figureai/jobs/4733823006 |
| Latitude AI | Senior Software Engineer - ML, Autonomy Behavior | Senior | Palo Alto and others | 2026-12-02 | — | https://job-boards.greenhouse.io/latitude/jobs/8439533 |
| SF Compute | Senior Software Engineer - Billing | Senior | San Francisco | 2026-12-03 | $220K–$300K | https://jobs.ashbyhq.com/sfcompute/d700d817-875e-4152-940f-1132d9883210 |
| Box | Senior Software Engineer, Desktop | Senior | Redwood City (hybrid) | 3 days ago | $199K–$248K | https://builtin.com/job/senior-software-engineer-desktop/12891596 |
| Box | Senior Software Engineer, Partner Integrations | Senior | Redwood City (hybrid) | 4 days ago | $199K–$248K | https://builtin.com/job/senior-software-engineer-partner-integrations/12823079 |
| Box | Senior Software Engineer, Identity & Security Foundation | Senior | Redwood City (hybrid) | 7 days ago | $199K–$248K | https://builtin.com/job/senior-software-engineer-identity-security-foundation-isf/12700958 |
| Box | Senior Software Engineer, Network as a Service | Senior | Redwood City (hybrid) | 7 days ago | $199K–$248K | https://builtin.com/job/senior-software-engineer-network-service-naas/12700959 |
| CrowdStrike | Sr. Software Engineer - Exposure Management | Senior | Sunnyvale (hybrid) | 7 days ago | $140K–$240K | https://builtin.com/job/sr-software-engineer-exposure-management-hybrid-sunnyvale/12629376 |
| PwC | Senior Software Engineer | Senior | Bay Area and others | 5 days ago | $95K–$106K | https://builtin.com/job/senior-software-engineer/12761343 |
| Cohere Health | Sr. Software Engineer, Data Platform | Senior | US remote | Yesterday | $135K–$160K | https://builtin.com/job/sr-software-engineer-data-platform/12944458 |
| Engine | Senior Software Engineer, AI Platform | Senior | US remote | Yesterday | $135K–$187K | https://builtin.com/job/sr-ai-platform-engineer/12942011 |
| Toast | Senior Software Engineer, Business Map | Senior | US remote | Reposted 4 days ago | $159K–$254K | https://builtin.com/job/senior-software-engineer-business-map/12115742 |
| NinjaTrader | Sr. Software Engineer II, FCM | Senior | US remote/hybrid | 4 days ago | $96K–$192K | https://builtin.com/job/sr-software-engineer-ii-fcm/12845625 |
| NinjaTrader | Sr. Software Engineer I, Evaluation Services | Senior | US remote/hybrid | 4 days ago | $96K–$192K | https://builtin.com/job/sr-software-engineer-i-evaluation-services-scala/12845624 |
| Shield | Senior Software Engineer - Internal Tools | Senior | US remote | 5 days ago | $132K–$200K | https://builtin.com/job/senior-software-engineer-internal-tools/12785407 |
| Coinbase | Senior Software Engineer, TRUST Network | Senior | San Francisco / US remote | 2026-12-07 | $186K–$219K | https://www.linkedin.com/jobs/view/senior-software-engineer-trust-network-at-coinbase-4489770620 |
| Coinbase | Senior Software Engineer, Test Infrastructure | Senior | US remote | 2026-12-03 | $186K–$219K | https://www.coinbase.com/careers/positions/7964406?gh_jid=7964406 |
| Coinbase | Staff Software Engineer, Security Platform | Staff | US remote | 2026-12-03 | — | https://www.coinbase.com/careers/positions/8431811?gh_jid=8431811 |
| Coinbase | Senior Software Engineer | Senior | US remote | 5 days ago | $186K–$219K | https://builtin.com/job/senior-software-engineer/12804991 |
| Coinbase | Senior Software Engineer, Certificates Management | Senior | US remote | 5 days ago | $186K–$219K | https://builtin.com/job/senior-software-engineer-certificates-management/12804994 |
| Coinbase | Senior Software Engineer, Native Mobile | Senior | US remote | 5 days ago | $186K–$219K | https://builtin.com/job/senior-software-engineer-native-mobile/12805004 |
| Coinbase | Senior Software Engineer, Backend (Consumer - Risk) | Senior | US remote | 5 days ago | $186K (as listed) | https://builtin.com/job/senior-software-engineer-backend-consumer-risk/12804993 |
| Coinbase | Senior Software Engineer, Core Reliability | Senior | US remote | 5 days ago | $186K–$219K | https://builtin.com/job/senior-software-engineer-core-reliability/12804996 |
| Coinbase | Senior Software Engineer, Mobile QA | Senior | US remote | 5 days ago | $186K–$219K | https://builtin.com/job/senior-software-engineer-mobile-qa/12805001 |
| Coinbase | Senior Software Engineer (Institutional, Foundations) | Senior | US remote | 5 days ago | $208K–$219K | https://builtin.com/job/senior-software-engineer-institutional-foundations/12804998 |
| Coinbase | Senior Software Engineer - Data Platform | Senior | US remote | 5 days ago | $186K–$219K | https://builtin.com/job/senior-software-engineer-data-platform/12804999 |
| Coinbase | Senior Software Engineer, Financial Integrity | Senior | US remote | 5 days ago | $186K–$219K | https://builtin.com/job/senior-software-engineer-financial-integrity/12804997 |
