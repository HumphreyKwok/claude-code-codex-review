---
description: Co-draft specs and plans with GPT 5.5 (Codex). Read-only consultation — Codex reviews and gives feedback on plans, never writes code.
argument-hint: '<plan file path or topic>'
allowed-tools: Read, Glob, Grep, Bash(node:*), Bash(git:*), Bash(find:*), Bash(cat:*)
---

# Codex Plan Co-Review

Consult GPT 5.5 as a read-only reviewer for specs and implementation plans.

Trigger: user explicitly asks you to draft or review specs/plans with Codex involvement.
NEVER invoke this autonomously — only when the user explicitly requests it.

Raw arguments:
`$ARGUMENTS`

## Execution

### Step 1: Gather context

Collect the material Codex needs to review. Depending on arguments:
- If a file path is given: read the file content
- If a topic is given: gather the relevant plan/spec from conversation context
- Always include: project name, tech stack, key constraints (read from CLAUDE.md if available)

Keep total context under 12,000 tokens to stay within Codex's sweet spot.

### Step 2: Build the prompt

Structure the prompt with clear XML blocks:

```
<context>
Project: {name}
Stack: {tech stack summary}
Constraints: {key constraints}
</context>

<plan>
{the full plan or spec text}
</plan>

<review-request>
You are a senior architect doing a read-only design review. You do NOT write code.

Evaluate this plan for:
1. Completeness — are there gaps or missing steps?
2. Feasibility — are there technical risks or unrealistic assumptions?
3. Ordering — are dependencies handled correctly?
4. Alternatives — are there simpler approaches that were missed?

For each finding, state:
- SEVERITY: critical | warning | suggestion
- FINDING: what you found
- RECOMMENDATION: what you'd change

End with: VERDICT: APPROVED | REVISE (with summary of blocking issues if REVISE)
</review-request>
```

If the user provided specific review questions in $ARGUMENTS, include them in the review-request block.

### Step 3: Invoke Codex

Find the codex companion script and run the task in read-only foreground mode:

```bash
CODEX_COMPANION="$(find ~/.claude/plugins/cache/openai-codex -name codex-companion.mjs -path '*/scripts/*' 2>/dev/null | head -1)"
node "${CODEX_COMPANION}" task --wait "<constructed prompt>"
```

Do NOT use `--write`. This is strictly read-only.

If the companion script cannot be found, tell the user to run `/codex:setup`.

### Step 4: Present results

1. Output Codex's response verbatim in a blockquote
2. Then add your own brief analysis: where you agree, where you disagree, and what you'll incorporate
3. If VERDICT is REVISE, propose how to address the blocking issues
