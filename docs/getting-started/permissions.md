---
description: Every ACE permission our resources use.
---

# Permissions

Our resources use FiveM's ACE permissions, set in `server.cfg`.

| Permission | Resource | Allows |
|---|---|---|
| `zkd_core.admin` | zkd_core | Setup, config, staff commands, and every other resource's config screen |
| `zkd_core.tools` | zkd_core | Staff commands only |
| `zkd_core.bypass` | zkd_core | Not being kicked for being away, and using blacklisted things where allowed |
| `zkd_hud.admin` | zkd_hud | Opening the config screen, changing AOP, priority and peacetime, and setting the server's default layout |
| `zkd_hud.job.lspd` | zkd_hud | Standalone only: shows the player as LSPD |
| `zkd_hud.job.bcso` | zkd_hud | Standalone only: shows the player as BCSO |
| `zkd_hud.job.safr` | zkd_hud | Standalone only: shows the player as SAFR |
| `zkd_radio.restricted` | zkd_radio | Standalone only: joining restricted frequencies |
| `zkd_radio.admin` | zkd_radio | Opening the config screen |
| `zkd_gsr.use` | zkd_gsr | Using the swab kit, on any framework |
| `zkd_gsr.admin` | zkd_gsr | Opening the config screen |
| `zkd_interact.leo` | zkd_interact | Every police department |
| `zkd_interact.fire` | zkd_interact | Every fire and EMS department |
| `zkd_interact.admin` | zkd_interact | Opening the config screen, repairing vehicles, and releasing prisoners from anywhere |
| `zkd_megaphone.admin` | zkd_megaphone | Opening the config screen, and moving the megaphone in the hand |
| `zkd.megaphone` | zkd_megaphone | Using the megaphone, when it isn't open to everyone |
| `zkd.megaphone.pa` | zkd_megaphone | Using the car PA, when it isn't open to everyone |
| `zkd_notify.admin` | zkd_notify | Opening the config screen |

You can also create your own for [radio animations](../resources/zkd_radio/talk-animations.md).

## Example

{% code title="server.cfg" %}
```cfg
# Put players in groups
add_principal identifier.discord:000000000000000000 group.admin
add_principal identifier.discord:000000000000000000 group.leo

# Give the groups permissions
add_ace group.admin zkd_hud.admin allow
add_ace group.leo zkd_gsr.use allow
add_ace group.leo zkd_radio.restricted allow
```
{% endcode %}

On QB-Core, Qbox and ESX, HUD admins can also come from your framework's groups. Set them in `Config.AdminGroups`.

{% hint style="info" %}
On Nat2K15's framework, HUD admins need the `zkd_hud.admin` permission. The framework's Admin department doesn't count.
{% endhint %}
