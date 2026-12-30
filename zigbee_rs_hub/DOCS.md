# zigbee-rs hub

The [zigbee-rs hub](https://github.com/faronov/zigbee-rs-hub) as a Home
Assistant add-on: a Zigbee coordinator with its own web UI (in the
sidebar), the API of the
[zigbee-rs hub integration](https://github.com/faronov/ha-zigbee-rs-hub),
a Zigbee2MQTT-compatible MQTT bridge, automations that run on the hub,
the device catalog, network backups and Zigbee device firmware updates.
It is the same hub as on the ESP32 boards, running in this add-on with a
USB radio or a radio on the network.

This add-on is **experimental**. Use a spare radio or back up your network
first; do not point it at a radio another Zigbee system (ZHA,
Zigbee2MQTT) is using.

It runs the image of the hub release with its version
(`ghcr.io/faronov/zigbee-rs-hub:0.7.11` for the add-on 0.7.11; hub 0.5.0 is
the first release with the Linux hub, 0.7.2 the first with its Matter
bridge).

## Pick the radio

| Radio | Serial port / Network radio | Radio firmware | Flow control |
|---|---|---|---|
| SONOFF ZBDongle-E (EFR32MG21) | its `/dev/serial/by-id/usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_V2_…` | `ezsp` (or `auto`) | `xonxoff` |
| SMLIGHT SLZB-06M, SLZB-06MG24 (EFR32, Ethernet) | Network radio `tcp://192.168.1.30:6638` (the bridge's IP address) | `ezsp` (or `auto`) | — |
| Other EmberZNet bridges (XZG/ZigStar, ESPHome `stream_server`) | Network radio `tcp://HOST:6638` | `ezsp` | — |
| A board with the zigbee-rs NCP (EFR32MG24) | its serial port | `zrhp` (or `auto`) | `none` |
| SONOFF ZBDongle-P (CC2652P, Z-Stack 3.x.0 coordinator) | its `/dev/serial/by-id/usb-ITead_Sonoff_Zigbee_3.0_USB_Dongle_Plus_…` | `znp` (or `auto`; **experimental**), Reset line `dtr-rts` | `none` |
| SMLIGHT SLZB-06, -06P7, UZG-01, HamGeek HMG-01 Plus (CC2652P/P7 with Z-Stack firmware) | Network radio `tcp://HOST:6638` | `znp` (or `auto`; **experimental**) | — |

- **Serial port**: pick the adapter in the list (prefer the
  `/dev/serial/by-id/…` entry: it does not change when adapters are
  plugged in another order). The rate is 115200 for the adapters above.
- **Network radio**: `tcp://HOST:PORT`, best with the bridge's IP address
  (a DHCP reservation in your router keeps it). A `.local` name
  (`tcp://slzb-06m.local:6638`) works only when Home Assistant's DNS
  resolves it (Home Assistant OS asks the host's multicast DNS); the
  add-on's own multicast query does not reach your network. The bridge
  serves one client: stop Zigbee2MQTT, ZHA or anything else that uses it.
  Prefer an Ethernet bridge to a Wi-Fi one. There is no hardware reset
  over the network.
- **Radio firmware** `auto` asks the radio which protocol it speaks
  (nothing is written to it) and remembers the answer. EmberZNet must be
  7.4 or newer (EZSP 13+): update older firmware with the vendor's flasher
  (for the ZBDongle-E: the SONOFF Dongle Flasher or the Silicon Labs
  firmware from the Home Assistant ZHA documentation). `auto` asks for
  EmberZNet, the zigbee-rs NCP, then TI Z-Stack, and the log names what
  answered (for Z-Stack its version, e.g. `Z-Stack 3.x.0 20250321`). A TI
  stick on USB wants Reset line `dtr-rts` (it resets the stick into its
  application). The ZNP backend is experimental: it has run on one
  ZBDongle-P, on USB and behind a TCP bridge; Z-Stack 3.x.0 coordinator
  firmware only.
- **A network radio** runs as on the zigbee-rs hub boards: it reconnects
  by itself, and the hub warns (the web UI's Settings › Diagnostics) when
  the bridge ends every connection at once: another client (Zigbee2MQTT,
  ZHA, a second hub) holds its only slot.
- **A radio with another network** (one Zigbee2MQTT or ZHA formed) does
  not get the hub's records: devices, automations and settings stay as
  they are, read-only, until you restore the hub's network onto it or
  take its network over (Settings › Migrate in the web UI).

## First start

1. Fill in the radio and start the add-on. Its log shows the radio it
   found and, at the very first start, the hub's API token.
2. **Open Web UI** (or the sidebar's *Zigbee*): the hub's own page, without
   a token (Home Assistant signed you in). Form a network there, or
   restore a backup (Settings), or import a Zigbee2MQTT/ZHA network.
3. **The integration**: install
   [zigbee-rs hub](https://github.com/faronov/ha-zigbee-rs-hub) through
   HACS. The add-on announces the hub to Home Assistant (discovery):
   Settings › Devices & services lists it under Discovered, and adding it
   takes a confirmation only (integration 0.10.0 or newer). With an older
   integration, add it by hand:
   the host the add-on's log names (`hub announced as <host>:8080`, e.g.
   `a0d7b954-zigbee-rs-hub`), port `8080` and the token from the log (or
   the one you set in the configuration).

## A radio unplugged

The hub opens a USB radio again when it is plugged back in, and goes on.
If it stays away for 60 seconds (option `exit_on_radio_loss`; 0: never),
the add-on stops with an error: turn on the add-on's **Watchdog** to have
Home Assistant start it again, which also picks up a radio that came back
as another device. A network radio is reconnected for as long as it
takes.

## Network access

The add-on runs on the host's network (for the Matter bridge). The host's
port 8080 (option `port`) serves the web UI and the API to other clients
on your network (the MQTT bridge, `hubctl`, a browser, the integration);
they need the token. If another program on the host uses 8080, set
`port` to a free one (and use it when adding the integration by hand).
The sidebar (ingress) works on any `port`: the Supervisor gives it a
port of its own, on which the hub listens too.

## Matter

The hub's Matter bridge puts its Zigbee devices into Matter controllers
(Home Assistant's Matter integration, Apple Home, Google Home) as
bridged devices; it is on by default (option `matter`; needs a hub
release with the bridge, after 0.7.1). It is **experimental** and uses
test certificates:

1. Home Assistant: Settings › Apps › Matter Server › Configuration, turn
   on `enable_test_net_dcl`, save and restart the Matter Server.
2. The hub's web UI: Settings › Matter shows the pairing code and the QR
   code ("Open pairing" opens it again for 15 minutes).
3. Settings › Devices & services › Add integration › Matter › "No, it's
   new", and the code.

It uses UDP 5540 (option `matter_port`) and mDNS on 5353 next to the
host's own; the host needs IPv6 on the LAN (link-local is enough).
"Reset Matter…" in the web UI removes every controller; Zigbee stays.
[More](https://github.com/faronov/zigbee-rs-hub/blob/main/docs/matter-bridge.md).

## Data and backups

The hub keeps its network (with its keys), devices and settings in the
add-on's `/data`, which Home Assistant's backups include. The hub's own
network backup (web UI: Settings › Backup, or the integration's
`zigbee_rs_hub.backup`) is the one to restore on another hub or radio.

## Updates

The add-on's version is the hub's version: Home Assistant offers the
update when a new hub release is out. The radio's firmware is not updated
by the add-on.

## Support

[Issues](https://github.com/faronov/zigbee-rs-hub/issues) ·
[the Linux hub's documentation](https://github.com/faronov/zigbee-rs-hub/blob/main/docs/linux.md)
