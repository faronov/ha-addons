# Changelog

## 0.5.0

- First version: zigbee-rs-hub for Linux 0.5.0 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.5.0` of the hub release `hub-v0.5.0`).
  USB and network radios (EmberZNet, zigbee-rs NCP), the web UI through
  ingress, discovery for the integration. A USB radio unplugged is opened
  again; lost for `exit_on_radio_loss` seconds (60) the add-on stops with
  an error for the Watchdog to start it again.
