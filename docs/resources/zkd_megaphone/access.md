# Who can use it

Everyone can use the megaphone and the car PA by default. Each one has its own rules, in `Config.Access.hand` and `Config.Access.pa`.

To limit one, set `everyone = false`. A player then needs **either** the permission or one of the jobs.

{% tabs %}
{% tab title="QB-Core, Qbox, ESX" %}
Job name and the lowest grade allowed:

```lua
hand = { everyone = false, ace = 'zkd.megaphone', jobs = { police = 0, ambulance = 2 }, requireDuty = true },
```

`requireDuty` works on QB-Core and Qbox only.
{% endtab %}

{% tab title="Nat2K15" %}
Use the department's name:

```lua
hand = { everyone = false, ace = 'zkd.megaphone', jobs = { LSPD = 0 }, requireDuty = false },
```

To use levels such as `lspd_level` instead, tell the script to read those:

```lua
Config.Nat2k15 = {
    resource = 'framework',
    departmentFields = { 'level' },
    levelFields = { 'rank', 'grade' },
}
```
{% endtab %}

{% tab title="ACE (any framework)" %}
```cfg
add_ace group.leo zkd.megaphone allow
add_ace group.leo zkd.megaphone.pa allow
```
{% endtab %}
{% endtabs %}

All of this is also on the config screen, under **Who can use it**.

## Needing an item

On QB-Core, Qbox and ESX, you can make players carry a megaphone. Using the item takes it out. The car PA never needs it.

1. Turn on **They need the item** on the config screen, or set `Config.Item.enabled = true`.
2. Add the item:

{% tabs %}
{% tab title="ox_inventory" %}
{% code title="ox_inventory/data/items.lua" %}
```lua
['megaphone'] = { label = 'Megaphone', weight = 1500, close = true },
```
{% endcode %}
{% endtab %}

{% tab title="QB-Core" %}
{% code title="qb-core/shared/items.lua" %}
```lua
megaphone = { name = 'megaphone', label = 'Megaphone', weight = 1500, type = 'item', image = 'megaphone.png', unique = false, useable = true, shouldClose = true, description = 'Makes sure they hear you' },
```
{% endcode %}
{% endtab %}
{% endtabs %}

3. Restart the server.
