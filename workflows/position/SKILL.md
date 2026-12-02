---
name: sales-machine-scaffold-position
description: "one positioning everyone writes from: who we talk to first, the promise, personas, principles and say/never-say."
---

# position

`id: sales-machine-scaffold.workflow.position`

- **Goal:** one positioning everyone writes from: the core value (what is really being sold), who we talk to first, the promise, personas, principles and say/never-say.
- **Scope:** applies to brand positioning and its updates. Does not design the funnel.
- **Triggers:** "position the product", "who do we talk to", "rewrite the promise", persona matrix work.
- **Inputs:** `product-map.md`, `config.product.coreValue`, `config.flagship`, `config.personas`, `config.lanes`.
- **Invariants:** the promise and every headline lead with the core value, in the buyer's everyday
  word (not a side effect, a differentiator or a category acronym); headlines are short (about 2-6
  words) and plain (no inflated titles like "senior" or "complete"); the tagline says what the
  product does (category + outcome), not a vague result; each headline benefit maps to one value
  element; personas come from real use, not wishes; when the owner names the value, their words win.
- **Procedure:**
  0. **Core value** (`reference/core-value.md`): what the customer pays for and would miss first if
     it stopped, named in the buyer's everyday word, plus who delivers it. Sort every candidate
     message into core value / differentiator / category / side effect; only the core value may be
     the headline. Propose up to 3 headlines of 2-6 words with the core value word first, and ask the
     owner to pick or rewrite before any landing, article or manual is written. Until then it is
     `[to confirm]`.
  1. **Flagship customer:** the one the home page talks to first (who, what they lose today, what
     changes). Everyone else comes after.
  2. **Promise:** one sentence "we do X so you stop Y", where X is the core value, plus 3-5 tagline
     options; recommend one and say why. The promise is not a side effect ("you focus on your
     business") nor a contrast with competitors ("not just Y").
  3. **Persona matrix:** persona | job to be done | lane | first value moment | elements of value |
     proof (ledger fact). Flag overlaps (two personas with the same job) and propose a merge.
  4. **Headline facts:** 3-5 short benefit labels (about 20 characters) each with "what it means for who decides".
  5. **Principles:** sell ease and peace of mind to the decider, show before it runs, job over
     feature, tone rules, the access model (CTA).
  6. **Say / never-say table** from `neverSay`, `sayInstead`, `regulatedTopics`, `access`, plus the
     inflated words found in the sources ("senior", "complete", "world-class"...) with a plain
     replacement ("specialists", "specialized team"); add them to `config.sayInstead`.
  7. Keep the lane split internal: pages do not show "lanes", the team uses them to serve.
- **Outputs:** `positioning.md`.
- **Review gate:** core value named in one buyer word, sorted against differentiator, category and
  side effect, and confirmed by the owner (or `[to confirm]` and first in the hand-off); promise and
  recommended headline lead with it; every benefit has a ledger fact; at least one level 3 or 4
  element per persona; no forbidden or inflated word; flagship appears before any other persona.
- **References:** Workflow: explore, Reference: B2B Elements of Value, Reference: core value (`reference/core-value.md`).


---
Parent: [sales-machine-scaffold](../../SKILL.md) (config, global rules, references).
