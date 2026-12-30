# Restricted frequencies

Keep civilians off emergency service channels. This is **off** until you set a range.

{% code title="config.lua" %}
```lua
Config.Restricted = { min = 1.0, max = 10.9 }
```
{% endcode %}

Then choose who can join.

{% tabs %}
{% tab title="QB-Core, Qbox, ESX" %}
List the jobs that can join:

```lua
Config.RestrictedJobs = { "police", "sheriff", "state", "ambulance", "fire" }
```

On Qbox, also set `Config.Framework = "qb-core"`.
{% endtab %}

{% tab title="Nat2K15" %}
List the levels that **can't** join. They're the keys in `Config.deptInfo` in the framework's config:

```lua
Config.RestrictedLevels = { "civ_level" }
```
{% endtab %}

{% tab title="Standalone" %}
Give the permission in `server.cfg`:

```cfg
add_ace group.leo zkd_radio.restricted allow
```
{% endtab %}
{% endtabs %}

On Nat2K15, anyone who switches to a character without access is taken off the restricted frequency automatically.
