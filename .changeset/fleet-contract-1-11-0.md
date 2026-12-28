---
"microservice-hm": patch
---

docs: mirror FLEET_CONTRACT.md 1.11.0 — the tracker's un-synced pull leaves out the event logs the Platform's Consolidate from tracks writes, so history a dispatcher rebuilt stays off the cab

- `docs/FLEET_CONTRACT.md` and its manifest move to 1.11.0, written by
  `yarn fleet-contract:sync` in FMS-Backend. §5 "Un-synced event logs": rows
  whose `created_by` ends with `(from GPS track)` are no longer returned to
  the cab (a NULL `created_by` still is); kept, moved and retimed cab rows keep
  their `uuid`, so the reconcile digest is unchanged. §7 "Shared Postgres"
  names what Consolidate from tracks writes. No code here changes.

Docs: updated docs/FLEET_CONTRACT.md (mirror, 1.11.0)
