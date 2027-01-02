---
description: The files you can open and change in each resource.
---

# What you can edit

Escrow only protects Lua code and some model files. Images, sounds, JSON and web files are never encrypted. On top of that, we leave these Lua files open:

| Resource | Open files | Use them for |
|---|---|---|
| zkd_core | `config.lua` | Permission names |
| | `src/shared/modules/*.lua` | Text, options and defaults on the setup and config screens |
| | `src/client/editable.lua` | Notifications |
| zkd_hud | `config.lua` | All settings |
| | `settings/options.lua` | What is on the config screen |
| | `locales/*.lua` | Text and translations |
| | `data/weapons.lua` | Weapon names |
| | `bridge/*.lua` | Framework support |
| | `client/editable.lua` | Notifications, fuel, seatbelt and cruise scripts |
| zkd_gsr | `config.lua` | All settings and text |
| | `settings/options.lua` | What is on the config screen |
| | `client/editable.lua` | Notifications |
| | `server/bridge.lua` | Framework and inventory support |
| zkd_interact | `config/*.lua` | All settings, departments and emotes |
| | `settings/options.lua` | What is on the config screen |
| | `locales/*.lua` | Text and translations |
| | `client/editable.lua` | Notifications, vehicle keys and street names |
| | `server/bridge.lua` | Framework and inventory support |
| zkd_radio | `config.lua` | All settings |
| | `settings/options.lua` | What is on the config screen |
| zkd_megaphone | `config.lua` | All settings and messages |
| | `settings/options.lua` | What is on the config screen |
| | `client/editable.lua` | Notifications |
| | `server/bridge.lua` | Framework and inventory support |
| zkd_notify | `config.lua` | All settings |
| | `settings/options.lua` | What is on the config screen |
| | `exports/shim.lua` | Replacing GTA notifications |

{% hint style="info" %}
Adding files to `escrow_ignore` in a downloaded resource doesn't unlock them. That setting only works before a resource is uploaded to Cfx.re.
{% endhint %}

If you change framework or bridge files, keep a backup of the original. We can only support the version we released.
