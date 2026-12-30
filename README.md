# zigbee-rs Home Assistant add-ons

[![Open your Home Assistant instance and show the add add-on repository dialog with this repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Ffaronov%2Fha-addons)

Settings › Add-ons › Add-on store › ⋮ › Repositories, then add
`https://github.com/faronov/ha-addons`.

| Add-on | |
|---|---|
| [zigbee-rs hub](zigbee_rs_hub/DOCS.md) | A Zigbee hub with its own page in the sidebar, for a USB or a network adapter |

It needs a 64-bit Home Assistant (`amd64`, `aarch64`).

[What's new](zigbee_rs_hub/CHANGELOG.md) ·
[All details](docs/zigbee_rs_hub.md) ·
[Report a problem](https://github.com/faronov/zigbee-rs-hub/issues)

**For a new hub release:** raise `version` in `zigbee_rs_hub/config.yaml` (it is
the hub's version) and add two or three lines to `CHANGELOG.md`: only what a user
of the add-on notices, then the link to the release.

License: MIT or Apache 2.0.
