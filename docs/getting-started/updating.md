---
description: Update without losing your settings.
---

# Updating

1. **Back up** the resource's current folder.
2. Download the new version from the [Cfx.re Portal](https://portal.cfx.re/assets/granted-assets).
3. Delete the old folder and upload the new one.
4. Copy back your saved data, listed below.
5. Re-enter any changes you made in `config.lua`. Settings changed in game are already in `settings.json`.
6. Restart the server.

{% hint style="warning" %}
Don't paste your old `config.lua` over the new one. New versions often add settings, and an old config won't have them.
{% endhint %}

## Files to keep

| Resource | File | Holds |
|---|---|---|
| Any with a [config screen](in-game-settings.md) | `settings.json` | Settings changed in game |
| zkd_radio | `data/profiles.json` | Players' radio names and callsigns |
| zkd_radio | `html/sounds/` | Your own radio sounds, if you changed them |
| zkd_hud | `data/postals.json` | Your postals, if you added them |
| zkd_hud | `data/default_layout.json` | The layout new players start with |
| zkd_gsr | `web/images/logo.png` | Your logo |
| zkd_hud | `web/images/logo.png` | Your logo |
| zkd_interact | `web/images/logo.png` | Your logo |
| zkd_notify | `html/images/logo.png` | Your logo |
| zkd_notify | `html/sounds/` | Your own notification sounds, if you changed them |
| zkd_interact | `web/sounds/` | Your own menu sounds, if you changed them |
| zkd_interact | `config/departments.lua` | Your departments. Copy your list into the new file |

Players' own HUD layouts, radio settings and notification settings are saved on their own PCs, so an update doesn't remove them.

## Knowing when to update

When it starts, each resource shows its version in the server console, and says when there is a newer one. With [zkd_core](../resources/zkd_core/README.md) running, you get one list of them all instead. The check reads the [changelog](../support/changelog.md) from GitHub and sends nothing. To turn the check off:

{% code title="server.cfg" %}
```cfg
set zkd_version_check false
```
{% endcode %}
