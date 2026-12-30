# Exports and events

## Client

```lua
exports.zkd_gsr:CanSwab()             -- can this player use a kit?
exports.zkd_gsr:Swab(ped)             -- start a test on a player's ped
```

## Server

```lua
exports.zkd_gsr:HasResidue(source)    -- true or false
exports.zkd_gsr:AddResidue(source)
exports.zkd_gsr:ClearResidue(source)
exports.zkd_gsr:HasAccess(source)     -- can this player use a kit?
```

## After every test

Useful for logs or evidence scripts:

```lua
AddEventHandler('zkd_gsr:tested', function(officer, subject, positive, kit)
    print(('%s tested %s: %s (kit %s)'):format(officer, subject, positive and 'positive' or 'negative', kit))
end)
```

`officer` and `subject` are player IDs. `kit` is the number shown on the test card.
