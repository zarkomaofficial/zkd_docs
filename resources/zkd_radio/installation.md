# Installation

1. Install [pma-voice](https://github.com/AvarianKnight/pma-voice) if you haven't already.
2. Put `zkd_radio` in your `resources` folder. Don't rename it.
3. Start it after `pma-voice` and your framework:

{% code title="server.cfg" %}
```cfg
ensure pma-voice
ensure qb-core     # your framework
ensure zkd_radio
```
{% endcode %}

4. Set your options in `config.lua`, then restart the server.
5. In game, press `F10`.

{% hint style="warning" %}
**On Qbox**, set `Config.Framework = "qb-core"` in `config.lua`.
{% endhint %}

## Talk key

The talk key belongs to `pma-voice`, and is **Left Alt** by default. If that clashes with your target script, players can change **Talk over Radio** in **GTA Settings > Key Bindings > FiveM**.

## Used zkd_radioanim before?

Remove it. Radio animations are now built into the radio.
