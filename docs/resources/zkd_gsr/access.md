# Who can use it

A player needs to match **one** of these. They're all in `Config.Access`.

{% tabs %}
{% tab title="QB-Core, Qbox, ESX" %}
Job name and the lowest grade allowed:

```lua
jobs = {
    police  = 0,
    sheriff = 0,
    state   = 0,
},
onDutyOnly = true,
```
{% endtab %}

{% tab title="Nat2K15" %}
By default, any department with `leoPermissions = true` in the framework's config can use it:

```lua
leoPermissions = true,
```

To choose the departments yourself, use their names or levels:

```lua
leoPermissions = false,
departments = { 'LSPD', 'bcso_level' },
```
{% endtab %}

{% tab title="ACE (any framework)" %}
```cfg
add_ace group.leo zkd_gsr.use allow
```

The permission name is set with `ace = 'zkd_gsr.use'`.
{% endtab %}
{% endtabs %}

Set any of them to `false` to ignore it.

## Not working for someone?

Type this in the server console, with their player ID:

```
gsrcheck 12
```

It shows the job or department the script sees, and whether they have access.
