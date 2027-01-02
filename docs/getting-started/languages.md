---
description: Change the language, or add your own.
---

# Languages

`zkd_hud` and `zkd_interact` come with these:

| Language | Code |
|---|---|
| English | `en` |
| German | `de` |
| French | `fr` |
| Spanish | `es` |
| Brazilian Portuguese | `pt-br` |
| Italian | `it` |
| Dutch | `nl` |
| Polish | `pl` |
| Turkish | `tr` |

Choose it on the config screen (`/zkd_hud:config` or `/zkd_interact:config`), or set the code in the resource's config and restart it:

{% code title="config.lua" %}
```lua
Config.Locale = 'de'
```
{% endcode %}

In `zkd_interact`, this is in `config/config.lua`.

## Fix or add a language

The files are in each resource's `locales` folder, and you can edit them. To add a language:

1. Copy `en.lua` and name it after your language, such as `sv.lua`.
2. Change `Locales.en` at the top to `Locales.sv`.
3. Delete the `L` function at the bottom. It should only be in `en.lua`.
4. Translate the text on the right of each `=`. Keep every `%s` and `%d`, in the same order.
5. Set `Config.Locale = 'sv'`.

Anything you leave out shows in English.

{% hint style="info" %}
Department, vehicle, prop and emote names in `zkd_interact` are in its `config` folder, so change those there. The HUD editor (`/hud`) is only in English.
{% endhint %}

## Other resources

- `zkd_gsr` has all its text in `Config.Text`, which you can also change with `/zkd_gsr:config`.
- `zkd_core`, `zkd_radio` and `zkd_notify` are only in English.
- `zkd_megaphone` is in English. You can translate its messages in `Config.Text`.
- The config screens are only in English.
