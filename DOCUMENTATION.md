# DOCUMENTATION.md

Human-readable shared rules for commit messages, `Changes` entries, comments,
POD, human documentation, and AI/agent working documents. A consuming
project's own documents take priority over this file.

This file governs content. `AGENTS.md` governs workflow, including when a
commit or `Changes` entry is required.

## Applies to all documentation

- Write for the intended reader. Make the result, behavior, or rule easy to
  find and understand.
- Be brief, but do not omit context the reader needs. Concise documentation
  says everything necessary once and stops.
- Remove repetition, obvious restatements, narrative lead-in, and detail that
  does not help the reader use, review, or maintain the work.
- Keep one authoritative explanation. Where the reference rules below permit,
  link to it rather than copying its content. Copies drift apart.
- Prefer plain language, short sentences, and a structure the intended reader
  can scan quickly.
- Lead with code. Where an example can show something, show it, and use
  words only for what the code does not make clear. A code sample is often
  shorter and harder to misread than the sentences it replaces.
- No emojis.
- Avoid the structures in `DISCOURAGED_WRITING_STRUCTURES.md`, such as a
  condition used as a sentence's subject, unless the reason it gives for
  keeping one applies.
- No semicolons in prose. Split the sentence, or join the parts with a comma
  or a word. A semicolon belongs only in code that needs one. In human writing
  it reads as stiff or pedantic, even when it is used correctly.

## Keep prose that a person wrote

Prose written by a person stays. Do not rewrite it to match these rules, a
template, or the style of the text around it.

- **Wrong:** correct it with the smallest edit that makes it true. Rewrite a
  passage only when a small edit cannot fix it.
- **No longer applies:** remove the part that no longer applies, and keep the
  rest.
- **Something is missing:** add new text or an example next to it. New
  examples, the prose they need, and documentation for something that had none
  are welcome.
- **The layout changes:** move the text without rewording it.

Obvious typos may be fixed. Banned words and forbidden references to other
documents are still fixed, with the smallest edit. Rewrite a person's prose
for style only when the owner asks.

Before you edit existing prose, find out who wrote it with
`git blame -w -M -C`. A line from before 2026 counts as written by a person.
A later line counts as AI-written when its commit has a `Co-Authored-By`
trailer that names an AI, such as Claude, GPT, or Codex. Any other line counts
as written by a person.

An AI commit may itself have replaced a person's text. Before you rewrite
AI-written prose, look at the version before that commit. If a person's text
was there, restore it. Then fix only what is wrong, and remove only what no
longer applies.

This covers documentation, POD, and other prose that ships or is committed.
Comments have their own rules under "Comments", and those say when a long one
may stay.

## Audience and references

Audience determines content and level of detail. Medium determines whether a
document reference is allowed: Markdown documents have their own rule, and
code comments have the only non-Markdown exception.

### Markdown documents

Any Markdown document may reference any other Markdown document, whether its
audience is human, AI/agent, or mixed.

- An uncommitted working Markdown document may reference committed or
  uncommitted Markdown documents.
- A committed Markdown document may reference only Markdown documents that
  are already committed or land in the same commit. Never commit a dangling
  reference to an uncommitted Markdown working file.

### Human-facing material outside Markdown

This includes user and contributor documentation in other formats, POD,
command descriptions and help, diagnostics, `Changes`, and commit messages.

- It must not reference any `.md` file.
- It must not reference any AI/agent document, regardless of that document's
  filename or format. The one exception: a commit message may name an AI/agent
  document that the commit adds, removes, or changes.
- When information from an internal document matters to the reader, restate
  the necessary behavior briefly in human terms. When it does not matter,
  omit it.
- Describe what exists, what changed, and the decisions actually made. Do not
  inventory work not done, rejected choices, or investigative dead ends just
  because they occurred.
- Record an unchosen path when the distinction is critical: for example, the
  implementation deliberately departs from prior art or a common pattern and
  a future maintainer might otherwise undo that choice. Explain the relevant
  deviation and reason, not every alternative considered.

### AI/agent-facing material

Agent instructions, AI task documents, plans, reviews, and similar working
documents may carry more context than human-facing documentation. They may
record alternatives, roads not taken, and the reasons choices were rejected
when that context will help later work.

They must still be readable, relevant, and no more verbose than their purpose
requires. When they are Markdown, they may cross-reference under the Markdown
rules above. Prefer a specific permitted reference to an authoritative
explanation over a duplicated rule.

Project `AGENTS.md` files carry project-specific context. They point to shared
rules instead of copying them; deliberate local differences belong in a
project-local authoritative document or `AGENTS_OVERRIDE.md`.

## Commit messages

- Start with a brief, direct summary. Add a body only when the reason,
  constraint, or compatibility effect is not otherwise clear.
- Explain what changed and the necessary why. Do not narrate the investigation
  or list rejected alternatives unless a critical deviation from prior art or
  a common pattern needs to be preserved.
- Be self-explanatory. Do not refer to plan or review documents, finding
  numbers, or other AI/agent-only context.
- Do not reference a `.md` file or any AI/agent document. The one exception:
  a commit message may name an AI/agent document that the commit adds,
  removes, or changes.
- Write `#` followed by digits **only** to reference a GitHub issue or pull
  request on purpose — `Fixes #1086`, `related to #926`. GitHub renders it as
  a link to that issue, which is exactly what a deliberate reference wants.
- Never write it any other way. `#` before a count, an ordinal, a column, or a
  version (`fixed #3 of the failures`, `RFC #2119`) becomes a link to an
  unrelated issue and stays wrong forever. Write `number 3`, `test 3`, or
  reword.

## `Changes` entries

- Write each entry as one top-level `-` bullet on one physical line.
- Use one short sentence. A second sentence is allowed only for
  essential compatibility or migration information.
- Keep the bullet text at or below 35 words and 200 characters.
- Describe shipped behavior in user-facing terms, not implementation work or
  agent process.
- Do not use continuation paragraphs, sub-bullets, implementation details,
  test summaries, rationale, or agent-process history. Put supporting detail
  in the appropriate user documentation.
- State what changed. Mention what did not change only when it is an important
  compatibility guarantee or other critical user information.
- Do not put a literal `{{` or `}}` inside a bullet; `Changes` is a
  `Text::Template` document.

Good: `- Reject undefined field names instead of silently ignoring them.`

Exceptional second sentence: `- Rename foo() to bar(). The old name remains as a deprecated alias.`

## Comments

Comments are a middle ground: humans and agents both read them, but they live
with maintained code and must justify that cost.

- **Default: no comment.** Do not write or keep a comment that merely restates
  the code, labels an obvious operation, or adds no significant value.
- A useful comment records a non-obvious reason, hidden constraint, subtle
  invariant, necessary workaround, surprising behavior, or durable external
  contract.
- State the problem before the solution. Say what would go wrong without the
  code, then how the code prevents it. A comment that describes the mechanism
  first leaves the reader guessing why it exists.
- A comment on a workaround names what it works around: the dependency, the
  version, the bug, and the upstream ticket when there is one. The next reader
  can then tell when the workaround can go.
- Write the reason, not the investigation. Record a rejected path only when
  the deviation is critical and likely to be mistakenly reversed.
- Be as brief as the point allows. One line is usual, and two or three are
  fine when the reason genuinely needs them.
- A comment longer than five lines at 120 columns, not counting indentation,
  is long. A long comment is a code smell. Adding one, or growing an existing
  comment past that length, needs the owner's approval. A long comment written
  before AI agents worked on the project may stay. A long comment that an
  agent wrote must be shortened, however old it is. To find one, run
  `git blame` and look for an AI `Co-Authored-By` trailer on the commit that
  wrote the line.
- When a comment lists several conditions that must all hold, or several
  alternatives, put each on its own bulleted line under a short lead-in. One
  run-on sentence that joins them with commas and "and" is hard to parse.

  Before:

  ```perl
  # When the call gives no list, the table's or the connection's list starts with 'returning' or 'as_given', and the
  # database has INSERT RETURNING, use that first entry without calling _read_back(). _read_back() returns that entry
  # in this case too.
  ```

  After:

  ```perl
  # Use the first read_back entry directly, without calling _read_back(), when all of these hold:
  #   - the call gave no read_back list
  #   - the table's list, or else the connection's, starts with 'returning' or 'as_given'
  #   - the database has INSERT RETURNING
  # _read_back() would return the same entry, so this only saves the call.
  ```

  Before:

  ```perl
  # When the call gives no list, and the table's or the connection's list starts with 'returning', the entry is
  # 'returning' if the database has UPDATE RETURNING. This skips the call to _read_back().
  ```

  After:

  ```perl
  # Use 'returning' directly, without calling _read_back(), when all of these hold:
  #   - the call gave no read_back list
  #   - the table's list, or else the connection's, starts with 'returning'
  #   - the database has UPDATE RETURNING
  ```

- Each comment stands alone. Do not write "as above", "see below", or another
  reference to a separate comment. Repeating a fact from elsewhere is fine
  when it keeps the comment self-contained.
- Do not use comments as a changelog: no "added for", "removed", issue
  history, or temporary merge notes.
- Use the `Agent Note:` prefix when the context is primarily for a future
  agent.
- Use POD rather than a comment block to explain what a callable is for, how
  to call it, or its inputs and outputs. Keep implementation reasoning in a
  justified comment.

A comment may refer only to what a reader has without a git checkout:

- Files that ship in the distribution, such as other source files, POD, and
  the README.
- Public issue trackers, such as GitHub or Bitbucket issues. A link to an
  open issue the code works around is not issue history.

```perl
# Working around GitHub issue #33 until it is fixed.

# Keep this in step with the demo example in README.md.
```

Do not refer to AI/agent documents, or to documents in other repositories
such as this shared one. They do not ship, and a reader of the code neither
knows they exist nor wants to hunt down the right section. Needing such a
reference is a code smell. When the point really cannot be made without one,
give the full repository-relative path and exact section, and label an
AI/agent document as one:

```perl
# AI/agent document: AI_DOCS/2026-08-08-cache-layout.md, "Rejected shared cache".
```

Never reference an uncommitted document from maintained code.

## POD

- Every shipped `.pm` file has POD. Start from the project's `TEMPLATE.pod`
  (shared canonical copy: `~/projects/Agents/templates/TEMPLATE.pod`) and
  remove sections that do not apply.
- Describe behavior the reader cannot infer from the signature, normally in
  one or two sentences. Do not retell the module for every method.
- Put shared explanation in `DESCRIPTION` once and keep method and export
  entries short.
- Follow the template's layout. `ATTRIBUTES AND METHODS` holds attribute
  accessors and public methods. An accessor's one sentence says what it
  returns ("Returns the name of the table as a string."), and for an object
  or data structure names what it is and anything done to produce it. A role lists what a
  consuming class must write under a `REQUIRED METHODS` subheading.
- Document public methods and exports only. Private (leading-underscore)
  methods get no POD entries.
- Give a method an `Arguments` list only where its `=item` line and example
  leave something unclear: optional or named arguments, defaults, accepted
  shapes, or more than two arguments.
- In an `Arguments` list, number the ordered arguments (`=item 1.` alone, the
  argument as its own paragraph) and bullet the named ones (`=item * ...` on
  one line), as two lists with the ordered first. POD cannot mix numbers and
  bullets in one list, and neither form renders bold.
- Number `NOTES` lists: `=item 1.` alone on its line, then the note as its
  own paragraph, so notes can be named by number and do not render bold.
- When a method or argument needs more than 5 notes, or a note needs a full
  paragraph that cannot be split, the feature may need its own section. Cut
  the entry to a brief description, one line per key or option, and a link to
  that section, then move the detail there.
- Keep implementation detail out unless a caller would be surprised, such as
  an important side effect.
- POD must not reference any `.md` file or any AI/agent document, even when
  that document is committed, public, or otherwise available to the reader.
  Restate necessary behavior in the POD or omit the reference.
- `podchecker` must report zero errors and zero warnings.
- Name the language of a large code example where practical: put
  `=for highlighter language=<lang>` (for example `perl`, `sql`, `json`,
  `bash`) on its own paragraph before the verbatim block, so renderers that
  honor it (MetaCPAN, Review Helper) highlight it correctly. It applies to
  the verbatim blocks after it until the next `=for highlighter`, so set it
  again when the language changes. Leave short snippets and `C<...>` alone.

POD placement and section ordering are Perl layout rules; see
`PERL_STYLE_GUIDE.md` under "POD".

## AI task documents

`AI_DOCS/` holds durable agent context that code and commit history cannot
carry on their own. **Default: do not write one.** Write one only for:

- A significant new feature.
- An architectural change, such as process topology, schema layout, lifecycle
  contracts, or module boundaries with real design weight.
- A non-trivial refactor that changes module boundaries, public interfaces,
  or coding patterns across multiple files.

Do not write one for:

- A bug fix. If it contradicts or extends an existing AI task document or
  `ARCHITECTURE.md`, update that document in place; otherwise the commit
  message is the only record.
- Test-only work.
- Trivial cleanup such as typos, whitespace, formatting, or comment tweaks.

When warranted, record what triggered the work, the decisions made, relevant
alternatives and why they were rejected, and architectural changes. This is
the appropriate place for useful roads-not-taken context that would burden a
human-facing commit message or user document.

Name the file `AI_DOCS/<YYYY-MM-DD>-<short-slug>.md`.

A deviation from `ARCHITECTURE.md` must also be recorded as an addendum to
that document, with the deviation and its reason. This is critical decision
context, not an invitation to list every option considered.
