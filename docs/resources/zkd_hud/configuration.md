# Configuration

Change these in game with `/zkd_hud:config`, or in `config.lua`. See [In-game settings](../../getting-started/in-game-settings.md) for how the two work together.

These are the ones most servers change. Positions, designs and colours are made in the [layout editor](layouts.md).

## General

| Setting | Default | What it does |
|---|---|---|
| `Config.Framework` | `'auto'` | See [Frameworks](../../getting-started/frameworks.md) |
| `Config.Locale` | `'en'` | Language file from `locales/` |
| `Config.Currency` | `$`, `en-GB` | Money symbol and number format |
| `Config.Commands` | | Command names. `false` removes one |
| `Config.Keys` | | Default keys |
| `Config.Elements` | all on | Turns a part off for everyone |
| `Config.Statuses` | all on | Turns a single status off for everyone |

## Vehicles

| Setting | Default | What it does |
|---|---|---|
| `Config.Seatbelt.mode` | `'auto'` | `auto`, `builtin`, `external` or `off` |
| `Config.Seatbelt.ejectSpeed` | `45` | Crash speed in mph that throws you out without a belt |
| `Config.Seatbelt.blockExit` | `true` | Unbuckle before getting out |
| `Config.Cruise.mode` | `'auto'` | Same options as the seatbelt |
| `Config.Cruise.type` | `'cruise'` | `cruise` holds your speed. `limiter` only caps it |
| `Config.Indicators.enabled` | `true` | Turn off if a siren script handles indicators |
| `Config.VehiclePanel` | all on | Choose what the `F7` panel can control |
| `Config.Fuel` | `'auto'` | See [Compatibility](compatibility.md) |

With `auto`, the seatbelt and cruise control step aside if another script already handles them.

## AOP, priority and peacetime

| Setting | Default | What it does |
|---|---|---|
| `aop`, `priority`, `peacetime` | `true` | Turns each one on or off |
| `defaultAop` | `'Los Santos'` | Used until an admin sets one |
| `defaultCooldown` | `15` | Minutes, if none are given |
| `priorityJobs` | police, sheriff, state | Jobs that can use `/priority` |
| `peacetimeBlocksCombat` | `true` | Stops shooting and punching in peacetime |

These are inside `Config.ServerStatus`.

## Stress

On QB-Core and Qbox the HUD handles stress from speeding and shooting. Change it in `Config.Stress`, or set `enabled = false`.

## Standalone jobs

With no framework, the job line comes from ACE permissions:

{% code title="config.lua" %}
```lua
Config.StandaloneJobs = {
    { ace = 'zkd_hud.job.lspd', name = 'police', label = 'LSPD' },
}
Config.StandaloneDefaultJob = 'Civilian'
```
{% endcode %}

{% code title="server.cfg" %}
```cfg
add_ace group.lspd zkd_hud.job.lspd allow
```
{% endcode %}

## Postals

The HUD uses `nearest-postal` if it's running. Without it, add your own list:

{% code title="data/postals.json" %}
```json
[{"x": 0, "y": 0, "code": "100"}]
```
{% endcode %}
