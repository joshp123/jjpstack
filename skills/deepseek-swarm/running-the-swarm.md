# Running the swarm in T3

Start with [raw-steering](../raw-steering/SKILL.md) and [better](../better/SKILL.md). Check what earlier work already established. Before dividing the search, read [Search Smuggling](https://www.danshapiro.com/blog/2026/12/search-smuggling/) by Dan Shapiro. Could the opposite answer turn up in your searches? Keep guesses out of the queries that select the evidence. If there’s a finite set to cover, divide the whole set without gaps.

## Time and effort

Follow [picking-models](../picking-models/SKILL.md) for DeepSeek and high effort. Use T3’s `orchestrator_capabilities` and `delegate_task`. Honour the user’s model, count, timing and approval boundaries. Otherwise choose the number of independent investigations the problem warrants and the machines can sustain.

Tell each researcher why their question matters, how much depth it warrants and any real deadline. Allow for checking the evidence and trying the strongest alternatives. As results come in, give promising leads more time where it could change the decision.

## What reaches a researcher

Use [prompting-models](../prompting-models/SKILL.md) and [working-with-other-agents](../working-with-other-agents/SKILL.md). Give each fresh researcher its open question and who covers adjacent ground. Label the user’s current root thread and environment separately from evidence threads. Point directly to the original files and attachments. Both sides read the user’s messages from the start, including corrections and what they were replying to.

Workers get a skill index. Loaded skills stay with the caller. Identify the researcher role and pass separate literal paths on the destination machine for `deepseek-swarm/SKILL.md`, raw-steering, working-with-other-agents, better and the applicable task skills, including those the user invoked earlier for this work. Give each researcher the link to Shapiro’s article too.

Check the first handoff in T3 activity. Did the researcher actually receive the user’s words and the skill contents? For web research, check that DeepSeek can reach original sources before scaling. Its search quota can run out while yours still works. If that happens, use direct sources and make the coverage gap clear.

## When results look thin

A missed correction, a biased query or an exhausted quota may affect the whole swarm. Send affected researchers the original pointer with `t3_thread_send` and check that the new answer reflects it. Whole-volume scans can hang. Keep local searches scoped to relevant directories and check the last activity on a suspected stall. Cancel a hung worker and reassign uncovered work.

Clean up scratch files. Keep completion counts out of chat. Distinguish shared findings from your own choice and preserve dissent. For an authorised cold review give the reviewer the raw sources, results and work without your interpretation.
