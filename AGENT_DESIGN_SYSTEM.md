# TidyFoxes — Agent Design System

**Version:** 4.0  
**Last Updated:** February 2026  
**Changes from v3:** Updated tool design to Zod-based AI SDK pattern. Added Model Arena design section. Added Model Performance Log to memory structure. Updated config schema with full model stack fields.

---

## 1. The Fox Model

| Layer | File | Purpose |
|-------|------|---------|
| Soul | `persona.md` | Who the Fox is |
| Memory | `memory.md` | What the Fox knows — includes Model Performance Log |
| Feedback | `feedback.md` | What the user is telling the Fox |
| Skills | `tools.ts` | Zod-based tool definitions + implementations, colocated |
| Behavior | `config.json` | Model stack, schedule, concurrency, arena pool, thresholds |
| Brain | `index.ts` | `generateText()` call via AI SDK — no manual agentic loop |

---

## 2. Fox Types

### User Foxes

Domain-specific agents. Available in both normal and arena mode. All run through `agentRunner.ts`.

### System Foxes

Infrastructure agents prefixed with `_`. Never use arena mode (`experimentModels: []`). Always run on primary model with fallbacks only.

| System Fox | maxConcurrentRuns | Arena |
|-----------|-------------------|-------|
| `_spawnManager` | 1 | Never |
| `_skillArchitect` | 1 | Never |

---

## 3. Persona Design

### Naming Conventions

Short, memorable, character-like. 1-2 syllables.

| Agent | Name | Why |
|-------|------|-----|
| X Content | Nova | Creative, forward-looking |
| Standup | Scout | Disciplined, reports back |
| Research | Atlas | Knowledge, world-spanning |
| Slack Summarizer | Brief | Fast, concise |

### Persona Components

Every `persona.md` must include:

**Identity block** — Name, role, one-sentence mission.

**Personality block** — 4-6 bullet traits, not instructions.

**Tone guidelines** — Concrete and specific.

**Focus areas** — The domains this Fox works in.

**Communication style** — Format and structure of Telegram output.

**Collaboration style** — Which agents this Fox works with and in what mode.

**Concurrency behavior** — How this Fox behaves when multiple instances run simultaneously.

**Model awareness** — How this Fox references its Model Performance Log in output. Example: "Nova notes when arena data suggests a different model would excel at a specific task type, and mentions this in her output without switching automatically."

---

## 4. Memory Design

### Structure

```markdown
# [Fox Name] — Memory

> This file is owned and updated by [Fox Name] after every run.
> Model Performance Log is written by arena.ts, not by the Fox directly.
> Writes are lock-protected. Do not edit manually during active runs.

---

## About Salah
[Relevant context]

## [Domain Section 1]
[Fox-specific knowledge]

## Agent Relationships
[Agents this Fox collaborates with, reliability notes]

## Concurrent Run Awareness
[For high-concurrency agents — In Progress markers]

## What's Working
[Observed patterns in good results]

## Model Performance Log

### [Task Type 1]
| Date | Models | Winner | Notes |
|------|--------|--------|-------|

### [Task Type 2]
...

### Patterns Observed
[Fox's synthesis of what the arena data shows — updated after each arena run]

## Last Run
[Date + summary]
```

### Model Performance Log Rules

- Written exclusively by `arena.ts` — the Fox never writes to this section directly
- The Fox reads it at run start as part of its full memory context
- The Fox can reference patterns from it in Telegram output ("Gemini has been winning for hooks")
- The Fox can propose a primary model change based on strong patterns — as a Telegram suggestion only, never auto-applied
- Subject to the same compression threshold as the rest of memory

### Memory Update Rules

Unchanged from v3. Lock-protected writes, merge-aware updates, "Last Run" mandatory.

---

## 5. Feedback Design

Unchanged from v3. Plain language, absorbed and cleared each run.

---

## 6. Tool Design

### Tool Format — Zod-Based (AI SDK Pattern)

TidyFoxes uses the Vercel AI SDK. Tools are defined using the `tool()` helper with Zod schemas. The definition and implementation are colocated — no separate `executeTool` switch statement.

```typescript
// tools.ts
import { tool } from "ai"
import { z } from "zod"

export const webSearch = tool({
  description: "Search the web for current information on a topic",
  parameters: z.object({
    query: z.string().describe("The search query — specific and concise")
  }),
  execute: async ({ query }) => {
    // implementation here
    return result
  }
})

export const readMemory = tool({
  description: "Read this agent's memory file",
  parameters: z.object({}),
  execute: async () => {
    return await fs.readFile(path.join(__dirname, "memory.md"), "utf-8")
  }
})
```

Then in `index.ts`:

```typescript
import { generateText } from "ai"
import { getModel } from "../../core/llm"
import { webSearch, readMemory, updateMemory, sendToTelegram } from "./tools"
import config from "./config.json"

const result = await generateText({
  model: getModel(config.model),
  system: systemPrompt,
  tools: { webSearch, readMemory, updateMemory, sendToTelegram },
  maxSteps: 20,
  providerOptions: {
    openrouter: {
      models: [config.model, ...config.fallbackModels]
    }
  }
})
```

### Required Tools (Every Fox)

| Tool | Purpose |
|------|---------|
| `readMemory` | Load `memory.md` at run start |
| `readFeedback` | Load `feedback.md` at run start |
| `updateMemory` | Rewrite `memory.md` — calls `memory.ts` lock utilities |
| `sendToTelegram` | Deliver output to user (User Foxes only) |

### Inherited Capabilities from Base Class

These are not tools in the Zod sense — they are methods on `base.agent.ts` called directly:

| Method | Mode | Description |
|--------|------|-------------|
| `callAgent(id, request)` | Real-time | Invoke another Fox, await result |
| `postToBus(to, request)` | Async | Post to another Fox's queue |
| `readBus()` | Async | Read own pending bus messages |
| `requestSkill(request)` | Skill | Ask Skill Architect for new capability |
| `runArena()` | Arena | Triggered externally by agentRunner — delegates to arena.ts |

### Domain Tools

Each Fox has at least one domain-specific tool. Examples:

| Fox | Domain Tools |
|-----|-------------|
| Nova (xContent) | `webSearch`, `readPastTweets` |
| Scout (standup) | `readLincxContext`, `readGitHubPRs` |
| Atlas (research) | `browserSearch`, `fetchUrl` |
| Brief (Slack) | `readSlackThread`, `listChannels` |

### Tool Design Principles

- One tool does one thing, returns a string or typed object
- Schema and implementation colocated in `tools.ts`
- Implementations handle their own errors, return error strings rather than throwing
- Secrets loaded from env vars inside implementations, never in parameters
- New tools added by Skill Architect appended to `tools.ts` following the same Zod pattern

---

## 7. Config Design

Full `config.json` schema:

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

### Model Stack Fields

| Field | Required | Description |
|-------|----------|-------------|
| `model` | Yes | Primary model — used on every normal run |
| `fallbackModels` | Yes | Tried in order if primary fails (OpenRouter native) |
| `experimentModels` | Yes | Pool for arena mode — empty array for system Foxes |

### `maxConcurrentRuns` Guidelines

| Value | When to use |
|-------|------------|
| `1` | System Foxes, agents where sequential memory is critical |
| `2` | Heavy LLM agents (research, analysis) — cost control |
| `3` | Default for most User Foxes |
| `5` | High-volume parallel agents (e.g. Slack Summarizer) |

### Arena Mode Config Notes

- `experimentModels` max 5 entries — more creates cost risk and noisy results
- System Foxes must have `experimentModels: []`
- If `experimentModels` has fewer than 2 entries, arena mode is disabled for that Fox
- Recommended: include the primary model in `experimentModels` so you always see what the default would have produced

---

## 8. Model Arena Design

### When Arena Makes Sense

Arena mode is most useful when:
- Output quality matters significantly (content creation, research summaries, code generation)
- You suspect different models might approach the task differently
- You want to build a performance dataset for a specific task type over time

Arena mode is not appropriate for:
- System Foxes (infrastructure work, not creative output)
- Simple structured output tasks where all models will produce identical results
- Time-sensitive tasks where the comparison delay isn't worth it

### Arena Trigger Patterns

Any of these work:
```
nova compare
nova arena
nova: compare tweet ideas
@nova compare
```

### What Each Model Receives

In arena mode, every model receives the exact same inputs:
- Same system prompt (built from `persona.md`)
- Same task description (from your Telegram message or the agent's scheduled task)
- Same tool access (tools run if models call them — tool results are also identical)

This ensures comparisons are fair — the only variable is the model itself.

### Interpreting Arena Results

When reviewing results, look for:
- Tone and voice differences — which feels most like your authentic voice?
- Hook quality — which opening line would you stop scrolling for?
- Specificity — which output is the least generic?
- Format variation — models often make different structural choices

### What Happens Over Time

After 5+ arena runs on similar tasks, the Model Performance Log becomes meaningful. The Fox reads it and can surface observations like: "Based on 8 arena runs, Gemini wins 62% of the time for single tweet hooks. Sonnet wins 75% of the time for thread starters." This guides both arena interpretation and potential primary model changes (proposed, not auto-applied).

---

## 9. Inter-Agent Communication Design

Unchanged from v3. Real-time `callAgent()` with depth limit of 3. Async bus with 48h TTL.

---

## 10. Skill Acquisition Design

Unchanged from v3. Same `requestSkill()` flow. New skills added to `tools.ts` following the Zod pattern.

---

## 11. Telegram Output Design

### Normal Mode Format

```
🦊 *[Fox Name] — [Output Type]* · [Date]

─────────────────────

[Content]

─────────────────────
💡 [One-line insight or closing note]
```

### Arena Mode Format

```
🏟️ *[Fox Name] — Model Arena* · [Date]

─────────────────────

1️⃣ [model-name]
[Output from model 1]

2️⃣ [model-name]
[Output from model 2]

3️⃣ [model-name]
[Output from model 3]

─────────────────────
Reply with a number to log the winner.
```

### System Notification Format

```
⚙️ *[System Event Type]*

[Description]

Reply: '[command]' to confirm
```

---

## 12. The Fox Lifecycle

```
Trigger received
 │
 ├── Arena command?
 │   └── agentRunner (arena mode) → arena.ts
 │       ├── Read experimentModels from config
 │       ├── Run all models in parallel (one maxConcurrentRuns slot)
 │       ├── Format + send labeled Telegram message
 │       ├── Wait for reply (10 min timeout)
 │       └── logArenaResult() → memory.md Model Performance Log
 │
 └── Normal command?
     └── agentRunner (normal mode)
         ├── Different agent? → fire immediately
         └── Same agent? → check vs maxConcurrentRuns

Run starts (normal)
 │
 ├── 1. Load persona → system prompt
 ├── 2. readFeedback
 ├── 3. readMemory (includes Model Performance Log)
 ├── 4. readBus()
 ├── 5. generateText() — AI SDK + OpenRouter
 │       model: config.model
 │       fallbacks: config.fallbackModels
 │       tools: { all tools }
 │       maxSteps: 20
 ├── 6. sendToTelegram
 └── 7. updateMemory (lock-protected)

Run ends
 └── agentRunner decrements count, fires next queued if any
```

---

## 13. Quality Bar

A Fox output is good when:
- It saves Salah time he would have spent doing the same task manually
- It reflects context awareness — past topics, preferences, arena learnings
- It is specific — a stranger could not have produced the same output
- When running in parallel with siblings, it does not duplicate their work
- It gets better over time — run 10 is noticeably more tailored than run 1
- It references arena data where relevant — not just what to say, but noting which model might say it better

An arena run is good when:
- All models produce meaningfully different outputs (not identical)
- The results are scannable and comparable in the Telegram message
- The winner is logged and the pattern section updated after selection
