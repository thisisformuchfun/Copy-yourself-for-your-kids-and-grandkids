# Goal

> While a person is alive, capture them at the highest fidelity we can —
> their voice, their stories, and the way they think — into an archive that
> their family owns and that will still be readable in 100 years. From that
> archive, render a persona their descendants can talk to, and rebuild that
> persona whenever better models exist.

## Why it is framed this way

Most of what makes a person is lost within two generations of their death.
Photos and letters survive; the way they told a story or gave advice does not.

The person's time is the only thing that runs out. Models, synthetic voices,
and avatars will be far better in ten years, but none of that helps if the
raw material was never recorded. So this project puts capture first and
treats every AI output as replaceable. The archive is the product. The
persona is one rendering of it.

## Principles

1. **Capture now, render later.** Raw recordings and transcripts are the
   product. Persona profiles, embeddings, voice models, and avatars are
   derived, and can be thrown away and regenerated.
2. **The family owns a plain folder.** The archive is audio files, Markdown
   transcripts, and JSON manifests in a documented layout
   (see [docs/archive-format.md](docs/archive-format.md)). It is readable
   with no software from this project and can be copied to a USB stick.
3. **Never pass a guess off as a memory.** The persona separates what the
   person said (with a link to the recording), what it paraphrases from the
   record, and what it is extrapolating. If the record has nothing, it says so.
4. **The persona is not the person.** It says so plainly to descendants,
   including children. It is a way to meet an ancestor, not a claim that
   they are still here.
5. **The subject decides.** They control what is recorded, what is private,
   who can access what, and when it is released. People mentioned in their
   stories can be redacted.
6. **Rough edges stay.** Contradictions, bad opinions, and unfinished
   stories are part of the person. Nothing is smoothed over.

## What gets captured

- **Life stories**, by era and by person (parents, spouse, each child).
- **How they think**: answers to dilemmas, opinions, what they changed their
  mind about, what they would tell a grandchild facing a specific problem.
- **Voice and manner**: raw audio of every spoken session, sayings, jokes.
- **Letters to the future**: messages the subject writes or records directly
  for a named person or a milestone (18th birthday, wedding, first child).
  These are the person's real words, so they carry no risk of fabrication.
- **Corrections**: the subject talks to their own persona and fixes what it
  gets wrong. Each correction goes back into the archive.
- Later: documents, photos, email and social exports, and interviews with
  family members about the subject.

## What descendants should eventually be able to do

- Chat with the persona by text.
- Talk to it by voice, and call it on the phone.
- Video call a lifelike avatar speaking in the ancestor's voice.
- Hear from it unprompted on birthdays and milestones, the way a living
  relative would reach out.
- Browse the real archive behind it: the recordings, stories, and letters,
  not only the AI's version of them.

## Phases

### Phase 1: the interviewer and the archive

For one subject, run by one family, on their own machine.

- A local web app where the subject talks or types with an AI interviewer.
  Spoken sessions keep the raw audio and a transcript.
- The interviewer is adaptive. It keeps a coverage map of the subject's
  life, picks up where the last session ended, asks follow-ups, and does not
  repeat what it already knows.
- Each session is written to the archive folder as it happens.
- After each session, a persona profile is regenerated from the whole
  archive (facts, people, values, speech patterns, open gaps).
- A "talk to them" chat that answers from the profile and the full corpus,
  labelling each answer said / paraphrased / guessed, with links to the
  source passage.
- A "letters to the future" page for directly written or recorded messages.

Not in phase 1: voice cloning, avatars, phone calls, proactive messages,
document and photo ingestion, multiple families, accounts for descendants,
release rules.

### Later phases

2. **Ingestion**: letters, journals, photos, email and social exports,
   existing recordings, interviews with relatives.
3. **Fidelity loop**: held-out tests (hide a real answer, ask the persona,
   compare), with the subject and family scoring "does this sound like me".
4. **Voice**: cloned voice from the recorded audio; spoken conversations.
5. **Descendant access and release rules**: per-person access, release on a
   date or milestone, an executor role, delivery of letters to the future.
6. **Proactive presence**: birthdays and milestones. Opt-in by the
   descendant, real letters before generated messages, easy to switch off.
7. **Phone and video avatar.**

## Decisions

- **Self-hosted, single family first.** A hosted service can be added later
  on top of the same archive format.
- **Model**: Claude through the Anthropic API, behind a small interface so
  the model can be swapped as models change over the decades.
- **Phase 1 stack**: Python with FastAPI, a plain HTML/JS front end, browser
  microphone recording, and local speech-to-text behind a pluggable
  interface. No database; the archive folder is the store.
- **Money and legal custody** are not a concern while self-hosted. They are
  revisited only if a hosted service is built.

## How we will know phase 1 works

1. A subject completes a spoken session; the audio file and transcript
   appear in the archive folder and are readable without the app.
2. A second session, days later, continues from the first and does not
   re-ask answered questions.
3. Asking the persona something the subject said returns a faithful answer
   marked "said", linking to the exact passage.
4. Asking something the subject never covered returns an answer marked
   "guessed" or a plain "I never talked about that", never an invented memory.
5. Deleting the persona profile and regenerating it from the archive alone
   produces a working persona again.
