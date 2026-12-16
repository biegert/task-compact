# task-compact

A Claude Code plugin that lets the model compact its conversation between tasks, before auto-compaction interrupts it mid-task.

Auto-compaction runs when the context fills up, wherever the work happens to be. task-compact gives the main session a `compact` tool, which the model calls after it finishes a chunk of work. When the turn ends, `/compact` runs with the model's own instructions for the summary. The model's next steps then come back as a prompt, so the work continues without you.

After a compaction, the model knows only what the summary says. task-compact therefore asks every summary to keep the language you work in, how the model addresses you, and what you asked for in your own words.

## Install

At the prompt of a Claude Code terminal session, run:

```
/plugin install task-compact --marketplace biegert/task-compact
```

Answer `y` to add the marketplace, then choose a scope. The plugin is active in that session right away.

From a shell, run:

```
claude plugin install task-compact --marketplace biegert/task-compact
```

In the desktop app, `/plugin` does not run. Click **+** next to the prompt box, then **Plugins**, then **Add marketplace** with `biegert/task-compact`, then **Add plugin**.

Tested with Claude Code 2.1.332 and 2.1.347.

## The compact tool

The main session gets one tool, `mcp__task-compact__compact`:

| Parameter | Required | Meaning |
| --- | --- | --- |
| `instructions` | Yes | What the summary must keep: the goal, decisions, files touched, open problems, and the plan. The plugin passes it to `/compact`. |
| `next_steps` | No | What the model does after compaction. The plugin submits it as a prompt once compaction finishes. |

- Compaction runs when the turn ends, not when the model calls the tool. Tool calls made after the model schedules a compaction still run.
- A notification, for example from a background agent, can start a turn right after the compaction. The next steps then enter that turn. Claude Code 2.1.332 does not support this yet: there they wait until that turn ends.
- The model can schedule again while a compaction waits for the session to be idle. The session still compacts once, with the latest instructions and next steps.
- If you or auto-compaction compact the conversation first, that compaction takes the place of the scheduled one.
- If the compaction fails, the plugin shows a notice, and the prompt with the next steps tells the model that the conversation is unchanged.
- Without `next_steps`, the session compacts and then waits for you.
- The model may finish some of its next steps before the turn ends. The prompt therefore tells it to continue with the first step that is still open.
- If you interrupt a turn while a compaction is scheduled or waiting, the plugin cancels the compaction and shows a notice.
- Subagents cannot call the tool.

## What every summary keeps

The plugin adds three requests to every compaction of the main conversation. They apply when you run `/compact`, when auto-compaction runs, and when the model schedules a compaction:

- The summary is written in the language that you and the model write to each other in.
- The first line of the summary names that language and says how the model addresses you, formally or informally.
- The summary quotes word for word every instruction, constraint, and decision of yours that still applies.

The requests follow any instructions that you or the model give for the summary. The prompt that resumes the work tells the model to keep to the language and the form of address that the summary names.

The plugin leaves the compaction of a subagent's conversation unchanged.

## Reminders before auto-compaction

When the context reaches 70% of the point where auto-compaction runs, one tool result carries a reminder to compact at the next task boundary. At 90%, a second reminder tells the model to wrap up and compact now. When the context drops below a mark, for example after a compaction, the reminder for that mark can fire again.

The plugin reads the auto-compaction point from Claude Code at the start of each turn, so the marks follow model and settings changes. With auto-compaction turned off, the plugin sends no reminders.

## Run the tests

In the repository folder, run:

```
claude plugin test .
```
