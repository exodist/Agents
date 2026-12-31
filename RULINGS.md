# RULINGS.md

Decisions this repository's owner has already made. A recorded ruling stands
until the owner changes it.

Read this file when a decision is in front of you, not for general context.
When new evidence — a bug report, a pull request, a user request, a changed
constraint — suggests a ruling needs revisiting, flag it for the owner rather
than acting against it. See `AGENTS.md` under "Rulings".

Newest first. Each entry gives the date, what was ruled, and enough evidence
for the next reader to judge whether the situation has changed.

---

## 2026-12-31 — Prose that a person wrote is kept

**Ruling: prose written by a person stays unless it is factually wrong or no
longer applies. A simple correction is preferred over a rewrite. New examples,
the prose they need, and documentation that fills gaps are welcome. The layout
and order may change, but the person's text is kept when it moves.**

The owner, reviewing a documentation branch of Atomic::Pipe:

> I do not like how much human authored prose is replaced with llm prose.
> Human authored prose should stay unless it is factually inaccurate, and if
> it can be corrected simply instead of rewritten that is preferred.

Most of that text had already been replaced by an earlier AI commit, so blame
on the primary branch showed it as AI-written. The original was only in the
version before that commit.

The owner named AI co-author trailers as the way to tell, and said that lines
more than a year old can probably be considered human.

The implementer, not the owner, made these choices:

- The cutoff is written as "before 2026" instead of "more than a year old", so
  that it does not move.
- Agents look at the version before an AI commit.
- Comments keep their own rules.
- The prose audit does not flag the style of a person's prose.
- Obvious typos, banned words, and forbidden references to other documents are
  still fixed, with the smallest edit.

Revisit if: AI-assisted commits without a trailer become common, so blame can
no longer tell who wrote a line.

## 2026-12-23 — Only branches keep a ledger of bugs and rulings

**Ruling: the complexity auditor uses `RULINGS.md`, the git history, and
review documents to find systems with a high maintenance burden. The primary
branch gets no separate ledger. A branch whose history may be squashed or
consolidated keeps an untracked ledger, which is discarded at merge. A resume
file for the branch may point to it.**

A permanent ledger would need upkeep in every project and would repeat
`RULINGS.md`. On a branch, squashing removes the fix commits, so the bugs they
fixed would otherwise leave no record.

Implementer choices, not owner rulings: the file name, its place at the
worktree root, its line format, and three related rulings as the prompt to
look closer.

Revisit if: the auditor misses a costly system because its bugs were
discarded with a branch ledger.

## 2026-12-14 — Analogy by reference is not used anywhere

**Ruling: no prose explains a thing by analogy to another option or method,
in any form. This covers POD, manuals, comments, `Changes` entries, and
commit messages, with no exception for brevity. Section 28 of
`DISCOURAGED_WRITING_STRUCTURES.md` lists the forms, and the prose auditor
treats every hit as a rule flag. A comparison to something every reader
knows from outside the project is still fine.**

The owner, during a DBIx::QuickORM documentation audit:

> I really hate the "x as for y" phrasing and do not want it anywhere.

Implementer choices, not owner rulings: the list of forms, the two new
example rows, and keeping the exception for a comparison every reader
already knows.

Revisit if: the owner allows a form of it in some kind of prose.

## 2026-12-14 — Terms a project defines as public are not internals vocabulary

**Ruling: a term a project defines as public, in a glossary or terminology
page or as part of its API, may be used freely in its documentation, with a
link to the definition where a reader may not know it. Section 27 of
`DISCOURAGED_WRITING_STRUCTURES.md` no longer counts such a term as
internals vocabulary. Projects with terms like these should keep a glossary
page.**

The owner, during a DBIx::QuickORM documentation audit:

> Lookup table and canon are public terms. We may need a glossary or
> terminology manual pod doc as well defining these as well as the row
> metadata module, dialect, etc. These terms can be used freely in docs, and
> where necessary we point at their definition.

This narrows the 2026-12-13 ruling on internals vocabulary, which named
"lookup table" and "canonical" as internal words.

Implementer choices, not owner rulings: the test for what makes a term
public, linking on first use in a page, and dropping "lookup table" and
"canonical" from the section's list of internal words.

Revisit if: a project's glossary grows so large that linking to it no longer
helps a new reader.

## 2026-12-13 — Four more discouraged structures from the dense-paragraph walk

**Ruling: documentation states a result where it is needed instead of
pointing at another option, drops qualifiers the reader already assumes,
says which side holds a change instead of using a vague word for the state,
and names an event plainly. These are sections 28 to 31 of
`DISCOURAGED_WRITING_STRUCTURES.md`. Two paragraphs the owner approved in
the same walk are kept there as models.**

The owner was walking rewrites of dense paragraphs. Each quote is the
owner's, as written.

On "You get a row ... marked deleted, as under 'load'":

> "As under 'load'" - I do not like this pattern.

On "the sequence owned by the column":

> "Owned by the column" is not needed, it is given, and the extra detail
> requires extra thinking.

On "If a write must not be left half done":

> I think "left half done" is my problem. I think we need to phrase around
> "done on the database, but not reflected in the ORM due to error" or
> similar.

On "the ORM does not croak because of what the read finds":

> "Because of what the read finds" - this phrasing bothers me in this
> context

The owner's own draft for that sentence was "the orm will not croak as the
result of a successful write but failed read-back, but you may be left with
a row object that is marked invalid by one or more mechanisms requiring a
refresh or other operation to fix the row".

Implementer choices, not owner rulings: the names, wording, and search hints
of sections 28 to 31, the exception for a comparison every reader already
knows, every example row the owner did not comment on, and the choice to
keep the two approved paragraphs in a section of their own.

Revisit if: stating every result in place makes entries repeat each other
at length, against the rule to keep one authoritative explanation.

## 2026-12-13 — User documentation does not lean on internals vocabulary

**Ruling: user documentation says what the reader sees, in words the reader
already knows. Words for the library's internals, such as lookup table, row
state, canonical, held rows, or an internal flag, stay out unless the section
is about that topic. This is section 27 of
`DISCOURAGED_WRITING_STRUCTURES.md`, and it is part of the reader test in
section 9.**

The owner, on a note that described how a delete with `mark_deleted` runs on
MySQL:

> Would a reader be expected to know what "mark_deleted" means? Many will not
> be versed in lookup tables or the identity lookup table, or row_state. They
> will use the defaults and will only care about these details if they hit a
> place where optimization becomes necessary or they hit and edge case and
> need to know these things to solve the edge case. Putting "mark_deleted"
> here confuses the issue for people who do not have that level of
> understanding.

`mark_deleted` is a documented argument, so the name itself may appear. The
owner agreed to these rewrites. The argument line becomes "Tells row objects
you already fetched that their row was deleted, so $row->was_deleted returns
true." The MySQL note becomes "On MySQL and Percona, mark_deleted adds a
query."

The note as first agreed also named MariaDB. That was corrected for a fact
on 2026-12-14: MariaDB supports `DELETE ... RETURNING`, so `mark_deleted`
adds no query there.

Narrowed on 2026-12-14: a term a project defines as public is not internals
vocabulary. See that day's ruling.

Implementer choices, not owner rulings: the list of internal words, the
search hints, and the two other examples in section 27.

Revisit if: a project's readers are mostly its own maintainers, where the
internal words are the shared vocabulary.

## 2026-12-13 — Sections 19 to 26 stay, with the owner's example in section 26

**Ruling: the eight discouraged structures added as sections 19 to 26 stay as
written. The "Better" example in section 26 is the paragraph the owner
praised.**

The owner was shown four rewrites of a dense paragraph about a
`multi_statements` setting. The owner took the list form for one page and
the reader-led form for another, and said of the first alternative, labelled
A:

> Agree with recommendation, howeverI also really like how A is written and
> it would make a good example of a well written documentation section. It
> might make sense in the dialect docs or somewhere else that needs that
> detail?

So that text is the "Better" example in section 26. It replaces an example
the agent wrote.

## 2026-12-13 — The prose auditor rebuilds sentences and offers alternatives

**Ruling: the prose auditor must do better than it did on the DBIx-QuickORM
`update-defaults` review. Feedback the owner gives on prose is used to adjust
the auditor's skill, the guidance, and the examples in this repository. In a
decision walk, the agent suggests alternatives until one is right, and the
accepted text trains the auditor. A pattern the owner comments on once is
fixed everywhere it appears. Each wording below that the owner asked to have
recorded is a discouraged structure.**

The owner reviewed documentation that had already passed the auditor and
left these comments. Each quote is the owner's, as written.

On a dense paragraph:

> This paragraph is terrible to read. The documentation Auditor needs to do a
> better job. When walking decisions suggest alternatives until we get
> something rigth and we can use it to train the doc auditor

On the review as a whole:

> Most of it is prose. Some of it applies to additional sections I did not
> comment on as it would be a duplicate. Read the feedback, use it to adjust
> the prose auditor ... use it to consume the feedback and adjust the skills,
> guidance, and examples in the Agents repo.

On single sentences, one comment per quote:

> "Some values a trigger sets" would be better as "Values set by some
> triggers" or "Some values set by a trigger". Add discouraged writing
> pattern for this.

> "A write without returning reads its row back"... pretty sure this is a
> discourages pattern, if not it should be, a better way: "When the dialect
> does not support returning, this is used to read back the row in the same
> request as the write, saving round trips"

> Better: "Auto is the default when not provided" this should be another
> discouraged pattern.

> "delete of it croak" better as"delete will croak" - add discouraged pattern
> "of it ACTIONs" reads weird.

> "tables that set none" Better as "Tables that do not set it"

On a `find_or_insert()` summary that read "Returns the row whose `by` fields
hold these values, inserting it when there is none.":

> better as "Create the row if it does not exist, otherwise fetch it."

On "With `debug` on, `by` names the call that made the write.", in two files:

> The second sentance in this line reads weird, but we also do not need to
> mention how the tracing works. If we must we can say "With debug enabled
> the error message will report the problematic call"

> By names the call, still awkward to read

On a note about how a MySQL delete runs:

> This might be too many implementation details for a note, justgive them
> what they need, notthe mark_deleted implementation detail.

On the page title "How a write fills in the row it returns":

> "How a row gets updated data after a write" would be better, add
> discouraged pattern

Implementer choices, not owner rulings. The owner gave the wordings above and
asked for patterns. The agent chose how to generalize them: the names,
grouping, and search hints of sections 19 to 26 of
`DISCOURAGED_WRITING_STRUCTURES.md`, the added examples in sections 1, 5, 9,
15, and 16, every "Better" example the owner did not write, and the new
auditor steps in `skills/prose-audit/SKILL.md`.

Revisit if: the owner still has to rewrite prose the auditor passed, or the
alternatives in decision walks become noise.

## 2026-12-10 — A prose auditor, with taste calls going to the owner

**Ruling: a persistent prose auditor checks each commit's prose before the
commit is made. Fixes that a rule settles are applied without asking. A taste
flag must name where a reader stumbles, and it goes to the owner at the end of
the task, grouped by pattern. The owner's rulings are logged in an ignored local
`PROSE_DECISIONS.md` and moved to `PROSE_PREFERENCES.md` when the task ends.
`PROSE_PREFERENCES.md` stays separate from
`DISCOURAGED_WRITING_STRUCTURES.md`.**

The owner kept rewriting the same kinds of prose by hand, and the agent that
wrote the text was the only one checking it. Taste calls go to the owner
because "reads naturally" is the owner's judgment, and the stumble rule keeps
them from becoming noise. The log stays local until the task ends, so shared
rules do not change mid-task. The two files stay separate because every agent
writing prose reads `DISCOURAGED_WRITING_STRUCTURES.md`, while only the
auditor needs the case-by-case entries. Entries that share a structure become
a discouraged structure, which keeps `PROSE_PREFERENCES.md` short.

Revisit if: taste flags still swamp the owner, or `PROSE_PREFERENCES.md` grows
faster than its entries can be turned into discouraged structures.

## 2026-10-23 — IPX: Processes may report at a given trace

**Ruling: a Process module may take an optional `trace` input, the `[caller]`
of the Interface method that builds it, and report the caller's mistakes
through `throw`, which dies at the trace with `croak`'s one-line form and
confesses when there is none. Internal failures still `die`. Nothing counts,
skips, or walks frames. IPX shows a role as the recommended shape, inline;
there is no template file and no warning counterpart.**

Under the style guide's rules a mistake caught inside a process is a
`confess`, which hands the user a trace where an Interface method's `croak`
gave one line; the trace is the frame in hand one hop away, passed down once,
as Test2's context does. A template file was rejected because the sync check
tracks templates and every adopting project would keep a copy in step. A
warning counterpart waits for a process that needs one. The pattern was
adopted first in DBIx-QuickORM (`Handle::BulkWrite`, `Handle::BulkInsert`).

Revisit if: a process needs to warn at the caller, or processes built inside
`init` turn out common enough that the `confess` fallback hurts.

## 2026-10-23 — IPX is opted into from a project's `AGENTS.md`

**Ruling: `IPX.md` is optional, adopted by a line in a project's `AGENTS.md`
as `DATABASES.md` is. Departures from its recommendations go in
`AGENTS_OVERRIDE.md`. There is no declaration section, no wiring-audit check,
and no `SYNC.md` entry. Agents read it before adding a module, moving logic
between modules, or writing a requested plan; in an adopting project, code
review checks new and moved modules against it.**

A mandatory or audited declaration was rejected for the reason the repository
location is optional: most projects will not adopt IPX, and a required entry
would flag every one of them.

## 2026-10-23 — IPX: where Process modules live

**Ruling: recommended layout, which projects may vary. A small process used by
one Interface class lives under it (`Foo::Thing::Proc`), with roles only it
uses under the process (`Foo::Thing::Proc::SomeRole`). A process shared by
several classes, or meant for public use, lives under `Foo::Process::`, again
with its own roles beneath it. Shared roles keep the project's usual role
location. Process modules rarely sit directly under the main namespace, so
they are not mistaken for Interface objects. A process both private to one
class and public goes under `Foo::Process::`.**

Flat naming by task was proposed and rejected: telling process modules from
Interface objects at a glance was judged worth the longer names. The
DBIx-QuickORM MVP's ad-hoc layout prompted this, and the owner intends to
bring it up to this standard.

## 2026-10-23 — `confess` over `@CARP_NOT`; validate where it adds value

**Ruling: the Perl style guide's error rules gain a third case. `die` for
errors in this code; `croak` when the immediate caller used it wrong;
`confess` when the misuse happened further up, with stack levels between the
mistake and the check. Managing `@CARP_NOT` to aim `croak` is strongly
discouraged, not banned. The same section states when to validate arguments:
where a wrong value would produce a wrong result rather than an error, or
where the error would surface far from the mistake. Input that simply dies
when wrong — a missing method, say — needs no check. IPX refers to this rather
than restating it.**

A full trace always contains the frame that erred; `@CARP_NOT` guesses which
frame to blame, skips the rest, and confuses when it guesses wrong. The
DBIx-QuickORM MVP's `@CARP_NOT` use prompted the change, and the owner intends
to remove it there. It is not banned outright because a good use may exist,
though none is known.

Revisit if: a concrete case appears where `confess` output is worse than an
aimed `croak`.

## 2026-10-23 — IPX: Process modules use Interface objects through methods

**Ruling: a Process module never reads or writes an Interface object's slots;
the Interface object provides the accessors and mutators the process needs.
Distribution-internal `_methods` may be called across classes in the same
distribution — except where a process or its component roles are meant for
third-party use, where every method a role requires is public. A role
describes a Process module's inputs only when unrelated types can stand in;
one class and its subclasses need none. Loading runs one way: an Interface
module that delegates loads the Process module; the Process module takes
instances through `new`. A Process module may also be a public, documented
entry point in its own right, with no Interface method calling it.**

Requiring public methods for all in-distribution collaboration was rejected:
each would become a compatibility promise. The third-party exception exists so
an extension never has to define an underscore method to fit.

**Ruling: IPX recommends two Process forms as guides, not rules — depart
where a case does not fit. A task takes its inputs at construction, keeps
scratch state in its own slots, exposes one domain-verb entry method, and is
discarded. An accumulator takes optional seed values, is fed through
`add`-style methods, and its result method never consumes state, so more
values can be added and the result read again. An Interface object may be an
immutable value whose refining methods return copies; building one by
refinement is not Process aggregation.**

A hard contract was rejected so exceptions are not fought. `Digest::SHA`,
whose result methods reset the object, is the accumulator counterexample. The
value-object case was settled against `DBIx::QuickORM::Handle`: every
refinement is a query the caller can use, while an accumulator's intermediate
state is meaningful only to the process. A separate builder Process for such
objects was rejected as splitting the main interface for no gain over
immutability.

## 2026-10-23 — IPX: when work becomes a Process module

**Ruling: a method on the Interface object is the default. Work becomes a
Process module when either holds: (1) it spans several subs sharing
significant process-specific state — state that would otherwise sit in scratch
slots on the Interface object or be threaded through every helper; or (2) it
mutates objects in more than one ownership tree. A tree is an object and what
it contains, at any depth; a reference such as a foreign key does not make a
parent, and a link row belongs to the side that owns the relationship's API.**

Size and replaceability were proposed as triggers and rejected: a long
stateless algorithm splits into private methods or Utility functions, and
replaceability is speculative. Rule 2 follows the domain-driven-design
aggregate boundary — a cross-tree mutation has no natural owner. It will
produce some very small Process modules; that is accepted over picking an
arbitrary owner.

Revisit if: rule 2 produces Process modules reviewers consistently judge
pointless, or the ownership-tree test proves ambiguous in practice.

## 2026-10-23 — IPX: Interface and Process, with X left undefined

**Ruling: the optional methodology is named IPX — Interface and Process, then
X for whatever a project builds on top. It covers Utility, Interface,
Utiliface, and Process modules only. Presentation layers — CLI, web, TUI —
are the X; their structure is out of scope.**

"Interface/Process" with no acronym was weighed and rejected. Collision with
Novell's IPX protocol was judged irrelevant: the protocol is obsolete, and the
term is used only inside these agent documents.

The first draft named UX as a third, optional focus without defining it. No
adopting project needed one, and web projects already bring a framework with
its own structure. A reserved empty section was rejected because agents fill
gaps with invented rules; adding a defined layer later is cheap, withdrawing
one projects built against is not.

Revisit if: several adopting projects grow presentation layers with a shared
shape worth codifying.

## 2026-09-23 — Every test run is memory-capped by default

**Ruling: `agent-test-lock` runs every command in a systemd user scope with
`MemoryMax=75%` and swap off. Projects override with `--memory-max` or
`--no-memory-cap` in their test instructions; database suites get the same
default. Without user systemd the run proceeds uncapped with a warning.
Agents cap other memory-heavy commands the same way.**

This replaces the earlier guidance against "an arbitrary memory cap". The
shared lock stops suites stacking, but every OOM kill on the primary machine
between April and August 2026 was a single runaway process (80–118 GiB), which
the lock does not prevent; one of them coincided with filesystem checksum
errors. 75% was chosen over 50% for suite headroom. Database suites were not
exempted because they are the heaviest runs; their tmpfs usage is handled by a
measured per-project cap instead.

Revisit if: capped runs routinely hit the cap for legitimate suites, or agents
run mostly where user systemd is unavailable and the cap silently never
applies.

## 2026-08-15 — Sync-worthy changes are found by path, plus a ledger

**Ruling: a project detects pending syncs with one `git log` over the
artifacts it copies — `AI_AND_LLM_POLICY.md`, `templates/`, `agent_scripts/`
— and over `SYNC.md`, this repository's ledger of changes that require action
in an adopting project. A change requiring project action writes its `SYNC.md`
entry in the same commit.**

Projects reference these rules rather than copying them, so most commits here
need no project action at all; reporting every commit would bury the few that
matter. The path filter alone catches copied artifacts but misses a rule
change that requires a new ruling or a new project practice — hence the
ledger. A commit trailer was considered and rejected: a forgotten trailer is
invisible and cannot be fixed after the fact, while a missing ledger entry can
be added in a later commit and every project that has not yet synced past it
still sees it. A ledger entry also carries the instructions to show the user;
a subject line does not.

Revisit if: the ledger goes unwritten often enough that projects miss required
actions, or the path filter starts reporting mostly noise.

## 2026-08-15 — The synced commit is recorded in the bootstrap stanza

**Ruling: an adopting project records `- Last synced: <sha> (<date>)` in the
bootstrap stanza of its `AGENTS.md`, and `audit-project-wiring` reports a
missing or unparseable line.**

The stanza is the block an agent reads before anything else and already names
the repository and its location, so sync state belongs beside them and needs
no extra file read to resolve. It is the one line of otherwise verbatim
boilerplate that changes per project and per sync. The advisory finding is
deliberate: every project adopted before this rule lacks the line, and that is
accurate rather than noisy.

Revisit if: keeping a machine-updated line inside a hand-written file causes
merge friction, in which case the ledger in `AGENTS_OVERRIDE.md` is the
alternative that was weighed.

## 2026-08-15 — No named location for a project-local checkout

**Ruling: shared guidance does not name a path for a checkout kept inside a
project. The sandbox picks one and records it in `AGENTS_OVERRIDE.md`; the
only requirement is that the chosen path is ignored by git and excluded from
the distribution.**

A single recommended dot-prefixed path was considered and rejected. A named
path settles the ignore line and the packaging exclusion once, but every
sandbox that cannot use it goes back to choosing anyway, and the shared
requirement — ignore it, do not ship it — covers the real risk without
standardizing something no two sandboxes need to agree on.

Revisit if: project-local checkouts become common enough that the same path is
being re-derived, or one is found committed or shipped in a tarball.

## 2026-08-15 — The repository location is an optional declaration

**Ruling: a project pins a non-default Agents location in an optional
`## Agents repository location` section of `AGENTS_OVERRIDE.md`. It is not a
sixth mandatory declaration, and its absence means the default location.**

The five mandatory declarations exist because there is no right answer for all
projects. The location does have one: `~/projects/Agents` is correct for
nearly every project, and a mandatory sixth entry would fail
`audit-project-wiring` in every project already adopted, to answer a question
with a good default.

Revisit if: enough projects keep the checkout elsewhere that the default stops
being the common case.

## 2026-08-15 — Shared documents keep writing the literal default path

**Ruling: `~/projects/Agents/...` stays written out in every shared document.
A project that keeps its checkout elsewhere is covered by one substitution
rule, stated in the bootstrap stanza and in `AGENTS.md`.**

Roughly forty references across the shared guides, skills, and templates name
the repository by absolute path so that tools and procedures work from any
project with nothing installed. Replacing them with a placeholder token was
considered and rejected: it would cost every runnable command its
copy-and-paste property and change the testing command in every consuming
project's `AGENTS.md`, to serve checkouts that are not at the default
location.

Revisit if: non-default locations become the common case rather than the
sandbox exception, or agents are observed following a literal path after a
project declared a different one.
