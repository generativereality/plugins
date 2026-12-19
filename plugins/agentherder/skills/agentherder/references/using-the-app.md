# Using Agent Herder from this session

Every step for Agent Herder starts here. The skill that sent you here says what to do with them.

## 1. Find the app's command line

Call it `$CLI` below.

- **macOS:** `/Applications/Agent Herder.app/Contents/MacOS/agentherder`, or the same under `~/Applications/`. Use the
  one that exists (`ls`). In a session the app itself started, `agentherder` is already on the PATH.
- **Windows:** `agentherderd.exe` in the app's install folder: `%LOCALAPPDATA%\Programs\Agent Herder\agentherderd.exe`.
- **Neither exists:** Agent Herder is not installed. Say so and give the download page,
  https://agentherder.com/download/beta. Never install it yourself.

**Is it new enough?** `"$CLI" --help` must list an `app` line (macOS: `"$CLI" --help | grep -qE '^\s+app\s'`;
Windows: `& $CLI --help | Select-String -Quiet '^\s+app\s'`). If it does not, the installed Agent Herder is older than
this skill: ask the person to update it (the app's own *Check for Updates*), and do not run `app` or `tool`.

Every app tool is `"$CLI" tool <name> key=value …` (`"$CLI" tool list` lists them, `"$CLI" tool help <name>` explains
one). For anything with prose in it, write the arguments as one JSON object to `.tmp/args-<session>.json` in the
app's folder with your Write tool, where `<session>` is a name of this session's own (this tab's name, or a short
word you pick once and keep): other sessions share that `.tmp/`, and a shared file is overwritten between your Write
and your run. Then run `"$CLI" tool --vault "<vault>" <name> '@.tmp/args-<session>.json'` from the app's folder
(quoted: PowerShell reads a bare `@` as splatting). Don't put inline JSON, a heredoc or a `$` in double quotes on the
command line: the shell check refuses them.

## 2. Is the app running, and where is its folder?

`"$CLI" app status` prints JSON: `app_path`, `running`, `vault` (the app's folder, by default `~/AI/`) and
`first_run`. Pass that folder as `--vault "<vault>"` on every tool call, so the call reaches Agent Herder whichever
folder this session runs in.

If `running` is `false`, run `"$CLI" app start`: it opens Agent Herder the way a person does and waits for it, up to
two minutes.

## 3. First run

`first_run.state` in `app status`:

- `not_started`: run `"$CLI" app start`, then `app status` again.
- `waiting`: Agent Herder's first question is showing. Ask the person **that question, in its words**
  (`first_run.question`; `first_run.note` is what the app says around it). You may help them answer from what this
  session can see, but the answer is theirs. Write it to `.tmp/answer.md` and run
  `"$CLI" app first-answer @.tmp/answer.md`.
- `answered`: go on.

**Before any work: `consent` in `app status`.** `pending` means the person has not yet answered Agent Herder's card
that says what an agent working as them can do. Nothing is accepted until they do. Tell them to open Agent Herder and
answer that card, then run `app status` again. Never answer it for them.

## 4. Never say nothing leaves the computer

The cards and notes are files in the app's folder, and they reach the person's phone through the app's own pairing.
What the agents read goes to the AI provider the person signed in to, under its terms.
