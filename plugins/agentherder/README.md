# Agent Herder

**Agents can now do your job. Embrace it.**

Agent Herder (https://agentherder.com) is for people who run many Claude Code agents at once. Things come to you
only when they need a decision, as cards on your Mac and your phone, and your answer goes back to the session that
asked.

## What Agent Herder does

Your sessions work toward your goals, grouped by assignment: a job or a client, each with its own goals and a
coordinator session that drives the others and checks on them on a clock. Every question a session has for you
lands in one list, *Your turn*, by assignment and goal. Anything an agent would do in your name outside your
computer (a Slack reply, a GitHub issue, a mail) waits on a card with the exact words, and goes only after your Go.
Like any AI it makes mistakes, and you are the one responsible for what it does.

## What this plugin does

It adds one companion skill to Claude Code. It wakes when you ask a session to bring something to you (*"ask me on
my phone when the tests pass"*), to pass something to another session (*"tell the docs tab the API changed"*), or
when a session is about to post, comment or send something in your name. Claude checks that the app is installed
and running, and that you have answered its consent question, and asks before it uses the app.

If you say yes, Claude puts the question on a card in Agent Herder, or hands the message to the session you named,
through the app's own command line on your computer. Anything to be done in your name goes on one card as numbered
actions; after your Go, Claude asks the app before each action and reports each one, with its link, under *As you*.
If you say no, Claude carries on in the conversation as usual.

If the app is not installed, or cannot be reached (as in chat on claude.ai), Claude points you to
https://agentherder.com. The plugin installs nothing itself.

## You need

- The Agent Herder app, for Mac or Windows (beta): https://agentherder.com/download/beta
- Claude Code, on your own Claude plan
- Optional: the iPhone app, in TestFlight, for cards on your phone

## Install

```
/plugin marketplace add generativereality/plugins
/plugin install agentherder@generativereality
```

## Price

Pay what you decide, from €0 a month: https://agentherder.com/pricing

## Privacy

The plugin itself contacts no server: it passes your cards and messages to the app as small files in Agent
Herder's folder on your computer. What the agents read goes to the AI provider you signed in to, under its terms.
Details: https://agentherder.com/legal/privacy

Made by Augmented Mind AB, Helsinki, and published in the generativereality plugin marketplace. This plugin's files
are under the MIT licence.
