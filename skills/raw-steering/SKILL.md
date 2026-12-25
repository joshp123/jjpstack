---
name: raw-steering
description: Scripts and rules for recovering what the user actually said from T3, Claude, Codex and Grok session stores when their raw messages are not already in context. Use after a compaction with no hook file, when taking over a thread or project, on transcript audits, before briefing another agent, or when the user says /raw-steering.
---

# Raw steering

The goal is to work from what the user actually said: every message of theirs on the task, read start to finish, each with the agent line it answers. A summary, memory, handoff or "the user wants X" line is someone's reading of them, and current models misread users often: in an audit of 41 compactions, 76% lost or twisted user intent. Meaning often turns in the last clause, and a later message overrides an earlier one only on the point it addresses.

Never create derived steering documents: no steering ledgers, `[HARD RULE]`/`[SETTLED CALL]` tagged summaries, extracted-quote files, copied comment dumps, or "distilled" intent docs, for yourself or other agents. Models are bad at preserving nuance and strength of conviction, so derived steering files corrupt intent and get treated as authoritative rules. Read the original source directly, and when another agent needs the user's steering, pass only the raw pointer to that source (T3 thread ID for `t3_thread_read`, transcript/session ID, or original file).

Harnesses store some agent text exactly as they store user text, so reading a transcript by eye gets authorship wrong. The opening prompt of a T3 child thread is the parent agent's, and agents can write into threads or chats in the user's account. Where a record can't show who wrote something, the author is unknown. These scripts read each harness's own records, from this skill's folder:

```sh
python3 -I -B scripts/josh_words.py t3 ['ID OR TITLE WORDS'] [--both]   # T3 threads, any provider; no argument lists them
python3 -I -B scripts/josh_words.py claude SESSION_ID_OR_PATH           # a Claude Code session
python3 -I -B scripts/conversation.py SESSION_ID                        # that session, both sides
python3 -I -B scripts/extract_human_transcript.py --output FILE [--project-root REPO] [THREAD_ID ...]   # Codex
python3 -I -B scripts/josh_words.py grok ['CHAT NAME']                  # Grok Bot; no argument lists the chats
```

Use `--both` or `conversation.py` when replies are short, because a plain reply is stored without the message it answers. The scripts read the machine they run on. After a compaction, Claude Code's hook also writes the user's messages from the session to a file and says where. How each harness records authorship, and what the scripts can't tell, is in [reading-sessions.md](references/reading-sessions.md); when output looks wrong, check the store, then fix the script and that file.
