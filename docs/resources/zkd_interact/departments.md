---
---

# Departments and duty

Edit departments in game with `/zkd_interact:config`, or in `config/departments.lua`. Clothing for freemode uniforms can only be set in the file. LSPD, BCSO, SASP and SAFR are included as examples.

{% code title="config/departments.lua" %}
```lua
{
    label = 'LSPD', role = 'leo', colour = 38,
    match = { 'lspd', 'lspd_level', 'police' },
    vehicles = { { label = 'Stanier', model = 'police' } },
    uniforms = { { label = 'Patrol', ped = 's_m_y_cop_01' } },
    loadouts = { PATROL },
    stations = { { label = 'Mission Row', coords = vec3(425.1, -979.6, 30.7) } },
},
```
{% endcode %}

| Setting | What it does |
|---|---|
| `role` | `leo` or `fire`. Decides which tools they get |
| `match` | Job names on QB-Core, Qbox and ESX. Department names or levels on Nat2K15 |
| `ace` | Optional permission for this department only |
| `colour` | Duty blip colour |

## How each framework works

- **Nat2K15:** any department with `leoPermissions = true` counts as police, even if it isn't listed. Characters go on duty by themselves when picked. Turn that off with `Config.Duty.autoNat2K15`.
- **QB-Core and Qbox:** duty follows the job, both ways.
- **ESX and standalone:** duty is kept by the menu.

Set `Config.Duty.required = false` to let departments use their tools without going on duty.

## Give police the fire and EMS tools

Set `Config.PoliceUseFireTools = true` in `config/config.lua`. On duty police then get the **Fire and EMS** page as well as their own, and can admit and release patients.

They still count as police for duty, blips, alerts, vehicles and uniforms. If `fireAnyone` is on in `Config.Drag`, police can also drag anyone without cuffs.

## Duty blips

People on duty see each other on the map. Turn it off with `Config.DutyBlips.enabled = false`.

Nat2K15's framework has its own officer blips. `Config.DutyBlips.nat2k15` decides which are used:

| Value | What happens |
|---|---|
| `'auto'` | The framework's blips if they're on in its config, linked to duty in this menu. Otherwise ours |
| `'framework'` | Always the framework's |
| `'own'` | Always ours. The framework's are hidden |

## Loadouts and the weapon rack

The carbine and shotgun aren't in the loadouts. They're in the trunk of emergency vehicles, and on duty police can take them:

- with `ox_target` or `qb-target` on the trunk
- from the **Vehicle** page, standing behind the vehicle

Each vehicle has one of each. It has to be put back before anyone else can take it. Any vehicle with GTA's emergency class works. Add or block models with `alsoModels` and `neverModels` in `Config.Rack`.

{% hint style="info" %}
Loadouts are off on servers with an inventory, so police can't create free weapons. Change this with `Config.Loadouts.enabled`.
{% endhint %}
