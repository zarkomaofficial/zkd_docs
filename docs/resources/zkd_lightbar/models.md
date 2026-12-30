---
hidden: true
noIndex: true
description: Add physical light bars to the editor.
---

# Light bar models

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

Light bars listed in `Config.Models` show up in the editor when their resource is running.

The free `lightbars` pack by Everett is already set up: two long sticks, a twin stick and a dash light. It isn't included with `zkd_lightbar`.

## Add your own

{% code title="config.lua" %}
```lua
Config.Models = {
    { label = 'Slim bar', model = 'my_lightbar', vehicle = true, centre = { 0.0, 0.0, 0.5 } },
}
```
{% endcode %}

| Field | What it is |
|---|---|
| `model` | The model name |
| `vehicle` | `true` if the bar is built as a vehicle, like most free FiveM light bars |
| `centre` | Where the light sits inside the model, so it lands where you click. Optional |

Bars built as vehicles flash in the pattern from their own `carcols.meta`. For props, place flashing lights on top.
