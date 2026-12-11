# DISCOURAGED_WRITING_STRUCTURES.md

Sentence and layout structures the owner repeatedly asks to have rewritten.
They apply to all prose: POD, Markdown, code comments, `Changes` entries,
commit messages, and error messages. Read this with `DOCUMENTATION.md`
before writing or editing any of them.

These are discouraged, not banned. Keep one only when there is a reason:

- it quotes something else that uses the structure,
- it is a common phrase or term of art, or
- it really does read more naturally than the rewrite.

Most of the time none of those holds. When you keep one, name the reason in
your report to the owner. Put no marker in the text itself.

Each section shows the structure, a fix, and a way to search for it.

---

## 1. A condition as the subject

The subject names a condition, and the verb names what follows from it. The
reader has to unpack the condition before learning what happens.

| Discouraged | Better |
|---|---|
| A NULL value matches no rows. | If the field is NULL, the handle finds no rows. |
| An unknown argument croaks. | Croaks if given an unknown argument. |
| A class that cannot be loaded croaks. | Croaks if the class cannot be loaded. |
| A call without arguments returns the kept one. | With no arguments it returns the kept one. |
| An error in a forked child is thrown on reading. | If the forked child fails, reading the results throws the error. |
| The first type that claims a field wins. | When several types claim a field, the first one is used. |

Lead with the condition (`If`, `When`, `With`, `Unless`) or name the real
actor. Leave a sentence alone when its subject really is what acts: "The
block commits when it returns."

Search: sentences that start `A `, `An `, `Each `, `Every `, or `No ` and
end in an outcome verb such as `croaks`, `dies`, `returns`, `matches`,
`wins`, `fails`, or `is thrown`.

## 2. Possessive method references

Naming a method through its owner ("its", "the handle's") hides that it is a
method and makes the reader work out the call.

| Discouraged | Better |
|---|---|
| Call its `C<clear>` to query again. | Call `C<clear()>` to run the query again. |
| The ORM's `C<clear_cache>` clears that. | `C<clear_cache()>` on the ORM clears that. |

Name the method directly. Use the full call, such as `C<< $h->clear >>`,
only when which object it is called on matters.

Search: `its C<`, `'s C<`, and their Markdown forms such as `` its ` ``.

## 3. Method and function names without parentheses

In prose, write a method or function name with parentheses, `C<clear()>`
or `` `clear()` ``, so it is obvious it is something you call. Code examples
and full calls (`C<< $h->clear >>`) are unchanged.

Search: `C<word>` where `word` is a known method or function name.

## 4. Clipped verbs and dropped objects

A noun used as a verb, or a verb missing its object, to save a word or two.

| Discouraged | Better |
|---|---|
| to query again | to run the query again |
| keeps the rows until `C<clear>` | keeps the rows until you call `C<clear()>` |
| scan again after changing tables | run the scan again after changing tables |
| A branch's details is the branch cut short, so only raw counts. | A branch's details column holds a shortened branch name, so a branch match looks only at raw. |

Spell the action out.

Headings clip the same way. A heading cut down to part of a sentence, with
its subject or object dropped, leaves the reader guessing what it covers.
Name the topic as a noun phrase instead.

| Discouraged | Better |
|---|---|
| WHERE THE DATABASE CANNOT | DATABASES WITHOUT ASYNC SUPPORT |
| WHICH ONE | WHICH MARKER TO USE |
| SINGLE AND MULTI | SINGLE-ROW AND MULTI-ROW HANDLES |

Search: `to query`, `to scan`, `until C<`, `after C<`, and similar verbs
made from nouns. For headings, look for ones that end in a verb or a
determiner, or that would not make sense read alone in a table of contents.

## 5. Telegraphic fragments

Fragments that drop the subject or verb and chain alternatives with `else`
or `when`, as in a terse code comment.

| Discouraged | Better |
|---|---|
| A Debug object when new got `C<< debug => 1 >>`, else undef. | This returns undef unless you passed `C<< debug => 1 >>` to `C<new()>`. When you did, it returns a `L<...::Debug>` object. |
| by primary key, undef when there is none | undef is returned when no row with the primary key exists |

Write whole sentences with a subject and a verb.

Search: `, else `, `else undef`, and lines that begin with a noun phrase and
contain no verb.

## 6. Colon-packing

One colon used to cram several clauses or facts into a single sentence.

| Discouraged | Better |
|---|---|
| Row data is a hashref: a missing key was not fetched, an undef value is NULL. | Row data is a plain hashref of field names to values. A field the query did not fetch has no key. A field that is NULL has its key, with an undef value. |
| writes only while views still holds what $post read, else returns undef | Writes only if the fields being changed still match what we last fetched. |

Split the clauses into sentences. A colon that introduces a list or an
example is fine.

Search: lines with a colon followed by two or more comma-separated clauses.

## 7. Vague stand-in subjects

A sentence opens with `One`, `It`, `This`, or `That` and no clear referent,
usually in a list item read on its own.

| Discouraged | Better |
|---|---|
| One lasts until dropped. | A temporary view lasts until dropped. |

Name the subject, especially at the start of a list item or NOTE.

Search: list items and paragraphs that start with `One `, `It `, `This `, or
`That `.

## 8. Abstract summaries in place of plain meaning

A compact, abstract phrase where a plain statement of what it does or means
would be clearer.

| Discouraged | Better |
|---|---|
| Each column carries what its spec gave it: a type to inflate through, and foreign keys to follow. | Has all the metadata needed for fields and foreign keys to work. |

Say what the thing does for the reader, in their terms.

Search: by reading. Watch for sentences that need a second pass.

## 9. Repetition and over-explanation

The general rule is in `DOCUMENTATION.md`. These are the forms it most often
takes:

- NOTES or paragraphs that restate text just above them.
- Internal mechanics the reader does not need, such as how an object is
  blessed or which private field holds what.
- A long inline list where a link to the page that already lists it would do.
- More notes than the reader needs. Keep the ones that change what they do.

Search: by reading. Compare each NOTE with the section text above it.

## 10. Grouped entries in examples

Code examples put several hash entries, or a call's options and its block,
on one line. One entry per line is easier to read and to change.

```perl
# Discouraged
->fields({user_id => 'user_id', posts => [count => '*'], views => [sum => 'views']})

my $views = $orm->txn(retry => 3, sub {
    ...
});

# Better
->fields({
    user_id => 'user_id',
    posts   => [count => '*'],
    views   => [sum   => 'views'],
})

my $views = $orm->txn(
    retry => 3,
    sub {
        ...
    },
);
```

A short hash or call that fits comfortably on one line, such as
`{name => 'Ann'}`, stays on one line.

Search: example lines holding three or more `=>` pairs, and calls that give
options and a block on the same line.

## 11. A state described as an ability

A passive store (a cache, a map, a scan result, a type) is given an ability
verb such as give, answer, hold, or see, to say whether something is there.
Say whether it is there instead.

| Discouraged | Better |
|---|---|
| reading the database when the cache cannot give it | reading the database when the row is not in the cache |
| still works if the row cache can answer it | still works if the row is in the row cache |
| what the code declares that a scan cannot see | what the code declares that a scan does not find |

A real actor that knows, decides, or detects something is fine: "The ORM
cannot tell which rows changed" reads naturally.

Search: `cannot give`, `can answer`, `cannot hold`, `cannot see`, `can
provide`, and similar verbs after a noun for a store.

## 12. Listing every operation where a general statement would do

A sentence names each method or case one by one when the reader only needs
the rule they share. The list makes the sentence long and hides the point.

| Discouraged | Better |
|---|---|
| A non-blocking writer queues what the pipe cannot take yet. The next write_burst(), write_message(), or flush() sends more, and destroying the writer blocks until everything is sent. | A non-blocking writer uses a queue. Later writes and `C<flush()>` send what is queued. Destroying the writer blocks until the queue is sent. |

State the rule, then give one sentence per consequence. Name individual
methods only when they differ from each other.

Search: sentences that list three or more method names joined by `or` or
`and`, followed by a single shared verb.

## 13. Several outcomes folded into one sentence

One sentence carries alternatives that depend on a choice the reader makes,
often as "to A as X and from B as Y". The reader has to untangle which
outcome goes with which choice.

| Discouraged | Better |
|---|---|
| The reader reports it once, to `C<read_message()>` as a croak and from `C<get_line_burst_or_data()>` as `C<('error', \%info)>`, and keeps reading. | What the reader sees depends on how it reads. If you use `C<read_message()>`, it croaks once, and you can catch that with `C<eval>`. If you use `C<get_line_burst_or_data()>`, it returns `C<('error', \%info)>`. |

Say that the outcome depends on a choice, then give each choice its own
`If` sentence or list item.

Search: `, to C<` and `as a croak and`, and sentences with two or more
`as` clauses after a list of methods.

## 14. Stacked qualifiers instead of a verb

A noun is followed by a row of comma-separated qualifiers with no verb, so
the reader has to work out how each one applies.

| Discouraged | Better |
|---|---|
| On a plain pipe a burst is its raw bytes, at most `C<PIPE_BUF>`, with no header. | When you use a plain pipe instead of mixed data mode, a burst is sent as raw bytes with no header, and it may not be longer than `C<PIPE_BUF>`. |
| Returns the timeout, or undef when none is set (the default). Given a value, sets it first; undef turns it off. | Returns the timeout, or undef when none is set. When given a value, it sets the timeout. When given undef, it turns the timeout off. |

Give each qualifier a verb, and lead with the condition when there is one
(section 1).

Search: `is its`, `, at most`, `, with no`, `Given a value,`, and a noun
followed by two or more comma-separated phrases with no verb.

## 15. Code described as a person

A method, argument, option, or field is the subject of a verb a person would
do, such as give, hand, ask for, pick, or take care of. The reader has to
translate the story back into what the code returns or what they set.

| Discouraged | Better |
|---|---|
| `C<TO_JSON()>` gives the fields a row holds. A typed field gives what `C<TO_JSON()>` on its type returns. | `C<TO_JSON()>` returns a hashref of all fields and their values. Values are the raw values from the database, except for typed fields whose type defines its own `C<TO_JSON()>`. |
| unless `C<row_class()>`, `C<data_only()>`, or `C<bare()>` on the handle asks for another | unless `C<row_class()>`, `C<data_only()>`, or `C<bare()>` are set on the handle |
| The ORM's lookup argument picks another. | You can use the lookup argument on the ORM to pick another. |
| A condition that a machine or branch matches one of the texts as `$match` (not 'exact') says, ignoring case. | Returns a condition that matches a machine or branch against any of the texts in the `$match` mode (any mode but 'exact'), ignoring case. |

Say what a method returns or does, with plain verbs such as returns,
converts, croaks, or calls. Say what the reader sets or passes, with "you"
when that reads naturally. A real actor that decides or acts at run time,
such as the database or the ORM, is fine (section 1).

Search: `gives`, `hands`, `asks for`, `picks`, `takes care of`, `says`, and
`goes in` after a method name, an argument, an option, or a field.

## 16. A relative clause without `that`

A relative clause drops `that`, so the noun before it reads at first as a
verb, or as the subject of the clause's verb. The reader has to go back when
the real verb arrives.

| Discouraged | Better |
|---|---|
| Fixes a writing rule settles are applied without asking. | Fixes that a writing rule settles are applied without asking. |
| Calls the handler makes are logged. | Calls that the handler makes are logged. |

Keep `that` when the noun could be read as a verb, or when the clause is
more than a few words long. A short clause that cannot be misread is fine:
"the rows you fetched".

Search: a sentence that starts with a plural noun followed directly by `a`,
`an`, `the`, or a name, such as `Fixes a `, `Calls the `, or `Checks the `.

## 17. A possessive in place of a subject and verb

A sentence hands an action to someone through a possessive, such as "is the
auditor's to check", and often attaches its source with a loose `under` or
`per`.
The reader has to work out who does what, and what the tail belongs to.

| Discouraged | Better |
|---|---|
| How the prose reads is the auditor's to check, under `skills/prose-audit/SKILL.md`. | The auditor in `skills/prose-audit/SKILL.md` checks how the prose reads. |
| Closing the handle is the caller's to do. | The caller closes the handle. |

Make whoever acts the subject, then give the verb and what it acts on.

Search: `'s to `, `is theirs to`, `is ours to`, and a closing `, under` or
`, per` that does not introduce a section name.

## 18. A side effect presented as the behavior

The text says what happens under one condition, in a way that reads as if
the code checks for that condition and acts differently. In fact the code
does the same thing on every database, and the condition only changes its
result.
The reader then looks for a check that is not there, or thinks the option
is skipped on that database.

| Discouraged | Better |
|---|---|
| On a database with RETURNING, the update already returned them, so `C<load>` makes no query. | On a database with RETURNING, `C<load>` is effectively a no-op, since no additional query is needed to fetch the fields. |

Say what the option or method always does. Then name the case where that
turns out to do nothing, with "effectively" or "in practice". Do not say it
"does nothing on" or "makes no query on" a database, as if the database
were tested.

Search: `makes no query`, `does nothing on`, and `On a database with`
followed by what the code does, without `effectively` or `in practice`.
