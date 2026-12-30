# Installation

1. Put `zkd_notify` in your `resources` folder. Don't rename it.
2. Start it **above** any resource that uses it:

{% code title="server.cfg" %}
```cfg
ensure zkd_notify
```
{% endcode %}

3. Set your server's defaults in `config.lua`.
4. Restart the server, join, and type `/notify test`.

Next, [use it in your scripts](exports.md) or [replace GTA's notifications](gta-notifications.md).
