# At Your Service (https://atyourservice.ai)

A companion skill that hands what you want kept track of in Claude Code to At Your Service, the app
that keeps everything you have going on in one place: work, home, the kids, money.

## What this plugin does

It adds one skill to Claude Code. When you ask Claude to keep track of a part of your life (*"keep
on top of the kids' school messages"*, *"what did I promise people this week?"*, *"what is coming up
this week?"*), Claude hands the request to the At Your Service app in your own words, with what the
conversation already knows, such as where you keep the relevant files. The app works through each
part of your life in its own space and comes to you with one question at a time, in the app.

Sending, paying, cancelling and deleting happen in the app, not in the conversation. You sign in to
your own accounts yourself. AI makes mistakes, and every action it takes is your responsibility.

To do this, Claude runs the app's own command line on your computer: to check that the app is
installed and running, to start it if it is not running, to hand over the request, and to pass the
app's questions and your answers when you ask it to. If the app is not installed, Claude points you
to https://atyourservice.ai; the plugin installs nothing itself.

## You need

- At Your Service, for Mac or Windows: https://atyourservice.ai
- Claude Code

## Install

```
/plugin marketplace add generativereality/plugins
/plugin install atyourservice@generativereality
```

## Privacy

The plugin itself contacts no server: it passes your request to the app on your computer. What the
app reads goes to the AI provider you signed in to, under its terms. How the app handles your data:
https://atyourservice.ai/legal/privacy-policy

Made by Augmented Mind AB, Helsinki, and published in the generativereality plugin marketplace.
This plugin's files are under the MIT licence.
