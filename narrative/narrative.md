# How sales-machine-scaffold was built

The story of this repository, told with its own `narrative` workflow (run once in `backfill`
mode). The owner's words are in [`owner-brief.md`](owner-brief.md), every beat in
[`beats.json`](beats.json), and each chapter in [`chapters/`](chapters/).

## 01 · A skill that builds a sales machine for any product

It started with one message on 22 November: take everything learned building a real sales machine
and its landing page, and turn it into a skill that any product can use, written in the
workflow-blueprint format and split into one workflow per step, with exploring the product as a
step of its own. One condition came with it: nothing in it may point back to the project it came
from. Within the hour the owner narrowed it further: the run ends on a single HTML audit report,
and the skill depends on nothing. Publishing to outside tools left the skill; a self-contained
report took its place. It left a skill, still as a proposal.

## 02 · The scaffold builds a system that an agent runs

Then the owner turned the idea around: the HCL was never meant to describe how the machine is
built, but the finished machine itself, an intelligent system an agent operates. The skill gained
the `system-spec` step, which writes the running machine (agents, routines, workflows, review
gates, stages, loops) as a spec that is not infrastructure. That same evening the skill became this
repository, its YAML was fixed, and the README learned to explain the spec, setup, what each step
produces and the frameworks behind the rules. A drawing of the machine was asked for at the top of
the README; it was first drawn as SVG and redone the same minute as a PNG illustration. The next
day a full run on a real open source product went into `examples/`, applied its owner's answer
(MIT, no paid offer) with the old versions kept in `history/`, and the README was rewritten for
non-technical readers, with the technical content moved to `docs/`. It left the repository as it
is used today.

## 03 · The product is built the way it is told

On 30 November the owner asked for the `narrative` workflow here too: every message that changes
the product is kept word for word, cut into points and beats, linked to what it changed, and grouped
in chapters, so the product can be told again as a story. The workflow was merged, and the owner
asked that the repository tell its own history with it. This folder is that first run.

## Where we are

The promise: a skill that turns a product's own files into a sales machine an agent can run, with
no dependencies, ending on one report, and that keeps the story of how the product got there.
Chapter 03 is open.

## Loose threads

- The owner's words behind the example run, the example's license answer and the README rewrite
  (pull requests #1, #2, #3) are `[to confirm]`.
- The conversation that first proposed HCL as a spec language is not in the brief.
