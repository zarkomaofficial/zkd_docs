---
description: Supported frameworks and how they are detected.
---

# Frameworks

| Framework | Default resource name | zkd_hud | zkd_radio | zkd_gsr |
|---|---|---|---|---|
| QB-Core | `qb-core` | Yes | Yes | Yes |
| Qbox | `qbx_core` | Yes | Yes, see below | Yes |
| ESX | `es_extended` | Yes | Yes | Yes |
| Nat2K15 (framework V2) | `framework` | Yes | Yes | Yes |
| Standalone | none | Yes | Yes | Yes |

`zkd_notify` doesn't use a framework, so it works on all of them.

## Automatic detection

`Config.Framework` is set to `auto`, which finds your framework by itself. Start the framework **before** our resources.

To choose one yourself:

| Framework | zkd_hud and zkd_gsr | zkd_radio |
|---|---|---|
| QB-Core | `'qb'` | `"qb-core"` |
| Qbox | `'qbox'` | `"qb-core"` |
| ESX | `'esx'` | `"esx"` |
| Nat2K15 | `'nat2k15'` | `"nat2k15"` |
| Standalone | `'standalone'` | `"standalone"` |

{% hint style="warning" %}
**Qbox and zkd_radio:** set `Config.Framework = "qb-core"` in the radio's config. It then uses Qbox's built-in QB-Core bridge to read names and jobs.
{% endhint %}

## Renamed framework folder

If your framework's folder has a different name, change it in each resource's config:

{% code title="config.lua" %}
```lua
Config.FrameworkResources = {
    nat2k15 = 'my_framework_folder',
    -- ...
}
```
{% endcode %}

## Nat2K15's framework

- Departments come from `Config.deptInfo` in the framework's config.
- `zkd_hud` shows the department, and follows the framework's AOP, priority and peacetime.
- `zkd_gsr` lets in departments with `leoPermissions = true`.
- `zkd_radio` blocks the levels in `Config.RestrictedLevels` from restricted frequencies.
