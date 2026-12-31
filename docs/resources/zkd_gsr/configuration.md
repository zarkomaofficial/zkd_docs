# Configuration

Change these in game with `/zkd_gsr:config`, or in `config.lua`. See [In-game settings](../../getting-started/in-game-settings.md) for how the two work together.

## The test

| Setting | Default | What it does |
|---|---|---|
| `duration` | `6000` | Time to swab, in ms |
| `distance` | `2.0` | Moving further apart than this cancels it, in metres |
| `cooldown` | `3` | Seconds between tests for each officer |
| `testDead` | `true` | Allows testing dead or downed players |
| `tellSubject` | `true` | Tells the player they're being swabbed |
| `showSubject` | `false` | Shows them the result too |

These are inside `Config.Test`.

## Residue

| Setting | Default | What it does |
|---|---|---|
| `Config.Residue.minutes` | `30` | How long it lasts after the last shot |
| `Config.Residue.groups` | | Weapon types that leave residue |
| `Config.Residue.ignore` | | Weapons that don't |
| `Config.Water.seconds` | `5` | Time in water to wash it off |
| `Config.Sinks.duration` | `8000` | Time to wash your hands, in ms |
| `Config.Gloves.protection` | `75` | % chance that gloves protect you |

Turn off water, sinks or gloves with `enabled = false`.

## Sinks in MLOs

Many MLO sinks are part of the building and can't be targeted. Add their positions instead. Stand at the sink, open `/zkd_gsr:config` and choose **Washing it off > Add my position**, or edit the file:

{% code title="config.lua" %}
```lua
spots = {
    vec3(441.0, -981.0, 30.7),
},
```
{% endcode %}

## Gloves

`Config.Gloves.bareHands` lists the arm numbers that count as bare hands. Every other number counts as gloves. If you use clothing packs with extra bare arms, add their numbers.

## Test card

`Config.Card` sets the colours, logo, position, size and timing. Players can move and resize their own with `/gsrcard`. Set `moveCommand = false` to stop that. All text is in `Config.Text`.

<figure><img src="../../.gitbook/assets/zkd_gsr_card.png" alt="The GSR test card" width="240"></figure>
