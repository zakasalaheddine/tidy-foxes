# TidyFoxes — Product Requirements Document (PRD)

**Version:** 4.0  
**Author:** Salah  
**Status:** Draft  
**Last Updated:** February 2026  
**Changes from v3:** Replaced Anthropic SDK with Vercel AI SDK + OpenRouter. Added per-agent model config (primary, fallbacks, experiment pool). Added Model Arena functional requirements and associated risks.

---

## 1. Overview

### Problem Statement

Managing multiple AI workflows requires not just a unified interface, but also the ability to experiment with which AI models perform best for specific tasks. Different models have different strengths — and there is no good way to compare them on real tasks without a structured system.

### Solution

TidyFoxes is a personal multi-agent AI system accessible through one Telegram bot. Every agent runs on a configurable model stack via OpenRouter, with automatic fallbacks if the primary model is unavailable. Any agent can be triggered into Model Arena mode — running the same task across multiple models in parallel, sending all results for the user to compare, and logging the winner to build a performance dataset over time.

### Target User

Solo user (Salah). This is a personal tool, not a SaaS product.

---

## 2. Goals

### Primary Goals

- Build a fleet of specialized AI agents accessible from a single Telegram interface
- Each agent runs on a configurable primary model with automatic fallback chain
- Agents can be compared across multiple models via manual arena mode trigger
- Arena results are logged to agent memory to build model performance intelligence over time
- The system grows its own fleet, agents collaborate, agents acquire skills — all from previous versions
- Multiple instances of the same agent run in parallel safely

### Non-Goals (v1)

- Automatic model switching based on performance data (user always picks)
- Multi-user support
- Web dashboard or admin UI
- Monetization

---

## 3. Core Concepts

### The Fox

| Component | Description |
|-----------|-------------|
| `persona.md` | Name, personality, tone, mission |
| `memory.md` | Living knowledge base — includes Model Performance Log |
| `tools.ts` | Zod-based tool definitions + implementations (colocated) |
| `config.json` | Schedule, model stack, concurrency, arena pool, thresholds |
| `feedback.md` | User notes the Fox reads and absorbs |
| `index.ts` | Agent entry point — calls `generateText()` via AI SDK |

### The LLM Layer

All model calls use the Vercel AI SDK (`ai`) with OpenRouter (`@openrouter/ai-sdk-provider`) as the provider. One API key (`OPENROUTER_API_KEY`) replaces all individual provider keys. The agentic loop is managed by `generateText()` with `maxSteps` — no manual while loop in any agent.

### The Model Arena

A mode available to all User Foxes. Triggered manually via Telegram. Runs all models in `experimentModels` in parallel on the same task. Sends labeled results to the user. Logs the user's choice to the Fox's memory.

### The Router

Classifies intent and detects arena commands (`[agent] compare`, `[agent] arena`). Routes to `agentRunner.ts` in normal or arena mode accordingly.

### Fox Types, Agent Runner, Message Bus, Spawn Manager, Skill Architect

Unchanged from v3.

---

## 4. Functional Requirements

### 4.1 Telegram Bot

- Single bot handles all agent interactions
- Routes on-demand messages to the correct Fox
- Detects arena commands and routes to `agentRunner.ts` in arena mode
- Delivers autonomous Fox outputs and arena result messages
- Supports Markdown formatting
- Restricted to user's Telegram chat ID
- Command handlers: `keep [agent]`, `remove [agent]`, `approve [skill]`, `reject [skill]`, `[1/2/3]` (arena winner selection)

### 4.2 Agent (Fox) Requirements

Each Fox must:
- Declare `model`, `fallbackModels`, and `experimentModels` in `config.json`
- Use `generateText()` from the AI SDK with OpenRouter as provider
- Pass `fallbackModels` as `providerOptions.openrouter.models` for automatic fallback
- Use Zod-based tool definitions — tool schema and implementation colocated in `tools.ts`
- Read Model Performance Log from memory at run start and reference it in output where relevant
- All other requirements unchanged from v3

### 4.3 LLM Layer (`core/llm.ts`)

- Instantiate OpenRouter provider with `OPENROUTER_API_KEY`
- Export `getModel(modelId: string)` — returns a model instance for use in `generateText()`
- No model-specific logic — all model selection happens in agent configs

### 4.4 Model Arena (`core/arena.ts`)

- `runArena(agentId, task)` — reads `experimentModels` from agent config, runs all in parallel
- Each model receives identical system prompt and task
- All runs happen simultaneously — arena respects `maxConcurrentRuns` as one slot
- `formatArenaMessage(results)` — formats all results into a single labeled Telegram message
- Message includes: model name, output, and a prompt to reply with a number to pick winner
- Bot waits for reply — on receiving a number, calls `logArenaResult()`
- `logArenaResult(agentId, task, models, winner, notes?)` — appends to agent's `memory.md` under Model Performance Log section

### 4.5 Per-Agent Model Config

Every agent `config.json` must include:

```json
{
  "model": "anthropic/claude-sonnet-4-6",
  "fallbackModels": ["anthropic/claude-haiku-4-5", "openai/gpt-4o-mini"],
  "experimentModels": ["anthropic/claude-sonnet-4-6", "google/gemini-pro-1.5", "openai/gpt-4o"],
  "cronSchedule": "...",
  "maxTokens": 4096,
  "maxConcurrentRuns": 3,
  "memoryCompressionThreshold": 5000
}
```

System Foxes (`_spawnManager`, `_skillArchitect`) must have empty `experimentModels: []` — arena mode is never available to them.

### 4.6 Memory — Model Performance Log

Every Fox's `memory.md` includes a **Model Performance Log** section. This section is:
- Written to by `arena.ts` after each arena run (never by the Fox itself)
- Read by the Fox at run start as part of its context
- Used by the Fox to inform its output — e.g. noting which model tends to perform better for which task
- Never used to automatically change the primary model (that requires user approval via config change)

Format:

```markdown
## Model Performance Log

### [Task Type]
| Date | Models | Winner | Notes |
|------|--------|--------|-------|
| [date] | [model list] | [winner] | [optional note] |

### Patterns Observed
- [Fox's own synthesis of what the data shows]
```

### 4.7 Scheduler

Unchanged from v3. All invocations through `agentRunner.ts`.

### 4.8 Router

Unchanged from v3, with addition: detects `compare` / `arena` keywords and routes to arena mode.

### 4.9 Memory System

Unchanged from v3. Lock-protected writes. Added Model Performance Log section to standard structure.

### 4.10 Feedback System

Unchanged from v3.

### 4.11 Self-Improvement

Unchanged from v3. Model config changes (e.g. changing primary model based on arena data) proposed via Telegram, applied manually.

### 4.12 Concurrency

Unchanged from v3. Arena runs consume one `maxConcurrentRuns` slot.

### 4.13 Dynamic Agent Spawning

Unchanged from v3. Spawned agents scaffolded with full model config including all three model fields.

### 4.14 Agent-to-Agent Communication

Unchanged from v3.

### 4.15 Self-Acquired Skills

Unchanged from v3.

---

## 5. Non-Functional Requirements

- **Model availability:** If primary model is unavailable, OpenRouter automatically tries fallbacks — no manual intervention needed
- **Arena latency:** All models run in parallel — arena completes in the time of the slowest model, not the sum
- **Cost visibility:** OpenRouter dashboard provides per-model cost breakdown — no additional tracking needed in-app
- **Concurrency:** Same as v3 — arena runs count as one slot
- **Reliability:** If one model fails during arena, remaining results are still sent — partial arena results are acceptable
- **Security:** Single `OPENROUTER_API_KEY` — never passed to agent context
- **Portability:** Deployable on any Node.js host with persistent writable filesystem

---

## 6. Agent Roadmap

### v1 — Infrastructure + First Fox

| Component | Details |
|-----------|---------|
| AI SDK + OpenRouter setup | `core/llm.ts`, `getModel()` |
| Arena runner | `core/arena.ts` — full implementation |
| _spawnManager | System Fox with model config |
| _skillArchitect | System Fox with model config |
| Nova (xContent) | Full Fox with experimentModels, arena-ready |

### v2 — Fleet Expansion

| Agent | Primary | experimentModels | maxConcurrentRuns |
|-------|---------|-----------------|-------------------|
| Scout (standup) | claude-haiku-4-5 | haiku, gemini-flash, gpt-4o-mini | 1 |
| Atlas (research) | claude-opus-4-6 | opus, gpt-4o, gemini-pro-1.5 | 2 |
| Brief (Slack) | claude-sonnet-4-6 | sonnet, gemini-pro-1.5, gpt-4o | 5 |

### v3 — Arena Intelligence

- Fox references Model Performance Log in daily output ("Gemini has been winning for hooks lately")
- Fox proposes primary model change via Telegram when pattern is strong enough
- Arena history informs which models are included in future experiment pools

---

## 7. Success Metrics

- All agents run on correct primary model with fallback working when tested
- Arena mode produces results from all models in parallel within 30 seconds
- Arena results logged correctly after every user selection
- Model Performance Log grows over time and shows meaningful patterns
- Fox output quality improves as arena data accumulates
- All v3 success metrics still hold

---

## 8. Risks & Mitigations

| Risk | Mitigation |
|------|-----------|
| OpenRouter outage | All models unavailable — notify via Telegram, retry after 5 min |
| Primary model unavailable | OpenRouter native fallback fires automatically |
| All fallback models unavailable | Catch error, notify via Telegram with model names |
| One arena model fails mid-run | Send partial results — note which model failed in message |
| Arena results sent but user never picks | Timeout after 10 minutes — log as "no selection" in memory |
| Arena costs spike (many models, large tasks) | `experimentModels` max 5 entries; warn in Telegram if estimated cost is high |
| Model Performance Log grows too large | Subject to same `memoryCompressionThreshold` as rest of memory |
| Fox auto-switches model without approval | Fox can only suggest — config changes require user approval |
| Memory write conflict between parallel runs | File lock per agent — unchanged from v3 |
| Agent-to-agent call depth loops | Max depth 3 — unchanged from v3 |
| Skill Architect writes broken code | tsx --noEmit validation — unchanged from v3 |
| LLM costs spike | `maxConcurrentRuns` cap + OpenRouter cost dashboard |
| Telegram bot compromised | Whitelist single chat ID — unchanged |
| Agent runs fail silently | All errors caught and pushed to Telegram — unchanged |
