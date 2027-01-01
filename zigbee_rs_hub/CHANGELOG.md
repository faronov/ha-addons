# Changelog

## 0.7.12 (2027-01-02)

- Devices that report very often, such as Tuya presence sensors, no longer fill
  the hub's memory
- EFEKTA Air Freshener: one *Spray* switch. In automations, use it instead of the
  button or the action.
- ZiGate: the hub finds its way back after a failed reconnect

[Details](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.12)

## 0.7.11 (2026-12-30)

- SONOFF SNZB-01M: all four buttons with single, double, triple and long press
- "configure partial" no longer stays for ever on some devices
- **Please check your automations:** some buttons get new action names, for
  example SONOFF SNZB-01 and SNZB-01P.
  [All changed buttons](https://github.com/faronov/zigbee-rs-definitions/releases/tag/catalog-2026.12.30)

[Details](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.11)

## 0.7.10 (2026-12-29)

- A toggle is sent only once, also when its answer was lost
- After a move to another network, the former devices keep their names

[Details](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.10)

## 0.7.9 (2026-12-28)

- The hub asks first when a move to another radio can cost devices their keys
- A Zigbee2MQTT backup that would not work is refused, with the reason

[Details](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.9)

## 0.7.8 (2026-12-27)

- Restore and import say beforehand when devices would lose their keys. Please
  make a new backup after the update.
- "Last seen" is right after a restart
- With zigbee-rs radio firmware: please update the radio, too (security)

[Details](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.8)

## 0.7.7 (2026-12-25)

- Green Power switches and sensors with EmberZNet and Z-Stack adapters
- IKEA STYRBAR: holding an arrow no longer sends `on`. In automations, use
  `arrow_left_hold` and `arrow_right_hold` instead of `recall_scene`.

[Details](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.7)

## 0.7.6 (2026-12-25)

- The hub saves its data at every stop, also on a slow SD card
- Green Power switches bound to lights no longer stop working after 25 days

[Details](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.6)

## 0.7.5 (2026-12-24)

- A device that leaves the network is removed
- Green Power bindings made with 0.7.4 or older have to be created again

[Details](https://github.com/faronov/zigbee-rs-hub/releases/tag/hub-v0.7.5)

## Older versions

[Releases of the hub](https://github.com/faronov/zigbee-rs-hub/releases)
