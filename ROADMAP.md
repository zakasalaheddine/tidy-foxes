# TidyFoxes — Roadmap

**Version:** 4.0  
**Last Updated:** February 2026  
**Changes from v3:** Replaced Anthropic SDK tasks with AI SDK + OpenRouter setup. Added `core/arena.ts` build to Phase 1. Added arena command handler to bot. Added arena validation tasks to Phase 3. Added Model Performance Log intelligence to Phase 6.

---

## Phase 1 — Core Infrastructure

**Project scaffold**
- [ ] TypeScript project, Telegraf, node-cron
- [ ] AI SDK: `npm install ai @openrouter/ai-sdk-provider zod`
- [ ] `tsconfig.json`, `package.json`, `.env.example`
- [ ] Folder structure: `bot/`, `agents/`, `bus/`, `scheduler/`, `core/`

**Core utilities**

`core/llm.ts` — AI SDK + OpenRouter
- [ ] Instantiate OpenRouter provider with `OPENROUTER_API_KEY`
- [ ] Export `getModel(modelId: string)` → model instance for `generateText()`
- [ ] Validate connection on startup with a cheap test call

`core/arena.ts` — Model Arena runner
- [ ] `runArena(agentId, task)` — reads `experimentModels` from agent config
- [ ] Runs all models in parallel via `Promise.all(generateText(...))`
- [ ] `formatArenaMessage(results)` → labeled Telegram message
- [ ] `logArenaResult(agentId, task, models, winner)` → appends to memory Model Performance Log
- [ ] 10-minute timeout for winner selection — logs "no selection" if expired
- [ ] Handles partial failure (one model fails) — sends remaining results with failure noted

`core/telegram.ts` — Shared push helper (unchanged)

`core/memory.ts` — Read/write/compress + lock utilities
- [ ] `acquire_lock()` — retries every 100ms up to 30x
- [ ] `release_lock()` — deletes lock file
- [ ] `stale_lock_cleanup()` — auto-deletes locks older than 60s
- [ ] `appendArenaLog(agentId, entry)` — specific write for arena.ts (lock-protected)

`core/agentRegistry.ts` — Live agent map (unchanged)

`core/agentRunner.ts` — Execution manager
- [ ] Normal mode dispatch (parallel, concurrency-limited)
- [ ] Arena mode dispatch — one `maxConcurrentRuns` slot, delegates to `arena.ts`
- [ ] All other behavior unchanged from v3

**Base agent class (`agents/base.agent.ts`)**
- [ ] `run()` abstract method
- [ ] `runArena()` — called by agentRunner in arena mode
- [ ] `callAgent()`, `postToBus()`, `readBus()`, `requestSkill()` — unchanged
- [ ] All tools as Zod-based `tool()` definitions:
  - [ ] `readMemory`, `readFeedback`, `updateMemory` (lock-protected), `sendToTelegram`

**Message Bus** (unchanged from v3)

**Telegram bot**
- [ ] Telegraf setup, whitelist by chat ID
- [ ] Command handlers: `keep`, `remove`, `approve`, `reject` (unchanged)
- [ ] Arena command detection: `[agent] compare`, `[agent] arena`, `@[agent] compare`
- [ ] Number reply handler: `1`, `2`, `3` → routes to `arena.ts` `logArenaResult()`

**Router**
- [ ] Intent classification via cheap model (e.g. `google/gemini-flash-1.5` via OpenRouter)
- [ ] Arena command detection before normal intent classification
- [ ] Dispatch via `agentRunner.ts` in appropriate mode
- [ ] Fallback to Spawn Manager when no match

**Scheduler** (unchanged from v3)

---

## Phase 2 — System Foxes

**Spawn Manager (`_spawnManager`)** — `maxConcurrentRuns: 1`, `experimentModels: []`
- [ ] All 6 files including full model config
- [ ] Scaffolds new Fox folders with complete `config.json` including all model fields
- [ ] Validates that spawned Fox has `experimentModels` array (even if empty)
- [ ] All other behavior unchanged from v3

**Skill Architect (`_skillArchitect`)** — `maxConcurrentRuns: 1`, `experimentModels: []`
- [ ] All 6 files including full model config
- [ ] New tools written in Zod-based AI SDK pattern
- [ ] All other behavior unchanged from v3

---

## Phase 3 — First User Fox + Arena Validation

**xContent agent (Nova)**
- [ ] All 6 files
- [ ] `config.json`:
  ```json
  {
    "model": "anthropic/claude-sonnet-4-6",
    "fallbackModels": ["anthropic/claude-haiku-4-5", "openai/gpt-4o-mini"],
    "experimentModels": ["anthropic/claude-sonnet-4-6", "google/gemini-pro-1.5", "openai/gpt-4o"],
    "cronSchedule": "0 8 * * *",
    "maxTokens": 4096,
    "maxConcurrentRuns": 3,
    "memoryCompressionThreshold": 5000
  }
  ```
- [ ] `tools.ts` uses Zod-based `tool()` pattern — no executeTool switch
- [ ] `index.ts` uses `generateText()` with `maxSteps: 20` — no manual while loop
- [ ] Model Performance Log section initialized in `memory.md`
- [ ] Deployed to Railway or VPS

**Normal mode validation**
- [ ] Nova runs at 8AM, sends ideas to Telegram, updates memory
- [ ] Primary model fallback tested — disable primary, confirm fallback fires
- [ ] Concurrent runs tested — trigger Nova twice, confirm parallel execution, no memory loss

**Arena mode validation**
- [ ] Trigger: "nova compare" → confirm all 3 models run in parallel
- [ ] Confirm labeled Telegram message arrives with all 3 outputs
- [ ] Reply "2" → confirm winner logged to memory correctly
- [ ] Trigger arena again — confirm Model Performance Log accumulates correctly
- [ ] Test partial failure: disable one model → confirm remaining 2 results still sent
- [ ] Test timeout: don't reply → confirm "no selection" logged after 10 minutes

---

## Phase 4 — Fleet Expansion + Collaboration

**Standup agent (Scout)** — `maxConcurrentRuns: 1`
```json
{
  "model": "anthropic/claude-haiku-4-5",
  "fallbackModels": ["google/gemini-flash-1.5"],
  "experimentModels": ["anthropic/claude-haiku-4-5", "google/gemini-flash-1.5", "openai/gpt-4o-mini"]
}
```

**Research agent (Atlas)** — `maxConcurrentRuns: 2`
```json
{
  "model": "anthropic/claude-opus-4-6",
  "fallbackModels": ["anthropic/claude-sonnet-4-6", "openai/gpt-4o"],
  "experimentModels": ["anthropic/claude-opus-4-6", "openai/gpt-4o", "google/gemini-pro-1.5"]
}
```

**Slack Summarizer (Brief)** — `maxConcurrentRuns: 5`
```json
{
  "model": "anthropic/claude-sonnet-4-6",
  "fallbackModels": ["anthropic/claude-haiku-4-5", "openai/gpt-4o-mini"],
  "experimentModels": ["anthropic/claude-sonnet-4-6", "google/gemini-pro-1.5", "openai/gpt-4o"]
}
```

**Inter-agent collaboration** (unchanged from v3)
- [ ] Nova calls Atlas real-time for trending topic research
- [ ] Async bus validation
- [ ] Concurrency stress test (5 parallel Brief runs)

---

## Phase 5 — Resilience + Observability

- [ ] Error handling: all failures notify via Telegram
- [ ] Run logs: `logs/[agentId]/[date].log`
- [ ] Cost tracking: OpenRouter dashboard integration notes added to README
- [ ] Health check: daily Telegram summary of Fox run statuses
- [ ] Retry logic: failed tool calls retry once
- [ ] Bus health: daily stale message report
- [ ] Arena log: weekly summary of arena runs and winning patterns
- [ ] Concurrency monitoring: alert when agent hits `maxConcurrentRuns` frequently
- [ ] Lock contention monitoring: alert when writes wait >1s for lock

---

## Phase 6 — Model Intelligence Maturity

- [ ] Fox surfaces Model Performance Log insights proactively in daily output
- [ ] Fox proposes primary model change when pattern is statistically strong (5+ wins for same model)
- [ ] Spawn Manager scaffolds new Fox with opinionated default `experimentModels` based on agent type
- [ ] Arena history informs which models are pruned from experiment pools (consistently low performers removed)
- [ ] Shared arena insights: if multiple Foxes have run arena on similar tasks, cross-reference patterns

---

## Phase 7 — Skill Ecosystem Maturity

- [ ] Skill library grows to 10+ approved skills across agents
- [ ] Skill Architect suggests skills proactively
- [ ] Skill versioning: old versions archived in memory
- [ ] Shared skill pool: common skills available without re-requesting

---

## Backlog (No Timeline)

- Git-based self-improvement (PR workflow for persona/config changes)
- Voice input via Telegram voice messages
- Weekly retrospective Fox — reviews all Fox activity from the week
- Adaptive `maxConcurrentRuns` — agent proposes increasing its own limit based on demand
- Automatic `experimentModels` pruning based on consistent low performance
- Public version of TidyFoxes as an open-source template
