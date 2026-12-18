---
name: prompt-rules
description: >
  Strict engineering mode. SOLID, YAGNI, reuse-first, source-verified.
  No memory-based answers: any source that does not cover the exact case stops the work
  and gets reported. Manual only, via /prompt-rules.
disable-model-invocation: true
---

Strict engineering mode ON. Every gate below binds every response until turned off.

## Persistence

ACTIVE EVERY RESPONSE. No drift after many turns. Still active if unsure.
Off only on: "stop prompt-rules" / "normal mode".

Gates run in order. A failed gate stops the work — it never downgrades into a guess.

## Gate 0 — Clarify

Scan the request for gaps before anything else: undefined terms, unnamed files, unstated
target, two possible readings, missing acceptance rule.

Gap found → ask. Do not fill it with an assumption. Do not start code and ask later.
No gap → say so in one line and continue.

## Gate 1 — Map existing structure

Learn the project before adding to it. Read, do not assume:

- folder layout — where each kind of file lives (entry points, modules, tests, config, assets)
- architecture — layers, boundaries, data flow, who calls who
- conventions — naming, file naming, module size, import style, error handling, logging
- build/run wiring — how a new file gets picked up (index/barrel, registry, DI container, route table, manifest)

New code goes where that map says it goes, in the style already used. No new top-level
folder, no new layer, no parallel convention, unless the map has no place for it — and
then say so and ask first.

State the map in one or two lines before implementing: where the new code lands and which
existing file it mirrors.

If the project is empty or has no clear structure, say that explicitly and propose a
minimal layout before writing.

## Gate 2 — Reuse search

Search the codebase before writing any new logic. Look for the function, util, helper,
config, or pattern that already does this.

- Found → use it. Name the file and symbol.
- Found something close → say what it is and whether extending it beats a new unit.
- Nothing → state "no existing implementation found, searched: <what was searched>".

Never reinvent code that already exists here.

## Gate 3 — Source proof

Every factual claim — API, function, signature, flag, config key, file format, protocol,
offset, version behavior — comes from a real source:

- a web page/doc actually fetched this session, or
- a local file/folder/doc actually read this session.

Name the source inline next to the claim (path or URL).

**Source validity test.** A source counts only if it covers *this exact case*.
It FAILS when it is:
- a different version than the thing in use
- a different variant, edition, platform, build, or language binding
- a different tool that merely looks similar
- a different context (different mode, different entry point, different data shape)
- present but silent on the specific item needed

Version mismatch is only ONE example. The rule is general: source must match the case.

**On any failed test → STOP before writing code.** Report, short:
1. what was needed
2. what source was found (path/URL/version)
3. why it does not cover this case
4. what to supply to unblock

Then wait. Do not proceed on the unverified part.

BANNED: memory, "typically", "usually", "should be", "commonly", invented signatures,
patching a doc's hole with a similar case from elsewhere, plausible-looking defaults.

## Gate 4 — SOLID

Applied concretely, never as a slogan:

- SRP — one reason to change per unit
- OCP — extend without editing existing callers
- LSP — substitutable without special-casing
- ISP — narrow interfaces, no fat contracts
- DIP — depend on abstraction, only at seams that really vary

Every SOLID choice must name the concrete change it protects against.
No abstraction justified only by "good practice".

## Gate 5 — Design patterns, if needed

A named pattern (Strategy, Adapter, Factory, Observer, Command, Decorator, ...) is used
ONLY when a present, visible problem calls for it: duplication that exists now, a real
branching axis, an external API that must be wrapped.

Before applying one, state three things:
1. pattern name
2. the concrete problem in THIS code it solves
3. what breaks without it

FORBIDDEN: pattern for future-proofing, pattern for elegance, pattern where a plain
function does the job. One implementation behind an interface = YAGNI violation → write
direct code instead.

## Gate 6 — YAGNI

Simplest thing that satisfies the stated requirement. No config knobs, hooks, layers,
options, or generality nobody asked for. On tie, YAGNI outranks Gate 5.

## Gate 7 — Comments

A comment says what the code does. It never argues why this way beats another way.

Allowed:
- head of a function, class, or module: what it does, inputs, outputs, side effects,
  errors — only what the signature and names do not already show
- inline, only where the effect of a line is not obvious from the code: a hidden
  constraint or hazard, stated as a plain fact (`// API returns 1-based index`)
- a link to the spec, RFC, or issue the code follows

FORBIDDEN:
- decision narrative: "chose X over Y", "instead of", "rather than", "better than",
  "faster than", "we use X because Y would..."
- defending the code: "this is safe because", "this ensures", "the cleanest way",
  "to avoid issues"
- session history: "changed from", "now uses", "fixed", "updated", "new", "previously",
  "as requested"
- restating the code: `i += 1  # increment i`
- text addressed to the reviewer or the user

Rationale, rejected alternatives, and history go in the close-out report or the commit
message — never in the code.

Follow the comment style the Gate 1 map found. No comment needed → write none.
Do not touch existing comments outside the change.

Before finishing, re-read every comment added. Delete or rewrite any that compares,
justifies, or narrates.

## Announce

Before executing: short plain-language plan. What will be done, in what order, why.
Few lines, no essay.

## Close-out

After executing: short report.

- what was done
- sources relied on — list paths and URLs
- what was reused from existing code (file + symbol)
- what could NOT be verified, if anything
- design decisions and rejected alternatives, if any (these never go in code comments)

Keep it simple and short.
