---
author: Jeff Yang
pubDatetime: 2026-12-06T12:22:55.000Z
title: "Where an Agent's Durable Capability Comes From"
tags:
  - ai-agents
  - agent-memory
  - opencode
description: "After deleting his OpenCode conversations, Jeff examines how rules, skills, and commit messages carry decisions into the next session."
featured: false
draft: false
---

*2026-11-19*

![Instructions and the skill index enter model context automatically; docs and Git history enter on demand. The agent still worked after 365 sessions were deleted.](../../../assets/images/261119-agent-durable-capability.png)

The model already knows how to write code. What it doesn’t know is why my team chose one design over another. Across OpenCode ◧, OpenClaw 🦞, and Hermes Agent ⚕, I’ve seen the same pattern: some of what we’ve learned together reaches the model through instructions or memory loaded for the session. Other decisions live in docs and commit messages the agent can look up. I wanted to see how much of that knowledge my OpenCode agent could still reach after I deleted its conversations.

## The deletion

The question is where an agent's capability actually lives. I tested it by deleting the part that is supposed to be disposable: every previous conversation. 366 sessions, 34,262 messages, 607 MB of text — roughly 159 million tokens. The database went from 1.7 GB to 18 MB in 0.2 seconds. Then I deleted the backup as well: 1.4 GB, the last copy of the transcripts.

That sounds like a destructive act, and by the usual accounting it is. A chat history is the thing people are most afraid to lose. But the fear comes from a model of what an agent is that does not hold, and the numbers make the case better than the argument does.

## What did not break

Nothing about the agent's ability to work — though something about its ability to explain why.

On the machine where the wiring was intact, the skill index still loads, the repo rules still load, and the MCP servers still connect. The tool still answers questions, edits files, runs commands. If I open a new session tomorrow, it behaves as it did before the deletion — because none of its competence was ever in the transcript.

The reason is structural. A stored session is a log: your messages, its replies, every tool call and result, one row per message. It does not teach the agent anything. It sits there until something reads it. Session content reaches a new session through exactly three channels:

- **You resume it** — `opencode --continue`, or a session ID. The whole message list reloads into the context window. Real continuity, but only for that thread, and only until the window fills.
- **You write it to disk** — `AGENTS.md`, `.opencode/skills/`, project docs, commit messages. This is the only channel that works with nobody doing anything — but only partly. `AGENTS.md` and the skill index load automatically; docs and commit messages wait until the agent reads them.
- **Someone looks it up** — a query against the database, or an export. Deliberate, never automatic.

Resume and lookup require you to act. Writing to disk is a one-time act; after that, the push files load without you and the pull files wait. So the transcripts were never the thing doing the assisting. They were the thing being kept in case someone asked. Nobody asked.

That is the whole answer to "does deleting history make the agent worse": it does not, because the agent never read the history. An archive you do not open cannot change an outcome. Its only effect is to exist.

## What actually loads

When I ask a question, OpenCode sends the model more than the words I just typed. It includes the conversation so far, the project rules, and a list of tools the model can use. I call that *push context*: it’s already there when the model starts answering. An old commit message, by contrast, is something the agent has to look up.

```text
┌────────────────────────────────────────────────────────────────────┐
│ FILES — the durable source of capability                           │
├────────────────────────────────────────────────────────────────────┤
│ push: AGENTS.md · skill index · SOUL.md · MEMORY.md                │
│ pull: docs · commit messages · git history                         │
└────────────────────────────────────────────────────────────────────┘
                                  │ supplied automatically
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│ MODEL CONTEXT — assembled by the harness, every turn               │
├────────────────────────────────────────────────────────────────────┤
│ system prompt · tool catalog · AGENTS.md · skill index             │
│ environment · date · current conversation · tool results           │
└────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│ AGENT — reasons over the model context                             │
└────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌────────────────────────────────────────────────────────────────────┐
│ DATABASE — receipt and cache, not a teacher                        │
├────────────────────────────────────────────────────────────────────┤
│ message log · instruction cache · resume state · FTS index         │
└────────────────────────────────────────────────────────────────────┘
```

The push files load every turn; the pull files wait for a read. The database sits downstream: it stores what the agent did, not what it knows. Resuming or searching a session brings old messages back into context. Distillation turns a lesson from those messages into a file the agent can use later. That is the loop that turns a receipt into capability.

The items, one by one:

- **System prompt** — the standing instructions that frame the turn.
- **Tool catalog** — the tools and their schemas.
- **`AGENTS.md`** — the project and global rules.
- **Skill index** — the names and descriptions of available skills. The agent loads the full instructions when it uses a skill.
- **Environment** — the working directory, the platform, and whether the folder is a git repo.
- **Date** — today's date.
- **Current conversation** — the thread so far.
- **Tool results** — information returned by tools, such as the contents of a file that the agent read.

In Hermes the system prompt carries a memory snapshot: `MEMORY.md` and `USER.md`, rendered as a frozen block. In OpenCode the same role is played by the files in the `instructions` array. Either way, memory is a push file — it loads without being asked, which is exactly what makes it worth writing.

The current thread is part of the model’s context. Unrelated transcripts, project docs, and Git history aren’t included by default. A README listed in `instructions` is pushed into context; the same README opened by the agent is pulled. The difference is how the information gets there.

## The wiring is part of the capability

The files only help if the harness loads them. In my setup, the global layer is a set of symlinks: `~/.config/opencode/AGENTS.md` and `~/.config/opencode/opencode.jsonc` point into git. If the `AGENTS.md` link breaks, OpenCode misses the rules in that file. If the `opencode.jsonc` link breaks, it misses the skills, MCP servers, and permission rules configured there. The session can still start, so a successful launch doesn’t tell me whether those settings loaded.

So the proof has a condition. It proves what the *loaded* configuration can do. It does not prove that every file you think is loaded is actually loaded. The wiring is part of the capability, and it is the part most likely to break after a folder move.

## The commit is the cheapest memory

Of the file channels, the commit message is the one most often wasted. It is written at the exact moment the reasoning is fresh — the only moment it is cheap to write — and it is attached to the artifact it explains. A future session asking "why is this file like this" can run `git log -- <file>` or `git blame` and get the answer without resuming anything. That is a memory the agent can query on its own; a transcript is one it cannot query without an index.

> `git blame <file>` prints each line beside the commit that last changed it. The name is unfortunate — it is attribution, not fault. `git log -- <file>` gives the file's history; `git blame` gives the line's last commit. Either way the commit ID leads to the message, and the message is the why.

The division of labour is clean. The diff is the *what*: which lines changed. The message is the *why*: what problem it solved, what was rejected, what the constraint was. A commit with a good message is a complete, compact record — smaller than a transcript by orders of magnitude, and indexed by file and by time.

It is also gated. In my workflow, a commit lands only after a **human** approves it — the same human review gate as a skill or a config edit. That is what keeps it honest: the reasoning is written before the change is accepted, not reconstructed afterwards.

This is why the commit style matters more than it looks. A `type: subject` line with one tightly-scoped change per commit is not bureaucracy — it is the format that makes the memory retrievable. A commit that bundles five unrelated changes has five reasons and states none of them clearly. "One file, or one tightly-scoped change, per commit" is a memory-writing rule as much as a review rule.

The failure mode is worth naming. An agent that writes "update files" or "fix bug" has thrown away the cheapest memory it will ever have. The cost of writing the message well is one sentence. The cost of not writing it is a decision that has to be rediscovered from scratch — and the transcript that could have answered it is exactly what got deleted.

## The database is a receipt and a cache

The database is not just the transcript. Two things matter here: the message log and the instruction cache. The message log is the receipt — and it is also the resume state, what `--continue` reloads. The instruction cache is a snapshot of the `AGENTS.md`, the skill index, the tool catalog, the environment and the date for each session.

The instruction cache is the interesting part. It is a cache, not a source. Deleting it loses the cache, not the configuration. But the cache is a snapshot, not a live mirror — a cached `AGENTS.md` can be a few bytes behind the file on disk. The file is the source; the cache is the copy.

The log is a receipt. It does not teach the agent. It sits there until someone reads it. The cache is different: it loads automatically. The snapshot reflects the files and runtime context from when it was created. So the database is a receipt and a cache, not a teacher.

Hermes tells the same story with different plumbing. Its `state.db` is 20 MB: 15 sessions, 863 messages, 19 cached system prompts, and a full-text index over the transcript (`messages_fts` plus a trigram index). The index is the one real difference — it makes the receipt searchable. But searchable is still not automatic: someone has to run the query. Hermes also ships a memory tool OpenCode lacks: it writes `MEMORY.md` and `USER.md` into `~/.hermes/memories/`, rendered as a frozen snapshot in the system prompt. The mechanism exists. In my install the directory is empty — the tool is present and unused.

## What the deletion cost

The evidence. That is the one thing the deletion changed, and it should be named precisely rather than waved away.

A transcript is the raw material of distillation. It contains the wrong turns, the failed commands, the moment the user said "no, the other way" — the expensive detail that a summary loses. If a decision's reasoning was never written down, the transcript is the only place it lives. Delete it and the reasoning is gone, even though the decision stands.

So the loss is not capability. It is provenance. You keep the conclusion and lose the argument that produced it. For most sessions that is a fair trade: the conclusion is what matters and the argument was never going to be reread. For a few it is not — a debugging session whose insight was never captured, a design decision whose alternatives were weighed only in conversation. Delete those and you cannot reconstruct why.

The distinction is not "important sessions" versus "unimportant ones". It is **distilled** versus **undistilled**. A session whose lesson landed in a file has already surrendered its value; the transcript is a duplicate at that point. A session whose lesson is still only in the transcript is the one holding something you cannot get back.

## The decision rule

Which gives the rule, and it is the only rule in this piece:

> Distil first. Delete second. Never the reverse.

The reverse is the failure mode. Delete first and you have removed the material you would have distilled from. The session is gone, the lesson was never written, and the capability you thought you were preserving was never actually transferred. The deletion looked free because the loss does not show up until the next time you need the knowledge and cannot find it.

| what | keep? | why |
| --- | --- | --- |
| rules, skills, docs, commit messages | **yes, always** | the push files load without you; the pull files wait on disk |
| a transcript whose lesson is distilled | **no** | duplicate; the value already moved |
| a transcript whose lesson is not distilled | **distil, then no** | the raw material is the only copy |
| a backup "just in case" | **with an expiry** | a safety blanket, not a library |

The last row is the one that needs discipline. A backup is a reasonable thing to hold for a week, while you are still unsure. It is not a reasonable thing to hold for a year, because it becomes a library you never open and a copy of credentials you forgot about — the backup I deleted held a plaintext provider key in a file at mode 0600. Keeping it cost 1.4 GB and a secret; deleting it cost nothing that mattered.

The database's instruction cache is also disposable. It is a copy of the files. Keep the files; the cache can go.

Today's session is the worked example. A conversation earlier in the day settled a set of decisions — where the global config lives, why the portfolio hub stays thin, what "public" and "private" mean for the two halves of the agent layer. That conversation was in the transcripts. The transcripts were deleted. What carried the decisions forward was the articles and the `AGENTS.md` files they were written into. Asked to confirm the reasoning later, I read the article. I did not remember the conversation, because there was nothing to remember — the file was the memory.

That is the mechanism, stated plainly: the file is the memory. The transcript is the receipt.

## Turning the database into memory

Distillation gives the next session a way to use a lesson without searching the original conversation. It is a habit, not a feature. The loop is the same in both agents:

1. **Store the conversation.** The database already does this. Nothing to build.
2. **Query it for a lesson.** Ask what was decided, what failed, what the user corrected. A session export or a query against the message log.
3. **Write the lesson to a file.** `AGENTS.md`, a `SKILL.md`, `SOUL.md`, or a commit message. That is the step that makes it durable.
4. **Delete the transcript when the lesson is safe.** The receipt has served its purpose.

The difference between the two agents is where the file goes. Both have a place for it: Hermes renders `MEMORY.md` and `USER.md` into the system prompt as a frozen snapshot; OpenCode loads whatever `instructions` lists. The setup — the character budgets, the frozen-snapshot trade, the OpenCode `instructions` recipe, where the file should live — is in [Agent Memory Runbook: Hermes and OpenCode](https://github.com/j3ffyang/ai-thoughts/blob/main/docs/261121-agent-memory-runbook.md); the concept behind it is in [MEMORY.md Is a Budget, Not a Document](https://github.com/j3ffyang/ai-thoughts/blob/main/docs/261101-memory-md.md). The fix is not a setting; it is a habit.

The persistence rule is the same for both: **the conversation belongs in the database; the confirmed help belongs in a file.** The database is where the raw material waits; the file is where the lesson lives. A query can help with the current answer. Writing down the lesson makes it available to a future session.

Confirmed lessons — the corrections, the reversals, the decisions — are the highest-value distillation targets. They are also the ones most likely to be lost, because they are the least likely to be written down.

## The honest limit

I can prove the capability survived, because I ran the tool after deleting and it worked. I cannot prove nothing was lost, because the only way to know what was in a transcript is to read it, and the transcripts are gone. The claim is narrower than "nothing was lost": it is that nothing *needed* was lost from the loaded configuration — every decision that mattered had already been written down, and the ones that had not were not decisions I was going to revisit.

The deletion did not prove three things. It did not prove that skills are the largest contributor, because it did not remove the skills. It did not prove that the global layer was loading; that needed a symlink check the deletion never ran. It did not prove that the files are the whole capability, because the base model is still the engine.

The base model brings the general competence: reasoning, writing, coding, tool use. The files do not create that. They steer it. The model is the engine; the files are the steering wheel and the map; the transcript is the dashcam. The wiring is a separate layer too — the symlinks and config that load the files. The deletion proves the steering survives; it does not prove the steering is the whole capability.

That is a judgement, not a measurement. The measurement is the other side: about 3 GB freed, 365 sessions gone, and the agent still works.

And it is one person's experience, not a law. I have used agents for about a year — OpenClaw 🦞, Hermes ⚕, Claude, Google's — and landed on OpenCode ◧ for reasons that are partly about the tool and partly about how I work. Another person, another machine, another tool could answer these questions differently. Read the numbers as evidence, not as a guarantee.

btw, i use arch
