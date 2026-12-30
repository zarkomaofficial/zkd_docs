# Exports

## Notifications

{% tabs %}
{% tab title="Client" %}
```lua
exports.zkd_notify:Notification({
    title = "Bank",
    text  = "Deposit ~g~complete~s~.",
    tone  = "success",
})
```
{% endtab %}

{% tab title="Server" %}
```lua
-- target is a player ID, or -1 for everyone
exports.zkd_notify:Notification(target, { text = "Hello", tone = "info" })
```
{% endtab %}
{% endtabs %}

| Field | What it does |
|---|---|
| `text` | The message |
| `title`, `subtitle` | Optional headings |
| `tone` | `success`, `error`, `info` or `alert` |
| `icon` | `{ dict, name }` for a game texture, or a Flaticon icon |
| `color`, `style` | Overrides the player's look for this one |
| `duration` | Time on screen, in ms |
| `position` | Used if the player hasn't chosen their own |
| `replace` | `true` replaces the newest one in that position |
| `sound` | `false` makes it silent |
| `id` | Your own ID, for removing it later |

## Force a position

For messages that must be seen. This ignores the player's chosen position.

{% tabs %}
{% tab title="Client" %}
```lua
exports.zkd_notify:Serverforce("top-center", { text = "Restart in 5 minutes", tone = "alert" })
```
{% endtab %}

{% tab title="Server" %}
```lua
exports.zkd_notify:Serverforce(-1, "top-center", { text = "Restart in 5 minutes", tone = "alert" })
```
{% endtab %}
{% endtabs %}

## Progress bars

{% tabs %}
{% tab title="Client" %}
```lua
local done = exports.zkd_notify:ProgBar({
    label     = "Repairing",
    duration  = 5000,
    canCancel = true,
    disable   = { move = true, car = true, combat = true },
    anim      = { dict = "mini@repair", clip = "fixing_a_player" },
})

if done then
    -- finished
end
```
{% endtab %}

{% tab title="Server" %}
```lua
exports.zkd_notify:ProgBar(source, { label = "Searching", duration = 4000 }, function(done)
    if done then
        -- finished
    end
end)
```
{% endtab %}
{% endtabs %}

It returns `false` if the player cancels, dies, or already has a bar running.

{% hint style="warning" %}
The result comes from the player's game. Check things like distance and items on the server before giving a reward.
{% endhint %}

## Other client exports

```lua
exports.zkd_notify:Remove(id)
exports.zkd_notify:CancelProgBar()
exports.zkd_notify:SetOffset("top-right", 60)  -- push a position away from the edge, in pixels
exports.zkd_notify:Preferred()                 -- read the player's settings
exports.zkd_notify:Preferred("bottom-left")    -- change their position
exports.zkd_notify:Preferred(false)            -- reset to server defaults
```
