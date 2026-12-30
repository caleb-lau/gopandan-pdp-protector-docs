# 6. Security

## What is being protected, in order

1. Personal data in the Vault, and the keys that open it
2. The link between a person and the shops they use
3. The ability to act as a customer, a shop or the PDP platform
4. Records that prove what happened
5. Being available

## Threats

| ID | Threat | What stops or limits it | What remains |
| --- | --- | --- | --- |
| T-1 | **Shop's database is stolen** | It holds only tokens, which work only for that shop's signed-in system. Tokens can be replaced | Orders are exposed, and may identify someone |
| T-2 | **Shop's live system is taken over** | No permission returns personal data. Deliveries need the customer's own confirmation. Messages use approved templates. Volume limits, alerts, fast suspension | The attacker can cancel orders, send approved messages, and write to customers who recently replied |
| T-3 | **Shop page shows a fake checkout form** | Registered web addresses, checks before going live, automated visits to look for changed pages, contract, customer reports | **Cannot be fully prevented.** Shops should limit scripts on checkout pages |
| T-4 | **Delivery company is taken over** (Release 2) | Label token for each parcel, named courier and route, limits, maximum lifetime, suspension of one depot or user | Addresses for that day's deliveries |
| T-5 | **Courier, email or SMS provider is breached** | Send only what is needed, short retention in contracts, replies through relay addresses | Details already sent. This is the largest exposure outside the Vault in Release 1 |
| T-6 | **Vault database is stolen** | Encrypted for each person. Keys are in another store and in hardware | Numbers and dates of records |
| T-7 | **Vault service is taken over while running** | Small code base, no internet access except to listed providers, no shell access, signed builds, alerts on unusual reads, limit on total reads a minute | The attacker could read records until stopped. **This is the most serious case** |
| T-8 | **PDP insider** | No standing access, two people for any change to keys or Vault, separate teams, recorded sessions | Several people working together |
| T-9 | **Customer account is taken over** | Passkeys, waiting period and notices on recovery, details hidden until it ends, account lock | Customers without a passkey depend on their email or phone |
| T-10 | **Guessing who has an account** | Same answer and timing either way, limits on attempts | None known |
| T-11 | **Fake messages to customers** | No links in requests, check on the website, registered SMS sender name, email signing (SPF, DKIM, DMARC) | Customers who do not check |
| T-12 | **Contact fingerprints are reversed** | The key stays in the Vault and hardware, with limited use | If that key leaks, phone numbers can be guessed |
| T-13 | **Locked packages are altered or reused** | Tied to shop and order, one use, expiry | The shop can lose or delay them |
| T-14 | **Harmful code in a software component** | Few components, fixed versions, scanning, signed builds, no third-party scripts on PDP pages | New, unknown flaws |
| T-15 | **Personal data leaks into logs** | Fields marked as sensitive in code, automatic blocking, daily scan with alerts | Mistakes until found |
| T-16 | **Records are altered to hide misuse** | Written to a separate account that cannot be changed or deleted, each linked to the one before, checked daily | None known |

## Required controls

**Keys**
- Master keys are created in hardware and cannot be exported.
- Only the Vault service can use them. Administrators can manage keys, but not use them.
- Deleting or changing a key needs two people, with a waiting period of at least 7 days for deletion.

**People**
- Nobody has everyday access to production data. Emergency access needs approval from a second person, lasts at most 1 hour, is recorded, and is reviewed the next working day.
- Support staff can open only a customer who has verified themselves, for one request. Access ends after 30 minutes or when the request closes.
- The people who can change Core cannot change the Vault alone, and the reverse.

This makes misuse difficult and visible. It does not make it impossible for the company as a whole, so public statements should say "our staff do not have access", not "we cannot access".

**Software**
- Every change is reviewed by a second person. Changes to the Vault need a security reviewer.
- Code, components, containers and infrastructure are scanned on every change. High-severity findings block a release.
- Test systems never contain real people.

**Network**
- The Vault has its own web address, with encryption ending inside the Vault zone. Personal data therefore does not pass through the content network or web firewall in readable form.
- The Vault can call only listed providers.

**Customer screens**
- A strict content security policy, no third-party scripts or analytics, and no personal data in web addresses.
- Address and contact fields are masked by default.

## Locking details in the browser

- The form uses hybrid public key encryption (HPKE, RFC 9180) with the Vault's current public key.
- The public key is part of the form's own files, which are signed at build time and served from a PDP address.
- The locked content includes the shop ID, order reference, session ID, time and a random number. The shop cannot reuse it for another order.
- Keys rotate monthly. Old private keys are kept only until the last package that could use them has expired.

## Alerts

| Alert | Example trigger *(proposed)* | First response |
| --- | --- | --- |
| Unusual refusals | More than 20 a minute from one shop | Automatic limit, then review |
| Unusual volume | Three times a shop's normal hourly level | Review within 15 minutes |
| Vault reads without a matching order | Any | Treat as an incident |
| Emergency access used | Any | Tell the security lead at once |
| Audit log check fails | Any | Treat as an incident |
| Personal data found in logs | Any | Remove and investigate |

## Before real customers

- Independent security test of the form, Core and Vault, with serious findings fixed
- Data protection impact assessment
- Legal review of roles, consent wording, retention and provider contracts
- Practice breach exercise using UC-26
- Practice restore, including reapplying deletions
