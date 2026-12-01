---
id: "pm-177-formalize"
type: step
program: "uct-problem-for-nuclear-c-star-algebras"
title: "Formalize UCT Problem for Separable Nuclear Complex C*-Algebras in Lean 4"
kind: "think"
status: "open"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/uct-problem-for-nuclear-c-star-algebras/#step-pm-177-formalize"
tags:
  - agihome/step
  - agihome/program/uct-problem-for-nuclear-c-star-algebras
  - agihome/status/open
---

# Formalize UCT Problem for Separable Nuclear Complex C*-Algebras in Lean 4

Program: [[programs/uct-problem-for-nuclear-c-star-algebras/index|UCT Problem for Separable Nuclear Complex C*-Algebras]] · Status: `open` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of UCT Problem for Separable Nuclear Complex C*-Algebras: Decide whether EVERY separable nuclear complex C*-algebra A, unital or nonunital, satisfies the Rosenberg-Schochet UCT: for EVERY separable complex C*-algebra B, unital or nonunital, and each j in Z/2, the canonical UCT sequence 0 -> E_j(A,B) -> KK_j(A,B) -> H_j(A,B) -> 0 is exact. Here H_j(A,B)=direct_sum_(i=0,1) Hom_Z(K_i(A),K_(i+j)(B)) and E_j(A,B)=direct_sum_(i=0,1) Ext_Z^1(K_i(A),K_(i+j+1)(B)), with indices modulo2. The right map is the natural map on K-theory induced by KK classes; the left is the canonical inverse extension-class identification of the kernel, not an arbitrary chosen injection. No canonical or natural splitting is required. Equivalently, every such A belongs to the Rosenberg-Schochet bootstrap category of separable nuclear C*-algebras, or is KK-equivalent to a separable commutative complex C*-algebra.

## Dependencies

### Unlocks

- [[programs/uct-problem-for-nuclear-c-star-algebras/pm-177-frontier|Map barriers, subcases & attack frontier for UCT Problem for Separable Nuclear Complex C*-Algebras]]

<!-- agihome:end -->

## Notes
