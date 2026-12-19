# Using Revenue Magnet from this session

Every skill for Revenue Magnet starts here. These are the steps all of Augmented Mind's apps share; the skill that sent you
here says what to do with them.

## 1. Find the app's command line

Call it `$CLI` below.

- **macOS:** `/Applications/Revenue Magnet.app/Contents/MacOS/revenuemagnet`, or the same under `~/Applications/`. Use the one that
exists (`ls`). In a session the app itself started, `revenuemagnet` is already on the PATH.
- **Windows:** `revenuemagnetd.exe` in the app's install folder: `%LOCALAPPDATA%\Programs\Revenue Magnet\revenuemagnetd.exe`, or for an install
made before October 2026 `%LOCALAPPDATA%\Revenue Magnet\revenuemagnetd.exe`.
- **Neither exists:** Revenue Magnet is not installed. Say so and give the download page, https://revenuemag.net. Never install it
yourself.

**Is it new enough?** `"$CLI" --help` works on every version: it must list an `app` line
(macOS: `"$CLI" --help | grep -qE '^\s+app\s'`; Windows: `& $CLI --help | Select-String -Quiet '^\s+app\s'`).
If it does not, the installed Revenue Magnet is older than this skill. Say so, ask the person to update it (the app's own
*Check for Updates*), and do not run `app` or `tool`: on an older version they open the app's window instead of
answering.

Every app tool is `"$CLI" tool <name> key=value …` (`"$CLI" tool list` lists them, `"$CLI" tool help <name>`
explains one). For anything with prose in it, write the arguments as one JSON object to `.tmp/args-<session>.json`
with your Write tool, where `<session>` is a name of this session's own (this tab's name, or a short word you pick
once and keep): other sessions share the vault's `.tmp/`, and a shared file is overwritten between your Write and
your run. Then run `"$CLI" tool <name> '@.tmp/args-<session>.json'` (quoted: PowerShell reads a bare `@` as
splatting). The shell check refuses inline JSON, a heredoc of JSON and a `$` in double quotes.

## 2. Is the app running, and where is the vault?

`"$CLI" app status` prints JSON: `app_path`, `running` (a daemon serves this vault), `vault` (by default
`~/AI/`, or `~/Revenue Magnet/` for an install from before December 2026) and `first_run`. Run every other command from the vault folder.

If `running` is `false` and the task needs the app (anything that starts or steers work, or shows it to the person),
run `"$CLI" app start`: it opens Revenue Magnet the way a person does and waits for it, up to two minutes.

## 3. First run

`first_run.state` in `app status`:

- `not_started`: run `"$CLI" app start`. Revenue Magnet begins first run and shows its first question; then run
`app status` again.
- `waiting`: Revenue Magnet's first question is showing. Ask the person **that question, in its words**
(`first_run.question`; `first_run.note` is what the app says around it). You may help them answer: look at what
this session can already see (the repo it is in, a site, a folder they name) and suggest an answer, but the
answer is theirs. Write their answer to `.tmp/answer.md` and run `"$CLI" app first-answer @.tmp/answer.md`. The
app takes it as if it was typed in its window and starts its first work; tell the person they can watch it in
Revenue Magnet.
- `answered`: first run is behind them. Go on to step 4.

**Before any work: `consent` in `app status`.** `pending` means the person has not yet answered Revenue Magnet's card
that says what an agent working as them can do. Nothing starts until they do: every round and every note is
refused. Tell them to open Revenue Magnet and answer that card (it shows during first run), then run `app status` again.
Never answer it for them. `answered` means go on.

## 4. Hand the work to the app

The work runs in Revenue Magnet's own sessions, so it shows in the app, keeps the vault's rules and can be continued
there. Ask first, and if the person would rather not use the app, help them in this conversation as usual.

1. Write `{"cadence": "growth-round", "map": "<the map's slug>", "note": "<the person's request, in their own words, and anything
this conversation knows that the work needs: links, file paths, where the team keeps its work>"}` to your
arguments file, then run `"$CLI" tool trigger_dreamer '@.tmp/args-<session>.json'`. A round that is already
running for that map gets the note; otherwise a round starts with it. The answer says which happened, and an
error means the note did not arrive.
   Each map has its own round, and a note never goes into another map's. The map is its folder under
   `Notes/revenuemagnet/maps/`; `"$CLI" tool round_status` lists the rounds running and their maps. For a
   product with no map yet, create it first: `"$CLI" tool create_map name="…" site="…" shared="…"`
   (`shared` is where the team keeps its work, when this conversation knows it: the round then uses it
   without asking), which answers with its slug.
2. The round asks its questions as cards, which the person answers **in Revenue Magnet** (or its phone companion): tell them
a card is waiting there, and do not repeat it here, or they answer the same card twice. Only when they ask you to
take a card here, read it with `"$CLI" tool list_open_questions` and pass on their words with `answer_question`.
Never answer for them.
3. Anything more for the running round: `send_dreamer_message` with `{"text": "…", "map": "<the map's slug>"}`.

## 5. Where the work lives

When the conversation shows where the person or their team keeps its work (a Google Drive, OneDrive, SharePoint
or Dropbox folder, a repo, a drafts folder), say so in the note: Revenue Magnet works from that place.

## 6. Say what changed and where to see it

Tell the person what the app did and where to look in Revenue Magnet. Never say nothing leaves the computer: what the agent
reads goes to their AI provider under its terms.

## 7. Give work to one of Revenue Magnet's studios, from any session

A studio is one of Revenue Magnet's own long-running sessions with a remit (content, engineering, a product's work), kept in
its vault under `Notes/revenuemagnet/studios/<name>/`. Brief one the same way from this session or from **another app's session on
this computer** (another vault, another app's round or job), because `--vault` names Revenue Magnet's vault outright,
whichever vault the session you are in belongs to:

1. `"$CLI" app status` prints Revenue Magnet's `vault`. `"$CLI" tool --vault "<vault>" create_studio` (no arguments)
lists its studios and their queues.
2. Write `{"studio": "<its name>", "title": "<what is wanted, in a few words>", "brief": "<what is wrong or
wanted, how to reproduce it, what to hand back>"}` to `.tmp/args-<session>.json` (`"$CLI" tool help
studio_brief` lists the other fields), then run
`"$CLI" tool --vault "<vault>" studio_brief '@.tmp/args-<session>.json'`. It writes the brief into the
studio's queue and starts the studio's session with it, or hands it to the session already running; the answer
says which.

Never write a brief file into a studio's queue by hand: nothing starts the studio then. Never ask the person to open
or start a studio: the command does it. The studio asks the person what it needs with its own cards in Revenue Magnet.
