---
description: Fixes for the errors you may see in the server console.
---

# Escrow errors

## You lack the required entitlement

```
You lack the required entitlement to use zkd_hud
```

Your server key and the resource belong to different Cfx.re accounts.

1. Check who owns the resource, under [Granted Assets](https://portal.cfx.re/assets/granted-assets).
2. Check who owns your key, under [Registration Keys](https://portal.cfx.re/servers/registration-keys).
3. If they match, restart the whole server, not just the resource. New purchases aren't always picked up until then.
4. If they don't match, use a key from the account that owns the resource, or [transfer the resource](transferring.md).

{% hint style="info" %}
Did your host create the key for you? Then it may belong to the host's account. Create your own and ask them to use it.
{% endhint %}

## Failed to verify protected resource

```
Failed to verify protected resource zkd_hud
```

Some files are missing or were damaged during upload.

1. Delete the resource from your server.
2. Download it again from the Portal.
3. Upload the whole folder, and check the hidden `.fxap` file is there.
4. If you used FileZilla, use WinSCP instead, or upload the zip and extract it on the server.
5. Restart the server.

## Error parsing script / Failed to load script

```
Error parsing script @zkd_hud/client/core.lua ... syntax error near '<\1>'
```

Your server artifacts are probably out of date. Update to **5181 or newer**.

If the error names `config.lua`, it's more likely a typo in your settings, such as a missing comma or quote.

## Still not working?

See [Getting support](../support/getting-support.md) and include the full error.
