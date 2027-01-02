---
description: Common problems and how to fix them.
---

# Troubleshooting

## The resource won't start

- Check the folder name is unchanged, such as `zkd_hud`.
- Check it's in `server.cfg`, after your framework.
- For errors about entitlement or protected resources, see [Escrow errors](../escrow/errors.md).
- If the error names `config.lua`, look for a missing comma, quote or bracket near the line it mentions.

## It doesn't pick up my framework

- Start the framework first.
- Check its folder name matches `Config.FrameworkResources`.
- Set the framework yourself, on the config screen or in `config.lua`. See [Frameworks](../getting-started/frameworks.md).

## A setting in config.lua does nothing

It was probably changed on the config screen, which wins. Open the screen and choose **Back to config.lua**. See [In-game settings](../getting-started/in-game-settings.md).

## The config screen says I can't do that

You don't have the resource's permission. Add it in `server.cfg`, as shown in [Permissions](../getting-started/permissions.md), then restart the server.

## zkd_core

<details>

<summary>Nothing happens after I install it</summary>

Everything is off until you finish `/zkd_core:setup`.

</details>

<details>

<summary>One of my scripts can't spawn its vehicle, ped or prop</summary>

Its model is probably on a blacklist. Remove it from the list in `/zkd_core:config`. If the script spawns many things at once, raise **Most spawns in 10 seconds** under **Protection**.

</details>

<details>

<summary>The time or weather keeps jumping</summary>

Two scripts are controlling it. Turn off **Time and weather**, or stop the other script.

</details>

<details>

<summary>A resource is missing from the config list</summary>

Only running resources with a config screen are listed. Update it to the newest version.

</details>

## zkd_hud

<details>

<summary>There are two HUDs on screen</summary>

Stop your old HUD. The server console names it if it's a common one.

</details>

<details>

<summary>New players don't get the layout I shipped</summary>

A layout set with **Set as server default** is used before `data/default_layout.json`. Set the new one as the server default from `/hud`.

</details>

<details>

<summary>Hunger, thirst or stress is missing</summary>

These hide when nothing on the server provides them. That's normal on standalone and Nat2K15 servers.

</details>

<details>

<summary>The HUD doesn't appear on Nat2K15's framework</summary>

It waits until you pick a character. If it still doesn't show, check the framework starts before `zkd_hud` and that its folder name is right in the config.

</details>

<details>

<summary>Fuel is wrong</summary>

Your fuel script may not be on the list. See [Adding another fuel script](../resources/zkd_hud/compatibility.md#adding-another-fuel-script).

</details>

## zkd_radio

<details>

<summary>I can't talk on the radio</summary>

Check `pma-voice` is running, the radio is on, and you've pressed **Connect**. The talk key is Left Alt by default and often clashes with target scripts. Change it in **GTA Settings > Key Bindings > FiveM**.

</details>

<details>

<summary>Civilians can join police channels</summary>

Restriction is off until you set a range. See [Restricted frequencies](../resources/zkd_radio/restricted-frequencies.md).

</details>

<details>

<summary>Police can't join restricted channels on Qbox</summary>

Update to zkd_radio 1.4.3 or newer, and check their job is in `Config.RestrictedJobs`.

</details>

<details>

<summary>An animation is missing from the list</summary>

It may need `rpemotes-reborn` or `dpemotes` to be running, need a permission, or hold the radio in the right hand. Check the F8 console.

</details>

## zkd_gsr

<details>

<summary>The swab option doesn't show</summary>

Run `gsrcheck <player id>` in the server console to see if they have access. On QB-Core, Qbox and ESX, they may need to be on duty.

</details>

<details>

<summary>I can't wash my hands at a sink</summary>

It's probably part of an MLO. Stand at it, open `/zkd_gsr:config` and choose **Washing it off > Add my position**.

</details>

## zkd_interact

<details>

<summary>I don't have the police or fire page</summary>

Go on duty first. If there's no duty option, your job or department isn't in `match` in `config/departments.lua`, and you don't have the permission.

</details>

<details>

<summary>The GSR option is missing</summary>

Update `zkd_gsr` to 1.3.0 or newer, and check the player is allowed to use a kit.

</details>

<details>

<summary>There's no weapon rack option on the trunk</summary>

You need to be on duty police, and the vehicle needs GTA's emergency class. Add other vehicles to `alsoModels` in `Config.Rack`. Some vehicles have no trunk to target, so stand behind them and use the **Vehicle** page.

</details>

<details>

<summary>`/e` doesn't work</summary>

It's turned off while `rpemotes-reborn` or `dpemotes` is installed. Use the menu, or remove the pack.

</details>

## zkd_megaphone

<details>

<summary>Nobody hears the effect, or it doesn't reach any further</summary>

One of the two `setr` lines is missing, or is below `ensure pma-voice`. See [Installation](../resources/zkd_megaphone/installation.md). Restart the whole server after adding them.

</details>

<details>

<summary>The megaphone is invisible</summary>

Restart the whole server once after installing, then reconnect.

</details>

<details>

<summary>I can't use the PA in my vehicle</summary>

It may not be in GTA's emergency class. Add its spawn name under **Car PA > Other vehicles** on the config screen. Also check you're in one of the front seats.

</details>

## zkd_notify

<details>

<summary>Another script still uses the old notifications</summary>

Connect it with the [shim](../resources/zkd_notify/gta-notifications.md). It doesn't work for C# or JavaScript resources.

</details>
