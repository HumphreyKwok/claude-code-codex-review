# Codex (GPT 5.5) Workflow

## Roles

- **Claude Opus 4.6**: Primary agent. SOTA model. Makes all decisions. Implements code.
- **GPT 5.5 (Codex)**: Read-only sidekick. Gets ONE chance to give feedback per phase. Never writes code.

## The One-Shot Rule

Codex gets exactly **one opportunity** to provide feedback at each phase boundary.
No iteration. No back-and-forth. No over-engineering an already optimal plan.

| Phase | Codex gets | Then |
|-------|-----------|------|
| Spec drafted | One review via `/codex-plan-review` | Codex is silent |
| Implementation plan drafted | One review via `/codex-plan-review` | Codex is silent |
| Implementation in progress | Nothing — Codex is silent | — |
| Milestone (user explicitly asks) | One review via `/codex-milestone-review` | Codex is silent |

## Integration with Superpowers Cycle

When using `superpowers:writing-plans` or `superpowers:brainstorming`:

1. Claude drafts the spec → invoke `/codex-plan-review` once → incorporate or reject feedback → move on
2. Claude drafts the implementation plan → invoke `/codex-plan-review` once → incorporate or reject feedback → move on
3. During `superpowers:executing-plans` → Codex is **completely silent**
4. Only if user explicitly says "ask Codex" or "invite Codex" → invoke the relevant command once

## Rules

1. Codex is ALWAYS read-only. Never pass `--write` flag.
2. Codex gets ONE shot per phase. Never re-invoke for the same deliverable.
3. Claude makes ALL final decisions. Codex feedback is input, not direction.
4. If Codex suggests over-engineering, reject it. Simplicity wins.
5. During implementation: Codex does not exist. Do not invoke it.
6. Only exception: user explicitly asks for Codex's opinion.
7. Present Codex output verbatim first, then Claude's brief assessment of what to incorporate.
8. This workflow applies until GPT 5.5 is no longer generally available.

> **Language note**: This rule applies across all language stacks.
