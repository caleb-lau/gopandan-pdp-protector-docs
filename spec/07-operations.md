# 7. Operations

## Environments

| Environment | Data |
| --- | --- |
| Development | Made-up people |
| Test, used by shops | Made-up people, simulated courier and messages |
| Production | Real people, in Singapore, with separate accounts for Core, Vault and audit |

## Service levels

*Proposed*, to be agreed before the pilot (R13).

| Measure | Target |
| --- | --- |
| Checkout and tokens available | 99.9% a month |
| Recovery time after a major failure | 1 hour |
| Data that could be lost | At most 5 minutes |
| Suspension takes effect | 5 minutes |
| Customer complaint answered | 1 working day |
| Shop told about a breach affecting it | Within 24 hours of confirmation |

## What happens in each failure

| Failure | Effect | Response |
| --- | --- | --- |
| Core down | No new sessions or bookings | Form switches to locked packages |
| Vault down | No prices, confirmations or messages | Form switches to locked packages. Messages wait |
| Key management down | The Vault cannot read or write | As above. No bypass exists |
| Courier down | No prices or bookings | Agreed fallback price. Bookings are retried |
| Email or SMS down | Messages delayed | Retry, then use the second channel if the customer gave one |
| One data centre zone lost | None expected | Automatic switch |
| Whole region lost | Service stops | Restore in a second Singapore location or provider. A plan is needed before Release 2 |

Release 1 runs in one region of one provider, as the pilot allows. A failure of the whole region could take longer than the 1-hour target, and shops must be told this.

## Monitoring

- Checkout: started, completed, abandoned at each step, time taken
- Checks asked for, passed and failed
- Bookings, failures and delivery time by courier
- Messages sent, failed and reported as suspicious
- Refusals by reason
- Deletions due, done and late
- Cost of each order, split into courier, messages and hosting (R27)

None of these contains personal data. Checkout results are compared with the shop's earlier checkout, because a fall of more than about 2% is one of the pilot's stop conditions.

## Support

| Problem | Who handles it |
| --- | --- |
| Order, product, refund, late parcel | Shop |
| Personal data, account, suspicious message | PDP support |
| Unsure | PDP support takes it, and passes it to the shop without asking the customer to start again |

PDP support is reached by phone and web. The page also names the regulator.

## Onboarding a shop in Release 1

Done by staff, not automated:

1. Check that the business is real, and who may sign for it.
2. Agree the contract, purpose, return period, country and tier.
3. Register web addresses and the public key.
4. Approve message templates.
5. Run the test checklist: checkout, outage mode, webhook signature, return, support check.
6. Switch on for a small share of orders, then increase.

## Breach steps

Follows UC-26. The clock starts at the earliest time anyone suspected a breach.

| By | Action |
| --- | --- |
| 1 hour | Name a lead, limit the damage, protect the records |
| 4 hours | Count the people affected by shop and country (FR-33) |
| 24 hours | Tell affected shops. Assess harm. Get legal advice |
| 72 hours | Notify regulators where required. Aim to be earlier |
| Without delay, and within 7 days | Tell affected people where required |

These are internal targets. A lawyer confirms the legal deadlines for each country.

## A shop leaves (UC-25)

1. Notice of 90 days *(proposed)*. Service continues.
2. Customers are asked whether their details may go to the shop or its new provider.
3. Details for those who agree are sent as an encrypted file, once, to a named person.
4. Tokens are disabled when open orders and returns finish.

## The PDP platform closes

- An independent party holds the restore instructions and enough funding to run the export and deletion.
- This is tested yearly from Release 2. Before the pilot, a written plan and a named party are enough.

## Routine jobs

| Job | How often |
| --- | --- |
| Delete data that is due, and report anything late | Daily |
| Check the audit log has not been altered | Daily |
| Scan logs for personal data | Daily |
| Test a restore, including reapplying deletions | Every 3 months |
| Review who has access | Every 3 months |
| Rotate the browser locking key | Monthly |
