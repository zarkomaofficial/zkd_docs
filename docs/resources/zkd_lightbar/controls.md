---
hidden: true
noIndex: true
description: Which keys control the lights, with and without LVC.
---

# Controls and LVC

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

| Vehicle | What controls the lights and siren |
|---|---|
| Emergency class, with LVC running | LVC |
| Any other vehicle, or no LVC | The keys below |

LVC only works on GTA's emergency class. To use it on an unmarked car, set `<vehicleClass>VC_EMERGENCY</vehicleClass>` in that car's `vehicles.meta`.

## With LVC

Fitted lights turn on and off with LVC, and switch to the faster pattern when a siren tone is on.

## Without LVC

| Key | Action |
|---|---|
| **Q** | Lights |
| **Left Alt** | Siren |
| **R** | Next siren tone |

## On every fitted vehicle

| Key | Action |
|---|---|
| **Numpad 8** | Takedown lights |
| **Numpad 4** and **6** | Left and right alley lights |
| **Numpad 2** | Traffic arrow: left, right, centre out, off |
| **Numpad 5** | Next flash pattern |

Players can change these in **Settings > Key Bindings > FiveM**. The siren stops when the driver gets out, and the lights stay on.

## Panel

A small panel shows the controls while driving. Move, resize, recolour or hide it on the **Panel** page of `/lightbar`.
