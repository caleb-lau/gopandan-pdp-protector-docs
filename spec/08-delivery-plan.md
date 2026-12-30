# 8. Delivery plan

## Order of work

Each step ends with something that can be shown and tested.

| Step | Build | Done when |
| --- | --- | --- |
| **0. Prove demand** | Shop interviews (D4), courier choice, legal review started | At least 3 shops commit to a paid pilot, and a courier meets the conditions below |
| **1. Foundation** | Accounts, networks, keys, audit log, Core and Vault skeletons | A made-up person can be stored, read and deleted, and every action is recorded |
| **2. Checkout** | Form, sessions, tokens, address entry, confirmation | A test shop completes an order and receives no personal data |
| **3. Delivery** | Courier prices, booking, tracking, cancelling, returns | A real parcel is delivered to a team member |
| **4. Messages and support** | Templates, email, SMS, replies, invoices, support checks | All order messages work with placeholders |
| **5. Customer control** | Website, account, access list, withdraw, close, copy, recovery, "is this genuine?" | A customer can do everything in UC-8, UC-16, UC-27 and UC-28 |
| **6. Resilience** | Locked packages, alerts, restore, suspension, breach count | An outage exercise loses no orders |
| **7. Readiness** | Security test, impact assessment, legal sign-off, first shop plug-in | Every acceptance test below passes |
| **8. Pilot** | One shop, a small share of orders, then more shops | Results are compared with the stop conditions |

Step 0 can run alongside step 1. Steps 2 onwards cost much more, so they should not start until step 0 has passed.

## Choosing the pilot courier

| Condition | Importance |
| --- | --- |
| Prices and bookings can be made by API | Required |
| Prices by postal area, without the full address | Required |
| Delivers across Singapore, with tracking updates | Required |
| Tracking page does not show the address to anyone with the number | Required, or the shop is not given the number |
| Contract limits use and storage of personal data | Required |
| **Prints the label at collection or drop-off** | Strongly preferred (SD-2) |
| Does not need the customer's phone number | Preferred (SD-7) |
| Willing to try QR labels in Release 2 | Preferred |

Which Singapore couriers meet these has not been checked.

## Acceptance tests

| ID | Test | Covers |
| --- | --- | --- |
| AT-1 | Complete a one-time order. Search the shop's page, network traffic, servers, database and logs for the test person's details. None are found. | FR-1, FR-4 |
| AT-2 | Copy the Core database. No customer's personal data is found, and two shops' tokens for one person cannot be matched. | P10, NFR-9 |
| AT-3 | Copy the Vault database without the key store. No personal value can be read. | T-6 |
| AT-4 | Use shop A's token while signed in as shop B. It is refused and recorded, with the same answer as for a made-up token. | T-1, A35 |
| AT-5 | As a hacked shop, try to book a delivery the customer did not confirm. It is refused. | FR-5, T-2 |
| AT-6 | Change the saved address after confirming. The parcel goes to the confirmed address. | FR-6 |
| AT-7 | Turn off Core and Vault, take 50 orders, turn them back on. All 50 are processed once. | FR-12 |
| AT-8 | Change a locked package, reuse it, and send it from another shop. All are refused. | T-13 |
| AT-9 | Choose "delete now". The details are gone within 24 hours, and restoring the oldest allowed backup does not bring them back. | FR-18 |
| AT-10 | Finish the return period on a one-time order. The details are deleted on the date shown to the customer. | UC-20 |
| AT-11 | Suspend a shop. Its calls are refused within 5 minutes, and booked parcels still arrive. | FR-31 |
| AT-12 | Given a list of stolen tokens, count the people affected by shop and country within 4 hours. | FR-33 |
| AT-13 | An operator tries to view a customer without emergency access. It is impossible, and the attempt is recorded. | T-8 |
| AT-14 | Recover an account using a hijacked phone number. Details stay hidden, notices are sent, and the owner can stop it. | FR-19 |
| AT-15 | Enter emails with and without accounts. The answers and timing do not differ noticeably. | T-10 |
| AT-16 | Send personal data through the Platform API in a wrong field. It is refused and not logged. | NFR-9 |
| AT-17 | Complete a checkout with a screen reader and by keyboard only, in all four languages. | NFR-7 |
| AT-18 | Checkout on a five-year-old laptop and a low-cost phone, with no app. Both work. | R5 |
| AT-19 | Alter one entry in a copy of the audit log. The daily check finds it. | T-16 |
| AT-20 | Withdraw a shop's access. Its messages are refused, and other shops are unaffected. | FR-17 |

## Needed from others

| Needed | From | Before |
| --- | --- | --- |
| Agreement on SD-1, SD-2, SD-5 and SD-7 | You | Step 1 |
| Product name and web address | You | Step 2 |
| Which store platform the first shops use | Interviews | Step 2 |
| Service targets, periods and limits marked *proposed* | You, with legal advice | Step 6 |
| Legal roles, consent wording, retention, contracts | Lawyer | Step 7 |
| Data protection officer | You | Step 7 |
| Independent security tester | You | Step 7 |

**Check early:** some store platforms may insist on storing the customer's name and address in their own order record. If the chosen one does, FR-4 cannot be met there, and the pilot needs a shop on a different or self-hosted platform.

## Not specified yet

Release 2 is outlined, and needs its own detail: the app, call relay, courier integration and delivery helper. Release 3 depends on what the pilot shows, and on legal advice for banking.
