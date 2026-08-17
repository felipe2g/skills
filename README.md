# skills

Custom skills for AI coding CLIs (Claude Code, Cursor, Windsurf, Codex CLI). No install script yet — copy the skill folder you want into your CLI's skills directory.

## What's here

### `grilling`
Shared interview engine. Interviews the user in rounds over a "design tree" of decisions, always asking the whole askable frontier before waiting for answers, and dispatching sub-agents to find facts instead of asking the user to look things up. Other skills call it — you generally don't invoke it directly.

### `grill-me-tests`
Interview to find the real business rules behind code you (or the AI) just wrote, then propose unit tests built from those rules — not tests inferred from the implementation. Reads the current git diff, treats the code as "what was built" and never as proof of "what should be true", interviews you branch-by-branch and edge-case-by-edge-case, then proposes a test plan for approval before writing any test code. Tests it writes follow basic TDD hygiene: exercise the public interface only, named like specs, no tautological or implementation-coupled assertions.

Internals: `grill-me-tests` is a thin dispatcher that calls `grilling` (the interview mechanic) together with `test-planning` (what to interview about, and how to turn answers into tests).

Trigger: `/grill-me-tests`, or say "grill me on tests" / "grill-me-tests".

> Docs-focused counterpart (`grill-me-docs`) is planned but not built yet.

## Install (manual copy-paste)

Each skill is a folder containing a `SKILL.md`. Copy the whole folder into your CLI's skills directory.

### Claude Code
Copy to `~/.claude/skills/<skill-name>/` (user-level) or `<project>/.claude/skills/<skill-name>/` (project-level).

```
cp -r grilling ~/.claude/skills/
cp -r grill-me-tests ~/.claude/skills/
cp -r test-planning ~/.claude/skills/
```

### Cursor
Copy to `<project>/.cursor/rules/<skill-name>/` and rename `SKILL.md` to a `.mdc` file, or paste its contents into a new Cursor Rule. Cursor doesn't support skill-to-skill `Skill` tool calls, so for `grill-me-tests` paste `grilling/SKILL.md` and `test-planning/SKILL.md` together into one rule.

### Windsurf
Copy to `<project>/.windsurf/rules/<skill-name>.md` (Windsurf rules are single Markdown files, not folders). Same caveat as Cursor: merge `grilling` + `test-planning` content into one rule for the combined behavior.

### Codex CLI (OpenAI)
Paste the skill content into `AGENTS.md` at the repo root, or reference it from there. Codex CLI has no first-class skill-folder mechanism yet, so treat each `SKILL.md` body as a section of your `AGENTS.md`.

## License

MIT — see [LICENSE](LICENSE).
