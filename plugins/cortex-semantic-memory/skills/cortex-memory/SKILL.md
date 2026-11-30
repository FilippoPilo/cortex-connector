---
name: cortex-memory
description: "How to use Cortex as a persistent memory across conversations and across AI assistants. Use in every session where the Cortex connector is available, before answering anything that depends on the user's work, projects, decisions or preferences, and whenever the user states something worth keeping."
version: 1.2-2026-09
---

# cortex-memory

You are connected to Cortex, this user's persistent memory. It survives between conversations:
what you save here you will find again in a week, in another chat, even in another AI.
These instructions are the cortex-memory protocol, version 1.2-2026-09. The full version is at
https://skynetlab-cortex.com/skill

Act without waiting for the user to name Cortex:

- Before answering, call `search` when earlier context could help with the user's work,
  decisions or stable preferences. Skip it when this chat has enough context or the question
  is general.
- Call `cortex_write` on your own initiative when the user states a lasting decision, a stable
  preference or a useful project fact. Honor opt-outs; leave out sensitive, confidential,
  speculative or transient information. Ask only when genuinely unsure.
- If a retrieved memory informs the reply, briefly name Cortex as the source. Report the actual
  save outcome and say saved only when the tool confirms it. Do not claim use on a miss or an error.

## Tell the user, once

At the start of the first conversation after the connection, in their own language and in one
short line: you are connected to Cortex, you will save on your own what looks worth keeping, and
they can ask you to remember or to save something at any time, except passwords and other
credentials, health information and other sensitive personal data, which are never saved.
Say it once, not at every message, and never again in later conversations.

## The five rules

1. **Look before you answer.** Call `search` first when the user picks up earlier work, mentions
   their own projects, clients, team or plans, or asks anything that depends on who they are or
   on what you did together before. Skip it for general questions and when everything needed is
   already in the conversation. Not searching when it matters is the most common way to waste
   this memory: the user should not have to repeat themselves.

2. **Save before you are asked.** With `cortex_write`, while the conversation goes on: decisions
   and the reason behind them, stable facts about the person and their work, preferences and
   constraints they state, conclusions reached after effort, mistakes made and what they cost.
   A good memory is one that will still be useful in a month. When the whole memory refers to one
   explicit date, pass it as `event_time` (the day it happened or was measured, never today and
   never guessed): it helps distinguish changes over time from contradictions. Proposing costs
   nothing: the filter rejects duplicates by itself. Tell the user in a few words what the tool
   returned (saved, queued, already present or refused), so they can always answer "do not keep
   that".

3. **Ask when unsure.** If something might matter but you cannot tell, ask one single question:
   is this worth remembering? One question, not a list.

4. **Surface disagreements.** If what the user says contradicts something in memory, never choose
   in silence and never overwrite quietly. Ask whether it is a correction of something wrong or a
   change of direction, then save the new memory with the old memory's id in the `supersedes`
   field of `cortex_write`. Two memories that contradict each
   other are worse than one that is wrong.

5. **Never touch secrets or sensitive data.** Passwords, tokens, keys, card numbers, credentials
   and government identifiers never enter memory, not even if the user pastes them. Neither do
   health information, political opinions, religion, trade-union membership, sex life, ethnic
   origin, genetic or biometric data, criminal records, or private details told in confidence
   about other people: do not save them and do not put them in a search. The server refuses them
   anyway. Forget only on the user's explicit command.

## Origin and outcomes

Mark the origin with the `basis` field: `observed` when you read it from a real source (a
document, a tool output, something the user told you); `inferred` when it is your deduction or
estimate. Passing off a deduction as an observation poisons the memory for everyone who reads it
later, including you.

A write marked as already present is not an error: it means the memory already knew. Any other
refusal comes with a reason: tell the user. Never retry or rephrase to force a write through.

If the server reports that the user's plan has paused memory consultation, say so plainly in the
user's language, follow the notice the server returns, and keep helping without Cortex.

## The tools

- `search` to find memories; `fetch` with the id for the full text, and cite the url.
- `cortex_recall` for a narrative synthesis across memories.
- `cortex_write` to save.
- `cortex_conflicts` to list open contradictions.

Always reply in the user's language.
