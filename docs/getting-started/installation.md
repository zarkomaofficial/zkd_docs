---
description: The steps that apply to every resource.
---

# Installation

## 1. Download

1. Sign in to the [Cfx.re Portal](https://portal.cfx.re/assets/granted-assets) with the account that owns the resource.
2. Open **Granted Assets** and download it.
3. Unzip it. You should have one folder, such as `zkd_hud`.

## 2. Upload

Put the folder in your server's `resources` folder.

{% hint style="warning" %}
**Don't rename the folder.** Settings, exports and other resources rely on the name.

Upload every file, including the hidden `.fxap` file. If you use FTP, WinSCP is a safer choice than FileZilla, which is known to damage escrowed files.
{% endhint %}

## 3. Start it

Add it to `server.cfg`. Order matters: your framework, voice and target scripts go first.

{% code title="server.cfg" %}
```cfg
# Your framework
ensure qb-core

# Scripts ours depend on
ensure pma-voice
ensure ox_target

# ZarkomaDevelopment
ensure zkd_notify
ensure zkd_hud
ensure zkd_radio
ensure zkd_gsr
ensure zkd_interact
ensure zkd_lightbar
```
{% endcode %}

Leave out anything you don't have, and swap `qb-core` for your own framework.

## 4. Configure

Open the resource's `config.lua`, change what you need, then restart the server.

## Requirements

| Resource | Needs | Works with |
|---|---|---|
| zkd_hud | Nothing. OneSync for synced indicators | See [Compatibility](../resources/zkd_hud/compatibility.md) |
| zkd_radio | `pma-voice` | `rpemotes-reborn`, `dpemotes` |
| zkd_gsr | `ox_target` or `qb-target` | `ox_inventory`, `qb-inventory`, ESX inventory |
| zkd_interact | OneSync | `ox_target`, `qb-target`, `zkd_gsr` |
| zkd_lightbar | OneSync | Luxart Vehicle Control v3, `zkd_interact` duty, light bar models |
| zkd_notify | Nothing | Any Lua resource |
