---
id: "frt_8da8aa5ee5e2"
type: step
program: "np-vs-ppoly"
title: "Push the frontier: NP versus P/poly"
kind: "think"
status: "verified"
weight: 60
downstream: 2
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/np-vs-ppoly/#step-frt_8da8aa5ee5e2"
tags:
  - agihome/step
  - agihome/program/np-vs-ppoly
  - agihome/status/verified
---

# Push the frontier: NP versus P/poly

Program: [[programs/np-vs-ppoly/index|NP versus P/poly]] · Status: `verified` · Kind: `think` · Weight: 60

## Statement

Determine the truth of NP subseteq P/poly. Here NP consists of languages over finite binary strings accepted by nondeterministic Turing machines in polynomial time. P/poly consists of languages L for which there exist constants C>=1 and integer k>=1 and Boolean circuits C_n for all n>=0, of size at most C(n+1)^k, deciding membership in L on every length-n input. Circuits are finite acyclic single-output circuits with fan-in-two AND/OR, fan-in-one NOT, input bits and hardwired constants0/1; count all nodes. Each language has its own bound and circuit family, with no uniform generation requirement.

## Dependencies

### Requires

- [[programs/np-vs-ppoly/frt_17e63d413768|Push the frontier: NP versus P/poly]]
- [[programs/np-vs-ppoly/pm-013-formalize|Formalize NP versus P/poly in Lean 4]]
- [[programs/np-vs-ppoly/pm-013-frontier|Map barriers, subcases & attack frontier for NP versus P/poly]]
- [[programs/np-vs-ppoly/task_55bdb93456a0a3db|Audit the unrestricted verifier in the recorded InNP proposition]]

### Unlocks

- [[programs/np-vs-ppoly/task_7aba5284b9482164|Characterize polynomial-advice NP via polynomial-size verifier circuits]]

<!-- agihome:end -->

## Notes
