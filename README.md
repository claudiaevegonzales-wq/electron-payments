# electron-payments

**Sell your Electron app from your own website** — checkout webhooks, license keys, per-machine seats, offline-safe verification, and an activation UI. No licensing SaaS, no monthly fee, no native modules.

[![Buy on Gumroad](https://img.shields.io/badge/Buy%20on%20Gumroad-%2449-ff90e8)](https://kobetepe.gumroad.com/l/electron-payments)

Most Electron apps never ship in the Mac App Store. They sell from their own website — no 30% commission, no review delays, and the same build works on Windows and Linux. But "take money on your own site" quietly means building a small licensing system, and that's where most solo devs stall. This package is that system, built and smoke-tested end to end.

## What's inside

| File | What it does |
|---|---|
| `license-server.js` | Zero-dependency Node server: issue keys from payment webhooks, activate per machine (3 seats default), revoke on refund |
| `license-client.js` | Electron main-process client: paste-key activation, machine fingerprint, "Licensed to \<email\>" state |
| Webhook recipes | Exact endpoints + payloads for **Stripe Payment Links, Lemon Squeezy, Paddle, and Gumroad** |
| Activation UI | Ready-to-wire renderer dialog for key entry and status |
| StoreKit 2 chapter | Promotional offers from Electron for the Mac App Store — the thing `inAppPurchase` can't do (source-verified), including the current compact-JWS format |

## How it works

```
buyer pays on your site → webhook fires → key issued + emailed
→ buyer pastes key in your app → app activates + verifies
```

The part people get wrong: don't gate features on "the server said yes once." Activation returns an **HMAC-signed token with a 30-day expiry** — the app verifies it locally with no network call until `exp`, then re-verifies with the server when online. Offline use works for honest customers; a revoked key dies within 30 days at worst. Enforcement stays server-side; the client is only ever a cache.

Smoke-tested: key issue → activate → verify, forged tokens rejected, seat limits enforced.

## Why not a licensing SaaS?

Licensing services are fine — this is for devs who want to own the stack: **$49 once, no per-user fee, no external dependency.** Your keys live in your database, your server answers to no one's outage.

## Provider pick

| | Merchant of record? | License keys | Verdict |
|---|---|---|---|
| **Lemon Squeezy** | Yes | Auto-emails them | Best for solo devs starting out |
| **Stripe** (Payment Links) | No | DIY | Full control + lowest fees |
| **Paddle** | Yes | DIY | Best above ~$100K/yr volume |
| **Gumroad** | Yes | Built-in | Fine for content, weak for desktop apps |

## Buy

**$49 — commercial license, one app, free updates for v1.**
👉 [kobetepe.gumroad.com/l/electron-payments](https://kobetepe.gumroad.com/l/electron-payments)

Launch code **`LAUNCH_V1`** = 20% off. Questions before buying: **kobetepe@gmail.com**

## Notes

- The source ships in the paid package — this repo is the docs. Steal the architecture above freely; it's the whole design.
- Referral program pays 30% if you want to earn your copy back.
