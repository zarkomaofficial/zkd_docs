---
hidden: true
noIndex: true
---

# Cuffs and escaping

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

Police can cuff someone behind their back or in front. Use **Cuff** again to take them off. Cuffed or downed players can be dragged and put in vehicles.

## Ways to escape

| Way | How it works | Default |
|---|---|---|
| Resist | A timing check while being cuffed | 2 escapes, then none for 5 minutes |
| Pick | The cuffed player opens the menu and hits three timing checks | One try every 45 seconds |
| Friend | Another player takes them off | Takes 12 seconds |

Putting your hands up first means you don't resist.

Each way has its own `enabled` switch and difficulty in `Config.CuffEscape`.

## Lockpicks and keys

On servers with an inventory, picking needs a `lockpick` or `handcuff_key` item. A key works without a timing check. Change the item names in `Config.CuffEscape.pick`.

Standalone and Nat2K15 have no inventory, so players can try without an item. Set `withoutInventory = false` to stop that.

## Other settings

| Setting | Default | What it does |
|---|---|---|
| `Config.Cuffs.everyone` | `false` | Lets civilians cuff too |
| `Config.Cuffs.keepOnRejoin` | `true` | Leaving the server doesn't remove cuffs |
| `Config.Cuffs.blockVehicle` | `true` | Cuffed players can't get in or out of vehicles alone |
| `Config.Cuffs.blockRunning` | `true` | Cuffed players can't sprint |
| `Config.Drag.fireAnyone` | `false` | Fire and EMS can drag anyone |
