# Swab kit item

Optional. With this on, each test uses up a kit from the officer's inventory.

1. Add the item to your inventory:

{% tabs %}
{% tab title="ox_inventory" %}
{% code title="data/items.lua" %}
```lua
['gsr_kit'] = { label = 'GSR Swab Kit', weight = 100, stack = true, close = true, description = 'Tests hands for gunshot residue' },
```
{% endcode %}
{% endtab %}

{% tab title="qb-core" %}
{% code title="shared/items.lua" %}
```lua
gsr_kit = { name = 'gsr_kit', label = 'GSR Swab Kit', weight = 100, type = 'item', image = 'gsr_kit.png', unique = false, useable = false, shouldClose = true, description = 'Tests hands for gunshot residue' },
```
{% endcode %}
{% endtab %}

{% tab title="ESX" %}
```sql
INSERT INTO `items` (`name`, `label`, `weight`) VALUES ('gsr_kit', 'GSR Swab Kit', 1);
```
{% endtab %}
{% endtabs %}

2. Copy `install/gsr_kit.png` into your inventory's images folder.
3. Turn it on:

{% code title="config.lua" %}
```lua
Config.KitItem = {
    enabled = true,
    item    = 'gsr_kit',
    consume = true, -- false = carrying one is enough
}
```
{% endcode %}

{% hint style="info" %}
On standalone and Nat2K15 servers, this only works with `ox_inventory`.
{% endhint %}
