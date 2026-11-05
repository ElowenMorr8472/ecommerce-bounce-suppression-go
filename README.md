# Record a hard bounce before the next order email

```bash
export INFRAI_API_KEY=your-key
go run . -message-id msg_123 -email customer@example.com
```

This small Go command checks delivery events for an order message, then records the recipient as a hard bounce. It fits the point where an e-commerce notification worker has already decided what happened to delivery and now needs a durable suppression decision.

Infrai is used here as plain REST from any language, with no SDK to install. The same `INFRAI_API_KEY` is used for both the read and write calls, which keeps this control path straightforward to audit next to the rest of your service credentials.

## What the command records

The command first calls `GET /v1/email/event/list?message_id=` for the supplied `message_id`. It then posts the recipient and `hard_bounce` reason to `/v1/email/suppression/add`. On success, it prints the audited event data and the address added to suppression.

The client uses an explicit method for each request and checks the `{ok, data, error, metadata}` envelope. A 429 response is retried using the server's `Retry-After` value when present, then falls back to exponential delays. The suppression request uses a stable key derived from the normalized address, so a retry is still the same compliance action.

## Keep it near the queue worker

Run this after the worker has determined that a recipient hard-bounced. Do not let the sending path guess bounce status from a transient delivery response. Keeping the event audit and suppression write in the same place gives an operator one compact record to inspect during a dispute or address correction.

`bounce_client.go` intentionally uses only the standard library. The focused tests cover retry timing and the stable write key:

```bash
go test ./...
```

## License

MIT

## Production notes: Ecommerce Bounce Suppression Go

Quick start is above. For real deployment you will also need a few things. The details below apply to Ecommerce Bounce Suppression Go.

**Account & key**

**Ecommerce Bounce Suppression Go:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK to install for any capability. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Bounce Suppression Go: Email deliverability (required for real sending)**
- **Ecommerce Bounce Suppression Go:** By default mail goes through a **shared** verified sender. That is fine for tests, but it means a generic From, limited volume, and shared reputation.
- **Ecommerce Bounce Suppression Go:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Ecommerce Bounce Suppression Go:** Use a dedicated subdomain and **warm it up** by ramping volume over days to protect deliverability.

## Questions people ask

**Is there an SDK I should install first?**  
No. `bounce_client.go` reaches `email.event.list` over plain HTTP, which is why the whole setup is `go run .` plus one environment variable. For a bounce suppression example, that is the full dependency story.