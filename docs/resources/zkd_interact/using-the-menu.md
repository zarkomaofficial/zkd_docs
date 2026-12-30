---
---

# Using the menu

Press `M` or type `/interact`.

{% tabs %}
{% tab title="Wheel" %}
<figure><img src="../../.gitbook/assets/zkd_interact_wheel.png" alt="The wheel menu open in game"></figure>
{% endtab %}

{% tab title="List" %}
<figure><img src="../../.gitbook/assets/zkd_interact_list.png" alt="The list menu open in game on the Police page" width="375"></figure>
{% endtab %}
{% endtabs %}

| | List | Wheel |
|---|---|---|
| Move | Arrow keys | Mouse |
| Select | Enter | Click, or hold `M`, point and let go |
| Back | Backspace | Right click, or click the middle |
| Pin to the first page | `F` | `F` |

You can keep walking or driving with it open.

## Settings

Each player can choose a list or a wheel, the colour, the sound volume, and the list's position and size. Up to 12 favourite actions and emotes can be pinned to the first page. Set the server's default, or stop players changing it, in `Config.Menu`.

## Placing props

Open **Scene > Props** and pick one. A see-through copy shows where it will go.

| Key | What it does |
|---|---|
| `E` | **Spawn & Duplicate:** places one and keeps going |
| `R` | Places just one |
| Scroll | Turns it |
| Backspace | Finish |

Each player can have 15 props out at once. Change this with `perPlayer` in `Config.Props`. To pick one up, use `ox_target` or `qb-target` on it, or **Pick up nearest** in the menu.

{% hint style="info" %}
AI drivers try to steer around props, but they need room. If you're closing a whole lane or road, add a **speed zone** from the Scene page too, set to **Stopped** or a low speed.
{% endhint %}

## Spike strips

Open **Scene > Spike strip**. You can lay up to three in a line, and have one line out at a time.

| Key | What it does |
|---|---|
| `E` | Places the line |
| `R` | Changes the length: one, two or three strips |
| Scroll | Turns it |
| Backspace | Cancel |

Pick it up with your target script or from the **Scene** page. Picking up any strip removes the whole line.

Change the limits with `length` and `perPlayer` in `Config.Spikes`.

## Panic and backup

An alert shows on screen with who needs help, where they are and how far away. It also adds a blip to the map.

- Press `G` to set a waypoint to the latest alert. Players can change the key in **Settings > Key Bindings > FiveM**.
- The officer who sent it sees the alert too, with how many people it went to.
- Alerts go to police and fire who are on duty. Set `shared = false` in `Config.Alerts` to keep them separate.

## Sounds

The menu plays a sound when you move, select and go back. Set the default volume with `Config.Menu.sound`, from `0` (off) to `100`. Players can change it for themselves.

To use your own, replace these in `web/sounds/`, keeping the same names:

| File | Plays when |
|---|---|
| `navigate.ogg` | You move between options or change a setting |
| `select.ogg` | You choose something |
| `back.ogg` | You go back or close the menu |

## Commands

| Command | What it does |
|---|---|
| `/interact` | Opens the menu |
| `/duty` | Go on or off duty |
| `/cuff` | Cuffs or uncuffs the nearest player |
| `/drag` | Drags or lets go of the nearest player |
| `/e [emote]` | Plays an emote. `/e c` stops it |
| `/hu` | Hands up |
| `/huk` | Hands up and kneel |

`X` stops an emote or action. Change commands in `Config.Commands` and keys in `Config.Keys`.

{% hint style="info" %}
`/e` is left alone if `rpemotes-reborn` or `dpemotes` is installed, because they use it too.
{% endhint %}
