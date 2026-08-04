# 🤖 Multi-Agent-Dev-System

### A team of AI agents that build software concurrently and check each other — a planner, an implementer, a tester, a project-manager, and a reviewer working in parallel.

![Chain M](https://img.shields.io/badge/Chain%20M-7C3AED?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

> ⬜ **Scaffold pending.** Part of **Chain M — Prompt AI & LLMs**.

## Why I built this
Two goals at once: **understand concurrency** (agents running in parallel, coordinating, avoiding races) and **learn to orchestrate AI agents that test and review each other** rather than one model doing everything.

## The agents
| Agent | Responsibility |
|---|---|
| **Project Manager** | Owns the plan/requirements, sequences work, arbitrates. |
| **Planner** | Turns requirements into a concrete task breakdown. |
| **Implementer** | Writes the code for each task. |
| **Tester** | Writes and runs tests against the implementer's output. |
| **Reviewer** | Non-invasive code review of the result (ties to the AI-Code-Reviewer project). |

Agents **test and critique each other** (implementer ↔ tester, reviewer over both), coordinated by the PM.

## The concurrency angle (learning goal)
Agents run **concurrently** (async / parallel workers) — so this is a real lesson in coordination, shared-state safety, and avoiding races/deadlocks between workers. The same locking ideas appear in the unit-application concurrency rule in my Chain G work.

## Tech (planned)
Python + asyncio for concurrent orchestration; Claude (latest model) for each agent role via the claude-api patterns; a shared task/state store. Human-in-the-loop checkpoints.

## Why This Matters (Industry Application)
Multi-agent orchestration and concurrency are both in-demand, hard-to-fake skills. Building agents that verify each other — with human checkpoints — is exactly where serious agentic engineering is headed.

---
Part of the [Post-Bootcamp Challenge](https://github.com/niciahrymer-hillian/Post-Bootcamp-Challenge). Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
