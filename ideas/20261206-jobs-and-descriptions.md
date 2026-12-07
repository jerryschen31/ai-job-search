# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-06

## Summary

- **Postings listed:** 90 distinct rows (89 from LinkedIn, 1 from Ashby). Searches were limited to the last 7 days. Some were in the 12-05 report and came back again; I did not count the overlap.
- **Full descriptions read:** 25. Counts below use n=25, so one posting is 4 points.
  - All 25 came from the LinkedIn `detail` command.
  - **Some reads were partial.** The CLI output is long, so I read the first ~4,500 characters, the last ~3,000, or a middle slice of each. Skill counts are therefore a floor, and a missing salary can mean "not in the slice I read".
  - Levels read: 13 Senior-titled (including GRAIL's "Senior or Staff"), 7 Staff-titled, 4 Principal or Senior Principal, and 1 Staff-level title from a recruiter (Signify).
  - Pay: 14 of 25 had a published range in the part I read.
- **Sources used:**
  - **LinkedIn guest-search CLI:** 14 queries, 10 results each. Senior, Staff and Principal over 7 days. Staff and Senior over the last 24 hours. Platform/infrastructure, ML, biotech, and agentic AI keyword searches. Two "remote / United States" Python searches returned only on-site roles outside the Bay Area or non-US roles, so I dropped them.
  - **Greenhouse CLI:** 1 search (Senior SWE, California, 7 days). It returned no results.
  - **Ashby CLI:** 2 searches. Only one Senior-titled row (SF Compute); the rest were OpenAI "Software Engineer" roles, which I left out. Two org boards (`cursor`, `fireworksai`) returned "not found".
  - **Not used:** Lever, Workday, Built In, Levels.fyi, Muse, Remotive, WebSearch/WebFetch.
- **The sample is not random.** I chose the 25 descriptions to read: infrastructure and platform roles, agentic AI roles, biotech and healthcare roles, and a few large-company backend roles.
- **Headline findings:**
  - **Distributed systems (60%) and Python (56%) lead the skills.** AWS (44%) is next, then Kubernetes and observability (36% each).
  - **Staff pay is clearly above Senior pay:** the median midpoint is about $260K for Staff (n=7) against about $213K for Senior (n=7).
  - **Agentic AI is in the job content, not yet in the requirements.** 5 of 25 roles (20%) build agents. Together AI wants agent evals; Okta's stack names Amazon Bedrock AgentCore and the Claude Agent SDK. Nobody names MCP or Claude Code.
  - **South Bay biotech roles exist this week:** GRAIL (Sunnyvale, GxP lab software) and Genentech (South San Francisco, Python/R with agentic tooling).

## Change since last report (2026-12-05)

| Signal | 12-05 (n=29) | 12-06 (n=25) |
|---|---|---|
| Python | 45% | 56% |
| Kubernetes | 41% | 36% |
| AWS named | 28% | 44% |
| Observability / monitoring | 48% | 36% |
| Distributed systems | 34% | 60% |
| Terraform / IaC | 17% | 16% |
| Agents / agentic (as a skill) | 17% | 20% |
| AI coding tools expected | 41% | 16% |
| MCP named | 3% (1) | 0 |
| Claude Code named (excluding Anthropic) | 2 postings | 0 |

- **Do not read these as trends.** The two samples are different, and my 12-06 reads were partial, so the figures are rough.
- **AI coding tools fell (41% to 16%)** because today's sample has more large-company infrastructure roles (Oracle, NVIDIA, Reddit, LinkedIn), which rarely mention them. Stripe Code Forge repeats the 12-05 "minimum requirement" wording. Formation Bio asks for daily AI tool use. Genentech asks for "agentic tooling".
- **Still open from 12-05:** Stripe Code Forge, Scribe, Cash App Issuing, Affirm, Okta, Formation Bio, GRAIL and Genentech Senior Scientific SWE.
- **New in today's results:** Together AI (Infra Agent Systems), Docusign (Senior SWE AI), C3 AI, Notable, Orb, Reddit Principal Infrastructure, and the Palo Alto Networks and Oracle Principal roles.

## Top technical skills (n=25)

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Distributed systems | 15 | 60% |
| 2 | Python | 14 | 56% |
| 3 | AWS (named) | 11 | 44% |
| 4 | Kubernetes | 9 | 36% |
| 4 | Observability / monitoring / incident response | 9 | 36% |
| 6 | Go | 6 | 24% |
| 6 | Java (incl. Spring Boot) | 6 | 24% |
| 6 | GCP | 6 | 24% |
| 6 | LLMs (named) | 6 | 24% |
| 6 | SQL / relational databases | 6 | 24% |
| 6 | REST / API design | 6 | 24% |
| 12 | Docker / containers | 5 | 20% |
| 12 | CI/CD | 5 | 20% |
| 12 | Linux | 5 | 20% |
| 12 | Security / IAM / PKI / encryption | 5 | 20% |
| 12 | RAG / vector search | 5 | 20% |
| 12 | Agents / agentic systems | 5 | 20% |
| 12 | ML infrastructure / MLOps | 5 | 20% |
| 19 | AI coding tools expected | 4 | 16% |
| 19 | Terraform / IaC | 4 | 16% |
| 19 | TypeScript / React | 4 | 16% |

**Next:** C / C++ (3), GPU (3), "data structures and algorithms" named outright (3: Stripe preferred, C3 AI, Oracle Core Infrastructure), Kafka or other messaging (3), ClickHouse (2), Spark/Ray (2), LLM evals (2: Together AI, Intuit). MCP: 0. Claude Code: 0. Claude Agent SDK: 1 (Okta).

## Top 10 experience requirements (n=25)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Stated minimum years (3 to 15) | 18 | 72% |
| 2 | Distributed-systems or large-scale backend ownership | 15 | 60% |
| 3 | Mentoring engineers | 9 | 36% |
| 4 | On-call, incident response or uptime targets (MongoDB, Affirm, NVIDIA, Okta, Notable, Salesforce 99.999%, Walmart production support) | 7 | 28% |
| 5 | Technical direction across teams (Stripe, Reddit "500+ engineers", Orb, LinkedIn, PANW, Oracle Sr Principal, NVIDIA) | 7 | 28% |
| 6 | Degree named (Genentech PhD+2 or MS+5; C3, PANW, Intuit, NVIDIA, Affirm "or equivalent") | 7 | 28% |
| 7 | Production LLM, agent or applied-ML experience | 6 | 24% |
| 8 | In-office days stated (3 days: Robinhood, Scribe, Orb, Notable, Genentech, Formation Bio; Uber Tue–Thu; GRAIL 60%; Stripe 50%) | 9 | 36% |
| 9 | Regulated or compliance context (GRAIL GxP, Formation Bio clinical, MongoDB government/encryption) | 3 | 12% |
| 10 | Cloud or infrastructure-as-code operations experience | 6 | 24% |

- **Remote-eligible:** MongoDB (US, Pacific/Mountain/Central only), Affirm (remote-first), Stripe (remote 35+ miles from an office), Together AI (remote flexibility).
- **Minimum years, where stated (n=17, excluding Genentech):** median 7, range 3 (C3 AI) to 15 (NVIDIA).

## Senior vs Staff vs Principal

| Level | Read | Min years (median) | Pay midpoint (median) | What the postings emphasise |
|---|---|---|---|---|
| Senior | 12 | 5 (range 3–7) | ~$213K (n=7) | Own a service or component end to end; hands-on coding; mentoring; on-call (MongoDB) |
| Staff | 7 | 8 (range 4–8) | ~$260K (n=7) | Technical direction for an area; leading projects across teams; standards and mentoring (Orb, Scribe, Affirm) |
| Principal / Sr Principal | 4 | 12 (10, 10, 14, 15) | n=2: $344K (Reddit), $416K (NVIDIA) | Org-wide roadmap and architecture (Reddit: influencing "500+ engineers"); subsystem owner (Oracle Sr Principal) |

- **Level is read from the title.** Several postings say their range may cover several levels (Stripe) or list several levels in one title (Okta lists Senior, Staff and Principal; Hippocratic AI lists Senior to Principal).
- **Okta spells out the scope per level:** Senior owns a component; Staff leads a domain across teams; Principal sets shared contracts and implements foundational services.
- **GRAIL spells out Senior vs Staff:** Senior "leads the design and delivery of significant technical initiatives"; Staff provides "technical leadership across multiple systems and teams" and leads multi-quarter initiatives.
- **Pay does not follow title across companies.** Oracle's Senior range ($79.2K–$209.5K) starts far below the others; Reddit's Principal range starts at $286.7K.

## Emerging / rising signals

- **Agent-building roles.**
  - Together AI "Infra Agent Systems": agents with "evaluations, retrieval improvements, better tools, and production feedback loops", plus Kubernetes, GitOps (ArgoCD) and IaC.
  - Okta Staff AI Platform: a stack of Python FastAPI, AWS Step Functions and "Amazon Bedrock AgentCore". It also names "Claude Agent SDK, Codex SDK, Strands Agents, Deep Agents or LangGraph" as extra credit.
  - Docusign Senior SWE AI: multi-agent frameworks "(e.g., CrewAI, LangGraph)", RAG, vector databases.
- **AI coding agents as a minimum qualification.** Stripe Code Forge: "Experience using AI coding agents in your daily work to write, test, and understand software." Formation Bio: "You build with AI tools daily — LLMs, agentic workflows, retrieval pipelines". Genentech: "AI fluency by actively applying emerging computational technologies, modern ML frameworks, or agentic tooling".
- **AI-generated work needs validation.** Oracle Sr Principal Platform: "Guide effective AI use across subsystem engineering work, with validation and clear accountability."
- **Small-model fine-tuning as product engineering.** Intuit: LoRA/QLoRA/PEFT, AWQ/GPTQ/GGUF quantization, serving on vLLM, TensorRT-LLM or Triton, and "automated evaluation harnesses" that measure hallucination rates.
- **GPU and AI infrastructure.** LinkedIn Compute Infrastructure includes "GPU compute infrastructure powering AI/ML workloads"; C3 AI asks for pipelines on "heterogeneous hardware (GPUs, TPUs)"; Together AI lists GPU infrastructure and bare-metal as a plus.
- **Counter-signals.** C3 AI and Oracle Core Infrastructure name data structures and algorithms; Stripe Code Forge prefers graph algorithms and storage-engine experience; NVIDIA cloud infrastructure wants 15+ years of OpenStack/KVM. These are the roles Jerry should skip.

## Salary (postings with a published range in the part I read, n=14 of 25)

| Level | n | Median midpoint | Lowest midpoint | Highest midpoint |
|---|---|---|---|---|
| Senior | 7 | ~$213K (Uber) | $144.4K (Oracle, $79.2K–$209.5K) | $275K (Together AI, $250K–$300K) |
| Staff | 7 | ~$260K (Affirm Pacific) | $205.5K (Notable, $182K–$229K) | $312.5K (Orb, $258K–$367K) |
| Principal | 2 | n/a | $344K (Reddit, $286.7K–$401.4K) | $415.5K (NVIDIA, $285K–$546K) |

- **Senior n=7:** Genentech $142.5K–$264.7K, C3 AI $150K–$198K, Uber $202K–$224K, Together AI $250K–$300K, Formation Bio $213.5K–$267K, Oracle $79.2K–$209.5K, and SF Compute (Ashby) $220K–$300K.
- **Staff n=7:** Stripe $224K–$336K, Scribe $230K–$350K, Affirm $230K–$290K (Pacific), Okta $202K–$277.2K, Orb $258K–$367K, Signify (recruiter listing) $230K–$280K, Notable $182K–$229K.
- **Not seen:** I did not see a range in the part I read for Salesforce, Walmart, Robinhood, MongoDB, GRAIL, LinkedIn, Docusign, Intuit and Palo Alto Networks. Check the postings.
- **Midpoints are of the range given.** They are not offers. Stripe says its range spans several levels.
- **Healthcare and biotech pay is similar to the middle of the market:** Formation Bio $213.5K–$267K, Genentech $142.5K–$264.7K (wide, hybrid, South San Francisco).

## Fit for Jerry

**Where this week's demand matches the profile:**
- Python (56%), AWS (44%), Docker (20%), Terraform/IaC (16%) and CI/CD (20%) are all in the top half of the list.
- Agentic AI (20%) and AI-tool fluency (16%) match the Genentech AI Champion work (training about 100 employees, building agentic tools with Claude Code). Genentech and Formation Bio ask for this explicitly.
- Regulated environments: GRAIL (GxP, LIMS), Formation Bio (clinical trials) and MongoDB (government compliance) value this.

**Top skill gaps:**
1. **Kubernetes (36%).** Wanted by Together AI, Notable, LinkedIn, Reddit, Orb, Affirm and Intuit.
2. **Observability, SLOs and on-call (36%; explicit on-call 28%).** MongoDB, Affirm and Notable expect it.
3. **A second backend language, Go or Java (24% each).** Together AI, MongoDB and Salesforce want Go.
4. **Distributed systems at scale (60%).** Most Staff roles want it; Jerry's strongest evidence is the 7,000+ sample cloud genomics pipeline at Encoded Therapeutics.
5. **A shipped production LLM or agent system with evals (24%).** Together AI and Intuit ask for evals. A written case study of a Genentech Claude Code agent and how it was evaluated would close this.

**Five best-matching postings:**
1. **Genentech, Senior Scientific Software Engineer, Analytics and Workflows** (South San Francisco, hybrid 3 days; $142.5K–$264.7K). Python and R, bioinformatics, agentic tooling and FAIR data. Jerry already works at Genentech, so this is an internal move. https://www.linkedin.com/jobs/view/senior-scientific-software-engineer-analytics-and-workflows-at-genentech-4490041407
2. **GRAIL, Senior or Staff Software Engineer, Lab Software** (Sunnyvale, 60% on-site). GxP-compliant lab software and LIMS; NGS lab. South Bay, and GxP is a direct match. Check the stack in the full posting. https://www.linkedin.com/jobs/view/senior-or-staff-software-engineer-lab-software-%235021-at-grail-4496955837
3. **Formation Bio, Senior Software Engineer II, Trial Engine** ($213.5K–$267K). AI tools in daily work, regulated clinical operations, cloud. The posting prioritises New York City and Boston, with the Bay Area "also considered", so confirm the location. https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4498842247
4. **Okta, Staff Software Engineer, AI Platform & Infrastructure** (San Francisco; $202K–$277.2K). Python, AWS, Terraform/IaC, Bedrock AgentCore and the Claude Agent SDK. It is in San Francisco rather than the South Bay, and the platform scope leans on SQL, queues and incident response. https://www.linkedin.com/jobs/view/staff-software-engineer-ai-platform-infrastructure-at-okta-4480698949
5. **Docusign, Senior Software Engineer - AI** (San Francisco). Agentic AI, RAG and LLM integration in an engineering role; no salary seen in the part I read. https://www.linkedin.com/jobs/view/senior-software-engineer-ai-at-docusign-4465111236

**Roles to avoid (algorithm-heavy or deep systems):** C3 AI Senior GenAI (names data structures and algorithms; ML-heavy), Oracle Core Infrastructure (C++ storage), Oracle Principal/Sr Principal platform roles (C/C++ data path), NVIDIA CUDA and cloud-infrastructure roles, Uber and other ML-engineer roles.

## All postings (90)

Level is read from the title. Salary is shown only for the 25 postings whose descriptions I read (and the Ashby result); "—" means not read or not seen. Dates are from the search tools.

| Company | Title | Level | Location | Posted | Salary | Link |
|---|---|---|---|---|---|---|
| Salesforce | Senior Software Engineer (SMTS), Identity & Access Management - Device Trust | Senior | San Francisco, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-smts-identity-access-management-device-trust-at-salesforce-4484005104 |
| Walmart Global Tech | Senior Software Engineer- Backend | Senior | Sunnyvale, CA | 2026-12-01 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-walmart-global-tech-4416365897 |
| NVIDIA | Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing | Senior | Santa Clara, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-umd-graphs-and-gpu-sharing-at-nvidia-4395470524 |
| Walmart | Senior Software Engineer | Senior | Sunnyvale, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-walmart-4337360703 |
| Robinhood | Senior Software Engineer, Backend | Senior | Menlo Park, CA | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-robinhood-4414034567 |
| MongoDB | Senior Software Engineer, Atlas Clusters Security | Senior | Palo Alto, CA (US remote allowed) | 2026-12-01 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-atlas-clusters-security-at-mongodb-4481294931 |
| Walmart Global Tech | Senior/Software Engineer III - Backend, Marketplace | Senior | Sunnyvale, CA | 2026-12-01 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-iii-backend-marketplace-at-walmart-global-tech-4337350291 |
| SpaceX Super Intelligence | Sr. Software Engineer, Real-Time Storage | Senior | Palo Alto, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-real-time-storage-at-spacex-super-intelligence-4497692308 |
| NVIDIA | Senior Software Engineer, CUDA Rust Core Libraries | Senior | Santa Clara, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-rust-core-libraries-at-nvidia-4444059035 |
| Oracle | Senior Software Engineer, Core Infrastructure (C++) | Senior | Santa Clara, CA | 2026-12-06 | $79.2K–$209.5K | https://www.linkedin.com/jobs/view/senior-software-engineer-core-infrastructure-c%2B%2B-at-oracle-4472992080 |
| Stripe | Staff Software Engineer, Code Forge | Staff | San Francisco, CA | 2026-12-05 | $224K–$336K | https://www.linkedin.com/jobs/view/staff-software-engineer-code-forge-at-stripe-4491041439 |
| Scribe | Staff Backend Engineer | Staff | San Francisco, CA | 2026-12-05 | $230K–$350K | https://www.linkedin.com/jobs/view/staff-backend-engineer-at-scribe-4472371702 |
| Block | Staff Software Engineer, Cards | Staff | Oakland, CA | 2026-12-01 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-cards-at-block-4494887430 |
| Cash App | Staff Software Engineer, Financial Platform - Issuing | Staff | Oakland, CA | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-financial-platform-issuing-at-cash-app-4463493703 |
| Signify Technology | Staff Software Engineer | Staff | San Francisco, CA | 2026-12-02 | $230K–$280K + equity | https://www.linkedin.com/jobs/view/staff-software-engineer-at-signify-technology-4496946019 |
| Affirm | Staff Software Engineer, Full Stack (App Experience) | Staff | Palo Alto, CA (remote-first) | 2026-12-04 | $230K–$290K (Pacific) | https://www.linkedin.com/jobs/view/staff-software-engineer-full-stack-app-experience-at-affirm-4497566851 |
| Gusto | Staff Software Engineer, Retirement Financial Platform | Staff | San Francisco Bay Area | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-retirement-financial-platform-at-gusto-4474578481 |
| Affirm | Staff Software Engineer, Fullstack (Auth Experiences) | Staff | Palo Alto, CA | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-fullstack-auth-experiences-at-affirm-4489591213 |
| EliseAI | Staff Software Engineer | Staff | San Francisco, CA | 2026-12-01 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-eliseai-4491797360 |
| Jobot | Staff Software Engineer | Staff | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-jobot-4496199476 |
| NVIDIA | Principal Software Engineer - Employee Productivity | Principal | Santa Clara, CA | 2026-12-05 | — | https://www.linkedin.com/jobs/view/principal-software-engineer-employee-productivity-at-nvidia-4446883704 |
| Jobgether | Staff / Principal Software Engineer Remote (San Francisco Bay Area) | Staff/Principal | San Francisco Bay Area | 2026-12-02 | — | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-remote-san-francisco-bay-area-at-jobgether-4495130890 |
| Amazon Web Services (AWS) | Principal Engineer, Amazon (Multiple Locations, Global Specialty Recruiting Team) | Principal | Sunnyvale, CA | 2026-12-04 | — | https://www.linkedin.com/jobs/view/principal-engineer-amazon-multiple-locations-usa-global-specialty-recruiting-team-at-amazon-web-services-aws-4455921774 |
| Palo Alto Networks | Sr Principal Software Engineer - ADEM Agent (Client/Endpoint Focus) | Sr Principal | Santa Clara, CA | 2026-12-03 | — | https://www.linkedin.com/jobs/view/sr-principal-software-engineer-adem-agent-client-endpoint-focus-at-palo-alto-networks-4385704560 |
| CoffeeSpace | Staff/Principal Software Engineer ($217K - $380K + Equity) AI-Powered Go-To-Market Platform | Staff/Principal | San Francisco, CA | 2026-12-04 | $217K–$380K (from title) | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-%24217k-%24380k-%2B-equity-ai-powered-go-to-market-platform-at-coffeespace-4498840089 |
| Salesforce | Senior / Lead / Principal Software Engineer, AI – Qualified | Senior–Principal | San Francisco, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/senior-lead-principal-software-engineer-ai-%E2%80%93-qualified-at-salesforce-4453604880 |
| Oracle | Principal Software Engineer, Core Infrastructure | Principal | Santa Clara, CA | 2026-12-05 | — | https://www.linkedin.com/jobs/view/principal-software-engineer-core-infrastructure-at-oracle-4498871768 |
| Oracle | Senior Principal Platform Software Engineer | Sr Principal | Santa Clara, CA | 2026-12-05 | — | https://www.linkedin.com/jobs/view/senior-principal-platform-software-engineer-at-oracle-4498881124 |
| NVIDIA | Principal Systems Software Engineer, LPU | Principal | Santa Clara, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/principal-systems-software-engineer-lpu-at-nvidia-4434373750 |
| Palo Alto Networks | Senior Principal Software Engineer (Cortex Platform) | Sr Principal | Santa Clara, CA | 2026-12-05 | — | https://www.linkedin.com/jobs/view/senior-principal-software-engineer-cortex-platform-at-palo-alto-networks-4472986054 |
| Notable | Staff Software Engineer - Cloud Infrastructure and Applications | Staff | San Mateo, CA | 2026-12-02 | $182K–$229K | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-and-applications-at-notable-4386877210 |
| Peregrine | Staff Software Engineer, Platform | Staff | San Francisco, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-platform-at-peregrine-4492519894 |
| LinkedIn | Staff Software Engineer - Compute Infrastructure | Staff | Mountain View, CA | 2026-12-03 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-compute-infrastructure-at-linkedin-4446125177 |
| Rivian | Staff Software Engineer, Cloud Infrastructure, Autonomy | Staff | Palo Alto, CA | 2026-12-01 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-autonomy-at-rivian-4369181179 |
| Ambience Healthcare | Staff Software Engineer, Distributed Systems | Staff | San Francisco, CA | 2026-12-05 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-distributed-systems-at-ambience-healthcare-4368440772 |
| Orb | Staff Software Engineer, Infrastructure | Staff | San Francisco, CA | 2026-12-04 | $258K–$367K | https://www.linkedin.com/jobs/view/staff-software-engineer-infrastructure-at-orb-4497563818 |
| Reddit, Inc. | Principal Software Engineer, Infrastructure | Principal | San Francisco, CA | 2026-12-03 | $286.7K–$401.4K | https://www.linkedin.com/jobs/view/principal-software-engineer-infrastructure-at-reddit-inc-4489984283 |
| NVIDIA | Principal Software Engineer, Cloud Infrastructure | Principal | Santa Clara, CA | 2026-12-02 | $285K–$546K | https://www.linkedin.com/jobs/view/principal-software-engineer-cloud-infrastructure-at-nvidia-4488655869 |
| Okta | Staff Software Engineer, AI Platform & Infrastructure | Staff | San Francisco, CA | 2026-12-06 | $202K–$277.2K | https://www.linkedin.com/jobs/view/staff-software-engineer-ai-platform-infrastructure-at-okta-4480698949 |
| General Motors | Distinguished Engineer / Staff, SaaS & Cloud Platform | Staff/Distinguished | Mountain View, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/distinguished-engineer-staff-saas-cloud-platform-at-general-motors-4497859338 |
| Klaviyo | Senior Machine Learning Engineer | Senior | Palo Alto, CA | 2026-12-05 | — | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-at-klaviyo-4460640544 |
| Uber | Sr Machine Learning Engineer | Senior | Sunnyvale, CA | 2026-12-03 | $202K–$224K | https://www.linkedin.com/jobs/view/sr-machine-learning-engineer-at-uber-4482032099 |
| Plaid | Senior Machine Learning Engineer - Fraud | Senior | San Francisco Bay Area | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-fraud-at-plaid-4466489132 |
| Airbnb | Senior Machine Learning Engineer, Trust | Senior | San Francisco, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-trust-at-airbnb-4471842229 |
| Uber | Sr Software Engineer, MLE - AV Labs | Senior | Sunnyvale, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-mle-av-labs-at-uber-4450688320 |
| Lyft | Senior Machine Learning Engineer, Recommendations | Senior | San Francisco County, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-recommendations-at-lyft-4376106619 |
| NVIDIA | Senior Machine Learning Engineer, Perception - Autonomous Driving | Senior | Santa Clara, CA | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-perception-autonomous-driving-at-nvidia-4454936650 |
| 6sense | Sr. Machine Learning Engineer | Senior | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/sr-machine-learning-engineer-at-6sense-4456784011 |
| Intuit | Senior Machine Learning Engineer, Smart Money Services - Fraud & Financial Risk | Senior | Mountain View, CA | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-machine-learning-engineer-smart-money-services-fraud-financial-risk-at-intuit-4473901983 |
| Avathon | Senior AI Engineer | Senior | Pleasanton, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/senior-ai-engineer-at-avathon-4368396986 |
| Formation Bio | Senior Software Engineer II, Trial Engine | Senior | San Francisco, CA | 2026-12-05 | $213.5K–$267K | https://www.linkedin.com/jobs/view/senior-software-engineer-ii-trial-engine-at-formation-bio-4498842247 |
| GRAIL | Senior or Staff Software Engineer, Lab Software #5021 | Senior/Staff | Sunnyvale, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-or-staff-software-engineer-lab-software-%235021-at-grail-4496955837 |
| Plenful | Senior Full-Stack Engineer | Senior | San Francisco Bay Area | 2026-12-05 | — | https://www.linkedin.com/jobs/view/senior-full-stack-engineer-at-plenful-4443621839 |
| EngRadar | Senior Software Engineer, Digital Experiences | Senior | Menlo Park, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-digital-experiences-at-engradar-4498951120 |
| Genentech | Senior Scientific Software Engineer, Analytics and Workflows | Senior | South San Francisco, CA | 2026-12-03 | $142.5K–$264.7K | https://www.linkedin.com/jobs/view/senior-scientific-software-engineer-analytics-and-workflows-at-genentech-4490041407 |
| Develop Health | Senior Software Engineer | Senior | San Francisco Bay Area | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-develop-health-4482792068 |
| Develop Health | Senior Full Stack Engineer | Senior | San Francisco, CA | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-full-stack-engineer-at-develop-health-4482725264 |
| RheoSense Inc. | Senior Software Engineer | Senior | San Ramon, CA | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-rheosense-inc-4498527396 |
| Verana Health | Senior Software Engineer (Hybrid - New York City or San Francisco) | Senior | San Francisco, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-hybrid-new-york-city-or-san-francisco-at-verana-health-4470810999 |
| Virta Health | Senior Software Engineer II | Senior | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ii-at-virta-health-4447277444 |
| Google | Senior Software Engineer, Embedded Systems/Firmware, AI and Infrastructure | Senior | Sunnyvale, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-embedded-systems-firmware-ai-and-infrastructure-at-google-4428757739 |
| CrowdStrike | Sr. Software Engineer, Cloud - Fusion (Hybrid, Sunnyvale) | Senior | Sunnyvale, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/sr-software-engineer-cloud-fusion-hybrid-sunnyvale-at-crowdstrike-4480669970 |
| Astranis Space Technologies | Senior Software Engineer - Flight Software | Senior | San Francisco Bay Area | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-flight-software-at-astranis-space-technologies-4390981889 |
| Pebl | Senior Software Engineer, Payments | Senior | Palo Alto, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-payments-at-pebl-4497359131 |
| Amazon Web Services (AWS) | Senior Software Development Engineer, AWS EC2 Hyperplane | Senior | Santa Clara, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-development-engineer-aws-ec2-hyperplane-at-amazon-web-services-aws-4455922661 |
| Amazon Web Services (AWS) | Sr. Software Development Engineer - AWS Networking Application, SIDR | Senior | Santa Clara, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/sr-software-development-engineer-aws-networking-application-sidr-at-amazon-web-services-aws-4455793808 |
| Together AI | Senior Software Engineer — Infra Agent Systems | Senior | San Francisco, CA | 2026-12-06 | $250K–$300K | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-infra-agent-systems-at-together-ai-4464828800 |
| Amazon | Sr. Software Development Engineer, Amazon Shopping (Rufus) | Senior | Palo Alto, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/sr-software-development-engineer-amazon-shopping-rufus-at-amazon-4455916314 |
| NVIDIA | Senior Software Engineer, Virtualization and Linux Kernel | Senior | Santa Clara, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-virtualization-and-linux-kernel-at-nvidia-4481985999 |
| TruTec | Senior Software Engineer | Senior | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-at-trutec-4498957486 |
| Cash App | Staff Software Engineer, Financial Platform - Issuing | Staff | San Jose, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-financial-platform-issuing-at-cash-app-4463916095 |
| Jobot | Principal Software Engineer | Principal | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/principal-software-engineer-at-jobot-4496196476 |
| Jack | Staff Software Engineer | Staff | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-jack-4497720876 |
| Coinbase | Staff Software Engineer (Institutional, FCM) | Staff | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-institutional-fcm-at-coinbase-4475034680 |
| Walmart | Staff, Software Engineer | Staff | Sunnyvale, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-at-walmart-4472976696 |
| Mojo Vision | Staff Software Engineer – Mojo Studio | Staff | Cupertino, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-%E2%80%93-mojo-studio-at-mojo-vision-4498002626 |
| Walmart | Staff, Software Engineer - Frontend | Staff | Sunnyvale, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-frontend-at-walmart-4472999641 |
| StubHub | Staff Software Engineer - Core Platform - Streaming & Storage | Staff | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/staff-software-engineer-core-platform-streaming-storage-at-stubhub-4483132532 |
| Coinbase | Senior Staff Software Engineer - Blockchain Platform | Sr Staff | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-blockchain-platform-at-coinbase-4430146572 |
| Docusign | Senior Software Engineer - AI | Senior | San Francisco, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-ai-at-docusign-4465111236 |
| Google | Senior Software ML Engineer, AI/ML GenAI, Gemini Enterprise | Senior | Sunnyvale, CA | 2026-12-04 | — | https://www.linkedin.com/jobs/view/senior-software-ml-engineer-ai-ml-genai-gemini-enterprise-at-google-4481135601 |
| Skyrocket Ventures | Senior Software Engineer - LLM and Agentic AI Applications - Profitable AI Startup | Senior | San Francisco Bay Area | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-llm-and-agentic-ai-applications-profitable-ai-startup-at-skyrocket-ventures-4496994436 |
| C3 AI | Senior Software Engineer - Generative AI | Senior | Redwood City, CA | 2026-12-06 | $150K–$198K | https://www.linkedin.com/jobs/view/senior-software-engineer-generative-ai-at-c3-ai-4434815561 |
| SAP | Principal AI Developer, Industry AI | Principal | Palo Alto, CA | 2026-12-06 | — | https://www.linkedin.com/jobs/view/principal-ai-developer-industry-ai-at-sap-4472585123 |
| Flow Engineering | Senior Product Engineer | Senior | San Francisco, CA | 2026-12-03 | — | https://www.linkedin.com/jobs/view/senior-product-engineer-at-flow-engineering-4473737086 |
| Hippocratic AI | AI Engineer (Senior, Staff, Senior Staff, Principal) | Senior–Principal | Menlo Park, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/ai-engineer-senior-staff-senior-staff-principal-at-hippocratic-ai-4408579790 |
| NVIDIA | Senior Applied AI Engineer | Senior | Santa Clara, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-applied-ai-engineer-at-nvidia-4497603308 |
| Intuit | Senior Software Engineer – AI | Senior | Mountain View, CA | 2026-12-02 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%93-ai-at-intuit-4497800471 |
| Salesforce | Senior Software Engineer, Human Agent Interfaces (HAI) | Senior | San Francisco, CA | 2026-11-30 | — | https://www.linkedin.com/jobs/view/senior-software-engineer-human-agent-interfaces-hai-at-salesforce-4487997476 |
| SF Compute | Senior Software Engineer - Billing | Senior | San Francisco, CA | 2026-12-03 | $220K–$300K + equity | https://jobs.ashbyhq.com/sfcompute/d700d817-875e-4152-940f-1132d9883210 |

**Notes on the table:**
- The Intuit AI role I read (document comprehension, SLM fine-tuning) is "Senior Software Engineer – AI", the row above.
- Cash App appears twice (Oakland and San Jose are separate postings).
- The salary column holds only what I saw in the slice of text I read.
- I did not verify that any listing is still open; the dates are the search tools' posting dates.
