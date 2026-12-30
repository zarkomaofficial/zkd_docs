---
description: Move a resource to another Cfx.re account.
---

# Transferring a resource

Bought it on the wrong account? You can move it to the right one yourself.

{% hint style="danger" %}
**Each resource can only be transferred once, and it can't be undone.** The first account loses access. Check the account name carefully.
{% endhint %}

1. Sign in to the [Cfx.re Portal](https://portal.cfx.re/assets/granted-assets) with the account that owns the resource now.
2. Open **Granted Assets** and find the resource.
3. Choose the option to transfer it to another account.
4. Enter the exact Cfx.re account name and confirm.
5. Restart your server.

## Or change your server key instead

If you own both accounts, you may not need a transfer. Create a new server key on the account that owns the resource and put it in `server.cfg`. Every other escrowed resource on that server must then belong to the same account too.
