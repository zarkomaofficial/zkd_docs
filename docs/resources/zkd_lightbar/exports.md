---
hidden: true
noIndex: true
description: Fit and remove lights from another resource.
---

# Exports

{% hint style="warning" %}
**Draft.** This page is still being worked on and may change.
{% endhint %}

These run on the server. `vehicle` is a server-side vehicle.

```lua
-- Fits a shared preset that was saved for this vehicle model. Returns true if it was fitted.
exports.zkd_lightbar:FitPreset(vehicle, 'Unit 1')

exports.zkd_lightbar:RemoveLights(vehicle)

exports.zkd_lightbar:HasLights(vehicle)
```

Call `FitPreset` when your garage spawns a vehicle to give it its lights every time.
