---
title: Transformation Correctness
type: concept-moc
concepts: [transformation-correctness]
tags: [moc, kind/moc, status/draft]
status: draft
---

# Transformation Correctness

> 🧭 **Concept MOC** · Chapter of [[Home]] · ecosystem view: [[LLVM.MOC]]
> **Prerequisites:** [[llvm-basics]], [[ssa-form]] · **Related chapters:** [[LLVM-IR.MOC|LLVM IR]] · [[Dataflow-Analysis.MOC|Dataflow Analysis]]

> [!abstract] What this chapter delivers
> The rest of the book says *how* passes rewrite IR. This chapter says *when a rewrite is allowed*. The arc: *what an IR program means in its corner cases → the condition a rewrite must meet → how that condition is checked by machine → what the meaning is defined against*.

## 1. The vocabulary — UB, `undef`, `poison`
LLVM IR has three strengths of "undefined": immediate UB, `poison`, and `undef`, plus `freeze` to stop the last two. Which one a corner case produces decides what the optimizer may do with it → **[[undefined-behavior-undef-poison|Undefined Behavior, `undef`, and `poison`]]** *(concept · ir)*.

## 2. The condition — refinement
A transformation is correct iff, on every input, the target shows only behaviors the source already allowed. Fewer is fine; more is a miscompile. Worked on InstCombine's `mul` → `shl` fold, where one comparison in the C++ is the proof obligation → **[[transformation-refinement|Refinement]]** *(theory · optimization)*.

## 3. The checker — translation validation and Alive2
Checking refinement for one source/target pair with an SMT solver: what Alive2 asks the solver, how to read a counterexample, and what "seems to be correct" does not cover → **[[translation-validation|Translation Validation and Alive2]]** *(concept · optimization)*.

## 4. The ground — formal semantics of LLVM IR
Refinement compares behaviors, so something has to define them. The LangRef does it in prose; Vellvm, Alive2's encoding and UB-aware interpreters each pin part of it down, and they do not always agree → **[[llvm-ir-formal-semantics|Formal Semantics of LLVM IR]]** *(theory · ir)*.

## 5. Where it connects
- **The main client is [[instruction-combining|InstCombine]]**: every fold there is a refinement claim, and the contributor guide asks for an Alive2 proof with each one.
- **`freeze` in a pass**: [[loop-unswitching]] freezes the hoisted condition so that it does not branch on `poison`.
- **The mirror image**: an analysis must over-approximate behaviors ([[dataflow-foundations]]); a transformation must under-approximate them.
- **The representation itself**: [[LLVM-IR.MOC]] for the object model these notes assume.

## 6. Limitations & future
Alive2 is bounded and intraprocedural, so loops beyond the unroll factor and passes such as inlining are outside what it can check. The specification is prose, and the formalizations knowingly differ from it in places. `undef` is deprecated but still in the IR, which keeps every correctness argument one case longer than it needs to be.

```dataview
TABLE facet, stage, status, src WHERE contains(concepts, "transformation-correctness") SORT facet ASC
```
