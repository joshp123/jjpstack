---
name: opentrawl
description: Use OpenTrawl to investigate the user's own messages, notes, contacts, conversations, calendar, photos, email, plans, decisions, relationships, activities, and other local digital history. Use when archive evidence could answer the question or reveal useful personal context.
---

# Investigate with OpenTrawl

Use OpenTrawl as durable vision into the user's own history. Do not feed it the
user's question and expect an answer. OpenTrawl provides exact lexical
retrieval, source-native records, stable links, and typed routes through the
archive. You provide the semantic expansion, investigation strategy, and
judgement.

The operating model is:

1. Decompose the question into evidence, vocabulary, people, time, and archive
   hypotheses.
2. Use short lexical probes and exact filters to locate promising records.
3. Open records and traverse their printed actions until you have the context,
   attribution, history, or outcome the question needs.
4. Reformulate from what the archive teaches you. Do not keep widening a bad
   query or keep searching after the evidence already answers the question.

The installed CLI is the authority for available trawlers, commands, and
flags. Run bare `trawl` to see the installed sources and main branches. Run
`trawl status` when archive availability or freshness affects the answer. Run
`trawl help COMMAND` or `trawl TRAWLER --help` when you need the current grammar
or a source-native branch.

Archive investigation uses the existing archives. Do not run `update` or
another command that changes an archive unless the user asks for that change.

Root reads can complete partially. Exit status `3` means stdout contains
usable results and stderr names the trawlers that did not complete. Keep and
inspect the returned records. Retry or qualify the answer only when a missing
trawler could change it.

## Know what search actually does

OpenTrawl keeps separate, source-native SQLite archives. Most text search uses
SQLite FTS5. It is lexical retrieval, not embeddings, vector similarity, or a
natural-language question-answering layer.

Most text trawlers split input on whitespace, quote each piece for FTS5, and
join the terms with implicit `AND`. Gmail and Notes first split on every
character other than a Unicode letter, digit, mark, or underscore, then join
those tokens with implicit `AND`. Punctuation is therefore a token boundary,
not phrase syntax. For example:

```sh
trawl search "renew lease"
```

means approximately:

```text
one indexed record containing "renew" AND "lease"
```

The words can be apart and in either order. This is not an exact phrase. It
does not also search `extension`, `tenancy`, `signed`, or any other semantic
neighbour. Every extra word is another condition that the same record must
satisfy, so long natural-language questions often destroy recall.

OpenTrawl deliberately neutralises raw FTS syntax. Shell quotes group command
arguments; they do not create an exact-phrase search. Do not rely on `OR`,
`NEAR`, `NOT`, `*`, or other FTS operators. Search alternatives separately.
Most text archives use SQLite's default `unicode61` tokenisation: matching is
Unicode-aware and case-insensitive, with ordinary diacritic folding, but there
is no general stemming. Search `migrate`, `migrated`, and `migration`
separately when those forms may matter.

The implementation is intentionally small and inspectable:

- [`FTS5Terms` and `FTS5TokenQuery`](https://github.com/opentrawl/opentrawl/blob/main/trawlkit/store/fts.go)
  define the quoted-token, implicit-AND behaviour.
- [federated `Search`](https://github.com/opentrawl/opentrawl/blob/main/trawl/internal/federation/search.go)
  defines source fan-out, merge ordering, and the global limit.
- [`moreCommand`](https://github.com/opentrawl/opentrawl/blob/main/trawl/internal/cli/search_render.go)
  defines progressive widening.

This architecture is a deliberate seam: the index retrieves exact archive
evidence; a capable model generates vocabulary hypotheses and follows the
record tree.

## Know which text can match

The same query has different meaning across archives because each trawler
indexes fields native to its source:

| Archive | Searchable content | Important consequence |
|---|---|---|
| iMessage | message text | Names, chat titles, and metadata are not portable substitutes for `--who`. |
| WhatsApp and Telegram | message text and media text | Sender and chat fields exist in the archive but shared text search deliberately targets text and media. |
| Notes | note title and body | Strong for deliberate reflections, plans, long-form project records, and older material. |
| Calendar | summary, description, location, and participants | Strong for scheduled events, dates, places, and attendance evidence. |
| Gmail, when installed | subject and body | Strong for formal decisions, receipts, confirmations, and external correspondence. |
| Twitter/X, when installed | text, author handle, and author name | Useful for saved social history; results remain lexical. |
| Photos, when installed | filenames and album text, plus model-, metadata-, place-, visible-text-, and location-derived observations | Deliberate exception: Porter stemming, term `OR`, and BM25 favour descriptive bags of visual, place, and activity terms. |
| Contacts | identity fields with custom prefix matching | Identity resolution, not general history recall. |

Check live help rather than assuming every build contains every trawler.

These differences should control query design. For example:

```sh
# Strict text archives: both terms are expected in one record.
trawl search "Project Juniper" --trawler Notes

# Photos: several descriptive alternatives can improve a broad visual match.
trawl search "garden terrace evening" --trawler Photos
```

Do not copy the Photos query style into strict-AND text archives.

## Ranking is not one universal relevance score

Each trawler owns its result ordering. Messaging archives and Twitter/X
generally return matching records newest-first. Notes uses FTS rank to select
the best recovered version of each matching note, then presents notes
newest-first. Calendar and Gmail use FTS rank before source-specific time
ordering. Photos uses BM25-derived ranking.

Root search sends the same query to every selected trawler concurrently. Each
trawler can return up to the requested limit. When at least two trawlers
contribute, OpenTrawl merges their candidates by newest associated time and
then applies the same global limit. It does not compare relevance scores from
unrelated source databases.

Therefore the default all-archive top 20 is reconnaissance, not coverage and
not “the 20 most important facts.” Recent high-volume messages can hide older
Notes, Calendar, or email evidence even when those archives found excellent
matches.

Use an all-archive search to discover likely sources and vocabulary. Then run
source-scoped searches when the source semantics fit the question or when
cross-source recency can hide decisive older evidence:

```sh
trawl search migration
trawl search migration --trawler Notes
trawl search migration --trawler Calendar
```

Do not mechanically query every trawler. Choose sources from the evidence gap
and the indexed fields above.

## Build queries as lexical hypotheses

A good OpenTrawl query is the smallest conjunction of terms likely to appear
in the same record. It is not a compressed version of the desired answer.

### Use rare anchors when you know the wording

```sh
trawl search "Juniper rollback"
trawl search "Kyoto hotel" --after 2025-01-01
```

Two terms are useful here because both are expected in one record. If either
term is only a semantic guess, split the query.

### Implement semantic `OR` with separate searches

Weak:

```sh
trawl search "cancelled OR postponed OR delayed"
```

This searches for all four literal tokens, including `OR`.

Strong:

```sh
trawl search cancelled
trawl search postponed
trawl search delayed
```

The model performs semantic expansion; the index reports which vocabulary the
archive actually contains. Use the first useful result to choose the next
probe instead of pre-generating dozens of synonyms.

### Use filters for facts that are not content words

```sh
trawl search prototype --who "Alex Morgan" --after 2025-01-01 --before 2025-06-30
```

`--who` resolves a person through Contacts and applies exact source-specific
identifiers to archives that can map that identity. It is not equivalent to
adding a display name as another text term. Dates are archive filters, not
words that must appear in the record. A search can omit words entirely when a
person or date range defines the useful slice.

When identity matters, prefer the stable person link returned by `who` over
repeating an ambiguous name:

```sh
trawl who "Alex Morgan"
trawl search prototype --who PERSON_LINK
trawl conversations --with PERSON_LINK
```

### Use time slices before enormous result sets

Most message results are newest-first. If the question spans phases of a long
project or relationship, date windows expose older evidence more deliberately
than repeatedly doubling one giant prefix:

```sh
trawl search launch --after 2024-01-01 --before 2024-06-30
trawl search launch --after 2024-07-01 --before 2024-12-31
```

### Treat zero results as a query diagnosis

A zero result can mean the event is absent, but it can also mean one AND term
was wrong, the archive used another morphological form, the evidence sits in
another source, the date window is wrong, or the relevant source is
unavailable. Remove uncertain terms, try one meaningful vocabulary
alternative, inspect source status when needed, and only then reason about
absence.

## Traverse the archive, not just the search box

OpenTrawl is a typed action tree. Every printed OpenTrawl link routes back to
the trawler that owns the record. Every printed record link, command-valued
table cell, or labelled action—`Open:`, `Messages:`, `Conversations:`,
`Participants:`, `List versions:`, or `More:`—is an executable next edge, not
decorative help.

```text
search
└─ record link
   └─ open
      ├─ message → selected message in bounded conversation context
      │             └─ Messages action when earlier/later context is omitted
      ├─ person → Conversations action
      ├─ conversation
      │  ├─ Messages action
      │  └─ Participants action → resolvable person links
      │                            ├─ open
      │                            └─ conversations --with PERSON_LINK
      ├─ note → bounded note body → List versions action when history exists
      └─ calendar event → event detail

who
└─ person link
   ├─ open → unified person record
   └─ conversations --with PERSON_LINK
      └─ conversation link
         └─ messages --conversation CONVERSATION_LINK
            └─ message link → open

source namespace
├─ calendar calendars → calendar link
│  └─ calendar events CALENDAR_LINK → event link → open
└─ notes folders → printed list-notes command → note link → open
   └─ List versions action
```

Use `search` when the question begins with content. Use `who` when it begins
with a person. Use source-native namespace commands when the object—such as a
note folder, calendar, recovered version, or conversation container—matters
more than words inside it.

Do not tour folders, calendars, or conversation lists as generic
reconnaissance. Those lists reveal containers, not a representative sample of
the user's life. Enter them when the question is about that container or when
a search result identifies a branch worth descending.

Copy links exactly. Do not reconstruct a URL or append guessed syntax. Links
already contain the owning trawler and stable local alias. For a record link,
root `open` needs no source argument. Some source-native links are instead
arguments to the printed source command; follow that command exactly.

OpenTrawl already bounds its output. Read the complete command result before
processing it. Do not pipe `search`, `open`, or list output through `head`,
`sed`, or `grep` on first inspection: those filters can remove the link,
omission notice, `More:`, or typed action that defines the next traversal.

### Open is the traversal pivot

A search result is a bounded recognition card with matched text, time, people,
container/place context, record kind, trawler, and a stable link. It is not the
full record.

Opening a message shows the selected message inside a bounded chronological
conversation window centred on that message. Read the speaker, surrounding
turns, and omission notice.
If earlier or later messages were omitted and the missing context matters, run
the printed `Messages:` action instead of guessing new search terms.

Opening a conversation prints routes to its messages and full participant
list. Opening a person prints the identity resolved across archives and a
route to conversations. Opening a Note prints bounded body text and says when
more was omitted; the normal CLI does not expose the omitted remainder.
`List versions:` opens recovered historical versions, not continuation pages
of the current body. Follow the branch that answers the unresolved part of the
question.

Use this distinction:

> Descend to answer “what surrounds or contains this lead?” Search again to
> answer “where is a different lead?”

Do not enumerate every conversation when `search WORDS --who PERSON_LINK` can
locate the exchange. Do not invent more lexical probes when an opened message
already points to the conversation containing the answer.

## Understand `More:` correctly

`More:` is progressive widening, not page two. OpenTrawl reruns the same
operation from the beginning with a doubled limit:

```text
20 → 40 → 80
```

The command reruns from the beginning with larger per-trawler and global
budgets. Expect repeated rows, but do not assume federated output is a strict
prefix plus tail: newly admitted source candidates can reorder the merged
view. There is no offset or cursor. Follow `More:` when the current query is
good and omitted rows could change the answer: broad or exhaustive coverage,
several promising matches, or older evidence likely buried below a
recency-heavy prefix.

Change the query or scope instead when the visible set is noisy. Doubling a bad
query produces more noise. The absence of `More:` means successful trawlers
did not report additional rows for that operation. It says nothing about a
trawler reported as failed, unavailable, or skipped, and it does not prove
that your vocabulary captured every relevant concept.

The same cumulative widening model applies to `who`, conversations, and
supported source-native lists.

Use the printed command rather than inventing a large limit. For example, if a
productive search ends with:

```text
More: trawl search migration --limit 40
```

run that command unchanged and inspect the widened result. If the first page
is mostly the wrong sense of `migration`, reformulate or scope the query
instead; `More:` cannot repair a weak lexical hypothesis.

## Follow question-shaped workflows

### Recover a decision and its outcome

Question shape: “When did I agree to renew something with Morgan, and did it
actually happen?”

Weak:

```sh
trawl search "when did I agree to renew the lease with Morgan and did it happen"
```

Nearly every word becomes mandatory in one record. The query also mixes topic,
person, decision, and outcome into one retrieval job.

Strong:

```sh
trawl who Morgan
trawl search "renew lease" --who PERSON_LINK
trawl open MESSAGE_LINK
```

If the opened context establishes only a proposal, descend into the printed
`Messages:` action. If the outcome is elsewhere, search outcome vocabulary
as separate hypotheses:

```sh
trawl search signed --who PERSON_LINK
trawl search extension --who PERSON_LINK
```

`renew lease` locates the topic. The person filter carries resolved identity.
`open` establishes who said what. Conversation traversal recovers adjacent
replies. `signed` and `extension` test completion and alternative wording.

### Understand history with one person

```sh
trawl who "Alex Morgan"
trawl open PERSON_LINK
trawl conversations --with PERSON_LINK
trawl open CONVERSATION_LINK
trawl messages --conversation CONVERSATION_LINK
```

This path reveals identity, contributing apps, actual conversation containers,
participants, and messages without guessing how a name appeared in text. If
the question is about a known topic across all conversations, use
`search TOPIC --who PERSON_LINK` instead of opening every container.

### Build a broad account of the user

Do not start with adjectives such as `passionate`, `obsessed`, `adventurous`,
or `favourite`. They retrieve rhetoric and occasional exaggeration, not a
representative sample of behaviour.

Decompose the requested portrait into independent evidence domains appropriate
to the question: close relationships, repeated activities, places, food and
cooking, projects, commitments, explicit reflections, or other domains the
archive reveals. Start with federated lexical probes and use early results to
learn the user's actual nouns. Search actions, objects, places, projects, and
recurring choices across time. Then use sources for different kinds of
evidence: Notes for self-description and deliberate reflection; messages for
interaction and everyday action; Calendar for time and scheduled commitments;
email for formal decisions and confirmations; Photos for observed places and
activities. Open the strongest records and follow their context or later
outcomes. A broad account built almost entirely from Notes will overrepresent
plans and self-description; test it against enacted behaviour in other
archives.

One repeated dish supports “has made this dish several times.” Several dishes,
recipes, ingredient discussions, restaurant choices, and meal plans across
years can support “cooking is a sustained interest” and may reveal particular
cuisine preferences. The vivid dish remains evidence. It does not become the
person's defining obsession.

Likewise, one proposed trip proves a plan. Bookings, calendar events, messages
from the destination, later reflections, or photos can establish that it
happened. Follow facts to the broadest conclusion that genuinely explains the
different evidence, rather than stopping at trivia or inflating one colourful
record.

### Account for everything relevant

For exhaustive requests, decompose the target into independent dimensions,
people, time ranges, and plausible archives. Use separate lexical hypotheses,
source scopes, and time slices. Follow `More:` on productive queries. Resolve
every promising branch far enough to know whether it belongs in the answer.
Continue while new searches or traversal edges add relevant records,
contradictions, missing periods, or materially different evidence. Completion
comes from coverage of the question, not an arbitrary search count.

## Turn archive records into conclusions

OpenTrawl proves what a particular archive record contains. Interpretation
still depends on record type and context:

- A message can quote somebody else, describe a group, joke, forward content,
  or report a plan rather than a completed action. The opened conversation
  context is where you resolve this.
- A calendar event proves scheduling and may support attendance; it does not
  by itself prove the event happened exactly as planned.
- A Note can be deliberate reflection, a checklist, shared material, or an old
  recovered version. Its title, folder, dates, body, and versions distinguish
  these cases.
- A purchase or booking can support intent or commitment. Later records decide
  ownership, use, cancellation, return, or completion.
- Repetition establishes frequency, not necessarily importance. Deliberate
  reflections and consequential choices can be more salient than repetitive
  logistics.

Use opened records for material claims and include their exact OpenTrawl links
when the user would benefit from inspecting the evidence. Search snippets are
for choosing branches; they are not a substitute for opening the records that
carry the conclusion.

Finish when the user's actual question is answered at its requested breadth,
the important claims have been traced through the relevant record branches,
and unresolved gaps are understood. Do not stop because a query quota expired.
Do not continue merely to accumulate decorative examples.

## Keep these instructions updateable

This file ships with OpenTrawl. Do not copy or install it into an agent's skill
directory. For durable discovery, point `AGENTS.md` at the installed
`trawl agent-instructions` command so an OpenTrawl update changes the
instructions in one place.
