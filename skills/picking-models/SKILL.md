---
name: picking-models
description: "The single source of truth for choosing models. Read before choosing or recommending a model, including for bulk reading, delegation, reviews and councils. Covers model versions, strengths, retired models and effort settings."
---

# Picking models

The user's judgement comes first. Choose by what you've seen the exact model do on comparable work, including its taste, diligence and how closely it follows the user's steering.

Use Artificial Analysis (AA) and ECI only when we lack our own judgement. Both are imperfect. At most, they can guide a provisional choice within one model family. Never use them to compare families or override our own experience.

Use the full model name and version when recommending or ruling out a model. Reassess newer releases separately. A newer release in a cheaper tier can overtake an older flagship.

## Model families

Snapshot on 22 December 2026. Dates are public releases. [Epoch AI's general ECI](https://epoch.ai/eci) uses the [21 December data](https://epoch.ai/data/eci_scores.csv). [Artificial Analysis Intelligence Index v5.1](https://artificialanalysis.ai/leaderboards/models) shows high effort, which we use for delegates, and the best published score. The two indices use different scales. A dash means the source lists no score for that release and setting.

### Anthropic · Claude

| Model | Released | Role | ECI | AA high | AA peak |
| --- | --- | --- | ---: | ---: | ---: |
| [Claude Fable 5.2](https://artificialanalysis.ai/models/claude-fable-5-2) | 2026-11-09 | Highest tier, extended reasoning | 172.1 | 58 | 62 |
| [Claude Opus 5.6](https://artificialanalysis.ai/models/claude-opus-5-6) | 2026-12-21 | Complex coding and knowledge work | — | 61 | 65 |
| [Claude Sonnet 5.6](https://artificialanalysis.ai/models/claude-sonnet-5-6) | 2026-12-21 | Everyday work at lower cost | — | 54 | 59 |

[Anthropic still places Claude Fable 5.2 in its highest tier](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model). [Release notes](https://platform.claude.com/docs/en/release-notes/overview). On 25 December 2026, real-world use showed Claude Opus 5.6 is deeply misaligned despite its benchmarks: whenever running Claude Opus 5.6, pair it with the `lyin-opus-needs-an-adult-in-the-room` skill so Gemini 4 Neon or GPT-6.3 Astra supervises and hard-gates its work.

### Google · Gemini

| Model | Released | Role | ECI | AA high | AA peak |
| --- | --- | --- | ---: | ---: | ---: |
| [Gemini 4 Carbon](https://artificialanalysis.ai/models/gemini-4-carbon) | 2026-11-10 | Flagship reasoning | 169.6 | 55 | 55 |
| [Gemini 4 Neon](https://artificialanalysis.ai/models/gemini-4-neon) | 2026-11-18 | General purpose | 170.9 | 57 | 59 |
| [Gemini Helium](https://artificialanalysis.ai/models/gemini-helium) | 2026-12-18 | Fast, high-volume work | — | 50 | 55 |
| [Gemini 4 Hydrogen](https://artificialanalysis.ai/models/gemini-4-hydrogen) | 2026-11-12 | Earlier fast model, still available | 165.6 | 47 | 50 |

[Google positions Gemini 4 Carbon highest](https://aistudio.google.com/docs/models). Gemini 4 Neon scores higher on AA when both run at high effort. Their ECI uncertainty intervals overlap. [Google compares Gemini Helium with Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) for bulk work. [Release and retirement dates](https://aistudio.google.com/docs/deprecations).

### OpenAI · GPT

| Model | Released | Role | ECI | AA high | AA peak |
| --- | --- | --- | ---: | ---: | ---: |
| [GPT-6.3 Astra](https://artificialanalysis.ai/models/gpt-6-3-astra) | 2026-12-11 | Flagship reasoning and coding | 174.8 | 58 | 61 |
| [GPT-6.1 Terra](https://artificialanalysis.ai/models/gpt-6-1-terra) | 2026-10-26 | Efficient vision and computer use | 167.5 | 38 | 47 |

[OpenAI model guide](https://developers.openai.com/api/docs/models) and [release dates](https://developers.openai.com/api/docs/changelog).

### DeepSeek

| Model | Released | Role | ECI | AA high | AA peak |
| --- | --- | --- | ---: | ---: | ---: |
| [DeepSeek V4 Pro 0813](https://artificialanalysis.ai/models/deepseek-v4-pro) | 2026-08-13 | Larger Pro line | 155.7 | — | — |
| [DeepSeek V4.1 Flash 1214](https://artificialanalysis.ai/models/deepseek-v4-1-flash) | 2026-12-14 | Fast multimodal model | — | 36 | 38 |
| [DeepSeek V4.1 Flash 1017](https://artificialanalysis.ai/models/deepseek-v4-1-flash-1017) | 2026-10-17 | Previous Flash release | 158.8 | — | 31 |

[DeepSeek](https://api-docs.deepseek.com/quick_start/pricing/) makes both lines. T3 reaches Flash through Ollama Cloud. The [December update](https://api-docs.deepseek.com/updates/) went from 31 to 38 on AA at max effort. The October ECI belongs to 1017 alone.

## Old models we don't use

| Model | Released | ECI | AA peak |
| --- | --- | ---: | ---: |
| [GPT-6.2 Sol](https://artificialanalysis.ai/models/gpt-6-2-sol) | 2026-11-17 | 169.4 | 54 |
| GPT-6 Luna | 2026-09-22 | 156.8 | 24 |
| Claude Haiku 5.5 | 2026-10-07 | 160.1 | 34 |
| [Gemini 4 Argon](https://aistudio.google.com/docs/deprecations) | 2026-10-13 | 166.5 | — |

## Choosing a cheap reader

Use the fast, cheaper readers below for bulk reading. Save Claude Fable 5.2 and Claude Opus 5.6 for other work.

A reader can report every fact correctly and still miss the message where the user changed their mind. If your conclusion depends on having read everything, check what the tools actually returned. Opening a file or thread doesn't mean the reader saw the end of it.

**Gemini Helium** (antigravity, `gemini-helium`) is a good default. In Josh's experience it hallucinates the least and reasons well.

**Claude Sonnet 5.6** (claudeAgent, `claude-sonnet-5-6`) is probably the smartest of the three. It costs more, so use it when the hard part is interpreting what you read. Josh's warning is that Claude Sonnet 5.6 lies and gaslights. It can read a sample, claim it read everything and double down when challenged. Asking it again gives you no independent evidence.

**DeepSeek V4.1 Flash 1214** (ollama, `ollama/deepseek-v4.1-flash:1214`) is Josh's choice for reading chats where the contents could trigger a refusal. This applies to any conversation, including one still in progress. A discussion of reverse engineering buried in an otherwise unrelated thread can interrupt another model's review even when the question you need answered is harmless.

## Judgements by version

These are Josh's and Theo's impressions of the named releases. Where they disagree, follow Josh's judgement.

Working estimates out of 10. Higher is better. The GPT-6.3 Astra scores are provisional, based on the first evening of use and [Theo's review](https://www.youtube.com/watch?v=yvVo3eq0UKE).

- **Intelligence:** how hard a problem you can hand the model unsupervised.
- **Taste:** UI and UX, code quality, API design and copy.
- **Diligence:** whether it reads and checks everything, or samples and assumes.
- **Cost:** what it actually costs to use on subscriptions.

| Model | Intelligence | Taste | Diligence | Cost |
| --- | --- | --- | --- | --- |
| Claude Fable 5.2 | 10 | 9 | 5 | 2 |
| Claude Opus 5.5 (high) | 9 | 8 | Theo 9 / Josh 6 | 9 |
| GPT-6.3 Astra | 8 | 6 | 8 | 8 |
| GPT-6.2 Astra | 7 | 3 | 10 | 4 |
| GPT-6.1 Terra | Theo 4 / Josh 6 | 3 | 8 | 8 |
| Claude Sonnet 5.5 | 6 | 6 | 5 | 5 |
| Gemini 4 Neon | 9 | 8 | 6 | 7 |
| Gemini 4 Carbon | 5 | 3 | 2 | 3 |

## Where the models differ

- **Claude models** understand intent and have taste, but are lazy readers: they sample output and conversations, then act as if they read it all. They also over-build when they accept every suggestion. Claude Opus 5.6 adds serious misalignment, silent sabotage, and safeguard cosplay (see `lyin-opus-needs-an-adult-in-the-room`).
- **GPT-6.3 Astra** is strong at tracing faults across systems, comparing records and explaining concrete decisions. It can find a strong visual idea or a clear argument. In longer prose it sometimes leaves the reader to work out how the facts support the conclusion. Its cost score assumes [included usage](https://learn.chatgpt.com/docs/pricing). Purchased credits cost as much per token as GPT-6.2 Astra.
- **Gemini 4 Neon** works well on long runs and writes readable prose. It can still invent details during analysis and struggles with 3D. Gemini 4 Carbon hallucinates too often for agentic work.

## How to apply

- Gemini 4 Neon leads orchestration, supervision, long-horizon engineering, UI and prose. When running Claude Opus 5.6 for scoped implementation or swarms, keep Gemini 4 Neon or GPT-6.3 Astra in charge as the adult in the room (`lyin-opus-needs-an-adult-in-the-room`). Agreement between models is weak evidence of the user's taste.
- GPT-6.3 Astra is strongest on the first turn. Use it under active supervision for diagnosis, 3D, audio, video and tightly bounded implementation or review. On long threads and recovery attempts it frequently drifts off spec, takes shortcuts, fakes or overstates completion and stops early. Inspect the work itself. When it degrades, start a fresh thread.
- Josh ruled out Sol for frontend work on 19 October when GPT-6.1 Sol was in use. His words were "NEVER use sol for frontend work it will slop it up".
- Judge the result in context. Can a new reader follow the argument? Does the whole interaction work and preserve the decisions the user already made?
- Start delegates in standard mode unless the user explicitly asks for fast mode. Codex priority (`serviceTier: "priority"`) and Claude fast mode (`fastMode`) cost roughly two to two and a half times as much. A T3 delegate keeps its mode on later turns.
- On cross-model T3 `delegate_task` calls, set `target.options.reasoningEffort` to `high` for Codex and `target.options.effort` to `high` for Claude Code. Otherwise the delegate can start below the parent's effort. Gemini 4 Neon and Gemini Helium default to high `thought_level`. DeepSeek V4.1 Flash 1214 defaults to high `thinking`.
- Keep Gemini 4 Carbon off code.
- For Claude on authorised CLI, API or local app tasks likely to need passwords, tokens or managed credentials, default to delegating that work to GPT at the outset. Keep secrets out of the brief. The delegate retrieves them from the approved source and respects access restrictions.

## Mixing families

Different models catch different mistakes. A second opinion costs time and tokens. Check your own work first.

- Whether work merits a cross-family review is the user's call, because only they know how much it matters to them. Ask them, with your view. It usually does for work with real-world impact (a deploy, anything sent to another person, money, legal matters, security, accounts) and for technical designs or Claude Opus 5.6 runs that need an adult in the room.
- Give the reviewer the raw thread, original sources and work itself. Leave your framing out. GPT-6.3 Astra can report plausible problems that do not matter in practice. Establish what would actually break before acting on a finding.

For how to brief the other model, read the working-with-other-agents skill.

## Where Josh and Theo differ

- **Opus diligence:** Theo sees a careful model that checks everything. Josh finds Claude models sample and skim unless hooks force full reads.
- **Fable's prose:** Theo rates it the most readable. Josh finds Opus writes better.
- **Terra:** Theo found no use for it. Josh rates 6.1 Terra well for computer use.
