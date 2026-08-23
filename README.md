# The Producers' Covenant

**Part III of the Glass series — the law that closes the loop:
a selector without a living producer does not exist.**

Part I taught a system to say "I don't know" as an architectural invariant.
Part II gave that silence a durable, citable ledger. Part III is what happened
when we audited Part II with our own sweep and found four unchosen features
born inside the honesty stack itself — then wrote the covenant that makes
such gaps impossible to keep, plus the organ that feeds the ledger from the
society's own failure streams.

```
The implied-not-promised invariant (fail-closed):
  selector advertised (enum member / tool / flag / check_type)
  AND zero executed runtime traces
  → delete it, or wire a producer. Same change. Never "for later".
```

## What is in this repo

| Path | Contents |
|---|---|
| `article/` | `article_en.md` (publish version) and `article_ru.md` |
| `protocol/` | Producers' Covenant spec v0.1 — RefusalStream ontology, invariants, falsifiers, collision packets |
| `evidence/session_receipts_20260823.md` | The live night: green verified RC on v19.0.5 (`verified 1/1`), durable chain at sequence 65+, quarantine trio 3/3 completed, Precedent Case #1 |
| `docs/CLAIM_CEILING.md` | Claims and refusals |

## The three claims (and their ceilings)

| # | Claim | Status | Ceiling |
|---|---|---|---|
| 1 | Refusals become typed Unknowns automatically, with anti-padding enforcement (a refusal without a cause mints nothing) | Built: `RefusalStream` organ v0 + tests, rate-limited storm guard | Architecture proof; production wiring behind flags pending |
| 2 | The unchosen sweep is executable as a promote-cycle phase (Precedent Case #1 repaired with receipts) | Case landed; sweep generalization per layer = ongoing work | Method + one precedent ≠ universal coverage |
| 3 | Epistemic Collision Packets: two agents' divergent unknowns about the same subject are information, not conflict | Designed; packet schema drafted | Design, not runtime |

## What we do NOT claim

- No consciousness claims. A producers' ledger is bookkeeping about promises,
  not about intentions.
- No claim that ignorance-driven curriculum improves task accuracy — the
  three-arm experiment from Part I remains preregistered, not run.
- No leaderboard or ARC solve claims.
- Runtime receipts come from a private system; extracts are provided for audit.

## The core idea in 60 seconds

Hallucination has a precise shape: **a selector consumed by expectation,
produced by nobody.** A model calling a non-existent tool. A CLI advertising
`artifact_exists` while implementing no such branch (our Precedent #1 — four
degraded receipts across two days before we saw it). A flag documented but
owned by no rollout. CI stays green because the test plays both producer and
consumer in one closed room.

The Covenant is one invariant across every layer of the stack:

> whatever cannot be selected does not exist;
> whatever is refused must be remembered.

Forward direction: the unchosen sweep deletes or wires advertised-but-missing
selectors as a promote-cycle phase. Backward direction: RefusalStream converts
every structured refusal into a typed Unknown — evidence-hashed, decayed,
cited-or-demoted — so the society's failures farm its curiosity instead of
vanishing into log lines.

Dishonest systems cannot copy this dividend: their map of "I don't know" is
a lie, so their curiosity is blind.

## Series

1. [The Glass That Can Say "I Don't Know"](https://github.com/tdesc/glass-that-can-say-idk)
2. [The Colony That Remembers Its Ignorance](https://github.com/tdesc/the-colony-that-remembers-its-ignorance)
3. **The Producers' Covenant** — this repository
