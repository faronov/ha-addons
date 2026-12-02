# Changelog

## 0.5.0 (2026-12-03)

- First version: zigbee-rs-hub for Linux 0.5.0 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.5.0` of the hub release `hub-v0.5.0`).
  USB and network radios (EmberZNet, zigbee-rs NCP), the web UI through
  ingress, discovery for the integration. A USB radio unplugged is opened
  again; lost for `exit_on_radio_loss` seconds (60) the add-on stops with
  an error for the Watchdog to start it again. A network radio runs as on
  the hub boards (reconnects, the busy-bridge warning). Radio firmware
  `znp`: TI Z-Stack 3.x.0 on a USB stick or a network radio (SLZB-06,
  UZG-01 with Z-Stack; experimental), also found by `auto`. Crash
  reports of the hub (a Rust panic) reach the integration's repair issues
  (integration 0.10.0, which also discovers the add-on). Install codes
  on EmberZNet and Z-Stack radios (the integration's `add_install_code`).
