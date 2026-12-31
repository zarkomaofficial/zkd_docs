---
description: Use your own notification script for zkd_core's messages.
---

# Notifications

`zkd_core` uses the first of these that is running:

`zkd_notify`, `okokNotify`, `wasabi_notify`, `brutal_notify`, `RxNotify`, `mythic_notify`, `t-notify`, `pNotify`, Qbox, QB-Core, ESX, `esx_notify`, `ox_lib`

With none of those, it uses GTA's own notifications.

## Choose one yourself

Open `/zkd_core:config` and go to **Notifications**. Pick a system, then use the test buttons to see it.

## Use another script

Choose **Something else** and fill in how your script is used on the client side:

| Field | Example |
|---|---|
| Export | `my_notify:Show` |
| Event | `my_notify:send` |
| What it needs, in order | `{title}, {text}, {ms}, {type}` |
| A table instead | `message={text}, type={type}` |
| Its words for success, error and info | `success, error, info` |

You can also add it in `src/client/editable.lua`.
