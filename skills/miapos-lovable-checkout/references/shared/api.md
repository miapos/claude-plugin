<!-- Generated from skills/integrate-miapos-checkout/references/api.md by scripts/sync-shared.mjs. Do not edit this copy. -->

# miaPOS e-commerce API — reference

Everything here was observed against the live sandbox `https://ecomm-test.miapos.md` on 05.10.2026. Callback delivery was rechecked on 17.11.2026; the payment list, the buyer step and the default return address on 18.11.2026. Production behaves the same; only the base URL and credentials differ, one set per bank. What comes with the December 2026 release of miaPOS is marked so: an installation with an older release does not have it yet.

All requests and responses are JSON (`Content-Type: application/json`). Authenticated calls send `Authorization: Bearer <accessToken>`.

## POST /ecomm/api/v1/token

Request: `{"merchantId": "128", "secretKey": "…"}`

Response 200:
```json
{"accessToken":"…","accessTokenExpiresIn":300,"refreshToken":"…","refreshTokenExpiresIn":432000,"tokenType":"Bearer"}
```

## POST /ecomm/api/v1/token/refresh

Request: `{"refreshToken": "…"}` → same shape as `/token`.

## POST /ecomm/api/v1/pay

| Field | Type | Required | Notes |
|---|---|---|---|
| `terminalId` | string | yes | e-commerce terminal, e.g. `TE0001` in the sandbox |
| `orderId` | string | yes | your reference. **miaPOS does not check it for uniqueness**: a new request with the same `orderId` creates a new payment (but see **Repeated requests** below). No `;` in it: refused with 400 from the December 2026 release |
| `amount` | number | yes | `> 0`, two decimals, e.g. `150.75` |
| `currency` | string | yes | `MDL`. Another ISO 4217 code such as `EUR` is accepted, but the payment then goes `FAILED`. From the December 2026 release, a value that is not an upper-case ISO 4217 letter code (`mdl`, `498`) is refused with 400 |
| `payDescription` | string | yes | shown to the payer in the banking app |
| `paymentType` | string | no | `qr` (default). `rtp` needs a separate RTP terminal and is out of scope here |
| `language` | string | no | checkout page language: `ro`, `ru`, `en` |
| `callbackUrl` | string | no* | where the signed result is POSTed when the payment is final. Retried until a 2xx answer, up to 9 attempts. A public HTTPS address on the internet: miaPOS cannot reach `localhost` or a private network, and from the December 2026 release a bank can refuse such addresses |
| `successUrl` / `failUrl` | string | no* | browser redirect targets, used **as-is** with nothing appended |
| `directRedirect` | boolean | no | QR only. `true`: on phones the checkout page jumps straight into the banking app. Recommended |
| `fastRedirect` | boolean | no | skip the pause on the result screen |
| `clientName`, `clientEmail` | string | no | optional payer details |
| `clientPhone` | string | — | **deprecated**, do not send |

\* If omitted, the terminal's default URLs configured at onboarding are used: the callback goes to the terminal's default address, not to you, and the result page's "Back to shop" goes to the terminal's address (on the shared test merchant, `https://finergy.md`). Send them explicitly whenever you have a server. Without one, leave `callbackUrl` out and poll.

Response 200:
```json
{"orderId":"order-123","paymentId":"c81b7a16-9c64-494c-88b1-26ec2c6328fe","checkoutPage":"https://ecomm-test.miapos.md/checkout?paymentId=c81b7a16-…"}
```

### Repeated requests and `Idempotency-Key` (December 2026 release)

A repeat of `POST /ecomm/api/v1/pay` (a network retry, a second press of "Pay", a second browser tab) does not create a second payment when it is the same request, in the two cases below. Any other request creates a new payment, also for an order that is already paid. Check your order's status before you create a payment for it.

- **`Idempotency-Key`**, an optional request header: a key you choose for each attempt to create a payment, for example the order number with the attempt number. 1 to 255 visible ASCII characters (`!` to `~`); anything else, an empty value included, is refused with 400 (`errorCode` `"1"`). Keys are per merchant.
  - The same key with the same request returns the payment the first request got, whatever its status is now (also `EXPIRED`): HTTP 200 with the response header `Idempotent-Replayed: true`. So use a new key for a new attempt.
  - The same key with a different request: HTTP 422, `errorCode` `"5"`, nothing created. Send the changed request with a new key.
  - The key is kept only when the request succeeds (200). After any error, a repeat with the same key is handled as a new request.
- **The same request while the order's payment can still be paid** returns that payment, with a new key or without one (200, `Idempotent-Replayed: true`). It can still be paid while it is `CREATED`, for 30 minutes after it was created, or `PENDING` with a QR that is within its lifetime or already paid. The bank can turn this rule off on its installation; `Idempotency-Key` works either way.
- **The same request** means every body field is the same, the URLs exactly as you send them (query strings included), and `amount` as a number (`50` and `50.00` are the same). A repeat goes through the same checks as a new request: if one fails, it gets that error, not the payment.
- **At the same time.** A second request with the same key, or for the same `orderId`, waits for the first one. If the first is still running after about 5 seconds, the second gets HTTP 409, `errorCode` `"6"`, and nothing is created: repeat the same request a few seconds later, with the same key.
- Installations with an older release ignore `Idempotency-Key`: there every request creates a new payment.

## GET /ecomm/api/v1/payment/{paymentId}

Response 200 is a flat object with **no signature**:
```json
{"terminalId":"TE0001","orderId":"order-123","paymentId":"c81b7a16-…","status":"SUCCESS",
 "amount":12.5,"currency":"MDL","paymentDate":"2026-10-05T22:13:42",
 "swiftMessageId":"dc00bf4d-…","swiftPayerBank":"CMTBMD2X","paymentType":"qr",
 "checkoutPage":"https://ecomm-test.miapos.md/checkout?paymentId=c81b7a16-…"}
```

- `swiftMessageId` and `swiftPayerBank` appear once the payment succeeds.
- `paymentDate` is Chișinău local time **without offset**.
- `amount` is a JSON number: a payment created with `170.00` returns `170`. Compare amounts numerically, never as strings.

## GET /ecomm/api/v1/payments

The merchant's payments, newest first. Bearer required.

| Query parameter | Notes |
|---|---|
| `terminalId` | optional; without it, all terminals of the merchant |
| `page` | 0-based |
| `size` | 1–100. A larger value returns HTTP 500 |
| `paymentStatus` | optional: `CREATED`, `PENDING`, `SUCCESS`, `FAILED`, `DECLINED`, `EXPIRED` |
| `dateFrom`, `dateTo` | optional, local date-time `2026-11-18T00:00:00`. A bare date returns 400 |

There is no `orderId` filter: an unknown parameter is ignored and the whole list comes back. To find an order's payments, filter by date and match `orderId` yourself, or better, keep the `paymentId`.

Response 200:
```json
{"total":1231,"page":0,"size":2,"payments":[
  {"paymentId":"4f6f1d34-…","orderId":"order-123","terminalId":"TE0001","amount":170,"currency":"MDL",
   "payDescription":"…","paymentType":"qr","createdAt":"2026-11-18T20:13:10","paymentDate":"2026-11-18T20:13:22",
   "swiftMessageId":"…","swiftPayerBank":"…","paymentStatus":"SUCCESS"}]}
```

Here the status field is `paymentStatus`, not `status` as in `GET /payment/{paymentId}`.

## The buyer step (sandbox)

The checkout page starts the payment with a form POST to `/checkout` carrying `paymentId`. Sending the same POST from a script plays the buyer in the sandbox:

```bash
curl -d "paymentId=<paymentId>" https://ecomm-test.miapos.md/checkout
```

- Answer: HTTP 200, an HTML "processing" page that resubmits itself every 10 s. Nothing in it needs parsing.
- Status: `PENDING` after about 2–5 s, `SUCCESS` after about 10–12 s. Poll `GET /payment/{paymentId}` for it.
- Once the payment is final, the page shows the result and after 10 s sends the browser to `successUrl` / `failUrl`, or to the terminal's default address if they were omitted.
- A plain GET of `checkoutPage` only loads the page and never starts the payment.

## GET /ecomm/api/v1/public-key

Bearer required (401 without it). Response: `{"publicKey":"MIIBIjANBgkq…"}`, a base64 DER SubjectPublicKeyInfo.

- **Each environment has its own key:** the sandbox and every production bank.
- Older docs show `/api/v1/public-key`. That path is wrong and returns 500.

## Callback (POST to your callbackUrl)

```json
{
  "result": {"terminalId":"…","orderId":"…","paymentId":"…","status":"SUCCESS","amount":145.25,
             "currency":"MDL","paymentType":"qr","paymentDate":"2026-10-05T22:13:42",
             "swiftMessageId":"…","swiftPayerBank":"…"},
  "signature": "base64…"
}
```

- Sent when the payment reaches a final status: `SUCCESS`, `FAILED`, `EXPIRED` or, for a request to pay (`rtp`), `DECLINED` (the payer declined it; installations that do not set it yet send `FAILED`). Answer 2xx to each of them.
- **Late payment.** A QR payment can get an `EXPIRED` or `FAILED` callback and later a `SUCCESS` callback: the buyer's bank confirmed the payment after it had expired or failed. Verify it like any other and confirm it with `GET /ecomm/api/v1/payment/{paymentId}`. Fulfil the order if it is still open; if it was cancelled or paid by another payment, refund this one in the merchant cabinet. Depending on the bank connection, a late payment may instead leave the status unchanged, with no callback, while the transaction is still recorded: compare the merchant cabinet with your orders regularly.
- `SUCCESS` is final. Callbacks can arrive out of order: never move an order away from `SUCCESS` because of a later `EXPIRED`, `FAILED` or `DECLINED`.
- **Delivery:** any 2xx answer ends it. A non-2xx answer, a network error or no answer within 60 s is retried, up to 9 attempts in total. The gaps are 30 s, 2 min, 10 min, 30 min, 2 h, 6 h, 12 h and 24 h, about 45 h end to end. After the 9th failure miaPOS stops, and the payment is left for manual review on its side.
- **Every retry carries the same bytes and the same signature** as the first attempt. Treat a repeat as a duplicate, not as a new event.
- Retries do not replace polling: `GET /payment/{paymentId}` stays the source of truth.
- Fields that are null are omitted.
- How to verify the signature: `references/shared/verify-miapos-callback.md`.

## Errors

Errors come as `{"errorCode":"…","errorMessage":"…"}`. Branch on the HTTP status and `errorCode`. Show `errorMessage`, but never parse it: its text can change.

| HTTP | `errorCode` | When | What to do |
|---|---|---|---|
| 400 | `1` | a field is missing or wrong, the terminal cannot take the payment, an unknown `paymentId` (samples below) | fix the request; repeating it unchanged does not help |
| 400 | `4` | the merchant is not activated by the bank yet, on `/token` and `/pay` (December 2026 release) | stop: a retry does not help, the merchant contacts its bank |
| 401 | `2` | wrong `merchantId` or `secretKey`, or a rejected refresh token, on `/token` and `/token/refresh` | check the credentials |
| 429 | `3` | too many token requests | wait the seconds in `Retry-After`; cache the token |
| 422 | `5` | the `Idempotency-Key` was already used with a different request (December 2026 release) | nothing was created: send the changed request with a new key |
| 409 | `6` | another request for this order or key is still being processed (December 2026 release) | nothing was created: repeat the same request a few seconds later, with the same key |
| 500 | `0` | server error, also a body that is not valid JSON, `size` over 100, an amount over 99999999.99 | retry later |

Samples, all with `errorCode` `"1"` except the last row. From the December 2026 release `errorCode` `"1"` also comes for a `;` in `orderId` and for a `currency` that is not an upper-case ISO 4217 letter code.

| Situation | errorMessage (sample) |
|---|---|
| missing field | `Field 'terminalId' with value 'null' failed validation, reason - terminalId is required.` |
| unknown terminal | `Pos terminal with id: [X] not found` |
| amount ≤ 0 | `Field 'amount' with value '0' failed validation, reason - must be greater than 0.` |
| wrong terminal type | `The terminal type must be [rtp] when the payment type is [RTP]. Current terminal type: [ecomm].` |
| unknown paymentId | `Ecomm payment info not found with payment id [...]` (400, not 404) |
| missing or expired token | HTTP 401, empty body. Get a new token and retry once |

Typical latency is 200–500 ms. Use a 30–60 s client timeout.
