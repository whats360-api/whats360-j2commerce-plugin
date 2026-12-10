# Release history

| Version | Date | Package | SHA-256 | What was run |
|---|---|---|---|---|
| 1.0.1 | 2026-12-10 | `pkg_whats360_j2c_alerts-1.0.1.zip` (136,193 bytes) | `14e4693e132b8f6d0dd3303383be32b11e005dedc081c012ee26bea7234fa2c6` | Joomla 6.2.2, PHP 8.4.28, MariaDB 11.8.10, J2Commerce 6.7.0. Installed from the public release URL; test button; a real order's created alert; refunded and cancelled on the same order; an unknown status written to the log as skipped with its name; webhook transport; AI draft button; clean uninstall, Discover with 0 items, and reinstall with a fresh log table. |
| 1.0.0 | 2026-12-10 | `pkg_whats360_j2c_alerts-1.0.0.zip` (135,457 bytes) | `484daabeaf951728c28c3a53bb56807d642081694f6abb602e8eb39e012beac8` | Joomla 6.2.2, PHP 8.4.28, MariaDB 11.8.10, J2Commerce 6.7.0. Six order moments sent and read back in the Whats360 inbox; duplicate guard; bad token, unknown recipient and empty template; uninstall and reinstall from the same package; test button. |

## Feed line for 1.0.1

- Update feed targetplatform, as served by https://whats360-api.github.io/whats360-j2commerce-plugin/updates.xml: `<targetplatform name="joomla" version="[6]\.[0-9]+" />`
- Until 2026-12-10 the feed served `<targetplatform name="joomla" version="(6\.)" />`. Both patterns match Joomla 6 and reject Joomla 5: the shape changed, the behaviour did not. The package was not rebuilt for this: the release asset is still 136,193 bytes with SHA-256 `14e4693e132b8f6d0dd3303383be32b11e005dedc081c012ee26bea7234fa2c6`.

Earlier builds used during testing (not released):

| Package | SHA-256 |
|---|---|
| 135,343 bytes | `85007318d0a8b7255f64a42f9374839716569a595eb41a390dfc7d912ea72b77` |
