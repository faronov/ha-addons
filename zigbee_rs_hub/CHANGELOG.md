# Changelog

## 0.7.11 (2026-12-30)

- zigbee-rs-hub for Linux 0.7.11 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.11` of the hub release `hub-v0.7.11`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.11)).
- The SONOFF SNZB-01M gives an action for each kind of press of its four buttons,
  once the hub has the button's new definition. It fetches that by itself.
- The new catalog also renames the actions of some other buttons, for example of
  the SONOFF SNZB-01 and SNZB-01P. Automations on the old names no longer run: see
  *Before you update* in the release notes.
- "configure partial" goes away on devices that ignore a reporting setting.
- With a zigbee-rs radio: update the radio to NCP 0.1.17 after this add-on.

## 0.7.10 (2026-12-29)

- zigbee-rs-hub for Linux 0.7.10 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.10` of the hub release `hub-v0.7.10`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.10)).
- A Toggle is sent once. When its answer was lost, the hub sent it again and the
  light went back. Now the command ends with an error: look at the light and
  press again. Automations that toggle can see that error; On and Off are
  repeated as before.
- After a move to another network, the devices of the former one stay in the hub
  with their names, but it sends them nothing until it hears from them.
- With a zigbee-rs radio: update this add-on before the radio's coming version
  0.1.17.

## 0.7.9 (2026-12-28)

- zigbee-rs-hub for Linux 0.7.9 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.9` of the hub release `hub-v0.7.9`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.9)).
- With a zigbee-rs radio, update the radio to NCP 0.1.16, too: after an update,
  ESP32-H2 radios could hardly hear weak devices.
- Moving a network from an EmberZNet to a Z-Stack radio: the hub asks first,
  because devices can lose their link keys. The other way round, from a zigbee-rs
  to an EmberZNet radio, there is no wrong warning any more.
- A Zigbee2MQTT file of an EmberZNet radio is refused with the reason. Before,
  the hub would have started a network that the devices do not know.
- A request that is too long for the radio is refused at once and says why.

## 0.7.8 (2026-12-27)

- zigbee-rs-hub for Linux 0.7.8 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.8` of the hub release `hub-v0.7.8`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.8)).
- With a zigbee-rs radio, update the radio to NCP 0.1.15, too: it fixes a
  security fault.
- Restore, import and a change of the radio say beforehand when devices would
  lose their link keys, and go on only when you accept it. Make a new backup
  after the update.
- "Last seen" is right after a restart. A battery device that had been silent
  for more than a day can therefore become unavailable about a minute after the
  start; its next frame brings it back.

## 0.7.7 (2026-12-25)

- zigbee-rs-hub for Linux 0.7.7 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.7` of the hub release `hub-v0.7.7`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.7)).
- Green Power switches and sensors also work with EmberZNet and Z-Stack radios.
  With Z-Stack, a router with a Green Power proxy has to be near them.
- IKEA STYRBAR: holding an arrow no longer fires `on`. This needs the device
  catalog 2026.12.25 or newer; use `arrow_left_hold` and `arrow_right_hold` in
  automations instead of `recall_scene`.

## 0.7.6 (2026-12-25)

- zigbee-rs-hub for Linux 0.7.6 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.6` of the hub release `hub-v0.7.6`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.6)).
- The hub saves its data at every stop, also on a slow SD card: it may take up
  to 60 s, so the Supervisor now waits 75 s (`timeout`) instead of 10 s before
  it kills the add-on.
- Green Power switches bound to lights no longer stop working after about 25
  days.

## 0.7.5 (2026-12-24)

- zigbee-rs-hub for Linux 0.7.5 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.5` of the hub release `hub-v0.7.5`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.5)).
  A device that leaves the network is removed; network reset and restore are
  safer. Green Power bindings made with 0.7.4 or older have to be created
  again.

## 0.7.4 (2026-12-23)

- zigbee-rs-hub for Linux 0.7.4 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.4` of the hub release `hub-v0.7.4`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.4)).
  The out-of-memory fix it leads with is about ESP32 hubs, not this add-on.

## 0.7.3 (2026-12-22)

- zigbee-rs-hub for Linux 0.7.3 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.3` of the hub release `hub-v0.7.3`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.3)).

## 0.7.2 (2026-12-19)

- zigbee-rs-hub for Linux 0.7.2 (the image
  `ghcr.io/faronov/zigbee-rs-hub:0.7.2` of the hub release `hub-v0.7.2`;
  [its release notes](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.2)).
- The add-on runs on the host's network (`host_network`) for the hub's
  Matter bridge (UDP 5540, mDNS): the web UI and the API are on the
  host's port 8080, option `port` (the port mapping and its Network
  setting are gone); ingress uses a port the Supervisor assigns
  (`ingress_port: 0`), which the hub listens on as well.
- Options `matter`, `matter_port`, `matter_interface` for the Matter
  bridge of the Linux hub (on by default; `matter: false` leaves it out).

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
