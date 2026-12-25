# Positive Mailbox integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: server module
- Slug: `positivemailbox`
- Class: `Modules\Servers\PositiveMailbox\PositiveMailboxModule`
- Installed path: `modules/servers/positivemailbox/PositiveMailboxModule.php`

## Capabilities reported to MyBill

- `create` — create accounts
- `suspend` — suspend accounts
- `unsuspend` — unsuspend accounts
- `terminate` — terminate accounts
- `change_package` — change packages
- `usage` — report disk and bandwidth usage
- `sso` — single sign-on into the control panel

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
