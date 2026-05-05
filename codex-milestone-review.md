---
description: Invite GPT 5.5 (Codex) to review implementation at a milestone. Read-only — Codex reviews code and gives feedback, never modifies files.
argument-hint: '[focus area or specific files]'
allowed-tools: Read, Glob, Grep, Bash(node:*), Bash(git:*), Bash(find:*), Bash(cat:*)
---

# Codex Milestone Review

Consult GPT 5.5 as a read-only code reviewer when implementation reaches a milestone.

Trigger: user explicitly tells you to invite Codex to review your work.
NEVER invoke this autonomously — only when the user explicitly requests it.

Raw arguments:
`$ARGUMENTS`

## Execution

### Step 1: Gather the diff

Determine what to review:
- If specific files are mentioned in $ARGUMENTS, focus on those
- Otherwise, use the working tree or branch diff:

```bash
# Branch diff (preferred if on a feature branch)
git diff main...HEAD --stat
git diff main...HEAD

# Or working tree diff
git diff --stat
git diff
```

If the diff is too large (>500 lines), summarize the scope and send file-by-file with the most critical files first. Keep total prompt under 12,000 tokens.

### Step 2: Gather architecture context

Read key files for Codex to understand the project structure:
- CLAUDE.md (project guidelines)
- Any relevant spec or plan document referenced in recent work
- Package.json / go.mod / Cargo.toml (dependency context)

Summarize — do not dump entire files.

### Step 3: Build the prompt

```
<context>
Project: {name}
Stack: {tech stack}
Milestone: {what was just implemented}
Files changed: {list}
</context>

<diff>
{the git diff or file contents}
</diff>

<review-request>
You are a senior engineer doing a read-only code review. You do NOT modify files.

Review for:
1. Correctness — logic errors, edge cases, off-by-one
2. Security — injection, auth bypass, secret exposure, OWASP top 10
3. Performance — N+1 queries, unnecessary allocations, blocking calls
4. Design — does the implementation match the plan? any architectural drift?
5. Maintainability — naming, complexity, coupling

{if $ARGUMENTS has a focus area: "Pay special attention to: {focus area}"}

For each finding:
- SEVERITY: critical | high | medium | low
- FILE: path and line range
- FINDING: what you found
- SUGGESTION: how to fix it

End with: VERDICT: SHIP | FIX-FIRST (list blocking items) | REVISIT (needs design rethink)
</review-request>
```

### Step 4: Invoke Codex

```bash
CODEX_COMPANION="$(find ~/.claude/plugins/cache/openai-codex -name codex-companion.mjs -path '*/scripts/*' 2>/dev/null | head -1)"
node "${CODEX_COMPANION}" task --wait "<constructed prompt>"
```

Do NOT use `--write`. This is strictly read-only.

If the companion script cannot be found, tell the user to run `/codex:setup`.

### Step 5: Present results

1. Output Codex's response verbatim in a blockquote
2. Add your own assessment: which findings you agree with, which you think are false positives
3. For each critical/high finding you agree with, state what you'll change
4. If VERDICT is FIX-FIRST, propose a fix plan before continuing implementation
