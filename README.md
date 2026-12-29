# Bounce suppression for player moderation mail

I built this because one of my game side projects had three moving parts that kept colliding: player-generated assets, live event notifications, and moderation queue updates. The actual decision I cared about was simple. If a player hard-bounced before, stop trying to email them. If the bounce comes in on this request, suppress first and make that state change visible.

This example uses Infrai as a plain REST backend behind a tiny TypeScript client. I liked that I could keep one `INFRAI_API_KEY` and one small interface while wiring a real mail flow instead of dragging in another vendor SDK.

## The workflow

The route takes a typed request with five pieces:

- `player`
- `asset`
- `liveEvent`
- `moderationQueue`
- `delivery`

`delivery.bounceSignal` drives the branch:

- `hard` → add the player's email to suppression and return `action: "suppressed"`
- `none` → check suppression, then either skip or send the moderation email

The application-shaped entry point is `src/moderation_mail_route.ts`, and the business decision sits in `src/moderation_mailflow.ts`.

## Why I picked this shape

I tried three options on paper.

### Option 1: push bounce handling into every caller

Fast at first, messy a week later. The moderation queue, featured event mailer, and admin resend button would each need their own suppression checks. That looked cheap until I counted the repeat logic.

### Option 2: keep a local suppression table only

This is fine if mail never leaves your app boundary. I wanted the mail backend to own the suppression state as well, so a send decision and the suppression write use the same API surface.

### Option 3: one small mailflow service

That is what I shipped here. One zod-validated request goes in, one visible decision comes out: `sent`, `skipped`, or `suppressed`. It took me about an evening to put together, and it stays readable enough that I'd still trust myself to change it half asleep.

## Run the same path locally

```bash
export INFRAI_API_KEY=your_key
export DEMO_EMAIL_TO=you@example.com
npm install
npm run demo
```

That runs `scripts/run_moderation_case.ts` and submits a sample moderation email request with `bounceSignal: "none"`.

Expected result: JSON with `ok: true` and `data.action` equal to `"sent"`.

## Verify the business rule

The focused test covers the hard-bounce branch.

Input: a moderation mail request for player `player_42` with `delivery.bounceSignal` set to `hard`.

Expected result: the service returns `action: "suppressed"` and records suppression reason `hard-bounce:player_42:asset_skin_9:event_weekend` without attempting to send mail.

Run it with:

```bash
npm test
```

## Files worth opening first

- `src/infrai.ts` for the tiny client and envelope handling
- `src/moderation_mailflow.ts` for the send-vs-suppress decision
- `src/moderation_mail_route.ts` for request validation

## Notes from shipping it

I kept the HTML builder boring on purpose. If I swap the backend later, the shape I care about stays the same: domain input in, visible moderation mail decision out.

## License

MIT

## Before you deploy: Game Email Bounce Adr Service

That's the minimal version. Before running this for real: The details below apply to Game Email Bounce Adr Service.

**Account & key**

**Game Email Bounce Adr Service:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Game Email Bounce Adr Service: Email deliverability (required for real sending)**
- **Game Email Bounce Adr Service:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Game Email Bounce Adr Service:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Game Email Bounce Adr Service:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
