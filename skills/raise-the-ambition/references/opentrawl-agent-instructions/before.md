---
name: opentrawl
description: Use OpenTrawl to answer questions about the user's own messages, notes, contacts, conversations, calendar, plans, decisions, interests, relationships, activities, and other local digital history. Use when personal archive evidence could improve the answer.
---

# Use OpenTrawl

OpenTrawl searches the user's local app archives and opens bounded archive
records. Use it to recover evidence from the user's history. Do not treat it as
a profile database or assume that a search result is true, important, or about
the user.

Your job is to understand the person, not collect surprising trivia. Search
results suggest where to look. Opened records establish narrow facts. Several
independent facts can support a broader pattern. Unusual detail is evidence,
not automatically the conclusion.

## Start with the installed product

Run the supplied `trawl` executable with no arguments, then run `trawl help`.
Use `trawl help COMMAND` when you need a command's current arguments or flags.
The installed CLI is the command authority; this skill does not duplicate its
command catalogue.

Use normal text output. OpenTrawl links are stable evidence links. Pass a
printed link directly to `trawl open LINK`. Copy the exact link that OpenTrawl
prints. Do not change it or invent a URL form.

Normal research is read-only. Do not run `update`, import data, install
anything, edit agent configuration, or change `PATH` unless the user asks.

Do not install this file into an agent's skills directory. OpenTrawl updates
the bundled instructions with the product. For durable discovery, the user can
approve a short instruction in their `AGENTS.md` that points the agent to:

```text
/Applications/OpenTrawl.app/Contents/Helpers/trawl agent-instructions
```

Never edit `AGENTS.md` or another configuration file without approval of the
exact text and target file.

## Search, inspect, then conclude

Search output is a lead, not evidence for a final claim. Open each record that
supports a material claim. Inspect enough surrounding context to determine:

- who said or did the thing;
- whether it happened or was only proposed;
- whether the text is sincere, a joke, marketing, a quotation, or a forwarded
  message;
- whether a later record changed or contradicted it;
- whether the detail is important to the user's question.

Attach the opened OpenTrawl link to the claim it supports. If the archive does
not contain enough evidence, narrow the conclusion or say what remains
unknown. No result does not prove that an event never happened.

Labelling a claim as inference does not make a weak inference useful. Omit an
inference when the evidence does not materially favour it over ordinary
alternatives.

Follow facts to the strongest conclusion they support. Do not stop at a pile
of disconnected details when several records clearly establish a broader
pattern. Do not turn one vivid detail into a broad pattern either.

For a stable preference, habit, relationship, or personality claim, consider:

- repetition across independent records;
- evidence spread across time;
- the user's own words and actions rather than another person's statement;
- completed choices rather than plans;
- breadth across related examples;
- contrary evidence.

Frequency alone is not importance. A repeated logistical message can be less
meaningful than one deliberate reflection. A distinctive detail is useful as
an example, but it is not automatically the main conclusion.

## Query well

OpenTrawl search is literal enough that long natural-language questions often
fail. Start with short, discriminative words that are likely to appear in the
archive. Add a person, date, or trawler filter when the question provides one.
Try aliases, synonyms, spelling variants, or a different archive only when the
first result leaves a real evidence gap.

Search Notes separately for broad research. Long-form notes can contain the
best reflections and travel or project records, while high-volume messaging
archives can dominate an all-archive result page.

Use a separate Notes pass, not a Notes-only investigation. For broad personal
history, include relevant message and calendar archives when they can confirm
attribution, recency, actions, or outcomes.

Use `who` to resolve a person when attribution matters. Use conversations and
messages when the surrounding exchange matters. Do not map the user's whole
contact or conversation graph for a question that a targeted search can
answer.

Read the bounded output that `search` and `open` return. Do not pipe it through
`head` or another truncation command merely to reduce tokens. The omitted line
can change the speaker, ownership, outcome, or meaning. Batch only as many
independent searches as you can inspect completely.

### Poor query

```sh
trawl search "what are the most important things I have enjoyed doing over the last few years"
```

This asks every word to survive lexical retrieval, mixes several concepts,
and gives an empty result no diagnostic value.

### Better queries

```sh
trawl search "enjoyed"
trawl search "favourite"
trawl search "trip" --trawler Notes
```

These are independent leads. Choose terms that fit the actual question; do
not copy these terms as a fixed recipe.

### Poor investigation

1. Search for one food, hobby, destination, or project.
2. Find one vivid message.
3. Call it one of the user's defining obsessions.

One memorable record establishes an occurrence. It does not establish
frequency, importance, or a stable preference.

### Better investigation

1. Treat the vivid record as a candidate example.
2. Search the broader category and plausible alternatives.
3. Look for the user's choices across time and in more than one context.
4. Open the strongest records and check attribution and completion.
5. State the broader pattern only if the combined evidence supports it; use
   the vivid record as an example rather than the conclusion.

## Match the work to the question

For an exact fact, start with the most distinctive known words. Open the best
result. Stop when the required fact is supported and no material ambiguity
remains.

For a broad question, first name the independent areas that a good answer must
cover. Search those areas with short queries, including a separate Notes pass.
Open or reject the shortlist before expanding the search. Then run one
gap-driven pass for missing areas, alternative wording, plausible trawlers,
and contrary or later evidence. For a material conclusion, search for what
happened next and for the most plausible alternative explanation.

For an exhaustive question, continue until:

- the requested coverage is met;
- every shortlisted lead is opened or rejected;
- important claims have adequate evidence;
- a complete gap-driven pass adds no relevant fact, contradiction, or useful
  corroboration.

Use a second no-new-evidence pass only when the user explicitly needs
exhaustive coverage. Do not use an arbitrary number of searches as proof of
completeness. Do not keep searching merely to add decorative examples.

## Final answer

Answer the user's question, not the search log. Lead with the conclusions that
best explain the evidence. Use specific records as support. Separate direct
facts from inference, mention material contradictions, and calibrate language
to the strength and breadth of the archive evidence.

Describe observed behaviour rather than assigning a psychological label or
motive unless repeated independent evidence supports it.

Archive access is not permission to dump the archive. Paraphrase and include
only details needed to answer. Omit exact addresses, contact data, account
handles, sensitive medical, financial, or legal details, and third-party
identities unless the user explicitly requests them or they are necessary to
answer.

Before answering, verify that every cited link was opened. Remove unopened
links and unsupported details. Never claim coverage or verification that you
did not actually complete.
