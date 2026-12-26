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

## 🗺️ What I'm learning

I'm going deeper into AI automation, in my own time, with **Claude Code**, the tool I use every day: getting more out of agents, hooks and custom commands.

---

## 🧭 Where I'm coming from

- **AI Automation Engineer at Elite Sports 17** *(since January 2026)*. I built the company's quality assurance from scratch, as the automated system above.
- **Programming background**, mostly in Python (Flask, Django, SQL and REST APIs). I completed Harvard's CS50 courses *(2024–2025)*: computer science, Python, SQL and web programming. Some of my code is here, like a [restaurant reservation app](https://github.com/DaniLoBerr/restaurant-reservation-web) and an [expense tracker API](https://github.com/DaniLoBerr/expense-tracker-api).
- **Computer Engineering degree**, part-time, at Universitat Oberta de Catalunya *(in progress)*.
- **Before software:** nearly ten years running the technical side of live radio at Cadena COPE.
- **Languages:** Spanish (native) · English (C1).
