# The Producers' Covenant

*Part III of the Glass series.*

---

Two parts ago, we taught a system to say "I don't know" — as an invariant,
not a disclaimer. One part ago, we gave that silence a ledger with a single
law: cited or demoted. Tonight we audited the honesty stack we had just
built, using a sweep that pairs every accepted selector with its producers.

The audit found four unchosen features inside the honesty system itself.
Including this one: our CLI advertised `check_type="artifact_exists"` —
and no such branch existed in the tool. Every call fell through to claim
extraction over a Python file, matched zero claim lines, and returned four
honest-looking degraded receipts across two days. CI was green the whole
time. The test played both producer and consumer in one closed room.

We fixed it in an hour. Then we wrote down why it happened at all.

## One disease, many uniforms

Look at these five incidents side by side:

- a model calling a tool that does not exist;
- an MCP tool present in the descriptor dump but absent from the live allowlist;
- a CLI check type advertised but never implemented;
- a config flag documented with no rollout owner;
- a branch name implying work that no commit contains.

Different layers, identical shape: **a selector consumed by expectation,
produced by nobody.** We had been treating each as its own bug class —
hallucination here, dead code there, docs drift over there. They are one
disease. And once you see the shape, you find it in every serious system
within an hour of looking, including the honest ones. *Especially* the
honest ones — honesty without production is just better-formatted fiction.

## The covenant

One invariant, enforced continuously:

> Whatever cannot be selected does not exist. Wire a producer or delete the
> branch — decided in the same change that discovers the gap, never "for later."

"For later" is how a standing lie is born: a branch kept without a producer
is a capability the next reader will reasonably assume exists, three files
away from the code that would have delivered it.

Inside Colony, the covenant has teeth in two directions.

**Forward:** the unchosen sweep becomes a phase of the promote cycle. A merge
that lands an advertised selector without an executed runtime trace blocks,
the same way a merge lands an unverified claim today. Our first precedent is
already filed: the artifact_exists case, receipt and all.

**Backward:** refusals must produce. This is the part that surprised us.

## Refusals become ore

The society refuses things constantly: abstentions with reasons, blocked
runs, inconclusive verdicts. Part II built a ledger for what the system knows
it doesn't know — but we fed that ledger by hand. Seven questions, written
down like a founding document.

Tonight's organ closes that gap: a refusal stream that converts every typed
refusal into an Unknown — evidence-hashed, deduplicated by canonical subject,
rate-limited against failure storms, and fail-closed on padding. A refusal
without a cause mints nothing; a metric that decorative unknowns can satisfy
is not measuring ignorance.

The ledger stops being a founding document and becomes a farm. The society's
failures grow its curiosity.

## The dividend, restated

Part II introduced the honesty dividend: a system whose "I don't know" is
reliable gains coordinates for its own gaps, and those coordinates are the
best curriculum available for spending compute.

Part III adds the enforcement asymmetry: **a dishonest system cannot even
begin.** Its refusals are unreliable, so its unknown-map is a lie, so any
curiosity built on top explores fiction. You cannot retrofit the fuel. The
covenant doesn't guard the dividend — it explains why the dividend is only
payable to systems that already kept Part I's law.

## Collisions are information

One more thing fell out of the same night. Two automation identities rewrote
the same branch while we worked — resets landed mid-flight, commits vanished
from a shared line, an ownership hook halted a promotion with a
"foreign authors detected" verdict. The protocol worked: nothing was lost,
everything was named.

But the interesting part is what the collision *was*: two agents holding
divergent beliefs about the same subject. In a knowledge society, that is
not an incident. That is evidence. Epistemic collision packets — divergent
unknowns about one subject, surfaced to the arbiter instead of silently
resolved by whoever pushes last — are the natural generalization, and they
are on the design board for Part IV.

## What we refuse to claim

No accuracy claims — arms A/B/C remain preregistered, not run. No
consciousness claims — a producers' ledger is bookkeeping about promises.
No universal-coverage claim for the sweep — per-layer wiring is real work,
and pretending otherwise would violate the covenant in its own white paper.

## The doctrine

Three parts, three laws, one stack:

> Say "I don't know" in typed form. Remember it with hashes and decay.
> And never imply a capability that no living producer can execute.

Systems that keep all three don't just avoid lying. They gain something a
confident system cannot have: a map of exactly where to spend the next unit
of compute, written by the system's own honest refusals, refreshed every
dawn, expired when the questions stop earning their keep.

Part IV is already queued: the first experiment chosen by the ledger. The
seven questions haven't aged a day.

---

*Receipts live in `evidence/` and in the Colony repository. Where a claim
could not be verified, it says so — including the part where our own honesty
stack needed this covenant most.*
