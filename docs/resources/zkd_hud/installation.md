# Installation

1. Put `zkd_hud` in your `resources` folder. Don't rename it.
2. Stop your old HUD, such as `qb-hud`, `qbx_hud`, `esx_hud`, `ps-hud` or `jg-hud`.
3. Start it after your framework and your other scripts:

{% code title="server.cfg" %}
```cfg
ensure zkd_hud
add_ace group.admin zkd_hud.admin allow
```
{% endcode %}

4. Restart the server, join, and type `/hud`. Admins can type `/zkd_hud:config` to change the server's settings.

No database is needed. OneSync must be on for other players to see your indicators.

## Nat2K15's framework

It works straight away if the framework's folder is called `framework`. If not, change `Config.FrameworkResources.nat2k15`.

- The HUD appears once a character is picked, and hides while the character menu is open.
- AOP, priority and peacetime come from the framework. Use its commands: `/aop`, `/pt`, `/pstart`, `/phold` and `/pend`.
- The HUD's own `/aop`, `/priority` and `/peacetime` are turned off. If you've disabled one of those features in the framework, the HUD handles it instead.
- The framework's own on-screen text for these, and its street text, is hidden so nothing shows twice. To keep it, set `Config.Nat2K15.hideFrameworkText = false`.
- The framework has no money, hunger or thirst, so those parts stay hidden.
