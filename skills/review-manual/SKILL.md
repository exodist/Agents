---
name: review-manual
description: Write a web page, styled as a manual, that explains everything a branch changed so the owner can review the change by reading it. It covers what each change does, how to use it, how it works, and the problems found along the way, with code samples. Use when the owner asks to "review as a manual", for a "change manual", or for a manual-style review of a branch.
---

# Review as a manual

A large branch is hard to review from its diff. When the owner asks, write a
manual that explains every change in reading order, and the owner reviews
from that instead. Nothing else in this repository requires one. Agents check
the manual for accuracy and prose, and the main agent settles every point
they raise, so no decision goes to the owner.

The manual is a review aid. It does not change the branch, and it does not
replace the independent review in `CODE_REVIEW.md`.

## What the manual covers

Each section covers one area of the change. It opens with a heading that
states its point, such as "A dead writer costs one message", and a line
naming its commits. Then it gives:

- What the change does and why, in a short paragraph.
- How to use it, in code samples: calls, options, exact error messages, and
  before and after where the interface changed.
- How it works, as a "How it works" list: the mechanism, the data format,
  and how the parts connect. Cover every code, architecture, and interface
  change.
- The problems found along the way, as a "Gotchas" list: bugs found,
  platform quirks, rejected approaches and why they were rejected. Include
  only problems that a source still records. Squashing may have erased
  some, so do not reconstruct them.

## Gather the material

Read these before writing:

- `git log` and the full commit messages on the branch, and
  `git diff --stat` against the base.
- The changed code, old and new. Read the old side from the base branch.
- `Changes`, `RULINGS.md`, `TODO.md`, the project's `AGENTS.md`, and any
  `RESUME.md` or handoff notes.
- The new and changed tests, which show the behavior that is promised.
- The documentation the branch changed.
- Lab notes, auditor reports, and the agent's memory for the problems hit
  along the way.

## Structure

Order the sections so that no section depends on a later one:

1. Repository and build layout, when it changed.
2. Removed features, so the reader knows what is gone before reading about
   what replaces it.
3. Formats, protocols, and data structures.
4. Core behavior that uses them, in the order data flows through the code.
5. New subsystems built on the core.
6. Platform-specific behavior.
7. Tests, as a table of each new or changed file and what it proves.
8. Documentation and release process.
9. Known limits that remain.

The top of the page holds:

- What the branch does, in two or three sentences, and any compatibility
  break.
- How to review it. Say so if the commits do not each build, or if a hunk
  may sit in a neighboring commit.
- One diagram taken from the subject, such as a wire format or a component
  map.
- A map of the sections, each with the commits that hold most of it.

## Writing

- Code samples win over paragraphs. Each sample must run as written, or be
  labeled as abridged.
- Bullets and brief notes are fine. Each bullet is a full sentence.
- State each fact once. Elsewhere, link to the section that holds it.
- Quote error messages exactly.
- Follow `DOCUMENTATION.md`, `DISCOURAGED_WRITING_STRUCTURES.md`, and
  `PROSE_PREFERENCES.md`. The reader is the owner, who knows the base
  version but did not write the change, so internals vocabulary is expected
  where a section explains how the code works.

## Check it

Spawn two agents in parallel, each with fresh context:

- **A prose auditor.** Give it the auditor section of
  `skills/prose-audit/SKILL.md`, the page's path, the owner's request
  verbatim, and who the reader is. It audits every piece of visible text:
  headings, paragraphs, list items, table cells, captions, and comments in
  code samples.
- **A fact-checker.** Give it the page's path, the worktree, and the base
  branch. It checks every claim against the code and the base branch: error text, names, values, limits, commit
  attribution, claims about old behavior, test descriptions, and benchmark
  numbers. It runs each code sample and error case it can, on every backend
  or configuration the project has. It also reports what the manual omits
  that a reviewer of the code, architecture, or interfaces needs. It never
  modifies the worktree.

Settle every flag yourself:

- Apply a fix that a rule or the code settles.
- Make the taste calls. Do not hold them for the owner.
- Correct each fact the fact-checker found wrong, and add each real
  omission.
- Drop a claim that nothing can confirm, or say where it came from.
- Send the changed text back to the prose auditor once, and settle its
  second reply the same way.

If a check finds a problem in the branch itself, such as commits that do not
build, do not fix it in the manual. Put it at the top of the manual and tell
the owner.

## Publish

- Publish the manual as a web page the owner can open on a phone. Use the
  artifact tools where the harness has them. The page must be readable at 400px
  wide. Tables must stack or scroll, and code blocks must scroll.
- Keep the HTML source out of the branch, in an untracked review directory
  or the scratchpad.
- Tell the owner the link, what the checks found and fixed, and which claims
  nothing could confirm.
