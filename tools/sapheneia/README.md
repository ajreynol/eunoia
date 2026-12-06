# sapheneia

*σαφήνεια — clarity; the lucidity of an account. Aristotle opens his treatment
of style with it: `ὡρίσθω λέξεως ἀρετὴ σαφῆ εἶναι`, let the virtue of style be
defined as being clear (Rhetoric III.2). It is the right word because it names a
property of the **account**, not of the thing accounted for. Eunoia is not
unclear. The description of it can be clearer, and that is what this project
works on.*

**Sapheneia investigates how to write a better Eunoia user manual.** It develops
a second account of the language, compares that account with the existing
manual and implementations, and records what those comparisons reveal about
how Eunoia can be explained more clearly. Start with the
[draft account](docs/manual.md) and the [feedback ledger](docs/feedback.md).

A documentation research project under the ecosystem's shared
[`policy.md`](https://github.com/ajreynol/kanon/blob/main/docs/policy.md),
which kanon maintains. Started by a human. It maintains documents; the
compiler and semantics sets live in their own projects.

**What it delivers.** The account, the two-readings comparison, the
disagreement register and the feedback ledger — none of it carried upstream —
and the [`.eos` reference](docs/eos.md), which Ethos's compiler documentation
links to as the definition of its configuration language. Sapheneia maintains
all of them.

## The question

**How can a user manual explain Eunoia more clearly as a language,
independently of any checker?**

For Eunoia itself (`.eo`), the source is `user_manual.md` in the ethos repository. It
is a good document and it is the authority. It is also, by construction, a
manual for a *program* — it opens with how to build the executable, its
normative sentences are about what Ethos does, and the boundary between *the
language requires this* and *this implementation happens to do this* is not
drawn anywhere, because a manual for one implementation has no reason to draw it.
Since 2026-09 the manual says so itself: it "describes Eunoia as implemented by
Ethos … It is not an independent language standard", and a disagreement
between it and the implementation needs the maintainers' review. It names the
boundary and leaves it undrawn, which is the gap this project works in.

Making that boundary explicit is one way this project investigates a better
manual: readers should be able to distinguish what Eunoia requires from what
Ethos happens to do. The same distinction is useful to a second implementation,
a formal semantics, or an analyzer. The draft account is an experiment in that
explanation, and the comparisons and feedback test where it succeeds or needs
revision.

## Research goals, in order

1. **A better manual, explored through a second account.**
   [`docs/manual.md`](docs/manual.md) is a draft description of Eunoia as a
   language, with implementation behaviour separated and labelled. Writing it
   tests how the language can be explained independently of Ethos and exposes
   what a better user manual would need to clarify.

2. **Feedback to the ethos manual.** Writing a second account of something is
   the most reliable way to find the places the first one is silent, ambiguous,
   or contradicts itself. Those go in [`docs/feedback.md`](docs/feedback.md) as a ledger,
   and are carried upstream — if at all — by a person, under the parent's
   reporting discipline. Nothing here is filed by
   machine.

   **Two registers, because a silence and a disagreement are not the same
   thing.** `feedback.md` holds what the manual does not say;
   [`docs/account-vs-manual.md`](docs/account-vs-manual.md) holds what it says
   that we think is not so. The second is the shorter and heavier list.

3. **Wishue: a formal semantics.** Judgement forms and rules for the type
   system, the desugaring, and evaluation, at the level of detail where two
   people could implement from them and agree. [`docs/semantics.md`](docs/semantics.md)
   holds what the shape would have to be and what currently blocks it. This is a
   wishue and is expected to remain one for a while.

4. **The two readings, compared.** Eunoia has a second implementation, reached
   by a different route: logos checks proofs against a Lean package that
   `ethos-eoc` compiled from the signature, so the language is read once by a
   C++ evaluator and once by a compiler, a native layer and a hand-written
   semantics set. Where the two come apart is
   [`docs/ethos-logos.md`](docs/ethos-logos.md), kept as a living register. It
   serves the manual investigation the way goal 2 does — a disagreement between
   two implementations is evidence about where the language is undefined, and
   the rows that land in [`docs/manual.md`](docs/manual.md)'s unsettled chapter
   identify questions a better manual needs to address.

## What this project does not do

The boundary matters more than the goals, so it is stated first-class.

- **It does not justify any tool.** Not anoieu, not ethos, not the compiler, not
  the Lean development. If a paragraph here reads as an argument for something
  being built, it is off-charter and should be cut. The case for the ecosystem's
  arrangement is argued in kanon's
  [`tools/ynoia/docs/why-eunoia.md`](https://github.com/ajreynol/kanon/blob/main/tools/ynoia/docs/why-eunoia.md),
  which is a different document with a different audience, and this project does
  not participate in it.
- **It does not propose language changes.** Where the language is underspecified
  this account says so and stops. Proposing the resolution is a change to
  Eunoia, which belongs in a person's report to the language's maintainers,
  not in a description of the language as it stands.
- **It does not maintain the compiler or individual semantics sets.** It
  maintains the `.eos` language definition; executable implementations and the
  meanings assigned to a particular calculus's symbols stay with their owners.
- **It does not provide a checker's build or installation manual.** The `.eo`
  account omits command-line options, build flags and streaming behaviour. The
  `.eos` reference retains compiler usage and diagnostics that explain how a
  configuration is interpreted.
- **The `.eo` account is not a specification.** The ethos manual is
  the authority, in the sense that it governs and this does not — which is not
  the same as being presumed correct. This is a second account a reader may
  consult and check the first against: additive, never authoritative. Where the two disagree, either may be at fault; the disagreement goes
  to `feedback.md`, or to [`docs/account-vs-manual.md`](docs/account-vs-manual.md)
  where we think the manual asserts something that is not so, as a candidate,
  and stays unjudged until somebody who knows the language rules on it.
- **It says nothing about soundness.** Whether a calculus written in Eunoia
  proves only true things is a question about that calculus. This is a question
  about the language it is written in.

## Method, and what it inherits

The project builds on what writing an analyzer taught
[anoieu](https://github.com/ajreynol/anoieu). That evidence is anoieu's and is
cited as anoieu's wherever it is used; what this repository supplies is the
subject, since a clearer account of the language is its main purpose. Three
inheritances, each of which must be cited where it is used:

- **Verified behaviour.** anoieu's
  [`anoieu_analyzer/notes.md`](https://github.com/ajreynol/anoieu/blob/main/anoieu_analyzer/notes.md)
  §3 records six behaviours checked against a real ethos build on `ethosEoc3` —
  a rule concluding a non-`Bool` term, a dormant program case with the wrong
  return type, an unchecked `define` body, a mistyped nil terminator, a
  `:chainable` operator with a non-variadic combiner, a dead program case. Each
  is a place where the manual's normative language and the implementation's
  behaviour come apart, and each is a place this account has to say which one
  is the language.

- **The unsettled list.** anoieu's `anoieu_analyzer/notes.md` §4 is a list of questions
  where the current answer is "whatever the implementation does". They are
  reproduced in this account's closing chapter rather than resolved, because
  resolving them is a language change and that is out of scope.

- **The reading itself.** anoieu's `anoieu_analyzer/notes.md` §1 is the shape of `.eo` as
  the analyzer's front end had to model it, which is a second reading of the
  same manual made for a different purpose, and disagreements between it and
  this one are worth chasing.

The working rule for the account is a three-way split, applied everywhere:

| label | means |
| --- | --- |
| *(unmarked)* | the language: any conforming implementation must do this |
| **Implementation** | Ethos does this; the language does not appear to require it |
| **Unsettled** | the manual and the implementation disagree, or neither says |

Getting a sentence into the wrong bucket is the characteristic error of this
project, and the reason the buckets are visible in the text rather than in a
convention.

## Secondary responsibility: the `.eos` reference

Sapheneia also maintains [`docs/eos.md`](docs/eos.md), the definition of Eunoia
semantics (`*.eos`) configuration files read by `ethos-eoc`. It covers syntax,
forms, attributes and body interpretation, with compiler checks, examples and
diagnostics. Individual semantics sets and compiler code remain with their
own projects.

The human maintainer assigned this responsibility on 2026-09-19. The reference
is authoritative within that remit, a role a person assigned rather than
one the project claimed; the manual research remains a second,
non-authoritative account. The reference was copied from Ethos's
`tools/eoc/docs/semantics.md`; its provenance and implementation baseline are
recorded on the page. Maintain corrections here and identify the compiler
revision behind implementation-specific claims. Ethos removed its copy in
`4db069ff` and its compiler documentation now links here, so the copy here is
the only one.

The first maintained addition, in §2, records the compiler's string-literal
escaping rule at a named revision. Whether that behaviour defines the language
remains [the parent's `D1`](../../docs/discussion.md). Maintaining the reference
does not settle open language questions.

**Brought up to Ethos `4387d4c6` on 2026-12-06.** The reference now records
the language changes since the import -- fallback cases (`:K-fallback`),
`:args` on proof rules, `:inhabited` on sorts, `:ordered` on datatypes of the
embedding, typed binder parameters -- in a
[change table](docs/eos.md#changes-since-the-import) and in the sections they
belong to. It also follows the CPC set out of Ethos: `development-cpc.eos` was
removed in `c6844e9f`, Logos's `install/defs/Cpc.eos` is now the input set its
examples come from, and Ethos ships only a regression fixture.

## Layout

[`docs/README.md`](docs/README.md) indexes this project's documents.

## Status

**The draft account, first cut 2026-08-31.** Read against `user_manual.md` at `ethosEoc3`
(`3cf1c03`). Every chapter exists; the ones on desugaring, evaluation and
proof rules are the ones worth reading, and the chapters on files and on the
grammar are thin. Nothing here has been checked by anybody who knows Eunoia.
The feedback ledger has entries and none of them has been carried anywhere.

**Rechecked 2026-12-06 against ethos `main` (`4387d4c6`)**, reading the manual
and running nothing. The account now covers what the manual has added since:
`:let-binder`, variable capture, the three readings of `as`, the maximum code
point, literal categories needing a `declare-consts`, `reset`, and the reading
of reference files. One correction to the account came out of it: §3.2 had
called `define` hygienic, and the manual now says its substitution captures.
The feedback ledger gained three rows (`EOM-16` to `EOM-18`) and two older rows
are partly answered; every disagreement row still stands as a reading. Ethos
[PR #315](https://github.com/cvc5/ethos/pull/315), which makes the `eo::`
builtins signature-only, is folded in and marked *pending #315*, since it was
open and unmerged at `11dff1b9`.

**The comparison, first cut 2026-09-17.** Twenty rows, read against ethos
`ethosEoc3` (`4d1ba77c`) and logos `main` (`be479120`). Its ethos-side claims
were run against a build; its logos-side claims were read off generated Lean and
not executed. Four of the rows are instances of questions
[`docs/manual.md`](docs/manual.md) §11 already lists as unsettled, which is the part worth
pursuing.

**The disagreements, first cut 2026-09-17.** Ten rows. The largest concerns how
proof checking is explained. [`docs/manual.md`](docs/manual.md) §8 describes
the programs corresponding to proof rule declarations, with examples of their
patterns, requirements and conclusion bodies.

## Is there a paper in this?

**Not yet.** The shape is there — what two independent descriptions of one
language disagree about, and what that says about where the language is actually
undefined — and the evidence is not. A second reading becomes a result when the
disagreements are enumerated, carried to whoever owns the first reading, and
answered; an unfiled disagreement is one project's opinion of another's prose.

**What would change it:** a counted set of divergences between the manual and
this account, with the answers that came back. The ledger is the raw material and
is currently eighteen rows that have gone nowhere.

Stated because it is worth stating, and not because anything asks for it: the
shared [`policy.md`](https://github.com/ajreynol/kanon/blob/main/docs/policy.md)
asks nothing here, and kanon's
[`tools/ynoia/docs/papers.md`](https://github.com/ajreynol/kanon/blob/main/tools/ynoia/docs/papers.md),
which collects the judgement one tool at a time, says so itself and says that a
project's own stance settles the question for that project. This is ours, and
it is the middle one of the three: not yet, and here is what would change it.
