---
trigger: always_on
---
# StagePass Living Context

- **Atlassian Site:** `anirbanmishra7005.atlassian.net`
- **Jira Project:** `SCRUM` (`id: 10000`)
- **Confluence Space:** `SCRUM` (`spaceId: 131075`), Root Page: `StagePass Engineering` (`458753`)

## Active Track (Backend-First)
- **Completed:** `EPIC-1` (`SCRUM-5` — `SCRUM-15`, `SCRUM-16`, `SCRUM-17`, `SCRUM-19` Ready For Release; `SCRUM-18` React Skeleton deferred to Frontend track)
- **Current Epic:** `SCRUM-6` — EPIC-2: Core Backend Standards & Observability Baseline
- **Next Story:** `SCRUM-20` — STAGE-201: Global Exception Handling (RFC 7807)
- **Upcoming in EPIC-2:** `SCRUM-21` (`STAGE-202`), `SCRUM-22` (`STAGE-203`), `SCRUM-23` (`STAGE-204`)

## Local Environment Notes
- **Build Tool:** Maven (`backend/mvnw.cmd`), Spring Boot `4.2.0`, Java 25/26
- **Containers:** Docker Desktop (`infra/docker-compose.yml` -> Postgres 17, Redis 7, Mailpit)
- **Windows Maven SSL:** Pass `-Djavax.net.ssl.trustStoreType=WINDOWS-ROOT` (or set `MAVEN_OPTS`) if Maven Central hits PKIX cert errors

## Key Confluence Page IDs
- `458753`: StagePass Engineering (Root)
- `491521`: 01. Architecture & Decisions (`393218`: ADR-001)
- `524289`: 02. Infrastructure & Observability (`491537`: Local Development Setup)
- `229617`: 03. Authentication & Security (`393234`, `557073`, `753665`, `786433`)
- `557057`: 04. Event & Venue Domain
- `622593` / `05`: Booking, Concurrency & Payments
- `655361`: 08. AI Capabilities
- `688129`: 09. Performance & Load Testing
- `720897`: 10. QA Automation, CI/CD & Runbooks
