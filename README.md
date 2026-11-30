# zigbee-rs Home Assistant add-ons

[![Open your Home Assistant instance and show the add add-on repository dialog with this repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffaronov%2Fha-addons)

Settings › Add-ons › Add-on store › ⋮ › Repositories, then add
`https://github.com/faronov/ha-addons`.

| Add-on | |
|---|---|
| [zigbee-rs hub](zigbee_rs_hub) | The [zigbee-rs hub](https://github.com/faronov/zigbee-rs-hub) for Linux: a Zigbee coordinator with its web UI, the API of the [zigbee-rs hub integration](https://github.com/faronov/ha-zigbee-rs-hub) and an MQTT bridge, on a USB or a network radio |

## Versions

An add-on's version is the version of the hub release whose container
image it runs (`ghcr.io/faronov/zigbee-rs-hub:<version>`, built by the
hub's release workflow from the tag `hub-v<version>`). **0.5.0 needs the
hub release 0.5.0**: until that tag is published the image does not exist
and the add-on cannot be installed. A new hub release: raise `version` in
`zigbee_rs_hub/config.yaml` and add its `CHANGELOG.md` entry.

## Architectures

`amd64` and `aarch64` (Home Assistant dropped 32-bit ARM in 2025.12). The
image also has `linux/arm/v7` for plain Docker on 32-bit Raspberry Pi OS.

## License

MIT or Apache-2.0, as the hub.
