---
hidden: true
noIndex: true
---

# Exports and events

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

## Client

```lua
exports.zkd_interact:OpenMenu()
exports.zkd_interact:CloseMenu()
exports.zkd_interact:IsMenuOpen()
exports.zkd_interact:IsCuffed()
exports.zkd_interact:IsHeld()               -- 'jail', 'hospital' or false
exports.zkd_interact:PlayEmote('wave')
exports.zkd_interact:StopEmote()
exports.zkd_interact:AddAction({ id = 'my_action', label = 'My action', role = 'leo', serverEvent = 'my:event' }) -- role is optional
exports.zkd_interact:RemoveAction('my_action')
```

`AddAction` puts your own action under **More actions**. It can use `event` for a client event or `serverEvent` for a server one. Both receive the server ID of the nearest player, or `nil`.

## Server

```lua
exports.zkd_interact:IsOnDuty(source, 'leo') -- role is optional
exports.zkd_interact:GetOnDuty('fire')
exports.zkd_interact:SetDuty(source, true)
exports.zkd_interact:IsCuffed(source)
exports.zkd_interact:SetCuffed(source, true, 'back')
exports.zkd_interact:Hold(source, 'jail', 10)
exports.zkd_interact:Release(source)
```

## Server events

```lua
AddEventHandler('zkd_interact:dutyChanged', function(source, onDuty, department) end)
AddEventHandler('zkd_interact:cuffsChanged', function(source, style) end)
AddEventHandler('zkd_interact:held', function(officer, source, kind, minutes) end)
AddEventHandler('zkd_interact:released', function(source, kind) end)
AddEventHandler('zkd_interact:alertSent', function(source, kind, code, coords) end)
```
