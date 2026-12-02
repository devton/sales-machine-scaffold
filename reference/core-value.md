# Core value: say what is really being sold

Positioning and copy fail most often in one way: they describe something true about the product
(a side effect, a differentiator, the category acronym, a feeling) instead of **the one thing the
customer actually pays for**. The page reads fine, but nobody can say in one word what is on sale.

This reference is how `position`, `landing` and `value-audit` find that one thing, name it in the
buyer's word and lead every headline with it.

## 1. Find the core value

The core value is the deliverable the customer would cancel over if it stopped. It is a noun the
buyer can point at, not an adjective and not an outcome of an outcome.

Ask, in order, and write the answers in `positioning.md` under **Core value**:

1. **What do they pay for, every month or every deal?** Read pricing pages, contracts, the service
   description and the support process in the sources, not the marketing copy.
2. **What would they miss first if it stopped tomorrow?** That is the core value. Everything else is
   a feature of it, a proof of it or a side effect of it.
3. **What is the buyer's everyday word for it?** The word a director uses on the phone, not the
   category acronym the industry uses. The acronym or category goes in the eyebrow or subtitle, for
   technical readers to recognize.
4. **Who delivers it?** People, a product, a network. Say it plainly.

Then sort every candidate message into one of four buckets. Only the first one may be the headline:

| Bucket | What it is | Where it goes |
|---|---|---|
| **Core value** | the thing on sale, in the buyer's word | headline |
| Differentiator | what makes our version better than the usual one | subtitle or first section |
| Category | what the market calls it (often an acronym) | eyebrow or subtitle |
| Side effect | what the customer gets to do because of it ("focus on your business", "sleep at night") | body copy, never the headline |

## 2. Write the headline from it

- **Lead with the core value word.** The reader knows what is on sale before the second line.
- **Short.** About 2 to 6 words. If it needs a comma or a second sentence, it is two messages: keep
  the core value, move the rest to the subtitle.
- **Plain.** Words a non-specialist decider understands on first read. No acronym when the buyer
  has an everyday word for the same thing.
- **The subtitle does the explaining:** category + who delivers + the main differentiator, in one
  sentence.
- **Use the owner's words.** When the owner names the value or rewrites a headline, take their
  wording as written. Do not "improve" it back into a longer or cleverer line.

## 3. Plain wording

- **No inflated titles or adjectives** that are claims without proof: "senior", "world-class",
  "complete", "total", "next-generation", "cutting-edge", "best-in-class". Say who does the work
  ("specialists", "a specialized team") and let the ledger facts carry the proof.
- **No hype verbs** ("revolutionize", "transform", "empower", "unlock").
- Put each avoided word in `config.sayInstead` with its replacement so `value-audit` catches it
  everywhere, not only on the home page.

## 4. Anti-patterns (these read as generated copy)

Flag them in `value-audit` and rewrite around the core value:

- **The side-effect headline:** "We do X. You do the business." It sells what the customer gets to
  do, not what they buy.
- **The "not just" contrast:** "X that does Y. Not just Z." Leads with a differentiator against a
  competitor the reader did not ask about.
- **The mirrored pair:** two short sentences with the same rhythm ("We watch. You rest."). Fine
  once in a body; never as the main promise.
- **The acronym headline:** the category acronym as the hero when the buyer has a plain word.
- **The long hero:** headline over about 8 words, or a hero plus subtitle over about 30 words.

## 5. Owner check

The core value is a decision, not a draft. `position` proposes it with the four-bucket table and up
to three headline options (each 2-6 words, the core value word first) and asks the owner to pick or
rewrite **before** landing specs, articles or the manual are written. Until the owner confirms,
`positioning.md` marks it `[to confirm]` and the report lists it as the first hand-off item.

## Worked example (anonymized, from a real run)

A managed security provider. The first drafts went through three wrong buckets before the owner
corrected them:

| Draft headline | Bucket | Why it missed |
|---|---|---|
| "We stay on call in your environment. You run the business." | side effect | sells what the customer gets to do, not what they buy |
| "A 24x7 SOC that contains the attack. Not just alerts." | differentiator + acronym | "SOC" is industry jargon; the line argues against competitors |
| "24-hour on-call against attacks. Detected, isolated." | core value, too long | right word, but two messages in one line |
| **"Your on-call, by specialists"** | **core value** | the thing on sale ("on-call"), who delivers it, 4 words |

Subtitle: "24/7 SOC on-call on the tools you already have, with the first containment included."
It carries the category (SOC), the differentiator (first containment) and the integration fact.
"Senior" was replaced by "specialists" / "specialized team" everywhere. In the original language
the core value word was the everyday term for a duty shift ("plantão"); find the equivalent word
in the content language, never translate the acronym.
