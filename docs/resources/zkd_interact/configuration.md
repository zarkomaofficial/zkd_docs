---
hidden: true
noIndex: true
---

# Configuration

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

General settings are in `config/config.lua`, with a comment beside each one.

| Section | What it covers |
|---|---|
| `Config.Menu` | Look, position, and what players can change |
| `Config.Access` | Permission names |
| `Config.Search`, `Config.IdCard`, `Config.BreathTest` | Searching, ID and alcohol |
| `Config.Custody` | Jail and hospital places, and longest sentences |
| `Config.Alerts` | Panic and backup |
| `Config.Stations` | Map blips and teleporting |
| `Config.Props`, `Config.Spikes`, `Config.SpeedZones`, `Config.Shield` | Scene tools |
| `Config.Vehicles`, `Config.Uniforms`, `Config.Loadouts`, `Config.Rack` | Equipment |
| `Config.VehicleTools` | Who can repair, clean and delete vehicles |

## Jail and hospital

Time only counts while the player is online, and it survives restarts. The hospital places are outside the buildings, because the default map has no hospital interiors. If you have some, change `inside` to a ward.

## Searching

The menu opens `ox_inventory` or `qb-inventory`. Without an inventory, the officer sees the weapons the player carries and whatever they wrote under **My belongings**.

## Files you can edit

- `config/` for settings, departments and emotes
- `locales/` for text
- `client/editable.lua` for notifications, vehicle keys and street names
- `server/bridge.lua` for framework support
