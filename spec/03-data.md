# 3. Data

## What is stored where

### Core database: no customers' personal data

| Record | Main fields |
| --- | --- |
| `platform` | ID, name, type (`shop`, `courier`), country, tier, status |
| `platform_user` | ID, platform, role, status, sign-in credential |
| `api_client` | ID, platform, public key, permissions, status |
| `customer_token` | Token, platform, kind (`one_time`, `account`), status, created, disabled, retention end |
| `checkout_session` | ID, platform, order reference, parcel, amount, status, expiry |
| `delivery` | ID, platform, customer token, status, price, courier, tracking number, confirmed time, return end date |
| `template` | ID, platform, kind, languages, text with placeholders, approval |
| `message` | ID, platform, customer token, template, channel, status. **No content** |
| `verification` | ID, platform, customer token, result, time |
| `retention_policy` | Country, platform, data type, period, legal reason, start date |
| `webhook_endpoint` | Platform, address, secret reference, status |

`platform_user` holds shop staff's work contact details. These are personal data too. They are encrypted, visible only to that shop's administrators, and kept apart from customers' data.

**A customer token record does not say which person it belongs to.** Someone with a copy of this database cannot tell that two shops share a customer. Only the Vault holds that link (P10, Q18).

### Vault database: personal data, encrypted

| Record | Main fields |
| --- | --- |
| `person` | ID, kind (`one_time`, `account`, `recipient`), country, language, status |
| `token_link` | Customer token to person |
| `attribute` | Person, field, encrypted value, version, source, time |
| `delivery_address` | Delivery, encrypted copy of name, address and contact as confirmed |
| `contact_index` | Keyed fingerprint of email or phone, person |
| `credential` | Person, passkey public key or device key, type, created, last used |
| `consent` | Person, platform, purpose, channel, wording version, given, withdrawn |
| `verification_level` | Person, level, method, date |
| `pending_message` | Encrypted message waiting to be read, expiry |

### Key store: separate from the Vault database

| Record | Main fields |
| --- | --- |
| `person_key` | Person, data key locked by the master key, version |
| `delivery_key` | Delivery, data key locked by the master key, version |

### Audit log: separate account

Time, caller, staff member or courier, action, customer token, **names** of fields, purpose, decision, reason. Never the values.

## Fields collected in Release 1

| Field | Needed for | Required? | Shown to shop |
| --- | --- | --- | --- |
| Name | Delivery | Yes | No |
| Delivery address | Delivery | Yes | No |
| Email or phone | Order messages | One of them | No |
| Phone | Courier, if required | Depends on courier | No |
| Preferred name | Support calls (Release 2) | No | Only during a verified call |
| Marketing choice | Broadcasts (Release 3) | No, off by default | No |

National ID numbers, dates of birth, card details and biometrics are **not** collected in Release 1. The API rejects unknown fields.

## Encryption

1. Each person has their own data key, and so does each delivery's address copy. Values are encrypted with AES-256-GCM, and tied to the person or delivery, field and version so that they cannot be swapped.
2. Each data key is locked by a master key that never leaves the key management hardware.
3. Different master keys protect stored data, fingerprints and backups.
4. Master keys rotate yearly, and at once if misuse is suspected.
5. Everything is also encrypted in transit (TLS 1.3) and on disk.

**Finding a person by contact:** encrypted values cannot be searched, so the Vault stores a keyed fingerprint (HMAC-SHA-256) of each cleaned-up email and phone. Phone numbers are easy to guess, so the fingerprint is only safe while its key is. It is calculated only inside the Vault, with limits on how often.

## Retention and deletion

| Data | Deleted | Period |
| --- | --- | --- |
| Unfinished checkout | Automatically | 24 hours |
| One-time customer's details | After delivery and the return period | Return period set by the shop, up to 60 days, plus 7 days |
| Delivery address copy | As above, including for account customers | As above |
| Gift recipient's details | As above | As above |
| Account details after "delete now" | At once | Up to 24 hours to complete |
| Account details after "keep for a while" | When the last period ends | 30 days |
| Message content | Once sent, or when read or expired | At most 14 days |
| Records of lookups and requests | Own period | 2 years |
| Orders and tokens in Core | After the shop's token is disabled | 90 days, unless a law requires longer |

All periods are *proposed* and need legal advice. The customer is shown the actual date.

**How deletion works**

1. A daily job, and any "delete now" request, finds values that no active token, delivery or legal reason still needs.
2. The values are deleted from the Vault database.
3. The data key for the closed delivery is deleted, and the person's key too if nothing remains for them. Copies left in database backups can then no longer be read.
4. The audit log records that deletion happened, without the values.
5. Providers are told to delete, where their contract and system allow it.

**Backups matter here.** Deleting a key helps only if the key is not itself sitting in a long-lived backup. Vault database backups are kept for 35 days, but key store backups for only 7. A deleted person or delivery therefore becomes unreadable everywhere within 7 days. A single value that is changed or removed from an active account, such as an old address, can remain in backups for up to 35 days. Customers are told both. After any restore, deletions since the backup are applied again before the service opens.

## Delivery status

```mermaid
stateDiagram-v2
    [*] --> confirmed: Customer confirms at checkout
    [*] --> awaiting_customer: Shop starts a return
    awaiting_customer --> confirmed: Customer confirms
    awaiting_customer --> expired: No answer
    confirmed --> expired: Not booked in 7 days
    confirmed --> booked: Shop books
    confirmed --> cancelled: Shop or customer cancels
    booked --> cancelled: Before collection
    booked --> in_transit: Courier collects
    in_transit --> delivered
    in_transit --> attempt_failed: Nobody home
    attempt_failed --> in_transit: Try again
    attempt_failed --> returned: Sent back
    delivered --> closed: Return period ends
    returned --> closed
    cancelled --> closed
    expired --> closed
    closed --> [*]: Details deleted
```

A customer's return is a new delivery, linked to the first, with its own confirmation.
