# TidyFoxes — Contributing Guide

**Version:** 4.0  
**Last Updated:** February 2026

---

## Code Style

- TypeScript strict mode — no `any` unless unavoidable
- Async/await over raw Promises
- Named exports over default exports (except agent `run()` functions)
- File names: camelCase for `.ts`, kebab-case for config and docs
- Comments explain *why*, not *what*

---

## LLM Calls

All LLM calls use the Vercel AI SDK (`generateText`) with OpenRouter as provider. Never use the Anthropic SDK or OpenAI SDK directly.

```typescript
// ✅ Correct
import { generateText } from "ai"
import { getModel } from "../../core/llm"

const result = await generateText({
  model: getModel(config.model),
  tools: { ... },
  maxSteps: 20,
  providerOptions: {
    openrouter: { models: [config.model, ...config.fallbackModels] }
  }
})

// ❌ Wrong
import Anthropic from "@anthropic-ai/sdk"
```

---

## Tool Definitions

All tools use the AI SDK `tool()` helper with Zod schemas. Definition and implementation are colocated in `tools.ts`. No separate `executeTool` switch statement.

```typescript
// ✅ Correct
import { tool } from "ai"
import { z } from "zod"

export const webSearch = tool({
  description: "Search the web",
  parameters: z.object({ query: z.string() }),
  execute: async ({ query }) => { ... }
})

// ❌ Wrong — separate schema and executeTool switch
```

---

## Adding a New Agent

Follow `docs/CREATING_AN_AGENT.md` step by step. Every agent must:
- Have all 6 files including `config.json` with all model fields
- Use `generateText()` with `maxSteps` — no manual while loop
- Use Zod-based tools — no executeTool switch
- Have `experimentModels` array (at minimum 2 models to enable arena, empty array to disable)
- Be registered in scheduler and router
- Be testable with a direct `npx tsx` run

---

## Model Configuration

When adding or updating a Fox's model config:
- Always test fallback by temporarily disabling the primary model
- Always include the primary model in `experimentModels` if arena is enabled
- System Foxes must have `experimentModels: []`
- Document model choices in the Fox's `persona.md` under model awareness section

---

## Modifying Core Utilities

Changes to `src/core/` affect all agents. Be careful:

- `core/llm.ts` — affects every agent run
- `core/arena.ts` — affects all arena mode runs
- `core/memory.ts` — affects all memory reads and writes (lock logic especially)
- `core/agentRunner.ts` — affects all dispatch and concurrency

Always test at least one agent end-to-end after touching core files. Always test arena mode after touching `arena.ts`.

---

## Environment Variables

Never commit `.env`. When adding a new env var:
1. Add to `.env.example` with placeholder
2. Document in `docs/ARCHITECTURE.md` under Environment Variables
3. Load in the tool implementation, not in the agent itself

---

## Commit Messages

Conventional commits:

```
feat: add Slack summarizer agent with arena support
fix: memory lock not released on tool error
chore: update AI SDK to latest
docs: update arena design in AGENT_DESIGN_SYSTEM
```

---

## Testing

No automated test suite in v1. Test agents manually:

```bash
npx tsx src/agents/xContent/index.ts    # normal run
# Telegram: "nova compare"              # arena run
```

Check after normal run:
- Telegram message arrives
- `memory.md` updated
- No uncaught errors

Check after arena run:
- All models returned results
- Telegram message is labeled correctly
- Reply with number → winner logged to `memory.md` Model Performance Log

---

## Deployment

Push to `main` triggers deploy on Railway (when configured). Always test locally first — especially arena mode and fallback behavior before deploying.
