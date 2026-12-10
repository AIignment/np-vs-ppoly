---
id: "prog:np-vs-ppoly"
type: program
slug: "np-vs-ppoly"
title: "NP versus P/poly"
category: "Theoretical computer science"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/np-vs-ppoly/"
repo: "https://github.com/AIignment/np-vs-ppoly"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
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
- [[programs/np-vs-ppoly/frt_17e63d413768|Push the frontier: NP versus P/poly]] `verified` · w60
- [[programs/np-vs-ppoly/task_55bdb93456a0a3db|Audit the unrestricted verifier in the recorded InNP proposition]] `verified` · w10
- [[programs/np-vs-ppoly/frt_8da8aa5ee5e2|Push the frontier: NP versus P/poly]] `verified` · w60
- [[programs/np-vs-ppoly/task_7aba5284b9482164|Characterize polynomial-advice NP via polynomial-size verifier circuits]] `verified` · w10
- [[programs/np-vs-ppoly/task_2ac1dc7635a0bca5|Show how NP circuit containment extends to polynomial advice]] `verified` · w10

<!-- agihome:end -->

## Notes
