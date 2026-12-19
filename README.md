# generativereality/plugins

Claude Code plugin marketplace for [generativereality](https://github.com/generativereality).

## Install

```bash
/plugin marketplace add generativereality/plugins
```

## Plugins

| Plugin | Description | Install |
|--------|-------------|---------|
| [cctabs](https://cctabs.com) | Claude Code tab manager. Terminal tabs as the UI, no tmux. | `/plugin install cctabs@generativereality` |
| [browser-automation](https://github.com/generativereality/browser-automation) | Browser automation for Claude Code. Persistent Chrome profile, CDP connection. | `/plugin install browser-automation@generativereality` |
| [mytranscriber](https://mytranscriber.app) | Local audio/video transcription via My Transcriber CLI. On-device Whisper, no cloud. | `/plugin install mytranscriber@generativereality` |
| [review-md](https://github.com/generativereality/review-md) | Markdown → one self-contained styled HTML file. Mermaid inlined at build time, dark mode, print stylesheet. | `/plugin install review-md@generativereality` |
| [revenueassistant](https://therevenueassistant.com) | Work on deals, the pipeline and the CRM with The Revenue Assistant (https://therevenueassistant.com), the private sales assistant that runs on the person's own computer and their own Claude Code. | `/plugin install revenueassistant@generativereality` |
| [revenuemagnet](https://revenuemag.net) | Grow a product with Revenue Magnet (https://revenuemag.net), the growth system an agent builds and keeps for the person, on their own computer and their own Claude Code. | `/plugin install revenuemagnet@generativereality` |
| [mindmymoney](https://mindmy.money) | Your own money, worked on in Mind My Money (https://mindmy.money), the app that goes through your bank statements for you. | `/plugin install mindmymoney@generativereality` |
| [clerkai](https://clerkai.eu) | A small business's bookkeeping prep, done in Clerk.AI (https://clerkai.eu), the app that gathers each period's statements and receipts and drafts the email to the accountant. | `/plugin install clerkai@generativereality` |
| [rememberthis](https://rememberthis.ai) | Your own life, from your photos, voice memos and notes, with Remember This (https://rememberthis.ai). | `/plugin install rememberthis@generativereality` |
| [agentherder](https://agentherder.com) | Run several Claude Code agents at once with Agent Herder (https://agentherder.com): their questions come to you as cards on your Mac and phone, and nothing goes out in your name until you say Go. | `/plugin install agentherder@generativereality` |
| [exercise-log](plugins/exercise-log) | Keep a training log from what you say you did, and the next test on a program with levels such as Calisthenics Tree. Never health advice. | `/plugin install exercise-log@generativereality` |
| [atyourservice](https://atyourservice.ai) | Ask Claude Code to keep track of something in your life (work, home, the kids, money) and this companion skill hands it to the At Your Service app on your computer, which asks you one question at a time. Needs the At Your Service app, installed separately. | `/plugin install atyourservice@generativereality` |

## Troubleshooting

### A plugin is missing, or stuck at an old version

`~/.claude/plugins/marketplaces/<name>` **is a git clone**, and
`claude plugin marketplace update` is a pull. Two failures look alike and have different fixes.

**Merely behind** — the plugin is missing or the version is old, and an update fixes it:

```bash
claude plugin marketplace update generativereality
claude plugin update <plugin>@generativereality
```

Worth doing unprompted: installed plugins lag silently and nothing says so. Measured 2026-09-17 on
one machine — `browser-automation` at 0.4.8 against 0.4.13, `cctabs` at 0.3.1 against 0.5.4.

**History diverged** — the update fails, or the plugin stays missing after a successful update.
This happens when this repo has been force-pushed (it has, to scrub an internal hostname from
public history): the local clone no longer descends from the remote, and a pull cannot reconcile
it. Reset rather than pull:

```bash
cd ~/.claude/plugins/marketplaces/generativereality
git fetch origin && git reset --hard origin/main
```

or throw the clone away:

```bash
claude plugin marketplace remove generativereality
claude plugin marketplace add generativereality/plugins
```

### "review-md isn't in the marketplace"

A cache from before **2026-08-22 19:28** genuinely does not contain it — the entry was named
`render-doc` until then, and that repo was deleted and recreated as `review-md`. So
`/plugin install review-md@generativereality` correctly reports it missing while this repo is
perfectly fine. Update the marketplace first; if that fails, it is the diverged case above.
