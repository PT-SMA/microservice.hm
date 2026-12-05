---
"microservice-hm": patch
---

docs: mirror FLEET_CONTRACT.md 1.10.0 — a breakdown is a logout on the cab, and finishes only a complete cycle

- `docs/FLEET_CONTRACT.md` and its manifest move to 1.10.0, written by
  `yarn fleet-contract:sync` in FMS-Backend. §5: geofencer ends the session on
  a breakdown as on a logout code, records the logout's hour meter (typed, else
  this service's fresh `hour-meter:state` reading) on the event log and as the
  login's end hour meter, and finishes the open cycle on a breakdown only when
  it is complete. No code here changes: `hour-meter:state` is read as before.

Docs: updated docs/FLEET_CONTRACT.md (mirror, 1.10.0)
