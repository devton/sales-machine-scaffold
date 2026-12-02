---
name: sales-machine-scaffold-proposal
description: "apply the product to one prospect's business under the prospect's brand: a self-contained proposal canvas with lanes of screens, gaps, options A/B/C, the sales machine run on the prospect and the open questions only they can answer."
---

# proposal

`id: sales-machine-scaffold.workflow.proposal`

- **Goal:** one proposal per prospect that shows the product working for that prospect's business,
  under the prospect's brand, with the gaps, a recommended option and the sales machine run on the
  prospect, so the owner can decide in one read whether to build a pilot.
- **Scope:** applies when the owner names a prospect (a company, a product, an idea) or an access
  request in the assisted lane asks for its own version of the product. Writes only under
  `sales-machine/proposals/`. Does not build the pilot, contact the prospect, publish the canvas or
  take screenshots of a running product: those are hand-off items.
- **Triggers:** "proposal for <prospect>", "do the same for <prospect>", "simulate the product and the
  sales machine for <prospect>", "could <prospect> use it?", `proposal <slug>`.
- **Inputs:**
  - the owner's message verbatim (it frames the use; `narrative` captures it first);
  - a local snapshot of the prospect's pages in `sources/prospects/<slug>/` (page text, styles with
    colors and fonts, logo files); no snapshot = the owner's description, every assumption marked;
  - `config.proposals.capabilities` (local file: what the product does today, by area, with switches);
  - `product-map.md` ledger, `positioning.md`, `machine.md`, `loops.md`;
  - `proposals/index.json` and `proposals/gaps.json` (earlier proposals, rejected ideas, known gaps);
  - screenshots as local files, when the owner provides them (otherwise slots).
- **Invariants:**
  - All global rules. Product claims come from the product ledger (`F-...`); prospect claims come only
    from the prospect's own pages (prospect ledger `P-01..`). Anything else (prices, names, volumes)
    is an example labelled "example, not confirmed" and listed in the open questions.
  - **Proposal first:** nothing is built, pushed or sent before the owner picks an option.
  - **Brand from the prospect's files:** official logo, colors and fonts read from its styles; a
    variant you made is said to be yours.
  - **Real UI only:** existing screens come from the product with the prospect's brand applied by
    configuration; new screens reuse the product's layout and are tagged `new`; a gap is never drawn
    as working. A live product that already works is shown as it is, never redesigned.
  - **Both sides:** a landing lane, a buyer lane and an operator lane, plus the today lane.
  - **Prospect material stays in `proposals/<slug>/`:** the prospect's name, brand and examples never
    reach articles, landing specs, the manual, the narrative chapters meant for others or any example.
  - One canvas per prospect, updated in place; previous versions kept in `history/`.
- **Procedure:**
  1. **Capture.** Run `narrative` on the owner's message (one beat, usually `thesis` or `decision`).
     Read `proposals/index.json`: reuse the latest canvas shape, do not repeat an idea the owner
     rejected, and flag any open proposal that addresses the same people (a platform and a seller on it).
  2. **Read the prospect.** From the local snapshot: what it sells and to whom, how it charges today,
     public prices, its call to action, brand (logo files, colors, fonts, radius, dark mode or not).
     Write the prospect ledger `P-01 | claim | source file | quote`.
  3. **Frame the use** in three lines: who pays whom, for what, how often. Pick the offer formats
     (`reference/proposal.md#offer-formats`) and map each to `config.proposals.capabilities`; what
     the product does not do yet is a gap. Lead with collecting and access; banking-like screens last.
  4. **Plan the screens:** 10-15 across the landing, buyer, operator and today lanes. Each: number,
     slug, title, tag, one-sentence description, would-be address on the prospect's domain, which
     capability or gap it shows.
  5. **Shot list or shots.** For each screen, the four shots (desktop/phone x light/dark): from local
     files when given, embedded inline; otherwise a slot plus a hand-off item "shoot screen N from the
     product in demo mode with the prospect's brand config".
  6. **Gaps and options.** Gaps table with a source for each (outside items stated as outside). Options
     A/B/C with exactly one recommended: A = the smallest pilot that delivers the core value under the
     prospect's brand. Append new gaps to `proposals/gaps.json` with this prospect's slug.
  7. **Run the sales machine on the prospect**, in miniature, inside the proposal: prospect ledger,
     personas with 2-4 B2B Elements of Value each (>= 1 from level 3/4), the promise (core value in
     the prospect's word), the six stages with the assisted lane, loops, three article ideas, a
     system-spec snippet for this prospect, and the narrative beat.
  8. **Pitch and questions.** A short pitch in the prospect's words ending in
     `config.access.primaryCta`; then the open questions from `reference/proposal.md#open-questions`
     that the pages could not answer, first among them "do they want to charge at all?" when the
     prospect sells nothing today.
  9. **Write** `proposals/<slug>/proposal.md` (the source: every section, every screen, ledger, gaps,
     options, machine, questions) and `proposals/<slug>/canvas.html` (one self-contained page built
     from it: inline CSS, light and dark, phone width, no external resource). Update
     `proposals/index.json`: `{slug, date, version, formats[], recommended, status, beat}`.
  10. **Rounds.** Each owner reply (narrow the scope, add a lane, fix colors, state the real goal) is
      a beat: keep the previous version in `history/`, update the same canvas, bump `version`.
  11. **Validation.** When the owner picks an option, record it in the index (`status: validated`) and
      add hand-off items: confirm the target project belongs to this prospect, build behind a switch
      that starts off, port generic pieces back to the base product without the prospect's brand.
- **Outputs:** `proposals/<slug>/proposal.md`, `proposals/<slug>/canvas.html`,
  `proposals/index.json`, `proposals/gaps.json`, a narrative beat, hand-off items in the report.
- **Review gate:**

  | Check | Pass when |
  |---|---|
  | Brand | Logo is the prospect's own file (or marked as yours); colors and fonts match its styles. |
  | Lanes | Landing, buyer, operator and today lanes present; every screen tagged `new` or `already exists`, with four shots or four slots. |
  | Collect first | The first buyer screens charge, pay and issue the invoice or receipt. |
  | Real UI | No gap shown as working; live screens not redesigned. |
  | Facts | Every product claim has an `F-` fact, every prospect claim a `P-` fact; every other value labelled as an example and listed in the questions. |
  | Words | `value-audit` clean: CTA from config, no `neverSay`, no `internalOnly` (your fees and revenue included), regulated topics only as their rule. |
  | Options | Gaps with a source each; exactly one recommended option. |
  | Machine | Prospect ledger, personas with value elements, promise, stages, loops, three articles, spec snippet, beat. |
  | Containment | The prospect's name appears only under `proposals/<slug>/`. |
  | Page | `canvas.html` passes the report self-check (no `<link`, `src="http`, `src="//`, `@import`, `url(`). |
- **References:** Reference: proposal (`reference/proposal.md`), Workflow: narrative, explore,
  position, machine, loops, value-audit, report.


---
Parent: [sales-machine-scaffold](../../SKILL.md) (config, global rules, references).
