# 5. APIs

| API | Used by | Defined in |
| --- | --- | --- |
| **Platform API** | Shop systems, and couriers from Release 2 | [`openapi.yaml`](openapi.yaml) |
| **Webhooks** | Sent to shop systems | Below, and `openapi.yaml` |
| **Checkout script** | The shop's web page | Below |
| **Customer API** | The checkout form and the PDP website only | Below |
| **Vault API** | Core only, never public | Below |

## Rules for the Platform API

- **Format:** JSON over HTTPS, at `/v1`. Changes that would break a shop need a new version, with at least 6 months' notice.
- **No personal data in either direction.** Unknown fields are rejected. Free-text values are checked for things that look like emails, phone numbers and NRIC numbers, and refused with `personal_data_not_allowed`. This catches accidents, not determined misuse.
- **Safe repeats:** every `POST` needs an `Idempotency-Key`. Repeating it within 24 hours returns the first result.
- **Errors:** the standard problem format (RFC 9457), with a stable `code` and a `request_id`.
- **Lists:** in pages, using a cursor.
- **Limits:** 20 requests a second for each shop *(proposed)*. Over the limit returns `429` with `Retry-After`.
- **Test mode:** a separate environment with made-up people only.

## Platform API summary

| Call | Does | Release |
| --- | --- | --- |
| `POST /checkout-sessions` | Start a checkout | 1 |
| `GET /checkout-sessions/{id}` | See its status and result | 1 |
| `POST /sealed-orders` | Send a locked package taken during an outage | 1 |
| `GET /deliveries/{id}` | See a delivery | 1 |
| `POST /deliveries/{id}/book` | Book the courier | 1 |
| `POST /deliveries/{id}/cancel` | Cancel | 1 |
| `POST /deliveries/{id}/returns` | Start a return | 1 |
| `GET /deliveries/{id}/signal` | Fraud signal | 1 |
| `POST /messages` | Send an approved message | 1 |
| `GET /messages/{id}` | See its status | 1 |
| `POST /messages/{id}/replies` | Answer a customer's reply | 1 |
| `POST /invoices` | Complete and send an invoice, receipt or credit note | 1 |
| `POST /verifications` | Start a support check | 1 |
| `GET /verifications/{id}` | See the result | 1 |
| `GET /customers/{token}` | See whether a token is active | 1 |
| `GET /access-records` | The shop's own requests and refusals | 1 |
| `POST /transfers` | Create a transfer token for a delivery company | 2 |
| `POST /transfers/exchange` | Exchange it | 2 |
| `POST /deliveries/{id}/label` | Create a label token | 2 |
| `POST /lookups` | Look up permitted fields | 2 |

## Webhooks

| Event | Sent when |
| --- | --- |
| `checkout.completed` | The customer confirmed. Includes customer token, delivery ID and price |
| `checkout.expired` | Not completed in time |
| `delivery.updated` | Any status change |
| `delivery.address_corrected` | The customer corrected the address. The address is not included |
| `message.updated` | Sent, failed or refused |
| `message.reply_received` | A customer replied. Contains the text after obvious contact details are removed |
| `verification.completed` | Support check finished |
| `customer.token_disabled` | Access withdrawn, account closed or order period ended |
| `customer.token_replaced` | Token changed |
| `platform.notice` | Suspension, breach or maintenance |

- Each is signed with HMAC-SHA-256 over the ID, time and body. Shops must check the signature and refuse anything older than 5 minutes.
- Failed deliveries are retried for 72 hours with growing gaps. Shops must ignore repeats by ID, and must not rely on order.

Replies are sent straight from the Vault zone, so their text never reaches Core. A reply that a customer writes may still contain personal details that the filter misses. The shop is told to treat replies as personal data.

A shop can answer in free text, but only to a message the customer has replied to, and within 14 days. The answer is checked for personal data and for requests for codes or passwords, then discarded once sent.

## Checkout script

```html
<div id="pdp-checkout"></div>
<script src="https://js.pdp.example/v1/checkout.js"></script>
<script>
  const checkout = PdpCheckout.mount('#pdp-checkout', {
    clientSecret: 'chk_...',          // from POST /checkout-sessions
    locale: 'en',
    onPrice: ({ amount, currency }) => updateTotal(amount, currency),
    onConfirmed: ({ sessionId }) => showPayment(sessionId),
    onSealed: ({ sealedOrder }) => saveForLater(sealedOrder) // during an outage
  });
</script>
```

- The script only creates a frame. The frame comes from a PDP address, so browser rules stop the shop's page from reading it.
- The frame can be shown only on web addresses registered by the shop.
- Messages to the shop's page contain only status, price, session ID and locked packages.
- `onConfirmed` is a hint for the page. The shop's server must rely on the webhook or `GET /checkout-sessions/{id}`.
- `pdp.example` is a placeholder until a name is chosen.

**What this does not prevent:** a dishonest or hacked shop page could show a fake form of its own. See [T-3](06-security.md#threats).

## Customer API

Used only by PDP screens, and not offered to others.

| Area | Calls |
| --- | --- |
| Checkout | Send locked details, choose delivery, confirm, correct address |
| Sign-in | Passkey, code, recover, lock account |
| My details | View, change, download a copy |
| Shops | List access, withdraw, restore, consent choices |
| Orders | List deliveries, confirm a return, enter a support code |
| Messages | Read, reply, check if genuine, report |
| Close account | Delete now, or keep for a while |

Address entry offers suggestions from the Singapore postal code. The lookup runs in the Vault zone against a stored copy of the postal data, so that no outside company sees what customers type.

## Vault API

Internal, and reachable only from Core over mutual TLS. Core signs each access decision, and the Vault checks it before acting.

| Call | Returns to Core |
| --- | --- |
| Link or unlink a customer token | Done |
| Price a delivery | Price and options |
| Book, cancel or return a delivery | Status and tracking number |
| Send a message or invoice | Status |
| Start or check a code | Result |
| Rate an order's risk | Rating and general reasons |
| Count people affected by a breach | Numbers by shop and country |
| Delete | Done |

**No Vault call returns personal data to Core.** In Release 2, lookups by connected couriers go directly to the Vault, carrying Core's signed decision, so this remains true.
