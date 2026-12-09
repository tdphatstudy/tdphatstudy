<h1 align="center">Tran Dai Phat</h1>

<p align="center">
  <img src="assets/banner.svg" width="560" alt="Animated retro terminal. Boot log: TypeScript, Go, Ruby, Python, Vue, React, NestJS, FastAPI, Rails, PostgreSQL, Redis, BigQuery, Claude Code, Cursor, Codex CLI. PHAT in pixel letters. Tran Dai Phat, Full-stack Engineer with 3+ years, founding-team engineer at UCTalent, Ho Chi Minh City. Status bar: UCTalent, SURF 2024 first prize, tdphat.io.vn." />
</p>

<p align="center">
  <a href="#about"><code>[ about ]</code></a>
  <a href="#experience"><code>[ experience ]</code></a>
  <a href="#stack"><code>[ stack ]</code></a>
  <a href="#ai-engineering"><code>[ ai ]</code></a>
  <a href="#projects"><code>[ projects ]</code></a>
  <a href="#contact"><code>[ contact ]</code></a>
</p>

<p align="center">
  <img src="assets/neofetch.svg" width="600" alt="neofetch card. Name Tran Dai Phat. Role Full-stack Engineer, 3+ years. Now UCTalent, founding team. Previously Golden Owl, Rails Developer. Languages TypeScript, Go, Ruby, Python. Frontend Vue 3, React, React Native. Backend NestJS, FastAPI, Rails, Go. Data PostgreSQL, Redis, BigQuery. AI LangChain, RAG, agents. Infra GCP, AWS, Docker, CI/CD. Ho Chi Minh City. tdphat.io.vn." />
</p>

---

## ~/about

Full-stack engineer with 3+ years shipping production web products and owning both frontend and backend codebases.

Founding-team engineer at **UCTalent**, a referral-based recruitment platform and first-prize winner of the Da Nang Innovation Startup Competition 2024, building the core product, LLM features (LangChain, RAG, structured output) and an external data pipeline. Previously built web and mobile products at **Golden Owl**, including a gig worker platform.

I work agent-first with Claude Code and Cursor, kept on track by repo rules, skills, hooks and review in CI.

---

## ~/experience

<p align="center">
  <img src="assets/experience.svg" width="600" alt="Career timeline as a git graph, newest first. UCTalent full-stack developer, founding team, current. Golden Owl Rails developer, July 2023 to August 2025. Full-time at UCTalent from June 2025. Launched on Product Hunt, December 2024 to January 2025. First Prize at the Da Nang Innovation Startup Competition 2024, showcased at DAVAS 2024. Joined UCTalent founding team in 2024. Joined Golden Owl July 2023. B.IT, Saigon University, 2019 to 2023." />
</p>

**UCTalent** · Full-stack Developer, founding team (2024 – present) — covers backend, frontend, data, DevOps and security.

- Referral job board [uctalent.io](https://uctalent.io) and free Referral ATS [business.uctalent.io](https://business.uctalent.io): NestJS and FastAPI APIs, JWT/OAuth, on-chain referrals via thirdweb, GA4 to BigQuery analytics.
- External data pipeline: scheduled harvester (SerpApi, Bright Data proxies) feeding a PostgreSQL staging-to-production flow where an LLM classifies each record with structured output.
- AI products: a RAG assistant that cites its source passages, and an AI sales agent with function calling and lead capture.
- GCP and Cloud Build, VPS administration, monitoring and backups, and security controls and audit evidence for ISO 27001.

**Golden Owl Solutions** · Ruby on Rails Developer (Jul 2023 – Aug 2025) — backend and full-stack developer in Agile/Scrum teams with pull-request code review.

- Gig worker platform (Rails, PHP, React, React Native): multi-role permissions, shift scheduling, timesheets, credential verification, notifications. Production database with hundreds of thousands of users.
- Multi-tenant SaaS (Rails, React, Go, Vue): ticketing, discount codes, QR check-in, and an onboarding portal where each payment provisions a dedicated instance.
- Stripe checkout and webhooks, Moodle web services, maps and location services, and crawlers (SerpApi, headless browser, Sidekiq) processing thousands of records a day.

---

## ~/stack

```text
$ cat skills.txt
languages
  typescript · javascript
  go · ruby · python
  php · sql
frontend
  vue 3 · react
  react native · vite
  tailwind css
  ~ pinia · vue router
  ~ tanstack query
backend
  nestjs · fastapi · rails
  go · express · rest
  sidekiq · jwt · oauth
  stripe · email/sms
  ~ gin · sqlc · openapi
data
  postgresql · mysql
  redis · bigquery
  indexing · query tuning
  ~ elasticsearch
  ~ rabbitmq · kafka
  ~ outbox pattern
crawling
  serpapi · bright data
  headless browsers
  html parsing · cron jobs
ai / llm
  langchain · rag
  structured output
  function calling
  prompt versioning · evals
devops · security
  docker · gcp · aws
  cloud build · gh actions
  vps · monitoring · backups
  iso 27001 controls
  ~ kubernetes
  ~ prometheus · grafana
design · testing
  solid · clean arch · ddd
  multi-tenant design
  rspec · jest · playwright
  thirdweb · smart contracts

~ = familiar with
```

---

## ~/ai-engineering

<p align="center">
  <img src="assets/agents.svg" width="560" alt="AI-assisted engineering pipeline: spec with constraints, acceptance criteria and tests first; small verifiable steps; repo rules and reusable skills; guard hooks and scoped permissions; MCP for controlled tool access; Claude Code, Cursor, Codex CLI, Qwen Code; I read every diff; AI review in CI with lint, tests and build passing; output that compiles but is not correct is rejected." />
</p>

Claude Code and Cursor are my main implementation tools, alongside Codex CLI, Qwen Code and Antigravity. I built [AI Coordinator](https://github.com/tdphatstudy/ai-coordinator) so every agent works from the same skills, workflows and rules.

```text
$ cat PRINCIPLES
> Clarity over cleverness
> Measure before optimizing
> Automate repetitive work
> Design for change
> Own the system in production
```

---

## ~/projects

- [**AI Coordinator**](https://github.com/tdphatstudy/ai-coordinator) · `Node.js` `CLI` `MCP` — one setup for many coding agents: installs and syncs shared skills, workflows, MCP presets and agent profiles across Claude Code, Codex CLI, Qwen Code and Antigravity.
- [**Marka**](https://github.com/tdphatstudy/OfficeFusion_Marka) · `Electron` `React` `TypeScript` — desktop Markdown editor that pages through files up to 10 GiB, recovers unsaved drafts after a crash and opens files over SSH and WSL; covered by Playwright smoke tests.
- [**DevUtils**](https://github.com/tdphatstudy/dev-utils) · `Electron` `React` `TypeScript` — offline developer toolbox with 30 tools for JSON/YAML, diffs, JSONPath, hashing, JWT and network lookups.
- Also: [`metis`](https://github.com/tdphatstudy/metis) (a browser CLI in Rust) and [`wheater-cli`](https://github.com/tdphatstudy/wheater-cli) (weather check CLI).

---

## ~/recognition

- **First Prize**, Da Nang Innovation Startup Competition 2024 (SURF 2024), chosen from nearly 30 projects, as part of the UCTalent founding team.
- Showcased at the Da Nang Venture and Angel Summit (DAVAS) 2024.
- Launched on Product Hunt, Dec 2024 – Jan 2025: on-chain referral platform, job board and an AI career assessment tool.

---

## ~/education

```text
$ cat education.txt
B.IT · Saigon University
2019 – 2023

$ cat languages.txt
vietnamese · native
english · working proficiency
```

---

## ~/contact

- Web: [tdphat.io.vn](https://tdphat.io.vn)
- Email: [tdphat.study@gmail.com](mailto:tdphat.study@gmail.com)
- LinkedIn: [linkedin.com/in/tdphat](https://www.linkedin.com/in/tdphat/)
- Location: Ho Chi Minh City

---

<p align="center">
  <sub>Building software that is easier to understand, operate, and evolve.</sub>
</p>
