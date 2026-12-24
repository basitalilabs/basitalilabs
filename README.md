<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./light.svg">
  <img src="./dark.svg" alt="Basit Ali, full-stack developer, backend first. Node.js, PostgreSQL, MongoDB and React." width="100%">
</picture>

I build web applications with Node.js and React, and I care most about the part users never see: the API, the database, and what happens when something fails halfway through.

## Featured projects

### [Distributed Job Processor](https://github.com/basitalilabs/distributed-job-processor)

[![tests](https://github.com/basitalilabs/distributed-job-processor/actions/workflows/test.yml/badge.svg)](https://github.com/basitalilabs/distributed-job-processor/actions)

A background job queue built directly on PostgreSQL, with no Redis and no queue library. Workers claim jobs with row-level locks, so two workers never pick up the same one.

- Retries with backoff and jitter, cron schedules, crash recovery and signed webhooks
- 65 automated tests against a real database, run by CI on every push
- 2.87x faster with three workers than with one, in a [30-job simulated test](https://github.com/basitalilabs/distributed-job-processor/blob/main/docs/test-results.md)

`Node.js` `Express` `PostgreSQL` `Docker`

### More projects

| Project | What it does | Built with |
| :-- | :-- | :-- |
| [EduPay](https://github.com/basitalilabs/edupay) | Fee management for schools. Each institute's data is kept separate, with three user roles, PDF receipts and automatic email reminders. | React, Express, MongoDB |
| [Mini IMS](https://github.com/basitalilabs/Inventory_db) | Inventory REST API in raw SQL, with JWT auth, validation, rate limiting and a Jest test suite. | Express, PostgreSQL |
| [TaskHive](https://github.com/basitalilabs/TaskHive) | Task manager with accounts, priorities, due dates and search. [Live demo](https://task-hive-seven.vercel.app) | React, Express, MongoDB |

## Engineering stack

| Area | Tools |
| :-- | :-- |
| **Languages** | JavaScript, TypeScript, C++, SQL |
| **Backend** | Node.js, Express, REST APIs, JWT auth |
| **Databases** | PostgreSQL, MongoDB, Mongoose |
| **Frontend** | React, Vite, Tailwind CSS |
| **Tooling** | Docker, GitHub Actions, Jest, Git |

## Merged pull requests on team projects

- **[DermaTune #2](https://github.com/Hassan-creater/DermaTune/pull/2)**: user profile manager, pipeline orchestrator and FastAPI backend for a bilingual skincare advisor
- **[WirasatWizard #1](https://github.com/Lanx-I-Natales/WirasatWizard/pull/1)**: Pakistani inheritance law mode, more heir types and input checks for an inheritance calculator
- **[WirasatWizard #2](https://github.com/Lanx-I-Natales/WirasatWizard/pull/2)**: FastAPI layer and the full React front end, from calculator to printable report

## Connect

[basitaibhatti57@gmail.com](mailto:basitaibhatti57@gmail.com) · [github.com/basitalilabs](https://github.com/basitalilabs)
