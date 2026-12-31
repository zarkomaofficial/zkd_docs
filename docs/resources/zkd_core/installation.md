---
description: Install zkd_core and run its setup.
---

# Installation

1. Put `zkd_core` in your `resources` folder. Don't rename it.
2. Add this to `server.cfg`:

{% code title="server.cfg" %}
```cfg
ensure zkd_core

add_ace group.admin zkd_core.admin allow
```
{% endcode %}

3. Restart the server, join and type `/zkd_core:setup`.

OneSync must be on. No database is needed.

{% hint style="info" %}
Everything except notifications is off until you finish setup, so nothing changes on your server before that.
{% endhint %}

## Permissions

| Permission | Allows |
|---|---|
| `zkd_core.admin` | Setup, config, staff commands, and the config screens of our other resources |
| `zkd_core.tools` | Staff commands only |
| `zkd_core.bypass` | Not being kicked for being away, and using blacklisted things where you allow it |

{% hint style="warning" %}
`zkd_core.admin` opens every config screen without each resource's own permission. Only give it to people you trust.
{% endhint %}

## Before you turn everything on

Some parts do the same job as other scripts. The setup screen warns you about these:

| Part | Leave it off if you use |
|---|---|
| Time and weather | vSync, qb-weathersync, vMenu's time and weather, or similar |
| GTA HUD | `zkd_hud`, which already hides it |
| Vehicle clean-up | A garage script that can't bring back vehicles left on the street |
| Staff commands | Another script with the same command. You can also rename ours |

## Settings

Settings are saved in `settings.json`. Keep that file when you [update](../../getting-started/updating.md).
