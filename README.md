# Context Engineering Setup Prompt

> Reusable, tech-agnostic template. Copy this prompt into any new project to set up full context engineering. Replace placeholders in `{BRACKETS}`.

---

## THE PROMPT (copy everything below this line)

---

I need you to set up context engineering for this project. This is a set of techniques that reduce context window consumption by 65-75% per session. Follow these steps exactly.

### Step 1: Audit the project

Before creating anything, answer these questions (use tools, don't ask me):
1. What is the root instruction file? (CLAUDE.md, .cursorrules, .windsurfrules, etc.)
2. How many lines is it?
3. What are the top-level directories/modules in this project?
4. Which directories contain generated/binary/large files that should be excluded from AI scanning?
5. Does a .claudeignore (or equivalent ignore file) already exist?
6. What are the cross-module dependencies? (which modules import from which)

### Step 2: Create .claudeignore

If it doesn't exist, create `.claudeignore` covering:
```
# Version control
.git/

# Dependencies
node_modules/
.venv/
venv/
vendor/
__pycache__/
*.pyc

# Build artifacts
dist/
build/
out/
.next/
.nuxt/
target/

# Database files
*.sqlite3
*.db
*.sql
*.dump

# Media and static (generated)
media/
uploads/
staticfiles/
public/assets/

# Backups
backups/
*.backup
*.bak

# IDE
.idea/
.vscode/
*.swp
.DS_Store

# Logs
*.log
logs/

# Testing artifacts
.coverage
htmlcov/
.pytest_cache/
coverage/

# Secrets
.env
.env.*
*.pem
*.key
credentials.json

# Large files
*.pdf
*.zip
*.tar.gz
*.csv
*.xlsx

# Lock files (read package.json/requirements.txt instead)
package-lock.json
yarn.lock
pnpm-lock.yaml
poetry.lock
```

Then add project-specific exclusions for any large generated directories found in Step 1.

### Step 3: Slim the root instruction file

Rewrite the root CLAUDE.md (or equivalent) to contain ONLY these sections, targeting <200 lines total:

```markdown
# {PROJECT_NAME} — CLAUDE.md

## Tool output discipline (non-negotiable, every session)

After EVERY tool call, return ONLY:
- 5-10 bullet summary (never raw output)
- Up to 8 `path:line` pointers
- At most 1 diff hunk (80 lines max)
- Logs: first error + 10 lines above/below (30 lines max)
- If >100 lines returned by a tool: summarize. Never forward raw.

High-risk actions — never do these:
- Echo full file contents after Read (summarize + pointers instead)
- Dump raw HTML/network payloads/console logs (extract relevant lines only)
- Paste entire git diff (per-file summary, show 1 relevant hunk)
- List full directory trees or grep results (top 8 paths, ask if more needed)

Input discipline (prevents large tool outputs from entering context):
- Read tool: ALWAYS pass offset + limit. Max 80 lines per call.
- Grep tool: ALWAYS use head_limit: 10. Add glob or type filter.
- Bash tool: Pipe through | head -30 for any command with potentially long output.
- Subagents: Use for any exploration needing >3 tool calls.

## Project rules
{8-10 bullet points: security rules, code standards, testing requirements}

## Environment variables
{Comma-separated list of required env var names — no values}

## Quick commands
{5-8 most common commands in a code block}

## Module index (load only what you touch)

| Module | Purpose | Docs |
|--------|---------|------|
| {module}/ | {one-line purpose} | [{module}/CLAUDE.md]({module}/CLAUDE.md) |

Dependency rule: Each module CLAUDE.md has a "Depends on" section. When working on a module, also read the CLAUDE.md of its dependencies.

### Policy docs
| Policy | Docs |
|--------|------|
| Context rules | [docs/ai/CONTEXT_RULES.md](docs/ai/CONTEXT_RULES.md) |
| Security policies | [docs/ai/SECURITY_POLICIES.md](docs/ai/SECURITY_POLICIES.md) |

## Code style
{4-6 bullets: formatter, linter, line length, type annotations, docstring rules}

## Workflow
{Before commit checklist, PR requirements, branch strategy — keep concise}

## Definition of done
{4-5 bullet checklist}

## Compaction instructions
When compacting, ALWAYS preserve:
- Full list of files modified in this session
- All test commands run and their pass/fail results
- Current task goal and which step we are on
- Any error messages being debugged
- Contents of scratchpad file if one exists

## Scratchpad pattern
For any task requiring >5 tool calls:
- Create: /tmp/scratchpad-<task>.md with progress, decisions, files touched
- Update: after each major step
- Read: after compaction or /clear to restore context
- Delete: when task is complete

## Adding a new module
{Steps: register module, create module CLAUDE.md, add to index table, add Depends on section}
```

### Step 4: Create per-module CLAUDE.md files

For EACH module/app/package found in Step 1, create a `{module}/CLAUDE.md` with this template:

```markdown
# {module}/ — {Short Name}

**Purpose:** {One sentence describing what this module does.}

## Depends on

- [{dependency}/CLAUDE.md](../{dependency}/CLAUDE.md) — {what it uses from that module}

## Key files
- {file}: {what it does}

## Key models/types/interfaces
- {Name}: {one-line description}

## Key endpoints/functions/views
- {Name}: {what it does}

## Integration points
- {External service or internal module it talks to}

## Test
`{exact test command for this module}`
```

Rules for per-module files:
- Max 80 lines each
- No code examples (put those in the code itself)
- Always include a "Depends on" section (empty = no deps, that's fine)
- Always include the exact test command

### Step 5: Create docs/ai/CONTEXT_RULES.md

Extended reference for context discipline (not auto-loaded, referenced from root):

```markdown
# Context Rules for AI Assistants

## Token-saving discipline
- Do NOT request or output full files. Always use path + line ranges (20-120 lines).
- Do NOT dump raw HTML, network payloads, or long console logs.
- Prefer git diff hunks over re-pasting files.
- Before opening anything big, run a targeted search then open only that section.

## Task handling
- Start with: entry point(s) and smallest reproducible case.
- Propose minimal code change and exact files/lines to edit.
- After edits, run the smallest targeted test command.

## Tool output budget
- Small action (single file read, grep): 5 bullets + pointers.
- Medium action (multi-file search, test run): 8 bullets + 1 diff hunk.
- Large action (build output, deploy log): 10 bullets max. Ask before showing raw output.

## The 6 high-risk actions
| Risk action | Do this instead |
|---|---|
| Reading full file then echoing | Summarize + path:line pointers |
| Dumping raw HTML/browser output | Extract relevant elements only |
| Pasting full console/server logs | First error + 10 lines above/below |
| Full network request/response | Method, URL, status, first 200 chars |
| Entire git diff | Per-file summary, 1 relevant hunk |
| Full directory tree or grep results | Top 8 paths, ask if more needed |

## Daily workflow
1. State goal, expected behavior, current behavior (3 lines).
2. Locate: targeted search, open only matching 20-80 line range.
3. Read: always use offset + limit. Never full files >100 lines.
4. Edit: propose exact path:line change. Show only the diff.
5. Test: smallest targeted test command, return pass/fail + first error.
6. Logs: first error + 10 lines context. Ask before showing more.
7. Commit: summarize in 3-5 bullets.
8. Review: if context feels heavy, suggest /clear or new session.
```

### Step 6: Create docs/ai/SECURITY_POLICIES.md

Adapt to the project's stack, but always include:
- Data protection (what not to log, file upload security, database security, session security)
- Destructive operations (enumerated prohibited list + approval process)
- Incident response procedure
- Integration security (external API patterns)

### Step 7: Verify

After creating everything, report:
1. Root CLAUDE.md line count (target: <230)
2. Number of per-module CLAUDE.md files created
3. .claudeignore line count and project-specific exclusions added
4. Dependency map (which module depends on which)
5. Any modules that have no CLAUDE.md yet

### Step 8: Commit

Commit message format: `{TICKET-ID} Set up context engineering: slim root, per-module docs, context rules`

---

## EXPECTED RESULTS

| Metric | Before | After |
|---|---|---|
| Always-loaded context | Full monolith | <230 lines |
| Per-session (1 module) | Full monolith | ~280 lines |
| Tool output per call | 50-500 lines raw | 5-10 bullet summary |
| File search scope | Entire repo | Filtered by .claudeignore |
| Compaction recovery | Lose state, re-explore | Scratchpad + preserved list |
| Cross-module awareness | None | Dependency graph in each file |

## TECHNIQUES IMPLEMENTED (11 total)

1. Slim root instruction file (<230 lines)
2. Per-module progressive disclosure (CLAUDE.md per module)
3. Dependency-aware loading (Depends on sections)
4. .claudeignore (exclude generated/binary/large files)
5. Tool output discipline (summarize, never dump)
6. Tool input discipline (offset/limit/head_limit/pipe head)
7. Subagent isolation (exploration stays in subagent context)
8. Compaction instructions (preserve critical state)
9. Scratchpad persistence (survive /clear and compaction)
10. Plan mode awareness (analysis without tool calls)
11. Fresh context pattern (/clear + scratchpad reload)
