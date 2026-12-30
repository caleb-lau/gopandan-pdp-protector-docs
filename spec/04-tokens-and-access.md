# 4. Tokens and access rules

## Tokens

All tokens are random, with at least 128 bits of randomness, and contain no information. A prefix shows the type, so that a misplaced one can be recognised.

| Token | Prefix | Held by | Lifetime | Release |
| --- | --- | --- | --- | --- |
| **Customer token** (the "local token" in the concept) | `cus_` | One platform | Until access or the order ends | 1 |
| **Checkout secret** | `chk_` | One browser session | 60 minutes, one checkout | 1 |
| **Delivery ID** | `dlv_` | One shop | Until the delivery is closed | 1 |
| **Portal token** | `ptl_` | One session on one device | 5 minutes | 2 |
| **Transfer token** | `trf_` | One named receiver | 24 hours, one use | 2 |
| **Label token** | `lbl_` | One named delivery company | Until delivered, at most 30 days | 2 |

- A **customer token** or **delivery ID** is an identifier, not a password. It works only when the platform it was issued to is also signed in.
- **Checkout, portal, transfer and label tokens** are stored only as hashes. A copy of the database does not reveal usable ones.
- A one-time checkout creates a new customer token each time. The shop cannot tell that two one-time orders came from the same person, except through a fraud signal.
- Tokens can be replaced in bulk. The shop receives a file matching old to new, and old ones stop working after an agreed overlap. After a breach there is no overlap.

## Who is calling

| Caller | How they prove it |
| --- | --- |
| Shop or courier system | OAuth 2.0 client credentials with a signed key (`private_key_jwt`, RFC 7523). Access lasts 5 minutes. No shared passwords |
| Any call that returns personal data (Release 2) | As above, plus access tied to the caller's key, using DPoP (RFC 9449) or mutual TLS (RFC 8705) |
| Shop staff, support and operators | Single sign-on with a passkey or hardware key. SMS codes are not accepted |
| Customer with an account | Passkey. Otherwise a code sent to a confirmed contact |
| One-time customer | Checkout secret. Later, the order reference plus a code sent to the contact they gave |

### What a browser can and cannot prove (SD-1)

The concept relies on a secure enclave to tie data to one device. In practice:

- A mobile app can create a key in the phone's secure hardware and prove it. This is Release 2.
- A browser passkey proves who the customer is, but passkeys are often copied between a person's own devices. It does not prove a single device.
- Other browser keys can be marked "not exportable", but there is no proof that hardware protects them.

| Where | What is shown in Release 1 | In Release 2 |
| --- | --- | --- |
| Inside a shop's page | Masked details only | Masked, or full details shown in the app |
| PDP website, signed in | Full details, after a fresh passkey or code check | The same |
| PDP app | Not available | Full details, with a hardware key |

## Access rules

Every request is refused unless a rule allows it. Core decides, and the Vault checks again independently before releasing anything.

| Check | Question |
| --- | --- |
| 1. Caller | Is the platform signed in, active and not suspended? |
| 2. Holder | Was this token issued to this caller? |
| 3. Tier and permission | May this platform do this at all? |
| 4. Purpose | Is there a live reason, such as a confirmed delivery? |
| 5. Fields | Are only the fields for that purpose requested? |
| 6. Time | Is it within the allowed period? |
| 7. Limits | Is the caller within its normal volume? |
| 8. Person (Release 2) | Which staff member or courier is asking, and on which route? |

A refusal gives the platform a general reason only. It never says whether a person exists, has an account or uses another platform (A35).

### Permissions

| Permission | Tier | Allows | Release |
| --- | --- | --- | --- |
| `checkout:write` | Basic | Create checkout sessions | 1 |
| `deliveries:read`, `deliveries:write` | Basic | Book, cancel, track, return | 1 |
| `messages:send` | Basic | Send approved templates | 1 |
| `invoices:send` | Basic | Send completed invoices | 1 |
| `verifications:write` | Basic | Ask for a support check | 1 |
| `signals:read` | Basic | Fraud signal | 1 |
| `transfers:exchange` | High | Exchange a transfer token | 2 |
| `lookups:area` | High | Delivery area for pricing | 2 |
| `lookups:address` | High | Name and address, with a label token | 2 |
| `broadcasts:send` | Basic, plus marketing approval | Marketing | 3 |

**No Release 1 permission returns personal data to a shop.** The Standard tier exists for shops with small-scale lookups, which start in Release 2.

### Fields by purpose

| Purpose | Fields released | To |
| --- | --- | --- |
| Price a delivery | Postal area | Courier |
| Deliver | Name, address, phone if required | Courier |
| Send a message | Email or phone, placeholders used in the template | Messaging provider |
| Invoice or receipt | Email. Name and address only if required | Email provider |
| Support check | None. Result only | Shop |
| Customer's own view | All their own fields | Customer |

## Risk check at checkout

Before accepting a one-time order without an email or phone check, the PDP platform rates it.

| Signal | Example |
| --- | --- |
| Repeats | Same contact or address used many times at this shop today |
| Speed | Form completed faster than a person could type |
| Address | Cannot be matched to a real address |
| Network | Known source of automated traffic |
| Value | Order above a limit set by the shop |

- **Low:** no check.
- **Medium:** the customer enters a code sent to their email or phone.
- **High:** the code is required, and the shop receives a warning.

The shop sees `low`, `medium` or `high` with general reasons, such as `repeat_address`. Only the same shop's orders are used (SD-8). A high rating never rejects an order by itself; the shop decides.

## Support check in Release 1

1. The agent finds the order and presses "check customer". Core creates a check lasting 10 minutes.
2. The customer receives a code by email or SMS. The message names the shop, and says never to read the code to anyone.
3. The customer enters the code on the PDP website, with the order reference.
4. The agent sees "verified" or "not verified".

Five wrong codes end the check. A shop can start at most three checks for one customer in an hour. Entering the code by phone keypad comes in Release 2.
