# Installation

1. Put `zkd_notify` in your `resources` folder. Don't rename it.
2. Start it **above** any resource that uses it:

{% code title="server.cfg" %}
```cfg
ensure zkd_notify
```
{% endcode %}

3. Let your admins change its settings in game:

{% code title="server.cfg" %}
```cfg
add_ace group.admin zkd_notify.admin allow
```
{% endcode %}

4. Restart the server, join, and type `/notify test`.
5. Type `/zkd_notify:config` to set your server's defaults, or edit `config.lua`.

{% hint style="warning" %}
Updating from 0.2.7 or older? Delete the old folder before you put in the new one, because files have moved. Exports, events and players' own settings still work as before.
{% endhint %}

Next, [use it in your scripts](exports.md) or [replace GTA's notifications](gta-notifications.md).
