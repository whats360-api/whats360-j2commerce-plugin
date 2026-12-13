# Whats360 Order Alerts for J2Commerce

A Joomla plugin that sends the shop owner a WhatsApp message on each order moment in **J2Commerce** (the successor of J2Store).

- Six order moments, each with its own on/off switch: order created, confirmed, shipped, delivered, cancelled, refunded.
- One message template per moment, per language, with nine placeholders.
- Two ways to send: the Whats360 Direct API (account token + device) or an Incoming webhook of your own.
- A message log inside Joomla: status, HTTP code, the service's own reply and the reason anything was skipped.
- A test button that sends one real message and shows the service's answer.
- An optional AI button that writes a draft for you with your own Google AI key.

## About

- Product page: https://affiegy.com/whats360-plugins/joomla-j2commerce/
- Website: https://whats360.live
- Email: info@whats360.live
- WhatsApp: +201030741766
- Support: https://whats360.live/user/tickets

| Where to go | Address |
|---|---|
| Product page | https://affiegy.com/whats360-plugins/joomla-j2commerce/ |
| Download the package | https://github.com/whats360-api/whats360-j2commerce-plugin/releases/download/v1.0.1/pkg_whats360_j2c_alerts-1.0.1.zip |
| Release notes | https://github.com/whats360-api/whats360-j2commerce-plugin/releases/tag/v1.0.1 |
| Update feed (Joomla reads this itself) | https://whats360-api.github.io/whats360-j2commerce-plugin/updates.xml |
| User guide, English (PDF) | https://github.com/whats360-api/whats360-j2commerce-plugin/blob/main/guide-en.pdf |
| دليل الاستخدام بالعربي (PDF) | https://github.com/whats360-api/whats360-j2commerce-plugin/blob/main/guide-ar.pdf |
| دليل الاستخدام بالعربي، نسخة نصية قابلة للتعديل | [docs/ar/GUIDE.md](docs/ar/GUIDE.md) |
| JED listing text, English and العربية | [docs/LISTING.md](docs/LISTING.md) |

## Screenshots

Real screens of the plugin on a Joomla 6 test site (Joomla 6.2.2, J2Commerce 6.7.0) with the settings empty.

![The Plugin tab: service address, transport, HookURL, API token and device](docs/screenshots/j2commerce-settings-tab.png)

**The Plugin tab.** Service address, transport, HookURL, the device, and the API token box left empty with "A value is saved".

![The Templates tab: languages and the order-created message with its Arabic preview](docs/screenshots/j2commerce-templates-tab.png)

**The Templates tab.** Languages `ar-EG,en-GB`, the order-created message in Arabic, and the preview with a sample order.

![The message log before any order has reached the plugin](docs/screenshots/j2commerce-message-log.png)

**The message log.** The empty state: All 0, Sent 0, Failed 0, Skipped 0.

## Requirements

- Joomla 6.x (tested on 6.2.2)
- J2Commerce 6.x (tested on 6.7.0)
- PHP 8.1 or later (tested on 8.4.28)

## Install

1. In Joomla: **System -> Install -> Extensions**, upload `pkg_whats360_j2c_alerts-1.0.1.zip`.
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

Nine placeholders work in the message box and in every template. Each is replaced with the order's value at the moment the message is sent, and written exactly as printed: braces, lower case.

| Placeholder | What it puts in the message |
|---|---|
| `{customer_name}` | The customer's name on the order |
| `{order_number}` | The order number |
| `{order_total}` | The order total |
| `{store_name}` | The name of the store |
| `{order_date}` | The date of the order |
| `{order_url}` | A link to the order |
| `{items_count}` | How many items the order has |
| `{payment_method}` | The payment method used on the order |
| `{order_status}` | The order status at that moment |

## The log

**Components -> Whats360 Order Alerts** lists every attempt newest first: the moment, the order, the recipient, the status (`sent`, `failed`, `skipped`), the HTTP code, the message text, the reason a send was skipped, and the service's raw reply. It refuses to open for anyone who is not a Super User.

## FAQ

**Does it send a message to the customer as well?**
No. It sends to the numbers in **Recipients**. This package has no customer-phone placeholder; the VirtueMart package in the same family has one.

**Does it change an order, a price, a status or a customer record?**
No. It reads the order and sends a message.

**Which Joomla version does it run on?**
Joomla 6.x, tested on 6.2.2. The update feed offers the package to Joomla 6 only.

**How do I know a message went out?**
**Components -> Whats360 Order Alerts** shows every attempt with its status, the HTTP code and the service's own answer.

**Does it send anything before I finish setting it up?**
No. Nothing goes out until a transport is set (token and device, or a HookURL), at least one recipient is typed, and the moment is switched on.

**Do I need my own AI key?**
Only for the AI button, and only if you press it. The button writes text into the message box; it never sends and never saves.

## Refunded orders

J2Commerce has no built-in "refunded" order status. The refunded alert fires when an order moves to a status whose name contains "Refund" - create that status in J2Commerce if you want the alert.

## Licence

GNU General Public License version 2 or later. See `LICENSE.txt`.

This plugin is not affiliated with, endorsed by, or sponsored by Meta, WhatsApp, J2Store or J2Commerce. J2Commerce and Joomla are trademarks of their respective owners.

## Contact / التواصل

- Whats360 business WhatsApp: **+201030741766**
- WhatsApp link: **https://wa.me/201030741766**
