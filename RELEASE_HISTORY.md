# Release history

| Version | Date | Package | SHA-256 | What was run |
|---|---|---|---|---|
| 1.0.1 | 2026-12-10 | `pkg_whats360_j2c_alerts-1.0.1.zip` (136,193 bytes) | `14e4693e132b8f6d0dd3303383be32b11e005dedc081c012ee26bea7234fa2c6` | Joomla 6.2.2, PHP 8.4.28, MariaDB 11.8.10, J2Commerce 6.7.0. Installed from the public release URL; test button; a real order's created alert; refunded and cancelled on the same order; an unknown status written to the log as skipped with its name; webhook transport; AI draft button; clean uninstall, Discover with 0 items, and reinstall with a fresh log table. |
| 1.0.0 | 2026-12-10 | `pkg_whats360_j2c_alerts-1.0.0.zip` (135,457 bytes) | `484daabeaf951728c28c3a53bb56807d642081694f6abb602e8eb39e012beac8` | Joomla 6.2.2, PHP 8.4.28, MariaDB 11.8.10, J2Commerce 6.7.0. Six order moments sent and read back in the Whats360 inbox; duplicate guard; bad token, unknown recipient and empty template; uninstall and reinstall from the same package; test button. |

## Language-only package for JED review, 1.0.1

- Package: `pkg_whats360_j2c_alerts-1.0.1-langfix.zip`, 136,194 bytes, SHA-256 `db5a5c204a239b227011e43e1b8bef0d349c919167ecf680ef665ffa7ec88558`.
- What changed: one line, `packages/plg_system_whats360j2c-1.0.1.zip` -> `language/en-GB/en-GB.plg_system_whats360j2c.ini` line 194. `PLG_SYSTEM_WHATS360J2C_VAR_CUSTOMER_NAME` had unescaped double quotes around the word there; they are now single quotes, so Joomla reads the whole sentence. No PHP, XML, JS or manifest byte changed, the Arabic and Arabic-Egypt language files are untouched, and the version stays 1.0.1.
- JED Checker 3.4.0 on this exact file: Language files green (one finding before the fix), and green on license tag, XML manifests, XML file references, JEXEC security, PHP compatibility, security issues, error_reporting(0), base64 and JAMSS. Still flagged, exactly as in the released 1.0.1: PHP headers missing GPL notice 33, Update Server Requirement 1, Joomla Framework deprecated and unsafe 3.
- Not run on this build: install, order scenarios, store test, clean install and live receipt. The practical tests recorded in the table above belong to the released 1.0.1 build, not to this hash. The clean-install test was only partly possible then: the empty-database half was blocked by the single-database hosting account, and it is not claimed for either build.
- Download: a separate asset on the existing v1.0.1 release, `pkg_whats360_j2c_alerts-1.0.1-langfix.zip`, https://github.com/whats360-api/whats360-j2commerce-plugin/releases/download/v1.0.1/pkg_whats360_j2c_alerts-1.0.1-langfix.zip . The original asset `pkg_whats360_j2c_alerts-1.0.1.zip` stays at 136,193 bytes, SHA-256 `14e4693e132b8f6d0dd3303383be32b11e005dedc081c012ee26bea7234fa2c6`; no tag was added and the update feed is unchanged.
- JED: listing 18375 is pending review, last updated 12 December 2026, carrying version 1.0.1, read from the JED account on 13 December 2026. This package is the language-only build prepared for that review; the version stays 1.0.1.

## Feed line for 1.0.1

- Update feed targetplatform, as served by https://whats360-api.github.io/whats360-j2commerce-plugin/updates.xml: `<targetplatform name="joomla" version="[6]\.[0-9]+" />`
- Until 2026-12-10 the feed served `<targetplatform name="joomla" version="(6\.)" />`. Both patterns match Joomla 6 and reject Joomla 5: the shape changed, the behaviour did not. The package was not rebuilt for this: the release asset is still 136,193 bytes with SHA-256 `14e4693e132b8f6d0dd3303383be32b11e005dedc081c012ee26bea7234fa2c6`.

Earlier builds used during testing (not released):

| Package | SHA-256 |
|---|---|
| 135,343 bytes | `85007318d0a8b7255f64a42f9374839716569a595eb41a390dfc7d912ea72b77` |
