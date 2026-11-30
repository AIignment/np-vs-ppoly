---
id: "prog:np-vs-ppoly"
type: program
slug: "np-vs-ppoly"
title: "NP versus P/poly"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/np-vs-ppoly/"
repo: "https://github.com/AIignment/agiathome"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:ded17df0f7e16dc1e55a493ea1d18bcf78e8093fc1fdc76dcec56d005ecde480"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# NP versus P/poly

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/np-vs-ppoly/)

Determine the truth of NP subseteq P/poly. Here NP consists of languages over finite binary strings accepted by nondeterministic Turing machines in polynomial time. P/poly consists of languages L for which there exist constants C>=1 and integer k>=1 and Boolean circuits C_n for all n>=0, of size at most C(n+1)^k, deciding membership in L on every length-n input. Circuits are finite acyclic single-output circuits with fan-in-two AND/OR, fan-in-one NOT, input bits and hardwired constants0/1; count all nodes. Each language has its own bound and circuit family, with no uniform generation requirement.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/np-vs-ppoly/pm-013-formalize|Formalize NP versus P/poly in Lean 4]] `verified` · w20
- [[programs/np-vs-ppoly/pm-013-frontier|Map barriers, subcases & attack frontier for NP versus P/poly]] `verified` · w30

<!-- agihome:end -->

## Notes
