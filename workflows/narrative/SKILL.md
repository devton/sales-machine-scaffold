---
name: sales-machine-scaffold-narrative
description: "build the product as a narrative: every loose owner message becomes a verbatim entry, numbered points and beats that version the sales machine, chapters at each turn, and one story told from it."
---

# narrative

`id: sales-machine-scaffold.workflow.narrative`

- **Goal:** the product is built as a story the owner tells in loose messages. Every message that
  changes the product becomes a dated, verbatim, versioned entry; every change it causes in the
  sales machine (and outside it: code, screens, deploys) is linked back to it; the turns are
  grouped in chapters; and the whole thing can be told again, in order, as a case.
- **Scope:** runs FIRST whenever an owner message carries a thesis, a decision, a correction, a
  name, a rule or a "not now", before the workflow that applies it (`position`, `explore`,
  `landing`, ...). Also runs on demand to tell the story, and once in `backfill` mode to rebuild
  the narrative of a product that was built before this workflow existed. It does not decide
  positioning or write customer content: it routes each beat to the workflow that owns the file.
- **Triggers:** any owner message that changes the product; "tell the story", "how did we get
  here", "the case of the sales machine", "open a chapter", "narrative as product";
  `narrative backfill` for an existing workspace.
- **Inputs:** the owner's message(s) verbatim with their local time; `sources/owner-brief.md`;
  `narrative/beats.json`; the version header of each workspace file; links to what was built
  (pull requests, artifacts, deploys) when the message or the thread gives them;
  `config.narrative` (see Reference: narrative).
- **Invariants:**
  - **Verbatim first.** The owner's words go into the brief exactly as sent (typos included) before
    anything is interpreted. They are never paraphrased there, never edited, never deleted.
  - **Append-only numbering.** Points `B<n>` and beats `N-<nnn>` are never renumbered or reused. A
    version number is never used twice for the same file.
  - **Turns stay in the story.** A beat the owner later reverses keeps its record with status
    `turned` and `turnedBy`; the file it changed keeps its old version in `history/`.
  - **One change, one version.** A file changed by a beat is copied to `history/` first and its
    header names the new version, the date, the beat and the previous file. `history/` stays local:
    it is never committed, zipped or shared.
  - **Built is not live.** A beat can be built (merged, deployed) while the content still says
    nothing about it: rollout honesty (global rule 3) decides what customers read, not the beat.
  - **Later and internal stay out.** Beats of kind `later` or `internal` never feed customer
    content; `value-audit` treats a sentence that sells one as a rule finding.
  - Times in the owner's time zone (`config.narrative.timezone`). No secrets, keys, wallet
    addresses or personal data in any narrative file.
- **Procedure:**
  1. **Capture.** Read the owner's messages together (several short messages in a row are one
     entry). Append one `## Addendum (<date>, <time or time range>)` section (heading in the team
     language, e.g. `## Complemento (...)` in Portuguese) to `sources/owner-brief.md` with each message as a `>` quote, unchanged. If the message came from
     somewhere other than the brief's usual channel (another thread, a call note), say where in
     one line under the heading.
  2. **Points.** Under the quotes, extract atomic points `- B<n>. <one sentence>`, continuing the
     numbering. One point = one claim the owner made (a fact, a choice, a word, a rule). Write what
     the owner said, not what you think it implies; implications go in the beat.
  3. **Beat.** Group the new points by intent into beats and append them to
     `narrative/beats.json` (schema in Reference: narrative). Give each beat one `kind`
     (`thesis`, `decision`, `correction`, `form`, `name`, `rule`, `later`, `internal`), a one-line
     `summary`, and the chapter it belongs to. If a beat reverses an earlier one, set the earlier
     beat to `turned` with `turnedBy`, and say in the new beat's summary what it turned.
  4. **Route and version.** For each beat, list the workspace files it changes and run the workflow
     that owns each one (`thesis` and `name` -> `position`; facts -> `explore`; pages -> `landing`;
     rules -> `setup` for `config.json`, then `value-audit` on every file). Before each change, copy
     the file to `history/<path with / as _>-<date>-v<N>[-<slug>]` (the slug names a thesis that may
     be undone, e.g. `-<thesis-slug>`), then write the new version with the header line
     `Version <date> (v<N+1>): <why>, <beat ids>. Previous: history/<file>.` (in the team
     language) Record
     `{file, history, to}` in the beat's `versions`.
  5. **Link what was built.** When the beat leaves the sales machine (a pull request, a deploy, an
     artifact, a design-system piece), add `{kind, ref, title, at}` to the beat's `built`. A built
     beat whose feature is not live keeps its content marked rolling out or omitted.
  6. **Chapter.** A `thesis` beat, or an owner message that names a new direction, closes the open
     chapter and opens a new one in `narrative/chapters/<nn>-<slug>.md` (template in Reference:
     narrative): the sentence that names it, the period, the quote that opened it, before -> after
     (the positioning lines that changed), its beats, the versions, what was built, the turns, what
     was left for later, and what is still `[to confirm]`. Every other beat goes into the open
     chapter and updates it. Two chapters may run at once when the owner opens two directions in
     parallel (two threads); each beat still belongs to one.
  7. **Tell.** Rewrite `narrative/narrative.md`: one short paragraph per chapter in order, each
     ending with what it left built, then "Where we are" (the current promise, the open chapter)
     and "Loose threads" (open `later` beats and `[to confirm]` items). Written in the content
     language, for the owner and the team; internal beats are told as internal. It is the source
     for the report's Narrative section and for any "how we built it" case.
  8. **Backfill mode** (once, for a product built before this workflow): rebuild the beats from the
     brief, the version headers and file dates in `history/`, and the list of merged pull requests.
     Mark every rebuilt beat `"source": "backfill"`. Where a change exists in the files but its
     words are not in the brief, find the owner's message (thread, chat) and capture it as in step 1
     with the note "captured in backfill"; if it cannot be found, keep the beat with
     `"quote": "[to confirm]"` and list it as a gap.
- **Outputs:** `sources/owner-brief.md` (appended), `narrative/beats.json`,
  `narrative/chapters/<nn>-<slug>.md`, `narrative/narrative.md`, the versioned workspace files and
  their `history/` copies, and the report's Narrative section (`report`).
- **Review gate:**
  - every new owner message is in the brief verbatim, with date and time, before any file changed;
  - every point belongs to exactly one beat, and every beat cites at least one point;
  - every file changed in this run has a `history/` copy and a version header naming the beat, and
    no version number repeats for a file;
  - every `turned` beat names the beat that turned it, and that beat exists;
  - no `later` or `internal` beat feeds a sentence in customer content (`value-audit` clean);
  - built-but-not-live beats are not presented as live anywhere;
  - `narrative.md` has one paragraph per chapter, in order, and matches the chapter files.
- **References:** Reference: narrative (`reference/narrative.md`), Workflow: position, Workflow:
  explore, Workflow: value-audit, Workflow: report, Global hard rules 2, 3 and 11.


---
Parent: [sales-machine-scaffold](../../SKILL.md) (config, global rules, references).
