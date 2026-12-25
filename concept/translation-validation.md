---
title: Translation Validation and Alive2
facet: concept
stage: optimization
ecosystem: [llvm]
concepts: [transformation-correctness]
docs: "Alive2 (out of tree) ↗ https://github.com/AliveToolkit/alive2"
prereqs: [transformation-refinement, undefined-behavior-undef-poison]
related: [llvm-ir-formal-semantics, instruction-combining]
tags: [kind/concept, status/unverified]
status: unverified
verified_on: ""
---

# Translation Validation and Alive2

> 🧭 **Concept** · `concept · optimization · llvm` · Index [[LLVM.MOC]] · Chapter: [[Transformation-Correctness.MOC]]
> **Prerequisites:** [[transformation-refinement]], [[undefined-behavior-undef-poison]] · **Related:** [[llvm-ir-formal-semantics]] · **Main client:** [[instruction-combining|InstCombine]]

> [!abstract] Chapter map
> **Translation validation** checks one run of the compiler: given the IR before and after a pass, is the *after* a [[transformation-refinement|refinement]] of the *before*? **Alive2** is the tool that does this for LLVM IR, automatically, with an SMT solver. This note covers what it checks, how the check is built, how to read its verdicts, and which kinds of bug it cannot see.

> [!info]+ From classic compiler theory → LLVM
> | Way to trust an optimizer | What is established | LLVM realization |
> |---|---|---|
> | Verified compiler | the pass is correct on **every** input, proved once | not how LLVM is built; see [[llvm-ir-formal-semantics]] |
> | **Translation validation** | **this** source/target pair is correct, checked on each run | **Alive2** |
> | Testing | this pair behaves the same on the inputs that were tried | `lit` regression tests, fuzzers |

---

## 1. Definition

> [!note] Translation validation
> Do not prove the compiler. Prove each of its outputs. The Alive2 paper's wording: translation validation *"can be used to certify that individual executions of the compiler respected its specification."* The specification is refinement, so a validator takes two functions and answers one question: does the target refine the source?

The trade is plain. A validator needs no access to the pass's code and keeps working when the pass is rewritten; in exchange, a clean result covers only the pair it was shown.

## 2. What Alive2 checks

For a source function and a target function, on every input, Alive2 checks the [[transformation-refinement|refinement]] conditions. The paper lists them as a sequence of solver queries, in this order:

1. No precondition is always false (a guard against a broken encoding).
2. *"The target triggers UB only when the source does."*
3. *"The return domain of the target is equal to that of the source, except for when the source triggers UB."*
4. *"The return value of the target is poison only when the source's return value is poison."*
5. *"The return value of the target is undef only when the source's return value is undef or poison."*
6. The two return values are equal when the source value is neither `undef` nor `poison`.
7. The final memory is refined.

Queries 2, 4 and 5 are the value order of [[undefined-behavior-undef-poison]], one level each. The two errors that appear in this vault's examples line up with the list: *"Target is more poisonous than source"* is query 4 failing and *"Value mismatch"* is query 6. That mapping is mine, read off the messages, not checked in Alive2's source.

## 3. How it works

**Figure — one refinement check.**

```mermaid
flowchart LR
  SRC["source function, LLVM IR"]
  TGT["target function, LLVM IR"]
  ENC["convert to Alive2 IR, then execute symbolically"]
  Q["negated refinement formula"]
  Z3["SMT solver (Z3)"]
  OK["unsat: seems to be correct"]
  CEX["sat: a counterexample input"]
  UNK["timeout or unsupported feature: no verdict"]
  SRC --> ENC
  TGT --> ENC
  ENC --> Q --> Z3
  Z3 --> OK
  Z3 --> CEX
  Z3 --> UNK
```

Both functions are turned into formulas over the same symbolic input; the solver is asked whether refinement can be violated. A satisfying assignment is a concrete input that exposes the bug.

- **Symbolic execution to SMT.** Each function becomes expressions for its final state: the return value, the memory, and a UB flag. Alive2's own README lists the pieces as an IR, a symbolic executor, an LLVM-to-Alive2-IR converter, the refinement check, and an SMT layer.
- **Negate and ask for a model.** The refinement formula is negated and the solver is asked to prove it unsatisfiable. A model is the counterexample that gets printed.
- **Nondeterminism costs a quantifier.** `undef` and `freeze` let one input have several outcomes. Refinement then reads "for every target outcome there **exists** a matching source outcome", so the negated query alternates quantifiers. That is why `undef` inputs make proofs slow, and why the tool offers `-disable-undef-input`.
- **Loops are unrolled.** Alive2 unrolls every loop a fixed number of times and checks the loop-free result. This is the "bounded" in the paper's title.
- **Calls are related, not inlined.** For a call to the same function on both sides, Alive2 assumes that refined arguments and memory give refined results. A call that exists only in the target fails the check: in the paper's words, *"it is illegal to introduce new function calls."*
- **Unsupported features are over-approximated.** An unknown intrinsic is treated as a function that may change all memory. If a counterexample depends on such an approximation, Alive2 **withholds the report** and lists the feature instead. The stated design goal is *"a zero false-alarm rate."*

## 4. In LLVM — how it is run

> [!example]+ A proof and a counterexample (tool output)
> A file with a `@src…` and a `@tgt…` function per claim, pasted into [alive2.llvm.org/ce](https://alive2.llvm.org/ce/):
> ```llvm
> define i1 @src_sel(i1 %a, i1 %b) {
>   %r = select i1 %a, i1 %b, i1 false
>   ret i1 %r
> }
> define i1 @tgt_sel(i1 %a, i1 %b) {
>   %r = and i1 %a, %b
>   ret i1 %r
> }
> ```
> ```text
> Transformation doesn't verify!
> ERROR: Target is more poisonous than source
> NOTE: The counterexample is unique.
> Example:
> i1 %a = #x0 (0)
> i1 %b = poison
> Source:
> i1 %r = #x0 (0)
> Target:
> i1 %r = poison
> ```
> The `select` ignores the arm it does not take; the `and` does not. Adding `%fb = freeze i1 %b` and using `%fb` in the `and` gives *"Transformation seems to be correct!"*. This is why InstCombine leaves that `select` alone ([[undefined-behavior-undef-poison#4. In LLVM — the rules deciding real folds|the rules deciding real folds]]).

| Entry point | What it validates |
|---|---|
| `alive-tv src.ll tgt.ll`, or one file with `src`/`tgt` functions | a hand-written claim |
| `alive-tv foo.ll` (one file) | `foo.ll` against itself after *"an optimization pipeline similar to -O2, but without any interprocedural passes"* |
| `alive-tv -passes=instcombine foo.ll` | one named pass on one file |
| the `opt` and `clang` plugins; `alivecc` / `alive++` | every IR-level transformation of a real compilation |
| [alive2.llvm.org/ce](https://alive2.llvm.org/ce/) | `alive-tv` in the browser |

**Where the project relies on it.**

- The InstCombine contributor guide requires it: a pull request *"should contain one or more alive2 proofs for the correctness of the proposed transform"*, written as `@src` and `@tgt` functions, with preconditions expressed through `llvm.assume`.
- The Alive2 maintainers run it over `llvm/test/Transforms` on LLVM's `main` branch every day.
- The UB manual tells test authors to avoid needless immediate UB because it *"prevents verification tools like Alive from validating the correctness of the optimization"*: on an input where the source is UB, every target passes.

> [!tip] Reading a verdict
> **"Transformation seems to be correct!"** means no counterexample exists *within the bounds*. **"Transformation doesn't verify!"** comes with an input, and by design is a real violation of Alive2's reading of the semantics. A timeout is neither. The guide's advice for timeouts is to shrink the proof: fewer instructions, narrower integers (`i8` rather than `i32`).

## 5. Where it's used

Alive2 turns the correctness argument of [[transformation-refinement]] from a table you fill in by hand into a query you can run. The paper reports that running it over LLVM's unit tests *"discovered and reported 47 new bugs"* and led to *"eight patches to the LLVM Language Reference"*; the repository keeps a running list in `BugList.md`.

## 6. Limitations

- **Bounded.** A bug that needs more loop iterations than the unroll factor is missed. The paper says so directly: Alive2 *"will miss refinement failures that require more loop iterations to manifest."*
- **Intraprocedural only.** The README's warning: *"Alive2 does not support inter-procedural transformations. Alive2 may produce spurious counterexamples if run with such passes."* Inlining and IPSCCP are out of scope.
- **One run, not the pass.** A proof for `i8` at one constant says nothing about `i64` or another constant. A fold is trusted because its `@src`/`@tgt` pair is written generally, not because Alive2 looked at the C++.
- **`-disable-undef-input` is unsound.** It assumes arguments are never `undef`; the tool's own timeout message says it *"can cause Alive2 to miss bugs."*
- **Its semantics is an interpretation.** Alive2 encodes the LangRef as its authors read it. Where the LangRef is silent or the implementation disagrees, a report may be a bug in LLVM, in the LangRef, or in Alive2.
- **It follows `main`.** Alive2 is *"always intended to be built against the latest version of LLVM"*, so the online instance may disagree with the release in [[llvm-version]].

> [!danger] Unverified — feature coverage today, and the other validators
> - The paper (2021) lists function pointers, integer-to-pointer casts and non-IEEE-754 floating point as unsupported, and notes that no formal model of type-based aliasing existed. I did not check which of these still hold.
> - The online instance also offers a `backend-tv` for AArch64 and RISC-V 64. I saw the entries and did not look at what they check.
> - From memory, papers not opened: the term comes from Pnueli, Siegel and Singerman (*Translation Validation*, 1998); Necula (*Translation Validation for an Optimizing Compiler*, 2000) applied it to GCC; earlier LLVM validators include Tristan, Govereau and Morrisett (*Evaluating Value-Graph Translation Validation for LLVM*) and **Crellvm** (*Verified Credible Compilation for LLVM*, 2018), in which the compiler emits a proof that a verified checker accepts. Titles, authors and years were confirmed in Crossref; the descriptions were not.

> [!summary] Things to always remember
> 1. **Translation validation proves a pair, not a pass.** Alive2 answers "does this target refine this source?"
> 2. **It is refinement, encoded for an SMT solver**: UB first, then poison, then undef, then values, then memory.
> 3. **"Seems to be correct" is bounded**: loops are unrolled, the solver can time out, interprocedural passes are not supported.
> 4. **A counterexample is a concrete input.** Read which side is `poison` or UB and the bug is usually visible in one line.

> [!quote] Sources & confidence
> - **Alive2 paper**, read 2026-12-24: Lopes, Lee, Hur, Liu, Regehr, *Alive2: Bounded Translation Validation for LLVM*, PLDI 2021, [PDF](https://web.ist.utl.pt/nuno.lopes/pubs/alive2-pldi21.pdf) (abstract, introduction, the sections on unsupported features, verifying correctness, SMT encoding, and loops).
> - **Alive2 README**, `master` as of 2026-12-24: [AliveToolkit/alive2](https://github.com/AliveToolkit/alive2). Alive2 is out of tree and is not pinned to the vault's LLVM tag.
> - **Checked at the tag in [[llvm-version]]:** `llvm/docs/InstCombineContributorGuide.md` (proof requirement, `@src`/`@tgt`, timeout advice); `llvm/docs/UndefinedBehavior.rst` (tests without UB).
> - **Tool output:** `alive-tv` on [alive2.llvm.org/ce](https://alive2.llvm.org/ce/), run 2026-12-24.
> - Status stays `unverified`: the note was written and checked in one pass, and the callout above lists what was not checked.
