---
name: sales-machine-scaffold-landing
description: "landing page specs that speak to the flagship customer first, then each persona and each integration."
---

# landing

`id: sales-machine-scaffold.workflow.landing`

- **Goal:** landing page specs that speak to the flagship customer first, then each persona and each integration.
- **Scope:** specs as local Markdown (sections, copy, which ledger fact backs each line). Building
  or changing a real site is a hand-off item; the skill never touches it.
- **Triggers:** "landing", "home page", "persona page", "integration page", "hero copy".
- **Inputs:** `positioning.md`, `product-map.md`, `config.integrations`, existing landing copy if given as a local file.
- **Invariants:** reuse what the current pages and the product already show before inventing a
  layout; any product depiction is described from the real UI; the hero headline is the core value
  from `positioning.md` (about 2-6 words, buyer's word first, no acronym, no side effect, no "not
  just" contrast); the subtitle carries category + who delivers + main differentiator in one
  sentence; pages are short: every section must earn its place.
- **Little text (word budget).** Count the visible words of every spec. Defaults: hero eyebrow <= 5
  words, headline <= 8 (the core value), subtitle one sentence <= 20, line under the CTA <= 12; each
  section a title <= 8 plus at most one lede <= 20; a card or step is a title plus one line <= 12;
  FAQ <= 4 questions with answers <= 25; the whole home <= 600 words. Let the product visual (a
  sample result, an animated diagram) carry the detail, and never repeat in a section what the hero
  visual already shows. When the owner says "too much text", cut (about half) rather than reword,
  and record the before/after word count.
- **Procedure:**
  1. If current pages are given, list what each says and which persona/element it serves.
  2. **Home:** hero with the core value headline and its subtitle, sized to fill the first screen
     (nothing cut off below it); 3-5 headline facts; one real product visual (described); the
     entry paths per persona; proof; a single primary CTA with its form. Aim for about 5-7 sections
     and short blocks of text; move catalogs, long FAQs and history to their own pages. No pricing,
     no lane labels.
  3. **Persona pages:** who it is for, what it does, the job, sections reused from product pages.
  4. **Integration sub-pages:** one per live provider: what a user can do with it, the steps it adds
     (named as the product names them), the products it goes well with. No fees or minimums. Skip
     sections that carry no value for the reader (e.g. a generic "how it works in 3 steps").
  5. Where there is a real choice, give A/B/C with a recommendation.
  6. Each spec: section | copy | words | backing fact id | value element, with the page's total
     words at the top; a section over budget is cut before the spec is written.
  7. **Owner edits win:** when the owner rewrites a headline or a word, apply it as written in every
     spec and add the replaced word to `config.sayInstead`.
- **Outputs:** `landing/home.md`, `landing/persona-<id>.md`, `landing/integration-<slug>.md`.
- **Review gate:** `value-audit` on every spec (including the core value check); hero leads with the
  core value in 2-6 words; CTA from config only; every line backed by a fact; no section without a
  reason to be on the page; every section and the whole page within the word budget.
- **References:** Workflow: position, Workflow: value-audit, Reference: core value (`reference/core-value.md`).


---
Parent: [sales-machine-scaffold](../../SKILL.md) (config, global rules, references).
