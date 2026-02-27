# {PROJECT_NAME} -- CLAUDE.md

> Extended reference: [docs/ai/CONTEXT_RULES.md](docs/ai/CONTEXT_RULES.md)

## Tool output discipline (non-negotiable, every session)

After EVERY tool call, return ONLY:
- 5-10 bullet summary (never raw output)
- Up to 8 `path:line` pointers
- At most 1 diff hunk (80 lines max)
- Logs: first error + 10 lines above/below (30 lines max)
- If >100 lines returned by a tool: summarize. Never forward raw.

High-risk actions -- never do these:
- Echo full file contents after Read (summarize + pointers instead)
- Dump raw HTML/network payloads/console logs (extract relevant lines only)
- Paste entire git diff (per-file summary, show 1 relevant hunk)
- List full directory trees or grep results (top 8 paths, ask if more needed)

Input discipline (prevents large tool outputs from entering context):
- Read tool: ALWAYS pass offset + limit. Max 80 lines per call.
- Grep tool: ALWAYS use head_limit: 10. Add glob or type filter.
- Bash tool: Pipe through | head -30 for any command with potentially long output.
- Subagents: Use for any exploration needing >3 tool calls.

## Project rules (must-follow)

1. {Rule 1 -- e.g., No hardcoded credentials}
2. {Rule 2 -- e.g., No automatic schema changes without approval}
3. {Rule 3 -- e.g., Follow framework best practices}
4. {Rule 4 -- e.g., Test coverage mandatory for critical paths}
5. {Rule 5 -- e.g., Run tests before pushing}
6. {Rule 6 -- e.g., Professional communication only}
7. {Rule 7 -- e.g., No debug mode in production}
8. {Rule 8 -- e.g., Notify partners before integration changes}

## Environment variables

{COMMA_SEPARATED_LIST_OF_ENV_VAR_NAMES}

## Quick commands

```bash
{dev_server_command}            # Dev server
{test_command}                  # All tests
{test_app_command}              # Module tests
{lint_command}                  # Lint
{format_command}                # Format
{build_command}                 # Build
```

## Module index (load only what you touch)

**Dependency rule:** Each module CLAUDE.md has a "Depends on" section. When working on a module, also read the CLAUDE.md of its dependencies.

| Module | Purpose | Docs |
|--------|---------|------|
| {module_1}/ | {purpose} | [{module_1}/CLAUDE.md]({module_1}/CLAUDE.md) |
| {module_2}/ | {purpose} | [{module_2}/CLAUDE.md]({module_2}/CLAUDE.md) |
| {module_3}/ | {purpose} | [{module_3}/CLAUDE.md]({module_3}/CLAUDE.md) |

### Policy docs

| Policy | Docs |
|--------|------|
| Context rules + tool output policy | [docs/ai/CONTEXT_RULES.md](docs/ai/CONTEXT_RULES.md) |
| Security policies | [docs/ai/SECURITY_POLICIES.md](docs/ai/SECURITY_POLICIES.md) |

## Code style (enforced everywhere)

- Format: `{formatter}` -- {description}
- Lint: `{linter}` -- {description}
- Max line length: {N} characters
- Type annotations mandatory on public functions
- Docstrings on classes and complex functions

## Workflow

Before committing:
1. Run tests
2. Run linter
3. Run formatter
4. Review for hardcoded credentials
5. Update relevant CLAUDE.md if behavior changed

Commit message format: `{TICKET-ID} Description of change`

Branch strategy:
- main: Production-ready
- develop: Integration branch
- feature/*: Feature branches
- hotfix/*: Critical fixes

## Definition of done (per PR)

- Clear diff, no unrelated changes
- Tests pass for touched area
- No hardcoded credentials
- Module CLAUDE.md updated if behavior/contracts changed

## Compaction instructions (auto-compaction at ~80% context)

When compacting, ALWAYS preserve:
- Full list of files modified in this session
- All test commands run and their pass/fail results
- Current task goal and which step we are on
- Any error messages being debugged
- Contents of scratchpad file if one exists

## Scratchpad pattern (for multi-step tasks)

For any task requiring >5 tool calls:
- Create: /tmp/scratchpad-<task>.md with progress, decisions, files touched
- Update: after each major step
- Read: after compaction or /clear to restore context
- Delete: when task is complete

## Context budget awareness

- Use Plan mode (Shift+Tab) for analysis -- saves 40-60% tokens
- After heavy exploration, suggest /clear + scratchpad reload
- Prefer subagents for any research needing >3 tool calls

## Adding a new module

1. Register in project config
2. Create `{module}/CLAUDE.md` with: Purpose, Depends on, Key types, Key endpoints, Test command
3. Add to the module index table in this file
4. Add "Depends on" links in any module that imports from it

---
Platform: {STACK_DESCRIPTION}
