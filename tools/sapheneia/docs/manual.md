# Eunoia

*An account of the language, independent of any checker.*

> **This is not the specification.** The specification is `user_manual.md` in the
> [ethos](https://github.com/cvc5/ethos) repository. That document governs and
> this one does not, and nothing here is offered as established fact about
> Eunoia.
>
> Where the two disagree, **either may be the one at fault.** The disagreement
> is itself the useful thing — two independent descriptions of the same language
> come apart exactly where the language is unclear — so what we do with one is
> record it in [`feedback.md`](feedback.md) as a candidate and leave it
> unjudged. What we do not do is assume it settles in either direction. See
> [`../README.md`](../README.md) for why this exists.
>
> Read against `user_manual.md` at `ethosEoc3` (`3cf1c03`). **Rechecked
> 2026-12-06 against ethos `main` (`4387d4c6`)**, whose manual adds a scope
> statement, `:let-binder`, a rule for variable capture, two more uses of `as`,
> a configurable maximum code point, a requirement on literal categories, and a
> fuller account of reference files. The sections those touch say so where they
> changed (§1.1, §2.5, §3.2, §3.4, §3.5, §3.6, §3.7, §3.8, §4.9, §5.4, §9.1,
> §10, §11). That recheck *read* the manual and did not run a build, so nothing
> it added is marked **[verified]**.
>
> It also takes in ethos [PR #315](https://github.com/cvc5/ethos/pull/315)
> (*Another tightening of parser*), **open and unmerged** at head `11dff1b9` on
> 2026-12-06, which makes the `eo::` builtins signature-only. What depends on it
> is marked *(pending #315)*, and should be re-read if the PR changes or is
> closed.
>
> The manual now opens by saying it "describes Eunoia as implemented by Ethos,
> including the intended behavior and restrictions of this checker. It is not an
> independent language standard", and that a disagreement between manual and
> implementation needs the maintainers' review. That is the boundary this
> account exists to draw, now acknowledged from the other side: the manual does
> not claim to draw it either.

## How to read this

The starting description of Eunoia is the manual for **Ethos**, a proof checker
written in C++. A compiler also emits Lean from Eunoia signatures, a Lean
development checks the same proofs, and a fuzzer compares the checkers. Readers
need an account of the language that distinguishes its requirements from the
behaviour of a particular implementation. Drawing that line, and investigating
how to explain Eunoia more clearly, is what this document is for.

**A proof rule is a program that matches premises and arguments, checks
requirements and computes a conclusion.** [Chapter 8](#8-proof-rules-as-programs)
shows how a rule declaration determines that program.

So every claim here sits in one of three buckets, and the bucket is visible:

| | |
| --- | --- |
| *(unmarked prose)* | **The language.** Any implementation must behave this way, and a program that does not is wrong |
| > **Implementation.** | **Ethos does this**, and the language does not appear to require it. A second implementation could reasonably differ. Signatures in the wild may nevertheless depend on it |
| > **Unsettled.** | **Nobody has decided.** The manual and the implementation disagree, or the manual is normative and nothing enforces it, or neither says anything at all. Listed again in [chapter 11](#11-where-the-language-is-unsettled) |

Which bucket a claim lands in is this document's own judgement, in all three
cases, and is the most likely thing here to be wrong. Where a claim rests on a
behaviour that was actually run against a checker rather than read out of a
document, it is cited as **[verified]** with a pointer to where.

Examples use SMT-LIB syntax and are written the way a signature would be. Where
an example shows what a term becomes, `⇝` is desugaring and `==` is evaluation.

---

## 1. What Eunoia is

Eunoia is a **logical framework**: a language for defining logics rather than a
logic. You write down a *signature* — the symbols of a theory, their types, the
proof rules, written as programs that compute conclusions from premises and
arguments — and the language gives you a notion of what it means for a proof in
that theory to check.

The [Ethos paper](https://doi.org/10.1007/978-3-032-32589-1_19) gives an overview
of Eunoia and its implementation; the full citation is in [References](#references).

It is aimed at one job in particular, which is recording and checking the proofs
that SMT solvers emit. That shows in three places:

- **The syntax is SMT-LIB version 3.0.** Not a resemblance: terms, types,
  declarations and literals are SMT-LIB's, so that the formulas in a proof can
  be written the same way they were written in the query the solver was given.
- **There are no builtin theories.** `Int`, `+`, `and`, `distinct` and the rest
  are not in the language. Every one of them is declared in a signature, which
  is what makes the framework a framework and not a solver.
- **Proofs are executable command sequences.** In a format close to Alethe's,
  commands introduce assumptions, run rules and record the resulting facts.

A Eunoia file is a sequence of **commands**. There are no expressions at the top
level, no module system beyond textual inclusion, and no separate compilation:
the state includes a symbol table and scoped records of assumed and derived
facts. The meaning of a command depends on what earlier commands made available.

### 1.1 Three file roles

The same syntax is read in three roles, and the role is decided by *how the file
arrives*, not by anything written in it:

| role | how it arrives | what it may contain |
| --- | --- | --- |
| **signature** | named on the command line with a `.eo` extension, or pulled in by `include` | Eunoia commands |
| **proof** | named on the command line without a `.eo` extension, or streamed | Eunoia commands |
| **reference** | pulled in by `reference` | SMT-LIB 2.6 commands |

Signatures and proofs accept almost the same commands. The distinctions between
them are that literal-normalization options apply to proofs and reference files
and never to signatures ([§3.5](#35-literal-categories)), and that `reset` is
not permitted in a signature ([§3.8](#38-the-remaining-commands)). `let` is
read only in reference files, and never in a proof ([§9.1](#91-reference-inputs)).

*(pending #315)* A third, and much larger, difference: **the builtin symbols
beginning `eo::` are supported only in signatures.** In proofs and reference
files, following SMT-LIB, `:` is not a symbol character, so `(eo::add 1 2)` is
not even parsed there, and a proof shares subterms with `define` rather than
`eo::define`. Since a program body and a rule's requirements are written almost
entirely in `eo::` operators, a proof can then declare constants and use
`define`, but in practice cannot define programs or rules.

Convention puts declarations,
programs and rules in signatures and `assume`/`step` in proofs, but the language
does not enforce it — a signature may contain a proof and a proof may declare
constants.

> **Unsettled.** A role is not a property of a file, so the same text is
> well-formed or not depending on how it was invoked. Nothing in a file records
> the role it was written for. *(pending #315)* With `eo::` signature-only this
> stops being a matter of literal identity alone: the same text can fail to
> *parse* in one role and be a signature in another.

### 1.2 The pipeline, and why it matters

Almost every surprising behaviour in Eunoia is a *stage confusion*, so the
stages are worth having in mind before anything else. Reading a term goes
through four of them:

```
    source text
        │
        ├─ 1. parse ─────────  s-expressions
        │
        ├─ 2. desugar ───────  attribute-directed elaboration of (f t1 ... tn),
        │                      driven by how the symbol f was declared
        │
        ├─ 3. expand ────────  defined symbols replaced by their bodies
        │
        └─ 4. evaluate ──────  ground applications of eo:: operators and
                               programs reduced, eagerly and bottom-up
                                    │
                                    └─ the term

    typing happens on demand, over the term, and is a separate question
```

Three consequences, each of which accounts for a family of confusions:

**Desugaring is a property of the written symbol, not of the value it denotes.**
Stage 2 looks at the head of the application *as written in the source* and at
the attributes that symbol was declared with. If the head is a parameter that
happens to be bound to a variadic operator, or if the application is written
with the explicit application operator `_`, no desugaring happens
([§4.1](#41-what-sugar-is-and-where-it-stops)).

**Desugaring runs once, at parse time, and is not re-run.** A `define` is a
macro; its body was desugared when the `define` was parsed, and substituting it
somewhere else does not desugar it again.

**Evaluation is part of building a term, not a step you can observe.** A ground
application of a computational operator is reduced as it is constructed, so
`(eo::add 1 1)` and `2` are *the same term*, everywhere, and no context can tell
them apart. There is no unevaluated `(eo::add 1 1)` for anything to hold.

Typing is deliberately outside the pipeline. A term exists whether or not
anything has asked for its type, and in general nothing does ask until a proof
step needs it — see [§8.4](#84-where-term-typing-fits).

---

## 2. Terms

### 2.1 One grammar, three levels

Terms, types and kinds are written in the same grammar and are the same kind of
object. `Int` is a term, and so is `Type`, and so is `(-> Int Int)`. What
distinguishes them is only what their *type* is:

```smt
5           : Int          ; a term whose type is a type
Int         : Type         ; a type, whose type is a kind
Type                       ; the kind of all types
```

The word **term** in this document means any of the three unless something says
otherwise, which follows the ethos manual's own convention.

There is no separate syntax for type application, function types, or
quantification over types. `(-> Int Int)` is an application of the constant `->`
to two arguments, `(Array Int Bool)` is an application of a declared constant
`Array`, and a polymorphic function's type parameter is an ordinary argument
whose type is `Type` ([§3.3](#33-declare-parameterized-const)).

### 2.2 Everything is unary; everything is curried

Every function in Eunoia takes exactly one argument. Multi-argument syntax is
notation:

```smt
(-> Int Int Int)     ≡  (-> Int (-> Int Int))
(f a b)              ≡  ((f a) b)  ≡  (_ (_ f a) b)
```

`->` is a right-associative binary type constructor, and `_` is the explicit
higher-order application operator. Writing `(f a b)` and writing
`(_ (_ f a) b)` produce the same term *unless* `f` has an attribute, because the
attribute is consulted only for the first form — which is the single most
important consequence of currying in this language and is treated in
[§4.1](#41-what-sugar-is-and-where-it-stops).

A consequence worth stating on its own: **partial application is always
available and never an error.** `(f a)` for a binary `f` is a term of type
`(-> Int Int)`. Combined with pattern matching this is what makes the generic
programs in [chapter 6](#6-programs) possible — the pattern `(f a)` with both
`f` and `a` parameters matches *any* application whatsoever.

### 2.3 The four kinds of atomic term

| | introduced by | notes |
| --- | --- | --- |
| **constant** | `declare-const`, `declare-parameterized-const`, `declare-datatype(s)`, `declare-sort` | globally scoped; the ordinary case |
| **parameter** | a `<typed-param>` in a `define`, `program`, `declare-rule` or `declare-parameterized-const` | scoped to that command; what patterns match against and substitutions replace |
| **variable** | `(eo::var <string> <type>)`, or a binder's variable list ([§4.9](#49-binder)) | intended for object-level bound variables |
| **literal** | written directly: `5`, `1/2`, `1.3`, `#b010`, `#xf`, `"abc"` | typed by `declare-consts` ([§3.5](#35-literal-categories)) |

The distinction that does the work is **constant versus parameter**. A parameter
is a matching hole: it is what a program case binds, what a proof rule's
substitution fills in, and what makes a term *non-ground*. Constants and
variables are not holes — nothing ever binds `x` declared by `declare-const`,
and a program pattern containing it matches only that exact constant.

Variables are identified by the pair of their name and their type: two
occurrences of `(eo::var "x" Int)` anywhere in a run are the same term. This is
what makes two separately-parsed binder terms over `x` syntactically equal.

### 2.4 Ground, value, stuck

Three words that carry the whole of the evaluation story. They are worth
learning before the operators, because the operators are all defined in terms of
them.

- A term is **ground** if it contains no parameters. `(f x 5)` is ground when
  `f` and `x` are declared constants; `(f x n)` is not, when `n` is a parameter.
- An application is **stuck** if it is an application of a computational
  operator or a program whose arguments did not meet its preconditions, so it
  reduced to itself. `(eo::add 2 1/3)` is stuck: there is no mixed arithmetic,
  so it is a perfectly good term that denotes nothing in particular.
- A term is a **value** if it is ground and contains no stuck subterms.

> **This is the language's most misleading piece of vocabulary.** "Value" here
> does *not* mean "literal". A declared constant `x` is a value. `(f x 5)` is a
> value. What "value" excludes is holes (parameters) and failures (stuck
> applications), so it means something closer to *finished*: a term nothing more
> is going to happen to. The manual does use "value" in the narrow, literal
> sense as well, in the phrases *numeral value*, *arithmetic value*, *bitwise
> value* and *32-bit numeral value*, which name literal categories and not this
> notion at all. This document keeps both usages because signatures in the wild
> are written against them, and marks the narrow ones by always naming the
> category.

The three combine into the only failure mode evaluation has: **nothing errors,
things get stuck.** An operator applied to arguments it does not handle is not a
type error and does not stop the checker. It is a term, and it propagates: any
enclosing operator sees a non-value argument and gets stuck in turn. A signature
can therefore be wrong in a way that produces no diagnostic at all, and shows up
much later as a proof step that does not check, or as a term that fails to match
a pattern. This is the single most common way to get a Eunoia signature wrong.

### 2.5 The builtin constants

The language's entire builtin vocabulary at the term level:

| | |
| --- | --- |
| `Type` | the kind of all types |
| `->` | the function type constructor, right-associative |
| `_` | higher-order function application |
| `Bool` | the Boolean type |
| `true`, `false` | its two values |
| `eo::max_code_point` | a numeral: the greatest code point a string character may have |

Plus two builtin declarations that behave as if a signature had made them:

```smt
(declare-consts <boolean> Bool)          ; true and false are Bool values

(declare-const eo::List Type)            ; the list used by the datatype operators
(declare-const eo::List::nil eo::List)
(declare-parameterized-const eo::List::cons ((T Type :implicit))
  (-> T eo::List eo::List) :right-assoc-nil eo::List::nil)
```

`<boolean>` cannot be given a different type rule: a `declare-consts <boolean>`
in a signature is an error, since the declaration above is already made.

`eo::max_code_point` is `196607` (`0x2FFFF`), SMT-LIB 2.6's bound, unless the
checker is told otherwise ([§3.5](#35-literal-categories)); a signature writes
it rather than the number so that what it says of strings does not depend on
the bound chosen.

> **Implementation.** Ethos sets it with `--max-code-point=X`, anywhere from
> `127` to `1114111` (`0x10FFFF`), and not with `set-option`. The manual lists
> it among the operators, under *Constants*; it is placed here because it takes
> no arguments.

`eo::List` is heterogeneous — its `cons` takes an element of any type — and is
*not* itself a datatype in the sense of [§3.6](#36-datatypes), so the datatype
operators do not apply to it. It exists to be the return type of
`eo::dt_constructors` and `eo::dt_selectors` ([§5.6](#56-datatype-operators)).

Proof rules and named facts are introduced by the commands in
[chapter 7](#7-proof-rules-and-proofs). The programs corresponding to rule
declarations are described in
[chapter 8](#8-proof-rules-as-programs).

Everything else spelled `eo::` is an operator rather than a constant, and lives
in [chapter 5](#5-evaluation). *(pending #315)* None of the `eo::` names,
constants included, can be written in a proof or a reference file
([§1.1](#11-three-file-roles)).

---

## 3. Declaring a signature

Seven commands introduce symbols. Three are SMT-LIB 3.0's; four are Eunoia's
own.

| command | introduces | from |
| --- | --- | --- |
| `declare-const <symbol> <type> <attr>*` | a constant | SMT-LIB |
| `declare-datatype`, `declare-datatypes` | a datatype and its constructors, selectors, discriminators and updaters | SMT-LIB |
| `declare-sort <symbol> <numeral>` | an *n*-ary type constructor | SMT-LIB |
| `declare-parameterized-const <symbol> (<typed-param>*) <type> <attr>*` | a constant with named, possibly implicit, possibly opaque arguments | Eunoia |
| `declare-consts <lit-category> <type>` | a type for a whole syntactic category of literals | Eunoia |
| `define <symbol> (<typed-param>*) <term> <attr>*` | a macro | Eunoia |
| `program <symbol> (<typed-param>*) :signature (<type>+) <type> …` | a program ([chapter 6](#6-programs)) | Eunoia |

`declare-rule` introduces a proof rule and is [chapter 7](#7-proof-rules-and-proofs).

### 3.1 `declare-const`

```smt
(declare-const Int Type)
(declare-const c Int)
(declare-const f (-> Int Int Int))
(declare-const g (-> Int (-> Int Int)))
```

`f` and `g` have the same type, `->` being right-associative. Types are
themselves terms, so `(declare-const Int Type)` is not a special form: it
declares a constant whose type is the kind `Type`, and thereafter `Int` may be
used wherever a type is expected. Type constructors are the same idea one level
up:

```smt
(declare-const Array (-> Type Type Type))
(declare-const a (Array Int Bool))
```

`declare-sort` is SMT-LIB's spelling for the arity-only case:
`(declare-sort S 2)` is `(declare-const S (-> Type Type Type))`.

> **Unsettled.** The manual lists `declare-sort` in the grammar and never
> describes it. The reading above is the SMT-LIB one and is almost certainly
> right, but it is inference rather than documentation.

The optional attributes are the variadic annotations, and are
[chapter 4](#4-application-sugar).

### 3.2 `define` is a macro

```smt
(define <symbol> (<typed-param>*) <term> <attr>*)
```

This is not a function definition. It binds `<symbol>` to the term, and every
later occurrence of `<symbol>` is replaced by it. With an empty parameter list
it names a term; with parameters it names a lambda that is applied at expansion
time.

**Substitution captures variables.** A variable is its name and its type
([§4.9](#49-binder)), so substituting a term under a binder does not rename the
binder's variables, and a free variable of the substituted term that shares one
is captured. The manual states this for `define` and `eo::define` alike:

```smt
(forall ((x Int)) (eo::define ((y (P x))) (forall ((x Int)) y)))
  ==  (forall ((x Int)) (forall ((x Int)) (P x)))
```

*An earlier draft of this section called the expansion hygienic, following the
manual, which still calls `define` a "(hygienic) macro" a few sections before
it says substitution captures. Which one *hygienic* means there is
[`feedback.md`](feedback.md) `EOM-16`.* SMT-LIB's `let`, which only reference files
read, does not capture, and Ethos refuses a `let` that would ([§9.1](#91-reference-inputs)).

In a proof, which may not use `let`, shared subterms are written with
`define`. *(pending #315)* Not with `eo::define`, which becomes signature-only.

Because expansion happens at stage 3 of the pipeline, a defined symbol never
survives into a term. There is no `notId` in the result of parsing
`(define notId ((x Bool)) (not (id x)))` — there is only what its body expands
to, `(lambda ((x Bool)) (not x))`, and applications of it are substituted away.

**No return type is given, and by default nothing is checked.** The optional
`:type <term>` attribute is what asks for the body to be type checked against a
stated type:

```smt
(declare-const not (-> Bool Bool))
(define notTrue () (not true) :type Bool)      ; checked
(define notTrue () (not true))                 ; not checked
```

> **Implementation. [verified]** Without `:type`, an Ethos `define` body is not
> type checked at all — a body that cannot be typed is accepted silently and the
> error surfaces at some later term that happens to ask. anoieu's `anoieu_analyzer/notes.md` §3
> records the case. This is a direct consequence of typing being on demand
> ([§8.4](#84-where-term-typing-fits)) rather than a decision about `define`, but
> the effect is that `:type` is the only thing standing between a signature and
> an unchecked term, and it is optional.

### 3.3 `declare-parameterized-const`

The general declaration form. It gives the arguments *names*, which lets later
arguments and the return type mention earlier ones — dependent types — and lets
arguments be marked.

```smt
(declare-parameterized-const <symbol> (<typed-param>*) <type> <attr>*)
```

```smt
(declare-parameterized-const eq ((T Type)) (-> T T Bool))
(define P ((x Int) (y Int)) (eq Int x y))          ; T given explicitly
```

The named arguments are called the **parameters** of the declaration, and they
are in scope for the rest of the command — including for the return type and for
the value of an attribute such as a nil terminator
([§4.10](#410-parametric-nil-terminators)).

**`:implicit`** drops an argument from the surface syntax; it is recovered by
matching against the types of the arguments that are supplied.

```smt
(declare-parameterized-const = ((T Type :implicit)) (-> T T Bool))
(define P ((x Int) (y Int)) (= x y))               ; T inferred as Int
```

An argument can be implicit when its value is determined by the type of some
later, explicit argument. If it is not — if a free parameter of the return type
occurs in no explicit argument — the constant is **ambiguous**
([§3.4](#34-ambiguous-functions)).

**`:opaque`** marks an argument as an *index* rather than a child. A function
with opaque arguments is a family of constants indexed by them:

```smt
(declare-parameterized-const @array_diff
  ((T Type :implicit) (U Type :implicit)
   (t (Array T U) :opaque) (u (Array T U) :opaque))
  T)
```

`(@array_diff A B)` is an atomic term of type `T` — not an application, and in
particular **not a function application for the purposes of pattern matching**.
A generic traversal written against the pattern `(f a)` will not descend into
it, and a substitution will not rewrite inside it. That is the whole point:
opaque arguments are how you introduce a symbol that is *about* some terms
without being *built from* them, which is what purification and Skolem symbols
need. [§6.2](#62-patterns) has the matching consequences.

Opaque arguments must come before ordinary ones, and the return type may not be
marked opaque.

> **Unsettled.** "Opaque arguments should always be expected before other
> arguments. Otherwise all applications of the given function will be ill-typed."
> The manual states the consequence rather than the rule, so it is not clear
> whether a declaration with a late opaque argument is *illegal* or merely
> *useless*. An implementation could reject it; the current one does not.

### 3.4 Ambiguous functions

If a free parameter of the return type occurs in no explicit argument, nothing
in an application determines it, and the constant is **ambiguous**. Every use
must be annotated with SMT-LIB's `as`:

```smt
(declare-const Set (-> Type Type))
(declare-parameterized-const set.empty ((T Type :implicit)) (Set T))

(define f () (as set.empty (Set Int)) :type (Set Int))
```

The annotation is not a coercion and not a hint: it is *the argument*. An
ambiguous constant's type is extended with a leading opaque argument carrying
the return type, and `(as c T)` is the application of `c` to `T`. So
`(as set.empty (Set Int))` is an atomic, opaque-indexed constant, exactly like
`@array_diff` above.

The same treatment applies to datatype constructors whose return type has a
parameter that appears in no field ([§3.6](#36-datatypes)).

**`as` on a symbol that is not ambiguous is something else**: an SMT-LIB 2.6
qualified identifier, which checks a type and adds nothing. `(as c T)` is `c` if
`c` has type `T`, and `((as f T) t1 … tn)` is `(f t1 … tn)` if that has type
`T`; otherwise the term is ill-typed. Here `T` must be ground. Where the symbol
is overloaded, the same syntax selects a declaration
([§3.7](#37-overloading)). So one piece of syntax has three readings, and which
applies is decided by the declarations of the symbol it annotates.

> **Unsettled.** The manual gives the three readings in three places and does
> not say how they combine: what `as` means on a symbol with both an ambiguous
> and a non-ambiguous declaration, or on an overloaded ambiguous one.
> [`feedback.md`](feedback.md) `EOM-17`.

### 3.5 Literal categories

Literals are not builtin. A signature says what a whole syntactic category of
them means:

```smt
(declare-const Int Type)
(declare-consts <numeral> Int)      ; 0, 1, -7, … are terms of type Int
```

The six categories, with their surface syntax:

| category | syntax | examples |
| --- | --- | --- |
| `<numeral>` | `-?<digit>+` | `0`, `42`, `-7` |
| `<decimal>` | `-?<digit>+.<digit>+` | `1.5`, `-10.25` |
| `<rational>` | `-?<digit>+/<digit>+` | `1/2`, `-1/3` |
| `<binary>` | `#b<0\|1>+` | `#b0`, `#b1010` |
| `<hexadecimal>` | `#x<hex-digit>+` | `#xf`, `#x1A` |
| `<string>` | `"<char>*"` | `"abc"`, `""` |

**A quote inside a string is written twice.** `"he said ""no"""` is one string
literal holding one pair of quotes, which is SMT-LIB 2.6's rule; the manual
also gives `\u{d…}` and `\u d4 d3 d2 d1` for a character by hexadecimal code,
and a backslash before anything else is an ordinary backslash. An escape is
valid only if its code is at most `eo::max_code_point` ([§2.5](#25-the-builtin-constants));
one that is not stands for its own characters, so `"\u{30000}"` is a string of
nine characters under the default bound. `\u{…}` takes up to five hex digits,
or six when the bound itself has six.

> **Implementation.** Per Ethos's `NEWS.md` for 0.2.6 (on `main`; the manual
> does not say it), tab, carriage return and newline in a string literal are
> errors and must be written as escapes, e.g. `\u{9}`, as are other control
> characters such as NUL. In a quoted symbol they are kept. Earlier versions
> dropped them silently. [`feedback.md`](feedback.md) `EOM-18`.

> **Unsettled.** Because the bound is a checker setting, the same string
> literal can denote one character or nine depending on how the checker was
> invoked — the same kind of dependence on something outside the text as
> literal normalization's dependence on a file's role, below. The
configuration language `.eos` escapes the other way round and is
[`eos.md`](eos.md) §2's; the two must not be read with one lexer.

Two things follow that catch people out.

**Negative literals are literals.** `-1` is a numeral, not an application of a
`-` symbol, and `1/2` is a rational literal rather than a division. Both differ
from SMT-LIB 2.

**Literals are normalized within their category, always.** `2/4` and `1/2` are
the same term; `1.300` and `1.3` are the same term. This is not optional and not
a checker setting.

**A literal's category is fixed at parse time and is independent of its type.**
`#b1010` is a binary literal whether or not any `declare-consts <binary>` has
been seen; what `declare-consts` supplies is the type rule. That rule is
needed as soon as a literal's type is: **typing a literal of a category with no
`declare-consts`, or a builtin operator that returns one, is an error** — so
`eo::len` needs a rule for `<numeral>`, `eo::nameof` one for `<string>`, and
so does every `eo::var`, binder syntax included, since a variable's name is a
string. `<boolean>` is the exception, being builtin. The computational
operators dispatch on the *category*, never on the type, which is why the
arithmetic operators in [§5.4](#54-arithmetic-boolean-string-and-conversion)
behave the same in every signature.

**Type rules that depend on the literal.** For categories whose type varies with
the content — bitvectors being the motivating case — `declare-consts` may use
the distinguished parameter `eo::self`, which stands for the literal being
typed:

```smt
(declare-const BitVec (-> Int Type))
(declare-consts <binary> (BitVec (eo::len eo::self)))

(define x () #b000 :type (BitVec 3))
```

Typing `#b000` substitutes it for `eo::self`, giving `(BitVec (eo::len #b000))`,
which evaluates to `(BitVec 3)`.

**Cross-category normalization is a parser option, and applies to proofs only.**
In proof and reference files, decimals are read as rationals and hexadecimals as
binaries by default, and numerals can optionally be read as rationals. In
signature files none of this happens. So in a signature `#xf` and `#b1111` are
different terms of different categories, and `(eo::add #x1 #b0001)` is stuck;
and a signature that writes a decimal or hexadecimal literal needs a
`declare-consts` for `<decimal>` or `<hexadecimal>` itself, where a proof needs
the one for the category the literal is normalized to.

> **Unsettled.** The same text therefore denotes different terms depending on
> which role the file was given ([§1.1](#11-three-file-roles)). This is
> deliberate — a signature must be able to talk about hexadecimal literals as
> such — but it means literal identity is not a property of the language alone.

### 3.6 Datatypes

```smt
(declare-datatypes ((Tree 0)) (((node (left Tree) (right Tree)) (leaf))))
```

declares the type `Tree` with constructors `node` and `leaf`, selectors `left`
and `right`, and — per the manual's summary of the command — discriminators and
updaters. Parametric datatypes use SMT-LIB 2.6's `par`:

```smt
(declare-datatypes ((Tree 1))
  ((par (X) (((node (left Tree) (data X) (right Tree)) (leaf))))))
```

A constructor is **ambiguous** when a free parameter of its return type occurs
in none of its fields — `leaf` above, which is a `(Tree X)` for every `X`. As
with ambiguous functions ([§3.4](#34-ambiguous-functions)) every use must be
written `(as leaf (Tree Int))`, and the result is an opaque-indexed atomic
constant.

What datatypes buy over ordinary declarations is that their structure can be
*read back* by the operators in [§5.6](#56-datatype-operators), which is what
makes a proof rule that splits on constructors writable once for all datatypes
rather than once per datatype.

> **Unsettled.** The manual says the command defines "constructors, selectors,
> discriminators and updaters" and then documents only constructors and
> selectors. How a discriminator or updater is named, what its type is, and
> whether `eo::dt_selectors` relates to it are not stated anywhere. Signatures
> in the wild declare their own tester predicates by hand, which suggests the
> sentence may be aspirational.

*`par` was missing from the manual's grammar when this was first written; it
has been added ([§10](#10-grammar)).*

An ambiguous constructor **must** be written with `as`, and since ethos
`8d0e4872` a constructor (or any symbol) that is not ambiguous **may** be, as a qualified
identifier ([§3.4](#34-ambiguous-functions)).

### 3.7 Overloading

A symbol may be declared more than once. The declarations coexist; an
application selects among them.

```smt
(declare-const - (-> Int Int Int))       ; binary subtraction, declared first
(declare-const - (-> Int Int))           ; unary negation, declared second
```

The rule is **most recently declared that types**: given an application, the
latest declaration under which the term is well-typed wins. An *unapplied*
occurrence of an overloaded symbol resolves to the most recent declaration
outright. Hence the ordering convention above — declaring subtraction first
means `(- t)` still reaches unary negation, whereas the opposite order would
make `(- t)` a partial application of subtraction and never an error.

No warning is issued when several declarations would fit. Selection is silent
and order-dependent, and the order is the order of the declarations in the file.

`eo::as` forces the choice:

```smt
(eo::as - (-> Int Int Int))              ; the binary one
```

`(eo::as t (-> T1 … Tn T))` evaluates to the atomic term `s` sharing `t`'s name
for which `(s k1 … kn)` has type `T`, with `ki` fresh of type `Ti`; the most
recent such `s` if several, and stuck if none. Note that this is a *computational
operator* and takes a full function type.

SMT-LIB's `as` also picks a declaration, by **return type** rather than by
function type, and at parse time rather than by evaluation:
`((as f T) t1 … tn)` is `(s t1 … tn)` for the most recently declared `s` named
`f` such that `(s t1 … tn)` has type `T`, and `(as c T)` is the most recently
declared `c` of type `T`.

```smt
(declare-const f (-> Int Int))
(declare-const f (-> Int Bool))
((as f Int) 1)                           ; the first declaration
```

On an ambiguous symbol the same syntax instead supplies an argument
([§3.4](#34-ambiguous-functions)). *An earlier draft said `as` only ever
supplies an argument; the manual has since documented the other two readings.*

### 3.8 The remaining commands

| | |
| --- | --- |
| `(include <string>)` | read that file as a signature, path relative to the including file |
| `(reference <string> <term>?)` | read that file as a reference input; [chapter 9](#9-files) |
| `(set-option <attr>)` | set a parser option from within a file |
| `(echo <string>?)` | print |
| `(reset)` | discard all declarations and definitions, forget which files were included (so they can be included again), and turn off the checks of an earlier `reference`. Not permitted in a signature (`.eo`) file |
| `(exit)` | stop |

---

## 4. Application sugar

A declaration may carry one attribute that changes how *applications of that
symbol written in the source* are read. This is where most of Eunoia's
expressiveness for SMT-LIB lives — it is how `(or a b c d)` becomes a
right-nested binary term, how `(>= x y z)` becomes a conjunction of two
comparisons, and how `(forall ((x Int)) …)` becomes an ordinary application.

It is also where most of the language's characteristic bugs live, for one
reason: the sugar is a **parse-time rewrite keyed on a written symbol**, and
every mistake is a case of it applying when it was not expected to, or not
applying when it was.

### 4.1 What sugar is, and where it stops

Desugaring happens at stage 2 of the pipeline ([§1.2](#12-the-pipeline-and-why-it-matters)):
the parser sees `(f t1 … tn)`, looks up how the symbol `f` was declared, and if
`f` carries an attribute, rewrites the application accordingly. Four
consequences, and every one of them has bitten somebody:

**Only the written head counts.** If `f` is a parameter that happens to be bound
to a variadic operator, `(f a b)` is an ordinary application. There is no
"variadic value" — variadicity is a property of a declaration, not of a term.

**`_` opts out.** `(_ or a b)` is the ordinary curried application
`(_ (_ or a) b)`. It is not an `or`-list of any kind, and no nil is inserted.

**Macro expansion does not re-desugar.** A `define`'s body was desugared when it
was parsed. Substituting it elsewhere inserts the already-desugared term.

```smt
(declare-const or (-> Bool Bool Bool) :right-assoc-nil false)
(define apply-f-to-ab ((f (-> Bool Bool Bool))) (f a b))

(apply-f-to-ab or)   ⇝  (_ (_ or a) b)              ; head was a parameter
(or a b)             ⇝  (_ (_ or a) (_ (_ or b) false))
(_ or a b)           ⇝  (_ (_ or a) b)              ; explicit application
```

**At most one attribute.** A symbol carrying two of the attributes below is an
error at the declaration.

### 4.2 Associativity without a nil

```smt
(declare-const or (-> Bool Bool Bool) :right-assoc)
(declare-const and (-> Bool Bool Bool) :left-assoc)
```

For `n ≥ 3`, the application is re-nested; for `n ≤ 2` the attribute does
nothing at all.

```
(or x y z)   ⇝  (or x (or y z))
(and x y z)  ⇝  (and (and x y) z)
(or x y)     ⇝  (or x y)
(or x)       ⇝  (or x)        ; a partial application, of type (-> Bool Bool)
```

The resulting terms are **ambiguous**: `(or x (or y z))` and `(or x y z)` are the
same term, so nothing downstream can tell a two-element list from a nested
application. This is why the nil-terminated variants exist, and why real
signatures use them.

### 4.3 Associativity with a nil terminator

```smt
(declare-const or (-> Bool Bool Bool) :right-assoc-nil false)
```

Now every application, down to one argument, is closed off with the terminator:

```
(or x y z)  ⇝  (or x (or y (or z false)))
(or x y)    ⇝  (or x (or y false))
(or x)      ⇝  (or x false)
```

and left-associative is the mirror image, with the nil at the far left:
`(or x y z) ⇝ (or (or (or false x) y) z)`.

The terms are now unambiguous: an `or`-list of *k* elements has a shape no
other list has, and `(or x (or y z))` written by hand differs from `(or x y z)`
because the inner one gets its own nil.

This is what makes the list operators of [§5.5](#55-list-operators) meaningful.
Define: a term is an **`f`-list with children `t1 … tn`** if it is `(f t1 … tn)`
for `n > 0`, or `nil` for `n = 0`. Every list operator is defined on `f`-lists
and stuck on anything else.

> The nil terminator ought to be an identity element of the operator, and
> nothing requires it. `(declare-const + (-> Int Int Int) :right-assoc-nil 1)`
> is accepted, and makes `(+ x y z)` and `(+ x (+ y z))` denote arithmetically
> different terms. This is a modelling error rather than a language violation,
> but it is invisible.

A nil terminator may be any term of the right type, including one built from
symbols declared earlier:

```smt
(declare-const re.all RegLan)
(declare-const re.inter (-> RegLan RegLan RegLan) :right-assoc-nil re.all)
```

It may *not* mention the type parameters of the operator — with `declare-const`,
because `declare-const` has no parameters to mention. That restriction is what
`declare-parameterized-const` lifts; see
[§4.10](#410-parametric-nil-terminators).

### 4.4 `:list` — a parameter that is a tail

The one attribute that goes on a *parameter* rather than a declaration. It says:
where this parameter appears as an argument of a nil-terminated associative
operator, it stands for the **tail** of the list, not for an element of it.

```smt
(declare-const or (-> Bool Bool Bool) :right-assoc-nil false)
(define P ((x Bool) (y Bool))       (or x y))    ; ⇝ (or x (or y false))
(define Q ((x Bool) (y Bool :list)) (or x y))    ; ⇝ (or x y)
```

`P` builds a two-element list. `Q` conses `x` onto whatever list `y` is. Applied
to the same arguments `a` and `(or a b)`:

```
(P a (or a b))   ≡  (or a (or a b))     ; two elements, the second a nested list
(Q a (or a b))   ≡  (or a a b)          ; three elements
```

This is the mechanism that makes it possible to write a program case that
matches a list of *any* length ([chapter 6](#6-programs)), and forgetting the
annotation is the most common program bug in the language: `((contains (or l xs) l) true)`
with an unmarked `xs` matches `or`-terms of exactly two children and silently
fails on everything longer.

### 4.5 The desugaring algorithm

Stated once, for right-associative `f` with nil terminator `nil`. Left-associative
is the mirror image throughout.

To desugar `(f t1 … tn)`:

1. Let `N` be the nil term: `nil` itself when `nil` is ground, and
   `(eo::nil f (eo::typeof t1))` when it is not
   ([§4.10](#410-parametric-nil-terminators)).
2. If `tn` is marked `:list`, set `r := tn` and let `i` run from `n-1` down to 1.
   Otherwise set `r := N` and let `i` run from `n` down to 1.
3. For each `i`: `r := (f ti r)` if `ti` is not marked `:list`, and
   `r := (eo::list_concat f ti r)` if it is.
4. The result is `r`.

Worked, with `z` and `w` marked `:list` and `x`, `y` not:

```
(or x y)      ⇝  (or x (or y false))
(or x z)      ⇝  (or x z)
(or x z y)    ⇝  (or x (eo::list_concat or z (or y false)))
(or x)        ⇝  (or x false)
(or z)        ⇝  z
(or z y w x)  ⇝  (eo::list_concat or z (or y (eo::list_concat or w (or x false))))
```

`(or z)` is worth staring at: a single `:list` argument desugars to *itself*, no
application of `or` is built at all. And `(or x z y)` produces an
`eo::list_concat`, which is a computational operator, which means the result is
not a legal pattern — see [§6.2](#62-patterns).

### 4.6 `:right-assoc-non-singleton-nil`

Identical to the nil-terminated form except that a one-element list collapses to
its element.

```smt
(declare-const or (-> Bool Bool Bool) :right-assoc-non-singleton-nil false)
```

Formally: desugar as in [§4.5](#45-the-desugaring-algorithm) to get `t`; if at
least two of `t1 … tn` are unmarked, return `t`; otherwise return
`(eo::list_singleton_elim f t)`.

```smt
(define or_3 ((x Bool :list) (y Bool) (z Bool :list)) (or x y z))
  ⇝ (eo::list_singleton_elim or (eo::list_concat or x (or y z)))

(or_3 (or a b) a false)  ≡  (or a (or b (or a false)))    ; three elements
(or_3 false a false)     ≡  a                             ; collapsed
```

The collapse is a *desugaring* behaviour only. It does not change what the list
operators do at run time: `(eo::list_repeat or a 1)` still returns a
one-element `or`-list even for a non-singleton-nil operator.

### 4.7 `:chainable` and `:pairwise`

Both take a combining operator and both fold a relation over several arguments.

```smt
(declare-const and (-> Bool Bool Bool) :right-assoc-nil true)
(declare-const >= (-> Int Int Bool) :chainable and)
(declare-parameterized-const distinct ((T Type :implicit)) (-> T T Bool) :pairwise and)
```

```
(>= x y z)        ⇝  (and (>= x y) (>= y z))              ; adjacent pairs
(distinct x y z)  ⇝  (and (distinct x y) (distinct x z) (distinct y z))
```

For `n ≤ 2` neither attribute does anything. For `n = 1` both reduce to the
combining operator's nil terminator — `(>= x)` is `true` above — and are a parse
error if the combiner has no nil.

`:pairwise` produces quadratically many terms, which is what `:arg-list` exists
to avoid.

### 4.8 `:arg-list`

Instead of folding, collect the arguments into a single list and hand it over:

```smt
(declare-parameterized-const @cons ((T Type :implicit)) (-> T @List @List)
  :right-assoc-nil @nil)
(declare-parameterized-const distinct ((xs @List)) Bool :arg-list @cons)
```

```
(distinct x y z)  ⇝  (distinct (@cons x y z))
                  ⇝  (distinct (@cons x (@cons y (@cons z @nil))))
```

The annotated symbol is unary: it takes the list. One exception, so that
already-built lists can be passed through: if there is exactly one argument and
it is marked `:list`, it is handed over as-is rather than wrapped.

```smt
(define distinct-of  ((xs @List :list))               (distinct xs))
  ⇝ (distinct xs)                                     ; not (distinct (@cons xs))
(define distinct-of2 ((T Type :implicit) (x T) (xs @List :list)) (distinct x xs))
  ⇝ (distinct (@cons x xs))
```

### 4.9 `:binder`

Lets a symbol accept SMT-LIB's variable-list syntax as its first argument.

```smt
(declare-const forall (-> @List Bool Bool) :binder @cons)

(forall ((x Int)) (P x))   ⇝  (forall (@cons x) (P x))   where x ≡ (eo::var "x" Int)
```

The variable list is turned into an application of the named constructor, and
the symbols in it are bound — as variables, not parameters — while the remaining
arguments are parsed. The constructor should be variadic, since it is applied to
however many variables were written.

Because a variable is identified by its name and type ([§2.3](#23-the-four-kinds-of-atomic-term)),
`(forall ((x Int)) (P x))` written twice gives the same term, and writing
`(forall (@cons x) (P x))` by hand with `x` defined as `(eo::var "x" Int)` gives
that same term again. There is no α-renaming and no scope-sensitive identity:
binding is a matter of which constructor was applied, and the language does not
distinguish a bound occurrence from a free one.

The same identity is why substitution captures: putting `(P x)` under a
binder of `x`, by `define` or `eo::define`, yields a term in which that binder
binds it ([§3.2](#32-define-is-a-macro)).

The constructor given to `:binder` must not depend on the parameters of a
constant declared with `declare-parameterized-const`.

> **Unsettled.** Nothing in the language relates a binder's variable list to the
> variables occurring in its body. `(forall (@cons x) (P y))` is an ordinary
> well-typed term. Shadowing and freshness are entirely the signature author's
> problem, and no operator reports on them. Capture now has a stated answer —
> substitution captures — but only as a consequence the manual draws, not as
> something a signature can ask about.

#### `:let-binder`

The same idea for SMT-LIB's `let` list. A constant marked
`:let-binder (pair cons)` accepts `((x1 t1) … (xn tn))` as its first argument:
each `xi` is bound, while the remaining arguments are parsed, to the variable
`(eo::var "xi" T)` where `T` is the type of `ti`, and the list becomes `pair`
applied to each variable and its term, under `cons`.

```smt
(declare-parameterized-const myLet ((T Type :implicit)) (-> @List T T)
  :let-binder (@pair @cons))

(myLet ((y true)) (P y))  ⇝  (myLet (@cons (@pair y true)) (P y))   where y ≡ (eo::var "y" Bool)
```

**Nothing is substituted.** The body keeps `y`; a let binder is syntax for
building the list, and replacing the variables by their terms is a proof
rule's job if a calculus wants it. Like `:binder`, it does not make a constant
variadic, and its constructors may not depend on a declaration's parameters.

### 4.10 Parametric nil terminators

`declare-parameterized-const` has parameters in scope for the whole command, so
the nil terminator may depend on them:

```smt
(define bvzero ((m Int)) (eo::to_bin m 0))
(declare-parameterized-const bvor ((m Int :implicit))
  (-> (BitVec m) (BitVec m) (BitVec m))
  :right-assoc-nil (bvzero m))
```

An operator whose nil is non-ground must have type `(-> T T T)`, so that the
first argument alone determines the parameters. Desugaring then inserts the
*placeholder* `(eo::nil f (eo::typeof t1))` in place of the nil, which reduces
to the real terminator once the type is ground:

```
(bvor x y)   ⇝  (bvor x (bvor y (eo::nil bvor (eo::typeof x))))
             ==  (bvor x (bvor y #b0000))         ; x : (BitVec 4)
(bvor z w)   ⇝  (bvor z (bvor w (eo::nil bvor (eo::typeof z))))
             ==  itself                            ; z : (BitVec n), n a parameter
```

`eo::nil` therefore takes the operator and, optionally, the type it is wanted
at: `(eo::nil bvor (BitVec 4))` is `#b0000`, `(eo::nil bvor (BitVec 5))` is
`#b00000`, and `(eo::nil bvor)` is stuck because nothing determines which.

Conceptually `eo::nil` is a program with one case per nil-terminated declaration
in the signature, `(($eo_nil f T) nil)`, matching on both the operator and the
type. That is exactly how the manual's appendix says to reconstruct it in pure
Eunoia, and it is the reason the type argument exists.

When the nil is ground, none of this machinery appears: the terminator is
substituted directly at desugaring time.

### 4.11 The declaration contracts

Each attribute constrains the type of the symbol it is on. Collected, because
they are stated in six different places in the manual and enforced in none:

| attribute | required shape | and |
| --- | --- | --- |
| `:right-assoc` | `(-> T1 T2 T2)` | |
| `:left-assoc` | `(-> T1 T2 T1)` | |
| `:right-assoc-nil n` | `(-> T1 T2 T2)` | `n : T2` |
| `:left-assoc-nil n` | `(-> T1 T2 T1)` | `n : T1` |
| `:right-assoc-nil n`, `n` non-ground | `(-> T T T)` | |
| `:chainable c` | `(-> T T S)` | `c : (-> S S S)`, and `c` variadic |
| `:pairwise c` | `(-> T T S)` | `c : (-> S S S)`, and `c` variadic |
| `:arg-list c` | unary, taking `c`'s list type | `c` variadic |
| `:binder c` | first argument `c`'s list type | `c` variadic |

> **Implementation. [verified]** None of these is checked at the declaration.
> A `:right-assoc-nil` operator over `Bool` with an `Int` nil is accepted, and
> so is a `:chainable` operator whose combiner is a plain binary function. The
> error appears later — at the first application whose type is asked for, or,
> for the chainable case, only at four or more arguments — or does not appear at
> all if no proof exercises the operator. anoieu's `anoieu_analyzer/notes.md` §3 records both cases
> against a real build.

> **Unsettled.** The manual writes these with a mixture of *must*, *should* and
> *typically*, and one implementation enforces none of them. Either they are
> requirements on a well-formed signature, in which case a conforming checker
> may reject a signature that violates them, or they are advice, in which case
> the desugaring of a violating declaration needs a definition and does not have
> one. Both readings are defensible; only one can be the language.

---

## 5. Evaluation

Eunoia has a built-in evaluator over literals, terms and lists, spelled with the
reserved prefix `eo::`. It is what lets a signature *compute* — bitwidths in a
type rule, the side conditions of a proof rule, the normal form of a formula —
without any of that computation having to be proved.

### 5.1 One discipline, stated once

Every operator in this chapter obeys the same rule, and it is not the rule most
languages use:

> **An operator applied to arguments it does not handle reduces to itself.**

There is no error, no exception, no failure value. `(eo::add 2 1/3)` — mixed
categories — is a term. `(eo::to_str -1)` — not a code point — is a term. Such a
term is **stuck** ([§2.4](#24-ground-value-stuck)), and stuckness propagates:
an enclosing operator sees an argument that is not a value and gets stuck in
turn.

So the whole of this chapter can be read as: *here are the cases in which each
operator does something; in every other case it does nothing.* The per-operator
tables below therefore list only the cases that reduce.

Two further facts complete the picture:

**Evaluation is eager, and part of building the term.** A ground application of
a computational operator is reduced as it is constructed. `(eo::add 1 1)` and
`2` are the same term in every context; there is no way to hold the unevaluated
one.

**Evaluation is bottom-up.** Arguments are evaluated before the operator is
applied, with the exceptions in [§5.2](#52-strictness-and-its-three-exceptions).
This includes positions a lazy language would skip: in `(eo::or A B)` both `A`
and `B` are evaluated even when `A` is `true`.

### 5.2 Strictness, and its three exceptions

| operator | evaluated eagerly | held back |
| --- | --- | --- |
| `(eo::ite c a b)` | `c` | `a` and `b`, until the branch is selected |
| `(eo::requires a b c)` | `a`, `b` | `c`, until the check has passed |
| `(eo::is_ok t)` | `t` | nothing — but it does not inherit `t`'s failure |

`eo::ite` and `eo::requires` are genuinely lazy in the held-back positions, and
this is load-bearing: it is what lets a recursive program have a base case, and
what lets a proof rule's requirement guard a conclusion that would otherwise not
be well formed. Note also that both may *return a non-value*: `eo::requires`
explicitly may return a non-ground `t3`, and `(eo::ite true Bool Int)` returns a
type.

`eo::is_ok` is different and is the reason the manual's "apart from `eo::ite`"
is not the whole story. It is strict, but it is the one operator that can
*observe* that its argument got stuck rather than getting stuck itself — which
is what makes stuckness testable from inside the language at all, and hence what
`eo::is_eq` and the whole `eo::is_*` family are built from.

### 5.3 Core operators

| | reduces when | to |
| --- | --- | --- |
| `(eo::is_ok t)` | `t` ground | `true` if `t` is a value, else `false` |
| `(eo::ite c a b)` | `c` is `true` / `false` | `a` / `b` |
| `(eo::eq t1 t2)` | both ground values | `true` if syntactically identical, else `false` |
| `(eo::is_eq t1 t2)` | always, if ground | as `eo::eq`, but `false` when either is stuck |
| `(eo::requires t1 t2 t3)` | `(eo::is_eq t1 t2)` is `true` | `t3` |
| `(eo::hash t)` | `t` a value | a numeral unique to `t` |
| `(eo::typeof t)` | `t` a value with ground type | its type |
| `(eo::nameof t)` | `t` a variable | its name, as a string |
| `(eo::cmp t1 t2)` | both values | `(eo::gt (eo::hash t1) (eo::hash t2))` |
| `(eo::as t T)` | see [§3.7](#37-overloading) | the selected declaration |
| `(eo::var s T)` | — | *not* an operator: an ordinary term, the variable named `s` of type `T` |

**`eo::eq` and `eo::is_eq` are syntactic.** `(eo::eq x y)` for distinct declared
constants is `false` — a statement about the two terms, not about whether some
model could equate them. This is the single most important thing to keep
straight when writing side conditions: the evaluator has no notion of semantic
equality and never will.

The difference between them is only stuckness: on a stuck argument `eo::eq` gets
stuck and `eo::is_eq` answers `false`. Use `eo::is_eq` when a `false` is wanted
for "this did not compute", and `eo::eq` when it is not.

```smt
(eo::eq x x)                         == true
(eo::eq 2 (eo::add 1 1))             == true
(eo::eq (eo::neg "a") x)             == (eo::eq (eo::neg "a") x)   ; stuck
(eo::is_eq (eo::neg "a") x)          == false
(eo::requires x x Int)               == Int
(eo::requires x 0 true)              == itself                     ; guard failed
```

> **Implementation.** `eo::hash` assigns numerals to values, and the only stated
> property is that the assignment is injective. Nothing says it is stable across
> runs, across checkers, or across the order in which terms were built. Since
> `eo::cmp` is defined from it, the total order on terms it induces is equally
> unspecified, and any signature that depends on a *particular* order is
> depending on an implementation. The Lean development declines to model
> `eo::hash` for exactly this reason.

The derived predicates, all definable in terms of the above:

| | equivalent to |
| --- | --- |
| `(eo::is_z t)` | `(eo::is_eq (eo::to_z t) t)` |
| `(eo::is_q t)` | `(eo::is_eq (eo::to_q t) t)` — `false` for decimals |
| `(eo::is_bin t)` | `(eo::is_eq (eo::to_bin (eo::len t) t) t)` — `false` for hexadecimals |
| `(eo::is_str t)` | `(eo::is_eq (eo::to_str t) t)` |
| `(eo::is_bool t)` | `(eo::or (eo::is_eq t true) (eo::is_eq t false))` |
| `(eo::is_var t)` | `(eo::is_eq (eo::var (eo::nameof t) (eo::typeof t)) t)` |

### 5.4 Arithmetic, Boolean, string and conversion

These dispatch on the **literal category** of their arguments
([§3.5](#35-literal-categories)), never on their declared type. Two groupings
recur:

- an **arithmetic value** is a numeral, decimal or rational literal;
- a **bitwise value** is a binary or hexadecimal literal.

and the governing rule is that **there is no mixed arithmetic**: both arguments
must be of the *same* category, and for bitwise values of the same bitwidth.
`(eo::add 2 1/3)` is stuck; `(eo::add 2/1 1/3)` is `7/3`. Binary values are
little-endian, and bitwise arithmetic is modulo the width.

| | on arithmetic values | on bitwise values | on strings |
| --- | --- | --- | --- |
| `eo::add`, `eo::mul` | same category | same width, modular | — |
| `eo::neg` | arithmetic negation | signed negation | — |
| `eo::pow t1 t2` | `t2` a non-negative 32-bit numeral | — | — |
| `eo::log t1 t2` | `t1` numeral: `⌊log_t1 t2⌋`, clamped at 0 | — | — |
| `eo::qdiv` | rational division, `t2 ≠ 0` | — | — |
| `eo::zdiv`, `eo::zmod` | numerals, `t2 ≠ 0` | total: `/0` gives max, `mod 0` gives `t1` | — |
| `eo::is_neg` | `true` iff strictly negative | — | — |
| `eo::gt` | `(eo::is_neg (eo::add (eo::neg t1) t2))` | compares as unsigned numerals | — |
| `eo::and`, `eo::or`, `eo::xor`, `eo::not` | on `true`/`false` | bitwise, same width | — |
| `eo::len` | — | bitwidth | length |
| `eo::concat` | — | bit concatenation | string concatenation |
| `eo::extract t i j` | — | bits `i..j`, empty if `i < 0` | characters `i..j` inclusive, empty if `i < 0` |
| `eo::find t1 t2` | — | — | least index of `t2` in `t1`, or `-1` |

Conversions:

| | |
| --- | --- |
| `(eo::to_z t)` | numeral → itself; rational → floor; binary → its value; length-one string → code point |
| `(eo::to_q t)` | rational → itself; numeral → the integral rational |
| `(eo::to_bin w t)` | `w` a 32-bit numeral; `t` binary or non-negative numeral → width-`w` binary, modulo `2^w` |
| `(eo::to_str t)` | string → itself; numeral in `0…eo::max_code_point` (`196607` by default) → the one-character string |

`eo::and`, `eo::or`, `eo::xor`, `eo::add`, `eo::mul` and `eo::concat` accept any
number of arguments `≥ 2`.

Sanity checks worth internalizing, all of which are stuck:

```smt
(eo::add 2 1/3)          ; different categories
(eo::add 2.0 1/3)        ; likewise: decimal is not rational, before normalization
(eo::add #x1 #b0001)     ; likewise: hexadecimal is not binary
(eo::qdiv 7 0)           ; division by zero
(eo::pow 2 -1)           ; negative exponent
(eo::to_z "451")         ; string is not length one
(eo::to_str -1)          ; not a code point
```

> **Unsettled.** `eo::qdiv` on two *decimals* returns a rational
> (`(eo::qdiv 7.0 2.0) == 7/2`), while `eo::add` on two decimals returns a
> decimal. So the arithmetic operators are not uniform in whether they preserve
> the category of their arguments, and which ones do is not stated as a rule —
> only observable from the examples.

### 5.5 List operators

Defined over `f`-lists ([§4.3](#43-associativity-with-a-nil-terminator)) for a
nil-terminated associative `f`. Every one of them is stuck when `f` is not such
an operator, or when an argument that should be an `f`-list is not — including
when it is a *different* operator's list.

| | |
| --- | --- |
| `(eo::nil f T?)` | the nil terminator of `f`, at type `T` if parametric ([§4.10](#410-parametric-nil-terminators)) |
| `(eo::cons f t l)` | `(f t l)`, requiring `l` to be an `f`-list |
| `(eo::list_len f l)` | number of children |
| `(eo::list_concat f l1 l2)` | append |
| `(eo::list_nth f l i)` | the `i`th child, `0`-based, stuck if out of range |
| `(eo::list_find f l t)` | least index of `t`, or `-1` |
| `(eo::list_rev f l)` | reverse |
| `(eo::list_erase f l t)` | drop the first occurrence of `t` |
| `(eo::list_erase_all f l t)` | drop every occurrence, order preserved |
| `(eo::list_setof f l)` | drop repeats after the first, order preserved |
| `(eo::list_minclude f l1 l2)` | multiset inclusion of `l1` in `l2` |
| `(eo::list_meq f l1 l2)` | multiset equality |
| `(eo::list_diff f l1 l2)` | multiset difference |
| `(eo::list_inter f l1 l2)` | multiset intersection |
| `(eo::list_singleton_elim f l)` | a one-element list becomes its element; others unchanged |
| `(eo::list_singleton_intro f t)` | an `f`-list is unchanged; anything else becomes a singleton |
| `(eo::list_repeat f t n)` | the list of `n` copies of `t`, `n` a non-negative 32-bit numeral |

Written in list notation (so `(or a b)` means the two-element `or`-list):

```smt
(eo::cons or a (or a b))                    == (or a a b)
(eo::cons or a b)                           == itself          ; b is not an or-list
(eo::list_len or (or (or a a) b))           == 2               ; nesting is not flattening
(eo::list_concat or (or a b) (or b))        == (or a b b)
(eo::list_concat or (and a b) false)        == itself          ; wrong operator
(eo::list_diff or (or a b a c a) (or a a))  == (or b c a)
(eo::list_inter or (or a b a c a) (or a a)) == (or a a)
(eo::list_singleton_elim or (or a))         == a
(eo::list_repeat or a 0)                    == false
```

The multiset operators respect multiplicity and preserve the order of whichever
list they are traversing; they are not set operations despite the name of
`eo::list_setof`.

All of these except `eo::nil` are expressible as ordinary Eunoia programs, and
the manual's appendix gives a signature that does so. `eo::nil` is not, because
its behaviour depends on the declarations in scope — which is the sharpest
statement of how it differs from the rest.

### 5.6 Datatype operators

| | |
| --- | --- |
| `(eo::dt_constructors T)` | the `eo::List` of `T`'s constructors, if `T` is a datatype |
| `(eo::dt_selectors c)` | the `eo::List` of `c`'s selectors, if `c` is a constructor |

For a fully instantiated parametric datatype, ambiguous constructors come back
already annotated; unambiguous ones come back bare. Selectors are returned the
same way whether or not the constructor was annotated.

```smt
(eo::dt_constructors (Tree Int))  == (eo::List::cons node
                                       (eo::List::cons (as leaf (Tree Int))
                                          eo::List::nil))
(eo::dt_selectors leaf)           == eo::List::nil
(eo::dt_constructors (Pair Int))  == itself          ; partially applied
```

These two operators are what make generic reasoning about datatypes possible:
a proof rule can recurse over the constructors of whatever type it was given,
so one rule covers every datatype a signature declares
([§7.6](#76-a-worked-rule-splitting-on-a-datatype)).

---

## 6. Programs

A **program** is an ordered list of rewrite rules. Programs express computation
in the language: side conditions, construction of conclusions and the proof
rules themselves. `program` declares the general form; `declare-rule` provides
the proof-specific interface described in [chapter 7](#7-proof-rules-and-proofs).

```smt
(program <symbol> (<typed-param>*) :signature (<type>+) <type> ((<term> <term>)*)?)
```

The parameter list introduces the parameters used in the body; they are implicit
and are not the program's arguments. `:signature` gives the argument types and
the return type. The body, if present, is a non-empty list of
`(pattern replacement)` pairs. Without a body the command is a forward
declaration, which is how mutual recursion is written.

```smt
(declare-const or (-> Bool Bool Bool) :right-assoc-nil false)
(program contains ((l Bool) (x Bool) (xs Bool :list))
  :signature (Bool Bool) Bool
  (
    ((contains false l)     false)
    ((contains (or l xs) l) true)
    ((contains (or x xs) l) (contains xs l))
  )
)
```

### 6.1 How a program evaluates

For a ground application `(f s1 … sn)`: take the cases in order, find the first
whose pattern matches for some substitution `S`, and return `S` applied to that
case's replacement. If no case matches, the application is **stuck**
([§5.1](#51-one-discipline-stated-once)) — like any other operator, it reduces
to itself and nothing is reported.

**First match wins**, so the order of cases is part of the program's meaning. A
general pattern placed before a specific one makes the specific one unreachable.

Four situations in which a program is *not* invoked at all, and its application
is stuck instead:

- an argument is stuck — programs never see failed computations;
- an argument is another program, a computational operator, or an oracle;
- the body has no cases;
- the application is not ground.

The second is worth noting: programs are not higher-order over programs. A
program expecting a function argument may be applied to an ordinary declared
constant, but not to another program.

> **Implementation. [verified]** Because matching is first-match-wins and
> nothing checks coverage, an unreachable case is accepted silently: there is no
> notion of a dead case, so shadowing is well defined and invisible.
> anoieu's `anoieu_analyzer/notes.md` §3 records the case.

### 6.2 Patterns

A pattern is an ordinary term, containing parameters where the case will bind.
Matching is **syntactic** — over the desugared term, after
[§4.5](#45-the-desugaring-algorithm) has run.

Three restrictions, all checked at the declaration:

1. Each case's pattern must be an application of the program itself.
2. A pattern may not contain a computational operator.
3. The free parameters of a replacement must be contained in those of its
   pattern.

Restriction 2 is the one that surprises people, because desugaring can
*introduce* an operator into something that looked like a pattern. Two
adjacent `:list` parameters under an associative operator desugar to an
`eo::list_concat` ([§4.5](#45-the-desugaring-algorithm)), and the case is then
rejected:

```smt
(program contains ((l Bool) (x Bool :list) (xs Bool :list))  ; both :list
  :signature (Bool Bool) Bool
  ( … ((contains (or x xs) l) (contains xs l)) )
)
;; (or x xs) ⇝ (eo::list_concat or x xs), which is not a legal pattern
```

And the mirror-image error, forgetting `:list` entirely, is accepted and simply
means something else — `(or l xs)` with an unmarked `xs` matches an `or`-list of
*exactly two* children, so the program works on `(or a b)` and silently fails to
evaluate on `(or a b c)`. Neither the declaration nor the failing call reports
anything.

Currying makes very general patterns available. `(f a)` with both `f` and `a`
parameters matches **any** function application, which is what a generic
traversal is built from:

```smt
(program substitute ((T Type) (U Type) (S Type) (x S) (y S) (f (-> T U)) (a T) (z U))
  :signature (S S U) U
  (
    ((substitute x y x)     y)                                        ; found it
    ((substitute x y (f a)) (_ (substitute x y f) (substitute x y a))) ; any application
    ((substitute x y z)     z)                                        ; anything else
  )
)
```

This also shows what opaque arguments ([§3.3](#33-declare-parameterized-const))
buy: `(@array_diff A B)` is not an application, so the second case does not
match it and the traversal does not descend into `A` and `B`. A program that
*does* want to descend must name `@array_diff` in a case of its own.

> **Implementation.** Matching does not appear to consult types: a case is
> selected on shape alone, and the argument types in `:signature` are not used
> to rule one out. Nothing in the manual says either way.

### 6.3 What a program body is not

> **Implementation. [verified]** Program bodies are not type checked. The manual
> states this outright — *"Terms in program bodies are not statically type
> checked. Evaluating a program may introduce non-well-typed terms if the
> program body is malformed."* A case whose replacement has a type unrelated to
> the program's declared return type is accepted, and is discovered only if some
> proof reaches that case:
>
> ```smt
> (program $mk ((x Int) (F Bool)) :signature (Bool) Bool
>   ( (($mk (not F)) F)
>     (($mk F)       (+ 1 1)) ))    ; Int, where Bool was declared — accepted
> ```
>
> A proof taking the first branch checks. A proof taking the second fails with a
> type error. Nothing between the two says the signature was already wrong.
> anoieu's `anoieu_analyzer/notes.md` §3 records the case.

> **Unsettled.** Whether this is the language or an implementation is exactly
> the question of what a *well-formed signature* is, and Eunoia has no such
> notion — see [chapter 11](#11-where-the-language-is-unsettled). Under the
> permissive reading a signature is well-formed when the proofs people happen to
> write against it check, which makes well-formedness a property of a corpus
> rather than of a file.

### 6.4 Dependent programs: `eo::quote`

A program's return type may mention its arguments, by naming one in the
signature with `eo::quote`:

```smt
(program repeat_zero ((n Int))
  :signature ((eo::quote n)) (BitVec n)
  (
    ((repeat_zero 0) @bv_empty)
    ((repeat_zero n) (eo::requires (eo::is_neg n) false
                        (concat #b0 (repeat_zero (eo::add n -1)))))
  )
)

(define foo () (repeat_zero 7) :type (BitVec 7))
```

`(eo::quote n)` in argument position says: bind this argument to the parameter
`n`, so that `n` may be used in the return type. This is a binding annotation in
the signature. The supplied argument must have the parameter's declared type
when the application is type checked. Annotated and ordinary argument positions
may be mixed freely, and the argument of `eo::quote` must be a parameter from
the program's own parameter list.

> **Implementation.** Since Ethos 0.2.6 (`NEWS.md`), a quoted parameter must
> also agree with the binding that the types of earlier arguments give the same
> parameter. The manual does not state this.

```smt
(program repeat_term ((m Int) (n Int) (x (BitVec m)))
  :signature ((BitVec m) (eo::quote n)) (BitVec (eo::mul m n))
  …)
```

This binds an argument for use in a computed return type. A proof rule's
`:args` supplies patterns for its program: matching binds the terms used by its
requirements and conclusion. [§8.2](#82-arguments-and-requirements) gives a rule
and its corresponding program.

The `eo::requires` in `repeat_zero` is doing real work: it guards the recursive
case against a negative `n`, which would otherwise recurse forever. Termination
of programs is not checked by anything.

---

## 7. Proof rules and proofs

### 7.1 The shape of it

A proof rule is a program with input patterns, requirements and a conclusion
body. A proof supplies commands that run these programs using previously
available facts. Checking a step means matching the inputs, evaluating the
requirements and conclusion, and recording the resulting formula if the checks
succeed.

```smt
(declare-rule <symbol> (<typed-param>*)
   <assumption>?      ; :assumption <term>
   <premises>?        ; :premises (<term>*)  |  :premise-list <term> <term>
   <arguments>?       ; :args (<term>*)
   <reqs>?            ; :requires ((<term> <term>)*)
   <conclusion>       ; :conclusion <term>  |  :conclusion-explicit <term>
   <attr>*)
```

For an ordinary rule with `:conclusion`, execution finds a substitution `S` such
that

- each premise proof proves the corresponding premise pattern under `S`,
- each supplied argument matches the corresponding argument pattern under `S`,
- each requirement pair evaluates to the same fully reduced term under `S`.

It then evaluates the conclusion under `S`. The result must be a fully reduced
formula of type `Bool`, and must match the step's written conclusion if one was
supplied. A rule with `:assumption` also matches the assumption being discharged;
with `:conclusion-explicit`, it also matches the supplied conclusion as an input.
[Chapter 8](#8-proof-rules-as-programs) shows the corresponding program.

Every free parameter needed by the requirements and conclusion must be bound
by an input pattern. Those patterns include arguments and premises, plus the
assumption and explicit conclusion when present. This is the same restriction
on free parameters as for a program case: the matched inputs must determine
what its body computes.

```smt
(declare-rule symm ((T Type) (t T) (s T))
    :premises ((= t s))
    :conclusion (= s t))
```

Given a premise proving `(= a b)`, matching gives `{t ↦ a, s ↦ b}` and the step
proves `(= b a)`. Note that `T` appears in no premise or argument *pattern*
directly; it is determined by the implicit type argument of `=`.

### 7.2 Requirements

`:requires ((r1 s1) … (rk sk))` asks that each pair evaluate to the same term.
It is exactly sugar for wrapping the conclusion:

```smt
(declare-rule leq-contra ((x Int))
    :premises ((>= x 0))
    :requires (((eo::is_neg x) true))
    :conclusion false)

;; identical to
(declare-rule leq-contra ((x Int))
    :premises ((>= x 0))
    :conclusion (eo::requires (eo::is_neg x) true false))
```

Requirements guard the program's conclusion body. They inherit `eo::requires`'s
discipline: a failed requirement leaves a stuck term instead of a conclusion.
The checker rejects that step even if no conclusion was written. The evaluator
represents the failure by stuckness; executing the proof command reports it.

### 7.3 Premise lists

`:premise-list <pattern> <op>` takes any number of premises, combines the
formulas they prove into a single term with `op`, and matches that against the
pattern.

```smt
(declare-const and (-> Bool Bool Bool) :right-assoc-nil true)
(declare-rule and-intro ((F Bool))
    :premise-list F and
    :conclusion F)
```

Given premises proving `F1 … Fn`, `F` is bound to `(and F1 … Fn)`. `op` must be
a variadic operator ([chapter 4](#4-application-sugar)).

### 7.4 Explicit conclusions

`:conclusion-explicit <pattern>` makes the conclusion an additional input: the
rule matches against a formula the step *supplies*. That match can bind
parameters used by its requirements and conclusion body.

```smt
(declare-rule split ((F Bool))
  :conclusion-explicit (or F (not F)))

(step @p0 (or true (not true)) :rule split)
```

A step using such a rule must give a conclusion. Its match must agree with the
other input patterns, and all requirements must still pass. This is how a rule
with a large or non-computable space of conclusions is written: let the proof
say which one, and check it.

### 7.5 Proof commands, and local assumptions

| | |
| --- | --- |
| `(assume <symbol> <term>)` | record `<term>` as an assumed fact named `<symbol>` |
| `(step <symbol> <term>? :rule r :premises (…)? :args (…)?)` | run `r` and record its conclusion; if `<term>` is given, check that it matches |
| `(assume-push <symbol> <term>)` | open a scope and record its local assumption |
| `(step-pop <symbol> <term>? :rule r …)` | run `r`, discharge the innermost pushed assumption and record the conclusion outside that scope |

`assume-push` and `step-pop` are how a rule with an `:assumption` field is used:
the assumption is available as a proof inside the scope, and consumed when the
scope closes.

```smt
(declare-const => (-> Bool Bool Bool))
(declare-rule implies-intro ((F Bool) (G Bool))
  :assumption F
  :premises (G)
  :conclusion (=> F G))

(declare-rule contra ((G Bool))
  :premises (false)
  :args (G)
  :conclusion G)

(assume-push @p1 false)
(step     @p2 true :rule contra :premises (@p1) :args (true))
(step-pop @p3 (=> false true) :rule implies-intro :premises (@p2))
```

After the `step-pop`, both `@p1` and the local step `@p2` are out of scope;
`@p3` is available in the enclosing scope. Scopes nest.

Omitting the conclusion term from a `step` is allowed: the step then proves
whatever the rule computes. Matching, requirements, evaluation and the check
that the result has type `Bool` still apply. Supplying a conclusion adds a check
against the author's stated intent and is required for `:conclusion-explicit`
rules.

### 7.6 A worked rule: splitting on a datatype

Putting programs, datatype operators and rules together — one rule that works
for every datatype in the signature:

```smt
(declare-parameterized-const is ((C Type :implicit) (D Type :implicit)) (-> C D Bool))
(declare-const or (-> Bool Bool Bool) :right-assoc-nil false)

(program $mk_dt_split ((D Type) (x D) (T Type) (c T) (xs eo::List :list))
  :signature (eo::List D) Bool
  (
    (($mk_dt_split eo::List::nil x)         false)
    (($mk_dt_split (eo::List::cons c xs) x) (eo::cons or (is c x) ($mk_dt_split xs x)))
  )
)

(declare-rule dt-split ((D Type) (x D))
  :args (x)
  :conclusion ($mk_dt_split (eo::dt_constructors (eo::typeof x)) x))
```

```smt
(declare-datatypes ((Tree 0)) (((node (left Tree) (right Tree)) (leaf))))
(step @p0 (or (is node x) (is leaf x)) :rule dt-split :args (x))

(declare-datatypes ((Color 0)) (((red) (green) (blue))))
(step @p1 (or (is red y) (is green y) (is blue y)) :rule dt-split :args (y))
```

The conclusion body is a term containing a computation. Running the rule
evaluates that body to the formula recorded by the step. This is the
characteristic shape of a Eunoia proof rule, and the reason the evaluator exists.

### 7.7 `:sorry`, and what a checker answers

A rule may be marked `:sorry`, meaning it has no justification. Using one does
not fail; it changes the answer.

After reading a file without error, a checker reports one of:

| | |
| --- | --- |
| `incomplete` | some step used a rule marked `:sorry` |
| `correct` | otherwise |

`correct` says only that every step checked. It carries no claim about *what*
was proved — a proof of nothing in particular is `correct`. Requiring the final
step to prove `false` at assumption level zero is available as an option, and
is off by default.

> **Implementation.** The response vocabulary, and the fact that there are two
> words rather than an exit code, is a property of a checker's interface rather
> than of the language. It is recorded here because signatures in the wild — and
> every CI job that runs one — depend on it.

---

## 8. Proof rules as programs

**A proof rule defines a program with one case.** The rule's premises and
arguments become the case's input patterns, its requirements guard the body,
and its conclusion is the term the body computes. This is the account of rules
as programs in [the Ethos paper, §3](https://doi.org/10.1007/978-3-032-32589-1_19).

### 8.1 A rule and its program

The contradiction rule has two premises and concludes `false`:

```smt
(declare-const not (-> Bool Bool))
(declare-rule contra ((F Bool))
  :premises (F (not F))
  :conclusion false)
```

To write its corresponding program as ordinary Eunoia, introduce a type for
premise values and a constructor that carries the formula established by a
premise:

```smt
(declare-const Proof Type)
(declare-const pf (-> Bool Proof))
```

These are explanatory declarations; Ethos uses internal counterparts named
`eo::Proof` and `eo::pf`. Every `(pf F)` has the same type `Proof`; the formula
`F` is its child. With those names, the rule's program is:

```smt
(program $eo_prog_contra ((F Bool))
  :signature (Proof Proof) Bool
  (
    (($eo_prog_contra (pf F) (pf (not F))) false)
  ))
```

The pattern binds `F` from the first premise and requires the second premise to
contain exactly `(not F)`. For a declared Boolean constant `p`:

```text
($eo_prog_contra (pf p) (pf (not p))) == false
($eo_prog_contra (pf p) (pf p))      == itself   ; no matching case
```

The result is the conclusion formula `false`. A successful rule application
supplies `(pf false)` for use as a premise of another rule. The rule program
computes the formula; the proof command supplies the premise wrapper. The
explanatory `pf` declaration makes this representation visible but does not
authorize a proof step to invent premises.

### 8.2 Arguments and requirements

This rule selects either conjunct of its premise. Its explicit argument `H`
names the conjunct to select, and its requirement checks that selection:

```smt
(declare-const and (-> Bool Bool Bool))
(declare-rule and-select ((F Bool) (G Bool) (H Bool))
  :premises ((and F G))
  :args (H)
  :requires (((eo::or (eo::is_eq H F) (eo::is_eq H G)) true))
  :conclusion H)
```

Using the declarations of `Proof` and `pf` above, its program is:

```smt
(program $eo_prog_and-select ((A Type) (F Bool) (G Bool) (H Bool))
  :signature (A Proof) Bool
  (
    (($eo_prog_and-select H (pf (and F G)))
      (eo::requires (eo::or (eo::is_eq H F) (eo::is_eq H G)) true H))
  ))
```

The explicit argument comes first, followed by the premise. Matching binds
`H`, `F` and `G`; the body compares `H` with each conjunct and returns it when
one comparison succeeds. With distinct declared Boolean constants `p`, `q`
and `r`:

```text
($eo_prog_and-select p (pf (and p q))) == p
($eo_prog_and-select q (pf (and p q))) == q
($eo_prog_and-select r (pf (and p q))) == (eo::requires false true r)
```

The last application matches the input pattern but gets stuck in the
requirement. In the first example of §8.1, a failed premise match leaves the
whole application stuck. Both failures follow the evaluation rules for
ordinary programs.

`A` is a fresh type parameter for the explicit input. Ethos gives non-premise
inputs such type parameters because rule patterns need not have statically
checkable types. Matching is structural; the rule's declared parameter types
do not add type tests to its body. The computed conclusion is checked to have
type `Bool` when the rule is used, as described in
[§8.4](#84-where-term-typing-fits).

### 8.3 Translating a declaration

The correspondence follows Ethos's
[`declare-rule` translation](https://github.com/cvc5/ethos/blob/39f2f90c0c93b7b71e327c3c8e524b9da039d45b/src/cmd_parser.cpp#L385-L560).
For a rule `r`, form one case of a program named `$eo_prog_r`:

| part of the declaration | part of the program |
| --- | --- |
| parameter list | the parameters available in the case's patterns and body |
| `:args (a1 … am)` | the first input patterns, `a1 … am` |
| `:conclusion-explicit c` | an additional input pattern `c`, after the explicit arguments |
| `:assumption h` | an additional input pattern `h`, after the explicit conclusion if present |
| `:premises (p1 … pn)` | the final input patterns, `(pf p1) … (pf pn)` |
| `:premise-list p op` | one final input pattern `(pf p)`; combine the supplied premises' formulas with `op` before passing them to the program |
| `:requires ((u1 v1) … (uk vk))` | wrap the conclusion body in nested `eo::requires` applications, with the first pair outermost |
| `:conclusion c` or `:conclusion-explicit c` | the conclusion body `c`, under the requirement guards |

The program's signature has one fresh type parameter for each non-premise
input, `Proof` for each premise input, and return type `Bool`. Patterns have
the same restrictions as program cases in [§6.2](#62-patterns): they must be
matchable, and together must bind every parameter used in the body. Repeated
parameters must match the same term.

For example, the program for `implies-intro` in
[§7.5](#75-proof-commands-and-local-assumptions) has the single case
`(($eo_prog_implies-intro F (pf G)) (=> F G))`: the discharged assumption is
an ordinary input, followed by the premise value. The `split` rule in
[§7.4](#74-explicit-conclusions) has the single case
`(($eo_prog_split (or F (not F))) (or F (not F)))`, with the supplied conclusion
as its input.

For `:premise-list`, premises establishing `F1 … Fn` supply the one input
`(pf (op F1 … Fn))`, using `op`'s application sugar. With no premises, that
input is `(pf nil)`, where `nil` is the operator's nil terminator; an operator
without one cannot collect an empty premise list.

A rule with no input patterns has a precomputed conclusion in place of a
program application. Its requirement-guarded body must be ground and fully
reduced at declaration time.

A step accepts a fully reduced result of type `Bool` and, if a conclusion was
written, compares the result with it. With `:conclusion-explicit`, the written
conclusion also participates in matching. With ordinary `:conclusion`, it
supplies no parameter bindings. Omitting it leaves all requirements and the
check on the computed result in force.

### 8.4 Where term typing fits

Eunoia has term types: declarations assign types, applications use them,
and assumed or computed formulas must have type `Bool`. Having type `Bool`
does not establish a formula. For example, `false` is a well-typed term before
any command establishes it, and a rule that produces `false` successfully has
produced a conclusion, not a checker failure.

For an ordinary function application, match the argument's type against the
expected type and evaluate the result type with the resulting substitution:

```text
    f : (-> U R)        t : T
    ─────────────────────────────  Uσ = T
         (f t) : eval(Rσ)
```

Named dependent arguments also bind the supplied *term*, allowing later types
to mention its value ([§3.3](#33-declare-parameterized-const)). In a program
signature, `eo::quote` marks this binding explicitly
([§6.4](#64-dependent-programs-eoquote)); the argument's type is checked against
the named parameter's declared type.

**Computed types must finish evaluating when ground.** A type may contain
parameters, but a ground type may not contain a stuck computation. For example:

```smt
(declare-const Int Type)
(declare-consts <numeral> Int)
(declare-const BitVec (-> Int Type))
(declare-parameterized-const concat ((m Int :implicit) (n Int :implicit))
  (-> (BitVec m) (BitVec n) (BitVec (eo::add m n))))
(declare-const x (BitVec 2))
(declare-const y (BitVec 3))
(define z () (concat x y) :type (BitVec 5))
```

The type computation substitutes `2` and `3`, then reduces
`(BitVec (eo::add 2 3))` to `(BitVec 5)`. With declared constants instead:

```smt
(declare-const a Int)
(declare-const b Int)
(declare-const x2 (BitVec a))
(declare-const y2 (BitVec b))
(define z2 () (concat x2 y2))                  ; no type check requested
(define checked_z2 () z2 :type (BitVec 5))     ; rejected when typing is requested
```

The computed type would be `(BitVec (eo::add a b))`. It is ground, but `eo::add`
cannot compute on the declared constants `a` and `b`, so type checking fails.
With parameters in those positions, the computation can remain pending until
they are bound. Ethos checks types on demand, so the unchecked `define z2`
alone does not report the failure.

The distinction also applies to rules. Their requirements and conclusions are
program bodies, not a static guarantee that every execution will succeed.
Pattern matching binds terms structurally; it does not in itself check every
binding against a parameter's declared type. The checker validates the formula
actually produced by a step. Questions about additional checks on declarations
remain in [chapter 11](#11-where-the-language-is-unsettled).

---

## 9. Files

| | |
| --- | --- |
| `(include <string>)` | read the named file as a signature. The path is relative to the including file |
| `(reference <string> <term>?)` | read the named file as the **reference input**, optionally naming a normalization program |

Both have command-line equivalents. There may be at most one `reference` per
run.

### 9.1 Reference inputs

A proof is only worth as much as its assumptions. `reference` names the SMT-LIB
file the proof is about, and turns on a check that every `assume` corresponds to
something actually asserted there.

Reading a reference file:

- declarations populate the symbol table as usual;
- `(assert F)` adds `F` to the **reference assertions**;
- `(check-sat-assuming (F1 … Fn))` adds those too, since they were part of the
  query;
- `define-fun` and `define-const` become reference assertions that define the
  symbol. Without parameters, `(define-fun c () T t)` or `(define-const c T t)`
  is `(= c t)`. With parameters, `(define-fun f ((x1 T1) … (xn Tn)) T t)` is
  `(forall (x1 … xn) (= (f x1 … xn) t))`, with `xi` the variable
  `(eo::var "xi" Ti)`, so the signature must define `=` and a `forall` binder.
  A defined symbol is **not** expanded in the rest of the file:
  `(assert (f a))` is the reference assertion `(f a)`;
- `(reset-assertions)` and `(reset)` discard what has accumulated;
- commands beginning `get-` are parsed and ignored;
- everything else is ignored or, if not in the grammar, a parse error.

There must be **exactly one** `check-sat` or `check-sat-assuming`. What follows
it is parsed but is not part of the query: assertions and definitions after it
add nothing, and `reset` or `reset-assertions` after it is ignored.

Two readings differ from a Eunoia file's. `(_ f i1 … in)` is SMT-LIB's indexed
identifier, the application `(f i1 … in)` — so `((_ extract 63 32) x)` is
`(extract 63 32 x)`, which is how a proof must spell it — where in Eunoia `_`
is higher-order application and bypasses `f`'s desugaring. And `let` is
SMT-LIB's, which does not capture: binding `x` inside a `let` whose term has
`x` free is refused, conservatively, even where the binding is never used in
that scope.

Then every `(assume <symbol> G)` must have `G` among the reference assertions.

Not supported, and a parse error: `define-fun-rec`, `define-funs-rec`, `push`,
`pop`, and solver-specific commands. Recursive definitions should be written as
a declaration plus a quantified assertion.

> **Implementation.** Ethos reads a `define-fun` with parameters as
> `(= f (lambda (x1 … xn) t))` instead when `--reference-define-fun-ho` is
> given; before ethos `aae2e2f3` an option read `define-fun` as a Eunoia
> definition. `(_ bv<numeral> <width>)` is read as a binary literal. `let` can
> be switched off with `--no-parse-let`, and is never read in a proof, which
> uses `define` or, on `main`, `eo::define`. *(pending #315)* No `eo::` symbol
> can be written in a reference file at all, `eo::define` included, and
> `define` is not a reference-file command.

### 9.2 Validation up to normalization

The check above is syntactic, so it only works if the signature's terms are
built exactly as the `.smt2` file writes them. `(reference "f.smt2" normalize)`
runs a program over both the assertions and the assumptions first:

```smt
(program normalize ((T Type) (S Type) (f (-> S T)) (x S) (a Int) (b Int) (y T))
   :signature (T) T
   (
     ((normalize (/ a b)) (eo::qdiv a b))
     ((normalize (f x))   (_ (normalize f) (normalize x)))
     ((normalize y)       y)
   )
)
```

— here, folding constant division into rational literals, for a solver that
reads it that way. The generic-traversal shape is the one from
[§6.2](#62-patterns).

> This is the seam where Eunoia meets the world it is describing, and it is
> worth being explicit that the seam is *textual*. Nothing checks that a
> signature's `+` means SMT-LIB's `+`; the reference check establishes that the
> proof assumes what the query asserted, in whatever reading of the symbols the
> signature supplies.

---

## 10. Grammar

Reproduced from the manual's appendix. Signature and proof files are
`<eo-command>*`; reference files are `<smtlib2-command>*`.

```
<eo-command> ::=
    (assume <symbol> <term>)
  | (assume-push <symbol> <term>)
  | (declare-consts <lit-category> <type>)
  | (declare-parameterized-const <symbol> (<typed-param>*) <type> <attr>*)
  | (declare-rule <symbol> (<typed-param>*) <assumption>? <premises>? <arguments>? <reqs>? <conclusion> <attr>*)
  | (define <symbol> (<typed-param>*) <term> <attr>*)
  | (include <string>)
  | (program <symbol> (<typed-param>*) :signature (<type>+) <type> ((<term> <term>)*)?)
  | (reference <string> <term>?)
  | (step <symbol> <term>? :rule <symbol> <simple-premises>? <arguments>?)
  | (step-pop <symbol> <term>? :rule <symbol> <simple-premises>? <arguments>?)
  | <common-command>

<common-command> ::=
    (declare-const <symbol> <type> <attr>*)
  | (declare-datatype <symbol> <datatype-dec>)
  | (declare-datatypes (<sort-dec>^n) (<datatype-dec>^n))
  | (declare-sort <symbol> <numeral>)
  | (echo <string>?) | (exit) | (reset) | (set-option <attr>)

<smtlib2-command> ::=
    (assert <term>) | (check-sat) | (check-sat-assuming (<term>*))
  | (declare-fun <symbol> (<type>*) <type>)
  | (define-const <symbol> <type> <term>)
  | (define-fun <symbol> (<typed-param>*) <type> <term>)
  | (define-sort <symbol> (<symbol>*) <type>)
  | (reset-assertions) | (set-info <attr>) | (set-logic <symbol>)
  | (get-<symbol> <sexpr>*) | <common-command>

<keyword>       ::= :<symbol>
<attr>          ::= <keyword> <term>?
<sexpr>         ::= <symbol> | <keyword> | <literal> | (<sexpr>*)
<literal>       ::= <numeral> | <decimal> | <rational> | <binary> | <hexadecimal> | <string>
<term>          ::= <symbol> | <literal> | (<symbol> <term>+) | (! <term> <attr>+)
<type>          ::= <term>
<typed-param>   ::= (<symbol> <type> <attr>*)
<sort-dec>      ::= (<symbol> <numeral>)
<sel-dec>       ::= (<symbol> <type>)
<cons-dec>      ::= (<symbol> <sel-dec>*)
<datatype-dec>  ::= (<cons-dec>+) | (par (<symbol>+) (<cons-dec>+))
<lit-category>  ::= '<numeral>' | '<decimal>' | '<rational>' | '<binary>' | '<hexadecimal>' | '<string>'

<assumption>      ::= :assumption <term>
<premises>        ::= <simple-premises> | :premise-list <term> <term>
<simple-premises> ::= :premises (<term>*)
<arguments>       ::= :args (<term>*)
<reqs>            ::= :requires ((<term> <term>)*)
<conclusion>      ::= :conclusion <term> | :conclusion-explicit <term>
```

*The `<literal>` and `par` alternatives were missing when this was first
written and have since been added to the manual; they are reproduced here as
the manual now has them (ethos `4387d4c6`).*

> **Unsettled.** The annotated-term form `(! <term> <attr>+)` appears here and
> nowhere in the prose, so what an annotation on a term means is undocumented.
> `eo::define` is absent from the grammar and the operator lists; the manual
> names it in its overview and now says, in passing, that its substitution
> captures variables ([§3.2](#32-define-is-a-macro)). *(pending #315)* The
> grammar does not say that `eo::` symbols are signature-only either; that is
> said in prose, under the kinds of input file. `let` is described as
> SMT-LIB's, in reference files only ([§9.1](#91-reference-inputs)), yet the
> manual's term-evaluator example still writes one inside a program body.

---

## 11. Where the language is unsettled

Collected from the marks above. These are not documentation gaps; they are
places where there is a real question and the current answer is *whatever the
implementation does*. Several are inherited from anoieu's `anoieu_analyzer/notes.md` §4, which
reached them from the other direction — by trying to write checks for them.

**What is a well-formed signature?** Eunoia has no such notion. Typing is on
demand, so a `define` body without `:type`, a program case no proof reaches, and
a rule that could conclude a non-`Bool` term are all accepted. Either those are
defects a conforming checker may report, or a signature is well-formed exactly
when the proofs people happen to write against it check — which makes
well-formedness a property of a corpus rather than of a file. Everything below
is a special case of this question.

**Are the attribute contracts normative?** [§4.11](#411-the-declaration-contracts).
The manual says a nil terminator *must* have the operator's tail type and a
chainable combiner *should* be variadic. Nothing enforces either. If they are
requirements, violating declarations may be rejected; if they are advice, the
desugaring of a violating declaration needs a definition it does not have.

**Are overlapping program cases legal?** [§6.1](#61-how-a-program-evaluates).
First-match-wins makes shadowing well defined, so an unreachable case is a smell
rather than a violation — unless the language intends coverage or disjointness,
which nothing states.

**Is a program body part of the language's type discipline?**
[§6.3](#63-what-a-program-body-is-not). The manual says bodies are not
statically type checked, which reads as a description of an implementation
choice; whether a checker that *did* check them would be conforming, and would
reject signatures in use today, is open.

**What does a file's role mean?** [§1.1](#11-three-file-roles). Role is decided
by invocation, so literal normalization — and therefore term identity — is not
determined by the text alone. The maximum code point is a second such setting:
whether `"\u{30000}"` is one character or nine depends on how the checker was
invoked ([§3.5](#35-literal-categories)). *(pending #315)* And the `eo::`
vocabulary would exist in one role only, so whether a text parses at all would
depend on its role.

**What does `as` mean?** [§3.4](#34-ambiguous-functions),
[§3.7](#37-overloading). Supplying an argument to an ambiguous symbol,
qualifying one that is not, and selecting among overloads by return type are
three readings of one syntax, and how they combine is not stated.

**How much of SMT-LIB is assumed?** [§9.2](#92-validation-up-to-normalization).
A signature's `+` is whatever the signature says it is. Nothing relates it to
SMT-LIB's `+`, and calculi in the wild deliberately differ from the standard in
places (mixed arithmetic, variadic operators with nil terminators, strings as
sequences).

**What is `eo::hash` allowed to be?** [§5.3](#53-core-operators). Injective on
values, and nothing else is stated — not stability across runs, not agreement
between checkers. `eo::cmp`, and any signature that sorts terms, inherits the
question.

**Category preservation in arithmetic.** [§5.4](#54-arithmetic-boolean-string-and-conversion).
`eo::add` on decimals gives a decimal; `eo::qdiv` on decimals gives a rational.
Which operators preserve their arguments' category is observable from the
examples and stated as a rule nowhere.

**Binding.** [§4.9](#49-binder). A binder's variable list is not related to its
body by anything. Capture now has a stated answer — substitution captures,
while a reference file's `let` refuses to — but freshness and shadowing still
have no account in the language.

**Discriminators and updaters.** [§3.6](#36-datatypes). Named as products of
`declare-datatype` and then never described.

---

## What this account leaves out on purpose

Not gaps — deliberate exclusions, listed so a reader can tell the two apart.

| left out | where it belongs |
| --- | --- |
| building, installing and invoking a checker; command-line options; streaming | the checker's own documentation |
| trace tags, statistics, error message formatting, dagified printing | likewise |
| the `.eos` semantics-set language | Sapheneia's maintained [Eunoia semantics reference](eos.md), separate from this `.eo` account |
| the compiler that reads `.eos` | the compiler project's own documentation in Ethos |
| the case for the ecosystem's arrangement | kanon's `tools/ynoia/docs/why-eunoia.md`; out of charter |
| proposed changes to Eunoia | a person's report to the language's maintainers |
| the derived-operator signature reconstructing the list operators in pure Eunoia | the manual's appendix, which is the right place for it |

## References

Andrew Reynolds, Hans-Jörg Schurr, Mallku Soldevila, Haniel Barbosa, Clark
Barrett and Cesare Tinelli.
[Ethos: A Fast Proof Checker for the Eunoia Logical Framework](https://doi.org/10.1007/978-3-032-32589-1_19).
In *Automated Reasoning (IJCAR 2026)*, LNCS 16688, pp. 305–314. Springer, 2026.
