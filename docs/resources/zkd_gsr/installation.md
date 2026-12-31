# Installation

You need `ox_target` or `qb-target`.

1. Put `zkd_gsr` in your `resources` folder. Don't rename it.
2. Start it after your framework and target script:

{% code title="server.cfg" %}
```cfg
ensure ox_target     # or qb-target
ensure zkd_gsr
```
{% endcode %}

3. Choose [who can use it](access.md).
4. To let your admins change settings in game, add `add_ace group.admin zkd_gsr.admin allow` to `server.cfg`.
5. Restart the server.

To make officers carry a kit, see [Swab kit item](kit-item.md).
