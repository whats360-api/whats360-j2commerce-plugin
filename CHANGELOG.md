# Changelog

## 1.0.0 - 2026-12-10

First release for J2Commerce.

- Six order moments (created, confirmed, shipped, delivered, cancelled, refunded), each with its own switch.
- One template per moment per language, with nine placeholders.
- Direct API and Incoming webhook transports.
- Message log with status, HTTP code, service reply and skip reason, readable by Super Users only.
- Test button that sends one real message and shows the service's answer.
- Optional AI draft button with the user's own key.
- Order link in the message is absolute, carries the order's own token, and opens without a login.
- Dates in messages are written as day, month name and year, in both Arabic and English.
- A repeated moment for the same order and number is skipped and logged with its reason.
