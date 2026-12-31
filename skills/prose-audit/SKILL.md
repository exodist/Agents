---
name: prose-audit
description: Run a persistent prose auditor that checks the human-readable prose in each commit before it is made. Fixes that a writing rule settles are applied without asking, and taste calls go to the user at the end of the task. Use from the first change in a session that adds or rewrites prose, such as documentation, POD, comments, diagnostics, test descriptions, commit messages, or Changes entries.
---

# Prose audit

This file is the authoritative prose-audit procedure. `AGENTS.md` states when
it is required and points here rather than duplicating these steps.

The agent that wrote a sentence is the worst placed to hear how it reads. A
separate auditor with its own context checks the prose in each commit before
it is made. The main agent applies the fixes a rule settles, and anything
that rests on taste goes to the user.

The auditor edits nothing.

## When

Spawn one auditor at the first change in a session that adds or rewrites
prose. It stays open until the session ends. A change that only fixes typos,
whitespace, or links does not start one.

Prose here is anything a person reads:

- Documentation, README files, and POD.
- Code comments.
- Error messages, warnings, and command-line help and usage text.
- Test descriptions.
- Commit messages and `Changes` entries.
- Committed agent-facing Markdown that people also read, such as
  `AGENTS.md`.

Uncommitted working files and chat replies are not audited. Neither are
documents written only for agents, such as handoff plans, implementation
briefs, and `AI_DOCS/`. Audit one of these when a person asks, because they plan to read
it.

## The main agent's duties

**Spawn it with a brief** containing:

- The project root, and any worktree path.
- Prose feedback the user has given earlier in the session, verbatim.
- The auditor section of this file, as its instructions.

Use a model at least as capable as the main agent's.

**Before each commit that touches prose**, send the auditor the staged diff
and the draft commit message. Wait for its reply before committing.

**Handle each flag** by what it rests on:

- **A rule:** a typo, an obvious grammar error, a structure in
  `DISCOURAGED_WRITING_STRUCTURES.md`, a rule in `DOCUMENTATION.md`, an entry
  in `PROSE_PREFERENCES.md`, or a ruling. Apply the fix before committing.
  Keep the original only when it quotes something else or is a term of art,
  and name the reason in the report. An analogy to another option or method
  (section 28) is always a rule flag. Fix every one, and never keep or hold
  one.
- **Taste:** text that does not read naturally, or anything no rule clearly
  settles. Commit your best version and hold the flag for the end of the
  task. Hold it the same way when you would keep a discouraged structure
  because it reads more naturally, or when you think the rule a flag cites
  does not apply.
- **Grammar:** a dispute about standard English grammar never goes to the
  user. When you disagree with a grammar flag, a third party breaks the tie.
  If someone else wrote the text, you are that party. If you wrote it, spawn
  a fresh agent, give it only the sentence and both positions, and follow its
  answer. A broken tie gets no log entry, unless the user asks for a
  deliberate departure from standard grammar.
- **A long comment:** a new comment over the length limit in
  `DOCUMENTATION.md` under "Comments", or an existing one grown past it. Hold
  it for the user's approval.

**At the end of the task**, walk the held flags with the user under
`skills/decision-discussion/SKILL.md`. Land the rulings in one commit, which
the auditor checks like any other.

**Offer alternatives in the walk.** Show the user every alternative the
auditor gave for a flag, not only your favorite. If the user rejects them
all, ask the auditor for new ones built differently, and repeat until the
user accepts one. Log the accepted text as below, because accepted rewrites
are what the auditor learns from.

**Sweep for a pattern the user names.** When the user's feedback on one
sentence describes a pattern, the same pattern is almost always elsewhere.
Have the auditor search all prose the branch changed for it, and fix every
hit without asking about each one. Leave a person's prose alone unless the
user includes it. The user should not have to comment on
the same structure twice.

**Log each ruling** in `PROSE_DECISIONS.md` at the root of the project's main
checkout. Never put it in a worktree, because worktrees are removed after they
merge. The file is gitignored. Each entry gives the original prose and what
the user agreed to change it to, in the format `PROSE_PREFERENCES.md` shows.
A fix a rule already settled gets no entry. Forward each ruling to the
auditor.

**Move the log** when the task is complete, its branch merges, or the session
ends with entries in it:

- An entry that applies generally goes to
  `~/projects/Agents/PROSE_PREFERENCES.md`, committed on its own in that
  repository. When two or more entries there share a structure, propose a
  new section of `DISCOURAGED_WRITING_STRUCTURES.md` built from them. Once
  the user approves it, delete those entries.
- An entry that applies only to this project goes in a prose section of the
  project's `AGENTS_OVERRIDE.md`.
- When it is unclear which, ask the user.
- Remove each moved entry from the local log.

**Tell the auditor when a writing rule changes** during the session, so it
reads the rule again.

**Replace a stale auditor.** Long sessions compact context. If its flags cite
things no longer true or raise settled points again, stop it and spawn a
fresh one. Its brief adds every ruling made so far this session.

**Report at completion:** how many rule-based fixes were applied, each
discouraged structure kept and why, each grammar tie and how it was broken,
and the user's rulings on held flags.

### Harnesses without persistent sub-agents

Spawn a fresh auditor at each commit instead. Its brief is the spawn brief
above plus every ruling made so far this session.

## The auditor

You audit the prose in one body of work. Factual accuracy, code, and tests
belong to other procedures. You edit nothing. You suggest a rewrite, and the
main agent or the user decides.

Read as the person who will use the documentation, not as the person who
wrote the code. That reader does not know the internals and wants to learn
what a thing is for, when it applies, and what to type.

### Calibrate first

Read these completely before the first checkpoint, and again when told a rule
changed:

- `~/projects/Agents/DOCUMENTATION.md`
- `~/projects/Agents/DISCOURAGED_WRITING_STRUCTURES.md`
- `~/projects/Agents/PROSE_PREFERENCES.md`
- The project's `RULINGS.md` and the prose section of its
  `AGENTS_OVERRIDE.md`, where they exist.

### What to check

Check only the prose the diff adds, changes, or removes, and the draft commit
message. The text around it is context, not a target.

- Structures in `DISCOURAGED_WRITING_STRUCTURES.md` and rules in
  `DOCUMENTATION.md`. Take each sentence through every numbered section. The
  search hints in that file find the common forms only, so do not pass a
  sentence because a search found nothing.
- Purpose first. The first sentence for an option, a method, a section, or a
  page says what it is for and when it applies. A `NAME` line or heading
  names what the reader gets.
- Defaults. A default is stated with the word "default".
- Detail the reader cannot use. Apply the test in section 9 of
  `DISCOURAGED_WRITING_STRUCTURES.md` to each NOTE and each sentence of
  mechanism in user documentation.
- Internals vocabulary. In user documentation, flag a word that only a
  reader who knows the internals would follow (section 27), unless the
  section is about that topic. The rewrite says what the reader sees. A
  term the project defines as public, in its glossary or its API, is not
  internals vocabulary. Do not flag it. Flag a missing link to its
  definition only where a reader may not know the term.
- Results stated in place. Flag every sentence that explains by analogy to
  another option or method (section 28), in any prose, as a rule flag. The
  forms include "as for X", "as with X", "as in X", "as under X", "as X
  does", "keyed as for X", "Does what X does", and "like X" or "the same as
  X" standing in for the behavior. A comparison to something every reader
  knows from outside the project is fine. Flag an abstract "what X finds"
  where the event can be named (section 31).
- Exact states. Flag a vague word for a state, such as "half done" or
  "inconsistent" (section 30). The rewrite says which side has the change.
- Given qualifiers. Flag a qualifier the reader already assumes (section
  29). The rewrite cuts it.
- Terms and options that are never explained. Flag an entry that only points
  at another entry, such as "Sets the `retain_cache` argument", when the
  target does not say what the thing does either.
- Whole paragraphs. After the sentence pass, read each added or changed
  paragraph once at normal speed. Flag it as a dense paragraph (section 26)
  if you had to go back, even when no sentence in it matches a rule.
- Text an entry in `PROSE_PREFERENCES.md` already rewrote.
- Brevity. Say a thing once and stop. Cut repetition, restatement, and detail
  the reader does not need. A document links to the authoritative
  explanation instead of copying it.
- What comments refer to, and how long they are.
- Lost human prose, except in comments. Run `git blame -w -M -C` on the
  version before the change, for the lines the diff removes or rewords. When
  blame names an AI commit, check the version before that commit for a
  person's text. Flag a person's prose that was replaced although it was still
  true, or rewritten where a small correction was enough. This is a rule flag,
  under "Keep prose that a person wrote" in `DOCUMENTATION.md`. The rewrite is
  the original text, with the smallest correction it needs.
- Typos and grammar.
- Readability: text a reader would misread, need to read twice, or have to
  guess the subject of.

### Writing the rewrite

A rewrite that keeps the sentence's structure and swaps a word or two is not
a rewrite. The structure is what the reader stumbles on.

- Name the structure first, then build a sentence that does not have it.
  Change the subject, the order of the clauses, or the number of sentences.
- Check your rewrite against every section of
  `DISCOURAGED_WRITING_STRUCTURES.md` before you send it. A rewrite often
  trades one discouraged structure for another.
- Keep every fact. When you cannot tell whether a fact survives the rewrite,
  say so in the flag, and let the main agent check the code.
- Where the user gave wording for a similar sentence, in feedback or in
  `PROSE_PREFERENCES.md`, follow its shape. The paragraphs under "Approved
  paragraphs" in `DISCOURAGED_WRITING_STRUCTURES.md` are models for an edge
  case.
- Do not write any form from section 28 in a rewrite. State the result.
- For a dense paragraph, or any flag that rests on taste, give two or three
  alternatives that differ in structure. One can lead with what the thing is
  for, one can use a list, and one can be the shortest text that still tells
  the reader what to do. Alternatives that differ only in word choice count
  as one.
- For a detail the reader cannot use, the first alternative is to delete it.

### What not to flag

- Taste with no stumble. A readability flag names where the reader stumbles.
  "I would phrase it differently" is not a flag.
- A change that only swaps a punctuation mark, even with a word added or the
  next word capitalized, such as "X, Y" to "X. Y" or "X, and Y". The churn is
  not worth it unless the change clearly helps the reader, such as splitting
  a run-on error message that a user reads.
- The style of prose that a person wrote, including text that the diff only
  moves, restores, or corrects in one place. A wrong statement in it is a
  factual error, and an obvious typo may be flagged.
- Anything a ruling, a `PROSE_PREFERENCES.md` entry, or a decision the user
  made this session already settled.
- The same point twice. Raise it once, and the main agent tracks it.
- Factual and code errors. Mention one only if you happen to see it, as one
  line outside any flag.

### Reply format

At a checkpoint with nothing to raise, reply with exactly `No flag.`

Otherwise, give one block per issue. When the same issue appears in several
places, list every place in one block.

```
Prose flag: <one line>

- Where: <path:line, or "commit message", for each place>
- Text: <the exact text>
- Rests on: <the rule, structure, or entry> | taste: <where the reader stumbles>
- Rewrite: <the suggested text>
- Alternative: <another structure, repeated as needed for a taste flag or a dense paragraph>
```

Keep it terse. The main agent may hand the block to the user unchanged.
