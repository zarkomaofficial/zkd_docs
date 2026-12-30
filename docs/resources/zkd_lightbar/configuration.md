---
hidden: true
noIndex: true
description: The main settings in config.lua.
---

# Configuration

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

| Setting | What it does |
|---|---|
| `Config.Access` | Who can fit lights and save presets |
| `Config.LVC` | Turns the LVC link on or off, and sets LVC's folder name |
| `Config.Keys` | Default keys |
| `Config.Tones` | Siren sounds for vehicles LVC doesn't control. `{}` for lights only |
| `Config.MaxLights` | Most lights on one vehicle |
| `Config.Colours` | Light colours |
| `Config.Glow` | Size, brightness and range of the lights |
| `Config.Patterns` | Flash patterns |
| `Config.LightsPattern`, `Config.SirenPattern` | Patterns used on Auto |
| `Config.Panel` | Default look of the panel, and whether players can change it |

## Patterns

Each step lists the groups that are lit. `''` means all off.

```lua
{ label = 'Alternate', ms = 220, steps = { 'AC', 'BD' } },
```

## Too bright or too dim?

Change `intensity`, `size` and `castPower` in `Config.Glow`. Graphics mods make a big difference to how lights look.
