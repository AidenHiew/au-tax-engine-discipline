---
name: au-tax-engine-discipline
description: Use when building or reviewing a deterministic tax or finance calculation engine for a regulated Australian context (Division 296, super, CGT, trust distributions, entity-comparison), or when a tool's output could feed a lodgement, working paper, or advice.
---

# AU Tax Engine Discipline

## Overview

A regulated-domain calculation engine is not a script. Its outputs may be reviewed by a regulator, an auditor, or a court. Build it so every number is reproducible, traceable to law, and defensible years later. **Determinism and citation are not features — they are the product.**

This is a flexible pattern skill: apply the principles, don't follow them ritually for a throwaway estimate.

## When to use

- Building a calc engine for a regulated AU tax/super concept (Div 296, CGT, FBT, trust distributions, related-party loan mechanics).
- The output could inform a lodgement, working paper, SoA, or client decision.
- You catch yourself hardcoding a rate or threshold inline.

**When NOT to use:** back-of-envelope personal estimates, non-regulated dashboards with no advice surface.

## The five disciplines

1. **Assumption register.** Every input the engine does not derive — rates, thresholds, indexation steps, commencement dates, interpretive choices — lives in one named, versioned register, never inline in logic. Each entry: value, source citation, effective date, "verified" vs "draft" status.

2. **Section-level citation.** Every rate/threshold carries the primary-law reference next to it (e.g. `LSBT 3,000,000 — ITAA 1997 s.296-30`). No citation → not eligible to be locked. **REQUIRED SUB-SKILL:** use `verify-au-tax-law` before locking any parameter.

3. **Determinism + golden vectors.** Same inputs → same outputs, always. Hand-calculate worked examples from the legislation/EM, encode them as golden test vectors, and gate any change behind them. **REQUIRED BACKGROUND:** `test-driven-development`.

4. **Scope guard ("what this is NOT").** State explicitly what the tool does *not* do — not advice, not client-facing, not an SoA generator, not a structure recommender. The guard belongs in the code/README and the output footer, not just the plan.

5. **Audit trail.** Output records: engine version, parameter-register version, inputs, intermediate steps, and law version applied. A reviewer must be able to reconstruct the result without rerunning the tool.

## Quick reference

| Smell | Fix |
|-------|-----|
| Rate hardcoded in a formula | Move to assumption register with citation |
| Parameter "from memory" | Verify against primary source first (`verify-au-tax-law`) |
| Draft regulation treated as final | Flag `draft`; block release of dependent versions |
| Result not reproducible | Add version + input echo to output |
| "It's only internal" | Internal tools still get audited — same standard |

## Common mistakes

- **Stacking rates wrong.** Composite rates (e.g. an additional tier on top of a base) are not flat replacements — model the stack explicitly and test the boundary case.
- **Indexation assumed upward.** Some thresholds can stay flat in a flat/negative CPI year. Model "no change," not "always increases."
- **Locking parameters before regulations register.** If final regulations aren't on the Federal Register, the dependent version cannot ship — mark it blocked.
