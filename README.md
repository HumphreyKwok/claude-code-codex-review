# claude-code-codex-review

Claude Code commands that let Claude Opus programmatically consult GPT 5.5 (Codex) for read-only design reviews and code reviews — without copy-pasting between terminals.

## The Problem

The [codex-plugin-cc](https://github.com/openai/codex-plugin-cc) provides `/codex:review` and `/codex:rescue`, but these are either user-triggered or position Codex as a replacement for Claude when it's stuck. There's no built-in way for Claude to programmatically ask GPT 5.5 for a second opinion mid-workflow.

This project adds two commands that Claude can invoke via the Skill tool, enabling a true multi-model workflow where Opus implements and GPT 5.5 reviews.

## Commands

### `/codex-plan-review`

Sends a spec or implementation plan to GPT 5.5 for a structured design review.

**When it runs:** After Claude drafts a spec or plan, the user asks Claude to get Codex's input.

**What Codex reviews:**
- Completeness — gaps or missing steps
- Feasibility — technical risks or unrealistic assumptions
- Ordering — dependency handling
- Alternatives — simpler approaches that were missed

**Output format:** Codex returns findings with severity levels (critical / warning / suggestion) and a verdict (APPROVED or REVISE).

### `/codex-milestone-review`

Sends implementation code to GPT 5.5 for a structured code review at a milestone.

**When it runs:** After Claude completes an implementation milestone, the user asks Claude to invite Codex to review.

**What Codex reviews:**
- Correctness — logic errors, edge cases
- Security — OWASP top 10, secret exposure
- Performance — N+1 queries, blocking calls
- Design — adherence to the plan
- Maintainability — naming, complexity, coupling

**Output format:** Codex returns findings with severity levels (critical / high / medium / low) and a verdict (SHIP / FIX-FIRST / REVISIT).

## The One-Shot Rule

Codex gets exactly **one opportunity** per phase. No iteration, no over-engineering.

| Phase | Codex gets | Then |
|-------|-----------|------|
| Spec drafted | One review | Silent |
| Implementation plan drafted | One review | Silent |
| Implementation in progress | Nothing | Silent |
| Milestone (user explicitly asks) | One review | Silent |

The only exception: the user explicitly asks for another round of Codex input.

## Installation

### Prerequisites

- [codex-plugin-cc](https://github.com/openai/codex-plugin-cc) installed and authenticated (`/codex:setup`)
- Claude Code CLI

### Install commands

Copy the command files to your Claude Code commands directory:

```bash
cp codex-plan-review.md ~/.claude/commands/
cp codex-milestone-review.md ~/.claude/commands/
```

### Install workflow rule (optional)

Copy the workflow rule to enforce the one-shot pattern:

```bash
cp codex-workflow.md ~/.claude/rules/common/
```

This rule is loaded into Claude's context automatically and defines when Codex is allowed to participate. It integrates with the [superpowers](https://github.com/obra/superpowers-marketplace) plugin cycle without modifying superpowers itself.

## How It Works

```
User: "Get Codex's take on this plan"
  |
Claude: invokes /codex-plan-review via Skill tool
  |
Skill content loaded -> Claude follows the protocol:
  1. Gathers plan content and project context
  2. Builds a structured XML prompt
  3. Calls: node codex-companion.mjs task --wait "<prompt>"
  4. GPT 5.5 returns structured findings
  |
Claude: presents Codex output verbatim, then adds own analysis
  |
Claude: incorporates or rejects feedback, moves on
```

The commands use the codex-plugin-cc's companion script internally. They dynamically locate it via:

```bash
find ~/.claude/plugins/cache/openai-codex -name codex-companion.mjs -path '*/scripts/*'
```

This survives plugin version updates.

## Workflow Integration

The `codex-workflow.md` rule integrates with the superpowers plugin cycle as a higher-priority overlay:

- During `superpowers:writing-plans` — Codex reviews once after the spec, once after the plan
- During `superpowers:executing-plans` — Codex is silent
- During `superpowers:requesting-code-review` — Codex reviews only if the user asks

No superpowers files are modified. The rule file sits in `~/.claude/rules/common/` and is loaded into context alongside superpowers skills.

## Design Decisions

**Why commands in `~/.claude/commands/` instead of modifying plugins?** Plugin files in the cache directory get overwritten on updates. Custom commands in `~/.claude/commands/` persist across updates and are automatically registered in the skills list.

**Why one-shot instead of iterative review?** GPT 5.5's feedback is valuable for catching blind spots, but iterating on review feedback risks over-engineering an already optimal plan. Claude (Opus 4.6) is the primary agent and makes all final decisions.

**Why read-only?** The `--write` flag is never passed to Codex. These commands are strictly for consultation. Claude implements; Codex advises.

**Why XML-structured prompts?** The commands build prompts with `<context>`, `<plan>`/`<diff>`, and `<review-request>` XML blocks. This structure helps GPT 5.5 parse the input cleanly and return focused findings rather than free-form commentary.

## License

MIT
