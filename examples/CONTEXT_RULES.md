# Context Rules for AI Assistants

## Token-saving discipline (non-negotiable)

- Do NOT request or output full files. Always use path + line ranges (20-120 lines).
- Do NOT dump raw HTML, network payloads, or long console logs. Ask for:
  - The first error line
  - 10 lines above/below
  - The single relevant request (URL + status + first 200 chars)
- Prefer `git diff` hunks over re-pasting files.
- Before opening anything big, run a targeted search then open only that section.

## Task handling

- Start by identifying entry point(s) and the smallest reproducible case.
- Propose the minimal code change and the exact files/lines to edit.
- After edits, request the smallest targeted test command.

## How we work

- Always start with: goal, expected behavior, current behavior.
- Always identify: entry point URL/task + code path (paths + line ranges).
- Make minimal diffs. Avoid wide refactors unless required.
- Add/adjust tests when logic changes.

---

## Tool output policy (non-negotiable)

Tools may read anything internally, but MUST NOT paste raw tool output into chat.

### What to return

1. **Summary:** 5-10 bullets of what was found/done.
2. **Pointers:** Up to 8 references in `path:line` format.
3. **Diff:** At most 1 small diff hunk (80 lines max).
4. **Logs:** First error line + 10 lines above/below (30 lines max).
5. **If more context is needed:** Ask for the next slice. Do not preemptively dump.

### The 6 high-risk actions (and what to do instead)

| Risk action | Token cost | Do this instead |
|---|---|---|
| Reading full file then echoing it | 500-3000 tokens | Read internally, return 5-bullet summary + `path:line` pointers |
| Dumping raw HTML from browser tools | 2000-10000 tokens | Extract 3-5 relevant elements, return text only |
| Pasting full console/server logs | 500-5000 tokens | Find first error, return it + 10 lines above/below |
| Full network request/response payloads | 1000-8000 tokens | Return: method, URL, status, first 200 chars of body |
| Entire `git diff` across many files | 1000-5000 tokens | Per-file summary, show only 1 most relevant hunk |
| Full directory trees or grep results | 500-3000 tokens | Top 8 matching paths, ask if user wants more |

### Output budget per tool call

- **Small action** (single file read, grep, glob): 5 bullets + pointers. No prose.
- **Medium action** (multi-file search, test run): 8 bullets + 1 diff hunk if relevant.
- **Large action** (build output, deploy log, browser page): 10 bullets max. Ask before showing raw output.

### Enforcement

- If a tool returns >100 lines, summarize. Never forward raw.
- If about to paste >30 lines of tool output: stop, summarize, offer a slice command.
- Subagents follow the same rules. Their results get summarized before entering main context.

## Daily workflow (context hygiene)

1. Start session: state goal, expected behavior, current behavior in 3 lines.
2. Locate code: targeted search, open only the matching 20-80 line range.
3. Read: use offset + limit on Read tool. Never read full files >100 lines.
4. Edit: propose exact path:line change. Show only the diff hunk.
5. Test: smallest targeted test command, return pass/fail + first error if any.
6. Logs: if failure, return first error + 10 lines context. Ask before showing more.
7. Commit: summarize changes in 3-5 bullets. No file re-pastes.
8. Review: check context size. If heavy, suggest /clear or new session.
