# proactive-agent-design — System design for proactive agents

> An agent's capability ceiling is the model. Its usable ceiling is human attention.

## What it solves

Proactive agents — the kind that decide on their own whether to start work — fail in a small set of ways, and none of them are in the code:

- **Too noisy**: a message when starting, another midway, another for a hiccup somebody already fixed. People mute the channel and the system stops being read.
- **Too soft**: it asks about everything. Can't decide, ask. Slightly unsure, ask. About to edit a file, ask. The human becomes a confirmation button.
- **Too wild**: a passing remark in a group chat gets treated as a requirement and lands on production code; or context delivery is mistaken for permission.
- **Crossed wires**: two tasks in flight, replies land in the wrong thread, one project's conclusion shows up in another's channel.
- **No recovery**: after a restart the state no longer matches reality. It reopens pull requests, sends messages twice, or stalls quietly.

None of these is fixed by editing prompts. Prompts change tone, not permissions. They can say "be quiet" but cannot define what quiet means.

This skill works at the design layer: an attention budget decides what deserves saying, a domain model decides where state lives, three-layer admission decides who can drive it, a stage table decides who it is waiting for, and a recovery design decides what happens when it dies.

## When to use it

```
I want an agent that picks up work in a team chat on its own. How do I design it so it does not become a nuisance?
The agent is too noisy — dozens of notifications a day. How do I cut them?
How do I keep the agent from touching production?
Contexts keep bleeding into each other when several tasks run in parallel. How do I isolate them?
State is a mess after every restart. How should recovery work?
We are rolling agents out across several teams. What does the architecture look like?
```

Four signals that you need this: two pieces of work are advancing in the same thread, you must answer "who approved this work" rather than "is it done", the executor has started crashing or restarting, or the agent is for a team instead of for you.

## Six steps

| Step | What you do | Key output |
|---|---|---|
| 1 | Set the attention budget | The list of situations that justify interrupting someone |
| 2 | Draw the domain model | Boundaries of eleven concepts, plus the concepts you deliberately reject |
| 3 | Define three-layer admission | Who may start work / how strong the basis is / how far it may go, plus three modes |
| 4 | Define the ticket lifecycle | One stage table keyed on who it is waiting for |
| 5 | Write the prompts | Role separation, outbound wording, honest delivery |
| 6 | Design recovery | Store effects first, idempotence, backoff, reconciliation after restart |

The minimum useful set is steps 1, 3 and 5. The domain model and stage table only pay for themselves in a medium-to-large system.

## Five rules

1. **Context is not authorization.** A message reaching a ticket means it should be seen, not that its sender may direct work.
2. **Never reuse an identity.** The agent runs as its own account, so everything it says carries that name and can be traced later.
3. **Do not guess intent.** "This button looks odd" is not a requirement; "change it to Save" is. When unsure, stay silent and let later messages settle it.
4. **Half-finished is not delivered.** An opened pull request is not a mergeable one; a command that returned zero is not a correct result.
5. **Persist the effect before performing it.** After a crash the work resumes instead of repeating.

## Contents

| File | What is inside |
|---|---|
| `references/01-attention-budget.md` | Cost ledger, three tiers of interruption, concrete limits, the delete-a-sentence test, panel principles |
| `references/02-domain-model.md` | Eleven concepts with their rules, twelve rejected concepts, three invariants |
| `references/03-authorization.md` | Three-layer admission, the admission matrix, three modes, policy versions and revalidation on resume |
| `references/04-ticket-lifecycle.md` | Seven-stage table, concurrency and slots, background work, completion, retry and pause |
| `references/05-prompt-discipline.md` | Role separation, outbound wording rules, three ready-to-use prompt sections, precedence and override versioning |
| `references/06-failure-recovery.md` | Effect queue, idempotence, backoff rhythms, failure classes, restart reconciliation, single writer |

The three prompt sections in reference 05 (communication, ticket scope, delivery requirements) can be copied into a project and reworded.

## Two designs worth remembering

**Three modes of autonomy**: `off`, `observe`, `auto`. The middle one records what the agent would have done without doing it, so judgement quality can be sampled before execution is granted. That intermediate band is what a plain on/off switch lacks.

**Stages keyed on who is waited for**: all seven answer the same question. The panel then shows "awaiting answer" or "ready for review" instead of `PENDING_REVIEW`, and a glance tells a person whether they need to act.

## Boundaries

| Capability | Status |
|---|---|
| Designing the skeleton of a proactive agent system | ✓ Core |
| Curing noise, overreach and crossed wires | ✓ Core |
| Providing ready-to-use prompt structures | ✓ Three sections |
| Replacing product judgement (which work to automate) | ✗ A business question; this only covers how to avoid making a mess |
| Improving model accuracy | ✗ The method bounds the damage of a wrong call, not the rate |
| One-off tasks | ✗ No ticket or permission model needed |

## Install

```bash
git clone https://github.com/YardonYan/for-my-self-skills.git
cp -r for-my-self-skills/proactive-agent-design <your-agent-skills-dir>/
```

Or let an agent install it:

```
Install this skill for me: https://github.com/YardonYan/for-my-self-skills/tree/main/proactive-agent-design
```

## Source

Distilled from [dsh-superagent](https://github.com/deepseek-ai/dsh-superagent-prototype) (MIT), open-sourced by the DeepSeek Harness team on 2026-10-31, and its companion article "Exploring Super-agent Design: Towards a More Autonomous Agent System".

The original is a coding agent for a single GitHub repository. Three adaptations were made here:

- The domain model keeps the concepts and their rules; the implementations are reworded for Feishu, WeCom and internal business systems.
- Authorization adds two judgements the original documents leave implicit: people get their own concurrency slot, and a policy change never revokes a granted mandate.
- Prompt discipline was rewritten from GitHub review threads to both IM and ticket contexts, adding the delete-a-sentence test for outbound messages.

No original text was copied. Concept names are kept so the two can be read side by side.

## License

Apache-2.0, see [LICENSE](./LICENSE).
