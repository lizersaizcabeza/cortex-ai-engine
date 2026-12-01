# GitHub Copilot Instructions — AI & Scenario Engine (cortex-ai-engine)

## System Context
You are working on **cortex-ai-engine** (AI & Scenario Engine) in the Cortex Bank system.
For the complete system architecture, communication matrix, Kafka topics, and global development rules, you MUST read the `AGENTS.md` file located in the central [cortex-bank-context](https://github.com/lizersca/cortex-bank-context) repository. Always apply those global rules in addition to the local ones below.

## Local Rules (Specific to this repository)
- Use Spring AI for scenario generation from natural language and incident analysis.
- NEVER modify balances, accounts, or execute banking operations directly. You must request operations via REST to the `bank-demo` service.
- Consume `ai.analysis.requests` from Kafka and publish results to `ai.analysis.results`.
- The context window for local models (Ollama) is limited. Design prompts with a strict `contextBudget`.
