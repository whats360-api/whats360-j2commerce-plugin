# Whats360 Order Alerts for J2Commerce

A Joomla plugin that sends the shop owner a WhatsApp message on each order moment in **J2Commerce** (the successor of J2Store).

- Six order moments, each with its own on/off switch: order created, confirmed, shipped, delivered, cancelled, refunded.
- One message template per moment, per language, with nine placeholders.
- Two ways to send: the Whats360 Direct API (account token + device) or an Incoming webhook of your own.
- A message log inside Joomla: status, HTTP code, the service's own reply and the reason anything was skipped.
- A test button that sends one real message and shows the service's answer.
- An optional AI button that writes a draft for you with your own Google AI key.

## Requirements

- Joomla 6.x (tested on 6.2.2)
- J2Commerce 6.x (tested on 6.7.0)
- PHP 8.1 or later (tested on 8.4.28)

## Install

1. In Joomla: **System -> Install -> Extensions**, upload `pkg_whats360_j2c_alerts-1.0.0.zip`.
2. **System -> Manage -> Plugins**, filter for "Whats360", open **Whats360 Order Alerts**.
3. Choose the transport, fill in the API token and device (or your webhook link), set the recipient number, and press **Send a test and show the answer**.
4. Turn on the moments you want to be told about.

The package installs three extensions: the settings/send/log plugin (system), the J2Commerce bridge (group `j2commerce`), and the log screen component.

## Settings

| Setting | Meaning |
|---|---|
| Transport | `Direct API` sends through the Whats360 API with your token and device. `Incoming webhook` posts to a link you create yourself. |
| API token / device | The account token and the device name from your Whats360 dashboard. The token is never written to the log or to any page. |
| HookURL / secret | Your own receiving link and the secret header it expects. Only used in webhook mode. |
| Recipients | The number(s) that receive the alerts, in international form. |
| Moments | One switch per moment. Off by default except "order created". |
| Templates | One text per moment per language. An empty box sends the text that ships with the package. |
| AI key | Optional. Your own Google AI key, used only when you press the AI button. |

## Placeholders

`{customer_name}` `{order_number}` `{order_total}` `{store_name}` `{order_date}` `{order_url}` `{items_count}` `{payment_method}` `{order_status}`

## The log

**Components -> Whats360 Order Alerts** lists every attempt newest first: the moment, the order, the recipient, the status (`sent`, `failed`, `skipped`), the HTTP code, the message text, the reason a send was skipped, and the service's raw reply. It refuses to open for anyone who is not a Super User.

## Refunded orders

J2Commerce has no built-in "refunded" order status. The refunded alert fires when an order moves to a status whose name contains "Refund" - create that status in J2Commerce if you want the alert.

## Licence

GNU General Public License version 2 or later. See `LICENSE.txt`.

This plugin is not affiliated with, endorsed by, or sponsored by Meta, WhatsApp, J2Store or J2Commerce. J2Commerce and Joomla are trademarks of their respective owners.
