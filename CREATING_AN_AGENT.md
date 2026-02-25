# TidyFoxes — How to Create a New Agent (Fox)

**Version:** 4.0  
**Last Updated:** February 2026

This guide walks through creating a new Fox from scratch. Every Fox follows the same structure — copy, fill in, and register.

---

## Step 1 — Create the agent folder

```bash
mkdir src/agents/myAgent
```

Use camelCase. This becomes the agent's internal ID.

---

## Step 2 — Define the persona

Create `src/agents/myAgent/persona.md`:

```markdown
# [Agent Name] — Persona

## Identity
- **Name:** [Name]
- **Role:** [What this agent does for Salah]
- **Mission:** [One sentence — what it optimizes for]

## Personality
- [3-5 bullet traits, not instructions]

## Tone Guidelines
- [Concrete rules, not vague]

## Core Focus Areas
- [Domains this Fox works in]

## Communication Style
- [Format and structure of Telegram output]

## Collaboration Style
- [Which agents this Fox works with and in what mode]

## Concurrency Behavior
- [How this Fox handles parallel instances — does it use In Progress markers?]

## Model Awareness
- [How this Fox references its Model Performance Log in output]
```

---

## Step 3 — Initialize memory

Create `src/agents/myAgent/memory.md`:

```markdown
# [Agent Name] — Memory

> This file is owned and updated by [Agent Name] after every run.
> Model Performance Log is written by arena.ts, not by the Fox.
> Writes are lock-protected.

---

## About Salah
[Relevant context]

## [Domain sections]
(Agent will populate over time)

## Agent Relationships
(Agent will populate over time)

## What's Working
(Agent will populate over time)

## Model Performance Log

### Patterns Observed
(Will populate after arena runs)

## Last Run
- Not yet run
```

---

## Step 4 — Initialize feedback

Create `src/agents/myAgent/feedback.md`:

```markdown
# Feedback for [Agent Name]

> Leave notes here. The agent reads this at the start of every run.

```

---

## Step 5 — Define config

Create `src/agents/myAgent/config.json`:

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
  "cronSchedule": "0 9 * * 1-5",
  "maxTokens": 4096,
  "maxConcurrentRuns": 3,
  "memoryCompressionThreshold": 5000
}
```

Notes:
- Set `experimentModels: []` if this Fox should not support arena mode
- System Foxes must have `experimentModels: []`
- Use [crontab.guru](https://crontab.guru) to build cron expressions

---

## Step 6 — Define tools

Create `src/agents/myAgent/tools.ts` using the AI SDK Zod pattern:

```typescript
import { tool } from "ai"
import { z } from "zod"
import * as fs from "fs/promises"
import * as path from "path"

// Required — every Fox needs these four
export const readMemory = tool({
  description: "Read this agent's memory file",
  parameters: z.object({}),
  execute: async () => {
    return fs.readFile(path.join(__dirname, "memory.md"), "utf-8")
  }
})

export const readFeedback = tool({
  description: "Read feedback left by Salah for this agent",
  parameters: z.object({}),
  execute: async () => {
    return fs.readFile(path.join(__dirname, "feedback.md"), "utf-8")
  }
})

export const updateMemory = tool({
  description: "Rewrite this agent's memory file with updated content",
  parameters: z.object({
    content: z.string().describe("Full updated memory.md content")
  }),
  execute: async ({ content }) => {
    // memory.ts handles the lock internally
    const { writeMemory } = await import("../../core/memory")
    await writeMemory(__dirname, content)
    return "Memory updated successfully."
  }
})

export const sendToTelegram = tool({
  description: "Send a message to Salah via Telegram",
  parameters: z.object({
    message: z.string().describe("Formatted message to send")
  }),
  execute: async ({ message }) => {
    const { push } = await import("../../core/telegram")
    await push(message)
    return "Message sent."
  }
})

// Add domain-specific tools below:
export const myDomainTool = tool({
  description: "...",
  parameters: z.object({ ... }),
  execute: async ({ ... }) => { ... }
})
```

---

## Step 7 — Build the agent

Create `src/agents/myAgent/index.ts`:

```typescript
import { generateText } from "ai"
import { getModel } from "../../core/llm"
import { readMemory, readFeedback, updateMemory, sendToTelegram, myDomainTool } from "./tools"
import * as fs from "fs/promises"
import * as path from "path"
import config from "./config.json"

async function buildSystemPrompt(): Promise<string> {
  const persona = await fs.readFile(path.join(__dirname, "persona.md"), "utf-8")
  return `
${persona}

---

## Your Workflow
1. readFeedback — absorb any notes from Salah
2. readMemory — recall what you know (including Model Performance Log)
3. Do your work
4. sendToTelegram — deliver your output
5. updateMemory — record what you learned

[Add agent-specific workflow steps here]
`.trim()
}

export async function run(): Promise<void> {
  console.log(`[myAgent] Starting run...`)
  const systemPrompt = await buildSystemPrompt()

  const result = await generateText({
    model: getModel(config.model),
    system: systemPrompt,
    tools: { readMemory, readFeedback, updateMemory, sendToTelegram, myDomainTool },
    maxSteps: 20,
    messages: [{ role: "user", content: "Run your full workflow now." }],
    providerOptions: {
      openrouter: {
        models: [config.model, ...config.fallbackModels]
      }
    }
  })

  console.log(`[myAgent] Run complete. Steps: ${result.steps.length}`)
}

// Allow direct run: npx tsx src/agents/myAgent/index.ts
if (require.main === module) {
  run().catch(console.error)
}
```

---

## Step 8 — Register in the scheduler

In `src/scheduler/jobs.ts`:

```typescript
import { run as myAgentRun } from "../agents/myAgent"
import config from "../agents/myAgent/config.json"
import cron from "node-cron"

cron.schedule(config.cronSchedule, async () => {
  console.log("[Scheduler] Running myAgent...")
  await agentRunner.dispatch("myAgent", myAgentRun).catch(console.error)
})
```

---

## Step 9 — Register in the router

In `src/bot/router.ts`, add to the intent map and update the intent classification prompt to describe what triggers this agent.

---

## Step 10 — Register in agentRegistry

In `src/core/agentRegistry.ts`:

```typescript
import { run as myAgentRun } from "../agents/myAgent"
registerAgent("myAgent", myAgentRun)
```

---

## Step 11 — Test

Normal run:
```bash
npx tsx src/agents/myAgent/index.ts
```

Arena run (if `experimentModels` has 2+ entries):
```
Telegram: "myAgent compare"
```

Checklist:
- [ ] Telegram message arrives (normal run)
- [ ] `memory.md` updated after run
- [ ] All models return results (arena run)
- [ ] Winner reply logged to Model Performance Log
- [ ] Fallback works — disable primary model, confirm fallback fires
- [ ] No uncaught errors in console

---

## Full Checklist

- [ ] `persona.md` — identity, personality, model awareness section
- [ ] `memory.md` — initialized with Model Performance Log section
- [ ] `feedback.md` — initialized and empty
- [ ] `config.json` — all model fields, schedule, concurrency
- [ ] `tools.ts` — Zod-based tools, required four + domain tools
- [ ] `index.ts` — `generateText()` with `maxSteps`, no manual loop
- [ ] Registered in `scheduler/jobs.ts`
- [ ] Registered in `bot/router.ts`
- [ ] Registered in `core/agentRegistry.ts`
- [ ] Tested — normal run + arena run (if applicable) + fallback
