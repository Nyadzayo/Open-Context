# Context Engineering -- Quick Start

> One prompt to set up any new project. For the full step-by-step, see [README.md](README.md).

## The prompt (paste into any new project session)

```
Set up context engineering for this project. Do ALL of these:

1. Create .claudeignore -- exclude: .git, node_modules, venv, dist, build, media, backups, *.sqlite3, *.log, .env, *.pdf, *.zip, lock files, IDE files. Add project-specific large dirs.

2. Rewrite root CLAUDE.md to <230 lines containing ONLY: tool output rules (summarize don't dump, 80-line max per read, head_limit:10 on grep, subagents for >3 tool calls), project rules, env vars, quick commands, module index table with links to per-module CLAUDE.md files, code style, workflow, compaction instructions (preserve file list + test results + task goal + scratchpad), scratchpad pattern (/tmp/scratchpad-<task>.md for multi-step work).

3. Create {module}/CLAUDE.md for every module with: Purpose, Depends on (with links to dependency CLAUDE.md files), Key models/types, Key endpoints/views, Integration points, Test command. Max 80 lines each.

4. Create docs/ai/CONTEXT_RULES.md with: tool output budgets (small=5 bullets, medium=8+1 hunk, large=10 max), 6 high-risk actions table, daily workflow (8 steps).

5. Create docs/ai/SECURITY_POLICIES.md with: data protection, destructive ops list, incident response, integration security.

6. Report: root line count, number of module files, dependency map.
```

## Expected results

| Metric | Before | After |
|---|---|---|
| Always-loaded context | Full monolith | <230 lines |
| Per-session (1 module) | Full monolith | ~280 lines |
| Tool output per call | 50-500 lines raw | 5-10 bullet summary |
| Total per session | ~60,000-80,000 tokens | ~15,000-25,000 tokens |

## 11 techniques implemented

1. Slim root instruction file (<230 lines)
2. Per-module progressive disclosure
3. Dependency-aware loading
4. .claudeignore
5. Tool output discipline
6. Tool input discipline
7. Subagent isolation
8. Compaction instructions
9. Scratchpad persistence
10. Plan mode awareness
11. Fresh context pattern
