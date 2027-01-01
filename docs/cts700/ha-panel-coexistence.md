# Home Assistant, Modbus, and the CTS700 panel

Compact P CTS700 keeps its own controller and wall panel. Home Assistant is a **Modbus client** on the unit Ethernet port. It is not a replacement controller, and it does not take exclusive ownership of the Nilan.

Example host in this doc: `192.168.1.50` (port **502**, unit id **1**). Do not commit a live LAN address.

## What actually controls the unit

| Piece | Role |
|---|---|
| CTS700 controller + wall panel | Native control surface. User / Superuser / Installer menus stay on the panel. |
| CTS700 Ethernet (`:502`) | Modbus TCP for Home Assistant or another poller. |
| CTS700 HTTP (`:80`) | Small diagnostic pages (statistics / performance). Not a full control UI. |
| Optional RS485 bridge (USR-W630 and similar) | CTS602 / RTU path. Not required for native Ethernet CTS700. |
| Browser PC | Only opens Home Assistant. It does not poll Modbus by itself. |

The Home Assistant host is the Modbus master. Removing a laptop or phone that only views the dashboard does **not** stop Home Assistant, and it does not change panel behaviour.

## Can the panel and Home Assistant coexist?

**Yes, with limits.** The integration polls and can write allowlisted registers (room setpoint, fan step, DHW pause, anti-legionella, and similar). The panel remains the native HMI. Some jobs stay **panel-only** over Ethernet, for example installer auth (**7777**) and stuck DHW min/max (**2828** / **3935**). See [ethernet-limits.md](ethernet-limits.md).

This is **not** an exclusive "HA override" or "panel lock" mode. The Nordic map has no Home Assistant entity that locks the CTS700 user menu. CTS602 **User Menu Lock** is a different board path.

What can still make panel controls look unavailable:

1. **Last write wins.** A Home Assistant setpoint or fan write stays on the controller after the write. The panel can change it again unless a Home Assistant automation or AI autotune writes it back.
2. **Manual fan from Home Assistant.** Writing fan percent / step can take the fan out of automatic panel control (community reports: panel fan control crossed out). Restore automatic fan on the panel, or stop Home Assistant fan writes.
3. **Week programs.** Home Assistant writes can fight a week program that is still active on the controller.
4. **One Modbus client.** Compact P Ethernet often allows only one overlapping poller. YAML Modbus plus the Nilan integration on the same unit causes flicker and failed writes. Pause YAML while the integration is active.
5. **Disabled YAML entities.** After the YAML hub is paused, leftover YAML switches and sensors stay **unavailable** in Home Assistant. That is expected. Use Nordic integration entities instead.

## If Home Assistant or the Modbus link goes away

**Qualified yes:** the Nilan keeps running on the last setpoints and its own logic. Local CTS700 panel control does **not** need a factory reset, and there is no extra "return control to panel" register in this integration.

Do this if you need the panel as the only writer:

1. Stop Home Assistant writes to that unit: disable the Nilan integration, or power down / disconnect the Home Assistant host. Stopping a browser session is not enough.
2. Leave the CTS700 powered and on the LAN if you still want Modbus later. Unplugging only the Home Assistant poller is enough to stop new writes.
3. On the panel, confirm room setpoint, fan, DHW, and ventilation. If fan was forced from Home Assistant, set fan back to the automatic / user value you want.
4. Do **not** start a second YAML Modbus hub on the same unit while you still want the panel and later Home Assistant to share one client slot.

Taking away a PC that only opens Home Assistant does **not** restore anything, because Home Assistant keeps polling.

## Safety

- Do not factory-reset the unit to test fallback.
- Do not disable frost protection, pause ventilation, or cancel a running anti-legionella cycle just to see whether the panel works.
- Prefer a read-only check: panel shows live temperatures and mode while Home Assistant is polling.
