---
title: Instruction Combining
facet: concept
stage: optimization
ecosystem: [llvm]
concepts: [peephole-optimization, canonicalization]
implements:
  - { ecosystem: llvm, src: "llvm/lib/Transforms/InstCombine/" }
docs: "Passes — instcombine ↗ https://llvm.org/docs/Passes.html"
prereqs: [llvm-basics, ssa-form]
related: [value-numbering, visitor-pattern, transformation-refinement, undefined-behavior-undef-poison, translation-validation, llvm-ir-formal-semantics]
tags: [kind/transform, status/unverified]
status: unverified
verified_on: ""
---

# Instruction Combining

> 🧭 **Concept** · `concept · optimization · llvm` · Index [[LLVM.MOC]]
> **Prerequisites:** [[llvm-basics]], [[ssa-form]] · **Contrast:** [[value-numbering]] · **Mechanism:** [[visitor-pattern]] · **Correctness:** [[transformation-refinement]]

> [!abstract] Chapter map
> The **peephole / canonicalization** pass: rewrite small instruction patterns into fewer, simpler, more *canonical* ones — **without touching the CFG** — driven by a worklist.

> [!tip] See it live
> [[running-example#4. Interprocedural — inlining and constant folding|The running example]] shows an instcombine canonicalization: once `k = 4` is inlined, `mul %0, 4` becomes `shl %0, 2` (multiply by a power of two → shift).

> [!info]+ From classic compiler theory → LLVM
> | Classic concept | LLVM realization |
> |---|---|
> | Peephole optimization | `instcombine` (but over IR, pattern-based, target-independent) |
> | Algebraic simplification | fold `x+0`, `x*1`, `(x+1)+1 → x+2`, … |
> | Canonicalization (normal forms) | constants to the RHS, fixed operator ordering |
> | Local CSE | *not* this pass — redundancy across blocks is [[value-numbering\|GVN]]'s job |

---

### 1. Instruction combination

> [!note] Definition
> In LLVM, `instcombine` is a **function-level** transform pass that rewrites/folds instructions one at a time into **fewer, simpler, more canonical** ones. ==It does **not** modify the CFG.==

> [!example]+ Fold a chain of adds
> **Input** (two sequential adds):
> ```llvm
> %Y = add i32 %X, 1
> %Z = add i32 %Y, 1
> ```
> **Transformed** (no intermediate result):
> ```llvm
> %Z = add i32 %X, 2
> ```
>
> Try it: wrap in a function, then `opt -passes=instcombine -S chain.ll`

> [!info] How it works — a worklist algorithm
> **Seed:** one sweep over blocks reachable from `entry`; unreachable code never enters the list. Then repeatedly pop an instruction and apply:
>
> | Step | What it does |
> |---|---|
> | **Fold** | if a binary operator has a constant operand, move it to the **right-hand side** (canonical form), then constant-fold |
> | **Rewrite** | bitwise ops with constant operands are grouped so **shifts** come first, then `or`, then `and`, then `xor`; compares are canonicalized toward strict, unsigned predicates (e.g. `ule x,7` → `ult x,8`; signed → unsigned when the sign is known) |

> [!figure]+ Animation — the worklist running the add-chain example to a fixed point
> ![instruction-combining-worklist.gif](attachments/instruction-combining-worklist.gif)
> Each rewrite can expose new opportunities, so changed instructions and their users are pushed back on the worklist — the fixed point arrives when no pattern fires. (Regenerate: `_meta/anim/storyboards/instruction-combining-worklist.json`.)

> [!warning] What instcombine is *not*
> CFG rewriting is deliberately left to [[simplifycfg]], cross-block redundancy elimination to [[value-numbering|GVN]], and expression re-ordering to [[reassociation]] — instcombine's canonical forms make *those* passes far more effective.

> [!info] When is a fold correct?
> Every rewrite in this pass has to be a **[[transformation-refinement|refinement]]**: on each input, the new instructions may show only behaviors the old ones already allowed. The chapter [[Transformation-Correctness.MOC|Transformation Correctness]] covers that side of the pass in four notes:
>
> | Question | Note |
> |---|---|
> | What do `nsw`, `poison`, `undef` and `freeze` mean, and how do they flow through a fold? | [[undefined-behavior-undef-poison]] |
> | Why is "the target has fewer behaviors than the source" the right condition? | [[transformation-refinement]] |
> | How is a fold checked mechanically (Alive2, `@src` / `@tgt` proofs)? | [[translation-validation]] |
> | What does "behavior" mean precisely (LangRef, Vellvm, Alive2's encoding)? | [[llvm-ir-formal-semantics]] |
>
> The `mul` → `shl` rewrite from the tip above is the worked example in [[transformation-refinement#3. Worked example — InstCombine's mul by a power of two|the refinement note]]: InstCombine keeps `nsw` on `shl nsw %0, 2` and drops it when the multiplier is the sign-bit constant, because keeping it there would add a behavior. The contributor guide asks every new fold to come with an Alive2 proof.

> [!quote] Sources
> - **Source:** [`llvm/lib/Transforms/InstCombine/`](https://github.com/llvm/llvm-project/tree/main/llvm/lib/Transforms/InstCombine)
> - [LLVM Passes — `instcombine`](https://llvm.org/docs/Passes.html#instcombine-combine-redundant-instructions)
> - [InstCombine contributor's guide](https://llvm.org/docs/InstCombineContributorGuide.html)
