---
id: "pm-013-formalize"
type: step
program: "np-vs-ppoly"
title: "Formalize NP versus P/poly in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 6
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/np-vs-ppoly/#step-pm-013-formalize"
tags:
  - agihome/step
  - agihome/program/np-vs-ppoly
  - agihome/status/verified
---

# Formalize NP versus P/poly in Lean 4

Program: [[programs/np-vs-ppoly/index|NP versus P/poly]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of NP versus P/poly: Determine the truth of NP subseteq P/poly. Here NP consists of languages over finite binary strings accepted by nondeterministic Turing machines in polynomial time. P/poly consists of languages L for which there exist constants C>=1 and integer k>=1 and Boolean circuits C_n for all n>=0, of size at most C(n+1)^k, deciding membership in L on every length-n input. Circuits are finite acyclic single-output circuits with fan-in-two AND/OR, fan-in-one NOT, input bits and hardwired constants0/1; count all nodes. Each language has its own bound and circuit family, with no uniform generation requirement.

## Dependencies

### Unlocks

- [[programs/np-vs-ppoly/pm-013-frontier|Map barriers, subcases & attack frontier for NP versus P/poly]]
- [[programs/np-vs-ppoly/frt_17e63d413768|Push the frontier: NP versus P/poly]]
- [[programs/np-vs-ppoly/frt_8da8aa5ee5e2|Push the frontier: NP versus P/poly]]

<!-- agihome:end -->

## Notes
