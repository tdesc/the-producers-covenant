# Producers' Covenant Spec v0.1

**Status:** organ v0 implemented (RefusalStream) · sweep method proven
(Precedent Case #1) · **Authority:** advisory only
**Claim ceilings:** `implied_not_promised` + `unknowns_not_incompetence`

## Direction 1 — forward (selectors need producers)

Unchosen sweep pairs every accepted selector value with its producers:

| Verdict | Meaning | Action |
|---|---|---|
| unreachable | accepted, never produced | wire one producer or delete, same change |
| test-only | produced solely by tests | decide which role survives |
| gated | flag off everywhere by decision | record the gate table |
| unrenderable | selectable but invisible on the surface | fix surface |
| undeclared | reachable but invisible to an accounting mechanism | declare it |

Promote-cycle phase: any `unreachable`/`test-only` verdict blocks merge until
wired or deleted.

## Direction 2 — backward (refusals need memory)

```python
RefusalStream(ledger, state_path).mint(
    kind="abstention" | "block" | "rc-inconclusive_verdict",
    subject_hint="…",            # required — padding otherwise rejected
    evidence_sha256s=["sha256:…"],  # ≥1 required — anti-padding
    source_ref="receipt that refused",
)
# → {status: minted | duplicate | rate_limited}
```

- dedup by canonical subject (`find_by_subject`)
- storm guard: window_max mints per window_seconds, disclosed as
  `rate_limited`, never silently dropped
- annotation-only downstream (resolve / expire_log), nothing deletes

## Epistemic Collision Packet (drafted)

Two open Unknowns, same normalized subject, divergent evidence sets →

```json
{
  "schema": "halo.neocortex.epistemic_collision.v1",
  "subject": "…",
  "sides": [{"agent_id":"…","unknown_id":"…","evidence_sha256s":[…]}],
  "arbitration": "steward"
}
```

Divergence is surfaced to Steward; last-writer-wins resolution is forbidden.
