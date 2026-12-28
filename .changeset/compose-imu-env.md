---
"microservice-hm": patch
---

fix: docker-compose.yml reaches wt61-driver and takes the IMU settings

The compose file set neither the network nor any variable: a bridged container
cannot reach wt61-driver, which listens on the host's loopback, and
`HOUR_METER_IMU_SOURCE` from the shell or `.env` never got in. It now uses host
networking and passes `HOUR_METER_IMU_SOURCE`, `HOUR_METER_PORT` and `WT61_URL`,
with the service's own defaults.

Docs: updated README.md
