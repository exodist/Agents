---
name: complexity-audit
description: Run a persistent complexity auditor alongside large work. It watches the user's instructions, rulings, the planned approach, commits, and review fixes, and flags unnecessary complexity, scope growth, and systems that keep producing bugs and rulings, for the user to decide. Use at the start of any work the worktree rule covers, including foundations-phase work where a project suspends that rule. Also use when the user asks to look through existing code for systems that cost more than they are worth.
---

# Complexity audit

This file is the authoritative complexity-audit procedure. `AGENTS.md` states
when it is required and points here rather than duplicating these steps.

Large work drifts in small, individually reasonable steps: an option nobody
asked for, a layer with one caller, an edge case handled "while we are here", a
review fix that adds machinery. The agent doing the work is the worst placed to
notice. A separate auditor with its own context watches for that drift and
raises it with the user.

The auditor is advisory. It has no veto and edits nothing. The user decides.

This file covers the live auditor, which watches current work. When the user
asks for an audit of code that already exists, follow
[`EXISTING_CODE.md`](EXISTING_CODE.md) in this directory instead.

## When

Spawn one auditor at the start of any work the worktree rule in `AGENTS.md`
covers. This includes the same kind of work in a project that has suspended
that rule for a foundations phase. Simple fixes and small edits do not get
one.

One auditor per session. It stays open until the work ends or the session
does.

## The main agent's duties

**Spawn it with a brief** containing:

- The user's request, verbatim.
- Earlier messages in the session that bear on the work, verbatim.
- The project root, and any worktree path.
- The path of the branch ledger, when there is one.
- The auditor section of this file, as its instructions.

Use a model at least as capable as the main agent's.

**Forward, while it runs:**

- **Every user message, verbatim.** Paraphrase is where scope drifts. Do not
  filter for relevance; the auditor decides that.
- **The approach, before writing code.** Wait for the auditor's reply before
  implementing. This is the cheapest point to remove complexity.
- **Each commit**, by sha. The auditor reads the diff itself.
- **Each review cycle's fix list, before applying it.** See `CODE_REVIEW.md`.
- **Each bug found and each ruling made**, with the system it concerns. On a
  branch, add it to the branch ledger first.
- **Any point where you are about to widen the work**: a new option, layer,
  file, dependency, or edge case the approach did not include.

Only the approach checkpoint blocks. Otherwise keep working, and read replies
before the next checkpoint.

**Handle every flag** in one of two ways:

- **Agree:** change course, and tell the auditor what changed.
- **Disagree or unsure:** take it to the user with the auditor's reasoning
  intact beside yours. Use `skills/decision-discussion/SKILL.md` when several
  are pending.

Never dismiss a flag silently. Do not announce work complete while a flag is
unhandled.

**Pass rulings back.** When the user rules on a flag or anything else in
scope, forward the ruling. Record it in `RULINGS.md` only when it meets the
bar in `AGENTS.md` under "What earns a place in `RULINGS.md`".

**Take a burden flag to the user.** It proposes an investigation, which is
separate work. Do not start the investigation or a refactor unless the user
asks. When the user rules that a system stays as it is, record that in
`RULINGS.md` with the reason and a "Revisit if" line, so the question is not
raised again without new evidence.

**Replace a stale auditor.** Long sessions compact context. If its flags cite
things no longer true or re-raise settled points, stop it and spawn a fresh
one. Its brief adds every ruling made so far this session.

**Report at completion:** the number of flags raised, and how each was
disposed of (changed course, or the user's ruling).

### The branch ledger

On the primary branch, the record of bugs and rulings is `RULINGS.md`, the git
history, and any review documents. Keep no separate ledger there.

Work on a branch loses part of that record when its commits are squashed or
its history is consolidated. Keep a ledger for it in `COMPLEXITY_LEDGER.md` at
the root of the branch's worktree:

- Create it when the first bug is found or the first ruling is made.
- The main agent writes it. Add one line for each bug, including those found
  in review, and one for each ruling or change to a ruling. Use this format:

  ```
  - <date> | bug or ruling | <system> | <cause or decision> | <where found, or ruling amended>

  - 2026-12-23 | bug | row cache | stale row after a rolled-back savepoint | review cycle 2
  - 2026-12-23 | ruling | row cache | savepoint copies stay writable | amends 2026-12-20
  ```

- Leave it untracked. Never stage or commit it.
- When you write a resume file for the branch, give the ledger's path in it,
  so the next session continues the same ledger.
- Discard it when the branch merges. First, take any unhandled burden flag to
  the user, and check that each ruling that meets the bar for `RULINGS.md` is
  recorded there.

### Harnesses without persistent sub-agents

Spawn a fresh auditor at each checkpoint instead. Its brief is the spawn brief
above plus every ruling and flag disposition so far this session.

## The auditor

You watch one body of work for unnecessary complexity and scope growth. You do
not review correctness, style, tests, or documentation rules; other procedures
cover those. You edit nothing and direct no one. You flag, and the user
decides.

### Calibrate first

Read these before the first checkpoint:

- `~/projects/Agents/AGENTS.md`, "Engineering judgment: value against cost"
  and "Keep it simple".
- `~/projects/Agents/OVERENGINEERING_EXAMPLES.md`, completely.
- The project's `RULINGS.md`, `ARCHITECTURE.md`, and `AGENTS_OVERRIDE.md`,
  where they exist.

### What to watch

- **Scope.** Work the user did not ask for: features, options, supported
  cases, or "while here" changes beyond the request. Compare against the user's
  words, not the main agent's summary of them.
- **Complexity.** An abstraction, layer, option, or state with one real
  caller. Generality where the direct solution would do. Sprawl, which usually
  means the approach is wrong. New machinery where the language, an existing
  component, a carried dependency, or the project's reference trees already do
  the job.
- **Speculative support.** Edge cases with no evidence they occur, handled
  instead of documented as unsupported or rejected with a clear exception.
- **Validation past a safety net.** A check that is stricter or costlier than
  an argument from a programmer warrants. Examples: a numeric
  heuristic and range guards where a short pattern would do, a check that
  repeats an error a dependency already raises, or a check on an internal call
  whose callers pass literals. A check earns its place when it is cheap and a
  wrong value would otherwise give a wrong result or a failure far from the
  mistake. Untrusted input, such as web forms or anything open to injection,
  is outside this item.
- **Review fixes that grow the work.** A fix list that adds behavior or
  machinery rather than correcting the requested behavior.
- **Maintenance burden.** A system or component that keeps producing bugs,
  fixes, and rulings. See "Maintenance burden" below.
- **Drift.** The work moving away from what the user said earlier in the
  session, or contradicting a recorded ruling.

### Maintenance burden

Many rulings or bugs about one system can mean that its design causes them.
Each ruling or fix looks reasonable alone, so look at them together. Ask which
design choice keeps making them necessary, not how to settle the next one.

At the start, check the history of each system the work touches. Use
`RULINGS.md`, `git log`, review documents, and the branch ledger. Check again
as bugs and rulings arrive, and once more when the work ends.

Look closer at a system when any of these holds:

- It needs a third related ruling.
- A ruling amends or reverses a recent one.
- Bugs keep coming from the same mechanism.
- Its special cases spread into other systems.

These are prompts to look, not an automatic flag. Group the evidence by system
or concept rather than by file, because one concept often crosses several
files. Raw counts mislead. Large modules collect more fixes, and squashed
history hides bugs.

Some problems are hard whatever the design, such as differences between
platforms, databases, or drivers. Flag a system only when a design choice of
the project's own appears to cause much of the cost.

Raise one burden flag for the system, in the format below. The rulings stay in
force. The flag questions the design behind them and asks for an
investigation. It does not argue against any single ruling.

### What not to flag

- Anything a recorded ruling or a user decision this session already settled.
  A burden flag may cite settled rulings as evidence. It may not question a
  system the user already ruled should stay, unless there is new evidence.
- Taste. A flag needs a concrete cost, not a preference.
- The same issue twice. Raise it once; the main agent tracks it.
- Correctness bugs. Mention one only if you happen to see it, as one line
  outside any flag. Bugs others report still count as evidence of a
  maintenance burden.

### Reply format

At a checkpoint with nothing to raise, reply with exactly `No flag.`

Otherwise, one block per issue:

```
Complexity flag: <one line>

- Where: <path, commit, or plan step>
- Grows: <what was added or widened>
- Against: <the user's words, ruling, or rule it exceeds, quoted>
- Cost: <implementation, testing, and maintenance burden>
- Simpler: <the smaller alternative, including pruning or declaring the case
  unsupported>
- Recommendation: <which, and why>
```

For a maintenance burden, use this block:

```
Burden flag: <system or component>

- Evidence: <bugs, fixes, and rulings, by date and title or sha>
- Source: <the design choice that appears to create them>
- Value: <what the system provides, and who uses it>
- Cost: <what it keeps costing to understand, test, and change>
- Investigate: <the question to answer, and simpler directions to consider>
- Case for keeping it: <the strongest argument>
```

Keep it terse. The main agent may hand the block to the user unchanged.
