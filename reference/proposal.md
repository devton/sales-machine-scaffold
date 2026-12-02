# Reference: proposal

Used by `workflows/proposal/SKILL.md`. A proposal shows the product applied to ONE prospect's
business, under the prospect's own brand, and runs the sales machine on that prospect, so the owner
can decide in one read whether to build a pilot. It is the assisted lane's main sales artifact: the
prospect sees their own business working, not a feature list.

Everything here was learned from proposals that were made, reviewed and corrected by an owner. The
"Learned the hard way" list at the end is the short version.

## Proposal first, build later

```
owner names a prospect ("do the same for <prospect>")      narrative: one beat, verbatim
  │ 1 read the prospect (local snapshot of their pages)     prospect ledger P-01..
  ▼
frame the use in three lines (who pays whom, for what, how often)  -> offer formats
  │ 2 plan screens per lane, prototype, shoot or slot
  ▼
proposals/<slug>/canvas.html   lanes, gaps, options A/B/C, sales machine, pitch, open questions
  │ 3 owner reviews: narrows, corrects, picks an option     same canvas, next version
  ▼
owner validates one option and names where to build        pilot (outside this skill)
  │ 4 generic pieces go back to the base product, brand-free
  ▼
gaps register updated -> product roadmap -> next proposal shows more "already exists"
```

Nothing is built, pushed or sent to the prospect before step 3 ends with an explicit choice.

## Offer formats

Frame every proposal with one or more of these. They are shapes of the offer, not features: map each
one to what the product does today (`config.proposals.capabilities`) and list the rest as gaps.

| Format | Who pays whom, for what | Typical screens |
|---|---|---|
| **Collect: one-off** | the prospect's customer pays the prospect for an order, a proposal or an invoice | public invoice or payment page, checkout, payment, confirmation, receipt |
| **Collect: recurring** | a fixed fee per cycle (plan, membership, retainer, tier) | plans, subscribe, cycle invoice, reminders before and after the due date, my subscription |
| **Collect: prepaid balance** | the customer tops up a balance that the prospect debits per use, with the customer's consent | balance, top-up, usage debited, statement |
| **Collect: store order** | a catalog of goods or services paid per order | catalog, product page styled per product, checkout, order, library or delivery |
| **Collect: usage** | usage measured outside the product is closed into a charge at the end of the cycle | usage import, month close with a hold rule for outliers, invoice |
| **Machine buyer** | a program (an agent, a script) pays per use within a spending cap the customer set | cap setup, top-up by the program, usage, cap reached |
| **Access** | paying opens access on the buyer's EXISTING account in the prospect's product | access page, pay, access open, access panel for the team (send again, close access) |
| **Release** | what is delivered once paid: files, a library, seats, content by level, a service project with stages | library, download, members area, project with stages |
| **Operate** | the prospect's team runs it: receivables, customers, new charge, reminders, products, admins, metrics | team panel, receivables, customers, new charge, products, admins |

**Customer portal** = Collect + Access + Release + Operate under the prospect's brand. It is the
default frame when the prospect sells to its own customers; banking-like features come last.

Access rule: link the payment to the account the buyer already has in the prospect's product (a
one-time code the buyer redeems there, or a signed event the prospect's system receives). Never ask
the prospect to move its users to your sign-in to get paid.

## Canvas anatomy

One self-contained page per prospect, in the prospect's language, readable in light and dark and at
phone width. Sections in this order:

1. **Header:** the prospect's official logo and one sentence: what the product does for this
   prospect, led by the core value in the prospect's word (collecting, access, delivery...).
2. **Lanes of screens**, one section per side of the flow:
   - **Landing lane:** the prospect's own page (or a section added to it) that sells the new offer
     and ends in the primary CTA. Proposals without it get sent back: start here.
   - **Buyer lane:** the prospect's customer (pay, get access or the goods, receipts, account).
   - **Operator lane:** the prospect's team (receivables, customers, new charge, reminders, products).
   - **Today lane:** what the product already shows with the prospect's brand, tagged "already exists".
   Each screen: number, title, tag (`new` or `already exists`), one-sentence description, the would-be
   address on the prospect's domain, and four shots (desktop and phone, light and dark) or four slots.
3. **Gaps:** what is missing | why it matters for this prospect | where it could come from. Items that
   live outside the product (for example a fiscal or regulated document, a payment method kept with the
   prospect's current provider) are written as outside, with who provides them.
4. **Options A / B / C**, exactly one recommended. A = the smallest pilot that delivers the core value
   under the prospect's brand; B = a narrower or faster alternative; C = the destination (the
   prospect's own customers also sell, a marketplace, an API-only path). Each: what ships, what the
   prospect gets, what it depends on, what stays open.
5. **Sales machine run on the prospect:** prospect ledger (P-01..), personas with their B2B Elements
   of Value, the promise, the six stages with the assisted lane, loops, three article ideas, the
   system-spec snippet for this prospect, and the narrative beat that started it.
6. **Pitch:** what the prospect gains, in the prospect's words, ending in `config.access.primaryCta`.
7. **Open questions:** only what the pages cannot answer (list below).

## Screens

- **Existing screens are real:** shot from the product running with sample data (demo mode) and the
  prospect's brand applied through configuration only.
- **New screens are prototypes** on the product's own layout, components and tokens, tagged `new`.
  Never draw a capability as working when it is a gap.
- **Live product first:** if the prospect (or the owner) already runs a version that works, shoot the
  live screens and add only the missing ones. Never redesign what is live.
- **Brand from the prospect's files:** logo from its own files, colors and fonts read from its styles.
  A variant you made (a dark logo, a dark theme the site does not have) is said to be yours.
- Sample values that the prospect did not publish (prices, names, volumes, IDs) are allowed only as
  examples, labelled "example, not confirmed", and each one is listed in the open questions.

## Open questions (ask once, only what the pages cannot answer)

1. **Do they want to charge at all?** A prospect that sells nothing today (free, open, donations)
   gets this first; the whole proposal depends on it.
2. **Prospect, partner or both?** Are they a buyer of the product, a channel that resells it, or a
   partner whose users we reach?
3. **Who receives the money:** which entity and account, and its registration data.
4. **Prices and cycles** (never taken from a guess).
5. **What stays where it is:** payment methods, fiscal documents or systems kept with the current provider.
6. **Conflicts:** another open proposal that addresses the same people (for example a platform and a
   seller on that platform). Say which pitch goes first.
7. Language, domain or subdomain, and who reviews the canvas on their side.

## Versions and rounds

- One canvas per prospect, updated in place. Each owner round (narrowing the focus, adding a lane,
  fixing colors) is a `correction` or `form` beat; the previous version is kept in `history/`.
- When the owner narrows the scope ("only the checkout"), cut the other lanes from the canvas instead
  of shrinking them: the canvas answers one question at a time.
- When the owner states the goal behind the ask ("it is so they can run X inside it, charging per use"),
  that is a `thesis` beat: re-frame the header, the formats and option A around it.

## After validation (outside this skill, hand-off items)

- Confirm the target project or repository belongs to THIS prospect before writing anything: names
  collide, and a pilot built in the wrong place has to be reverted.
- The pilot ships behind a switch that starts off; the prospect's brand comes from configuration only.
- Generic pieces (billing, receipts, access, store, team panel) go back to the base product without
  the prospect's brand or examples, as a patch per pilot change, never as a copy of the pilot.

## Gaps register (feeds the proposals loop)

`proposals/gaps.json` keeps every gap across prospects: `{id, gap, why, source, prospects:[slug], status}`
with status `open | planned | built | outside`. A gap needed by several prospects is a product idea
with its evidence attached; once built, the next proposal shows it in the today lane as
"already exists" and option A gets smaller. Internal: never shown to a prospect, never in content.

## Learned the hard way

- Start with a landing lane; the prospect buys a page its customers will see, not a back office.
- Collect first: the first screens charge, pay and issue the invoice or receipt; banking-like screens last.
- Both sides: a proposal with only the buyer lane is incomplete.
- Wrong brand colors get the canvas rejected; read them from the prospect's styles, never by eye.
- A live product that already works is shown as it is, with only the new screens added.
- Never show your own fees, revenue or margins in a proposal or in material about where the product applies.
- Never sell the absence of a regulated step; state the rule only inside the flow that needs it.
- Keep each prospect's name and material inside `proposals/<slug>/`; it never reaches articles,
  landing specs, the manual or a shared example.
- Owner words win: a narrowed scope or a renamed screen is applied as written.
