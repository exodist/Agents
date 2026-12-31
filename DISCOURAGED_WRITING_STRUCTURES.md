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

These rules are for prose you write. They are not a reason to rewrite prose
that a person wrote. See "Keep prose that a person wrote" in
`DOCUMENTATION.md`.

Each section shows the structure, a fix, and a way to search for it. The
searches find the common forms only. A structure also turns up in the middle
of a sentence and behind other words, so read each sentence against the
sections as well.

A fix changes the structure of the sentence. Swapping a word and keeping the
same subject and verb order leaves the problem in place. After a rewrite,
check the new sentence against every section again.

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
| On MySQL, a write without `C<RETURNING>` reads its row back in the same round trip. | When the dialect does not support `C<RETURNING>`, this is used to read back the row in the same request as the write, saving round trips. |
| With `C<'auto'>` a failed check is quiet. | If the check fails under `C<'auto'>`, there is no warning. |

Lead with the condition (`If`, `When`, `With`, `Unless`) or name the real
actor. Leave a sentence alone when its subject really is what acts: "The
block commits when it returns."

The condition often hides in a qualifier on the subject, such as `without`,
`with`, `that`, `failed`, or `later`. The subject can also sit behind an
opening phrase such as "On MySQL,". Both forms get the same fix.

Search: sentences that start `A `, `An `, `Each `, `Every `, or `No ` and
end in an outcome verb such as `croaks`, `dies`, `returns`, `matches`,
`wins`, `fails`, or `is thrown`. Then look for the same shape after an
opening phrase, and for subjects that hold `without`, `with`, or `that`.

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
| Optional. Whether cached rows are kept. | Optional. When true, cached rows are kept until you call `C<clear_cache()>`. |

Write whole sentences with a subject and a verb. A description that opens
with `Whether` is a fragment too. Say what a true value does.

Search: `, else `, `else undef`, descriptions that start with `Whether`, and
lines that begin with a noun phrase and contain no verb.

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

Name the subject, especially at the start of a list item or NOTE. Section 23
covers `none`, `one`, and `another` later in a sentence.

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

Test each note and each sentence of mechanism with one question. Would the
reader write different code, expect a different result, or pay a different
cost because of it? If not, cut it. If so, state the result or the cost, not
the steps the code takes to get there. State it in words the reader already
knows, or in terms the project defines as public (section 27). A note that
only a reader who knows the internals can follow fails the test. Apply the
same test to single words. A qualifier that the reader already assumes fails
it (section 29).

| Discouraged | Better |
|---|---|
| On MySQL `C<mark_deleted>` first selects the keys `C<FOR UPDATE>`, then deletes the rows with those keys, so the rows it deletes are the rows it marks. | On MySQL and Percona, `C<mark_deleted>` adds a query. |
| With `C<debug>` on, `C<by>` names the call that made the write. | With debug enabled the error message will report the problematic call. |
| With `C<'auto'>` a failed check is quiet, and the reason is kept for the ORM's warning. | If the check fails under `C<'auto'>`, the connection does not warn. |

Search: by reading. Compare each NOTE with the section text above it. In
user documentation, also look for `first` followed by `then` around SQL
statements, for private names, and for `is kept for`, `is recorded so`, and
`internally`.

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

Search: `gives`, `hands`, `asks for`, `picks`, `takes care of`, `says`,
`names`, `learns`, `wins`, `answers`, and `goes in` after a method name, an
argument, an option, or a field. Section 20 covers an operation, such as a
write, used the same way.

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
"the rows you fetched". When the clause ends on its verb, adding `that` is
not enough. Section 19 has the fix.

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

## 19. A relative clause that ends on its verb

A noun is followed by a second noun and a verb, and the phrase stops on that
verb, as in "values a trigger sets". The reader holds two nouns before
learning how they relate. A word such as `some` or `any` in front makes it
worse, because the reader cannot tell which noun it counts.

| Discouraged | Better |
|---|---|
| for some values a trigger sets | for values set by some triggers |
| the fields the row held | the fields already in the row |
| the keys the database generated | the keys generated by the database |
| what the transaction read, wrote, and deleted | the rows read, written, or deleted in the transaction |

Put the verb next to the noun it describes, as a participle followed by
`by`, `in`, or `from`. Or replace the clause with a plain phrase for the
state. A short clause with "you" as its subject is fine: "the rows you
fetched".

Search: `a`, `an`, `the`, `its`, or a name, then a noun, then a verb that
ends the phrase, such as `sets.`, `holds,`, `held.`, `stored.`, `returns,`,
`wrote.`, or `gives.`. Also search for `what the` and `what a`.

## 20. An operation as the actor

An operation, such as a write, a read, an insert, or a call, is the subject
of a verb for work that the library does around it. An operation does not
read, fill, pick, or learn anything. The reader also cares about their row or
their result, not about the operation.

| Discouraged | Better |
|---|---|
| A write without `C<RETURNING>` reads its row back in the same round trip. | When the dialect does not support `C<RETURNING>`, this is used to read back the row in the same request as the write, saving round trips. |
| How a write fills in the row it returns | How a row gets updated data after a write |
| The write uses the first entry in the list that applies. | After a write, the ORM uses the first entry in the list that applies. |
| A write reads nothing back under `C<'as_given'>`. | With `C<'as_given'>`, the row is not read back after a write. |

Make the row, the result, the ORM, or the reader the subject. Move the
operation into a phrase such as "after a write" or "when you insert a row".
An operation as the subject is fine for what really happens to it: "The
insert fails" and "The write commits" read naturally.

Search: `a write`, `the write`, `an insert`, `an update`, `a read`, or
`a find()` followed by `reads`, `fills`, `picks`, `uses`, `takes`, `learns`,
`sends`, `hits`, or `knows`.

## 21. Mechanism before purpose

The text for an option, a method, a section, or a page opens with how the
code works. The reader came to learn what the thing is for and when it
applies, and has to work that out from the steps.

| Discouraged | Better |
|---|---|
| Returns the row whose `C<by>` fields hold these values, inserting it when there is none. | Create the row if it does not exist, otherwise fetch it. |
| On MySQL, Percona and MariaDB, a write without `C<RETURNING>` reads its row back in the same round trip. The write and a `C<SELECT ... FOR UPDATE>` by its key go to the server as one multi-statement batch. | When the dialect does not support `C<RETURNING>`, this is used to read back the row in the same request as the write, saving round trips. |
| ReadBack - How a write fills in the row it returns | ReadBack - How a row gets updated data after a write |
| Optional. Passed to the lookup table as `C<retain>`. | Optional. When true, cached rows are kept until you call `C<clear_cache()>`. |

Open with what the thing is for, in the reader's terms. Then say when it
applies, and what the reader can choose. Mechanism comes last, and only the
part that passes the test in section 9. A manual page can hold the rest.

A title or heading follows the same rule. It names what the reader gets or
wants to do, not the step the code takes.

A related form puts half of the behavior in a trailing clause that starts
with an `-ing` word, such as ", inserting it when there is none". Give each
outcome its own clause with its own verb.

Search: read the first sentence under each `=head`, each `=item`, and each
`NAME` line. Flag it when it names SQL statements, internal steps, or where
a value is passed on, before it says what the thing is for. Also search for
`, inserting`, `, returning`, `, leaving`, and `, falling back`.

## 22. A default stated indirectly

The default is described as a behavior, or as what happens when something is
missing, without the word "default". The reader has to turn the sentence
around to find the default.

| Discouraged | Better |
|---|---|
| If you do not give it, the ORM works as with `C<'auto'>`. | `C<'auto'>` is the default when not provided. |
| It is `C<'auto'>` when none was given. | The default is `C<'auto'>`. |
| Returns the time zone, `C<UTC>` unless another was given. | Returns the time zone. The default is `C<UTC>`. |

Name the value, then say it is the default: "X is the default when not
provided", "The default is X", or "X by default".

Search: `when none was given`, `if none was given`, `unless another`, `If
you do not give`, `If you do not pass`, `works as with`, and `as if you
passed`.

## 23. `none`, `one`, or `another` in place of the noun

A sentence ends a clause on `none`, `one`, or `another`, and the reader has
to look back for the noun it stands for. `none` also hides a negative that
reads better on the verb.

| Discouraged | Better |
|---|---|
| the list used for tables that set none | the list used for tables that do not set it |
| inserting it when there is none | create the row if it does not exist |
| They run in a transaction of their own when none is open. | They run in their own transaction unless a transaction is already open. |
| A table you do not name takes `C<-default>`, or the default list without one. | A table that you do not name uses `C<-default>`. If `C<-default>` is not set, the table uses the default list. |

Put the negative on the verb, and name the thing again or use `it`. Section
7 covers the same words at the start of a sentence.

Search: `set none`, `is none`, `has none`, `none was`, `when none`, `if
none`, `without one`, `unless another`, `asks for another`, and `or has
none`.

## 24. An action noun with `of it` as the subject

An action is named as a noun, tied to its target with `of it` or `of them`,
and then made the subject of a verb, as in "any later delete of it croaks".
The reader meets a noun, a pronoun, and a verb in a row and has to rebuild
who does what.

| Discouraged | Better |
|---|---|
| Any later fetch, update, or delete of it croaks. | After that, fetch, update, and delete will croak for that row. |
| Any later use of it croaks. | Any later attempt to use the row will croak. |
| A `C<find()>` of a held row sends no query. | `C<find()>` sends no query when the row is already held. |

Name the method or the action as a verb, name the target, and say what will
happen. "Will croak" reads better than "croaks" after a time phrase such as
"after that" or "any later".

Search: ` of it `, ` of them `, ` of the row `, and ` of a held ` followed
by a verb such as `croaks`, `sends`, `fails`, or `reads`.

## 25. A code word read as an English word

A short identifier that is also an English word, such as `by`, `in`, `on`,
`as`, `one`, `only`, or `load`, stands alone as the subject or object of a
sentence. Code markup is not heard when the sentence is read, so "`C<by>`
names the call" reads as "by names the call".

| Discouraged | Better |
|---|---|
| With `C<debug>` on, `C<by>` names the call that made the write. | With debug enabled the error message will report the problematic call. |
| When the call that marked it is known, `C<by>` names it. | The `C<by>` key holds the name of the method that marked the row, when that is known. |
| `C<'load'>` is left out. | The `C<'load'>` entry is left out. |

Give the word a noun to lean on: the `C<by>` key, the `C<'load'>` entry, the
`C<only()>` method. Or say what the reader gets and leave the identifier
out. Prefer "reports", "holds the name of", or "tells you" over "names".

Search: `C<by>`, `C<as>`, `C<in>`, `C<on>`, `C<one>`, `C<only>`, and other
short English-word identifiers directly before or after a verb, and ` names
` after any code markup.

## 26. A dense paragraph

Every sentence in the paragraph may pass on its own, yet the paragraph still
has to be read two or three times. This is a fault of the whole paragraph,
so no word swap fixes it.

Signs of one:

- A sentence carries three or more facts or conditions.
- A term appears as if the reader knows it, such as "the check" or "the
  batch", and nothing in the paragraph introduces it.
- The description opens with `Whether` or `How` and never becomes a
  sentence.
- A cross-reference carries the meaning, as in "as for `C<new()>` on the
  ORM", so the paragraph cannot be understood alone.
- Two or more structures from this file appear in it.
- The reader must keep one sentence in mind to parse the next.

Discouraged:

```
Optional, C<'auto'> by default. Whether writes without C<RETURNING> read
their row back in a multi-statement batch, as for C<new()> on
L<DBIx::QuickORM>. With C<'auto'> a failed check is quiet, and the reason is
kept for the ORM's warning.
```

Better:

```
Optional. C<'auto'> is the default when not provided.

Lets the connection send several SQL statements in one request. When the
dialect does not support C<RETURNING>, this is used to read back the row
in the same request as the write, saving round trips. It is also used to
send C<SET TRANSACTION> and C<BEGIN> together when a root transaction
starts. Only MySQL, Percona and MariaDB use it.

With C<1>, C<new()> croaks if multi-statements cannot be turned on. With
C<0> they are never turned on. With C<'auto'> they are turned on if the
server allows it, and the connection works without them if not.
```

The owner called this version a good example of a well written
documentation section. It says what the setting is for, then when it is
used, then what each value does, with one fact per sentence.

Rebuild the paragraph instead of editing it. Start with what the thing is
for (section 21). Give one fact per sentence. Use a list when the reader
picks between values. Introduce a term before using it, or leave it out.
Move mechanism to the page that owns it and link there.

Search: by reading each paragraph whole, once, at normal speed. Flag it if
you had to go back. Also flag any sentence over about 30 words, and any
paragraph of user documentation with more than about five sentences of
mechanism.

## 27. Internals vocabulary in user documentation

User documentation leans on words that only mean something to a reader who
knows how the library works inside, such as "held rows", "marks", "the
cache", or the name of an internal flag. Most readers use the defaults. They
learn those words only when they have to tune performance or solve an edge
case. Until then the word hides the point.

| Discouraged | Better |
|---|---|
| `mark_deleted => $bool` - Optional: Mark the held rows it deletes. | `mark_deleted => $bool` - Optional: Tells row objects you already fetched that their row was deleted, so `C<< $row->was_deleted >>` returns true. |
| The row leaves the cache and is marked `C<key_lost>`. | The row loses its key. Its primary key fields read as undef. |
| Drops the table's cached rows. | Row objects you already fetched from the table are no longer current. |

Say what the reader sees: which objects are affected, what a method then
returns, what will croak. Name the thing by how the reader got it, such as
"row objects you already fetched".

An argument or method name the reader types is not jargon, but the sentence
that explains it must not depend on internals either. The internal words are
fine in a section or page that is about that topic, such as a manual page on
caching, once that page has explained them.

A term the project defines as public is not internals vocabulary either. A
term is public when the project's glossary or terminology page defines it,
or when it is part of the API, such as the name of a documented class or
concept. DBIx::QuickORM, for example, defines "lookup table" and "canon" as
public terms. Use a public term freely. Where a reader may not know it, link
to its definition the first time a page uses it. A project with terms like
these should keep a glossary page, so every page has one place to link.

Search: `held`, `marks`, `marked`, `the cache`, `cached rows`, `row state`,
and the names of internal flags, in any section whose subject is something
else. Skip a term the project's glossary or API defines.

## 28. Explaining by analogy to another option or method

The text says a thing behaves "as for" another option, "as with" another
setting, or "as" another method does, and never states the result. The
reader has to find the other entry, learn it, and carry the answer back.
Often the reader does not know the other entry either.

This applies everywhere: POD, manuals, comments, `Changes` entries, and
commit messages. Brevity is no excuse, and none of the reasons at the top of
this file for keeping a structure applies here. The forms include:

- "as for X", "as with X", "as in X", "as under X"
- "as X does", "keyed as for X"
- "Does what X does"
- "like X", when it stands in for the behavior
- "the same as X", when it stands in for the behavior

| Discouraged | Better |
|---|---|
| You get a row marked deleted, as under `C<'load'>`. | You get a row object that reports `C<was_deleted()>` as true. |
| `C<delete()>` croaks as `C<update()>` does. | `C<delete()>` croaks if the row is not in the database or has no primary key. |
| With the key set by `C<sql()>`, the insert behaves as in the item above. | With the key set by `C<sql()>`, the row is written and the returned row has no primary key. |
| Whether writes read their row back in a batch, as for `C<new()>` on the ORM. | Lets the connection send several SQL statements in one request. |
| Rows are keyed as for `C<find()>`. | Rows are keyed by their primary key. |
| Does what `C<insert()>` does, then returns the row. | Writes the row to the database, then returns the row object. |

State the result here, in full. Add a link when the other entry has more
detail the reader may want, but the sentence must stand without it.

A comparison to something every reader knows from outside the project is
fine: "You get the row, the same as if you had fetched it."

Search: `as for`, `as with`, `as in`, `as under`, `keyed as`, `does what`,
`the same as`, `like C<`, and `as C<` followed later by `does`, `do`, or
`takes`.

## 29. A qualifier the reader already assumes

A noun carries a qualifier that is true but given, so it tells the reader
nothing. The reader still stops to work out why it was said, and whether
some other case exists.

| Discouraged | Better |
|---|---|
| the current value of the sequence owned by the column | the current value of the column's sequence |
| The ORM reads the row back from the database it was written to. | The ORM reads the row back. |
| Returns the name of the table as a string of characters. | Returns the name of the table. |

Cut the qualifier. Keep one only when a second case really exists and the
reader could confuse the two.

Search: by reading. Look at each `owned by`, `that belongs to`, `of its
own`, `in question`, and each trailing `that it ...` clause, and ask whether
the sentence means anything different without it.

## 30. A vague word for a state

A loose word such as "half done", "partial", "inconsistent", "out of sync",
or "broken" stands in for a state that has two sides. The reader cannot tell
which side has the change and which does not.

| Discouraged | Better |
|---|---|
| If a write must not be left half done, make it inside `C<txn()>`. | An error while reading the batch's results can leave the write done in the database, but not reflected in the ORM. To rule that out, make the write inside `C<txn()>`. |
| The cache may be inconsistent after an error. | After an error, the row object may still hold the old values while the database holds the new ones. |

Name both sides and say what each one holds: the database has the write,
and the ORM does not have the row.

Search: `half`, `partial`, `partially`, `inconsistent`, `out of sync`,
`broken`, `bad state`, and `undefined state`.

## 31. "What X finds" in place of the event

The text points at an event through an abstract clause, such as "what the
read finds", "what the server says", or "how the call ends". The reader has
to guess which event is meant.

| Discouraged | Better |
|---|---|
| The ORM does not croak because of what the read finds. | A successful write never croaks because the read-back failed. |
| What happens next depends on what the scan sees. | If the scan finds the table, the ORM uses it. If not, `C<new()>` croaks. |

Name the event with plain words for what happened: a successful write, a
failed read-back, a missing row. Then say what the reader is left with.

Search: `what the`, `what a`, `what its`, and `how the` followed by a verb
such as `finds`, `says`, `sees`, `returns`, or `ends`.

## 32. A heading written as a clipped indirect question

A heading reads like the tail of a sentence, such as "Which class a table
gets" or "How the namespace is chosen". Readers often open a section to
answer a question, and a clipped clause makes them rebuild that question
before they can tell whether the section answers it.

| Discouraged | Better |
|---|---|
| `=head2 WHICH CLASS A TABLE GETS` | `=head2 WHICH CLASS DOES A TABLE GET` |
| `## How the namespace is chosen` | `## How is the namespace chosen?` |

Write the heading as the question the reader is trying to answer. A plain
noun phrase also works when the section is not answering a question, such
as `CREATED CLASSES`.

Search: headings that start with `which`, `how`, `what`, `when`, `why`, or
`where` and do not read as a question.

## 33. An instruction in terms the reader does not know

The sentence tells the reader to do something, but uses names it has not
explained, and does not say what happens otherwise. The reader cannot tell
what to do or why it matters.

| Discouraged | Better |
|---|---|
| Keep the parent's keys to go on using its values. | This dialect includes `sqlite`, so it also uses settings written for SQLite. |

Say what the thing is, then what the reader gets by doing it. Name the real
thing, such as `sqlite`, instead of its role, such as "the parent's keys".

Search: sentences that start with `Keep`, `Use`, `Pass`, `Set`, or `Start
with`, and `to go on`.

## Approved paragraphs

The owner approved these two paragraphs after several rounds. Use them as
models for user documentation about an edge case. Each one names the events
plainly, says which side holds what, tells the reader what to do, and
states its one exception last.

```
An error while reading the batch's results can leave the write done in
the database, but not reflected in the ORM. To rule that out, make the
write inside C<txn()>.

Outside a transaction, the batch runs in a transaction of its own. If a
statement in the batch fails, the server stops there, the write is
rolled back, and you get the error.

There is one exception. The server can finish the whole batch,
including its C<COMMIT>, before Perl has read the results. If Perl then
fails while reading them, such as a C<die> in a signal handler, the write
is committed in the database, but the ORM never gets the row, and you
get the error.

Inside a transaction or savepoint, the error is handled like any other
failed statement (L<DBIx::QuickORM::Manual::Transactions/A FAILED STATEMENT>).
```

```
A successful write never croaks because the read-back failed. Instead,
the row object you get back may need fixing before you can use it: it
may report C<was_deleted()> as true, or have no primary key. See
L</LOAD AND LOAD_TXN> and L</READING THE KEY> for what to do in each case.

The one exception is an insert under C<'load_txn'> outside a transaction.
If its key cannot be read, it croaks, and the insert is rolled back.
```
