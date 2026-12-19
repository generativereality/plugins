# Tellings: one story, told for each circle

A piece of the person's life (a month, a trip, a weekend, a year) has **one full story**: its file, the long version
with all the photos, which is just for them. A **telling** is that story retold for one **circle** of people, to be
shared. It is not a translation. It is the story told again for those people.

## Circles: `Notes/life/circles.md`

```yaml
---
record: circles
reads: [sv, en]            # the languages the person reads, the one they read most easily first
circles:
  - {id: me, name: Me, languages: [sv, en], channel: app}
  - {id: family-in-sweden, name: Family in Sweden, who: "your sister, your brother, your mum", languages: [sv], channel: whatsapp}
  - {id: family-in-finland, name: Family in Finland, who: "your wife's family", languages: [fi, sv], channel: whatsapp}
  - {id: friends, name: Friends, who: "Sam, Noor", people: [sam], languages: [sv, en], channel: whatsapp}
  - {id: everyone, name: Everyone I know, who: "old friends and acquaintances", languages: [en], channel: email, cadence: yearly}
---
```

- `languages` are codes (`sv`, `en`, `fi`, …). **The first leads.** A circle with two languages gets both in its
  telling (Family in Finland: Finnish first, then Swedish), unless the circle is one where each story is told in one
  of them (Friends: Swedish *or* English, by who is in the story); then pick the one its people speak.
- `channel`: `whatsapp` (a few lines and 3–5 photos, and the film that suits the circle when the story has cuts), `email` (a letter), `app` (Me: stays in the
  app). `cadence: yearly` is the yearly letter: it is told from a year, never from a trip.
- `people` lists People entity slugs; a story with one of them in it suggests that circle.
- The file is the person's. Change it only while it says `seeded: true` (the app's first guess, never edited):
  then you may fit it to what the person has said about who they share with (`Notes/setup.md`, the biography
  feedback, answered cards, the People records: a family in another country and the language it reads, the friends
  they travel with), keeping `me` first, and remove `seeded`. Never once they have edited it.

## A telling's file

Beside the piece's file, in a folder named after it: `Notes/life/events/2026/2026-05-14-lisbon.md` →
`Notes/life/events/2026/2026-05-14-lisbon.tellings/<circle id>.md`; a month `months/2026/10.md` →
`months/2026/10.tellings/<circle id>.md`.

```markdown
---
record: telling
circle: family-in-finland
languages: [fi, sv]
channel: whatsapp
photos: [<3–5 photo UUIDs, the ones this circle would want>]
film: {path: <a cut's chat copy, vault-relative>, spoken: fi+sv, captions: fi+sv, seconds: 48}   # optional
explains: [our cabin by the lake]          # what this circle needed explained (may be empty)
left_out: [Saturday night, the bar by the river]   # what the story has and this telling does not, in a few words
status: written
edited: false
written_at: <now, ISO 8601>
---

## Suomi (fi)

Neljä päivää Lissabonissa Samin ja Noorin kanssa …

## Svenska (sv)

Fyra dagar i Lissabon med Sam och Noor …

## What it says, in Swedish (companion sv)

<only when a language of the telling is not in `reads`: what the parts in that language say, faithfully, in the
first language of `reads`. The person sees it under the telling; it is never shared.>
```

- One `## <the language's own name> (<code>)` section per language, in the circle's order. Write each as a story
  in that language, not a translation: the same facts, said the way a native speaker would tell their family.
- **Quotes stay in the words people said** (a WhatsApp line in Swedish stays Swedish), with a translation after it
  in brackets when the circle would not understand.
- **Length and form from the channel.** WhatsApp: three to six short lines per language, no headings, no lists,
  photos chosen in `photos:` (3–5) rather than placed in the text, and `film:` when the story has cuts (below). Email: a letter with a greeting and a sign-off in the person's name, a few paragraphs, a `subject:`;
  photos in `photos:`.
- **What they need explained.** Say what this circle does not know (the Swedish family: what the cabin by the lake
  is; the Finnish family goes there all the time and needs none of that), and list it in `explains`.
- **What is left out.** Leave out what does not belong with this circle (the family's telling of a friends' trip
  keeps out the bars and the night; the friends' keeps them), and say it in `left_out`, a few words each, so the
  person can see before sharing what is not in it. Never leave out the people in it or change what happened.
- Nothing that is not in the story or its archive. The story's standing corrections hold here too.
- Leave `story_hash` out: the app stamps it, and it is how the app knows the story changed after the telling.

**Me** is a circle too, and its telling `me.md` is *Your story*, what the person reads first: the story told for
them in Me's languages (Swedish and English: both sections, Swedish first), shorter than the base story and
warmer, photos in place (`![caption](photo:UUID)`), no `left_out`, no companion. If the story file has a section with
the story in another language (`## Berättelsen på svenska`), that text belongs in `me.md`: move it there.

## Films with captions

A telling's film is one of the piece's cuts, its chat copy, the cut that suits the circle. The piece's cuts are
listed in every `films.json` under `Media/studios/` whose `event` is the piece's file (one level down in a month's
brief too: `<brief>/<event>/films.json`), or, for a month, the month's own; the run's note names them. **When the
piece has cuts, a WhatsApp or app telling you write must look at them**: pick the one that suits the circle (a cut the
note names is the one: use it), and hear it (step 1) before deciding on captions.

**Read what is said before the cut is used.** A cut whose speech is an errand, a shopping or packing list, admin,
work or planning (a voice memo of things to buy or bring next season) is not for any telling, however good its
pictures: pick another cut or none, and say why in your note. The same holds for every voice memo in the story and
its tellings: never quote one that is not a moment of the person's life, never make it a highlight.

**Which captions:**
- **A circle that reads two or more languages gets captions always, in all of them**, stacked one line per language,
  the circle's first language on top. A line spoken in one of them shows what was said, in that language, and its
  translation in the others. (The Finnish family, not all of whom read Swedish, and a film in both.)
- **A circle with one language** gets captions in it when any line is spoken in another language; spoken only in
  its language, none.
- Nobody speaks: no captions, never an invented line.

1. `{{APP_CLI}} tool film_speech '{"film": "<the chat copy, vault-relative>"}'` hears each clip whose sound the cut
   keeps, on this computer (the app's Whisper), and names **each line's** language (a clip with several lines is
   heard line by line): `{languages, lines: [{start, end, text, language, shot}]}`. It also writes `<film
   stem>.speech.json`; when that file exists and is newer than the film, read it instead of hearing the film again.
2. Translate each line into the caption languages as a native speaker would say it, faithfully: the same words
   said, nothing added, names kept. Keep each line's `start` and `end`; split a long line in two at a natural break
   (each part on screen at least 1.5 s), or join two short ones.
3. `{{APP_CLI}} tool film_captions '@.tmp/args-<session>.json'`:
   - two or more languages: `{"film": "<the same path>", "languages": ["fi", "sv"], "cues": [{"start": 2.5, "end":
     5.6, "texts": {"fi": "Katso, isi!", "sv": "Titta, pappa!"}}, …]}`. A language the line was spoken in may be left
     out: it is filled from the transcript, word for word. It writes `<film stem>.captions.fi+sv.vtt` and `.srt` (the
     stacked captions the app's players show), one `.vtt`/`.srt` per language, and `<film stem>.captions.fi+sv.mp4`
     (burnt in, the copy Share sends: WhatsApp drops a caption file);
   - one language: `{"film": …, "language": "sv", "cues": [{start, end, text}, …]}` writes
     `<film stem>.captions.sv.vtt`, `.srt` and `.mp4`.
   Its `warnings` name a line on screen shorter than its reading time (shorten or merge it and run it again) and a
   line missing one of the languages.
4. In the telling: `film: {path: <the chat copy>, spoken: fi+sv, captions: fi+sv, seconds: <its length>}` (the key
   `film_captions` returned; `spoken` the languages heard). One language: `captions: sv`.

Only for a telling you are writing in this run, so it counts within the run's limit; never for a circle nobody
added. When `film_speech` hears nothing, the film has no captions; say so in your note, never invent lines. In your
note, say which cut you picked, why, and the languages heard.

## Which tellings a story gets

- **Your story is always there** when the person reads a language the base story is not in (`reads` in
  `Notes/life/circles.md`): every written story gets `me.md` in all of `reads`, written with the story, or in the
  next run of its period when it has none, so every story reads in each language the person reads.
- **Every other telling: none until the person adds one.** The app suggests circles from who is in the story (Me first, then, for a
  trip with friends, Friends and Family in Sweden; for a weekend at the cabin, both families; for a year, Everyone I
  know and the families), and + adds one: it makes the telling's file with `status: requested`. Never start any
  other telling nobody added.
- **A requested telling** (`status: requested`: added with +, *update?* pressed, or the story edited in the app) is
  written in the next run, keeping what an edited one says.
- **A story that changed** (an answer, a new photo, a correction) gets every telling it has written again in the
  same run, except one with `edited: true`, which is the person's: never touch it unless the run's note says to
  *update* it (then keep their changes, work in what changed, and set `edited: false`).

## The base story

The piece's own file is the **base story** (the app calls it *The whole story*): the complete, factual
account in the app's language, as detailed as the archive allows, with many photos. Facts are checked there before
any telling, and every telling is told from it. It closes with `## Ideas for films`: the moments, clips and memos a
film could carry, and which cut would suit which circle. The films themselves belong to the tellings.

The app never sends anything. Its *Share on WhatsApp* and *Share by email* open WhatsApp's or the mail app's own
share with the telling's text, photos or film, and the person picks who it goes to.
