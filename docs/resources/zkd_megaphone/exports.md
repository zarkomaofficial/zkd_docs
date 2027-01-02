# Exports and events

## Client

```lua
exports.zkd_megaphone:Toggle()      -- takes the megaphone out, or puts it away
exports.zkd_megaphone:TogglePA()    -- turns the car PA on or off
exports.zkd_megaphone:Stop()        -- stops whichever one is on
exports.zkd_megaphone:IsActive()    -- 'hand', 'pa' or false
```

## Server

```lua
exports.zkd_megaphone:IsActive(playerId)    -- 'hand', 'pa' or false
exports.zkd_megaphone:Stop(playerId)        -- true if it was on
```

This runs on the server each time someone starts or stops:

```lua
AddEventHandler('zkd_megaphone:changed', function(playerId, mode)
    -- mode is 'hand', 'pa' or false
end)
```
