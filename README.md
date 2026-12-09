# Hi, I'm Mohamed Irfanullah 👋

**Full Stack Developer | Node.js · NestJS · Next.js · Job Queues · LLM Agents**

Full Stack Developer with about 2 years of experience building REST and GraphQL APIs for B2B supply chain systems. I work with job queues (BullMQ/Redis), concurrency control, relational data modeling, AWS and Docker, and I build reliable infrastructure for LLM agents.

📍 India · ✉️ [mohamedirfan1720@gmail.com](mailto:mohamedirfan1720@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/mdirfanul) · 🐦 [X](https://www.x.com/Muhmdirfan3)

---

## 🚀 Featured projects

### [agent-relay](https://github.com/MdIrfan-ul/agent-relay): crash-resilient runtime for LLM agents
*NestJS · TypeScript · BullMQ · PostgreSQL · Docker* · [Demo](https://www.youtube.com/watch?v=wmGrHbZglVQ)

- Checkpoints every LLM and tool call in Postgres, so a crashed run resumes from its last saved step on another worker instead of restarting.
- Idempotent tool execution and fenced writes. In a 200-run chaos test with 177 worker kills, every run completed with zero duplicate side effects and exact token accounting.
- Control experiments show why each safeguard matters: without idempotency keys, 15% of runs duplicated side effects; without fencing, a paused worker miscounted tokens on 8 of 20 runs.
- Includes retries with backoff, dead-lettering, cancellation, and a reconciler for orphaned runs.

### [TaskFlow AI](https://github.com/MdIrfan-ul/task_flow): full-stack project management app
*Next.js · NestJS · MySQL · Sequelize · OpenAI API*

- Monorepo with a NestJS REST API and a Next.js (App Router, TypeScript, Tailwind CSS) frontend.
- Google/GitHub OAuth and JWT auth with refresh-token rotation (httpOnly cookies), bcrypt hashing and role-based workspace access.
- OpenAI-powered prompt pipeline that turns a task title into a structured task breakdown.
- Drag-and-drop Kanban board (dnd-kit) with a dashboard and workspace/project pages.

## 💼 Experience

**Software Engineer, OzziTech** · Chennai · Dec 2025 – Present
- Built a real-time operations dashboard with Next.js and Server-Sent Events to stream live order and delivery updates.
- Built order and delivery management on BullMQ and Redis and resolved concurrency issues in order processing.
- Optimized Sequelize/MySQL data models and removed N+1 queries in large-scale transaction systems.
- Implemented AWS S3 document storage and AWS SNS event-driven alerts for supply chain workflows.

**Associate Software Engineer, GlobeWebizze** · Chennai · Nov 2024 – Dec 2025
- Built the initial REST and GraphQL APIs for B2B supply chain workflows between multiple partners.
- Modeled MySQL schemas with Sequelize for high-volume transaction data.
- Delivered WebSocket-based live shipment tracking, giving partners real-time visibility into order status.

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | JavaScript, TypeScript, Python |
| **Backend** | Node.js, Express, NestJS, GraphQL, WebSockets |
| **Frontend** | React, Next.js, React Native, Tailwind CSS |
| **Databases & Queues** | MySQL, PostgreSQL, MongoDB, Redis, BullMQ, Sequelize, TypeORM |
| **Cloud & DevOps** | AWS (S3, SNS, EC2), Docker, Docker Compose |
| **AI** | LLM APIs (OpenAI and OpenAI-compatible), tool calling, agent workflows, prompt engineering |
| **Concepts** | Concurrency control, idempotency, fault tolerance, chaos testing, system design (LLD) |

## 🎓 Education

BCA, Jamal Mohamed College, Tiruchirappalli (2020 – 2023) ·
