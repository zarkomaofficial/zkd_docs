# Exports

## Client

```lua
exports.zkd_hud:ToggleHud(true)          -- true, false, or nothing to toggle
exports.zkd_hud:IsHudVisible()
exports.zkd_hud:SetCinematic(true)
exports.zkd_hud:OpenSettings()

exports.zkd_hud:SetStatus('hunger', 80)  -- health, armour, hunger, thirst, stress, stamina, oxygen, voice
exports.zkd_hud:SetMoney('cash', 500)    -- cash, bank, dirty
exports.zkd_hud:SetJob('police', 'LSPD', 'Sergeant')

exports.zkd_hud:SetSeatbelt(true)
exports.zkd_hud:IsSeatbeltOn()
exports.zkd_hud:SetCruise(true)
```

## Server

```lua
exports.zkd_hud:SetAOP('Sandy Shores')
exports.zkd_hud:SetPriority('cooldown', 15)  -- clear, active, hold, cooldown
exports.zkd_hud:SetPeacetime(true)
exports.zkd_hud:GetServerStatus()            -- aop, priority, mins, peacetime
```

{% hint style="info" %}
On Nat2K15's framework, the three `Set` exports return `false` for anything the framework runs itself, and `GetServerStatus` doesn't include it.
{% endhint %}
