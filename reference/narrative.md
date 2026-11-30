# Reference: narrative

Used by `workflows/narrative/SKILL.md`. "Narrative as product": the product is built the way it is
told. The owner talks in loose messages; each one is kept word for word, cut into points, grouped
into beats that change the sales machine, and the beats are grouped into chapters at every turn.
At any moment the story can be read in order, from the first message to the current promise, and
every line of the current positioning can be traced back to the message that caused it.

## From a loose message to a versioned entry

```
owner message (chat, thread, call)        "<the owner's words, as sent>"
  │ 1 capture: verbatim, dated            sources/owner-brief.md  ## Addendum (<date>, <time>)
  ▼
points B<n>                               B<n>. <one claim the owner made>
  │ 2-3 beat: kind + summary + chapter    narrative/beats.json  N-<nnn> thesis, chapter <nn>
  ▼
route to the owning workflow              position -> positioning.md
  │ 4 version: history copy + header      history/positioning.md-<date>-v<N>, header "v<N+1> ... N-<nnn>"
  ▼
built outside the sales machine           pull request, deploy, artifact   (beat.built[])
  │ 6 chapter: a thesis opens one         narrative/chapters/<nn>-<slug>.md
  ▼
told                                      narrative/narrative.md, report "Narrative" section
```

## Beat kinds

| kind | what the owner did | usually changes | sounds like |
|---|---|---|---|
| `thesis` | said what the product is, or who it is for | promise, flagship, category; opens a chapter | "our main customer is now <who>" |
| `decision` | chose between options (stack, access, payment, hosting) | `config.json`, product map, architecture | "payment goes through <option A>, not <option B>" |
| `correction` | reversed or tightened something already made | the file or screen it corrects; turns a beat | "there is still too much text" |
| `form` | said how it looks or behaves (screen, animation, flow) | landing specs, design system, code | "the first screen opens with <scene>" |
| `name` | chose or banned a word, a label, a CTA, a slogan | `sayInstead`, `neverSay`, CTA, positioning | "<old label> is now called <new label>" |
| `rule` | set a standing rule for content or tone | `config.json`, every file via `value-audit` | "we write for specialists, no explaining" |
| `later` | named something for the future | product map as planned; never in content | "<feature> comes later" |
| `internal` | named something that is not for customers | an internal section; never in content | "<module> is internal, not a product" |

A beat has one kind. When one message does two things (a decision and a name), make two beats.

## Beat status

| status | meaning |
|---|---|
| `applied` | the change is in the workspace (and built, if `built` is filled) |
| `turned` | a later beat reversed it; `turnedBy` names that beat; its versions stay in `history/` |
| `later` | recorded for the future; may already be built, but content does not sell it |
| `internal` | applied to an internal section only |
| `open` | the owner started it and it is still being worked on |

## `narrative/beats.json`

```json
{
  "product": "<config.product.name>",
  "timezone": "<config.narrative.timezone>",
  "chapters": [
    { "id": "<nn>", "slug": "<slug>", "title": "<the sentence that names it>",
      "from": "<ISO time>", "to": "<ISO time | null>", "status": "closed | open" }
  ],
  "beats": [
    {
      "id": "N-<nnn>",
      "at": "<ISO time with offset>",
      "points": ["B<n>"],
      "kind": "thesis",
      "summary": "<one line: what changed, and what it turned if anything>",
      "chapter": "<nn>",
      "versions": [ { "file": "positioning.md", "history": "history/positioning.md-<date>-v<N>", "to": "v<N+1>" } ],
      "built": [ { "kind": "pr | deploy | artifact | design-system", "ref": "<repo#n or url>", "title": "<title>", "at": "<time>" } ],
      "status": "applied | turned | later | internal | open",
      "turnedBy": "N-<nnn>",
      "source": "brief | backfill",
      "quote": "<only when the words are not in the brief yet, or [to confirm]>"
    }
  ],
  "gaps": [ { "what": "<missing quote, repeated version number, ...>", "fix": "<what to do>" } ]
}
```

## Config

Optional block in `sales-machine/config.json`:

```json
"narrative": {
  "owner": "<how the owner is named in the brief>",
  "timezone": "<IANA zone, e.g. America/Sao_Paulo>",
  "brief": "sources/owner-brief.md",
  "where": ["<where owner messages arrive: project chat, threads, calls>"]
}
```

Missing values: `timezone` defaults to the one in the owner's messages; `brief` to
`sources/owner-brief.md`.

## Version header and history names

- History copy: `history/<path with / replaced by _>-<YYYY-MM-DD>-v<N>[-<slug>]`, for example
  `history/landing_home.md-<date>-v4` or `history/positioning.md-<date>-v9-<thesis-slug>`.
- First line under the title of the new file, in the team language:
  `Version <date> (v10): <why>, N-<nnn>. Previous: history/positioning.md-<date>-v9-<thesis-slug>.`
- The copy in `history/` carries the number written in its own header (the version it was), and
  the new file takes the next one. `versions[].history` is that copy (null for a file's first
  version); `versions[].to` is the new number.
- A number is used once per file. A thesis that is tried and undone keeps its number with a slug;
  the next version takes the next number.

## Chapter template (`narrative/chapters/<nn>-<slug>.md`)

Write the labels in the team language.

```markdown
# <nn> · <the sentence that names the chapter>

- **Period:** <date, from - to, time zone>
- **Status:** closed | open
- **Opened with:** > <the owner's quote, verbatim, from the brief>
- **Before → after:** <the positioning or product line before> → <after>
- **Beats:** N-xxx (kind) <summary>, one per line
- **Versions:** <file vN -> vN+1>, ...
- **What was built:** <PRs, deploys, artifacts, design-system pieces>
- **Turns:** <beats turned in or by this chapter, and what turned them>
- **Later:** <later beats; built-but-not-live ones say so>
- **Open:** <[to confirm] items this chapter left>
```

## `narrative/narrative.md`

One short paragraph per chapter, in order, in the content language: what the owner said, what the
machine became, what was built. Then **Where we are** (current promise and open chapter) and
**Loose threads** (open `later` beats and `[to confirm]`). No beat ids in the prose; the chapter files
carry them. This file is the case: it is what someone reads to learn how the sales machine is used.
