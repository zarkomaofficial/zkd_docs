---
hidden: true
noIndex: true
description: Install zkd_lightbar and choose who can use it.
---

# Installation

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

1. Put the `zkd_lightbar` folder in your server's `resources` folder.
2. Start it after your framework and LVC, and add the permissions:

{% code title="server.cfg" %}
```cfg
ensure lightbars       # optional light bar models
ensure zkd_lightbar

add_ace group.leo   zkd_lightbar.use   allow
add_ace group.admin zkd_lightbar.admin allow
```
{% endcode %}

3. Restart the server. OneSync must be on.

## Who can fit lights

A player needs **one** of these. Change them in `Config.Access`.

| Setting | Who it lets in |
|---|---|
| `ace` | Anyone with `zkd_lightbar.use` |
| `jobs` | QB-Core, Qbox and ESX jobs, with the lowest grade allowed |
| `leoPermissions` | Nat2K15 departments with `leoPermissions = true` |
| `departments` | Other Nat2K15 departments you list |
| `zkdInteract` | Anyone on duty in `zkd_interact` |

Anyone driving a fitted vehicle can switch its lights on. Set `toUse = true` to limit that to the players above.
