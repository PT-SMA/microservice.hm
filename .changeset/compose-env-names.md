---
"microservice-hm": patch
---

fix: docker-compose.yml works with podman-compose 1.3.0

podman-compose 1.3.0 passes an unset `X=${X:-default}` to the container as
literal text, so `HOUR_METER_PORT` was opened as a file of that name. The
compose file now reads `HM_IMU_SOURCE`, `HM_PORT` and `HM_WT61_URL`.

Docs: updated README.md
