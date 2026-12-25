---
name: raise-the-ambition
description: "Challenge a weak result when the user explicitly requests this skill."
---

Use this workflow only when the user explicitly asks for this skill. A task that merely matches its subject, or a reference from another skill, does not activate it.

# Raise the ambition

Produce the strongest simple result that serves the human's actual mission.

Ambition is not more scope, prose, abstraction, research, features, agents,
tests, polish, or novelty. It is refusing to confuse a defensible intermediate
artifact with the useful outcome. Take on the difficult thinking needed to
make the final experience simple.

This skill applies to every kind of work. The shape of the deliverable changes;
the standard does not.

Ambition does not broaden authority. Take initiative inside the user's mission,
scope, systems, and permissions. Do not turn “be ambitious” into unrelated
features, external communication, destructive action, or a different product.

## Read the complete example first

Before acting, read all three files in
[`references/opentrawl-agent-instructions/`](references/opentrawl-agent-instructions/):

1. [`before.md`](references/opentrawl-agent-instructions/before.md)
2. [`steering.md`](references/opentrawl-agent-instructions/steering.md)
3. [`after.md`](references/opentrawl-agent-instructions/after.md)

Read them in that order and read each file completely. Do not work from the
summary below. The example is long because the contrast is the instruction.
Transfer the reasoning pattern, not the OpenTrawl subject matter or the length
of the rewritten skill.

Read every future before→steering→after example added under `references/` as
well. An example belongs there only when the after artifact is materially
better against the original human mission **and the post-steering work shows a
better way of working**. Judge the complete path, not only a useful result found
late in a bad thread.

Admit an example only when the steering causes prompt convergence: the agent
understands the correction, stops repeating the failed approach, needs little
or no further restatement, reaches a calibrated result efficiently, and proves
the result through the human path. Reject a thread that eventually finds
something useful after prolonged thrashing, repeated unsupported claims,
contradictory conclusions, avoidable user supervision, or large amounts of
proof theatre. Forceful criticism followed by more activity, more prose, or a
merely different failure is not a positive example.

Keep the before artifact, human steering, and after artifact verbatim and
unedited so the agent can inspect the real transformation.

The before version was competent-looking and safe. It was also a local minimum.
It spent its token budget on generic research manners, timid caveats, fixed
rituals, and concerns unrelated to using the product. It withheld the exact
mechanical context a frontier agent needed. Its examples showed syntax but did
not teach the system.

The steering rejected that result and supplied a higher standard: trust the
model's general intelligence, explain the unfamiliar mechanism precisely,
decompose the problem, form an opinion, show strong examples, and expose the
designed product path.

The after version gave the agent a working mental model. It explained the
retrieval engine, source differences, ranking, federation, progressive
widening, and the archive's action tree. Its examples connected commands to
mechanical consequences. It used detail where the detail changed behaviour.

The improvement did not come from sounding bolder. It came from understanding
the product deeply enough to say what matters.

## Work from the mission backwards

State the real human outcome in one concrete sentence. Distinguish it from the
requested artifact when the artifact is only a means.

Examples:

- The mission of a search report is a product decision, not a list of metrics.
- The mission of documentation is successful use, not comprehensive prose.
- The mission of a refactor is a system that is easier to change, not a cleaner
  diff.
- The mission of research is reduced decision uncertainty, not source volume.
- The mission of a plan is credible execution, not an exhaustive task tree.
- The mission of a user interface is an obvious successful path, not visible
  feature coverage.

Ask: if the named deliverable were perfect but the human still could not make
the decision, use the tool, ship the product, or understand the result, what is
missing? That missing part is usually the real work.

## Find the local minimum

Name why the first acceptable approach is insufficient before replacing it.
Common local minima include:

- generic principles where domain mechanics are required;
- neutral option lists where evidence supports a decision;
- documentation that teaches around a needlessly complicated interface;
- proxy metrics that do not measure the human outcome;
- an implementation that passes checks but has not been used end to end;
- a large framework built before the normal path works;
- a polished summary that assumes the reader saw the investigation;
- caveats that protect the author by making the result less useful;
- one vivid fact promoted into a broad conclusion;
- stopping at the first runtime, model, source, or design that happens to work;
- rejecting a promising option because the attempted integration failed,
  without distinguishing product failure from harness failure;
- producing activity instead of resolving the decision.

Do not merely label the work “generic” or “not ambitious.” Identify the missing
mechanism, evidence, judgement, product path, or consequence.

## Decompose the real problem

Separate the independent questions whose answers could change the result.
Choose axes from the work itself; do not force a standard checklist.

Useful axes often include:

- human outcome;
- domain mechanism;
- interface and operating path;
- data or evidence quality;
- alternatives and trade-offs;
- resource cost;
- failure cause;
- proof of the result;
- changeability and ongoing ownership.

Keep the axes orthogonal. “Model quality,” “retrieval quality,” “answer
quality,” and “agent behaviour” are different questions. So are “the model
failed,” “the runtime cannot execute it,” and “our adapter is wrong.” Blurring
them produces confident but unusable conclusions.

Explore only axes that could materially change the outcome. Ambition without
selection becomes sprawl.

## Spend tokens on missing context

Assume a frontier model already knows general software engineering, writing,
research, design, and reasoning. Do not reteach generic competence.

Supply what it cannot know:

- the product's actual architecture and intended seam;
- the implementation that determines behaviour;
- the user's mission, taste, and engineering rules;
- the archive, dataset, or operating environment;
- observed failures and successful human paths;
- constraints that change the decision;
- examples that reveal the required quality bar.

Explain mechanisms, not slogans. If an agent needs to query a lexical engine,
state its tokenisation, joining, ranking, fields, limits, and traversal model.
If a CTO needs to select a model, explain what was tested, on what corpus, what
each metric means in product terms, what resources it consumed, and what
decision follows.

High token density means each paragraph changes the reader's model or next
action. It does not mean compressed or contextless writing.

## Form an opinion

Use evidence and product judgement to recommend the best route. Do not hide
behind a menu when one option is clearly better. Do not manufacture certainty
when the evidence is weak.

A useful recommendation states:

1. what to do;
2. why it best serves the mission;
3. what it costs;
4. what evidence supports it;
5. what remains unproved and whether that affects today's decision.

Trace failures to their layer. Retry or repair an integration failure when the
underlying option remains credible. Reject an option when its product quality
or resource trade-off fails, not because the first harness was inconvenient.

## Make examples do engineering work

Use contrasting examples when the distinction is easier to recognise than to
define. Show the actual weak move, the stronger move, and the mechanism that
makes the stronger move work.

Weak:

> Consider lexical, semantic, and hybrid search. Each has trade-offs. Test what
> works best for your use case.

Strong:

> Agents ask natural-language questions. Strict token-AND search turns every
> word into a mandatory condition, so broad questions return nothing. Keep one
> `search` command, retrieve lexical and semantic candidates behind it, and
> return the same openable evidence record. Compare candidate recall, ranking,
> latency, memory, disk, and final agent conclusions on the same archive.

The strong example supplies a mechanism, a product opinion, a simple interface,
and a proof boundary. It is not stronger because it is longer.

## Keep ambition aligned with the engineering rules

Ambitious work must remain simple, explicit, and easy to explain.

- Beautiful is better than ugly.
- Simple is better than complex; complex is better than complicated.
- There should be one obvious way to do it.
- Code is boring plumbing. Models supply judgement.
- Use strong types and precise, searchable names.
- Prove the operating path before guardrails, compatibility machinery, or
  tests.
- Test the thing the human receives, not an invented proxy.
- Prefer no test to a test that freezes an unproved design.
- Apply KISS and YAGNI to the solution, not to the quality of thought.
- Take on implementation complexity only when it produces a materially simpler
  and better product experience.

These rules prevent false ambition. A sprawling architecture, exhaustive
taxonomy, bespoke ontology, giant prompt, or research programme can be another
way to avoid making the hard product decision.

## Replace the weak result

Diagnosis is useful only because it identifies the stronger move. Unless the
user asked only for assessment or discussion, continue from the critique into
the best feasible implementation, investigation, design, rewrite, or decision.
Do not hand back a local-minimum report and make the user ask again for the
actual work.

Prefer a complete narrow improvement over a grand plan for future ambition.
If the strongest result needs more authority or a material choice from the
user, finish every safe in-scope part first, then explain the exact remaining
decision.

## Proof

Define proof from the human outcome backwards. Then perform it.

- Use the CLI and follow its next action.
- Render and inspect the interface.
- Run the search against the real corpus and open the evidence.
- Read the report cold and make the decision it claims to support.
- Compare the delivered media, document, or analysis with the requested result.

Mechanical checks, unit tests, types, lint, benchmarks, and independent reviews
can support proof. They do not replace it.

## Final challenge

Before delivering, ask:

- Did I solve the mission or merely produce the named artifact?
- What is the strongest conclusion the evidence supports?
- What important conclusion have I avoided making?
- Did I explain the unfamiliar mechanism, or fill space with generic advice?
- Are the problem's independent components actually separate?
- Did I mistake an integration failure for a product verdict?
- Am I documenting around a product defect that should be removed?
- Is there one obvious path through the result?
- Did I prove the thing the human will actually use?
- Can I remove concepts, code, prose, or process without weakening the outcome?

If the result is bland because the evidence genuinely supports only a narrow
answer, keep it narrow. Ambition is fidelity to the mission, not theatrical
confidence.
