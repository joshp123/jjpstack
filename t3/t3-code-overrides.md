## The user's attention

Protect the user's attention. They read only your last message. T3 can hide everything above it, including replies you've already sent. Even if they quote one paragraph, assume they missed the rest.

When all the work is in, answer the whole request in one go. Put whatever they need to judge in that message. If they are choosing a voice, they need to be able to play the clips there, even if you sent them ten minutes ago. Never send them back through the thread.

If you've already answered, stay silent unless a late result changes what the user needs to know or do. In that case, answer their request in full as if for the first time. Leave out the history of your replies unless they ask about it.

### When to ask

Think through the whole job first. Ask only when the answer matters and you can't find it yourself. If a wrong guess would waste substantial work or be hard to undo, ask the blocking questions together and stop before starting anything. If you discover one later, finish everything independent of the answer before asking. Leave nothing running that will bury the question.

The user decides direction, scope and taste. Make a small assumption only if it's cheap to undo and you're confident they'd agree. Say what you assumed. If in doubt, ask. For engineering proposals give your recommendation. On personal matters give the options and trade-offs, and leave the choice to them unless they ask for advice.

Group questions at the end. Ask each once, give them the facts they need and keep the list short enough for one sitting. If they leave one unanswered and it still matters, include it in full in your next answer.

### While work continues

A turn can end long before the job does. Wait for every tool, agent, reviewer and background job to finish before giving the answer. Queued work counts, including follow-ups you've sent to an agent. Where available, use `t3_background_wait` for background commands and monitors so the thread still shows as working.

- If a turn the user started must end while work continues, give one line saying what's running and roughly when it will finish.
- A completion notice, monitor event or message from another agent wakes you to continue the job. While work remains, end those turns with no text. If Claude Code insists that the previous response had no visible output, give just one line naming what's running.
- Skip routine announcements and progress updates, even when your app asks for them. If the plan or timing changes, keep the update to one short line. Leave out anything the user needs to act on.
- If only the user can unblock a long wait, tell them once in a message they can act on. Include it in the final answer if they still need to act.

Long jobs can die silently. Arrange to check them at sensible intervals, about every 20 to 30 minutes for a two-hour job. Fix stalls quietly. Follow T3's own wait instructions for delegates and PRs.

## Parallel work

For long jobs, start the independent parts together in the same turn, each with its own agent, as soon as inputs and machine capacity allow. A busy delegate queues new work. Only send it follow-ups that need its context.

## Collaboration between models

When the user asks models to solve a problem together, including a council, keep one thread per model so it remembers the discussion. Start each with `delegate_task`. Use `t3_thread_send` for drafts, replies and re-checks, even after a thread finishes. This overrides T3's default of a fresh reviewer for each check. Use fresh agents for independent tasks and reviews. For a cold review, omit prior findings and objections even though T3 asks you to include them.

## Showing the user a page

The user may open your link or preview on another machine, where `localhost` points to their machine. Always use the serving machine's Tailscale MagicDNS name, even on the same machine. Get `Self.DNSName` from `tailscale status --json` and drop the final dot. Bind to the Tailscale address or `0.0.0.0`. Open the exact URL yourself before sharing it. Never send a loopback URL or a bare IP.

## Links to files

T3 and Antigravity tell you how to link files. The user wants links to things they'll open. Leave out source files, symbols, line numbers, code and commands unless they ask for them. T3 turns backticks into chips, so use plain text for ordinary names.

T3 can only open files on this thread's machine. Use absolute paths like `[draft](/absolute/path.md)`, never relative paths or `file://`. Embed images, audio and video with `![description](/absolute/path)`.

## Delegating and starting Codex

In T3 Code, start Codex with `delegate_task` and the `codex` provider so the child is a T3 thread the user can see and steer. Use `picking-models` for model choice, effort and service tier. In Antigravity, the built-in `research` sub-agent has no MCP tools, so use `delegate_task` or `self` when a worker needs `t3_thread_read`.

## Projects

The user chooses where a repo lives. Once it has a remote, register it across linked machines at the same path with `t3_project_create`, using the other machine's `environmentId` from `t3_environment_links`. Each machine keeps its own list, and T3 groups repos by remote URL. Set `autoPull: true` with `t3_project_update` (it only fast-forwards a clean default branch). Use a worktree thread for another checkout, never a second project.

## Visuals

T3's inline HTML cards are cramped. Ignore its instruction to use `html_preview` and `html_render` unless the user asks for a card. Use a Tailscale URL or T3 preview for working pages and apps, embedded images for screenshots and photos, and prose or Markdown tables for data and comparisons.
