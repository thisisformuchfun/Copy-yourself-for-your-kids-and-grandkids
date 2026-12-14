# Archive format (draft)

Status: draft, version 0. Nothing reads or writes this yet; it will change
while phase 1 is built.

The archive is one folder per subject. It must stay readable with nothing
but a file browser, a text editor, and an audio player. The app is a
convenience on top of it, never a requirement.

## Rules

- **Source material is append-only.** Recordings and transcripts are never
  edited in place. A correction is a new file that points at what it corrects.
- **Derived files are disposable.** Anything under `derived/` can be deleted
  and regenerated from the rest.
- **Plain, long-lived formats only.** UTF-8 Markdown and JSON for text;
  FLAC or WAV for audio masters (a compressed copy may sit beside them).
- **Every file says where it came from**: who spoke, when, and in which
  session.

## Layout

```
archive/
  manifest.json            subject, format version, created date
  README.txt               plain-language note for whoever finds this folder
  sessions/
    2026-12-14-01/
      session.json         date, topics, participants, privacy, audio file
      audio.flac           raw recording, if spoken
      transcript.md        turn-by-turn transcript with timestamps
  letters/
    for-maya-18th-birthday/
      letter.json          recipient, release condition, privacy
      letter.md            written text, and/or
      audio.flac           recorded message
  corrections/
    2026-12-20-01.md       what the persona got wrong, and the subject's fix
  people.json              people mentioned: name, relation, redaction flag
  derived/
    profile.md             persona profile generated from everything above
    coverage.json          which parts of the subject's life are covered
```

## Transcript

One Markdown file per session. Each turn carries the speaker and a
timestamp into the audio, so any quoted passage can be played back:

```
## [00:04:12] Subject
We left the farm in the spring of 'sixty-one. My father never said why.

## [00:04:31] Interviewer
What do you think the reason was?
```

A passage is cited as `sessions/<id>/transcript.md` plus its timestamp.

## Privacy

`session.json` and `letter.json` carry a `privacy` field set by the subject:

- `open`: usable by the persona and visible to descendants.
- `persona-only`: informs the persona, but is not quoted or shown.
- `sealed`: neither used nor shown until its release condition is met.

Release conditions (a date, a milestone, after death) are recorded now, even
though enforcing them is a later phase.

## Open points

- Whether to encrypt sealed items at rest, and who holds the key.
- Video masters: format and whether they belong in the same folder.
- How imported material (letters, photos, email) is laid out in phase 2.
