# StagePass — Event & Ticket Booking Platform

A production-quality, **$0** Java Full Stack learning project built step-by-step using a real enterprise **Jira → Implementation → Testing → Confluence** workflow.

## Tech Stack ($0 / Open-Source)
- **Backend:** Java 25 LTS, Spring Boot 4.x, Spring Security (JWT + RBAC), Spring Data JPA, Flyway
- **Database & Cache:** PostgreSQL 17, Redis 7, Mailpit (local SMTP) via Docker Compose
- **Frontend:** React, TypeScript, Vite, Tailwind CSS *(deferred until backend track is complete)*
- **Testing & QA:** JUnit 5, Mockito, Testcontainers, Vitest, Playwright + `axe-core`, k6
- **Observability & AI:** Micrometer, Prometheus, Grafana, `pgvector` + local Ollama (with mock fallback)

## Repository Structure
```text
├── .agents/rules/     # Antigravity living project context & rules
├── .github/           # PR templates & CI/CD workflows
├── backend/           # Java 25 + Spring Boot 4 API
├── frontend/          # React + TypeScript UI
├── infra/             # Docker Compose, Prometheus/Grafana, k6 scripts
├── GEMINI.md          # Antigravity mentor & architecture rules
└── README.md
```

## Project Tracking
- **Jira Project:** `SCRUM` (`anirbanmishra7005.atlassian.net`)
- **Confluence Space:** `StagePass Engineering` (`SCRUM`)
