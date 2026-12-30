# Replacing GTA notifications

Send another resource's GTA notifications to `zkd_notify` without rewriting it.

In that resource's `fxmanifest.lua`, add this as the **first** client script:

{% code title="fxmanifest.lua" %}
```lua
client_scripts {
    '@zkd_notify/exports/shim.lua',
    -- the resource's own scripts
}
```
{% endcode %}

Restart the resource. If `zkd_notify` isn't running, it goes back to GTA's own notifications.

## What it covers

- **Works:** Lua resources that use GTA's notification functions, including `zkd_hud` and `zkd_gsr`.
- **Doesn't work:** C# and JavaScript resources such as vMenu, and frameworks with their own notification design. Change their notify function to use the [exports](exports.md) instead.

## Hiding GTA's feed

Once everything is connected, you can set `Config.HideGameFeed = true`. Notifications from resources you haven't connected won't show at all.
