# Layouts and customisation

Type `/hud` to open the editor. Drag any part of the HUD to move it, or pick it from the menu to change its design, size and colours.

<figure><img src="../../.gitbook/assets/zkd_hud_editor.png" alt="The HUD editor"></figure>

## Designs

| Part | Designs |
|---|---|
| Status | Bars, Blocks, Rings, Tiles, Numbers |
| Speedometer | Standard, Dial, Bar, Minimal |
| Location | Panel, One line, Plain text |
| Compass | Tape, Heading |
| Character | Panel, One line |
| City status | Chips, Panel |
| Weapon | Panel, Minimal |

There are also ready-made looks to start from: **Default, Interceptor, Street, Control room** and **Quiet**.

## Presets and sharing

On the **Layouts** page, players can save their own presets, or copy a code and send it to someone else. Layouts are saved on each player's own PC.

## Set your server's default

1. Get the `zkd_hud.admin` permission.
2. Design the layout in `/hud`.
3. On the **Layouts** page, press **Set as server default**.

It applies to anyone who hasn't saved their own layout. To make everyone use it, set `Config.ForceServerLayout = true`.

## Which default is used

The first one found is used:

1. The layout set with **Set as server default**
2. `data/default_layout.json`
3. `Config.Defaults` in `config.lua`

## Limit what players can change

{% code title="config.lua" %}
```lua
Config.Customisation = {
    enabled    = true,  -- the whole settings menu
    move       = true,  -- drag parts around
    scale      = true,  -- resize parts
    visibility = true,  -- turn parts on and off
    styles     = true,  -- swap designs
    colours    = true,  -- change colours
    minimap    = true,  -- move and resize the minimap
    presets    = true,  -- save presets
    sharing    = true,  -- import and export codes
    maxPresets = 8,
}
```
{% endcode %}

## Your logo

Replace `web/images/logo.png` with your own, then turn on **Server logo** in `/hud`.
