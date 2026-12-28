# zkd_notify
Notifications and progress bars for FiveM. Install: see `INSTALL.md`.

Players: `/notify settings` (position, style, size, time on screen, sound, progress bar position), `/notify test`.
Settings are saved on the player's own PC.

**Position priority:** `Serverforce` > player's choice > `position` in the notification > `Config.Position`.

## Client exports
```lua
exports.zkd_notify:Notification({ title = "Bank", text = "Deposit ~g~complete~s~.", tone = "success" })
exports.zkd_notify:Serverforce("top-center", { text = "Restart in 5 minutes", tone = "alert" })

exports.zkd_notify:Preferred()                -- read the player's settings
exports.zkd_notify:Preferred("bottom-left")   -- set position (or a table: theme, scale, duration, sound, progress)
exports.zkd_notify:Preferred(false)           -- reset to server defaults

local done = exports.zkd_notify:ProgBar({
    label = "Repairing", duration = 5000, canCancel = true,
    disable = { move = true, car = true, combat = true },
    anim = { dict = "mini@repair", clip = "fixing_a_player" },
})
```
`ProgBar` waits until the bar ends: `true` = finished, `false` = cancelled, died, or another bar is running.

## Server exports (target = player id, -1 = everyone)
```lua
exports.zkd_notify:Notification(target, { text = "Hello" })
exports.zkd_notify:Serverforce(target, "top-center", { text = "Important" })
exports.zkd_notify:ProgBar(source, { label = "Searching", duration = 4000 }, function(done) end)
```
The progress result comes from the player's game, so validate on the server before giving rewards.

## Notification fields
`text`, `title`, `subtitle`, `tone` (success, error, info, alert), `icon = { dict, name }`, `duration`,
`position`, `replace` (swaps out the newest card there), `sound = false` (silent), `id`. GTA codes such as `~r~`, `~h~`, `~n~` and `~INPUT_CONTEXT~` work.

Also available: `Notify` (same as `Notification`), `Remove(id)`, `SetOffset(position, px)`, `CancelProgBar()`.

## Stacking and sounds
Notifications stack with the newest in front, covering a quarter of the one before (`Config.MaxStack`).
`html/sounds/error.ogg` plays for error notifications, `notification.ogg` for everything else.
Replace those files to change the sounds; set the level with `Config.SoundVolume`.

## Colours and card styles
Server defaults: `Config.Color`, `Config.Style`, `Config.Theme`, `Config.ToneColors`. Players can override each in `/notify settings`
(saved choices win; "Reset to server defaults" clears them).
Colours: red, orange, yellow, limegreen, darkgreen, lightblue, cyan, darkblue, purple, pink, blurple.
Styles: border, bar, top, solid. A single notification can set `color` and `style`, which beat both defaults.

## Flaticon
Set `Config.Flaticon.enabled = true`, then use `icon = "fi fi-rr-bell"` or an image link from `cdn-icons-png.flaticon.com`.
Icons load from the internet on each player's PC. Free use requires credit, for example on your store page or server site:
`Uicons by Flaticon (https://www.flaticon.com/uicons)`. PNG icons need their own author credit. Check Flaticon's terms before selling.
