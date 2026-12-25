# Hi, I'm Dani 👋

**AI Automation Engineer.** I built from scratch a system of AI agents that finds defects in 4 software products.

📫 [LinkedIn](https://www.linkedin.com/in/daniloberr) · daniellopezberrocal@gmail.com · 🗺️ [What I'm learning](#learning-path)

---

## 🤖 What I built

I automate processes and repetitive work with AI agents that check each other. At Elite Sports 17, the first use case is quality assurance (QA): the system covers web, API and Android, it's in daily use, one person runs it, and the developers confirm almost every defect it reports. The same workflow can automate business processes in other departments.

```mermaid
flowchart LR
    A["🔎 One agent<br/>finds a defect"] --> B["🔁 Another reproduces it<br/>independently"]
    B --> C["⚖️ If it's serious, a third<br/>tries to disprove it"]
    C --> D["🙋 I decide<br/>what gets published"]
    D --> E["📋 Developers get a<br/>GitHub issue"]
    E ~~~ F["&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
    style F fill:none,stroke:none
```

- **Generative AI:** multi-agent orchestration with Claude Code. One agent per product, another that coordinates them, and specialised subagents with their own prompts. Hooks act as guardrails, and I track token usage every week.
- **Process improvement:** I audited the QA process with data, found its bottlenecks and implemented my own improvement plan.
- **Automated testing after every deployment:** Playwright and axe-core on the web, and Hurl on the REST APIs.
- **Software engineering:** internal tools in Python with version control, AI code review, tests, Ruff and mypy in GitHub Actions.

**Next in the system:** agent evaluation (evals), observability with OpenTelemetry, RAG and MCP, structured output, and the test suites in CI/CD with Docker.

The code belongs to the company, so it isn't here.

---

<a id="learning-path"></a>

## 🗺️ What I'm learning: AI automation

Eleven courses and one official certification, in order and in my own time: low-code automation, agents, evals, MCP and RAG.

**📍 Now: step 1 of 12 · [Claude Code in action](https://academy.claude.com/courses/claude-code-in-action)** 🔄

```text
Courses          ▱▱▱▱▱▱▱▱▱▱▱   0 / 11
Certification    ▱             0 / 1
```

| # | Step | From | What it adds | |
|---|---|---|---|---|
| 1 | [Claude Code in action](https://academy.claude.com/courses/claude-code-in-action) | Anthropic | The tool I use every day, in depth | 🔄 |
| 2 | [n8n Essentials](https://learn.n8n.io/courses/course-v1:n8n+N8N101+2026H2/about) | n8n | First low-code workflows | ⬜ |
| 3 | [n8n Integrations](https://learn.n8n.io/courses/course-v1:n8n+N8N102+2026H2/about) | n8n | Connecting APIs | ⬜ |
| 4 | [n8n In Practice](https://learn.n8n.io/courses/course-v1:n8n+N8N103+2026H2/about) | n8n | Agents inside workflows, and testing them | ⬜ |
| 5 | [Cloud flows in Power Automate](https://learn.microsoft.com/en-us/training/paths/build-optimize-cloud-flows-power-automate/) | Microsoft | Low-code automation in Microsoft 365 | ⬜ |
| 6 | [Agent in a day](https://learn.microsoft.com/en-us/training/paths/agents-online-workshop/) | Microsoft | An agent built with Copilot Studio | ⬜ |
| 7 | [AI Agents Fundamentals](https://kodekloud.com/courses/ai-agents-fundamentals) | KodeKloud | How agents work, in code | ⬜ |
| 8 | Evaluating Agents With LangSmith | KodeKloud | Measuring whether an agent gets it right (evals) | ⬜ |
| 9 | [Build an MCP server](https://academy.claude.com/courses/build-an-mcp-server) | Anthropic | Connecting agents to any API | ⬜ |
| 10 | [Building AI Agents with Claude Agent SDK](https://kodekloud.com/courses/learn-by-doing-building-ai-agents-with-claude-agent-sdk) | KodeKloud | My own agents, in code | ⬜ |
| 11 | [Fundamentals of RAG](https://kodekloud.com/courses/fundamentals-of-rag) | KodeKloud | Agents that search documents before they answer | ⬜ |
| 12 | 🎓 [GitHub Certified: Agentic AI Developer (GH-600)](https://learn.microsoft.com/en-us/credentials/certifications/agentic-ai-developer/) | GitHub | Official certification | ⬜ |

✅ done · 🔄 in progress · ⬜ next · 🎓 official certification

---

## 🧭 Where I'm coming from

- **AI Automation Engineer at Elite Sports 17** *(since January 2026)*. I built the company's quality assurance from scratch, as the automated system above.
- **Programming background**, mostly in Python (Flask, Django, SQL and REST APIs). I completed Harvard's CS50 courses *(2024–2025)*: computer science, Python, SQL and web programming. Some of my code is here, like a [restaurant reservation app](https://github.com/DaniLoBerr/restaurant-reservation-web) and an [expense tracker API](https://github.com/DaniLoBerr/expense-tracker-api).
- **Computer Engineering degree**, part-time, at Universitat Oberta de Catalunya *(in progress)*.
- **Before software:** nearly ten years running the technical side of live radio at Cadena COPE.
- **Languages:** Spanish (native) · English (C1).
