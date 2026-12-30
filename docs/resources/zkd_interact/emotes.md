---
hidden: true
noIndex: true
---

# Emotes

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

99 emotes, 24 walking styles and 11 moods are built in. They only use GTA's own animations, so you don't need an emote pack.

Players can search them, pin favourites, and put up to 6 on keys. Keys are set in **GTA Settings > Key Bindings > FiveM**.

## Emote packs

`rpemotes-reborn` and `dpemotes` can be added to the menu. Both are off by default:

{% code title="config/emotes.lua" %}
```lua
packs = {
    rpemotes = { enabled = true, resource = 'rpemotes-reborn' },
    dpemotes = { enabled = false, resource = 'dpemotes' },
},
```
{% endcode %}

## Adding your own

Add a line to a group in `Config.EmoteList`:

{% code title="config/emotes.lua" %}
```lua
{ id = 'myemote', label = 'My emote', dict = 'friends@frj@ig_1', clip = 'wave_a', mode = 'upper' },
{ id = 'myscene', label = 'My scenario', scenario = 'WORLD_HUMAN_CLIPBOARD' },
```
{% endcode %}

| Mode | What it does |
|---|---|
| `loop` | Whole body, until stopped |
| `upper` | Upper body, so you can walk |
| `once` | Plays one time, and you can walk |
| `hold` | Plays once and holds the last pose |
