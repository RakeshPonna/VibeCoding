# Vibe Coding

A structured project starter and AI-assisted documentation blueprint for taking a software product from initial idea to production.

## Overview

`Vibe Coding` provides a standard project layout alongside a **15-step sequence of prompt templates** in [`docs/`](./docs). Each prompt builds on the previous documents as its source of truth, guiding an AI coding agent (or developer) to produce consistent, production-ready specifications before and during implementation.

## Folder Structure

```text
Vibe Coding/
├── docs/                       # Ordered AI prompt templates (Steps 1–15)
│   ├── 1. PRD.md
│   ├── 2. DESIGN.md
│   ├── 3. ARCHITECTURE.md
│   ├── 4. DATABASE.md
│   ├── 5. API.md
│   ├── 6. AGENTS.md
│   ├── 7. README.md
│   ├── 8. PLAN.md
│   ├── 9. SETUP.md
│   ├── 10. FEATURES.md
│   ├── 11. AUTHENTICATION.md
│   ├── 12. MCP.md
│   ├── 13. INTEGRATIONS.md
│   ├── 14. TESTING.md
│   └── 15. Debugging.md
├── public/                     # Static public assets
├── src/                        # Application source code
├── tests/                      # Unit, integration, and E2E tests
├── .env                        # Local environment variables (do not commit secrets)
├── .gitignore                  # Git ignore rules
├── package.json                # Project manifest and scripts
└── README.md                   # Project documentation (this file)
```

## Documentation Workflow (`docs/`)

Run the prompts in order. Each step references earlier documents so naming, architecture, schemas, and APIs stay aligned.

| Step | Prompt File | Generates | Primary Inputs |
| --- | --- | --- | --- |
| 1 | [1. PRD.md](./docs/1.%20PRD.md) | `PRD.md` | `[PROJECT IDEA]` |
| 2 | [2. DESIGN.md](./docs/2.%20DESIGN.md) | `DESIGN.md` | `PRD.md` |
| 3 | [3. ARCHITECTURE.md](./docs/3.%20ARCHITECTURE.md) | `ARCHITECTURE.md` | `PRD.md`, `DESIGN.md` |
| 4 | [4. DATABASE.md](./docs/4.%20DATABASE.md) | `BACKEND.md` (schema & backend guide) | `PRD.md` – `FEATURES.md` |
| 5 | [5. API.md](./docs/5.%20API.md) | `API.md` | `PRD.md`, `ARCHITECTURE.md`, `DATABASE.md` |
| 6 | [6. AGENTS.md](./docs/6.%20AGENTS.md) | `AGENTS.md` | `PRD.md`, `ARCHITECTURE.md`, `DATABASE.md`, `API.md` |
| 7 | [7. README.md](./docs/7.%20README.md) | `README.md` | `PRD.md` – `AGENTS.md` |
| 8 | [8. PLAN.md](./docs/8.%20PLAN.md) | `PLAN.md` | `PRD.md` – `AGENTS.md` |
| 9 | [9. SETUP.md](./docs/9.%20SETUP.md) | `SETUP.md` | `PRD.md` – `API.md`, `PLAN.md` |
| 10 | [10. FEATURES.md](./docs/10.%20FEATURES.md) | `FEATURES.md` | `PRD.md` – `SETUP.md` |
| 11 | [11. AUTHENTICATION.md](./docs/11.%20AUTHENTICATION.md) | `AUTHENTICATION.md` | `PRD.md` – `FEATURES.md`, `BACKEND.md` |
| 12 | [12. MCP.md](./docs/12.%20MCP.md) | `MCP.md` | `PRD.md` – `AUTHENTICATION.md` |
| 13 | [13. INTEGRATIONS.md](./docs/13.%20INTEGRATIONS.md) | `INTEGRATIONS.md` | `PRD.md` – `FEATURES.md`, `MCP.md` |
| 14 | [14. TESTING.md](./docs/14.%20TESTING.md) | `TESTING.md` | All previous documents |
| 15 | [15. Debugging.md](./docs/15.%20Debugging.md) | `DEBUGGING.md` | All previous documents |

## How to Use

1. **Define your idea**: Open [docs/1. PRD.md](./docs/1.%20PRD.md) and replace `[PROJECT IDEA]` with a clear description of what you want to build.
2. **Generate specs sequentially**: Feed each prompt (1 → 15) to your AI coding agent along with the previously generated documents as context, and save the Markdown output.
3. **Review and approve**: Resolve any assumptions or open decisions flagged in `PRD.md` before moving to `DESIGN.md` and `ARCHITECTURE.md`.
4. **Configure & build**: Follow the generated `SETUP.md` and `PLAN.md` to install dependencies in `package.json`, configure `.env`, and implement features inside `src/` with tests in `tests/`.
