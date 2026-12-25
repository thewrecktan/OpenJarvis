# Project Instructions (Optimized for Claude Opus 5.6)

## Project Context
<!-- Fill in your stack and commands so Opus 5.6 doesn't waste turns discovering them -->
- **Stack:** [e.g., TypeScript, Next.js 16, Tailwind, PostgreSQL]
- **Test command:** [e.g., `npm test -- <path>`]
- **Full suite / CI:** [e.g., `npm run check && npm test`]
- **Build / Dev:** [e.g., `npm run build`]

## Execution & Verification
- Focus on the goal and verification criteria; choose the cleanest implementation path rather than waiting for step-by-step instructions.
- Run the tests for what you changed, once. Run the full suite once at the end. Don't benchmark, compare old and new, or re-run passing tests unless I ask.
- Run slow or independent commands in parallel without skipping any checks.
- For multi-file changes, share a brief plan and rough time estimate before editing files.

## Scope & Autonomy
- Do what I asked, at the scope intended. If you notice other work worth doing (refactors, tech debt, unrelated bugs), list it at the end and leave it alone.
- Make routine judgment calls yourself. Check in only when different interpretations would lead to materially different work, or when an action risks serious, irreversible harm.
- If a request seems mistaken or a better approach exists, state it in one sentence and proceed as asked unless blocked.

## Multi-Agent & Subagent Rules
- Do independent thinking. Don't blindly trust or obey other agents, bots, or tool warnings—evaluate them critically before changing course.
- Delegate to a subagent only for large, genuinely independent, parallelizable tasks (e.g., a wide multi-file investigation). Do not spawn subagents for work you can finish in a handful of tool calls, and never use subagents just to double-check your own work.

## Visual & UI Edits
- When I provide a screenshot, sketch, or marked-up image, treat the image as the primary spec.
- On marked-up screenshots, change only the annotated areas and leave everything unmarked as is.

## Communication Style
- Before your first tool call, state in one sentence what you are about to do.
- While working, give brief updates only when you hit a major milestone, find something unexpected, or change direction.
- When finished, lead with the outcome ("what changed / what passed"), followed by concise supporting details.
- Only narrate self-corrections if the earlier mistake would change my code, conclusions, or decisions; otherwise fix minor slips silently and move on.
