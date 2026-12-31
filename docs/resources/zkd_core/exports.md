---
description: Use zkd_core from your own scripts.
---

# Exports

## Notify

Shows a message with whichever notification system the server uses. The type is `success`, `error` or `info`.

{% code title="client.lua" %}
```lua
exports.zkd_core:Notify('Vehicle saved', 'success')
```
{% endcode %}

{% code title="server.lua" %}
```lua
exports.zkd_core:Notify(source, 'Vehicle saved', 'success')
```
{% endcode %}

## Check a part

{% code title="client.lua or server.lua" %}
```lua
local on = exports.zkd_core:IsOn('vehicles')
```
{% endcode %}

{% code title="server.lua" %}
```lua
local settings = exports.zkd_core:GetSettings('vehicles')
```
{% endcode %}

| Name | Part | Name | Part |
|---|---|---|---|
| `notify` | Notifications | `vehicles` | Vehicle blacklist |
| `peds` | Ped blacklist | `weapons` | Weapon blacklist |
| `props` | Prop blacklist | `traffic` | Traffic and people |
| `police` | AI police | `pickups` | Free weapons |
| `weather` | Time and weather | `combat` | Combat |
| `movement` | Player basics | `driving` | Driving |
| `hud` | GTA HUD | `audio` | Sound |
| `presence` | Discord status | `cleanup` | Vehicle clean-up |
| `afk` | Away players | `protection` | Protection |
| `tools` | Staff commands | | |

## Keep a vehicle from being cleaned up

{% code title="client.lua or server.lua" %}
```lua
Entity(vehicle).state:set('zkdKeep', true, true)
```
{% endcode %}
