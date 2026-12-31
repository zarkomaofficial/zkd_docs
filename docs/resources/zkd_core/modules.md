---
description: Everything zkd_core can do, and which parts each starting point turns on.
---

# What it can do

Each part can be turned on or off, and has its own settings in `/zkd_core:config`. **Roleplay** and **Light** are the starting points in setup.

## Blacklists

| Part | What it does | Roleplay | Light |
|---|---|---|---|
| Vehicle blacklist | Stops listed vehicles from spawning, and removes any that a player gets into. | On | On |
| Ped blacklist | Stops players from using listed models, and keeps listed AI peds out of the world. | On | On |
| Weapon blacklist | Takes listed weapons away as soon as a player has one. | On | On |
| Prop blacklist | Stops listed objects from being spawned, such as the ones used to troll servers. | On | Off |

## World

| Part | What it does | Roleplay | Light |
|---|---|---|---|
| Traffic and people | How busy the streets are, and what GTA is allowed to add to them. | On | Off |
| AI police | Turns off wanted levels and the AI officers that come with them, so your own police do the work. | On | On |
| Free weapons | Stops players from getting weapons for free from AI, vehicles and the ground. | On | On |
| Time and weather | Keeps the time and weather the same for everyone. | Off | Off |

## Players

| Part | What it does | Roleplay | Light |
|---|---|---|---|
| Combat | Turns off the parts of GTA's combat that make fights feel like deathmatch. | On | Off |
| Player basics | Small things GTA does to the player that most servers don't want. | On | On |
| Driving | Takes away control that a real driver wouldn't have. | On | Off |

## Screen and sound

| Part | What it does | Roleplay | Light |
|---|---|---|---|
| GTA HUD | Hides parts of GTA's own HUD. | On | Off |
| Sound | Turns off GTA sounds that don't fit a roleplay server. | On | Off |
| Discord status | Shows your server on players' Discord profiles. | Off | Off |

## Server

| Part | What it does | Roleplay | Light |
|---|---|---|---|
| Vehicle clean-up | Removes empty vehicles every so often to keep the server running well. | Off | Off |
| Away players | Kicks players who haven't moved for a while. Anyone with the zkd_core.bypass permission is left alone. | Off | Off |
| Protection | Blocks things that normal players never do to each other. This isn't a full anti-cheat. | On | On |
| Staff commands | Everyday commands for admins, and for anyone with the zkd_core.tools permission. | On | On |

## Blacklists in detail

- Lists come filled in with things most servers block, such as jets, tanks, explosives and stunt props
- Add or remove models yourself. Add-on models work too
- Block whole vehicle classes, such as Military or Super
- Let staff with `zkd_core.bypass` use blocked things, if you want to

{% hint style="info" %}
Leave out peds and props that your own scripts use, or those scripts can't place them.
{% endhint %}

## Staff commands

For admins, and anyone with `zkd_core.tools`. You can rename each one, or clear its name to turn it off.

| Command | What it does |
|---|---|
| `/dv` | Deletes the vehicle you're in, or the closest one |
| `/cleararea` | Removes empty vehicles, props and AI around you. Add a distance, such as `/cleararea 50` |
| `/tpm` | Goes to your waypoint |
| `/coords` | Copies your position, ready to paste into a config |
| `/announce` | Shows a message on everyone's screen |

## Protection

Blocks explosions you choose, players taking each other's weapons or stopping each other's actions, and spawn spam.

{% hint style="warning" %}
This isn't a full anti-cheat. Keep yours if you have one.
{% endhint %}
