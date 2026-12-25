---
title: Undefined Behavior, undef, and poison
facet: concept
stage: ir
ecosystem: [llvm]
concepts: [llvm-ir, transformation-correctness]
docs: "LangRef — Undefined Values, Poison Values, freeze ↗ https://llvm.org/docs/LangRef.html#undefined-values"
prereqs: [llvm-basics, ssa-form]
related: [transformation-refinement, translation-validation, llvm-ir-formal-semantics, instruction-combining, getelementptr, mem2reg, loop-unswitching]
tags: [kind/concept, status/unverified]
status: unverified
verified_on: ""
---

# Undefined Behavior, `undef`, and `poison`

> 🧭 **Concept** · `concept · ir · llvm` · Index [[LLVM.MOC]] · Chapters: [[LLVM-IR.MOC]] · [[Transformation-Correctness.MOC]] · v [[llvm-version]]
> **Prerequisites:** [[llvm-basics]], [[ssa-form]] · **Next:** [[transformation-refinement]] (what these let a pass do) · **Checked by:** [[translation-validation|Alive2]]

> [!abstract] Chapter map
> LLVM IR has **three strengths of "undefined"**: *immediate UB* (the program has no meaning from here on), **`poison`** (a tainted value that is harmless until something observable depends on it), and **`undef`** (an arbitrary bit pattern, chosen again at every use). This note says what each is, why the IR needs all three, how each one flows through instructions, and what `freeze` does to them. It is the vocabulary every "is this rewrite correct?" argument is written in.

> [!info]+ From classic compiler theory → LLVM
> | Classic concept | LLVM realization |
> |---|---|
> | Source-language UB (C signed overflow, out-of-bounds, uninitialized read) | split into **immediate UB** and **deferred UB** (`poison`, `undef`) |
> | "The compiler may assume UB never happens" | flags that turn a corner case into `poison`: `nsw`, `nuw`, `exact`, `inbounds`, `nneg`, `disjoint`, `samesign` |
> | Uninitialized variable | `undef` (a load of uninitialized memory) |
> | Nondeterministic choice, made once | `freeze` |

---

## 1. Definition — three strengths of undefined

> [!note] The value order
> LLVM's UB manual states the order outright: **immediate UB > poison > undef > freeze(poison) > concrete value**, and *"it is only valid to transform values from the left to the right."* A pass may replace a `poison` with a constant; it may never replace a constant with `poison`.

**Figure — the only direction a transformation may move a value.**

```mermaid
flowchart LR
  UB["immediate UB"]
  P["poison"]
  U["undef"]
  F["freeze(poison)"]
  C["concrete value"]
  UB --> P --> U --> F --> C
```

Each arrow makes the program *more defined*. Moving right is always allowed; moving left invents behavior the source did not have. [[transformation-refinement]] turns this picture into the correctness condition for a pass.

| | What it is | Who produces it | What a pass may put in its place |
|---|---|---|---|
| **Immediate UB** | The execution has no defined meaning. *"If a program triggers UB, then we are not required to preserve any of its observable behavior, including I/O."* | `udiv`/`sdiv`/`urem`/`srem` by zero; `sdiv` overflow; `load`/`store` through a pointer that is not well defined; `br`/`switch` on `undef` or `poison`; reaching `unreachable` | anything at all |
| **`poison`** | *"A result of an erroneous operation."* It taints what is computed from it. | a violated flag: `add nsw` that overflows, `shl` by ≥ the bit width, `getelementptr inbounds` that leaves its object, `zext nneg` of a negative value | `undef`, or any value of the type |
| **`undef`** | *"The user of the value may receive an unspecified bit-pattern"*, and two uses need not agree. | a load of uninitialized memory; the `undef` constant | any concrete value, or a `freeze` |
| **`freeze` result** | *"An arbitrary, but fixed, value."* Every use sees the same one. | `freeze` applied to `undef` or `poison` | (it is already a well-defined value) |

The LangRef's name for the good case is a **well-defined value**: one that *"does not have an undef bit and is not poison."* The `noundef` attribute promises exactly that, and breaking the promise is immediate UB.

## 2. Why LLVM has them

**Why UB at all.** A front end hands the optimizer facts it cannot rediscover. C says signed overflow never happens, so Clang marks the arithmetic `nsw`; the running example's increment is `add nsw i32 %7, 1` ([[running-example#2. Front-end IR — everything is a stack slot|front-end IR]]). With that flag the optimizer may reason about the mathematical integer, not the wrapped machine word.

**Why *deferred* UB.** If overflow were immediate UB, an `add nsw` could not be moved to a point where it did not already execute: hoisting it out of a loop that runs zero times would *introduce* UB. The UB manual's own example is a division:

> [!example]+ Speculating an instruction that has immediate UB is wrong
> ```llvm
> define i32 @f(i1 %c, i32 %v) {
>   br i1 %c, label %then, label %else
> then:
>   %div = udiv i32 3, %v
>   br label %ret
> else:
>   br label %ret
> ret:
>   %r = phi i32 [ %div, %then ], [ 0, %else ]
>   ret i32 %r
> }
> ```
> Turning this into `%div = udiv i32 3, %v` followed by `select i1 %c, i32 %div, i32 0` is **not** correct: `f(false, 0)` returned 0 before and is UB after. Had the corner case produced `poison` instead, the `select` would have discarded it and the rewrite would be fine.

The UB manual's rule of thumb: **immediate UB only for operations that trap on most CPUs; deferred UB where CPUs merely disagree on the result.** That is why an over-wide shift is `poison` (x86 and ARM give different answers, neither traps) while division by zero is UB.

**Why `undef` as well.** It models uninitialized memory cheaply: `alloca` memory is uninitialized and *"loading from uninitialized memory produces an undefined value."* [[mem2reg]] relies on it: a load that no store reaches is replaced with `UndefValue::get(...)` in `PromoteMemoryToRegister.cpp`.

> [!warning] `undef` is deprecated, and its mere existence blocks optimizations
> The LangRef says to use `poison` *"whenever possible"*, and the UB manual restricts `undef` to *"representing loads of uninitialized memory"*, the one case with no replacement yet. The damage is that a pass must assume **any** value might be `undef`, so a rewrite that uses a value more times than the source did is suspect. §4 shows the standard example.

## 3. How they propagate

> [!info] Propagation rules, by instruction kind
> Each row is a statement in the LangRef or the UB manual at the pinned tag.
>
> | Instruction | `poison` operand | `undef` operand |
> |---|---|---|
> | Arithmetic, bitwise, casts, `icmp`, `getelementptr` | result is `poison` (*"most instructions return poison when one of their arguments is poison"*), even `and i32 %poison, 0` | result is whatever the bits allow: `add %x, undef` is `undef`, but `and %x, undef` is **not** `undef` (a zero bit of `%x` forces a zero) |
> | `select` | `poison` only if the **condition** or the **selected arm** is `poison` | an `undef` condition picks either arm; the result must still come from one of the two operands |
> | `freeze` | returns an arbitrary but fixed value | same |
> | `br`, `switch` | immediate UB | immediate UB |
> | divisor of `udiv`/`sdiv`/`urem`/`srem` | immediate UB | UB (the `undef` may be chosen as 0) |
> | pointer operand of `load`/`store` | immediate UB | immediate UB (*"not a well-defined value"*) |
> | value operand of `store` | the `poison` is stored, and a later `load` reads `poison` back | the `undef` is stored |
> | argument or return value marked `noundef` | immediate UB | immediate UB |
> | callee of `call`/`invoke` | immediate UB | (not stated in the LangRef's list) |

Three consequences are worth memorizing.

1. **`poison` is contagious, `select` is the firewall.** A `select` does not look at the arm it does not pick. That single fact decides whether a `select` may be turned into `and`/`or` (§4).
2. **`undef` is per use.** In `%y = add i32 %x, %x` with `%x` being `undef`, the two reads may see different values, so `%y` can be odd. The LangRef's wording: an `undef` *"doesn't actually have a live range."*
3. **Deferred UB becomes immediate UB at a sink.** `poison` flowing into a branch condition, a divisor, a dereferenced pointer or a `noundef` position is UB. Everywhere else it is only a value nobody should look at.

> [!danger] Unverified — `phi`
> The usual statement is that a `phi` is `poison` only when the incoming value **for the edge actually taken** is `poison`. The LangRef at the pinned tag does not say this as a poison rule; it follows from the `phi` semantics (*"takes on the value specified by the pair corresponding to the predecessor basic block that executed"*). Alive2 implements it that way, which I did not check in Alive2's source.

## 4. In LLVM — the rules deciding real folds

Every function below went through `opt -passes=instcombine -S`; the right-hand column is the tool's output, not hand-written.

> [!example]+ `nsw` buys a fold — `(x + 1) > x` becomes `true`
> ```llvm
> define i1 @inc_gt(i8 %x) {              ; opt output:
>   %a = add nsw i8 %x, 1                 ;   ret i1 true
>   %c = icmp sgt i8 %a, %x
>   ret i1 %c
> }
> define i1 @inc_gt_wrap(i8 %x) {         ; opt output:
>   %a = add i8 %x, 1                     ;   %c = icmp ne i8 %x, 127
>   %c = icmp sgt i8 %a, %x               ;   ret i1 %c
>   ret i1 %c
> }
> ```
> With `nsw`, the one input where the comparison is false (`%x = 127`) makes `%a` `poison`, so the optimizer is free to answer `true` there too. Without `nsw` that input is well defined and the answer must stay `false`. The fold itself is `icmp (X+Y), X -> icmp Y, 0 for equalities or if there is no overflow` in `InstructionSimplify.cpp`, guarded by `hasNoSignedWrap` for a signed predicate; InstCombine reaches it through `simplifyICmpInst`.

> [!example]+ `select` blocks `poison`, `and` does not
> ```llvm
> define i1 @logical_and(i1 %a, i1 %b) {                ; opt output: unchanged
>   %r = select i1 %a, i1 %b, i1 false
>   ret i1 %r
> }
> define i1 @logical_and_noundef(i1 %a, i1 noundef %b) { ; opt output:
>   %r = select i1 %a, i1 %b, i1 false                  ;   %r = and i1 %a, %b
>   ret i1 %r
> }
> ```
> When `%a` is false the `select` returns `false` even if `%b` is `poison`; `and i1 %a, %b` would return `poison`. InstCombine therefore keeps the `select` and rewrites it only once `%b` is known not to be `poison` (here by `noundef`). Freezing `%b` first is the other legal route. Alive2's counterexample for the unguarded rewrite is exactly `%a = 0, %b = poison` ([[translation-validation]] shows the run).

> [!example]+ `undef` makes duplicating a use unsafe
> ```llvm
> define i8 @add_self(i8 %x) {            ; opt output:
>   %r = add i8 %x, %x                    ;   %r = shl i8 %x, 1
>   ret i8 %r
> }
> ```
> InstCombine goes from **two** uses of `%x` to **one**. The opposite direction, `mul i8 %x, 2` into `add i8 %x, %x`, is wrong: if `%x` is `undef` the product is always even while the sum can be odd. Alive2 reports that rewrite as a value mismatch with `%x = undef`.

**`freeze` in a pass.** [[loop-unswitching|Loop unswitching]] hoists a loop-invariant branch out of a loop. If the loop body never ran, the original program never branched on that condition; the unswitched one always does, and branching on `poison` is UB. `SimpleLoopUnswitch.cpp` therefore freezes the condition (`freeze-loop-unswitch-cond`, `cl::init(true)`).

## 5. Where it's used

- **Induction-variable widening.** `WidenIV` in `SimplifyIndVar.cpp` checks `hasNoSignedWrap()` before sign-extending through a narrow `add`/`sub`/`mul`. Widening is what turned the running example's `i32` counter into the `i64` `%indvars.iv` ([[running-example#3. After mem2reg and loop opts|after mem2reg and loop opts]], [[induction-variables-and-strength-reduction]]); whether `nsw` or the loop guard supplied the no-wrap fact in that particular run was not traced.
- **Addressing.** `getelementptr inbounds` yields `poison` when the address leaves its allocated object ([[getelementptr]]).
- **Front end.** Clang marks arguments `noundef` and signed arithmetic `nsw` ([[clang-codegen]]). Compiling `int f(int x){ return x+1; }` locally gave `add nsw i32 %3, 1`, and `add i32 %3, 1` with `-fwrapv`.
- **Dynamic checking.** [[sanitizers|UBSan]] traps source-level UB before it turns into silent `poison`; [[memory-sanitizer|MSan]] detects reads of uninitialized memory, the thing `undef` models.

## 6. Limitations & future

- **Three notions is one too many.** `undef` survives only for uninitialized memory. Until it is gone, every pass has to be correct for an input that changes value between uses.
- **`freeze` is not free.** After it, the value can no longer be treated as `poison`, so a fold that depended on the corner case being undefined no longer applies: `freeze` of the `add nsw` in §4 would stop `(x + 1) > x` from becoming `true`.
- **The rules live in prose.** The LangRef is the specification, and the gaps in it (the `phi` rule above is one) are settled in practice by what Alive2 implements. See [[llvm-ir-formal-semantics]].

> [!danger] Unverified — history and the removal effort
> From memory, not checked against a primary source: `freeze` was proposed in *Taming Undefined Behavior in LLVM* (Lee et al., PLDI 2017) and landed in LLVM 10; the same paper proposed dropping `undef` in favour of `poison` + `freeze`. A 2026 paper, *Towards Removing Undef Values from LLVM IR* (Lobo et al.), exists and is cited in Vellvm's release notes; I did not read it.

> [!summary] Things to always remember
> 1. **UB > poison > undef > freeze(poison) > concrete.** A pass may only move a value to the right.
> 2. **`poison` taints; `select` and `freeze` stop it.** It becomes UB only at a sink: branch, divisor, dereference, `noundef`.
> 3. **`undef` is chosen again at every use**, so a rewrite that adds a use of a value can be wrong.
> 4. **Immediate UB is for traps; `poison` is for everything else**, because `poison` lets instructions be speculated.

> [!quote] Sources & confidence
> - **Checked 2026-12-24 at the tag in [[llvm-version]]:** `llvm/docs/LangRef.rst` (*Undefined Values*, *Poison Values*, *Well-Defined Values*, `freeze`, `noundef`, and the semantics of `add`, `mul`, `udiv`, `sdiv`, `shl`, `select`, `phi`, `br`, `switch`, `alloca`, `load`, `store`); `llvm/docs/UndefinedBehavior.rst` (the value order, the `udiv` speculation example, the immediate-vs-deferred rule).
> - **Source read at the same tag:** `InstructionSimplify.cpp` (the `icmp (X+Y), X` fold), `PromoteMemoryToRegister.cpp` (`UndefValue::get`), `SimpleLoopUnswitch.cpp` (`freeze-loop-unswitch-cond`), `SimplifyIndVar.cpp` (`WidenIV`).
> - **Tool output:** `opt -passes=instcombine -S` from `opt` 22.1.0 on Compiler Explorer, which is the same release series as the tag but not the tag itself. The `-fwrapv` comparison used the local Apple clang.
> - Status stays `unverified`: the note was written and checked in one pass, and the two callouts above are open.
> - Links track `main` for navigation: [LangRef](https://llvm.org/docs/LangRef.html#undefined-values) · [UB manual](https://llvm.org/docs/UndefinedBehavior.html) · [`InstructionSimplify.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Analysis/InstructionSimplify.cpp)
