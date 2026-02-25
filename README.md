# 🦊 TidyFoxes

> A personal multi-agent AI system accessible through a single Telegram interface. Each agent runs on a configurable model stack, can experiment with multiple models in parallel, and grows smarter over time through memory, feedback, and collaboration.

---

## What is TidyFoxes?

TidyFoxes is a private AI agent fleet that runs 24/7 in the background. You interact with all agents through one Telegram bot — either by messaging them on-demand or by receiving their autonomous outputs on a schedule.

Each agent ("Fox") has its own personality, persistent memory, tool set, and model configuration. The system grows its own fleet when needed, agents collaborate with each other, and agents can acquire new skills — all with your approval as the gate.

---

## Architecture at a Glance

```
Telegram (your only interface)
        │
        ▼
   Router — normal or arena command?
   ├── Normal → agentRunner → correct Fox
   ├── Arena  → agentRunner → arena.ts → all experimentModels in parallel
   └── No match → Spawn Manager creates a new Fox
        │
   ┌────┴──────────────────────────────────┐
   ▼                                       ▼
User Foxes                            System Foxes
Nova / Scout / Atlas / Brief / ...   _spawnManager / _skillArchitect
        │
        ▼
   AI SDK + OpenRouter
   primary model → fallback chain → (arena: all experimentModels)
        │
        ▼
   Message Bus (async) + callAgent() (real-time)
   Foxes collaborate with each other
        │
        ▼
   Scheduler (cron + bus polling)
   Autonomous Foxes push to you on schedule
```

---

## Core Capabilities

**One interface** — Telegram only. No dashboard, no app, no context switching.

**Autonomous by default** — Foxes push to you on schedule without being asked.

**Configurable model per agent** — Each Fox runs on its own primary model with a fallback chain. If the primary is unavailable, OpenRouter automatically tries the next one.

**Model Arena** — Trigger any Fox into arena mode with a Telegram command (`nova compare`). All models in the agent's experiment pool run the same task in parallel. You get labeled results and pick the winner. Results are logged to build a performance dataset over time.

**Self-improving** — Each Fox updates its own memory after every run, absorbs your feedback, and references arena performance data to inform its output quality awareness.

**Self-growing fleet** — When you send a message no Fox handles, the Spawn Manager creates a new Fox, runs it, and asks you whether to keep or remove it.

**Agent collaboration** — Foxes call each other in real-time or post async requests to a message bus.

**Self-acquired skills** — When a Fox needs a capability it doesn't have, the Skill Architect builds it and sends you the code for approval.

---

## Model Stack

All LLM calls use the **Vercel AI SDK** with **OpenRouter** as the provider. One API key gives access to every major model.

Each agent's `config.json` declares:

```json
{
  "model": "anthropic/claude-sonnet-4-6",
  "fallbackModels": ["anthropic/claude-haiku-4-5", "openai/gpt-4o-mini"],
  "experimentModels": ["anthropic/claude-sonnet-4-6", "google/gemini-pro-1.5", "openai/gpt-4o"]
}
```

---

## Current Fleet

| Fox | Name | Schedule | Model | Arena |
|-----|------|----------|-------|-------|
| xContent | Nova | Daily 8AM | claude-sonnet-4-6 | ✓ |
| Standup | Scout | Weekdays 9AM | claude-haiku-4-5 | ✓ |
| Research | Atlas | On-demand | claude-opus-4-6 | ✓ |
| Slack Summarizer | Brief | On-demand | claude-sonnet-4-6 | ✓ |

---

## Tech Stack

- **Runtime:** Node.js + TypeScript
- **Telegram:** Telegraf
- **LLM:** Vercel AI SDK (`ai`) + OpenRouter (`@openrouter/ai-sdk-provider`)
- **Scheduler:** node-cron
- **Memory:** Markdown files (per agent, self-updated, lock-protected)
- **Message Bus:** File-based JSON queue (per agent)
- **Agent Registry:** In-memory map, updated dynamically
- **Deployment:** Railway / VPS

---

## Project Structure

```
/src
  /bot          → Telegram bot + router (normal + arena command detection)
  /agents       → User Foxes + System Foxes (_spawnManager, _skillArchitect)
  /bus          → Async agent-to-agent message queue
  /scheduler    → Cron jobs + bus polling
  /core         → llm.ts, arena.ts, telegram.ts, memory.ts, agentRegistry.ts, agentRunner.ts
/docs           → All project documentation
```

---

## Getting Started

```bash
npm install
cp .env.example .env
# Fill in OPENROUTER_API_KEY, TELEGRAM_BOT_TOKEN, TELEGRAM_CHAT_ID
npm run dev
```

---

## Documentation

| Doc | Description |
|-----|-------------|
| `ARCHITECTURE.md` | Full system design — all systems including AI SDK, OpenRouter, Model Arena |
| `PRD.md` | Product requirements and functional specs |
| `AGENT_DESIGN_SYSTEM.md` | Design language — Zod tools, model config, arena design, memory structure |
| `CREATING_AN_AGENT.md` | Step-by-step guide to adding a new Fox |
| `ROADMAP.md` | Phase-by-phase build plan |
| `CONTRIBUTING.md` | Code style and conventions |

---

## Philosophy

- **One interface** — Telegram is enough
- **Best model for each job** — configurable per agent, with fallbacks and arena experimentation
- **Autonomous by default** — Foxes act without being asked
- **Self-improving** — memory, feedback, and arena data make every Fox smarter
- **Self-growing** — the fleet expands to meet new needs
- **Collaborative** — Foxes share work, not just data
- **User stays in control** — nothing spawns, nothing gets a new skill, no model changes, without your sign-off
