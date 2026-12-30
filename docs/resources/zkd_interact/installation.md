---
hidden: true
noIndex: true
---

# Installation

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

1. Put `zkd_interact` in your `resources` folder. Don't rename it.
2. Stop your old interaction menu.
3. Start it after your framework, target script and `zkd_gsr`:

{% code title="server.cfg" %}
```cfg
ensure zkd_interact

add_ace group.admin zkd_interact.admin allow
add_ace group.leo zkd_interact.leo allow     # standalone, or to add people by hand
add_ace group.fire zkd_interact.fire allow
```
{% endcode %}

4. Set up your [departments](departments.md).
5. Restart the server and press `M`.

OneSync must be on. No database is needed.

## Works with

| Type | Resources |
|---|---|
| Target | `ox_target`, `qb-target`, or neither |
| GSR | `zkd_gsr` 1.3.0 or newer |
| Notifications | `zkd_notify`, or GTA's own |
| Inventory | `ox_inventory`, `qb-inventory`, ESX |
| Clothing | `illenium-appearance`, `fivem-appearance` |
| Emote packs | `rpemotes-reborn`, `dpemotes`. Both are off by default |
