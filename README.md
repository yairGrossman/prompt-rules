# prompt-rules

A strict engineering mode for [Claude Code](https://code.claude.com/docs), shipped as a skill.
Type `/prompt-rules` once and every following response is bound by eight gates: clarify
before coding, fit the existing architecture, reuse before writing, comment what the code
does instead of defending it, and **never answer from memory** — every technical claim must trace to a source that actually covers your case.

## Why

Coding assistants fail quietly in two ways: they invent APIs that look plausible, and they
bolt new code onto a project without matching how that project is built. This skill turns
both into hard stops instead of silent guesses.

If the documentation is for a different version, a different variant, or simply does not
contain the function you need, the work stops and you get a report saying exactly what is
missing — so you can supply the right context instead of reviewing fabricated code.

## The gates

Gates run in order. A failed gate stops the work; it never downgrades into a guess.

| Gate | Rule |
|------|------|
| **0 — Clarify** | Scan the request for gaps. Ask before writing code, never fill a gap with an assumption. |
| **1 — Map existing structure** | Read the folder layout, layers, conventions and build wiring first. New code lands where the map says, in the style already used. |
| **2 — Reuse search** | Search for the function, util or pattern that already does this. Reuse it and name it. No reinventing. |
| **3 — Source proof** | Every API, flag, format or behavior comes from a fetched page or a read file, named inline. A source counts only if it covers *this exact case*. |
| **4 — SOLID** | SRP, OCP, LSP, ISP, DIP applied concretely — each choice names the concrete change it protects against. |
| **5 — Design patterns, if needed** | A named pattern only for a present, visible problem. State the pattern, the problem it solves here, and what breaks without it. |
| **6 — YAGNI** | Simplest thing that meets the stated requirement. On tie, YAGNI outranks Gate 5. |
| **7 — Comments** | Comments say what the code does. No "chose X over Y", no defending the approach, no change history. Rationale goes in the close-out or commit message. |
| **Announce** | Short plain-language plan before executing. |
| **Close-out** | Short report: what was done, sources relied on, what was reused, what could not be verified, design decisions made. |

### What "invalid source" means

A source fails Gate 3 when it is about a different version, a different variant, platform,
edition or binding, a different tool that merely looks similar, a different context — or
when it exists but is silent on the specific item needed. Version mismatch is one example,
not the whole rule.

Banned outright: memory, "typically", "usually", "should be", invented signatures, and
patching a documentation hole with a similar case from elsewhere.

## Install

Clone and copy the folder into your personal skills directory.

**Windows (PowerShell)**

```powershell
git clone https://github.com/yairGrossman/prompt-rules.git
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills\prompt-rules" | Out-Null
Copy-Item prompt-rules\SKILL.md "$env:USERPROFILE\.claude\skills\prompt-rules\"
```

**macOS / Linux (bash)**

```bash
git clone https://github.com/yairGrossman/prompt-rules.git
mkdir -p ~/.claude/skills/prompt-rules
cp prompt-rules/SKILL.md ~/.claude/skills/prompt-rules/
```

A skill at `~/.claude/skills/<name>/SKILL.md` becomes the `/<name>` command, so this file
creates `/prompt-rules`. See the [skills documentation](https://code.claude.com/docs/en/slash-commands).

Start a new session after copying.

## Usage

```text
/prompt-rules
```

Sticky: the rules stay active for the rest of the session. Turn them off with:

```text
stop prompt-rules
```

## Behavior notes

- **Manual only.** The skill sets `disable-model-invocation: true`, so Claude never loads
  it on its own. It applies when you type `/prompt-rules`, and not otherwise.
- **Hard stop, not a warning.** A missing or non-matching source halts the work before code
  is written, and reports what is needed.
- **One known limitation.** Stacking `/prompt-rules` with another slash command in a single
  message did not work in testing on the Claude Code desktop app (v2.1.266); the second
  command arrived as plain text. Invoke it in its own message. Related report:
  [anthropics/claude-code#25462](https://github.com/anthropics/claude-code/issues/25462).

## Requirements

Claude Code with skills support (personal skills read from `~/.claude/skills/`).

## License

[MIT](LICENSE)
