# Compatibility

All of these are detected automatically.

| Type | Works with |
|---|---|
| Voice | `pma-voice` |
| Fuel | `ox_fuel`, `LegacyFuel`, `cdn-fuel`, `ps-fuel`, `lj-fuel`, or GTA's own fuel level |
| Seatbelt | `qbx_seatbelt`, `qb-smallresources`, or built in |
| Cruise control | `qb-smallresources`, or built in |
| Postals | `nearest-postal`, or your own list |
| Hunger and thirst | QB-Core, Qbox, and `esx_status` on ESX |
| Stress | Scripts that use the `qb-hud` stress events, and `esx_status` |

`zkd_radio` runs on `pma-voice`, so the HUD shows when you're talking on it.

## Adding another fuel script

{% code title="client/editable.lua" %}
```lua
FuelScripts = {
    ['my-fuel'] = function(vehicle) return exports['my-fuel']:GetFuel(vehicle) end,
}
```
{% endcode %}

Add your line to the list that's already there, then set `Config.Fuel = 'my-fuel'`. It must return a number from 0 to 100.

## Changing the notifications

The HUD uses GTA's own notifications by default. To use `zkd_notify`, replace the `Notify` function:

{% code title="client/editable.lua" %}
```lua
function Notify(message, kind)
    exports.zkd_notify:Notification({ text = message, tone = kind })
end
```
{% endcode %}

The same function works in `zkd_gsr`.

## Don't use it with

Any other HUD, such as `qb-hud`, `qbx_hud`, `esx_hud`, `ps-hud` or `jg-hud`. The server console warns you if one of these is running.
