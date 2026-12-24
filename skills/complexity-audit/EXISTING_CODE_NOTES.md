# Notes: auditing existing code for unnecessary complexity

These are field notes for whoever extends the complexity auditor. They are not
a procedure, and nothing requires an agent to follow them. Delete this file
once `SKILL.md` covers what is useful here.

The auditor in `SKILL.md` watches new work. These notes cover the other case:
looking through a finished codebase for systems that cost more than they give.
They come from two runs on one project, DBIx-QuickORM, on 2026-12-23. That is
a small sample. Sections marked **Suggestion** are the writing agent's ideas
and have not been tried.

## What was run

**Run 1, one system.** The owner said a type registry felt confusing and had
needed many rulings. Three agents (Fable, Opus, Gemini) each got the same
brief and proposed designs independently. All three proposed removing the
registry. The owner asked for usage examples, then approved. The replacement
removed about 500 library lines.

**Run 2, the whole project.** The owner asked for "similar unnecessary
complications" and named three signs: many rulings, many questions, complex
bugs. Codex, Gemini and Fable searched independently while the main agent did
its own check. They returned 3, 6 and 5 candidates. The owner has not ruled on
these yet, so this run shows how to find candidates, not that they were right.

## The main idea

Many rulings about one system can mean that its design creates the questions.
Each ruling looks reasonable alone. The registry had about ten, on load order,
set-up timing, clones and plugins. All came from one choice: a process-wide
table filled as modules loaded. Without the table, most of the questions no
longer existed.

So ask which design choice creates the questions, not how to answer the next
one.

## Signs that pointed to real candidates

- **Rulings that amend earlier rulings.** One option was redesigned about six
  times in eleven days.
- **Several rulings on one method in a day or two.** A `clone()` that accepted
  almost any constructor argument needed a rule for each argument.
- **Hooks that one subclass overrides.** Eight dialect hooks existed for one
  optional MySQL feature.
- **A feature that is off by default but still shapes the core code.**
- **State set, stripped and restored in order,** or shared by the whole
  process.
- **A production failure whose cause was never found.**
- **An option that names a mechanism when the caller cares about the
  result.** The caller then needs rules for order, fallback and refusal.

## Signs that misled

- **Raw counts of rulings.** The row cache was mentioned most, in 45 of 158
  entries, and all the agents still judged its core justified. Databases,
  drivers and data safety force many rulings. Count amendments, reversals and
  exceptions, and use mentions only to decide where to look.
- **Counts from different agents.** For the same MySQL feature they were 11
  and 15, and a keyword search gave 22. Say how a count was made.
- **Module size.** Large modules were often large because the problem is.

## Writing the brief

These parts of the brief seemed to matter:

- The owner's request, verbatim.
- One worked example of a system already simplified, with the old and new code
  to compare, and the lesson in one sentence.
- Where evidence lives: `RULINGS.md`, `git log`, `Changes`,
  `ARCHITECTURE.md`, design notes.
- Permission to challenge an owner's ruling, on condition that the agent
  quotes its reason and answers it. The live auditor must not re-raise settled
  points, so this rule has to differ between the two uses.
- A read-only rule: no edits, test runs or publishing.
- A cap on candidates and words, and a statement that an empty list is a valid
  result.
- What does not count: complexity forced by a database, driver or real
  requirement, and proposals that only rename, restyle or split files. A
  simplification that can lose or corrupt data is ruled out.

Leave the main agent's own opinion out of the brief.

For a redesign of one system, also list numbered requirements and ask how each
is met. Allow "keep the present design" as an answer.

### What each candidate must state

- The system, with file and line.
- Evidence: rulings by date and title, commits, bugs.
- The design choice that creates the questions.
- A simpler design with a short code sample, or "remove it".
- What users lose, and which rulings it reverses.
- Whether it has been released. Unreleased interfaces are cheap to change.
- Lines removed and added, and effort.
- The strongest argument for leaving it alone.

Also ask for two more things:

- **Systems that look complicated but are justified,** with a reason each.
  This shows what was checked, and it exposes disagreement between agents.
- **The one change to make if only one is made.**

## Combining the reports

- **Independent agents were worth using.** All three picked the `clone()`
  overrides. Two of three wanted the MySQL feature removed, and the third
  listed it as justified. Give the owner that disagreement with both reasons.
- **Agreement is not proof.** All the agents read the same rulings.
- **Check the claims that affect the ranking.** One report listed 13 hooks as
  serving one feature. A search showed that other dialects call at least one
  of them. Line counts stayed the agents' estimates, and the owner was told so.
- **Reproduce any bug through the public API.** One report described a stale
  method in a shared class, and a short script confirmed it. Report such a bug
  separately from the simplification, because it needs a fix either way.
- **Save each full report to a file when it arrives.** One was left only in
  the session transcript, and a context summary then removed it from view.

## Giving it to the owner

One ranked table held the candidate, which agents flagged it, whether it was
released, and the recommendation. Below it, each item had the reason, the
change, and what users lose. A last list named what to leave alone and why.
No code changes until the owner chooses.

For the approved redesign, the owner first asked for examples of the new
design in use: two built-in cases and one third-party case. A small runnable
mock answered that. **Suggestion:** offer such samples with any proposal that
changes a public interface.

## Making the change safely

In run 1, a script compared the old and new answers across all nine dialects
before the old code was deleted: 4,280 answers, with two differences to
explain. This works when the old and new designs can run side by side.

Archive the old branch head first, so the old code stays available to compare
against.

## Suggestions for the auditor

- **Keep two modes.** The live auditor flags growth in current work and
  respects rulings. The audit of existing code runs when the owner asks, may
  challenge rulings, and ends with one ranked report.
- **Let the live auditor notice the pattern.** When a system needs its third
  ruling, or a ruling amends a recent one, it could raise one flag that asks
  whether the design is creating the questions. The number three is a guess.
- **Prefer to run it before a release or merge,** while new interfaces can
  still change without breaking anyone.
- **Record the outcome.** Add the owner's rulings on the candidates to
  `OVERENGINEERING_EXAMPLES.md` when they meet its bar, including any
  candidate the owner decides to keep.
