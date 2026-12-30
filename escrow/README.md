---
description: How our paid resources are protected, and what that means for you.
---

# Escrow information

Our paid resources use the **Cfx.re Asset Escrow** system. It's the official protection built into FiveM. It encrypts the main code and ties the resource to the Cfx.re account that bought it.

## What this means for you

- The resource only starts on a server whose **server key** belongs to the account that owns it.
- The main code can't be read or edited. Configs and other listed files [stay open](editable-files.md).
- You can [transfer it](transferring.md) to another account **once**.

## Before you buy

{% hint style="warning" %}
Check which Cfx.re account you're signed in to at checkout. It should be the same account that created your server key.
{% endhint %}

## After you buy

1. Sign in to the [Cfx.re Portal](https://portal.cfx.re/assets/granted-assets) with the account you bought it on.
2. Open **Granted Assets**, find the resource and download it.
3. Check your server key is from the same account, under [Registration Keys](https://portal.cfx.re/servers/registration-keys).
4. Follow [Installation](../getting-started/installation.md).

{% code title="server.cfg" %}
```cfg
sv_licenseKey "your_server_key"
```
{% endcode %}

## Requirements

- Server artifacts **5181 or newer**. We recommend the latest recommended version.
- Every file from the download, including `.fxap`.

Something not starting? See [Escrow errors](errors.md).

More from Cfx.re: [Introducing Asset Escrow](https://forum.cfx.re/t/introducing-asset-escrow-for-your-resources/4777151).
