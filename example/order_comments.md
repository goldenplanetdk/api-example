# Internal order comments

The admin order page has a **Comments** box where shop staff leave internal remarks on an order
("bemærkninger"). These endpoints read and add those remarks, so a warehouse system can import them
and a robot can leave its own notes next to the staff's. v3 only.

| What | Endpoint | Scope |
|---|---|---|
| List the comments of an order | `GET /api/v3/orders/{order_id}/comments.json` | `order_read` |
| Add a comment | `POST /api/v3/orders/{order_id}/comments.json` | `order_write` |

These are **not** the customer's checkout comment. That one is the order's own `comment` field
(`GET /api/v3/orders/{order_id}.json`), written once by the customer at checkout, and it is not
returned here.

## Add a comment

```bash
curl -XPOST 'http://SHOP_DOMAIN/api/v3/orders/1015/comments.json' \
  -H 'Authorization: Bearer ACCESS_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{"message": "Freight code GLS-BP-2219 booked, consignment note printed."}'
```

```
HTTP/1.1 201 Created
```

```json
{
  "id": 98412,
  "message": "Freight code GLS-BP-2219 booked, consignment note printed.",
  "created_at": "2026-11-30T09:14:02+01:00",
  "api_client_id": 7,
  "api_client": "Warehouse robot"
}
```

`message` is plain text, up to 10000 characters; line breaks (`\n`) are kept, HTML is shown as
text. `message` is the only field. In the admin the comment appears in the Comments box marked
`API: <client title>`, so staff can tell the robot's notes from their own.

A comment cannot be edited or deleted through the API. Post a new one to correct it.

## List the comments

```bash
curl 'http://SHOP_DOMAIN/api/v3/orders/1015/comments.json' \
  -H 'Authorization: Bearer ACCESS_TOKEN'
```

```json
[
  {
    "id": 98377,
    "message": "Customer called: deliver to the back door.",
    "created_at": "2026-11-29T15:40:11+01:00",
    "user_id": 3
  },
  {
    "id": 98412,
    "message": "Freight code GLS-BP-2219 booked, consignment note printed.",
    "created_at": "2026-11-30T09:14:02+01:00",
    "api_client_id": 7,
    "api_client": "Warehouse robot"
  }
]
```

Oldest first. An order without comments answers `[]`.

| Field | Meaning |
|---|---|
| `id` | The comment's id. Use it to recognise comments you have already imported. |
| `message` | The text. |
| `created_at` | When it was written, in the shop's time zone. |
| `user_id` | The admin user who wrote it. Missing on comments written by an API client that authenticates with client credentials. |
| `api_client_id`, `api_client` | The API client that wrote it, and that client's title at the time. Missing on comments written in the admin. |

Fields that have no value are left out of the response, not sent as `null`.

## Picking up new comments

Adding a comment, in the admin or through the API, moves the order's `modified_at`. So the usual
incremental sync finds orders with new comments:

```bash
curl 'http://SHOP_DOMAIN/api/v3/orders.json?updated_from=2026-11-30T09:00:00' \
  -H 'Authorization: Bearer ACCESS_TOKEN'
```

Then fetch `/comments.json` for each order that changed and skip the `id`s you already have.

A comment does **not** fire the `order.updated` webhook, so a webhook-only integration misses new
comments. Poll `updated_from` for them.

Your own POST moves `modified_at` too. If you poll and write with the same client, expect your
own comments to come back on the next poll, and filter them by `api_client_id`.

## Responses

| Status | Meaning |
|---|---|
| `200` | The list. |
| `201` | The comment was added; the body is the new comment. |
| `400` | `message` is missing, blank, not a string, longer than 10000 characters, or the body has other fields. The `errors` object names the field. |
| `401` / `403` | The token is missing, or lacks `order_read` (GET) or `order_write` (POST). |
| `404` | No such order. |

```json
{
  "code": 400,
  "message": "Validation Failed",
  "errors": {
    "message": ["This value should not be blank."]
  }
}
```

## Full history

The comments are part of the order's history, next to status changes, edited lines and sent
e-mails. `GET /api/v3/orders/{order_id}/history.json` returns all of it, grouped by event. Each
event has an `id`, a `created_at` and `history_event_items`. A comment is the item with
`"section": "order-comment"`, and its text is in `custom_message`. Use `/comments.json` unless you
need the rest of the history.
