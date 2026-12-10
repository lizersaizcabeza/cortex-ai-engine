# GitHub Copilot Instructions — AI & Scenario Engine (cortex-ai-engine)

## System Context
You are working on **cortex-ai-engine** (AI & Scenario Engine) in the Cortex Bank system.
Read the central [Cortex Bank README](https://github.com/lizersaizcabeza/cortex-bank-context#cortex-bank) for system architecture and [AGENTS.md](https://github.com/lizersaizcabeza/cortex-bank-context/blob/main/AGENTS.md) for cross-repository agent rules. These remote files are not automatically loaded, so follow the critical local constraints below even when they are unavailable.

## Local Rules (Specific to this repository)
- Use Spring AI for natural-language scenario generation and incident analysis; Observability detection remains deterministic and belongs to `cortex-sentinel`.
- Never modify balances or accounts, or execute banking operations directly. Request payment and transfer operations through `bank-demo`'s REST API.
- Consume `ai.analysis.requests` and publish analysis results to `ai.analysis.results`; ensure results cannot trigger another analysis request.
- Enforce a strict `contextBudget` for local Ollama prompts.
