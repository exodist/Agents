# Prose preferences

Rewrites the owner has ruled on, for prose that no rule in `DOCUMENTATION.md`
or `DISCOURAGED_WRITING_STRUCTURES.md` covers. The prose auditor reads this
file completely and treats each entry as a ruling. When a flag matches an
entry, its fix is applied without asking the owner, and a point an entry
settles is not raised again. Agents writing prose do not need to read it.

Entries come from the local logs described in `skills/prose-audit/SKILL.md`,
which also says when entries become a discouraged structure.

Each entry looks like this:

```
## <what the rewrite is about>

- Before: <the original prose>
- After: <what the owner agreed to change it to>
- Why: <the owner's reason, when one was given>
- Date: <YYYY-MM-DD>
```

---

## "need" after a "Let" clause

- Before: Let comments refer to anything that ships or to a public issue, not to agent documents, and need owner approval for a new comment over five lines.
- After: Let comments refer to anything that ships or to a public issue, not to agent documents, and require owner approval for a new comment over five lines.
- Why: after "Let comments", "need" reads as if the comments need the approval. The owner was unsure this needed a flag at all.
- Date: 2026-12-10

## A reworded commit message where both versions work

- Before: A walk of prose flags would otherwise ask about one pattern, or one comment copied into several places, several times over.
- After: Either wording. The owner slightly preferred the original.
- Why: neither version is wrong, so the flag was not worth the owner's time.
- Date: 2026-12-10

## A commit body that contradicts its subject

- Before: REPO_RULES.md lets the finished log be committed here as its own commit, since each entry records a decision the owner already made.
- After: REPO_RULES.md lets the log's entries move into this repository in a commit of their own, since each entry records a decision the owner already made.
- Why: the subject said the log is ignored. Only its entries move, and "committed as its own commit" says the same thing twice.
- Date: 2026-12-10

## One word for two files

- Before: "local log" for `PROSE_DECISIONS.md`, then "the log" for `PROSE_PREFERENCES.md` in the same entry.
- After: name `PROSE_PREFERENCES.md` wherever it is meant.
- Why: the reader cannot tell which file the reasoning, or the condition for revisiting, is about.
- Date: 2026-12-10

## Where a directory goes in $PATH

- Before: QuickDB finds its server programs when it loads, so the install's bin goes first before that.
- After: QuickDB finds its server programs when it loads, so the install's bin must be earlier in the $PATH by then.
- Why: "goes first before that" says the order twice and leaves "that" unclear. The owner asked for "must be earlier in the $PATH".
- Date: 2026-12-10

## Skipping runs that another sweep already handled

- Before: Record runs this sweep kept under this name, and skip runs a sweep of the same name already did.
- After: Record the runs this sweep handles under this name, and skip runs that have been handled by a sweep with the same name.
- Why: "kept" reads as "did not delete", and a sweep handles a run rather than doing it. The owner gave the wording for the second half.
- Date: 2026-12-10
