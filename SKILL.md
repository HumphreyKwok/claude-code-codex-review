---
name: codex-review
description: Let Claude Opus programmatically consult GPT 5.5 (Codex) for read-only design and code reviews. One-shot rule — Codex gets one chance per phase, no iteration.
---

# Codex Review Skill

Two commands that enable a multi-model workflow where Claude implements and GPT 5.5 reviews.

## Prerequisites

- [codex-plugin-cc](https://github.com/openai/codex-plugin-cc) installed and authenticated (`/codex:setup`)

## Commands

### /codex-plan-review

Invoke when the user asks you to get Codex's feedback on a spec or implementation plan.

1. Gather the plan/spec content (file or conversation context)
2. Build a structured prompt with `<context>`, `<plan>`, and `<review-request>` XML blocks
3. Call Codex read-only:

```bash
CODEX_COMPANION="$(find ~/.claude/plugins/cache/openai-codex -name codex-companion.mjs -path '*/scripts/*' 2>/dev/null | head -1)"
node "${CODEX_COMPANION}" task --wait "<prompt>"
```

4. Present Codex output verbatim, then add your own assessment

Review criteria for Codex: completeness, feasibility, ordering, alternatives.
Output format: findings with SEVERITY (critical/warning/suggestion) + VERDICT (APPROVED/REVISE).

### /codex-milestone-review

Invoke when the user asks you to get Codex's feedback on implementation at a milestone.

1. Gather the git diff or changed files
2. Build a structured prompt with `<context>`, `<diff>`, and `<review-request>` XML blocks
3. Call Codex read-only (same mechanism as above, never pass `--write`)
4. Present Codex output verbatim, then triage findings

Review criteria for Codex: correctness, security, performance, design adherence, maintainability.
Output format: findings with SEVERITY (critical/high/medium/low) + VERDICT (SHIP/FIX-FIRST/REVISIT).

## The One-Shot Rule

Codex gets exactly ONE opportunity per phase. No iteration. No over-engineering.

| Phase | Codex gets | Then |
|-------|-----------|------|
| Spec drafted | One review | Silent |
| Plan drafted | One review | Silent |
| Implementation | Nothing | Silent |
| Milestone (user asks) | One review | Silent |

Only exception: user explicitly asks for another round.

## Rules

1. Codex is ALWAYS read-only. Never pass `--write`.
2. Claude makes ALL final decisions. Codex feedback is input, not direction.
3. If Codex suggests over-engineering, reject it.
4. During implementation: Codex does not exist.
5. Present Codex output verbatim first, then Claude's brief assessment.
