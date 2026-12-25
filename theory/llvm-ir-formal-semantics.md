---
title: Formal Semantics of LLVM IR
facet: theory
stage: ir
ecosystem: [llvm]
concepts: [llvm-ir, transformation-correctness]
docs: "LangRef (the prose specification) ↗ https://llvm.org/docs/LangRef.html · Vellvm ↗ https://vellvm.github.io/vellvm/"
prereqs: [undefined-behavior-undef-poison, transformation-refinement]
related: [translation-validation, llvm-basics, instruction-combining]
tags: [kind/theory, status/unverified, version-sensitive]
status: unverified
verified_on: ""
---

# Formal Semantics of LLVM IR

> 🧭 **Theory** · `theory · ir · llvm` · Index [[LLVM.MOC]] · Chapters: [[LLVM-IR.MOC]] · [[Transformation-Correctness.MOC]] · v [[llvm-version]]
> **Prerequisites:** [[undefined-behavior-undef-poison]], [[transformation-refinement]] · **Related:** [[translation-validation]]

> [!abstract] Chapter map
> [[transformation-refinement|Refinement]] compares the *behaviors* of two programs, so it needs something that says what the behaviors of an IR program are. The LangRef says it in English. This note surveys what exists beyond the English: **Vellvm** (a specification in the Rocq proof assistant), **Alive2** (an encoding for an SMT solver), and UB-aware **interpreters**. For each: what form it takes, what it covers, and what it leaves out.

> [!info]+ From classic compiler theory → LLVM
> | Classic concept | LLVM realization |
> |---|---|
> | Language definition | the **LangRef**, in prose, plus the UB manual |
> | Mechanized semantics (a definition a proof assistant can check) | **Vellvm**, in Rocq |
> | Verification-condition generation | **Alive2**'s SMT encoding of each instruction |
> | Reference interpreter | `llubi`, Vellvm's interpreter, `alive-exec` |

---

## 1. Definition

> [!note] What "formal semantics" means here
> A **formal semantics** of LLVM IR is a mathematical object that assigns to every IR program its set of possible behaviors, precisely enough that a machine can check a claim made against it. The claim that matters to a compiler is refinement: *this* program's behaviors are included in *that* one's.

The LangRef is the definition of LLVM IR, and it is not formal. The Alive2 paper puts both halves in one passage: having a specification document makes LLVM IR *"more amenable to formal methods than are most other compiler IRs"*, yet *"there have been numerous instances of ambiguity in the specification"* and *"points of disagreement between the specification and the implementation."* Every artifact below is somebody's attempt to pin the prose down, and none of them is the normative one.

## 2. What exists

> [!info] The landscape
> Rows are ordered from most to least normative.
>
> | Artifact | Form | Covers | Leaves out |
> |---|---|---|---|
> | **LangRef** + UB manual | English prose, in tree | the whole IR; it *is* the definition | precision: some rules are implied, not stated |
> | **Alive2** | SMT encoding; each value is a pair `(value, ispoison)` | integers, IEEE floating point, memory, and *"all of its forms of undefined behavior"*, one function at a time | whole programs; loops beyond the unroll bound |
> | **Vellvm** | definitions in **Rocq**; a program denotes an *interaction tree*; plus an extracted interpreter | *"most features of the core sequential fragment"*: arbitrary-width integers, floats, structs, arrays, pointers, casts, `poison`, SSA control flow, globals, mutually recursive functions, some intrinsics | concurrency, inline assembly, architecture-specific floating point, full C++ exceptions, some attributes |
> | **`llubi`** | an interpreter, C++, in tree on `main` | executing a program with UB tracked (*"UB-aware"* is its own description) | proofs of any kind; it runs one execution |

**Vellvm** is the one built to *prove* things. Its own summary: *"a specification of LLVM IR implemented in Rocq"*, with *"an abstract semantics aimed at formal verification of LLVM-based software and optimizations passes, along with an executable interpreter"*, where *"the interpreter is proved to be a valid refinement of the spec."* The specification states what behaviors are allowed; refinement is defined inside it; the interpreter is a second, runnable definition that is proved to stay within the first.

**Alive2** is the one LLVM developers actually run. Its semantics exists to be handed to a solver, so it is automatic and bounded rather than complete ([[translation-validation]]).

**`llubi`** shows how fast this area moves. It is in `llvm/tools/llubi` on `main`, described in its source as *"an UB-aware interpreter for programs in LLVM bitcode"* that *"is not built on top of the existing ExecutionEngine interface."* It is **absent at the tag in [[llvm-version]]**.

## 3. Three styles, three kinds of answer

| Style | Example | Can establish | Cannot |
|---|---|---|---|
| Mechanized in a proof assistant | Vellvm | a pass is correct for **all** programs, by a proof a person writes | anything automatically |
| Encoded for an SMT solver | Alive2 | one source/target pair is correct, automatically | unbounded loops; whole programs |
| Executable interpreter | `llubi`, Vellvm's interpreter | this run hits UB, or produces this value | anything about inputs that were not run |

The styles check each other. Vellvm tests its interpreter against `llubi` and against Clang-compiled code, and its October 2026 report gives a number: on a suite written from the LangRef's immediate-UB clauses, Vellvm *"agrees with 328 of the 363 assertions."*

## 4. Worked example — one line, three authorities

Take `%x = or i8 undef, 255`.

> [!example]+ What each semantics says
> | Authority | Meaning of `%x` | Evidence |
> |---|---|---|
> | LangRef, at the pinned tag | **255** | the *Undefined Values* section: `%X = or i8 undef, 255 ; always 255`, and switching on it is *"well-defined"* |
> | Alive2 | **255** | tool output below |
> | Vellvm, since October 2026 | **`poison`** | *"`undef` is now simply `poison`"*, with the stated consequence *"`or i8 undef, 255` is poison rather than 255"* |
>
> ```text
> %x = or i8 undef, 255 ; ret i8 %x    =>   ret i8 255       Transformation seems to be correct!
> ret i8 255                           =>   %x = or i8 undef, 255 ; ret i8 %x
>                                                            Transformation seems to be correct!
> %x = or i8 undef, 255 ; ret i8 %x    =>   ret i8 poison    Transformation doesn't verify!
> ERROR: Target is more poisonous than source
> ```

Alive2 agrees with the LangRef: refinement holds in both directions, so the value is exactly 255. Vellvm deliberately does not. It follows the project's direction of travel (remove `undef`, keep `poison`) and says so. It follows that a `switch` on `%x` is UB under Vellvm's reading and well defined under the LangRef's.

The lesson is general. **"Formally verified" always means "against this semantics".** Before trusting such a claim about LLVM IR, ask which semantics, and where it knowingly departs from the LangRef.

## 5. Where it's used

- **Reviewing folds.** Alive2's encoding is the semantics behind every `@src`/`@tgt` proof attached to an [[instruction-combining|InstCombine]] change.
- **Fixing the specification.** Formalizing forces the vague cases into the open. The Alive2 authors report *"eight patches to the LLVM Language Reference"*.
- **Finding compiler bugs by differential testing.** Vellvm lists this among its uses: run a program under the interpreter and under a real compiler, and compare.
- **Verified compilation on top of LLVM IR.** Vellvm names *"construct verified compilers in the same vein as CompCert or CakeML"* as a goal.

## 6. Limitations & future

- **Nothing here is normative.** When a formal semantics and the LangRef disagree, the LangRef wins by definition, and §4 shows that they do disagree.
- **Coverage stops at the sequential core.** Vellvm lists concurrency, inline assembly and architecture-specific floating point as unsupported. Alive2 stops at the function boundary.
- **The target moves.** Vellvm aims at parsing *"at least Clang version 17"*; Alive2 tracks LLVM `main`. Neither is tied to the release in [[llvm-version]].
- **Proofs lag the definitions.** Vellvm 3.0 (July 2026) removed `undef` from its semantics, and the same release notes say *"Meta-theory is temporarily unplugged, and intended to be progressively reincorporated."* The October 2026 post reports one proof back in place: the infinite-to-finite memory refinement *"still holds with no admitted lemmas."*
- **A standardization effort exists.** Vellvm's site records a November 2026 talk to an *"LLVM IR Formal Specifications Working Group"*. I did not look into what the group has produced.

> [!danger] Unverified — the rest of the landscape
> From memory unless noted; none of these papers was opened.
> - **Legacy Vellvm** (Zhao, Nagarakatte, Martin, Zdancewic; POPL 2012 and PLDI 2013): the original Coq formalization, used to verify a version of `mem2reg`. The Vellvm site confirms the papers and calls the old code base *"quite bitrotted"*.
> - **Memory models.** *Reconciling High-Level Optimizations and Low-Level Code in LLVM* (Lee et al., 2018) proposed a memory model with pointer provenance; *An SMT Encoding of LLVM's Memory Model for Bounded Translation Validation* (Lee et al., 2021) is what Alive2 uses; Vellvm's is *A Two-Phase Infinite/Finite Low-Level Memory Model* (Beck et al., 2024). Titles, authors and years confirmed in Crossref.
> - **Crellvm** (Kang et al., 2018): LLVM passes emit proofs that a Coq-verified checker validates. Title confirmed in Crossref.
> - **K-LLVM** (Li and Gunter, ECOOP 2020): an executable semantics in the K framework. Not confirmed anywhere.
> - **Lean.** A formalization of SSA peephole rewrites with LLVM-style `poison` semantics in Lean 4 (*Verifying Peephole Rewriting in SSA Compiler IRs*, ITP 2024, the `lean-mlir` project). Not confirmed anywhere.
> - **CompCert** (Leroy, CACM 2009) is the reference point for a verified compiler. It is not LLVM and has its own IRs.
> - *Towards Removing Undef Values from LLVM IR* (Lobo et al., 2026) is cited by Vellvm's release notes as the direction it follows. Existence confirmed in Crossref.

> [!summary] Things to always remember
> 1. **The LangRef is the definition and it is prose.** Every formal semantics of LLVM IR is an interpretation of it.
> 2. **Vellvm proves, Alive2 checks, interpreters run.** All programs with human effort; one pair automatically; one execution.
> 3. **They can disagree, on purpose.** `or i8 undef, 255` is 255 in the LangRef and Alive2, `poison` in Vellvm.
> 4. **Coverage is the sequential, single-function core.** Concurrency and whole-program reasoning are outside all of them.

> [!quote] Sources & confidence
> - **Checked 2026-12-24 at the tag in [[llvm-version]]:** `llvm/docs/LangRef.rst` (*Undefined Values*: the `or i8 undef, 255` example). `llvm/tools/llubi` returns 404 at the tag and exists on `main`; the quoted description is from `llubi.cpp` on `main`.
> - **Vellvm**, site as of 2026-12-24: [home](https://vellvm.github.io/vellvm/), [about](https://vellvm.github.io/vellvm/about/), [FAQ](https://vellvm.github.io/vellvm/faq/), [structure](https://vellvm.github.io/vellvm/structure/), the 3.0 release notes (2026-07-07) and the post *Better Support for UB* (2026-10-29). The FAQ still describes `undef` as a source of nondeterminism; the two later posts supersede it.
> - **Alive2:** the PLDI 2021 paper ([PDF](https://web.ist.utl.pt/nuno.lopes/pubs/alive2-pldi21.pdf)) for the quotations and the `(value, ispoison)` encoding; `alive-tv` on [alive2.llvm.org/ce](https://alive2.llvm.org/ce/) for the output, run 2026-12-24.
> - Status stays `unverified`: the note was written and checked in one pass, and the callout above lists what was not checked. Tagged `version-sensitive` because the `llubi` row changes with the pinned release.
