# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repo (`product-skills`) is a collection of product skills for Claude Code and AI agents — packaged, reusable instruction sets (not application code) that give Claude structured workflows for specific tasks. There is no build, lint, or test tooling; skills are plain Markdown.

## Architecture

Each skill lives in its own top-level directory and follows the [Claude Code skill format](https://docs.claude.com/claude-code):

- **`SKILL.md`** — the entry point. Starts with YAML frontmatter (`name`, `description`) that Claude uses to decide when to invoke the skill, followed by the actual instructions (principles, workflows/modes, output formats).
- Supporting reference files — additional Markdown files with detail too large to inline in `SKILL.md` (e.g. curated data sources, search query libraries). `SKILL.md` links out to these by relative path when a workflow step needs them.

### `market-research/`

The one skill currently in the repo. Conducts structured market research/competitive analysis (market sizing, competitive landscape, customer segments, pricing, opportunity assessment) with a bias toward bootstrapped founders and Indian-market context.

- `SKILL.md` — the five research modes, their workflows, and output templates.
- `data-sources.md` — tiered, curated list of reliable data sources by category/geography.
- `research-prompts.md` — library of search query patterns per research mode.

**Note:** `SKILL.md` references these two files as `references/research-prompts.md` and `references/data-sources.md`, but they actually live flat in `market-research/` (no `references/` subdirectory exists). Be aware of this mismatch if adding new skills or fixing links.

## Adding a New Skill

Follow the existing pattern: create a new top-level directory, add a `SKILL.md` with frontmatter (`name`, `description` describing when Claude should use it) plus the workflow content, and put any supporting reference material in files alongside it (matching whatever path `SKILL.md` actually links to).

## Behavioral Guidelines

Guidelines to reduce common LLM coding mistakes. These bias toward caution over speed — for trivial tasks, use judgment.

### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.
