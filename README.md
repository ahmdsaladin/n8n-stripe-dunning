# Stripe failed-payment recovery

[![ci](https://github.com/ahmdsaladin/n8n-stripe-dunning/actions/workflows/ci.yml/badge.svg)](https://github.com/ahmdsaladin/n8n-stripe-dunning/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-1b1a17)](LICENSE)
![status](https://img.shields.io/badge/run%20on%20n8n%202.50.11-1b1a17)

**Receives Stripe webhooks, then re-fetches the event from Stripe, so a forged webhook cannot trigger anything.** One n8n workflow, 21 nodes.

[**See the workflow graph ->**](https://ahmdsaladin.github.io/n8n-stripe-dunning/) · [Install](#install) · [What was actually run](#what-was-actually-run)

The graph below is drawn from the connections in the file: boxes are nodes, arrows are real connections, sticky notes are left out. Open it full size for the detail.

![The workflow](docs/img/n8n-stripe-dunning.svg)

## What it does

- Receives Stripe webhooks, then re-fetches the event from Stripe, so a forged webhook cannot trigger anything.
- Reads the decline code and sends the email that fits it: an expired card asks for a new card, insufficient funds says a retry is coming, a bank block asks for a phone call.
- Third attempts and bank blocks go to Telegram instead of another email.
- Recoveries are announced too, so you know what came back.

## Install

1. Import `workflows/stripe-dunning.json` into n8n.
2. Attach your Stripe credential to `Verify with Stripe`. This node is what makes a forged event useless.
3. Replace `YOUR_BILLING_PORTAL_URL` in the copy if you use a billing portal link.
4. Attach Gmail to the send node and replace `YOUR_SHEET_ID` in the log node.
5. Optional: replace `YOUR_BOT_TOKEN` and `YOUR_CHAT_ID` in the two Telegram nodes.
6. Activate and point your Stripe webhook at the production URL.

The same steps, with the exact field names, are in [`docs/setup-guide.pdf`](docs/setup-guide.pdf).

## What you must supply

- An n8n instance (cloud or self-hosted, 1.x or 2.x).
- A Stripe account with webhook events enabled: `invoice.payment_failed` and `invoice.paid`.
- A Stripe API key in n8n's Stripe credential (read-only is enough).
- A Gmail account for the outgoing emails, with the Gmail OAuth credential.
- A Google Sheet with a tab called `Events`.
- Optional: a Telegram bot for escalations and recovery notices.

## What was actually run

Run end to end on n8n 2.50.11 with the outside services mocked locally, ending on the deliberate edge-case branch `Rejected, not a real Stripe event`. Nothing was sent to a live Stripe, Gmail, Sheets or Telegram account.

The setup guide states the same thing, so nobody buys this expecting a live-account test that did not happen.

## What is in the box

```
workflows/stripe-dunning.json
docs/setup-guide.pdf
LICENSE
```

`npm run validate` checks the file structurally before you import it: JSON parses, every node wired, no `$env`, no embedded secret. It cannot replace an import test against a real instance, and it does not claim to.

## Licence

MIT. Use it on client work, change it, ship it.
