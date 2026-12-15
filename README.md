# Denis Mikryukov · Python Backend Developer

I build Python services that turn manual work into repeatable workflows. My projects include a document generator for engineers and a personal assistant you can use through an API, Telegram, or an MCP client.

[**Telegram**](https://t.me/mikryukoff17) · [**Email**](mailto:den20011709@gmail.com) · Yekaterinburg, Russia · English B2

## Selected projects

### [DocPipeAI](https://github.com/mikryukoff/DocPipeAI-portfolio) · Engineering document automation

![Time per document: 1 hour to under 1 minute](https://img.shields.io/badge/Time_per_document-1_hour_to_under_1_min-238636?style=flat-square) ![Manual work reduced by 80–90%](https://img.shields.io/badge/Manual_work-80%E2%80%9390%25_less-238636?style=flat-square)

Engineers used to spend about an hour preparing each pipeline passport. I built a service that extracts specifications from PDF, Excel, and Word files, structures the data, and generates a Word document in under a minute.

- Worked directly with the engineers, designed the backend, and deployed the system on the customer’s servers.
- Added role-based access, an audit log, and live progress updates over WebSocket for background jobs.

The [public code](https://github.com/mikryukoff/DocPipeAI-portfolio/tree/main/backend/app) is a reduced snapshot with synthetic examples. Customer files and production templates are excluded under NDA.

### [AI-Secretary](https://github.com/mikryukoff/AI-Secretary) · Personal project

![234 tests passed](https://img.shields.io/badge/Tests_passed-234-238636?style=flat-square) ![64 integration tests](https://img.shields.io/badge/Integration_tests-64-238636?style=flat-square)

I wanted to manage tasks, notes, and plans from different tools without duplicating the business logic. A FastAPI service, a Telegram bot, and a local MCP server share the same application layer and asynchronous PostgreSQL repositories.

- Built the MCP server and client, then verified the workflow end to end alongside the Telegram integration.
- Tested database migrations against a separate PostgreSQL instance, including upgrades that preserve existing tasks.

[Browse the tests](https://github.com/mikryukoff/AI-Secretary/tree/main/backend/tests) · [See the second iteration’s test results](https://github.com/mikryukoff/AI-Secretary/blob/main/docs/iterations/02-telegram-mcp.md#результат-sec-021)

### More work

| Project | What I built |
| :--- | :--- |
| [Internships Parser](https://github.com/mikryukoff/InternshipsParser) | An asynchronous pipeline that collected, cleaned, and deduplicated **10,000+ job listings**, with a [REST API](https://github.com/mikryukoff/InternshipsParser/blob/main/api/API_DOCS.md) and Telegram alerts. |
| [AI English Tutor](https://github.com/mikryukoff/ai-language-tutor) | A FastAPI backend for **100+ concurrent users**, with JWT authentication and a language model from Hugging Face. |
| [Common](https://github.com/mikryukoff/Common) | A reusable FastAPI starter with async SQLAlchemy, Alembic migrations, JWT cookies, and [coding agent instructions](https://github.com/mikryukoff/Common/blob/main/AGENTS.md). |

## Tools I use

| Area | Technologies |
| :--- | :--- |
| Backend | Python · FastAPI · asyncio · aiohttp · Pydantic · REST · WebSocket |
| Data & messaging | PostgreSQL · MySQL · SQLAlchemy · Alembic · Redis · Celery · RabbitMQ |
| Testing & delivery | pytest · pytest-asyncio · Ruff · Pyright · Docker Compose · GitLab CI · Nginx |
| AI & automation | MCP · LangChain · LangGraph · RAG · Codex · aiogram · Selenium |

I’m studying Applied Informatics at Ural Federal University and looking for a **Python backend role** on a product team. [Get in touch on Telegram →](https://t.me/mikryukoff17)


## Contact

[![Telegram](https://img.shields.io/badge/Telegram-@mikryukoff17-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/mikryukoff17)
[![Email](https://img.shields.io/badge/Email-Contact_me-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:den20011709@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-mikryukoff-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/mikryukoff)
