# Webhooks: where the shop may send them

A webhook ([create example](webhooks.php)) makes the shop send a signed `POST` to your `url` whenever
the event happens. Receiving them: [webhooks-recieve.php](webhooks-recieve.php).

| What | Endpoint |
|---|---|
| List / read | `GET /api/v1/webhooks`, `GET /api/v1/webhooks/{id}` |
| Create | `POST /api/v1/webhooks` with `url`, `event_name`, optional `hook_fields`, `is_enabled` |
| Update | `PUT /api/v1/webhooks/{id}` |
| Delete | `DELETE /api/v1/webhooks/{id}` |

## The url must point at the public internet

The shop sends webhooks from its own servers, so it refuses a `url` that points at an address inside
them: loopback (`127.0.0.1`, `[::1]`, `localhost`), private networks (`10.x`, `172.16-31.x`,
`192.168.x`), link-local (`169.254.x.x`, the cloud metadata address) and the other special-purpose
ranges, whether written as an address or as a host name that resolves to one. If a host name has
several addresses, all of them must be public.

* Any port is fine (`https://hooks.example.com:8089/orders`). The scheme is `http` or `https`.
* It is checked **when you save the webhook**: a refused url answers `400` and nothing is saved.

The error is attached to the `url` field: "The URL points to an internal or unsupported address, so it cannot be used for a webhook."

* It is checked **again on every delivery**, so a host name that later starts to resolve to an
  internal address is not called either. That delivery is logged as failed with
  `Delivery blocked: …` and is **not retried**; the webhook stays enabled.
* A host name that does not resolve yet is accepted when saving; while it does not resolve,
  deliveries fail like any other connection error and are retried.
* Redirects (`301`, `302`, `303`, `307`, `308`, at most 5) are followed, and every target is checked
  the same way. `301`/`302`/`303` turn the `POST` into a `GET` without the payload, `307`/`308` keep it.
  Prefer to give the final url.
* A webhook that already points at a refused address can still be disabled
  (`PUT {"is_enabled": false}`) and deleted. Keeping it enabled, or changing its `url` to another
  refused one, is refused.
* Names are checked as the shop's server resolves them: use a host name or an IP address, not
  percent-encoded or numeric spellings such as `http://0x7f.1/`.

Other failures (a `4xx`, `5xx`, timeout) are retried for about a day and then the webhook is
disabled, as before.

## Settings: secrets are never sent

A change of a secret setting (SMTP password, payment and integration keys, client secrets, the master
password) triggers no `configuration.*` webhook. A webhook that was stored before and holds such a
setting is not sent, not even as a retry.
