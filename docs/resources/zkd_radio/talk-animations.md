# Talk animations

Players choose what their character does while talking, in **⚙ > Animation**. Every animation uses the left hand and upper body only, so you can still walk, run and drive.

## Included

| Animation | Needs |
|---|---|
| Shoulder mic | Nothing |
| Shoulder, talking | Nothing |
| Radio to mouth | Nothing |
| Radio held up | Nothing |
| Radio, armed | `rpemotes-reborn` |
| Walkie talkie | `rpemotes-reborn` |

## Settings

| Setting | Default | What it does |
|---|---|---|
| `enabled` | `true` | `false` uses pma-voice's own animation |
| `default` | `"shoulder"` | Used until a player picks one |
| `allowNone` | `true` | Lets players choose no animation |
| `inVehicles` | `true` | Plays in vehicles |
| `onBikes` | `false` | Plays on bikes |
| `stopWhileAiming` | `true` | Pauses while aiming or shooting |

These are inside `Config.TalkAnims`.

## Adding your own

Add a line to `Config.TalkAnims.list`:

{% code title="config.lua" %}
```lua
-- From the base game
{ id = "my_anim", label = "My animation", dict = "random@arrests", clip = "generic_radio_enter", loop = false },

-- From an emote pack: the name you'd type after /e
{ id = "my_emote", label = "Walkie talkie", pack = "rpemotes", emote = "wt3" },

-- Limited to a permission
{ id = "police", label = "Police mic", ace = "zkd_radio.anim.police", dict = "random@arrests", clip = "generic_radio_chatter", loop = true },
```
{% endcode %}

{% code title="server.cfg" %}
```cfg
add_ace group.police zkd_radio.anim.police allow
```
{% endcode %}

- Keep each `id` the same once it's in use. Players' choices are saved by it.
- Animations with a radio in the right hand are skipped, with a message in the F8 console.

## Emote packs

`rpemotes-reborn` and `dpemotes` are supported. Turn either off in `Config.EmotePacks`.
