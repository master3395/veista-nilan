# What this repository contains vs a live Home Assistant site

This repository is the **Nilan integration**, generic Nilan-only dashboards, optional CTS700 AI packages, Modbus YAML examples, and docs.

A live Home Assistant install often has extra operator records that are **not** shipped here:

| Live HA record | In this repo? |
|---|---|
| `custom_components/nilan` | Yes |
| Generic Lovelace under `dashboards/` | Yes (Nilan-only examples) |
| Optional AI packages under `docs/cts700-ai/` | Yes (generic entity ids) |
| House dashboards with cameras, energy, or street names | No |
| Site packages for logging, installer auth, self-test, or YAML write helpers | No |
| `secrets.yaml`, passwords, tokens | No |
| Live LAN addresses | No (docs use `192.168.1.50`) |

If YAML Modbus leftovers stay `unavailable` after the integration is enabled, remap cards to Nordic entities. Do not re-enable a second Modbus hub on the same Compact P.

Panel fallback: [ha-panel-coexistence.md](ha-panel-coexistence.md).
