# Installation

You need `pma-voice`.

1. Put `zkd_megaphone` in your `resources` folder. Don't rename it.
2. Add these two lines **above** `ensure pma-voice`:

{% code title="server.cfg" %}
```cfg
setr voice_useNativeAudio true          # without it, nobody hears the effect
setr voice_useSendingRangeOnly true     # without it, your voice doesn't reach any further
```
{% endcode %}

3. Start it after `pma-voice` and your framework, and let your admins change settings in game:

{% code title="server.cfg" %}
```cfg
ensure zkd_megaphone
add_ace group.admin zkd_megaphone.admin allow
```
{% endcode %}

4. Restart the whole server. Starting it on a running server can leave players without the model until they reconnect.
5. In game, type `/megaphone`.

{% hint style="warning" %}
**Native audio changes how every voice on your server sounds**, not only the megaphone. It adds direction and echo. If you use `voice_use3dAudio` or `voice_use2dAudio`, turn that off.
{% endhint %}

If one of the two lines is missing, the server console and the config screen tell you.

Everyone can use both the megaphone and the PA by default. To change that, see [Who can use it](access.md).
