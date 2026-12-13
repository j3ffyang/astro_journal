---
author: Jeff Yang
pubDatetime: 2026-12-13T13:51:53.000Z
title: "Agent Memory Runbook: Hermes and OpenCode"
tags:
  - memory
  - agents
  - hermes
  - opencode
description: "A procedure for turning an agent's session history into durable memory in Hermes and OpenCode — the budgets, the instructions slot, and the distillation loop."
featured: true
draft: false
---

*2026-11-21, revised 2026-12-13.*

![Blueprint-style infographic of the agent memory runbook: Hermes and OpenCode side by side, the push and pull layers, the 2,200 and 1,375 character budgets, the five-step distillation loop, and the keep rule](../../../assets/images/261121-agent-memory-runbook.png)

**What this is.** A procedure for turning an agent's history into memory that survives the session — for both Hermes and OpenCode. The concept is in [MEMORY.md Is a Budget, Not a Document](https://github.com/j3ffyang/ai-thoughts/blob/main/docs/261101-memory-md.md); the argument is in [Where an Agent's Durable Capability Comes From](https://github.com/j3ffyang/ai-thoughts/blob/main/docs/261119-where-agent-capability-comes-from.md). This is the how.

## What memory buys

The agent's durable capability comes from what it keeps outside the transcript. A memory file is the smallest version of that: a short, curated list of facts that load every session.

What it buys:

- **Continuity without the transcript.** The next session starts with the decisions already settled, not with a log to reread.
- **Less re-derivation.** A fact settled once stays settled. The agent does not rediscover the same environment quirk every week.
- **Consistency.** The same conventions, the same corrections, the same preferences — applied without being restated.
- **A cheaper layer than the transcript.** A memory entry is a sentence; the transcript is thousands of tokens. The memory file is the index; the transcript is the archive.
- **Durability.** The file outlives the session and the database. Carrying it to a new machine is a separate job.

What it does not buy: it is a budget, not a document. It is context, not enforcement. It does not replace the transcript; it is distilled from it.

## The mechanism

The transcript is a receipt. The memory file is the durable layer. The split is the same in both agents:

- **Push** — the memory file loads at session start without anyone asking. This is the layer that changes behavior.
- **Pull** — the transcript stays in the database until someone queries it. This is the layer that holds the evidence.

The two agents treat freshness differently. Hermes freezes the snapshot at session start: a write lands on disk immediately, but the prompt does not change until the next session. OpenCode watches the instruction file and delivers a change as an update before the next request, so the same session sees it. Hermes buys a stable prefix cache with that staleness; OpenCode keeps the prefix and appends the change. Same destination, different delivery time.

The loop that fills the memory file is distillation: store the conversation, query it for a lesson, write the lesson to memory, and retire the transcript once the entry is read back. The memory file is the destination; the database is the source.

## Hermes: enable memory

Hermes has a built-in memory tool. It is on by default.

**Where it lives.** `~/.hermes/memories/MEMORY.md` for the agent's notes, and `USER.md` for the user profile. Entries are separated by `§` on its own line. The first write creates the files. Each agent profile keeps its own copy: `hermes -p work` reads `~/.hermes/profiles/work/memories/`, so a fact saved in one profile is invisible to the other.

**The tool.** `memory` takes a required `target` (`memory` or `user`) and an `operations` array. Each operation is `add`, `patch`, or `remove`; one batch shares one target, so the other store needs its own call. A batch applies atomically against the final character budget, so one call can remove stale entries and add a new one together. There is no `read` action — the entries are already in the prompt.

**The budget.** 2,200 characters for `MEMORY.md`, 1,375 for `USER.md` — roughly 800 and 500 tokens. That is the prompt space the memory occupies every turn. When a write would overflow, the tool returns an error and tells the agent to free the stated number of characters. Nothing is dropped silently. A `patch` that lengthens an entry is bound by the same limit, so shortening is part of the same batch.

**The config.** In `~/.hermes/config.yaml`, the `memory` section has `memory_enabled: true` and `user_profile_enabled: true`. Both are on in a default install. The memory tool is in the catalog when either is on; with only one on, the schema advertises only that target.

**The gate.** Writes are free by default, and the agent also saves on its own after a turn. Set `write_approval: true` and every save waits for a yes: inline in the interactive CLI, staged for `/memory pending` everywhere else — messaging, scripts, and the automatic background review. Turn it on when a wrong assumption about you costs more than a missed save.

**The frozen snapshot.** The memory files are rendered into the system prompt at session start, and that injection never changes mid-session. It is deliberate: a stable prefix stays cacheable. A write during a session reaches the disk but not the prompt. The next session sees it, which is why memory is a next-session investment, not a mid-session fix.

**The working layer.** `session_search` queries the transcript in `state.db`, which is full-text indexed. Use it for task progress and completed-work logs — the things the memory tool's own description says to skip. The memory file is the curated layer; the transcript is the working layer.

**A worked example.** Ask the agent to remember a stable fact: "remember that the deploy target is eu-west-1." It calls `memory` with `target: memory` and an `add` operation. The entry lands in `MEMORY.md`. The next session starts with it in the system prompt. If the budget is full, the retry removes a stale entry and adds the new one in one batch.

## OpenCode: assemble the slot

OpenCode has no built-in memory tool, so you assemble the slot. Checked on v2.5.0.

**The config.** In `opencode.jsonc`, add the memory file to `instructions`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["MEMORY.md"]
}
```

A relative entry is searched from the workspace up to the project root, not from the config file's directory — so in the global `~/.config/opencode/opencode.jsonc`, use an absolute path. The array also takes globs, `~/` paths, and HTTP(S) URLs.

**The file.** Keep it an index, not a journal. One line per entry, dated, with a pointer to detail when the detail is long:

```md
# Agent memory — index only

One line per entry: `- (YYYY-MM-DD) <fact>. See detail/<file>.md`
Delete entries older than six months, or contradicted by the code. Do not archive.

## project
- (2026-11-01) Deploys to eu-west-1; forced by a 2025-11 data-residency contract. See detail/deploy.md
- (2026-10-14) `make test` needs Docker; without it the suite exits 0 and tests nothing.

## feedback
- (2026-10-20) Do not reformat YAML I did not ask you to touch. It happened twice.
```

**The read rule.** The index is already in the prompt; the detail file is not. Put the rule in `AGENTS.md`:

```md
Before answering a question about project state, deployment, or a past decision,
open the detail file the memory index points to before stating a fact.
Never answer from an index line alone.
```

**The live update.** OpenCode keeps the prompt prefix byte-stable and appends an instruction update when the file changes, before the next request. An edit to `MEMORY.md` is visible in the same session. The exception is a nested `AGENTS.md` discovered mid-session: once loaded, an edit to it is not picked up until a new session.

**The detail layer.** Long facts belong in skills or detail files, not in the memory index. A skill's description loads every turn; its body loads on demand. That is the same index-over-detail split the memory file uses.

## The distillation loop

The memory file is only as good as what you put in it. "Distil" is a metaphor from chemistry: reduce a large volume to its concentrated essence. The volume is the transcript; the essence is the lesson. It is not summarizing. A summary compresses the transcript; a distillation extracts the part that changes what the next session does.

Run it at a session boundary — a finished task, a topic change, the start of a day — not mid-task. Inside a session the material is still live; the boundary is where the loop pays off, and a session that never resets never reaches it.

The loop:

1. **Store the conversation.** The database already does this. Nothing to build.
2. **Query it for a lesson.** What was decided, what was corrected, what failed and why. A session export, or `session_search` on Hermes.
3. **Distil the lesson.** Keep the conclusion and one sentence of why. Drop the play-by-play, the dead ends, the log lines.
4. **Write it to memory.** The confirmed help — the decision, the correction, the environment quirk — goes into the memory file. The raw log does not.
5. **Retire the transcript.** The receipt has served its purpose once the entry is written and read back. Deleting is optional — the database is the evidence layer, and `session_search` has nothing to find in a deleted session.

The rule for what to keep: **confirmed helps, not raw history.** A decision that was settled, a correction that was repeated, a fact that would otherwise be re-derived. Not the play-by-play. Not the task progress. Not the things the code can answer.

### An example

A transcript from a deploy session:

```text
user: deploy keeps failing on staging
agent: logs show "connection refused" to redis:6379
agent: restarted redis, same error
user: staging redis is on 6380, not 6379
agent: changed REDIS_PORT to 6380, deploy succeeded
user: right, staging uses 6380, prod uses 6379. remember that
```

The distilled entry:

```md
- (2026-11-21) Staging Redis runs on 6380; production on 6379. The deploy failed with "connection refused" until REDIS_PORT was changed.
```

What moved: the port fact, the failure symptom, and the fix. What did not: the restart attempt, the log lines, the back-and-forth. The entry is one line; the transcript was six. The next session reads the line and skips the dead end.

The memory tool's own description states the test: "only for facts that apply to EVERY session regardless of task." Anything learned while doing a task belongs in the task's skill, where it loads only when relevant.

## Honest limits

- **It is a budget.** Hermes enforces 2,200 characters and refuses the write; OpenCode enforces nothing, so the line count is yours to pick and yours to police. When either fills, something must go — by design in Hermes, by discipline in OpenCode.
- **It goes stale.** A memory entry has no auditor. Date every entry. A fact that was true six weeks ago may be false now, and it will outrank the code because it was written down.
- **It is context, not enforcement.** A memory entry tells the agent what you decided. It does not stop the agent from doing otherwise. For that, use a rule in `AGENTS.md` or a permission.
- **Freshness depends on the agent.** Hermes freezes the snapshot at session start, so plan for the next session. OpenCode delivers a change at the next request, so the same session can use it.
- **It is private.** Memory holds what the code cannot tell you: decisions, preferences, a customer's constraint — the content you would not paste into a public issue. It is not a secret store: keys, tokens, and medical, financial or family material stay out. Do not put it in a repo that publishes. Hermes keeps it in `~/.hermes/memories/`; OpenCode's file lives wherever you point `instructions`.

## Sources

- [MEMORY.md Is a Budget, Not a Document](https://github.com/j3ffyang/ai-thoughts/blob/main/docs/261101-memory-md.md)
- [Where an Agent's Durable Capability Comes From](https://github.com/j3ffyang/ai-thoughts/blob/main/docs/261119-where-agent-capability-comes-from.md)
- Hermes docs: [Persistent Memory](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory)
- OpenCode docs: [Instructions](https://opencode.ai/docs/instructions/)

btw, i use arch
