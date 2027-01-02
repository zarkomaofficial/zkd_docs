---
description: Change a resource's settings in game, without editing files.
---

# In-game settings

These resources have a config screen. Changes are live for everyone as soon as you save.

| Resource | Command | Permission |
|---|---|---|
| zkd_core | `/zkd_core:config` | `zkd_core.admin` |
| zkd_gsr | `/zkd_gsr:config` | `zkd_gsr.admin` |
| zkd_hud | `/zkd_hud:config` | `zkd_hud.admin` |
| zkd_interact | `/zkd_interact:config` | `zkd_interact.admin` |
| zkd_megaphone | `/zkd_megaphone:config` | `zkd_megaphone.admin` |
| zkd_notify | `/zkd_notify:config` | `zkd_notify.admin` |
| zkd_radio | `/zkd_radio:config` | `zkd_radio.admin` |

## Allow your admins to use it

{% code title="server.cfg" %}
```cfg
add_ace group.admin zkd_interact.admin allow
add_ace group.admin zkd_hud.admin allow
add_ace group.admin zkd_radio.admin allow
add_ace group.admin zkd_gsr.admin allow
add_ace group.admin zkd_megaphone.admin allow
add_ace group.admin zkd_notify.admin allow
```
{% endcode %}

## All in one place

With [zkd_core](../resources/zkd_core/README.md) running, `/zkd_core:config` lists every other resource that has a config screen. Click one to open it, and use **All resources** to go back.

Anyone with `zkd_core.admin` can open all of them, so they don't need the other permissions.

## Where changes are saved

`config.lua` holds the defaults. For `zkd_core`, all settings are in `settings.json`. Changes from the screen are saved in the resource's `settings.json`, and they win over `config.lua`.

- A few settings, such as command names and default keys, change after the resource restarts. The screen says so
- **Back to config.lua** removes a saved change
- Delete `settings.json` and restart the resource to remove all of them
- After editing `settings.json` by hand, type the resource's reload command in the server console, such as `zkd_notify:reload`

{% hint style="warning" %}
If a setting in `config.lua` seems to do nothing, it was probably changed on the config screen too. Open the screen and choose **Back to config.lua**.
{% endhint %}

Keep `settings.json` when you [update](updating.md).
