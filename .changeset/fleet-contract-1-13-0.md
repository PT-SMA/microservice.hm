---
"microservice-hm": patch
---

docs: mirror FLEET_CONTRACT.md 1.13.0 — a dispatcher may cut a cab row around a missed lap or swap its event, on the Platform's row only, and the tracker's un-synced pull now leaves out rows rebuilt from GPS tracks

- `docs/FLEET_CONTRACT.md` and its manifest move to 1.13.0, written by
  `yarn fleet-contract:sync` in FMS-Backend. §6 "Un-synced event logs": the cab's
  own copy of a cut or swapped row is not touched, and a running row cut around a
  lap keeps its id, so the cab's `end_time` PATCH still lands on it. No code here
  changes.

Docs: updated docs/FLEET_CONTRACT.md (mirror, 1.13.0)
