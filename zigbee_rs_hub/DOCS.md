# zigbee-rs hub

A Zigbee hub with its own page in Home Assistant's sidebar. It needs a Zigbee
adapter on USB or on the network.

**Experimental.** Do not use an adapter that ZHA or Zigbee2MQTT is using.

## Set up

1. **Configuration:** choose your adapter (table below) and press **Save**.
2. **Start** the add-on and turn on **Watchdog**.
3. Open **Zigbee** in the sidebar. Press **Create network**, or bring yours
   without pairing again: *Settings › Migrate from Zigbee2MQTT or ZHA*.
4. For your devices in Home Assistant, install the
   [integration](https://github.com/faronov/ha-zigbee-rs-hub) with HACS. Then add
   the hub that *Settings › Devices & services* has found.

| Adapter | What to enter |
|---|---|
| SONOFF ZBDongle-E | **Serial port:** the adapter · **Flow control:** `xonxoff` |
| SONOFF ZBDongle-P | **Serial port:** the adapter · **Reset line:** `dtr-rts` |
| Adapter with zigbee-rs firmware | **Serial port:** the adapter |
| SMLIGHT SLZB-06, UZG-01 and other network adapters | **Network radio:** `tcp://192.168.1.30:6638`, with the adapter's address |

Leave **Radio firmware** on `auto`. Take the serial port that begins with
`/dev/serial/by-id/`: it stays the same when you plug in other adapters.

Silicon Labs adapters need EmberZNet 6.7 or newer, Texas Instruments adapters
Z-Stack 3.x.0 (experimental).

## If something does not work

- **No radio:** look at the add-on's **Log**. Only one program can use an
  adapter: stop ZHA or Zigbee2MQTT.
- **Port 8080 is taken:** choose another **Port** in the configuration.
- **The API token** is in the log of the first start. You need it only for other
  programs and browsers outside Home Assistant.

## Good to know

- Home Assistant's backups include the hub's network, devices and settings.
- [MQTT](https://github.com/faronov/zigbee-rs-hub/blob/main/docs/mqtt.md) in
  Zigbee2MQTT's format is in the hub's settings.
- Your devices in [Matter](https://github.com/faronov/zigbee-rs-hub/blob/main/docs/matter-bridge.md)
  (Apple Home, Google Home): experimental, option **Matter bridge**.

[All details](https://github.com/faronov/ha-addons/blob/main/docs/zigbee_rs_hub.md) ·
[Report a problem](https://github.com/faronov/zigbee-rs-hub/issues)
