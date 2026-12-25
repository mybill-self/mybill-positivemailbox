# Positive Mailbox for MyBill

Sell business email hosting on the client's own domain through your Positive Mailbox reseller account. Creates the client and subscription, and handles suspend, resume, terminate, upgrades and one-click login.

This is the official Positive Mailbox server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Report disk and bandwidth usage
- Single sign-on into the control panel

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Positive Mailbox** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Positive Mailbox credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| Positive Mailbox plan | text | Yes |
| Mailboxes (seats) | number | No |
| Positive Mailbox billing cycle | select | No |
| Auto-renew from reseller wallet | select | No |
| Send the client price | select | No |

- **Positive Mailbox plan** — The plan code from your reseller panel.
- **Mailboxes (seats)** — Blank uses the plan default.
- **Auto-renew from reseller wallet** — With it off, renew the subscription from your reseller panel.
- **Send the client price** — Shows your selling price in the client's Positive Mailbox panel.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-positivemailbox/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
