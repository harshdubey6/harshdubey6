# Hi, I'm Harsh Dubey 👋

**I'm an AI engineer. I build agents that answer from real data, ask before they change anything, and stay affordable to run.**

I also have a strong backend background, so I build the APIs, data pipelines and background jobs behind those agents.

[![Portfolio](https://img.shields.io/badge/Portfolio-B4532F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.harshdubey.online/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/harshdubey6/)
[![Email](https://img.shields.io/badge/Email-30363D?style=for-the-badge&logo=gmail&logoColor=white)](mailto:dubeyharsh320@gmail.com)

<img src="./assets/text-to-sql-agent.svg" width="100%" alt="Animation of a text-to-SQL agent. It is asked which three cities ordered the most last month, then reads the schema, writes a SQL query, checks that it is read-only, runs it, and answers with a bar chart.">

<sub>How my text-to-SQL agent works, shown with sample data.</sub>

## AI agents I've built

### Text-to-SQL agent
Ask a business question in plain English and get a table, chart or CSV export. The agent must read the schema before it writes SQL, and it can only run read-only queries.

`Azure AI Foundry` `Azure AI Search` `Azure Functions` `Microsoft Fabric` `Python`

### Document agent
Answers questions using only the source PDFs and links to the exact page. If the document doesn't cover something, it says so instead of guessing.

`Microsoft Agent Framework` `RAG` `Azure AI Search` `Document Intelligence` `FastAPI`

### CRM agent
Finds and summarizes customer records, then prepares updates from a chat message. Nothing is saved until a person confirms it.

`Microsoft Agent Framework` `Azure OpenAI` `Tool calling` `FastAPI`

<sub>The code for these three is private. ReviewScope, below, is public.</sub>

## Featured project: [ReviewScope](https://github.com/harshdubey6/ReviewScope)

A self-hostable AI code reviewer for GitHub pull requests.

<img src="./assets/reviewscope-pipeline.svg" width="100%" alt="Diagram of ReviewScope. A pull request enters a job queue. Static rules, code search and the linked issue give context. A model is chosen by pull request complexity, and the review is posted as comments. Threads close once issues are fixed.">

- **Lower cost:** picks a lighter or stronger model based on how complex the PR is, and skips a review if nothing has changed
- **Better context:** combines 18 static rules, code search and the linked issue before asking the model
- **Less noise:** closes its own review threads once the issue is fixed

`TypeScript` `Hono` `Next.js` `PostgreSQL` `Redis` `BullMQ` `Qdrant`

## What I'm good at

- **AI agents:** tool calling, RAG, guardrails, and human approval for changes
- **AI optimization:** prompt caching, shorter chat history, and matching the model to the task
- **Backend:** clean, tested APIs, job queues, databases and sign-in
- **Frontend:** chat interfaces and dashboards with React and Next.js

## Open-source contributions

| Project | What I contributed |
|---|---|
| [**nanocoder**](https://github.com/Nano-Collective/nanocoder)<br>AI coding agent for the terminal | Traced 11 Windows test failures to path handling ([#2882](https://github.com/Nano-Collective/nanocoder/issues/2882)) and [wrote a fix](https://github.com/Nano-Collective/nanocoder/compare/main...harshdubey6:nanocoder:test/windows-path-specs) |
| [**cve-bin-tool**](https://github.com/ossf/cve-bin-tool)<br>Vulnerability scanner | Found that UTF-16 `requirements.txt` files are skipped with no warning, so nothing gets checked ([#6512](https://github.com/ossf/cve-bin-tool/issues/6512)) |

## Tech stack

| Area | Tools |
|---|---|
| **AI** | Azure AI Foundry, Microsoft Agent Framework, Azure AI Search, Qdrant, Gemini |
| **Cloud** | Azure, AWS, Google Cloud, Docker, Kubernetes |
| **Backend** | Python, FastAPI, Flask, TypeScript, Node.js, NestJS, Hono |
| **Data** | PostgreSQL, Microsoft Fabric, MySQL, MongoDB, Redis, Neo4j |
| **Frontend** | React, Next.js, Redux, Tailwind CSS |

---

**Building something with AI agents?** [Send me an email](mailto:dubeyharsh320@gmail.com). I'd be glad to talk.
