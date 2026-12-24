# Auditing existing code for complexity

Use this procedure when the user asks for a search of existing code for
systems that cost more than they are worth, or for a simpler design of one
such system. Never start it unasked. The live auditor in
[`SKILL.md`](SKILL.md) may recommend it.

The best time is before a release or merge, while new interfaces can still
change without breaking anyone.

The audit is read-only. It ends with a report, and no code changes until the
user chooses what to act on.

This procedure comes from two runs on one project. Tell the user when a step
does not fit, so it can be corrected.

## The question to ask

Each ruling answers a question about how a system should behave. Many rulings
about one system can mean that its design creates those questions. Find the
design choice behind them.

For example, one project had a process-wide type registry, and modules added
their types to it as they loaded. The registry needed about ten rulings, on
load order, set-up timing, clones, and plugins. Without the registry, most of
those questions no longer existed.

## Signs worth following

- Rulings that amend or reverse earlier rulings. This is the strongest sign.
- Several rulings on one method or option within a few days.
- Repeated bugs from one mechanism, or a production failure whose cause was
  never found.
- Hooks that only one subclass overrides.
- A feature that is off by default but still shapes the core code.
- State that is shared by the whole process, or that must be set, removed, and
  restored in order.
- An option that names a mechanism when the caller cares about the result.
  Such an option needs rules for order, fallback, and refusal.

## Signs that mislead

- **Raw counts of rulings or fixes.** Use them only to decide where to look.
  Count amendments, reversals, and exceptions instead, and say how you
  counted.
- **Module size.** Large modules are often large because the problem is.

## Run the audit

1. Tell the user how many agents will run and which models they use. The
   default is two or three independent agents, on different models where
   available. Use the number and models the user names, if any.
2. Give every agent the same brief. Do not share your own opinion or another
   agent's findings.
3. Save each full report to an untracked file when it arrives.
4. Check the reports and combine them.

### The brief

- The user's request, verbatim.
- "The question to ask" and both lists of signs from this file.
- Where evidence lives: `RULINGS.md`, `git log`, `Changes`,
  `ARCHITECTURE.md`, review documents, and the ledger of any active branch.
- `~/projects/Agents/OVERENGINEERING_EXAMPLES.md` as calibration, and a system
  this project already simplified, when there is one.
- A read-only rule: no edits, test runs, or publishing.
- Permission to challenge a recorded ruling. The agent must quote the ruling's
  reason and answer it. The ruling stands until the user changes it.
- A limit on candidates and length. An empty list is a valid result.
- What does not count:
  - complexity forced by a platform, database, driver, or real requirement
  - proposals that only rename, restyle, or split files
  - a simplification that can lose or corrupt data

For a redesign of one system, also list its requirements by number and ask how
the design meets each one. Allow "keep the present design" as an answer.

### Required details for each candidate

- The system, with file and line.
- Evidence: rulings by date and title, commits, and bugs.
- The design choice that creates the questions.
- A simpler design with a short code sample, or "remove it".
- What users lose, and which rulings it reverses.
- Whether the interface has been released.
- Estimated lines removed and added, and effort, including migration.
- The strongest argument for leaving it alone.

Each report also lists the systems that look complicated but are justified,
with a reason for each, and names the one change to make if only one is made.

## Check and combine the reports

- Check the code to verify every claim that affects the ranking. Label anything
  left unverified, such as line counts, as an estimate.
- Agreement between agents is not proof, because they read the same rulings.
- When agents disagree, give the user both reasons.
- Reproduce any suspected bug in a scratch script that uses the public API.
  Report the bug separately, because it needs a fix whether or not the system
  is simplified.

## Report to the user

Give one ranked table with the candidate, the agents that flagged it, whether
it is released, and your recommendation. Below the table, give the reason, the
change, and what users lose for each candidate. End with the systems to leave
alone and why.

Recommend one of these for each candidate: keep it, simplify it, refactor it,
narrow what it supports, or remove it. Follow
`skills/decision-discussion/SKILL.md` to discuss each decision with the user.

`AGENTS.md` says which outcomes to record, under "What earns a place in
`RULINGS.md`". Record those in the project's `RULINGS.md`, including a decision
to keep a system. Add a "Revisit if" line, so later audits do not raise it
again without new evidence. When an outcome teaches a general lesson, propose
an entry for `OVERENGINEERING_EXAMPLES.md` without project-specific content.

## Make an approved change

An approved change is separate work under the usual worktree, review, and
testing rules.

- Before changing any code, create an archive ref to the old code, so it stays
  available for comparison.
- When a public interface changes, show the user examples of the new design in
  use before implementing it.
- Where the old and new designs can run side by side, compare their results
  with a script before deleting the old code, and explain every difference.

