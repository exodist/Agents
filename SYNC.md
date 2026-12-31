# SYNC.md

Changes here that require an adopting project to do something. A project
compares this file against the commit it last synced with and acts on
whatever is newer.

Most changes in this repository need no entry. Projects reference these rules
rather than copying them, so a reworded rule reaches every project the moment
it lands. An entry is warranted when a project must **do** something: re-copy
a file it holds, change one of its own documents, answer a new declaration, or
make a ruling.

Newest first. Each entry gives the date, what changed, and the exact action a
project takes. A change requiring project action writes its entry in the same
commit — see `REPO_RULES.md`.

Reading it as an agent: `git diff <last-synced-sha>..HEAD -- SYNC.md` in this
repository yields exactly the entries added since that project last synced.
Present those actions to the user; do not apply them unasked.

---

## 2026-12-10 — Prose auditor and its local log

**Action: add `/PROSE_DECISIONS.md` to the project's `.gitignore`, under
"Agent working state".**

A persistent prose auditor now checks the prose in each commit, as
`skills/prose-audit/SKILL.md` describes. The owner's rulings on its taste
calls are logged in `PROSE_DECISIONS.md` at the project root, which is never
committed. The `\.md$` exclusion in `dist.ini` already keeps the log out of a
distribution.

## 2026-12-01 — Code-first POD template

**Action: re-copy `templates/TEMPLATE.pod` to the project's `TEMPLATE.pod`,
keeping any project-specific lines the project added. Move existing POD to
the new layout on the next documentation work in each file, not all at once.**

The template now leads with code. `ATTRIBUTES AND METHODS` replaces the
separate `ATTRIBUTES`, `PUBLIC METHODS`, and `PRIVATE METHODS` sections, and
private methods get no POD entries. A role lists what a consuming class must
write under `REQUIRED METHODS`. Methods get at most three `=item` forms, an
`Arguments` list only where the example leaves something unclear, and
numbered `NOTES`. `DOCUMENTATION.md` adds "lead with code" for all
documentation. `PERL_STYLE_GUIDE.md` and the checklist name the new sections.
An accessor's sentence says what it returns, and `Arguments` lists number the
ordered arguments and bullet the named ones.

## 2026-12-01 — Discouraged writing structures

**Action: on the next documentation work, check the AI-written prose it touches
against `DISCOURAGED_WRITING_STRUCTURES.md` and rewrite what it finds.**

A new shared document lists sentence and layout structures the owner keeps
asking to have rewritten (a condition as the subject, possessive method
references, method names without parentheses, telegraphic fragments,
colon-packing, and more), each with fixes and a way to search for it. They
are discouraged, not banned: keeping one needs a reason, given in the report.

## 2026-11-29 — AI/LLM policy: judging contributions

**Action: re-copy `AI_AND_LLM_POLICY.md`.**

The policy gains a section, "AI-assisted code, and judging contributions", and two TL;DR lines:
projects under it contain AI-assisted code, AI-assisted work meets the same bar as human work
without a promise of being bug free, low-effort work is rejected whatever produced it while AI
involvement alone never is, and tickets and pull requests are not the place to debate AI use.

## 2026-11-25 — `gap` and `gaps` are banned words

**Action: re-copy `agent_scripts/audit-banned-words`, run it, and reword each
new hit.**

`gap` and `gaps` join the banned terminology: write `caveat`, `limitation`,
or `missing case` instead (`PERL_STYLE_GUIDE.md`, "Terminology"). A line using
a standard fixed term, such as a daylight saving time gap, takes the
`banned-words-ok` marker.

## 2026-09-23 — Test runs are memory-capped

**Action, database projects only: measure the suite's peak memory and state
its cap in the project's test instructions.**

`agent-test-lock` now runs every command under a memory cap of 75% of RAM
with swap off. A project that opts into `DATABASES.md` keeps temporary
database files on tmpfs, and those pages count against the cap. A capped
suite run now reports its memory peak at the end: take it from one full run
(with `--memory-max 100%` if the default cap kills it), then add
`--memory-max SIZE` (peak plus headroom) to the project's `agent-test-lock`
commands, or `--no-memory-cap` with the reason. Other projects need no action.

## 2026-08-15 — Record the commit you last synced with

**Action: add a `Last synced` line to the bootstrap stanza in the project's
`AGENTS.md`, and check for pending syncs at the start of every session.**

The stanza gains a bullet beside the repository and location:

    - Last synced: <40-character commit sha> (YYYY-MM-DD)

Use the commit this sync brings the project up to. `audit-project-wiring`
reports a missing or unparseable line as `WIR108`.

The session-start check and the procedure for applying a pending sync are in
`AGENTS.md` under "Staying in sync"; `skills/perl-project-align/SKILL.md` has
the short form. A project adopting this repository for the first time records
the current commit and has nothing to apply.

## 2026-08-15 — The AI/LLM policy is rewritten, and is now Markdown

**Action: delete `AI_AND_LLM_POLICY.txt`, copy `AI_AND_LLM_POLICY.md` from
this repository, and let the distribution ship it.**

The policy was rewritten end to end and changed filename. A distribution
excludes every internal `.md`, so this one is gathered back by name — add to
`dist.ini`, after the `t/` re-gather block:

    [GatherFile]
    filename = AI_AND_LLM_POLICY.md

Then confirm the built tarball contains it. Check `MANIFEST.SKIP` too if the
project keeps `.md` patterns there.

What changed in substance, beyond the rewrite:

- **Two goals, stated as two.** The humans who maintain the code later must be
  able to understand it, and the burden that externally submitted AI/LLM work
  places on the core maintainers has to stay manageable. The policy manages
  that burden rather than certifying a repository-wide standard, so core
  maintainers are not bound by it and a maintainer who works differently is
  not being a hypocrite.
- **Bot and AI accounts stay out of tickets and pull requests.** Two narrow
  exceptions: a complete, clearly labeled initial bug report — welcome, and
  especially for security issues — and a restricted-availability model
  answering on a security ticket when a human directly asks it to. The rule
  restricts who takes part, not what wrote the code; a human may submit
  AI-assisted work and then does the discussing themselves.
- **Noting AI use no longer points at bot usernames.** Notes go in the commit
  message, pull request description, or ticket, and exist to give maintainers
  a rough, unmeasured sense of how much incoming work is AI generated. The
  thresholds for what does and does not need noting are unchanged, as is the
  rule against using any of it to attack a contributor.
- **Trust is stated as a path.** Contributors who prove they will stick around
  get more leeway, up to becoming core maintainers, revocable if their work
  becomes unmaintainable.
- **Training on the code is permitted.** A new section grants permission to
  use the project's source and documentation as AI/LLM training data, on top
  of whatever its license already allows, excluding bundled third-party code.
  A project that does not want to grant this must declare its own policy.

A project that declares its own policy in `AGENTS_OVERRIDE.md` keeps that one,
but should decide whether it wants these positions.

## 2026-08-15 — The Agents checkout location is a project choice

**Action: replace the bootstrap stanza in the project's `AGENTS.md` with the
current one from `templates/AGENTS.md`.**

The old stanza told the agent to clone the repository on its own initiative
and assumed `~/projects/Agents`. The current one resolves a declared location
first, and stops to ask the user rather than cloning. A project whose checkout
is not at `~/projects/Agents` also adds the optional "Agents repository
location" section to `AGENTS_OVERRIDE.md` and rewrites the absolute paths it
spells out for itself, the `agent-test-lock` command most often.
