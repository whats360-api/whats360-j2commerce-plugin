# Changelog

## 1.0.1 - 2026-12-10

- A status change whose J2Commerce status carries no type is now matched by the status name, so a refunded or cancelled status still sends its alert instead of being dropped.
- A status that is not one of the six moments is now written to the log as skipped, with the status name (or its number when the name is missing) and the reason, instead of disappearing without a trace.
- Each status gets one skipped row per order, so the log stays readable when an order passes through several statuses.
- The status id now travels with the status event, so the log line can name the status that arrived.
- New language key for the skipped line, in English, Arabic (Egypt) and the Arabic interface files.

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

