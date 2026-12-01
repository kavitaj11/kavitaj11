<div align="center">

![Kavita Jadhav: Developer × Researcher, building production-grade AI assurance](assets/gitprofile_banner.png)

### AI Quality Engineer · Senior SDET · Researcher in AI assurance

I build tools that make AI systems **testable, measurable and auditable**, and I publish the research behind them.<br>
11+ years of test automation for VMware, E\*TRADE / Morgan Stanley, Verizon, Delta Dental and Wells Fargo.

[![Follow](https://img.shields.io/github/followers/kavitaj11?label=Follow&style=social)](https://github.com/kavitaj11)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Kavita%20Jadhav-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kavita-jadhav-tech/)
[![Website](https://img.shields.io/badge/Web-k11softwaresolutions.com-0f172a)](https://k11softwaresolutions.com/)
[![dev.to](https://img.shields.io/badge/dev.to-kavitaj11-0A0A0A?logo=devdotto&logoColor=white)](https://dev.to/kavitaj11)
[![Books on Leanpub](https://img.shields.io/badge/Books-Leanpub-1C1C1C?logo=leanpub&logoColor=white)](https://leanpub.com/u/kavita-jadhav-tech)
[![Consulting](https://img.shields.io/badge/Available%20for-consulting-2dd4bf)](https://k11softwaresolutions.com/contact)

</div>

> 🌟 **Finalist, Women in Tech & AI Global Awards 2026:** Female Founder Rising Star (Cybersecurity, Responsible AI & Developer Assurance), for building release decision intelligence at K11. [See my nominee page](https://www.womentech.net/nominee/all/all/172123): sharing it counts as a vote.

---

## 🚀 Now shipping: MCP servers for QA teams

Give Claude (or any MCP client) testing tools that check their work against the real system and leave evidence a reviewer can follow. All ten are free, MIT licensed and listed in the official [MCP Registry](https://registry.modelcontextprotocol.io).

| | What it does | Install |
|---|---|---|
| **[k11 Playwright QA](https://github.com/K11-Software-Solutions/k11techlab-playwright-qa-mcp)** | User stories to Playwright tests with verified locators. Self-healing with confidence, reasons and the runner-up; `heal-ci` opens a pull request with an audit report. | [![npm](https://img.shields.io/npm/v/k11-playwright-qa-mcp?label=npm)](https://www.npmjs.com/package/k11-playwright-qa-mcp) |
| **[k11 Selenium QA](https://github.com/K11-Software-Solutions/k11techlab-selenium-qa-mcp)** | The same for Selenium in Python and Java, fixing Page Objects and `@FindBy` where they live, and reverting any fix that doesn't pass. | [![PyPI](https://img.shields.io/pypi/v/k11-selenium-qa-mcp?label=PyPI)](https://pypi.org/project/k11-selenium-qa-mcp/) |
| **[k11 Appium QA](https://github.com/K11-Software-Solutions/k11techlab-appium-qa-mcp)** | Self-healing locators for native and hybrid Android and iOS apps, fixing Python and Java Page Objects and verifying every fix by re-running it. | [![PyPI](https://img.shields.io/pypi/v/k11-appium-qa-mcp?label=PyPI)](https://pypi.org/project/k11-appium-qa-mcp/) |
| **[k11 API Contract QA](https://github.com/K11-Software-Solutions/k11techlab-api-contract-qa-mcp)** | Which services an API change breaks before merge, and why, for OpenAPI, Swagger, GraphQL, gRPC, AsyncAPI and SOAP; drift checks against deployed services; a verdict on every pull request. | [![PyPI](https://img.shields.io/pypi/v/k11-api-contract-qa-mcp?label=PyPI)](https://pypi.org/project/k11-api-contract-qa-mcp/) |
| **[k11 API Functional QA](https://github.com/K11-Software-Solutions/k11techlab-api-functional-qa-mcp)** | Functional API tests from user stories, with database checks and negative tests generated from the spec; guardrails keep it away from production data. | [![PyPI](https://img.shields.io/pypi/v/k11-api-functional-qa-mcp?label=PyPI)](https://pypi.org/project/k11-api-functional-qa-mcp/) |
| **[k11 API Security QA](https://github.com/K11-Software-Solutions/k11techlab-api-security-qa-mcp)** | OWASP API Top 10 tests from your spec as two test users (BOLA, broken auth, mass assignment, data exposure), plus scanner findings new since main. | [![PyPI](https://img.shields.io/pypi/v/k11-api-security-qa-mcp?label=PyPI)](https://pypi.org/project/k11-api-security-qa-mcp/) |
| **[k11 Integration QA](https://github.com/K11-Software-Solutions/k11techlab-integration-qa-mcp)** | Flows across the API, Kafka messages, consumers, dead-letter queues, batch jobs and the database, with AsyncAPI checks. | [![PyPI](https://img.shields.io/pypi/v/k11-integration-qa-mcp?label=PyPI)](https://pypi.org/project/k11-integration-qa-mcp/) |
| **[LLM Assure](https://github.com/K11-Software-Solutions/k11techlab-llm-assurance-toolkit)** | Red-teams chatbots, RAG apps and agents: 41 OWASP LLM Top 10 probes, adaptive attacks driven by Claude, a CI gate and an audit-ready report. | [![PyPI](https://img.shields.io/pypi/v/k11-llm-assure-mcp?label=PyPI)](https://pypi.org/project/k11-llm-assure-mcp/) |
| **[k11 Performance QA](https://github.com/K11-Software-Solutions/k11techlab-performance-qa-mcp)** | Load tests from your API flows or existing JMeter results: per-endpoint SLOs, and regressions against a baseline that must be statistically significant. | [![PyPI](https://img.shields.io/pypi/v/k11-performance-qa-mcp?label=PyPI)](https://pypi.org/project/k11-performance-qa-mcp/) |
| **[k11 Release Gate](https://github.com/K11-Software-Solutions/k11techlab-release-gate-mcp)** | One release decision from all the evidence above under a written policy: ship, ship with conditions, needs a named person, or block, with an audit trail. | [![PyPI](https://img.shields.io/pypi/v/k11-release-gate-mcp?label=PyPI)](https://pypi.org/project/k11-release-gate-mcp/) |

**And the agent that ties them together:** the **[k11 Release Readiness Agent](https://github.com/K11-Software-Solutions/k11techlab-release-readiness-agent)**, a Claude Code plugin. Ask *can we ship this branch?* and it plans the checks the change needs, gathers the evidence with the servers above, and returns a deterministic verdict (ship, ship with conditions, needs a person, or block) you can defend in an audit.

**And in CI:** the **[k11 Release Gate Action](https://github.com/K11-Software-Solutions/k11techlab-release-gate-action)** posts that verdict on every pull request with one line: `uses: K11-Software-Solutions/k11techlab-release-gate-action@v1`. [See it decide on a live demo](https://github.com/K11-Software-Solutions/k11techlab-release-gate-demo).

**And the book:** [*Release Readiness Agent: Shipping with Evidence*](https://k11-software-solutions.github.io/k11techlab-release-readiness-book/), the free manual for the whole system, from the first test to a release decision you can defend.

## 🧭 Learn AI quality engineering: 10 open labs

A free, runnable curriculum for testing AI the way we test software. Every lab runs locally with **no API key** and ends in CI quality gates.

**[Start with the roadmap →](https://github.com/K11-Software-Solutions/becoming-ai-quality-engineer)** · model testing · LLM-judge reliability · data quality · security · agents · multi-agent · MCP supply chain · performance and cost · production monitoring · **[assurance case capstone](https://github.com/K11-Software-Solutions/ai-assurance-case-lab)** (NIST AI RMF, ISO/IEC 42001, EU AI Act)

All labs: **[K11 Tech Lab on GitHub](https://github.com/K11-Software-Solutions)**

## 📄 Research: Agentic AI Quality Engineering (IJECS, 2026)

A six-paper, peer-reviewed series, with open-source reference code where it applies.

1. [Autonomous CI/CD Quality Assurance Using LangGraph Multi-Agent Orchestration and Risk-Proportionate Human-in-the-Loop Control](https://doi.org/10.18535/ijecs/v15i06.5563) · [code](https://github.com/K11-Software-Solutions/k11techlab-agentic-ai-qa-system)
2. [LLM Safety as a Quality Gate: Bias, Fairness and Robustness Evaluation in CI/CD via GitHub Apps](https://doi.org/10.18535/ijecs.v15i07.5576) · [code](https://github.com/K11-Software-Solutions/llm-eval-agent-app)
3. [Beyond Static Gates: Closing the Detect–Fix–Learn Loop in Agentic CI/CD Quality Assurance](https://doi.org/10.18535/ijecs.v15i07.5577)
4. [Cross-Repository Contract Testing and Change Impact Analysis in Microservice CI/CD](https://doi.org/10.18535/ijecs.v15i07.5599) · [code](https://github.com/K11-Software-Solutions/k11techlab-microservice-qa-system)
5. [Beyond Binary Verdicts: Aleatoric Uncertainty Quantification in Agentic CI/CD Quality Pipelines](https://doi.org/10.18535/ijecs.v15i07.5614)
6. [Beyond a Single Threshold: Uncertainty Source Classification and Type-Stratified Conformal Prediction for Agentic CI/CD](https://doi.org/10.18535/ijecs.v15i08.5684)

## 🧪 Test automation frameworks

Production-style starters with page objects, CI pipelines, reporting and AI-assisted test generation:
[Playwright + Python](https://github.com/K11-Software-Solutions/k11techlab-playwright-python-ai-assisted-framework) ·
[Playwright + TypeScript](https://github.com/K11-Software-Solutions/K11TechLab-playwright-typescript-ai-augmented-framework) ·
[Playwright + JavaScript](https://github.com/K11-Software-Solutions/K11TechLab-playwright-javascript-ai-augmented-framework) ·
[Selenium + Java](https://github.com/K11-Software-Solutions/k11TechLab-selenium-java-fullstack-framework) ·
[Cucumber BDD + Java](https://github.com/K11-Software-Solutions/k11TechLab-cucumber-bdd-java-fullstack-framework) ·
[Serenity Screenplay](https://github.com/K11-Software-Solutions/k11TechLab-serenity-screenplay-framework) ·
[Vibium + Jest](https://github.com/K11-Software-Solutions/k11TechLab-vibium-jest-ai-test-framework) ·
[Adaptive Test Intelligence](https://github.com/K11-Software-Solutions/adaptive-test-intelligence)

## 🛠️ Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?logo=selenium&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![Claude](https://img.shields.io/badge/Claude%20%2B%20MCP-D97757?logo=anthropic&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)

<details>
<summary><b>Full-stack portfolio projects</b></summary>

- [AI developer portfolio (Gemini + Cloud Run)](https://github.com/kavitaj11/kavita-jadhav-ai-developer-portfolio): Gemini-backed chat behind a secure backend proxy, Dockerized and deployed on Cloud Run ([walkthrough](https://dev.to/kavitaj11/ai-powered-portfolio-full-stack-developer-showcase-with-google-gemini-cloud-run-2aaj))
- [AI assurance with Promptfoo](https://github.com/kavitaj11/weoptimize.ai_assurance_promptfoo): LLM evaluation, regression testing and red-teaming scenarios
- [LLM Testing Hub](https://github.com/K11-Software-Solutions/llm-testing-hub): prompt regression, red-teaming and risk audits with Promptfoo, LangTest and DeepEval
- [Full-stack developer capstone](https://github.com/kavitaj11/xrwvm-fullstack_developer_capstone)
- [Apollonia Dental: employee management CRUD app](https://github.com/kavitaj11/apollonia-dental-practice-employee-management-system-CRUD-web-app)
- [Greenspot Grocer: relational database redesign](https://github.com/kavitaj11/greenspot-grocery-portfolio-database-project)
- [Rumi Press: Django expense tracker](https://github.com/kavitaj11/django_based_rumi_press_book_distribution_expense_tracker)
- [Euro Orbit: 7-day weather forecast app](https://github.com/kavitaj11/euro-orbit-travel-agency-7-day-weather-forecast-app)

</details>

---

## 📬 Stay in the loop

- **[Trustworthy AI Engineering](https://www.linkedin.com/newsletters/trustworthy-ai-engineering-7521267953363832832/)**: practical AI assurance, every two weeks
- **[SDET Insights](https://www.linkedin.com/newsletters/sdet-insights-7354009267919613954/)**: test automation, weekly
- **Work with me:** adoption help for these tools, team workshops and custom MCP servers at **[k11softwaresolutions.com](https://k11softwaresolutions.com/contact)**

<div align="center">

**If something here saved you time, follow me and star the repo. It helps other engineers find it.**

</div>

## Flagship Repositories

- [K11 Release Readiness Agent](https://github.com/K11-Software-Solutions/k11techlab-release-readiness-agent)
- [Agentic AI QA System](https://github.com/K11-Software-Solutions/k11techlab-agentic-ai-qa-system)
- [LLM Eval Agent App](https://github.com/K11-Software-Solutions/llm-eval-agent-app)
- [Adaptive Test Intelligence](https://github.com/K11-Software-Solutions/adaptive-test-intelligence)
- [Microservice QA System](https://github.com/K11-Software-Solutions/k11techlab-microservice-qa-system)

### Legacy and Learning Repositories

Legacy and coursework repositories are archived where possible to keep this profile focused on production K11 systems, responsible AI, and leadership outcomes.