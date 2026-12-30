# 1. Requirements

## Scope of Release 1

**In:** 3 to 5 independent shops in Singapore, one courier, deliveries within Singapore, prices in Singapore dollars.

**Out:** mobile app, connected delivery companies, QR labels, marketing broadcasts, identity checks above level 1, call centre phone integration, overseas delivery, and all banking and healthcare use.

## Users

| User | Uses |
| --- | --- |
| Customer | Checkout form in the shop's page, and the PDP website |
| Shop system | Platform API and webhooks, usually through a plug-in |
| Shop staff | Shop console: settings, templates, support checks, lookup records |
| PDP support agent | Support console, for one verified customer at a time |
| PDP operator | Monitoring and deployment, with no personal data |

## Functional requirements

### Checkout and delivery

| ID | Requirement | Release | From |
| --- | --- | --- | --- |
| FR-1 | A customer must be able to check out by typing their details into a form that the shop's page and servers cannot read. No account or app is needed. | 1 | UC-20, R4 |
| FR-2 | The form must take no more fields or steps than the shop's previous guest checkout. | 1 | UC-20 |
| FR-3 | An email or phone check must be asked for only when the order is rated risky. | 1 | A40 |
| FR-4 | The shop must receive a customer token, delivery options and prices, but no name, address or contact details. | 1 | UC-1 |
| FR-5 | The customer must confirm the delivery with the PDP platform. A courier can be booked only for a confirmed delivery. | 1 | R3, A39 |
| FR-6 | The address used must be the one confirmed at checkout, even if the saved address changes later. | 1 | A31 |
| FR-7 | A customer must be able to correct the address before dispatch if the delivery price does not change. | 1 | R24 |
| FR-8 | The PDP platform must book, cancel and track deliveries with the courier, and give the shop the status. | 1 | UC-1 |
| FR-9 | A customer must be able to send an order to someone else, by typing in the recipient's details. The recipient must be told what is held. | 1 | UC-19 |
| FR-10 | A customer may ask the recipient to supply the address. The result must not reveal whether the recipient has an account. | 2 | UC-19, A35 |
| FR-11 | A shop must be able to start a return, and the customer must confirm the collection address. | 1 | UC-22 |
| FR-12 | If the PDP platform is unavailable, a shop must be able to take orders and send the locked details later. | 1 | R13 |
| FR-13 | Delivery companies must be able to exchange transfer tokens, scan label tokens and look up addresses. | 2 | UC-1 |

### Account and control

| ID | Requirement | Release | From |
| --- | --- | --- | --- |
| FR-14 | After an order, the customer must be offered an account, and may move that order's details into it. | 1 | D2 |
| FR-15 | A customer with an account must be able to check out at another shop without retyping. | 1 | UC-5 |
| FR-16 | A customer must be able to see and correct their details, see which shops have access and what was looked up, and download a copy. | 1 | UC-28 |
| FR-17 | A customer must be able to withdraw a shop's access, and restore it during the retention period. | 1 | UC-8 |
| FR-18 | A customer must be able to close the account, choosing "delete now" or "keep for a while". | 1 | UC-16, R15 |
| FR-19 | A customer must be able to recover a level 1 account through the contact they still control, after a waiting period. | 1 | UC-23, R12 |
| FR-20 | A customer must be able to check whether a message is genuine, and to lock their account. | 1 | UC-27 |
| FR-21 | A helper must be able to order for another person within set limits. | 2 | UC-17 |

### Messages, invoices and support

| ID | Requirement | Release | From |
| --- | --- | --- | --- |
| FR-22 | A shop must be able to send order messages by email or SMS, using approved templates and placeholders. | 1 | UC-3 |
| FR-23 | Customer replies by email must be relayed without revealing the customer's address, and the shop must be able to answer. | 1 | UC-3 |
| FR-24 | Message content must be discarded once sent, except messages waiting to be read on the website. | 1 | A33 |
| FR-25 | The PDP platform must complete and send invoices. The shop keeps the version with placeholders. | 1 | UC-21 |
| FR-26 | Shop staff must be able to ask for a support check and receive only "verified" or "not verified". | 1 | UC-4 |
| FR-27 | A caller without an order number must be identified through caller ID and a code. | 2 | UC-4, Q10 |
| FR-28 | Broadcasts must go only to customers who agreed, for that shop and channel. | 3 | UC-15, R17 |

### Shops and governance

| ID | Requirement | Release | From |
| --- | --- | --- | --- |
| FR-29 | A shop must be approved, sign a contract and be given an access tier before going live. | 1 | UC-18 |
| FR-30 | A shop must be able to see its own records of requests and refusals. | 1 | R1 |
| FR-31 | A shop or one of its users must be able to be suspended within 5 minutes of a decision. | 1 | R11 |
| FR-32 | A shop must be able to leave with the details of customers who agree. | 1 | UC-25, R2 |
| FR-33 | After a breach, the affected customers must be countable by shop and country within 4 hours, and contactable by the PDP platform. | 1 | UC-26, R14 |
| FR-34 | A shop must be able to ask for a fraud signal with general reasons and no personal data. | 1 | A36, SD-8 |
| FR-35 | Retention periods must be settings by country and shop, not fixed in code. | 1 | Q23 |

## Quality requirements

All targets are *proposed*.

| ID | Requirement |
| --- | --- |
| NFR-1 | Checkout and token services are available 99.9% of each month, about 43 minutes of downtime. |
| NFR-2 | After a major failure, service returns within 1 hour, with no more than 5 minutes of data lost. |
| NFR-3 | 95% of Platform API calls finish within 300 ms, and 95% of Vault reads within 500 ms, not counting courier or messaging providers. |
| NFR-4 | The checkout form is usable within 2 seconds on a mid-range phone on 4G. |
| NFR-5 | The pilot supports 5 checkouts a second, and the design can grow to 100 without being rebuilt. |
| NFR-6 | Personal data and its backups stay in Singapore. Providers that process it elsewhere are listed and approved. |
| NFR-7 | Customer screens meet WCAG 2.2 level AA, in English, Chinese, Malay and Tamil. |
| NFR-8 | Customer screens use none of the words "token", "vault", "portal" or "secure enclave". |
| NFR-9 | No personal data appears in logs, metrics, traces, error reports or test systems. |
| NFR-10 | Every service can be moved to another provider without changing the Platform API. |
| NFR-11 | An independent security test is passed before real customers are used, and yearly after that. |

## Use cases by release

| Release | Use cases |
| --- | --- |
| 1 | UC-1 (pilot version), UC-3 (order messages and replies), UC-4 (with order number), UC-5, UC-7, UC-8, UC-9, UC-16, UC-18, UC-19 (typed address), UC-20, UC-21, UC-22, UC-23 (level 1), UC-24 (new orders), UC-25, UC-26, UC-27, UC-28 |
| 2 | UC-1 (connected courier), UC-2 (full details inside a shop's page), UC-4 (caller ID), UC-6, UC-17 (delivery helper), UC-19 (ask the recipient) |
| 3 or later | UC-10 to UC-15, and the rest of UC-17 and UC-23 |
