# Product reviews: `is_external`

A review carries one true/false field, `is_external`: the review was collected outside the shop, for
example imported from Trustpilot. The platform does not print a label; each shop's template decides
what, if anything, to show (`review.isExternal` in Twig).

| What | Endpoint |
|---|---|
| All reviews (v3 only) | `GET /api/v3/reviews.json` |
| One review (v3 only) | `GET /api/v3/reviews/{id}.json` |
| Reviews of a product | `GET /api/products/{productId}/reviews.json` and `/api/v3/products/{productId}/reviews.json` |
| One review of a product | `GET /api/products/{productId}/reviews/{id}.json` and `/api/v3/...` |
| Create | `POST /api/products/{productId}/reviews.json` and `/api/v3/...` |
| Modify | `PUT /api/products/{productId}/reviews/{id}.json` and `/api/v3/...` |

Every representation, and the answer to a POST and a PUT, contains `"is_external": true|false`.

## Writing it

Only the JSON values `true` and `false` are accepted. Anything else (`"yes"`, `"false"`, `"true"`, `0`,
`1`, `null`, an array, an object) answers `400` with the field named, and nothing is stored:

```json
{"code": 400, "message": "Validation Failed", "errors": {"is_external": ["This value should be a boolean: true or false."]}}
```

| Request | Stored value |
|---|---|
| `POST` without `is_external` | `false` |
| `POST` with `true` / `false` | `true` / `false` |
| `PUT` without `is_external` | unchanged |
| `PUT` with `false` / `true` | `false` / `true` |

The body must be JSON: a form-encoded or XML body carries strings, so `is_external` is refused there.

```
POST /api/v3/products/5440/reviews.json
{"author_name": "Tina", "text": "Fast delivery", "locale": "da", "rating": 5, "is_enabled": true, "is_external": true}
→ 201 Created
{"id": 42, "rating": 5, "locale": "da", "text": "Fast delivery", "author_name": "Tina", "is_enabled": true,
 "is_external": true, "created_at": "2026-12-22T16:24:39+01:00", ...}
```

## `created_at`

The date of a review is `created_at`, `yyyy-MM-dd HH:mm:ss` in the shop's time.

| Request | Stored date |
|---|---|
| `POST` without `created_at` (or `null` / `""`) | the time of the request |
| `POST` with `created_at` | the given date |
| `PUT` without `created_at` | unchanged: a `PUT` that only sets `is_enabled` keeps the original date |
| `PUT` with `created_at` | the given date |
| `PUT` with `created_at` as `null` / `""` | the time of the request |
| Badly formatted date | `400`, nothing is stored |

## Filtering

`GET /api/v3/reviews.json?is_external=true` returns only the external reviews, `=false` only the shop's
own. Any other value answers `400`. It can be combined with `filter`, `sorting`, `page` and `limit`.
