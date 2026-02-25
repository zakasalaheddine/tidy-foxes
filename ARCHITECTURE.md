# TidyFoxes — Architecture

**Version:** 4.0  
**Last Updated:** February 2026  
**Changes from v3:** Replaced Anthropic SDK with Vercel AI SDK + OpenRouter. Added per-agent model config with fallbacks. Added Model Arena — manual multi-model comparison with winner logging.

---

## Overview

TidyFoxes is a Node.js/TypeScript service that runs two parallel systems from a single process: a Telegram bot (on-demand) and a scheduler (autonomous). Both systems share the same agent fleet and core utilities.

**LLM layer:** All model calls go through the Vercel AI SDK with OpenRouter as the provider. This gives every Fox access to any model from any provider — Anthropic, OpenAI, Google, Mistral — through one unified interface. Each Fox declares its own primary model, fallback chain, and optional experiment pool in `config.json`.

**Model Arena:** Any Fox can be triggered into arena mode via Telegram command. In arena mode, all models in `experimentModels` run the same task in parallel, results are sent to you labeled by model, and you pick the winner. Results are logged in the Fox's memory to build a performance dataset over time.

**Concurrency model:**
- Different agents always run in parallel and never block each other
- The same agent can run multiple concurrent instances (up to `maxConcurrentRuns`)
- Memory writes are protected by a per-agent file lock so concurrent runs never lose updates

---

## System Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                           src/index.ts                               │
│                  (boots bot + scheduler together)                    │
└────────────────────────────┬─────────────────────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              ▼                             ▼
   ┌─────────────────┐           ┌─────────────────────┐
   │   src/bot/      │           │   src/scheduler/    │
   │   index.ts      │           │   jobs.ts           │
   │                 │           │                     │
   │ Telegraf bot    │           │ node-cron jobs +    │
   │ Receives msgs   │           │ bus polling (1 min) │
   └────────┬────────┘           └──────────┬──────────┘
            │                               │
            ▼                               │
   ┌─────────────────┐                      │
   │   src/bot/      │                      │
   │   router.ts     │                      │
   │                 │                      │
   │ Classifies      │                      │
   │ intent via LLM  │                      │
   │ Detects 'compare'│                     │
   │ arena commands  │                      │
   │ Picks agent OR  │                      │
   │ → SpawnManager  │                      │
   └────────┬────────┘                      │
            │                               │
            └──────────────┬────────────────┘
                           ▼
              ┌────────────────────────┐
              │  src/core/             │
              │  agentRunner.ts        │
              │                        │
              │  - parallel dispatch   │
              │  - concurrent tracking │
              │  - memory lock mgmt    │
              │  - arena mode dispatch │
              └────────────┬───────────┘
                           │
         ┌─────────────────────────────────────────────┐
         │                src/agents/                  │
         │                                             │
         │  User Foxes:                                │
         │  xContent/  standup/  research/  ...        │
         │                                             │
         │  System Foxes:                              │
         │  _spawnManager/   _skillArchitect/          │
         │                                             │
         │  All extend base.agent.ts                   │
         └──────────────────┬──────────────────────────┘
                            │
         ┌──────────────────┴──────────────────────────┐
         ▼                                             ▼
┌─────────────────────┐                  ┌────────────────────────────┐
│    src/bus/         │                  │      src/core/             │
│                     │                  │                            │
│ Async message queue │                  │  llm.ts      ← AI SDK +   │
│ bus.ts              │                  │                  OpenRouter │
│ types.ts            │                  │  arena.ts    ← Model Arena │
│ queue/[agent].json  │                  │  telegram.ts               │
└─────────────────────┘                  │  memory.ts                 │
                                         │  agentRegistry.ts          │
                                         │  agentRunner.ts            │
                                         └────────────────────────────┘
```

---

## Directory Structure

```
/
├── src/
│   ├── index.ts
│   │
│   ├── bot/
│   │   ├── index.ts
│   │   └── router.ts                   # Also detects arena commands:
│   │                                   # "[agent] compare", "[agent] arena"
│   │
│   ├── agents/
│   │   ├── base.agent.ts
│   │   ├── _spawnManager/
│   │   ├── _skillArchitect/
│   │   ├── xContent/
│   │   │   ├── index.ts
│   │   │   ├── persona.md
│   │   │   ├── memory.md
│   │   │   ├── feedback.md
│   │   │   ├── tools.ts
│   │   │   └── config.json             # model, fallbackModels,
│   │   │                               # experimentModels, maxConcurrentRuns
│   │   ├── standup/
│   │   └── research/
│   │
│   ├── bus/
│   │   ├── bus.ts
│   │   ├── types.ts
│   │   └── queue/
│   │
│   ├── scheduler/
│   │   └── jobs.ts
│   │
│   └── core/
│       ├── llm.ts                      # AI SDK + OpenRouter client
│       │                               # getModel(modelId) → model instance
│       ├── arena.ts                    # Model Arena runner
│       │                               # runArena(agentId, task) → results
│       │                               # formatArenaMessage() → Telegram msg
│       │                               # logArenaResult() → memory update
│       ├── telegram.ts
│       ├── memory.ts                   # read/write/compress + lock
│       ├── agentRegistry.ts
│       └── agentRunner.ts              # Normal + arena mode dispatch
│
├── docs/
├── .env
├── .env.example
├── tsconfig.json
└── package.json
```

---

## Key Design Decisions

### 1. Vercel AI SDK + OpenRouter

All LLM calls use the Vercel AI SDK (`ai` package) with the OpenRouter provider (`@openrouter/ai-sdk-provider`). This replaces the Anthropic SDK entirely.

**Why AI SDK:**
- Single unified interface for all providers — same `generateText()` call regardless of model
- Built-in agentic loop via `maxSteps` — eliminates the manual while loop in every agent
- Tool definitions use Zod schemas — cleaner and type-safe
- Tool definition and implementation colocated — no separate `executeTool` switch statement

**Why OpenRouter on top:**
- Access to every major model through one API key
- Native fallback support — pass a model list, OpenRouter tries them in order
- Model availability monitoring — if a model is down, next fallback fires automatically
- Cost tracking per model built into the dashboard

**core/llm.ts:**

```typescript
import { createOpenRouter } from "@openrouter/ai-sdk-provider"

const openrouter = createOpenRouter({
  apiKey: process.env.OPENROUTER_API_KEY
})

export function getModel(modelId: string) {
  return openrouter(modelId)
}
```

**Agent usage:**

```typescript
import { generateText } from "ai"
import { getModel } from "../../core/llm"
import config from "./config.json"

const result = await generateText({
  model: getModel(config.model),
  system: systemPrompt,
  tools: toolDefinitions,   // Zod-based, colocated with implementation
  maxSteps: 20,
  providerOptions: {
    openrouter: {
      models: [config.model, ...config.fallbackModels]
    }
  }
})
```

### 2. Per-Agent Model Configuration

Each agent's `config.json` declares three model-related fields:

```json
{
  "model": "anthropic/claude-sonnet-4-6",
  "fallbackModels": [
    "anthropic/claude-haiku-4-5",
    "openai/gpt-4o-mini"
  ],
  "experimentModels": [
    "anthropic/claude-sonnet-4-6",
    "google/gemini-pro-1.5",
    "openai/gpt-4o"
  ],
  "cronSchedule": "0 8 * * *",
  "maxTokens": 4096,
  "maxConcurrentRuns": 3,
  "memoryCompressionThreshold": 5000
}
```

| Field | Purpose |
|-------|---------|
| `model` | Primary model used on every normal run |
| `fallbackModels` | Tried in order if primary fails — handled by OpenRouter natively |
| `experimentModels` | Pool of models used in arena mode — all run in parallel |

**Recommended models per agent:**

| Agent | Primary | Fallbacks | Experiment Pool |
|-------|---------|-----------|----------------|
| Nova (xContent) | claude-sonnet-4-6 | claude-haiku-4-5, gpt-4o-mini | sonnet, gemini-pro-1.5, gpt-4o |
| Scout (standup) | claude-haiku-4-5 | gemini-flash-1.5 | haiku, gemini-flash, gpt-4o-mini |
| Atlas (research) | claude-opus-4-6 | claude-sonnet-4-6, gpt-4o | opus, gpt-4o, gemini-pro-1.5 |
| Router | claude-haiku-4-5 | gemini-flash-1.5 | — (router never uses arena) |
| _spawnManager | claude-opus-4-6 | claude-sonnet-4-6 | — (system fox, no arena) |
| _skillArchitect | claude-opus-4-6 | claude-sonnet-4-6 | — (system fox, no arena) |

### 3. Model Arena

The Model Arena is a capability available to all User Foxes. It is not a separate agent — it is a mode triggered by a Telegram command and executed by `core/arena.ts`.

Full details in **System E** below.

### 4. System Foxes vs User Foxes

System Foxes (`_spawnManager`, `_skillArchitect`) never use arena mode. They always run on their primary model with fallbacks only.

### 5. Agent Registry + File-Based Bus

Unchanged from v3.

### 6. Concurrency by Default

Unchanged from v3. All execution goes through `agentRunner.ts`.

### 7. Secrets Isolation

Single `OPENROUTER_API_KEY` replaces all individual provider keys. Still loaded at process level, never passed into agent context.

---

## System A — Dynamic Agent Spawning

Unchanged from v3. Spawn Manager scaffolds new Fox folders including all model config fields.

---

## System B — Agent-to-Agent Communication

Unchanged from v3. Real-time `callAgent()` and async bus with 48h TTL.

---

## System C — Self-Acquired Skills via Skill Architect

Unchanged from v3. Skill Architect builds, validates, and sends for approval.

---

## System D — Concurrency Model

Unchanged from v3. Different agents always parallel, same-agent runs capped by `maxConcurrentRuns`, memory writes lock-protected.

---

## System E — Model Arena

### Trigger

You send a message to the Telegram bot using any of these patterns:

```
nova compare
nova arena
nova: compare tweet ideas
@nova compare
```

The router detects the `compare` or `arena` keyword alongside an agent name and routes to `agentRunner.ts` in arena mode instead of normal mode.

### Arena Flow

```
You: "nova compare"
         │
         ▼
router.ts detects arena command for xContent agent
         │
         ▼
agentRunner.ts → arena mode → calls arena.ts
         │
         ▼
arena.ts reads xContent/config.json → gets experimentModels list
         │
         ▼
Runs all models in parallel (each gets identical system prompt + task):
  ├── generateText({ model: getModel("anthropic/claude-sonnet-4-6"), ... })
  ├── generateText({ model: getModel("google/gemini-pro-1.5"), ... })
  └── generateText({ model: getModel("openai/gpt-4o"), ... })
         │
         ▼
All complete → arena.ts formats results into single Telegram message
         │
         ▼
🏟️ *Nova — Model Arena* · Feb 25

─────────────────────
1️⃣ claude-sonnet-4-6
"AI agents aren't the future. They're the boring present most devs ignore."
↳ Thread starter · Scored: 8/10

2️⃣ gemini-pro-1.5
"I built a personal AI fleet that texts me every morning. No dashboard. Just Telegram."
↳ Single tweet · Scored: 9/10

3️⃣ gpt-4o
"What if your side project had employees? Mine does. They're all AI."
↳ Single tweet · Scored: 8/10
─────────────────────
Reply with model number to log the winner.
         │
You: "2"
         │
         ▼
arena.ts logs result to xContent/memory.md:
  - Task: tweet ideas
  - Models: sonnet, gemini-pro-1.5, gpt-4o
  - Winner: gemini-pro-1.5
  - Date: Feb 25
```

### Arena Result Logging

After you pick a winner, `arena.ts` calls `logArenaResult()` which appends to the Fox's memory under a dedicated **Model Performance Log** section. The Fox reads this section on every normal run and uses it to inform its own output quality awareness — noting which model tends to win for which task type.

### What the Fox Does with Arena Data

The Fox's memory accumulates a performance table over time:

```markdown
## Model Performance Log

### Tweet Ideas Task
| Date | Models | Winner | Notes |
|------|--------|--------|-------|
| Feb 25 | sonnet, gemini, gpt-4o | gemini-pro-1.5 | More punchy hooks |
| Feb 20 | sonnet, gpt-4o | sonnet | Gemini unavailable |

### Patterns Observed
- gemini-pro-1.5 consistently wins for single tweet hooks
- claude-sonnet wins for thread starters and longer-form angles
- gpt-4o useful as perspective but rarely wins outright
```

The Fox does not automatically switch its primary model based on this data — that would require your approval as a config change. But it can reference these patterns in its Telegram output, noting things like "Gemini tends to perform better for this type of output — consider running arena mode for this batch."

### Arena Concurrency

Arena runs are treated as a single run by `agentRunner.ts` — they consume one slot of `maxConcurrentRuns`, even though internally multiple model calls happen in parallel. This prevents arena mode from flooding the concurrency limit.

---

## Updated Agent Lifecycle

```
Trigger received (bot, scheduler, or bus poll)
 │
 ├── Arena command? → agentRunner (arena mode) → arena.ts → parallel model runs
 │                                                         → Telegram labeled results
 │                                                         → Wait for your pick
 │                                                         → Log to memory
 │
 └── Normal command? → agentRunner (normal mode)
          │
          ├── Different agent? → fire immediately (parallel)
          └── Same agent?      → check count vs maxConcurrentRuns
                                 ├── Under limit → fire immediately
                                 └── At limit    → queue

Run starts (normal mode)
 │
 ├── 1. Load persona → build system prompt
 ├── 2. read_feedback
 ├── 3. read_memory  (includes Model Performance Log if arena has been used)
 ├── 4. readBus()
 ├── 5. generateText() via AI SDK + OpenRouter
 │       (model: config.model, fallbacks: config.fallbackModels, maxSteps: 20)
 │       ├── callAgent() if real-time collaboration needed
 │       ├── postToBus() if async collaboration needed
 │       └── request_skill() if missing capability discovered
 ├── 6. send_to_telegram
 └── 7. update_memory (lock-protected)
 │
Run ends
```

---

## Base Agent Class

| Method / Tool | Mode | Description |
|---------------|------|-------------|
| `run()` | Abstract | Agent's main entry point |
| `runArena()` | Arena | Triggered by arena command — delegates to arena.ts |
| `callAgent(id, request)` | Real-time | Invoke another agent, await result |
| `postToBus(to, request)` | Async | Post message to another agent's queue |
| `readBus()` | Async | Read own pending bus messages |
| `request_skill(request)` | Skill | Ask Skill Architect to build a new tool |
| `read_memory` | Tool | Load own memory.md |
| `read_feedback` | Tool | Load own feedback.md |
| `update_memory` | Tool | Rewrite memory.md (lock-protected) |
| `send_to_telegram` | Tool | Push message to Salah |

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `OPENROUTER_API_KEY` | Single key for all model providers via OpenRouter |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token from BotFather |
| `TELEGRAM_CHAT_ID` | Your personal Telegram chat ID (whitelist) |
| `TWITTER_BEARER_TOKEN` | X API bearer token (xContent agent) |
| `SEARCH_API_KEY` | Brave/Tavily key (web search tool) |

---

## Deployment

Long-lived Node.js process. Persistent writable filesystem required.

| Platform | Notes |
|----------|-------|
| Railway | Recommended — persistent filesystem, cheap, auto-deploy |
| Render | Free tier available, auto-deploy from GitHub |
| VPS (Hetzner/DO) | Most control, cheapest long-term |
