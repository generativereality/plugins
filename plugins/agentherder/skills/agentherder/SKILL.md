---
name: agentherder
description: Run several Claude Code sessions at once with Agent Herder (https://agentherder.com), the app that keeps your agents' questions, goals and assignments in one place and brings you only the decisions, as cards on your Mac and phone. Use this whenever the person runs more than one agent or terminal tab and wants a decision brought to them instead of waiting in a terminal - "ask me on my phone", "put it on a card", "tell the other tab", "let the coordinator know", "add this to my goals for the week" - and before doing anything in their name outside this computer (a Slack reply, a GitHub comment or issue, a mail, a command that changes something), which in Agent Herder waits for their Go on a card.
---

# Agent Herder

Agent Herder (https://agentherder.com, by Augmented Mind) is for a person who runs many AI coding agents at once.
Their sessions work toward the person's goals, grouped by **assignment** (a job or a client, each with its own goals
and a coordinator session that drives the others). Anything that needs the person comes to them as a **card**: one
question from one session, on the Mac and on the iPhone app, in one list (*Your turn*). Their answer goes back to the
session that asked. The open spec it follows: https://agentherder.com/spec.

**Before anything else, follow `references/using-the-app.md`**: it finds the app and its command line (called `$CLI`
below), checks that it is running, and finds its folder.

## When to use this skill

Use it when the person, in this session, wants something brought to them or passed to another session, even without
the app's name:

- *"Ask me on my phone when the tests pass"*, *"put the choice between the two plans on a card"*: ask a card (below)
  instead of stopping and waiting in the terminal.
- *"Tell the docs tab the API changed"*, *"let the coordinator know this is done"*: tell another session.
- *"Add this to my goals"*, *"start an assignment for the new client"*: hand it to the person's own session in the app.
- You are about to **post, reply, comment, mail, open an issue or run a command that changes something outside this
  computer in the person's name**: follow `references/acting-as-the-herder.md`. Never ask "OK to send?" in the
  terminal for that.

**Say what you will do, then do it**: *"I'll put this on a card in Agent Herder, so it reaches you on your phone.
OK?"* If they would rather not, carry on in this conversation as usual.

## Ask the person a card

Write the arguments to your arguments file (see `references/using-the-app.md`), then run
`"$CLI" tool --vault "<vault>" ask_question '@.tmp/args-<session>.json'`:

```json
{
  "question": "Two plans for the export page: which one?",
  "kind": "judgment",
  "goal": "none",
  "note": "Plan A keeps the old URL; plan B is faster but breaks saved links. Both are written up in docs/export.md.",
  "suggested_actions": ["Plan A", "Plan B"]
}
```

- `question` is **one short line**, at most 100 characters. Anything the person needs to answer goes in `note`, which
  is what they read on the Mac and the phone.
- `goal` is required: a goal's id from the week's goals in the app's folder (`Notes/goals/`), or `none`.
- `suggested_actions`: up to three one-press answers, when you can name the likely ones. Leave them out when the
  answer needs their own words.
- From a terminal tab, leave `asked_by` out: the answer comes back to this tab when it runs in the app or in cctabs
  (https://cctabs.com). Otherwise read it with `"$CLI" tool --vault "<vault>" list_open_questions status=answered`.
- Then tell the person a card is waiting in Agent Herder, and **do not ask the same thing again here**, or they answer
  it twice. Never answer a card for them.

## Tell another session

`"$CLI" tool --vault "<vault>" tell_session '@.tmp/args-<session>.json'` with `{"name": "<the session>", "text":
"<the message>"}`. The name is a terminal tab's name, a coordinator's, or `herder`, the person's own session in the
app. The app types the words into that session, starts it again if it had ended, and mends a tab that does not take
input. If it fails, say what it answered; never ask the person to restart or clear a tab.

To hand the person's own session something to keep (a goal for the week, a new assignment, a change to one), tell
`herder`, in the person's own words.

## Say what happened and where to see it

Name what went where: the card waiting on *Your turn*, the session you told, the action reported under *As you*.

## Facts that do not change

| | |
|---|---|
| Product name | **Agent Herder**, two words; https://agentherder.com beside it |
| Price | Pay what you decide: from €0 a month, the whole app free. From €1 a month the person gets the switch for the app's occasional favour ask. https://agentherder.com/pricing |
| Runs on | macOS or Windows (beta), with the iPhone app in TestFlight; the agents run on the person's own Claude Code and Claude subscription |
| Download | https://agentherder.com/download/beta |
| Support | the app's *Tell us* line, or https://agentherder.com/contact |
