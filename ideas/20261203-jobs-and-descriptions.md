# Bay Area Senior/Staff/Principal SWE Job Digest — 2026-12-03

## Summary

- **Postings listed:** 114 distinct rows from 5 sources. 61 are new to this report series. 53 were listed in an earlier report (marked "seen" in the table).
- **Full descriptions read:** 28. 17 had not been read in any earlier report. 11 were read before (Walmart, MongoDB, Tesla, ClickHouse, Cohere, Block, Sentry, Rippling, Inworld, Oracle and AWS). I re-read them to fill the Staff and Principal tiers. Counts use n=28, so one posting is about 3.6 points.
  - By source: 21 LinkedIn `detail`, 4 Built In `detail`, and 1 each from Ashby, Lever and Greenhouse `detail`.
  - Pay: 26 of 28 published a range. Rippling did not. The AWS text says "listed below" but the range was not in the text returned.
- **Sources used:**
  - **LinkedIn guest-search CLI:** 11 queries (last 7 days, 10 results each). Today I targeted the gaps in the 12-02 run: Sunnyvale, Mountain View, Santa Clara, Palo Alto and San Jose. I also ran three remote-US queries (`--remote remote`), one biotech query (South San Francisco) and one agentic-AI query (Bay Area).
  - **Ashby CLI:** 3 searches. **Lever CLI:** 1 search. **Greenhouse CLI:** 1 search. All were limited to the last 7 days.
  - **Built In CLI:** 2 searches (Staff SWE around San Jose; Senior SWE remote). Built In has no age filter, so I kept only rows dated 7 days old or newer.
  - **Workday CLI:** 2 searches. These returned only India-based pharma roles, or failed because no tech-sector employers are configured, so they contributed nothing.
  - **Not used:** Levels.fyi, Muse, Remotive, WebSearch/WebFetch.
- **Limits:**
  - **Counts are regex tallies over the description text.** "Observability/monitoring" and "collaboration" are broad. "Go" was checked by hand: one match was the phrase "go the extra mile" and is excluded. Differences of 1–2 postings are noise.
  - **The sample is not random.** I chose the 28 descriptions to read, weighted toward South Bay, AI/agentic and biotech roles.
  - **Remote-US rows are partly noisy.** LinkedIn's remote filter returned some postings that list a single city, and I could not confirm the remote status of those. Built In's remote search was dominated by Coinbase: about 27 Senior/Staff roles posted 12-02. 10 Coinbase rows are listed below.
- **Headline findings:**
  - Observability and monitoring (71%), Python (57%) and APIs/services (57%) lead the skills. **Java and Go are each at 46%**, about double their 12-02 share; this sample has more backend and enterprise roles.
  - **Using AI coding tools or agents is an expectation in 10 of 28 postings (36%).** This is up from 29%. BillionToOne lists "Python and AI-assisted development" as a *requirement* for a lab-software role.
  - **Dedicated "AI developer productivity" teams are appearing:** Figure (San Jose), Coinbase (remote) and Robinhood (12-02). Their work is building the infrastructure that coding agents run on.
  - Median midpoint of posted ranges: Senior about $203K (n=15), Staff about $279K (n=4), Senior Staff/Principal about $232K (n=4; see the caveat in the Salary section).

## Change since last report (2026-12-02)

| Signal | 12-01 (n=30) | 12-02 (n=31) | 12-03 (n=28) |
|---|---|---|---|
| Python | 57% | 61% | 57% |
| Java | 33% | 23% | 46% |
| Go | 43% | 35% | 46% |
| Kubernetes | 47% | 58% | 36% |
| Observability / monitoring | 50% | 68% | 71% |
| AWS named | 53% | 42% | 39% |
| Terraform / IaC | 30% | 39% | 25% |
| Agents / agentic | 33% | 42% | 36% |
| AI coding tools expected | — | 29% | 36% |
| MCP named | 10% | 10% | 11% |
| Claude Code named (excluding Anthropic postings) | — | 3 postings | 1 posting (Palo Alto Networks) |

- **The samples are not like-for-like.** On 12-02 I chose infrastructure-heavy roles (Kubernetes 58%). Today's sample has more South Bay backend and enterprise roles (Walmart, GM, Zscaler, Oracle, Intuit), which drives the jump in Java and Go and the drop in Kubernetes and Terraform.
- **Stable:** observability, Python, a public cloud, and an AI or agent mention in roughly a third of postings.
- **New today:**
  - A Genentech Computational Sciences CoE role (Senior Scientific Software Engineer, posted 12-03).
  - Exelixis' first Senior Staff "AI and Agentic" engineering role, which names MCP and GxP.
  - A BillionToOne LIMS role that requires AI-assisted development.
  - Figure's developer-productivity role building agent infrastructure, in San Jose.
  - Forward's eval-driven agent role in Santa Clara.
  - A wave of Coinbase remote postings, including "Agentic Trading" teams.
- **Still open from earlier reports:** NVIDIA CUDA/LPU, Walmart, Salesforce, Cohere, Block, Sentry, Rippling, Inworld and Oracle. GRAIL Lab Software is also still listed (now on Built In as well).

## Top 20 technical skills (n=28)

Counts are postings with at least one mention, required or preferred.

| # | Skill | Postings | % |
|---|---|---|---|
| 1 | Observability / monitoring / SLOs | 20 | 71% |
| 2 | Python | 16 | 57% |
| 3 | APIs / microservices / gRPC / REST | 16 | 57% |
| 4 | Java | 13 | 46% |
| 5 | Go / Golang | 13 | 46% |
| 6 | CI/CD | 13 | 46% |
| 7 | AWS (every posting that names GCP or Azure also names AWS) | 11 | 39% |
| 8 | Machine learning (named) | 11 | 39% |
| 9 | Kubernetes | 10 | 36% |
| 10 | Distributed systems | 10 | 36% |
| 11 | Agents / agentic AI | 10 | 36% |
| 12 | AI coding tools or agents expected (Cursor, Claude Code, Windsurf, "AI-assisted development", "coding agents") | 10 | 36% |
| 13 | LLMs (named) | 9 | 32% |
| 14 | GCP | 7 | 25% |
| 15 | Azure | 7 | 25% |
| 16 | Terraform / IaC / infrastructure automation | 7 | 25% |
| 17 | C++ | 6 | 21% |
| 18 | Docker / containers | 6 | 21% |
| 19 | TypeScript / JavaScript / Node | 5 | 18% |
| 20 | RAG / embeddings / vector search; SQL; LLM evals; Rust; Kafka/Spark/Airflow (tied) | 4 each | 14% |

Next: MCP (3: Palo Alto Networks, Exelixis, Forward), GPU/accelerators (2: SF Compute, Inworld), Claude Code named (1: Palo Alto Networks).

## Top 10 experience requirements (n=28)

| # | Requirement | Postings | % |
|---|---|---|---|
| 1 | Stated minimum years of experience (2 to 15) | 23 | 82% |
| 2 | Cross-functional work / stakeholders / collaboration | 21 | 75% |
| 3 | System design / architecture | 19 | 68% |
| 4 | Degree named. Two require a PhD (Forward) or "PhD + 2 years / MS + 5 years" (Genentech) | 14 | 50% |
| 5 | Mentoring other engineers | 13 | 46% |
| 6 | Proven use of AI coding tools or agents, with review and verification of their output (Block, Otter) | 10 | 36% |
| 7 | Technical direction / leadership / roadmap | 9 | 32% |
| 8 | On-call / incident response | 7 | 25% |
| 9 | Shipped production LLM or agent systems (Forward, Palo Alto Networks, Exelixis, Coinbase AI DevProd, Otter) | 5 | 18% |
| 10 | Healthcare or life-sciences domain (Genentech, Exelixis, BillionToOne, Verana Health) | 4 | 14% |
| — | Regulated environment named: CLIA / 21 CFR Part 11 / ISO 13485 (BillionToOne), GxP / SOX / 21 CFR Part 11 (Exelixis), "regulated environments" (Coinbase) | 3 | 11% |

## Senior vs Staff vs Principal

Minimum years are the main "N+ years" figure each posting stated, at bachelor's level. Pay midpoints are the midpoint of the full posted range.

| Level | Read | Min years (median) | Min years (range) | Pay midpoint (median) | What the postings emphasise |
|---|---|---|---|---|---|
| Senior | 15 | 5 (n=11) | 5–6 (Genentech: PhD + 2) | $203K (n=15) | Owning services end to end in Java, Go or Python; production quality; some on-call; growing use of AI coding tools |
| Senior/Staff (one posting, levelled at offer) | 3 (Figure, Palo Alto Networks, Cohere) | Senior 5, Staff 8 (Palo Alto Networks); 7 (Figure) | — | $240K / $189K / $260K | Senior and Staff share one description; Staff adds "influence technical direction" and reusable platforms |
| Staff | 5 (Coinbase AI DevProd, CoreWeave, Sentry, Block, Rippling) | 8 | 7–8 | $279K (n=4) | Owning a platform or domain across teams, setting standards, driving adoption (Coinbase: "tooling adopted by hundreds of engineers") |
| Senior Staff / Principal | 5 (Zscaler, Exelixis, Inworld, Oracle, AWS) | 9 | 5 (Zscaler) – 12+ (AWS; up to 15+ for some tiers) | $232K (n=4) | Org-wide architecture, reference implementations and playbooks (Exelixis), multi-team technical strategy (AWS, Oracle) |

- **Pay caveat:** the Senior Staff/Principal median is below Staff because two of the four posted ranges are very wide all-US ranges: Oracle $136.5K–$306.4K and Zscaler $180K–$225K. The Staff sample is small and includes Block and Sentry, which pay at the top of the market. Treat the level comparison as rough.
- **Palo Alto Networks spells out the ladder:** Senior is 5+ years (3+ with a master's). Staff is 8+ years (6+ with a master's, or 3+ with a PhD).

## Emerging / rising signals

- **AI developer-productivity platforms are now a job family:**
  - **Figure, Senior/Staff Development Productivity (San Jose):** "help extend them so that AI coding agents can do real engineering work… agentic development environments… multi-role and supervised agent loops… make repositories agent-friendly with concise docs, skills and structured tool output." Bonus: evals for agentic systems and sandboxing.
  - **Coinbase, Staff SWE, AI Developer Productivity (remote):** "build and roll out agentic AI workflows… drive adoption of AI-assisted development practices… measuring impact on velocity, code quality, and developer satisfaction."
- **Verification of AI output is called out explicitly:**
  - Block Staff Cards: "Use AI-assisted tools to explore designs, develop code, and improve tests. Verify their output."
  - Otter.ai: "use coding agents effectively while rigorously reviewing and controlling the quality of their output."
- **Eval-driven agent engineering:**
  - **Forward, Senior AI Engineer, Agents & Evals (Santa Clara):** "prove it with an eval" culture; trajectory analysis, LLM-as-judge and regression suites. It names MCP but says "framework names are not qualifications."
  - **Exelixis:** "automated testing and evaluation for prompts, models, retrieval quality, tool use, agent behavior."
  - **Palo Alto Networks:** "AI evaluation, guardrails…"
- **MCP and A2A:** Palo Alto Networks (MCP, A2A, LangGraph, Vertex AI) and Exelixis ("APIs, MCPs, event-driven services").
- **Claude Code named:** Palo Alto Networks Sr/Staff AI Engineer, twice: "Drive AI-native engineering practices using tools like Cursor and Claude Code" and "AI-native development environments such as Cursor, Claude Code, or Windsurf."
- **Enterprise agentic AI in biotech:**
  - Exelixis Senior Staff Engineer – AI and Agentic: GxP, SOX and 21 CFR Part 11 preferred.
  - Genentech: "Demonstrate AI fluency by actively applying… agentic tooling to optimize scientific workflows."
  - BillionToOne: AI-assisted development required.
- **Agents in finance:** Coinbase lists "Agentic Trading" backend and frontend teams and describes "connect AI agents with clear controls."
- **Compute markets and inference:** SF Compute (Senior SWE, Billing), Inworld (inference platform), Cohere (inference backend), and OpenAI's unlevelled "Inference Services – Multicloud" (seen on Ashby; excluded from the table because the title has no level).

## Salary (postings with a published range, n=26 of 28)

| Level | n | Median midpoint | Lowest midpoint | Highest midpoint |
|---|---|---|---|---|
| Senior | 15 | $203K | $158K (BillionToOne base; $209.5K stated total comp) | $260K (SF Compute, $220K–$300K) |
| Senior/Staff | 3 | $240K | $189K (Palo Alto Networks) | $260K (Cohere) |
| Staff | 4 | $279K | $212K (CoreWeave) | $330K (Block, $263.6K–$395.4K) |
| Senior Staff / Principal | 4 | $232K | $203K (Zscaler) | $315K (Inworld, $280K–$350K) |

- **Biotech pays below tech in this sample:**
  - Genentech Senior: $142.5K–$264.7K, midpoint $204K.
  - Exelixis Senior Staff: $213K–$270K, midpoint $242K.
  - BillionToOne Senior: $152K–$163K base.
  - Tech comparisons: Coinbase Staff is $218K–$257K (remote) and Sentry Staff is $240K–$400K.
- Built In, Ashby and Lever show listing salaries for many rows I did not read. These are in the table and marked "listing".

## Fit for Jerry

**Where today's demand matches the profile:**
- Python (57%) and AWS (39%).
- AI coding tools and agents (36%), where Claude Code is daily practice for Jerry.
- Leading AI adoption: Coinbase and Exelixis both ask for driving AI-assisted development across teams, which matches the AI Champion work (training about 100 employees).
- Biotech, regulated work and genomics: Genentech, Exelixis, BillionToOne.
- Terraform and Docker (25% and 21%).

**Top skill gaps:**
1. **Java or Go backend depth (46% each).** Java is a secondary skill in the profile and Go is absent. These are the most common languages in today's South Bay backend roles (Walmart, GM, Zscaler, Coinbase).
2. **Observability tooling (71%).** No Prometheus, Grafana, OpenTelemetry or Datadog in the profile.
3. **A shipped LLM or agent system with evals (Forward, Palo Alto Networks, Exelixis, Coinbase).** The profile shows agent building and RAG coursework. These postings want a production feature with measured quality, such as eval datasets, LLM-as-judge or regression suites.
4. **Kubernetes (36%).** Lower today, but it was 47–58% over the previous two reports. Still the most persistent infrastructure gap.
5. **CI/build systems at scale (46%).** Figure wants Bazel or CMake, remote caching and flaky-test handling.
6. **On-call for high-traffic services (25%).**

**Roles to avoid (algorithm-heavy):** NVIDIA CUDA UMD, CUDA Rust, CUDA Driver and LPU; Staff MLE roles at Rivian (motion planning), Wayve (RL), Pinterest (ads bidding), Mudflap (pricing), Coupang and PayPal; Zoox learned trajectory and planning; Roblox engine systems; Latitude AI learned autonomy.

**Five best matches from the 28 descriptions read:**

1. **Genentech, Senior Scientific Software Engineer, Analytics and Workflows** (South San Francisco, hybrid 3 days/week, $142.5K–$264.7K, posted 12-03).
   - Why it fits: a PhD + 2 years qualifies. It asks for Python and R tooling, genomics and single-cell domain expertise, "AI fluency… agentic tooling," the full software lifecycle and FAIR data. It is a new Computational Sciences CoE and could be an internal move.
   - Gaps: proteomics; Shiny, Streamlit or Dash dashboards; a 3-day South San Francisco commute.
   - https://www.linkedin.com/jobs/view/senior-scientific-software-engineer-analytics-and-workflows-at-genentech-4490041407
2. **Exelixis, Senior Staff Engineer – AI and Agentic** (Alameda, 0% travel, $213K–$270K, 12-02).
   - Why it fits: enterprise agentic AI platform with MCP, coding agents and specification-driven development. GxP and 21 CFR Part 11 are preferred, and it asks for mentoring and stakeholder translation, which matches the profile.
   - Gaps: deep production RAG, vector search and guardrails; Alameda is a long commute; no remote option is stated.
   - https://www.linkedin.com/jobs/view/senior-staff-engineer-ai-and-agentic-at-exelixis-4497289718
3. **Coinbase, Staff Software Engineer, AI Developer Productivity** (remote-first US, quarterly in-person, $218K–$256.5K, 12-02).
   - Why it fits: building agentic coding workflows and driving AI-assisted development adoption, with impact metrics. This is close to the Claude Code and AI Champion work. It also asks for regulated-environment experience.
   - Gaps: Java or Go fluency; 2+ years shipping LLM developer tools. The posting says "the pace is intense," which may clash with the stated culture preference.
   - https://builtin.com/job/staff-software-engineer-ai-developer-productivity/12805033
4. **Forward, Senior AI Engineer, Agents & Evals** (Santa Clara, $180K–$230K, 12-03).
   - Why it fits: South Bay. It requires a PhD and research-style hypothesis testing on agent failures, and says no networking background is needed.
   - Gaps: the PhD fields listed are Physics, Math or CS (Computational Science is adjacent); it requires a personally shipped production LLM feature with measured quality.
   - https://www.linkedin.com/jobs/view/senior-ai-engineer-agents-evals-at-forward-4497256514
5. **BillionToOne, Senior LIMS Engineer, Prenatal** (Union City onsite, with Menlo Park or work-from-home flexibility; $152.3K–$163.2K base, $209.5K stated total comp; 12-01).
   - Why it fits: Python plus AI-assisted development (required), a CLIA lab, 21 CFR Part 11 and ISO 13485 (nice-to-have), validation work and mentoring. These match the GxP validation and genomics background.
   - Gaps: 5+ years building LIMS; pay is below the other matches.
   - https://www.linkedin.com/jobs/view/senior-lims-engineer-prenatal-at-billiontoone-4496563370

**Also worth a look:**
- Figure Senior/Staff Development Productivity: San Jose; agent infrastructure, Docker, Terraform and Python; but it needs 7+ years on build/CI and Bazel or C++ tooling.
- Palo Alto Networks Sr/Staff AI Engineer: Santa Clara; names Claude Code and MCP; but it is full-time in office with a TypeScript/NestJS stack.
- Verana Health Senior SWE: healthcare data; SF/NYC hybrid.
- GRAIL Senior or Staff Lab Software: still open; the top match on 12-02.

## All postings (114)

- **Read:** ✓ marks the 28 descriptions fetched today.
- **Seen:** "seen" marks rows that were already listed in a 11-20 to 12-02 report.
- **Salary:** from the description for read rows. Otherwise it is the figure on the Built In, Ashby or Lever listing (marked "listing"), or "—".
- **Dates:** all 2026. LinkedIn dates are as returned; a few are dated 12-04, likely a time-zone effect. Built In relative dates were converted from 12-03 ("Yesterday" = 12-02).

| Company | Title | Level | Location | Posted | Salary | Read | Seen | Link |
|---|---|---|---|---|---|---|---|---|
| Genentech | Senior Scientific Software Engineer, Analytics and Workflows | Senior | South San Francisco | 12-03 | $142.5K–$264.7K | ✓ | | https://www.linkedin.com/jobs/view/senior-scientific-software-engineer-analytics-and-workflows-at-genentech-4490041407 |
| Exelixis | Senior Staff Engineer - AI and Agentic | Senior Staff | Alameda | 12-02 | $213K–$270K | ✓ | | https://www.linkedin.com/jobs/view/senior-staff-engineer-ai-and-agentic-at-exelixis-4497289718 |
| BillionToOne | Senior LIMS Engineer, Prenatal | Senior | Union City | 12-01 | $152.3K–$163.2K base | ✓ | | https://www.linkedin.com/jobs/view/senior-lims-engineer-prenatal-at-billiontoone-4496563370 |
| Forward | Senior AI Engineer, Agents & Evals | Senior | Santa Clara | 12-03 | $180K–$230K | ✓ | | https://www.linkedin.com/jobs/view/senior-ai-engineer-agents-evals-at-forward-4497256514 |
| Palo Alto Networks | Sr/Staff AI Engineer | Senior/Staff | Santa Clara | 11-28 | $144.2K–$233.2K | ✓ | seen | https://www.linkedin.com/jobs/view/sr-staff-ai-engineer-at-palo-alto-networks-4486287606 |
| Otter.ai | Senior Software Engineer, AI Agent & LLM | Senior | Mountain View | 11-28 | $185K–$230K | ✓ | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-ai-agent-llm-at-otter-ai-4444241464 |
| Intuit | Senior Software Engineer – AI | Senior | Mountain View | 12-02 | $171K–$231.5K | ✓ | | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%93-ai-at-intuit-4497800471 |
| Verana Health | Senior Software Engineer (Hybrid - NYC or SF) | Senior | San Francisco | 12-02 | $149.6K–$187K | ✓ | | https://www.linkedin.com/jobs/view/senior-software-engineer-hybrid-new-york-city-or-san-francisco-at-verana-health-4470810999 |
| Zoox | Senior Software Engineer, Continuous Deployment | Senior | Foster City | 12-03 | $219K–$271K | ✓ | | https://www.linkedin.com/jobs/view/senior-software-engineer-continuous-deployment-at-zoox-4473589568 |
| Walmart Global Tech | Senior Software Engineer- Backend | Senior | Sunnyvale | 12-01 | $117K–$234K | ✓ | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-walmart-global-tech-4416365897 |
| MongoDB | Senior Software Engineer, Atlas Clusters Security | Senior | Palo Alto | 12-01 | $126K–$248K | ✓ | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-atlas-clusters-security-at-mongodb-4481294931 |
| General Motors | Senior Backend Software Engineer - Commercial Software | Senior | Sunnyvale | 11-28 | $153.2K–$269.2K | ✓ | seen | https://www.linkedin.com/jobs/view/senior-backend-software-engineer-commercial-software-at-general-motors-4471624142 |
| Tesla | Sr. Software Engineer, Identity & Zero Trust Platform | Senior | Palo Alto | 12-02 | $140K–$252K | ✓ | seen | https://www.linkedin.com/jobs/view/sr-software-engineer-identity-zero-trust-platform-at-tesla-4497256557 |
| ClickHouse | Senior Software Engineer - Cloud Infrastructure | Senior | San Francisco | 11-30 | $150K–$230K | ✓ | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-cloud-infrastructure-at-clickhouse-4495992315 |
| Cohere | Senior/Staff Software Engineer (Back-End), Inference | Senior/Staff | San Francisco | 11-27 | $205K–$315K | ✓ | seen | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-back-end-inference-at-cohere-4479143360 |
| Block | Staff Software Engineer, Cards | Staff | Oakland | 12-01 | $263.6K–$395.4K | ✓ | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-cards-at-block-4494887430 |
| Sentry | Staff Software Engineer, Platform & Infrastructure | Staff | San Francisco | 11-29 | $240K–$400K | ✓ | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-platform-infrastructure-at-sentry-4480536333 |
| Rippling | Staff Software Engineer - Cloud Infrastructure | Staff | San Francisco | 11-28 | — (not stated) | ✓ | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-at-rippling-4480568310 |
| Inworld AI | Senior Staff / Principal Software Engineer, Inference Platform | Senior Staff/Principal | Mountain View | 12-02 | $280K–$350K | ✓ | seen | https://www.linkedin.com/jobs/view/senior-staff-principal-software-engineer-inference-platform-at-inworld-ai-4481600448 |
| Oracle | Senior Principal Software Engineer, Core Infrastructure | Principal | Santa Clara | 12-01 | $136.5K–$306.4K | ✓ | seen | https://www.linkedin.com/jobs/view/senior-principal-software-engineer-core-infrastructure-at-oracle-4487434156 |
| Amazon Web Services (AWS) | Principal Software Engineer | Principal | Santa Clara | 12-02 | — (not in returned text) | ✓ | seen | https://www.linkedin.com/jobs/view/principal-software-engineer-at-amazon-web-services-aws-4481565650 |
| SF Compute | Senior Software Engineer - Billing | Senior | San Francisco | 12-03 | $220K–$300K | ✓ (Ashby) | | https://jobs.ashbyhq.com/sfcompute/d700d817-875e-4152-940f-1132d9883210 |
| Zoox | Senior Software Engineer - Simulation Data Platform | Senior | Foster City | 12-03 | $230K–$277K | ✓ (Lever) | | https://jobs.lever.co/zoox/17553007-7510-462d-b51f-be00606f7265 |
| Figure | Senior/Staff Software Engineer, Development Productivity | Senior/Staff | San Jose | 12-03 | $180K–$300K | ✓ (Greenhouse) | | https://job-boards.greenhouse.io/figureai/jobs/4733823006 |
| Zscaler | Sr Staff Software Engineer- Go/Java (Service Platform & Orchestration) | Senior Staff | Santa Clara | 12-03 | $180K–$225K | ✓ (Built In) | | https://builtin.com/job/sr-staff-software-engineer-go-java-service-platform-orchestration/12810886 |
| CoreWeave | Staff Software Engineer, Full-Stack (Security Products) | Staff | Sunnyvale / New York | 12-02 | $182K–$242K | ✓ (Built In) | | https://builtin.com/job/staff-software-engineer-full-stack-security-products/12802929 |
| Coinbase | Staff Software Engineer, AI Developer Productivity | Staff | Remote-US | 12-02 | $218K–$256.5K | ✓ (Built In) | | https://builtin.com/job/staff-software-engineer-ai-developer-productivity/12805033 |
| Coinbase | Senior Software Engineer - Data Platform | Senior | Remote-US | 12-02 | $186.1K–$218.9K | ✓ (Built In) | | https://builtin.com/job/senior-software-engineer-data-platform/12804999 |
| Affirm | Staff Software Engineer, Backend (Order Platform) | Staff | Palo Alto | 11-27 | — | | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-backend-order-platform-at-affirm-4451444113 |
| SigNoz | Staff Backend Engineer - Core | Staff | San Francisco | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/staff-backend-engineer-core-at-signoz-4495603176 |
| Signify Technology (recruiter) | Staff Software Engineer | Staff | San Francisco | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-at-signify-technology-4496946019 |
| EliseAI | Staff Software Engineer | Staff | San Francisco | 12-01 | — | | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-at-eliseai-4491797360 |
| Attentive | Staff Software Engineer, Shopper Data Platform | Staff | San Francisco | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-shopper-data-platform-at-attentive-4454566614 |
| Docker, Inc | Staff Software Engineer, Cloud Sandboxes (Seattle or SF Bay Area) | Staff | San Francisco | 11-27 | — | | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-sandboxes-seattle-or-sf-bay-area-at-docker-inc-4438887041 |
| Cohesity | Sr Staff Software Engineer | Senior Staff | Santa Clara | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/sr-staff-software-engineer-at-cohesity-4463161097 |
| NVIDIA | Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing | Senior | Santa Clara | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-umd-graphs-and-gpu-sharing-at-nvidia-4395470524 |
| Walmart | Senior Software Engineer | Senior | Sunnyvale | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-at-walmart-4337360703 |
| Robinhood | Senior Software Engineer, Backend | Senior | Menlo Park | 12-03 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-backend-at-robinhood-4414034567 |
| Walmart Global Tech | Senior/Software Engineer III - Backend, Marketplace | Senior | Sunnyvale | 12-01 | — | | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-iii-backend-marketplace-at-walmart-global-tech-4337350291 |
| NVIDIA | Senior Software Engineer, CUDA Rust Core Libraries | Senior | Santa Clara | 11-30 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-cuda-rust-core-libraries-at-nvidia-4444059035 |
| Robinhood | Senior Backend Engineer, Growth | Senior | Menlo Park | 11-27 | — | | seen | https://www.linkedin.com/jobs/view/senior-backend-engineer-growth-at-robinhood-4485866597 |
| Salesforce | Senior Software Engineer (SMTS), Identity & Access Management - Device Trust | Senior | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-smts-identity-access-management-device-trust-at-salesforce-4484005104 |
| Jobgether (aggregator) | Staff / Principal Software Engineer Remote (San Francisco Bay Area) | Staff/Principal | Bay Area / remote | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-remote-san-francisco-bay-area-at-jobgether-4495130890 |
| NVIDIA | Principal System Software Engineer - CUDA Driver | Principal | Santa Clara | 11-27 | — | | seen | https://www.linkedin.com/jobs/view/principal-system-software-engineer-cuda-driver-at-nvidia-4478823279 |
| Palo Alto Networks | Sr Principal Software Engineer - ADEM Agent (Client/Endpoint Focus) | Principal | Santa Clara | 12-03 | — | | | https://www.linkedin.com/jobs/view/sr-principal-software-engineer-adem-agent-client-endpoint-focus-at-palo-alto-networks-4385704560 |
| General Motors | Staff / Principal Software Engineer, In-Vehicle AI Experiences | Staff/Principal | Mountain View | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/staff-principal-software-engineer-in-vehicle-ai-experiences-at-general-motors-4460797469 |
| NVIDIA | Principal Systems Software Engineer, LPU | Principal | Santa Clara | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/principal-systems-software-engineer-lpu-at-nvidia-4434373750 |
| Oracle | Lead Principal Platform Software Engineer | Principal | Santa Clara | 12-04 | — | | | https://www.linkedin.com/jobs/view/lead-principal-platform-software-engineer-at-oracle-4495749390 |
| Roblox | Principal Software Engineer, Engine Systems | Principal | San Mateo | 12-03 | — | | | https://www.linkedin.com/jobs/view/principal-software-engineer-engine-systems-at-roblox-4472365627 |
| Rivian | Staff Machine Learning Engineer - Large Driving Model (LDM), Motion Planning | Staff | Palo Alto | 12-03 | — | | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-large-driving-model-ldm-motion-planning-autonomy-at-rivian-4481143187 |
| BetterHelp | Staff Machine Learning Engineer | Staff | Mountain View | 11-30 | — | | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-at-betterhelp-4461902499 |
| Zoox | Senior / Staff Software Engineer - Learned Trajectory Machine Learning Engineer | Senior/Staff | Foster City | 11-28 | — | | seen | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-learned-trajectory-machine-learning-engineer-at-zoox-4463694585 |
| Pinterest | Staff Machine Learning Engineer, Ads Bidding & Pacing | Staff | Palo Alto | 12-03 | — | | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-ads-bidding-pacing-at-pinterest-4473564720 |
| Wayve | Staff / Senior Machine Learning Engineer, Reinforcement Learning | Senior/Staff | Sunnyvale | 11-30 | — | | | https://www.linkedin.com/jobs/view/staff-senior-machine-learning-engineer-reinforcement-learning-at-wayve-4487125702 |
| General Motors | Staff ML Engineer - Embodied AI Scaling Foundations | Staff | Sunnyvale | 11-27 | — | | | https://www.linkedin.com/jobs/view/staff-ml-engineer-embodied-ai-scaling-foundations-at-general-motors-4488067702 |
| Coupang | Staff Machine Learning Engineer | Staff | Mountain View | 12-02 | — | | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-at-coupang-4496972177 |
| Mudflap | Sr/Staff Machine Learning Engineer, Pricing | Senior/Staff | Palo Alto | 12-01 | — | | | https://www.linkedin.com/jobs/view/sr-staff-machine-learning-engineer-pricing-at-mudflap-4496553636 |
| PayPal | Staff Machine Learning Engineer | Staff | San Jose | 12-01 | — | | | https://www.linkedin.com/jobs/view/staff-machine-learning-engineer-at-paypal-4481279487 |
| Salesforce | Sr. Software Engineer, DNS and Cloud Infrastructure | Senior | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/sr-software-engineer-dns-and-cloud-infrastructure-at-salesforce-4489155051 |
| Rad AI | Senior Software Engineer, Infrastructure | Senior | San Francisco | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-infrastructure-at-rad-ai-4495132886 |
| Ripple | Senior Software Engineer, RippleX (Platform) | Senior | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-ripplex-platform-at-ripple-4453588406 |
| Salesforce | Senior/Lead Software Engineer, Site Reliability (Agentforce Operations) | Senior | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/senior-lead-software-engineer-site-reliability-agentforce-operations-at-salesforce-4475076088 |
| SpaceX | Sr. Software Engineer, AI Infrastructure (Starshield) | Senior | Palo Alto | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/sr-software-engineer-ai-infrastructure-starshield-at-spacex-4497801087 |
| Robinhood | Senior Software Engineer, Developer Infrastructure -I5 | Senior | Menlo Park | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/senior-software-engineer-developer-infrastructure-i5-at-robinhood-4495138128 |
| NVIDIA | Senior Staff Software Engineer - AI Agent Platform | Senior Staff | Santa Clara | 11-29 | — | | seen | https://www.linkedin.com/jobs/view/senior-staff-software-engineer-ai-agent-platform-at-nvidia-4479904556 |
| DTEX | Sr Platform Engineer | Senior | Fremont | 12-03 | — | | | https://www.linkedin.com/jobs/view/sr-platform-engineer-at-dtex-4497341200 |
| Peregrine | Staff Software Engineer, Platform | Staff | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-platform-at-peregrine-4492519894 |
| Notable | Staff Software Engineer - Cloud Infrastructure and Applications | Staff | San Mateo | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-infrastructure-and-applications-at-notable-4386877210 |
| Lumos | Senior Software Engineer — Expert Platform | Senior | San Francisco | 11-29 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-expert-platform-at-lumos-4479370332 |
| Lumos | Senior Software Engineer — RL Environments & Sandboxes | Senior | San Francisco | 11-29 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-%E2%80%94-rl-environments-sandboxes-at-lumos-4479363607 |
| Mandolin | Senior Member of Technical Staff, Product | Senior | San Francisco | 11-28 | — | | | https://www.linkedin.com/jobs/view/senior-member-of-technical-staff-product-at-mandolin-4488491674 |
| Develop Health | Senior Full Stack Engineer | Senior | San Francisco | 12-03 | — | | | https://www.linkedin.com/jobs/view/senior-full-stack-engineer-at-develop-health-4482725264 |
| Hinge Health | Senior Software Engineer, Fullstack, Rewards & Incentives | Senior | San Francisco | 11-29 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-fullstack-rewards-incentives-at-hinge-health-4470515373 |
| Burtch Works (recruiter) | Sr Software Engineer | Senior | Hillsborough | 12-03 | — | | | https://www.linkedin.com/jobs/view/sr-software-engineer-at-burtch-works-4457020923 |
| Mendaera, Inc. | Senior Software Engineer - Robotics & Sensor Integration | Senior | San Mateo | 12-02 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-robotics-sensor-integration-at-mendaera-inc-4497866043 |
| Skyrocket Ventures (recruiter) | Senior Software Engineer - LLM and Agentic AI Applications | Senior | SF Bay Area | 12-03 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-llm-and-agentic-ai-applications-profitable-ai-startup-at-skyrocket-ventures-4496994436 |
| Hippocratic AI | AI Engineer (Senior, Staff, Senior Staff, Principal) | Senior–Principal | Menlo Park | 12-02 | — | | seen | https://www.linkedin.com/jobs/view/ai-engineer-senior-staff-senior-staff-principal-at-hippocratic-ai-4408579790 |
| Flow Engineering | Senior Product Engineer | Senior | San Francisco | 12-03 | — | | | https://www.linkedin.com/jobs/view/senior-product-engineer-at-flow-engineering-4473737086 |
| Cline | Senior Agent Software Engineer | Senior | San Francisco | 11-28 | — | | seen | https://www.linkedin.com/jobs/view/senior-agent-software-engineer-at-cline-4441571671 |
| Salesforce | Senior / Lead / Principal Software Engineer, AI – Qualified | Senior–Principal | San Francisco | 11-30 | — | | seen | https://www.linkedin.com/jobs/view/senior-lead-principal-software-engineer-ai-%E2%80%93-qualified-at-salesforce-4453604880 |
| Zoox | Senior / Staff Machine Learning Engineer - Planning | Senior/Staff | Foster City (+ Seattle, Boston) | 12-03 | $254K–$366K (listing) | | | https://jobs.lever.co/zoox/1394e247-f0fe-47eb-bafd-f2e26ac50138 |
| Latitude AI | Senior Software Engineer - Machine Learning - Learned Autonomy Behavior | Senior | Palo Alto (+ Pittsburgh, Detroit) | 12-02 | — | | seen | https://job-boards.greenhouse.io/latitude/jobs/8439533 |
| Scale AI | Senior Quality Software Engineer, Agentic Applications | Senior | San Francisco | 12-01 | $216K–$270K (read 12-02) | | seen | https://job-boards.greenhouse.io/scaleai/jobs/4758377005 |
| Liftoff | Staff Software Engineer, Analytics Platform | Staff | Bay Area (multi-city) | 12-02 | $210K–$260K (listing) | | seen | https://builtin.com/job/staff-software-engineer-analytics-platform/12755303 |
| Snap Inc. | Staff Software Engineer, Android, Level 6 | Staff | Palo Alto / SF (+ NY, Bellevue, LA) | 12-02 | $195K–$343K (listing) | | seen | https://builtin.com/job/staff-software-engineer-android-level-6/12755188 |
| GRAIL | Senior or Staff Software Engineer, Lab Software #5021 | Senior/Staff | Sunnyvale | 12-01 | $136K–$224K (listing) | | seen | https://builtin.com/job/senior-or-staff-software-engineer-lab-software-5021/12752685 |
| Snap Inc. | Staff Software Engineer, Spam and Abuse | Staff | Sunnyvale (+ Bellevue, Santa Monica) | 11-30 (reposted) | $195K–$343K (listing) | | | https://builtin.com/job/staff-software-engineer-spam-and-abuse/11929509 |
| Snap Inc. | Staff Software Engineer, iOS Level 6 (Monetization, Ad Format) | Staff | Sunnyvale (+ LA) | 11-30 | $195K–$343K (listing) | | | https://builtin.com/job/staff-software-engineer-ios-level-6-monetization-ad-format/12701016 |
| General Motors | Senior Software Engineer - Virtual Cloud Platform | Senior | Mountain View (+ Austin, Warren, Milford) | 11-30 | $129K–$198K (listing) | | seen | https://builtin.com/job/senior-software-engineer-virtual-cloud-platform/12628027 |
| Doximity | Senior Software Engineer | Senior | San Francisco / remote | 12-01 | $165K–$227K (listing) | | seen | https://builtin.com/job/senior-software-engineer/12752492 |
| Coinbase | Staff Software Engineer, Developer Infrastructure | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-developer-infrastructure/12805035 |
| Coinbase | Staff Software Engineer, Infrastructure (Datastores) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-infrastructure-datastores/12805038 |
| Coinbase | Staff Software Engineer - Backend (Consumer - Agentic Trading) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-backend-consumer-agentic-trading/12805030 |
| Coinbase | Staff Software Engineer, Security Platform | Staff | Remote-US | 12-02 | — | | | https://builtin.com/job/staff-software-engineer-security-platform/12805046 |
| Coinbase | Staff Software Engineer (Platform - Financial Engineering) | Staff | Remote-US | 12-02 | $218K–$257K (listing) | | | https://builtin.com/job/staff-software-engineer-platform-financial-engineering/12805042 |
| Coinbase | Senior Software Engineer, Core Reliability | Senior | Remote-US | 12-02 | $186K–$219K (listing) | | | https://builtin.com/job/senior-software-engineer-core-reliability/12804996 |
| Coinbase | Senior Software Engineer, Test Infrastructure | Senior | Remote-US | 12-03 | $186K–$219K (listing) | | | https://builtin.com/job/senior-software-engineer-test-infrastructure/12810572 |
| Coinbase | Senior Software Engineer, Certificates Management | Senior | Remote-US | 12-02 | $186K–$219K (listing) | | | https://builtin.com/job/senior-software-engineer-certificates-management/12804994 |
| Affirm | Staff Software Engineer, Backend (Fraud Decisioning) | Staff | Remote-US | 12-02 (reposted) | $204K–$290K (listing) | | | https://builtin.com/job/staff-software-engineer-backend-fraud-decisioning/11599357 |
| Affirm | Senior Software Engineer, Backend (Batch Infra) | Senior | Remote-US | 12-02 (reposted) | $173K–$255K (listing) | | | https://builtin.com/job/senior-software-engineer-backend-batch-infrastructure/10531384 |
| Affirm | Senior Software Engineer, Fullstack (Capital Orchestration) | Senior | Remote-US | 11-30 | $173K–$255K (listing) | | seen | https://builtin.com/job/senior-software-engineer-fullstack-capital-orchestration/12687139 |
| Toast | Senior Software Engineer, Finance Automation | Senior | Remote-US | 12-02 | $159K–$254K (listing) | | | https://builtin.com/job/senior-software-engineer-finance-automation/12785241 |
| Toast | Senior Software Engineer | Senior | Remote-US | 12-01 (reposted) | $159K–$254K (listing) | | seen | https://builtin.com/job/senior-software-engineer/11422336 |
| Shield | Senior Software Engineer - Internal Tools | Senior | Remote-US | 12-02 | $132K–$200K (listing) | | | https://builtin.com/job/senior-software-engineer-internal-tools/12785407 |
| Whatnot | Senior Software Engineer, Infrastructure Traffic | Senior | San Francisco / Seattle | 12-02 (reposted) | — | | | https://builtin.com/job/senior-software-engineer-infrastructure-traffic/12315320 |
| Cohere Health | Staff Software Engineer | Staff | Remote-US | 12-01 (reposted) | $185K–$225K (listing) | | seen | https://builtin.com/job/staff-software-engineer-payment-solutions/10712089 |
| SambaSafety | Senior Software Engineer | Senior | Remote-US | 12-02 | $120K–$180K (listing) | | | https://builtin.com/job/senior-software-engineer/12784973 |
| Cognite | Senior Backend Software Engineer, Atlas AI | Senior | Remote-US (LinkedIn remote filter; lists Phoenix, AZ) | 11-27 | — | | | https://www.linkedin.com/jobs/view/senior-backend-software-engineer-atlas-ai-at-cognite-4367303317 |
| Envision Technology Solutions | Senior Python Backend Engineer (API Development, AI & AWS Cloud) | Senior | Remote-US (filter; lists Atlanta, GA) | 12-02 | — | | | https://www.linkedin.com/jobs/view/senior-python-backend-engineer-api-development-ai-aws-cloud-at-envision-technology-solutions-4496934317 |
| Planet | Staff Software Engineer, Cloud Systems | Staff | Remote-US (filter; lists Austin, TX) | 12-01 | — | | | https://www.linkedin.com/jobs/view/staff-software-engineer-cloud-systems-at-planet-4496596220 |
| Tabs | Staff Infrastructure Engineer | Staff | Remote-US (filter; lists New York, NY) | 12-03 | — | | | https://www.linkedin.com/jobs/view/staff-infrastructure-engineer-at-tabs-4478003038 |
| TensorWave | Senior Staff Infrastructure Engineer - Virtualization | Senior Staff | Remote-US (filter; lists Las Vegas, NV) | 11-28 | — | | | https://www.linkedin.com/jobs/view/senior-staff-infrastructure-engineer-virtualization-at-tensorwave-4452736921 |
| Oracle | Principal Software Engineer, Core Infrastructure | Principal | Remote-US (filter; lists Nashville, TN) | 12-03 | — | | | https://www.linkedin.com/jobs/view/principal-software-engineer-core-infrastructure-at-oracle-4478983171 |
| Fitch Ratings | Senior Software Engineer | Senior | Remote-US (filter; lists New York, NY) | 12-01 | — | | | https://www.linkedin.com/jobs/view/senior-software-engineer-at-fitch-ratings-4426153331 |

**Returned but not listed:**
- Coinbase's other remote Senior/Staff postings: mobile, QA, TRUST Network, FinHub and others.
- Built In rows older than 7 days: Zscaler Sr Staff Full-Stack (8 days) and Zocdoc (10 days).
- OpenAI and SF Compute roles on Ashby with no level in the title.
- Tesla "Staff Growth Engineer, Strategy & Analysis", which is not a software role.
- LinkedIn remote-filter rows that list onsite-looking locations or are off-target: Amazon (Redmond), CVS Health, John Deere, Whisker, Kforce, IntePros, Cyberobotix and Omnissa.
- Built In mobile and C++ rows from non-Bay companies: HCSS and Golden Software.
