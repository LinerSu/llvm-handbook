---
title: Refinement — when a transformation is correct
facet: theory
stage: optimization
ecosystem: [general, llvm]
concepts: [transformation-correctness]
docs: "Lopes et al., Alive2: Bounded Translation Validation for LLVM (PLDI 2021) ↗ https://web.ist.utl.pt/nuno.lopes/pubs/alive2-pldi21.pdf"
prereqs: [undefined-behavior-undef-poison]
related: [translation-validation, llvm-ir-formal-semantics, instruction-combining, dataflow-foundations, running-example]
tags: [kind/theory, status/unverified]
status: unverified
verified_on: ""
---

# Refinement — when a transformation is correct

> 🧭 **Theory** · `theory · optimization · general + llvm` · Index [[LLVM.MOC]] · Chapter: [[Transformation-Correctness.MOC]] · v [[llvm-version]]
> **Prerequisites:** [[undefined-behavior-undef-poison]] · **Checked mechanically by:** [[translation-validation|Alive2]] · **Needs:** [[llvm-ir-formal-semantics|a semantics to be stated against]]

> [!abstract] Chapter map
> The vault's pass notes say *how* a rewrite works. This note says *when it is allowed*: a transformation is correct iff, for every input, **every behavior of the target is a behavior the source already allowed**. The target may have fewer behaviors, never more. The note derives that condition, shows why neither "equal" nor "more" would do, and works one InstCombine fold through it by hand and by tool.

> [!info]+ From classic compiler theory → LLVM
> | Classic concept | LLVM realization |
> |---|---|
> | Semantic preservation of a compiler pass | **refinement** between a source and a target function |
> | "Observable behavior" | return value, final memory, and whether UB was triggered |
> | Nondeterministic specification, deterministic implementation | `undef`, `poison` and `freeze` in the source; the pass picks |
> | Soundness of an analysis (over-approximate) | the mirror image: a transformation must *under*-approximate |

---

## 1. Definition

> [!note] Refinement
> Let $\mathrm{Beh}(f, I)$ be the set of outcomes function $f$ can produce on input $I$. An outcome is a final state: the return value, the memory at the return, and a flag for "triggered UB". A target $f_{tgt}$ **refines** a source $f_{src}$ iff
>
> $$\forall I.\;\; \mathrm{Beh}(f_{tgt}, I) \subseteq \mathrm{Beh}(f_{src}, I)$$
>
> read with two conventions. **UB is every behavior:** if the source triggers UB on $I$, its set is "anything", so the condition holds whatever the target does. **Values are compared up to definedness:** a source `poison` is matched by any target value, a source `undef` by any value that is equally or more defined, and a concrete source value only by itself.

The second convention is the value order of [[undefined-behavior-undef-poison]] read as a relation. Write $v \sqsupseteq v'$ for "$v$ is refined by $v'$":

| Source value $v$ | Target values $v'$ with $v \sqsupseteq v'$ |
|---|---|
| `poison` | anything: `poison`, `undef`, or any concrete value |
| `undef` | `undef`, or any concrete value. **Not** `poison` |
| concrete `c` | `c` only |

A set appears in the definition because one input can have several outcomes: `undef` and `freeze` are nondeterministic. The Alive2 paper states the consequence in one line: refinement *"allows a transformation to remove non-determinism, but not to add it"*, and *"in the absence of undefined behaviors, refinement degenerates to simple equivalence."*

## 2. Why "fewer", and not "equal" or "more"

> [!info] The three candidate conditions
> | Condition | What it would mean | Verdict |
> |---|---|---|
> | $\mathrm{Beh}(tgt) = \mathrm{Beh}(src)$ | the target keeps every freedom the source had | **Too strict.** A compiler exists to pick one behavior. Folding `(x + 1) > x` to `true` under `nsw` shrinks the set at `x = INT_MAX` from "anything" to `{true}`, and equality would forbid it. |
> | $\mathrm{Beh}(tgt) \supseteq \mathrm{Beh}(src)$ | the target may do things the source could not | **Unsound.** A program that was correct under every source behavior can now fail. |
> | $\mathrm{Beh}(tgt) \subseteq \mathrm{Beh}(src)$ | everything the target does was already permitted | **Correct, and the weakest condition that is.** |

The argument for $\subseteq$ is a contract argument. Whoever wrote or generated the source accepted *every* behavior in $\mathrm{Beh}(src, I)$. The optimized program showing any one of them breaks no promise. That is also the whole justification for exploiting UB: on an input where the source is UB the promise is empty, so nothing the target does can break it.

**Refinement is a preorder, and that is what makes a pass pipeline work.**

```mermaid
flowchart LR
  P0["P0: front-end IR"]
  P1["P1"]
  P2["P2"]
  PN["Pn: final IR"]
  P0 -->|"pass 1 refines"| P1
  P1 -->|"pass 2 refines"| P2
  P2 -->|"..."| PN
```

Subset inclusion is reflexive and transitive, so $\mathrm{Beh}(P_n) \subseteq \dots \subseteq \mathrm{Beh}(P_1) \subseteq \mathrm{Beh}(P_0)$: each pass can be judged alone, with no knowledge of its neighbours. It is **not** symmetric. Once a pass has discarded a behavior, no later pass may reintroduce it, which is why a dropped `nsw` never comes back and why a pass that drops flags needlessly makes every later pass weaker.

## 3. Worked example — InstCombine's mul by a power of two

[[instruction-combining|InstCombine]] canonicalizes a multiply by $2^C$ into a left shift. The running example shows the result, `shl nsw i32 %0, 2` for `mul nsw i32 %0, 4` ([[running-example#4. Interprocedural — inlining and constant folding|inlining and constant folding]]). The interesting question is the flag: may the `shl` keep `nsw`?

> [!example]+ What `opt -passes=instcombine` does (tool output, `i8` for readability)
> ```llvm
> define i8 @mul4(i8 %x) {                ; opt output:
>   %r = mul nsw i8 %x, 4                 ;   %r = shl nsw i8 %x, 2
>   ret i8 %r
> }
> define i8 @mul_signbit(i8 %x) {         ; opt output:
>   %r = mul nsw i8 %x, -128              ;   %r = shl i8 %x, 7      <- nsw is gone
>   ret i8 %r
> }
> ```

The flag is kept for $C = 2$ and dropped for $C = 7$, the sign-bit position. The code in `InstCombinerImpl::visitMul` that does it:

```cpp
// Replace X*(2^C) with X << C, where C is either a scalar or a vector.
if (Constant *NewCst = ConstantExpr::getExactLogBase2(C1)) {
  BinaryOperator *Shl = BinaryOperator::CreateShl(NewOp, NewCst);
  if (HasNUW)
    Shl->setHasNoUnsignedWrap();
  if (HasNSW) {
    const APInt *V;
    if (match(NewCst, m_APInt(V)) && *V != V->getBitWidth() - 1)
      Shl->setHasNoSignedWrap();
  }
  return Shl;
}
```

That one comparison, `*V != V->getBitWidth() - 1`, is a refinement side-condition. Check it by hand. `mul nsw` is `poison` on signed overflow; `shl nsw` is `poison` *"if it shifts out any bits that disagree with the resultant sign bit"*. In `i8`, $-128$ is the bit pattern $2^7$, and:

| `%x` | source `mul nsw i8 %x, -128` | target A `shl i8 %x, 7` | target B `shl nsw i8 %x, 7` |
|---|---|---|---|
| `0` | `0` | `0` ✓ | `0` ✓ |
| `1` | `-128` (no overflow) | `-128` ✓ | **`poison`** ✗ |
| `2` | `poison` ($-256$ overflows) | `0` ✓ | `poison` ✓ |
| `-1` | `poison` ($+128$ overflows) | `-128` ✓ | `-128` ✓ |

- **Target A (what InstCombine emits) refines the source.** Where the source is concrete (`%x` is 0 or 1) the target agrees; everywhere else the source is `poison`, which any value refines. It is a *strict* refinement: at `%x = 2` the source allowed anything and the target commits to `0`.
- **Target B does not.** At `%x = 1` the source is the concrete value `-128` and the target is `poison`: the target has a behavior the source lacked. Multiplying by $-128$ does not overflow there; shifting, which multiplies by $+128$, does.
- **For $C = 2$ both flags agree.** `mul nsw i8 %x, 4` and `shl nsw i8 %x, 2` are `poison` on exactly the inputs outside $[-32, 31]$ and equal inside it, so here refinement holds in both directions and is an equivalence.

> [!example]+ The same three checks by Alive2 (tool output, abridged)
> ```text
> %r = mul nsw i8 %x, 4      =>   %r = shl nsw i8 %x, 2     Transformation seems to be correct!
> %r = mul nsw i8 %x, 128    =>   %r = shl i8 %x, 7         Transformation seems to be correct!
> %r = mul nsw i8 %x, 128    =>   %r = shl nsw i8 %x, 7     Transformation doesn't verify!
>
> ERROR: Target is more poisonous than source
> NOTE: The counterexample is unique.
> Example:
> i8 %x = #x01 (1)
> Source value: #x80 (128, -128)
> Target value: poison
> ```
> Alive2 finds the same single input the table does (it prints `-128` as `128`). Running the second pair backwards, `shl i8 %x, 7` into `mul nsw i8 %x, -128`, also fails with *"Target is more poisonous than source"*: refinement is one-way.

The pattern generalizes: **dropping a poison-generating flag is always a refinement; keeping or adding one needs a proof.** The InstCombine contributor guide's instruction on whether a fold may preserve flags is three words long: *"Check with alive2."*

## 4. The mirror image of analysis soundness

Refinement is easiest to hold next to the soundness condition of [[dataflow-foundations|a static analysis]], because the two point in opposite directions.

| | Static analysis | Transformation |
|---|---|---|
| Compared against the program's real behaviors | the analysis result | the target program |
| Correct when | the result **covers** every real behavior (over-approximation) | the target's behaviors are **covered by** the source's (under-approximation) |
| Always-correct trivial answer | "don't know" (⊤) | leave the program unchanged |
| The free direction | losing precision | losing nondeterminism: drop a flag, pick a value for `undef` |
| The bug | a missed behavior: the analysis is unsound | an added behavior: a miscompile |

The two meet whenever a pass rewrites code on the strength of an analysis fact. The fact must hold on **all** source behaviors (analysis soundness) so that the rewrite removes behaviors and adds none (refinement).

## 5. Limitations

- **Refinement is relative to a semantics.** The definition quantifies over "behaviors", so it is only as precise as the meaning given to the IR. The Alive2 authors report that their work *"led to eight patches to the LLVM Language Reference"*. See [[llvm-ir-formal-semantics]].
- **The definition above is per function.** Alive2 checks each function alone and assumes the same relation at call sites, which is sound for intraprocedural passes. Inlining or argument promotion changes the function boundary and needs a program-level statement.
- **Only the listed observables count.** The outcome is return value, memory and the UB flag. Running time is not in it, so a correct refinement may turn constant-time code into data-dependent code.
- **Memory and pointers need more than equality.** Stack addresses are private to each function, so two final memories cannot be compared address by address.

> [!danger] Unverified — the CompCert parallel
> From memory, paper not opened: CompCert states semantic preservation in the same direction (every behavior of the compiled program is a behavior of the source, for sources that do not go wrong) and proves it once for the compiler by simulation, where LLVM checks it per transformation. Leroy, *Formal verification of a realistic compiler*, CACM 2009.

> [!summary] Things to always remember
> 1. **Correct means $\mathrm{Beh}(tgt) \subseteq \mathrm{Beh}(src)$ for every input**, with UB counting as "every behavior".
> 2. **A pass may remove nondeterminism, never add it.** `poison` may become anything; `undef` may become a value; a value stays that value.
> 3. **Refinement composes and does not reverse.** That is why passes can be verified one at a time, and why a dropped flag is gone for good.
> 4. **Dropping a flag is safe; keeping one needs a proof.** InstCombine's `*V != V->getBitWidth() - 1` is such a proof obligation written as code.

> [!quote] Sources & confidence
> - **Definition:** Lopes, Lee, Hur, Liu, Regehr, *Alive2: Bounded Translation Validation for LLVM*, PLDI 2021, [PDF](https://web.ist.utl.pt/nuno.lopes/pubs/alive2-pldi21.pdf). Read 2026-12-24: the introduction and the section *Verifying Correctness of Optimizations* (value and final-state refinement, the per-function argument). The set-inclusion formula in §1 is my restatement of their quantified definition.
> - **Checked 2026-12-24 at the tag in [[llvm-version]]:** `InstCombineMulDivRem.cpp` (`visitMul`, quoted above); LangRef semantics of `mul` and `shl`; `llvm/docs/InstCombineContributorGuide.md`.
> - **Tool output:** `opt -passes=instcombine -S` from `opt` 22.1.0 on Compiler Explorer (same release series as the tag, not the tag itself); `alive-tv` on [alive2.llvm.org/ce](https://alive2.llvm.org/ce/), which is built against LLVM `main`. The `i8` table was also checked by brute force over all 256 inputs.
> - Status stays `unverified`: the note was written and checked in one pass, and the CompCert callout is open.
> - Link tracks `main` for navigation: [`InstCombineMulDivRem.cpp`](https://github.com/llvm/llvm-project/blob/main/llvm/lib/Transforms/InstCombine/InstCombineMulDivRem.cpp)
