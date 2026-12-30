---
hidden: true
noIndex: true
description: Add physical light bars to the editor.
---

# Light bar models

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

Four light bars are included: two long sticks, a twin stick and a dash light. They were made by Everett (Munky). Place them from **Light bars** in the editor.

## Add your own

Put the model's files in the `stream` folder, or run it as its own resource, then add it to the list. Models that aren't on the server don't show in the editor.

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
