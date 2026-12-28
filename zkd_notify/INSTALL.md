# Installing zkd_notify

1. Put the `zkd_notify` folder in `resources`. Keep the folder name exactly.
2. In `server.cfg`, add `ensure zkd_notify` **above** any resource that uses it.
3. Edit `config.lua` to set your server defaults.
4. Restart the server, join, and run `/notify test`, then `/notify settings`.

## Replace GTA's default notifications (shim)
In each Lua resource whose notifications you want to change, add this as the **first** client script:

```lua
client_scripts {
    '@zkd_notify/shim.lua',
    -- the resource's own scripts
}
```

Also add `dependency 'zkd_notify'` if the resource should not start without it. Restart that resource.
If zkd_notify is stopped, the normal GTA feed is used.

The shim only covers GTA notification natives in Lua resources. C#/JS resources (such as vMenu) and
frameworks with their own notification UI need their notify function pointed at the exports instead.
Set `Config.HideGameFeed = true` only once everything is connected, or unconnected notices disappear.
