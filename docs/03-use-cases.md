# 3. Use cases

UC-1 to UC-9 apply to any sector, though each is told through one example. UC-10 to UC-13 cover needs specific to banking, healthcare and membership. UC-14 to UC-18 again apply to any sector. UC-19 to UC-22 complete the e-commerce flow, and UC-23 to UC-28 apply to any sector.

"Customer" means the individual concerned: a bank customer, patient, member or shopper.

| ID | Use case | Source |
| --- | --- | --- |
| [UC-1](#uc-1-deliver-an-order) | Deliver an order (handing a task to another platform) | Brief |
| [UC-2](#uc-2-reveal-personal-data-on-a-portal) | Reveal personal data on a portal | Brief |
| [UC-3](#uc-3-send-a-message-to-a-customer) | Send a message to a customer | Brief |
| [UC-4](#uc-4-identify-a-customer-who-calls-support) | Identify a customer who calls support | Brief |
| [UC-5](#uc-5-provide-personal-data-for-the-first-time) | Provide personal data for the first time | Derived |
| [UC-6](#uc-6-courier-contacts-the-customer) | Courier contacts the customer | Derived |
| [UC-7](#uc-7-customer-changes-their-details) | Customer changes their details | Derived |
| [UC-8](#uc-8-customer-withdraws-access) | Customer withdraws access | Derived |
| [UC-9](#uc-9-a-platforms-tokens-are-stolen) | A platform's tokens are stolen | Derived |
| [UC-10](#uc-10-open-a-bank-account) | Open a bank account | Derived, banking |
| [UC-11](#uc-11-refer-a-patient-to-another-provider) | Refer a patient to another provider | Derived, healthcare |
| [UC-12](#uc-12-identify-a-patient-at-a-hospital) | Identify a patient at a hospital | Derived, healthcare |
| [UC-13](#uc-13-check-in-a-member) | Check in a member | Derived, membership |
| [UC-14](#uc-14-meet-a-platforms-verification-requirement) | Meet a platform's verification requirement | Review feedback |
| [UC-15](#uc-15-send-a-broadcast-to-a-customer-segment) | Send a broadcast to a customer segment | Review feedback |
| [UC-16](#uc-16-close-and-reopen-an-account) | Close and reopen an account | Review feedback |
| [UC-17](#uc-17-act-for-someone-else) | Act for someone else | Review feedback |
| [UC-18](#uc-18-onboard-a-platform) | Onboard a platform | Review feedback |
| [UC-19](#uc-19-send-an-order-to-someone-else) | Send an order to someone else | Review feedback |
| [UC-20](#uc-20-check-out-without-an-account) | Check out without an account | Review feedback |
| [UC-21](#uc-21-pay-and-receive-an-invoice) | Pay and receive an invoice | Review feedback |
| [UC-22](#uc-22-return-a-parcel) | Return a parcel | Review feedback |
| [UC-23](#uc-23-recover-an-account) | Recover an account | Review feedback |
| [UC-24](#uc-24-move-existing-customers-to-tokens) | Move existing customers to tokens | Review feedback |
| [UC-25](#uc-25-a-platform-leaves-or-the-pdp-platform-closes) | A platform leaves, or the PDP platform closes | Role review |
| [UC-26](#uc-26-respond-to-a-breach) | Respond to a breach | Role review |
| [UC-27](#uc-27-check-a-suspicious-message) | Check a suspicious message | Role review |
| [UC-28](#uc-28-get-a-copy-of-personal-data) | Get a copy of personal data | Role review |

*Brief* means the scenario was in the project description. *Derived* means it was added because the concept seems to need it; confirm whether each belongs in scope. *Review feedback* means it came from answers to the open questions. *Role review* means it came from the [review findings](06-review-findings.md).

---

## UC-1: Deliver an order

**Goal:** A parcel reaches the customer without the shop knowing the address, or the delivery platform keeping it beyond the day of delivery.

**Also applies to:** a bank sending a card, or a pharmacy sending medicine.

**Before:** The shop holds its local token for the customer. The delivery platform has lookup rights for delivery details.

**Checkout: confirm the address and the charge**

```mermaid
sequenceDiagram
    participant C as Customer's device
    participant S as Shop
    participant PDP as PDP platform
    participant D as Delivery platform
    S-->>C: Checkout page with portal token
    C->>PDP: Look up address (portal token, proof from secure enclave)
    PDP-->>C: Address, shown only on this device
    S->>PDP: Request transfer token for Delivery platform
    PDP-->>S: Transfer token
    S->>D: Ask for delivery charge (transfer token, parcel size)
    D->>PDP: Exchange transfer token
    PDP-->>D: Delivery platform's local token
    D->>PDP: Look up delivery area
    PDP-->>D: Delivery area
    D-->>S: Delivery charge, no address
    S-->>C: Show charge
    C->>S: Confirm order
    C->>PDP: Confirm this delivery and address
```

**Delivery: label, scan and deliver**

```mermaid
sequenceDiagram
    participant S as Shop
    participant PDP as PDP platform
    participant D as Delivery platform
    participant C as Courier
    S->>PDP: Request label token for Delivery platform
    PDP->>PDP: Check customer confirmed this delivery
    PDP-->>S: Label token
    S->>S: Print label with QR code only
    S->>D: Hand over parcel
    D->>D: Scan QR code
    D->>PDP: Look up delivery details (label token)
    PDP-->>D: Name and address, no contact details
    D-->>C: Show details, do not store
    C->>D: Mark as delivered
    D->>PDP: Delivery complete, end label token
    D->>S: Delivery status, no personal data
```

**After:** The shop knows the parcel arrived. The delivery platform keeps its job record and local token, but no address.

**In the pilot, couriers are not connected.** The PDP platform books the courier through its existing system and the courier prints a normal label at collection or drop-off. The address is then on the parcel, where staff may see it, but not in the shop's systems. If the shop has to print the label itself, the address does reach its computer and printer, and it must not claim otherwise. The courier is treated as a [recipient that is not connected](01-overview.md#recipients-that-are-not-connected).

**Notes**
- The customer confirms the delivery directly with the PDP platform, in the same step as the order. A hacked shop therefore cannot obtain labels for people who ordered nothing **(A39)**.
- To contact the customer, the courier uses UC-6.
- The delivery platform uses only the delivery area to work out the charge, and looks up the full address once the order is confirmed **(A24)**.
- If the shop asks several delivery companies for a price, those not chosen lose access, and their tokens are disabled **(A34)**.
- The label shows no name or address. Anyone else who scans it learns nothing.
- Sorting and route planning look up the address when needed and discard it.
- The tokens for a delivery point to the address confirmed at checkout. Changing the address in the PDP account does not redirect the parcel **(A31)**.

**Exceptions**
- *Another platform presents the transfer token or label token:* it is refused.
- *The delivery platform looks up the address after completion:* refused, once access has ended **(A7)**.
- *Nobody is home:* the label token stays active for another attempt. It ends when the parcel is delivered or sent back to the shop.
- *The QR code is damaged:* a printed parcel number lets the delivery platform find the job and its token.
- *The parcel crosses a border:* customs may require a name and address on paper (see [recipients that are not connected](01-overview.md#recipients-that-are-not-connected)).
- *The PDP platform or the courier's connection is unavailable:* the courier uses the day's addresses, loaded in advance and deleted at the end of the day **(A30)**.
- *The customer spots a mistake before dispatch:* they can correct the address with the PDP platform if the charge stays the same.
- *The customer wants a different address and the charge would change, or the parcel has left:* the order is not redirected. The customer updates the address, cancels the order if the shop still allows it, and orders again.

---

## UC-2: Reveal personal data on a portal

**Goal:** A customer using a portal sees their own personal data on screen without the portal's backend receiving it.

**Example:** A customer checks the delivery address on their order in the shop's portal. The same flow serves a patient portal or online banking.

**Before:** The customer is signed in to the portal on their own device, and its browser or app has an identity protected by a secure enclave that the PDP platform recognises.

```mermaid
sequenceDiagram
    participant B as Browser
    participant P as Portal backend
    participant PDP as PDP platform
    B->>P: Open page
    P->>PDP: Request portal token for this browser
    PDP-->>P: Portal token
    P-->>B: Page with portal token, no personal data
    B->>PDP: Look up (portal token, proof from secure enclave)
    PDP->>PDP: Check token, browser and permitted fields
    PDP-->>B: Requested personal data
    B->>B: Display
```

**After:** The data has been shown in that browser only. The portal backend never held it.

**Exceptions**
- *The token is used in another browser:* refused.
- *The device has no secure enclave:* the portal shows a masked version, such as "Home, ending 123", so the customer can still order. To see it in full, it shows a QR code, which the customer scans with the PDP app on a phone that has one. The data is shown on the phone **(A23)**.
- *Platform staff open the same page:* no personal data is shown. Staff who need to act for the customer use UC-3, UC-4 or UC-6.

---

## UC-3: Send a message to a customer

**Goal:** A platform contacts a customer without knowing their email address or phone number.

**Examples:** A shop sends an order confirmation, a bank a payment alert, a hospital an appointment reminder, a club a renewal notice.

```mermaid
sequenceDiagram
    participant S as Connected platform
    participant PDP as PDP platform
    participant C as Customer
    S->>PDP: Send message (platform's local token, content)
    PDP->>PDP: Check platform may send this type of message
    PDP->>PDP: Find contact details, fill in placeholders
    PDP->>C: Deliver message
    PDP-->>S: Status, no contact details
```

**Personal details in the text:** The platform writes placeholders, such as "Dear $given_name". The PDP platform fills them in just before sending, so the platform never handles the real values.

**After:** The customer has the message. The platform knows only whether it was sent.

**Exceptions**
- *The customer has opted out of this type of message:* it is not sent **(A8)**.
- *Delivery fails:* the platform is told it failed, without seeing the address.

**Kinds of message**

| Kind | Example | Rule |
| --- | --- | --- |
| Transactional | "Your order has shipped" | Template approved in advance |
| Alert | "Unusual payment on your account" | Template approved in advance, sent with priority |
| Conversation | Customer asks the shop about a refund | Free text both ways, relayed by the PDP platform |
| Marketing | "20% off this weekend" | Template, only to customers who agreed (UC-15) |

**Replies:** The PDP platform relays them, so the customer's email address and phone number stay hidden.

**Protection against scams**
- Requests to verify, supply an address or move an account also appear in the PDP app or website, with the company's name and the reason. The message says "open the app" and has no link.
- A short public list says what the PDP platform will never ask for.
- Conversations are checked for requests for passwords, codes or personal details. A shop's right to send them can be suspended quickly.

**Safety and legal messages:** A shop can still reach a customer about a product recall or legal claim after access is withdrawn, for as long as contact details are held.

---

## UC-4: Identify a customer who calls support

**Goal:** A support agent knows they are speaking to the right customer without asking for, or seeing, personal data.

**Example:** A customer calls a shop about a late order and gives the order number. For a bank or hospital, it could be a case or appointment number.

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Support agent
    participant PDP as PDP platform
    C->>A: Calls, gives reference number
    A->>A: Find record and platform's local token
    A->>PDP: Verify this customer (local token)
    PDP->>C: Send OTP or identity challenge
    C->>PDP: Complete OTP or identity challenge
    PDP->>PDP: Verify customer's identity
    PDP-->>A: Verified or not verified
    A->>C: Continue with the request
```

**After:** The agent has a yes-or-no result. The OTP, challenge answers and contact details stay with the PDP platform. The customer's identity is verified by the PDP platform **(A9)**.

**Exceptions**
- *Verification fails:* the agent does not discuss the account. Repeated failures are limited and recorded.
- *The customer has no reference number:* they are identified from their phone number, as described below.
- *The customer has lost access to their phone or email:* the PDP platform needs another way to verify them.

**Variation: no reference number**

```mermaid
sequenceDiagram
    participant C as Customer
    participant P as Platform phone system
    participant PDP as PDP platform
    participant A as Support agent
    C->>P: Calls support
    P->>PDP: Forward call with caller ID
    PDP->>PDP: Find profile by phone number
    PDP->>C: Send OTP to registered contact
    C->>PDP: Enter OTP
    PDP->>PDP: Verify customer's identity
    PDP-->>P: Return call with platform's local token and preferred name
    P->>A: Connect verified customer
    A->>C: Greet by preferred name
```

- **Caller ID only suggests who is calling.** It can be faked, so nothing is returned until the OTP or identity challenge succeeds.
- **An ID number is never used to verify a caller.**
- **The customer enters the OTP on their keypad or in the PDP app,** never by telling the agent.
- **The preferred name is the only personal detail shared.** The customer chooses it, and it is shown for the call but not stored **(A26)**.
- **The platform's phone system does not keep the caller's number (A27).**
- *Caller ID is hidden or not recognised:* the customer verifies through the PDP app, or gives their phone number to the PDP platform's automated step.
- *Verification fails, or the caller is not a customer of this platform:* the platform is told only that the caller could not be verified. Otherwise it could learn who has a PDP account.

---

## UC-5: Provide personal data for the first time

**Derived.** The other use cases assume the data is already in the vault.

**Goal:** A customer supplies their details without the connected platform receiving them. The example is a shop; registering as a patient or member works the same way.

This is for customers who want an account. The default for a first purchase is one-time checkout (UC-20).

**Main flow (A10)**
1. The customer chooses to create their shop account with the PDP platform, much like "Sign in with Google".
2. The shop hands them over to the PDP platform.
3. The customer signs in to their PDP account, or creates one and verifies their email or phone (level 1). They then enter their details, or confirm those already held.
4. The PDP platform shows which platforms will use the data and why, and the customer agrees.
5. The PDP platform creates a local token that only this shop can use, and gives it to the shop.
6. The shop creates the account against the token. It receives no name or email.

**After:** The vault holds the details; the shop holds only a token.

**Exceptions**
- *The customer already uses the PDP platform through another platform:* they sign in and reuse their details and verification levels, without retyping anything. The new platform gets its own token and is not told about the other one. This matters most when the other platform is a clinic or a bank.
- *The shop needs a fact that depends on the address, such as delivery cost:* the delivery platform works it out, as in UC-1.
- *The customer already has an ordinary account with the shop:* it is moved over as in UC-24.
- *The customer does not want a PDP account:* see UC-20.

---

## UC-6: Courier contacts the customer

**Derived.** Extends UC-1 and UC-3 to live contact.

**Goal:** A courier at the door reaches the customer without seeing their phone number.

**Main flow**
1. The courier selects "Contact customer" on the delivery job.
2. The delivery platform sends the request to the PDP platform with its local token.
3. The PDP platform connects the call or relays the message, hiding each party's number from the other.
4. The delivery platform records that contact was made, not the number.

**Exception:** *The delivery is already complete:* contact is refused.

---

## UC-7: Customer changes their details

**Derived.** A direct benefit of storing data once.

**Goal:** A customer updates their details in one place and every platform uses the new version.

**Main flow**
1. The customer verifies themselves with the PDP platform and changes their address.
2. Existing tokens stay valid, so connected platforms change nothing.
3. The next lookup returns the new address, except for deliveries already ordered.

The customer is told which orders will still go to the old address.

**Exception:** *An order has already been placed:* unless corrected before dispatch as in UC-1, it keeps the address confirmed at checkout, because a new address can change the cost. The customer can cancel and order again, as in UC-1.

---

## UC-8: Customer withdraws access

**Derived.** Gives the individual control over their data.

**Goal:** A customer stops a platform from using their personal data.

**Main flow**
1. The customer verifies themselves and sees which platforms have access and what each has looked up.
2. The customer withdraws a platform's access.
3. The PDP platform suspends that platform's token. Lookups, transfers and messages using it are refused.
4. The platform's retention period starts. Until it ends, the customer can restore access.
5. When it ends, the token is permanently disabled, and data used only by that platform is deleted.
6. Other platforms are unaffected.

**Exceptions**
- *Something is still in progress, such as an order or a course of treatment:* the customer is warned of the consequences.
- *The law requires the platform to keep identity records, as with bank accounts:* withdrawal may be limited (see [Q14](04-open-questions.md#sectors-and-regulation)).

---

## UC-9: A platform's tokens are stolen

**Derived.** Tests the central promise of the design.

**Goal:** A breach at a connected platform exposes no names, addresses or contact details. Other records may still identify someone.

**Main flow**
1. An attacker copies the shop's database, including its local tokens.
2. The attacker tries to use the tokens. The PDP platform refuses because the caller is not the shop.
3. The refusals are recorded and raise an alert.
4. The PDP platform disables the affected tokens and issues the shop with replacements.
5. The shop and the PDP platform assess whether the breach must be reported (UC-26).

**After:** Orders were exposed, but no names, addresses or contact details. For a bank or hospital, transactions or medical records would be exposed without names, which is still serious (see [Q15](04-open-questions.md#sectors-and-regulation)).

**Exception:** *The attacker controls the shop's live systems, not just a copy of its data:* they can do whatever the shop is permitted to do. Limited rights, unusual-activity detection and rapid suspension reduce the damage. A platform with lookup rights, such as the delivery platform, is a more serious target than one without.

---

## UC-10: Open a bank account

**Derived, banking.** Tests the concept where the law requires identity checks.

**Goal:** A bank meets its duty to know its customer while holding as little personal data as possible.

**Main flow**
1. The customer applies for an account and is passed to the PDP platform to provide their details and identity documents (UC-5).
2. The PDP platform gives the bank a local token.
3. The bank asks when the customer last met level 2, plus level 3 if the service needs it.
4. If a level is missing or too old for the bank's rules, the customer completes it with the PDP platform (UC-14). The bank receives only the results **(A12)**. Other duties, such as sanctions screening, are not covered by the levels and need a separate arrangement.
5. If a result needs human judgement, an authorised bank employee looks up the specific details and records a decision.
6. The bank opens the account against its local token.

**After:** The bank holds the account, the check results and a token.

**Exceptions**
- *A regulator or court demands the customer's identity:* the bank must be able to produce it, so lookup rights must last as long as the legal duty.
- *The law requires a copy of the identity document to be kept:* the bank looks it up in the vault with its token, or holds an encrypted copy whose key stays with the PDP platform (see [Overview](01-overview.md#documents-a-platform-must-keep-by-law)).
- *A payment must carry the customer's name to another bank:* if the other bank is not connected, the bank looks the name up and passes it on under the rules for [recipients that are not connected](01-overview.md#recipients-that-are-not-connected).

---

## UC-11: Refer a patient to another provider

**Derived, healthcare.** Uses the same token transfer as UC-1.

**Goal:** A hospital refers a patient to a laboratory or specialist without sending the patient's personal details.

**Main flow**
1. The hospital requests a transfer token naming the laboratory.
2. The hospital sends the laboratory the transfer token and the test request.
3. The laboratory exchanges it for its own local token.
4. The laboratory performs the test and returns the result with the referral number.
5. The hospital matches the referral number to its own patient record.

**After:** The laboratory holds a test record and its own token. If it never needed the patient's name, it never looked it up.

**Exceptions**
- *The specialist will see the patient in person:* they need lookup rights to confirm identity (UC-12).
- *The provider is not connected to the PDP platform:* see [Q13](04-open-questions.md#operations-and-governance).

**To resolve:** The medical information itself still passes between providers. It carries no name, but is sensitive (see [Q15](04-open-questions.md#sectors-and-regulation)).

---

## UC-12: Identify a patient at a hospital

**Derived, healthcare.** Tests the concept where a delay or mistake could cause harm.

**Goal:** Staff are certain they are treating the right person.

**Before:** For patients who are admitted or have a planned visit, the hospital has retrieved the identity details it needs in advance.

**Main flow**
1. The patient arrives and verifies themselves through the PDP platform.
2. The hospital matches the result to its local token and opens the medical record.
3. Before treatment, a nurse looks up the patient's name and date of birth and confirms them with the patient.
4. The details are shown and the lookup is recorded. Any temporary local copy is deleted after discharge.

**Exceptions**
- *The patient is unconscious or cannot verify themselves:* authorised staff use emergency access. It works immediately, and every use is recorded and reviewed afterwards **(A13)**.
- *The patient is a child or is represented by someone else:* a parent, guardian or carer verifies on their behalf (see [Q16](04-open-questions.md#sectors-and-regulation)).
- *The PDP platform or the hospital's connection is unavailable:* for patients already admitted or expected, staff use the temporary local copy retrieved beforehand **(A30)**. For anyone else, such as an unexpected emergency, the hospital treats them under a temporary identity and matches it later.

**To resolve:** Wristbands and sample labels usually show a name and date of birth for safety, the same problem as delivery labels in [Q5](04-open-questions.md#delivery).

---

## UC-13: Check in a member

**Derived, membership.** Shows that many everyday tasks need no personal data.

**Goal:** A club confirms that someone is an active member.

**Main flow**
1. The member presents their membership card or app.
2. The club finds the membership using its local token.
3. The system shows whether the membership is active. No personal data is looked up.
4. If staff must confirm who the person is, they look up only a name or photo.

**Exceptions**
- *The club needs to know the member is over 18:* the PDP platform answers yes or no, without revealing a date of birth (see [Q4](04-open-questions.md#data-and-scope)).
- *The member visits a partner club:* the reference is passed on with a transfer token, as in UC-11.

---

## UC-14: Meet a platform's verification requirement

**Goal:** A customer proves who they are once, to the PDP platform, and any platform they deal with can rely on it for as long as it is recent enough.

**Example:** A customer with only level 1 applies for a bank account. The bank needs levels 2 and 3, verified within a period it has set.

```mermaid
sequenceDiagram
    participant B as Bank
    participant PDP as PDP platform
    participant C as Customer
    B->>PDP: When were levels 2 and 3 last verified? (bank's local token)
    PDP-->>B: Date for each level, or never
    B->>B: Compare with own requirement
    Note over B,C: If missing or too old
    B->>PDP: Request collection of levels 2 and 3
    PDP->>C: Ask customer to verify
    C->>PDP: Sign in, provide identity document and live video
    PDP->>PDP: Check liveness and match to document
    C->>PDP: Complete address checks
    PDP->>PDP: Record levels and date
    PDP-->>B: Levels 2 and 3 met, with date, no evidence shared
```

**After:** The levels and their dates are recorded on the customer's account. The next platform can rely on the same result if it is recent enough for that platform. The biometric data needed for matching is kept for later verification; the original video and document images are deleted.

**Variation: verifying again.** Platforms can have different limits. A result from eight months ago may satisfy one that accepts a year, but not one that requires six months. Only the second asks for a new collection.

**Exceptions**
- *A check fails or is unclear:* the level is not granted, and the customer can retry or ask for a manual review.
- *The customer cannot or will not use biometrics:* they can choose a manual review instead. The PDP platform tells the bank that biometrics were not provided, but not why **(A19)**. The bank decides whether it can proceed.
- *The customer does not complete a repeat check:* the earlier result and date stand, and the platform decides whether to continue.

---

## UC-15: Send a broadcast to a customer segment

**Goal:** A platform reaches a chosen group of its customers with marketing or tailored advertising, without learning who is in the group.

**Example:** A shop promotes a new running shoe to its customers aged 18 to 30 who said they like sport.

**Main flow**
1. The shop describes the group it wants to reach and supplies the message, using placeholders for personal details.
2. The group can be chosen in two ways. The PDP platform automatically finds matching customers by age and preferences, or the shop supplies a list of tokens chosen from its own order records, without giving the PDP platform those records. Both work only for those who already have a token with the shop **(A14)**.
3. Customers who have not agreed to marketing from this shop on this channel are removed **(A15)**, as are numbers on a Do Not Call register where that applies.
4. The PDP platform sends the message to the rest, naming the shop and including a way to unsubscribe.
5. The shop and the PDP operators see totals only, such as the number sent.

**After:** Customers have the message. The shop does not know which customers matched by age or preference, or who was removed from a list it supplied.

**Exceptions**
- *The group is very small:* the request is refused, since a small total could reveal something about an individual **(A16)**.
- *The group is based on anything other than age and marketing preferences, such as health or identity documents:* the request is refused. Lists supplied by a shop must not be built on sensitive purchases either.

**To resolve:** A customer who clicks a link or replies may reveal to the shop that they were in the group.

---

## UC-16: Close and reopen an account

**Goal:** A customer can close their PDP account and have their data deleted, with a limited time to change their mind.

**Example:** A customer's data is used by one platform in Singapore and one in Malaysia. Malaysia's retention period is the longer of the two in this example.

**Closing**
1. The customer verifies themselves and asks to close their account. They choose "delete now" or "keep for a while". Biometrics are deleted either way. The steps below apply to "keep for a while".
2. The PDP platform works out the retention period for each connected platform, based on its settings and the customer's location.
3. The account becomes inactive. Lookups, transfers and messages are refused for all platforms, except where a platform has a legal duty **(A18)**.
4. When Singapore's period ends, the Singapore platform's token is permanently disabled, and data used only by that platform is deleted.
5. When Malaysia's period ends, no period remains. The Malaysia platform's token is disabled and all remaining data is deleted. Records of past lookups are kept for their own period, without the data itself **(A38)**.

**Reopening**
1. The customer verifies themselves and asks to reopen the account.
2. The PDP platform reopens it only for platforms whose period has not ended.
3. Those platforms' existing tokens work again. If a platform needs level 2 or above, the customer repeats the check, because biometrics were deleted.

**After:** Either the account is active again for the platforms still within their period, or the data is gone.

**Exceptions**
- *The customer reopens after Singapore's period but before Malaysia's:* the account is restored for Malaysia only. The Singapore platform is not told that the data still exists.
- *The customer later returns to the Singapore platform:* they are treated as new there, and the platform receives a new token (UC-5).
- *All periods have ended:* nothing can be restored. The customer opens a new account and verifies again.
- *Something is still in progress, such as a delivery:* the customer is warned before closing, as in UC-8.

---

## UC-17: Act for someone else

Based on the [research notes](05-research-notes.md#how-do-people-prove-they-can-act-for-someone-else-q16).

**Goal:** A parent, guardian or carer can act for another person without sharing that person's login.

**A parent and a young child**
1. The parent, already verified to level 2, asks to create an account for their child.
2. The parent provides proof, such as a birth certificate.
3. The PDP platform checks the proof and creates the child's own account, linked to the parent.
4. The parent acts for the child within set limits, and every action is recorded.
5. As the child gets older, the child must also agree. The link ends when they become an adult.

**Helping a parent with deliveries**
1. The parent and helper set this up together, on one phone or in person. If the parent has no account, one is created with their agreement.
2. The parent confirms with a code sent to their own phone.
3. The helper can order for the parent to a saved address and follow parcels, and nothing else. No identity check is needed.
4. The parent can end it at any time, including by phone.

**An adult and their carer**
1. The adult invites the carer from their own account and chooses what the carer may do.
2. The carer verifies to level 2 and accepts.
3. The adult can see what the carer has done, and end the link at any time.

**Exceptions**
- *The adult can no longer make decisions:* the representative provides a power of attorney or court order, which a person checks.
- *There is a dispute, or a risk of harm:* the link is suspended while it is reviewed.
- *The person is a child:* they are not included in marketing by default. Consent follows the age rules of each country.
- *The carer's role ends:* the link is removed. Both accounts continue.

---

## UC-18: Onboard a platform

**Goal:** A business joins the PDP platform with checks that match the data it needs.

**Example:** A shop joins to send order updates. Later, it wants to start its own delivery service and look up addresses.

**Main flow**
1. The shop applies, gives minimal business information and states what it wants to do.
2. The PDP platform confirms that the business is real and places it in the Basic tier.
3. The shop signs the compliance declaration.
4. The shop can now create customer accounts, hold tokens and send approved messages. It cannot look up data.

**Moving to a higher tier**
1. The shop asks to look up addresses and explains why.
2. The PDP platform carries out the checks for the Standard tier.
3. If approved, the shop can look up addresses and nothing more.

**After:** The shop has only the access it justified.

**Exceptions**
- *A bank applies:* it needs identity documents, so it goes through a full review and an independent audit.
- *The business cannot be confirmed:* the application is refused.
- *An audit fails or is overdue:* lookup rights are suspended until it is resolved (see [Q13](04-open-questions.md#operations-and-governance)).
- *A platform misuses its access:* it is suspended.

---

## UC-19: Send an order to someone else

**Goal:** A customer sends a gift, or an order for a relative, without the shop learning who receives it.

**Main flow**
1. At checkout, the customer chooses to send the order to someone else.
2. The customer picks one of two ways, both handled by the PDP platform and not the shop:
   - **Enter the address.** The customer types the recipient's details directly into the PDP platform.
   - **Ask the recipient.** The customer gives only an email address or phone number. The PDP platform contacts the recipient, who supplies their own address. The customer never sees it.
3. The shop receives a token for this delivery only.
4. The order is priced and delivered as in UC-1.

**After:** The recipient's details are deleted once the delivery is complete and the return period has passed, unless they have their own PDP account.

**Exceptions**
- *The recipient declines or does not reply:* the customer is told only that no address was supplied.
- *The customer wants to know whether someone has a PDP account:* they cannot find out. The request looks the same either way **(A35)**.
- *The customer enters the address themselves:* the recipient receives a notice with the parcel or by message, saying what is held and how to have it deleted.
- *Someone uses this to pester a person:* the recipient can block further requests, and repeated requests are limited.

---

## UC-20: Check out without an account

**Goal:** A customer buys something without creating a PDP account, and the shop does not receive their name, address or contact details. The shop still sees the order, and what the device reveals by itself.

This is the default for a first purchase. It should take no more steps than an ordinary guest checkout.

**Main flow**
1. At the shop's checkout, the customer enters their details in a form controlled by the PDP platform. No app is needed.
2. If the order looks risky, the customer verifies their email or phone. Low-risk orders skip this **(A40)**.
3. The shop receives a token for this order only.
4. The order is delivered as in UC-1. Messages and support work as in UC-3 and UC-4.
5. After the purchase, the customer is offered an account.
6. If they decline, the details are deleted once the delivery is complete and the return period has passed. They are told the date.

**Exceptions**
- *The customer decides to create an account before the details are deleted:* the details move into the new account.
- *The purchase needs a higher level, such as proof of age:* one-time checkout is not available for it.
- *The customer returns later:* they are treated as new. A shop can ask for a fraud signal to spot repeated use of a first-order offer.
- *A product is recalled after the details are deleted:* the shop cannot reach the customer. Shops selling goods with safety risks can agree a longer period, which the customer is told about.

---

## UC-21: Pay and receive an invoice

**Goal:** The shop is paid and issues an invoice without holding the customer's card or billing details.

**Main flow**
1. The customer pays on the payment provider's own page.
2. The payment provider tells the shop only whether the payment succeeded, with a payment reference.
3. The shop creates the invoice, using placeholders for the customer's name and address.
4. The PDP platform fills in the placeholders and sends the invoice to the customer.
5. The shop keeps the version with placeholders.

**Exceptions**
- *The payment provider needs a name or billing address:* the customer enters it on the provider's page. The shop does not see it.
- *The law requires the shop to keep a named invoice:* it is handled like other [documents that must be kept by law](01-overview.md#documents-a-platform-must-keep-by-law).
- *A refund is needed:* the shop uses the payment reference.

---

## UC-22: Return a parcel

**Goal:** A customer returns goods without giving the shop their address.

**Main flow**
1. The customer asks the shop for a return.
2. The shop requests a new label token from the PDP platform, naming the delivery company.
3. The customer either drops off the parcel or asks for collection.
4. For collection, the delivery company scans or enters the label token and looks up the collection address, which the customer has confirmed.
5. The parcel goes back to the shop, whose own address is not personal data.
6. The label token ends when the shop receives the parcel.

**Exceptions**
- *The customer has no printer:* the QR code is shown on their phone.
- *The return period has passed and the details are deleted:* no return can be started.

---

## UC-23: Recover an account

**Goal:** A customer who has lost their phone, phone number or email regains their PDP account, and an attacker cannot do the same.

**Main flow**
1. The customer asks to recover their account.
2. A customer at level 2 or above repeats the identity check, including biometrics. The result is compared with what is held.
3. The PDP platform sends a notice to every known contact and enrolled device.
4. A waiting period starts, during which the real owner can stop the recovery.
5. The customer enrols a new device. Old devices are removed.

**Exceptions**
- *The customer has only level 1:* they recover it through whichever of their email or phone they still control, after a waiting period with stored details hidden. Customers are reminded early to add a second contact. If they control neither, the account cannot be recovered, because nothing else proves who they are.
- *The customer never provided biometrics:* a person reviews their identity document.
- *The real owner objects:* the recovery stops and the account is checked.

---

## UC-24: Move existing customers to tokens

**Goal:** A shop that already holds customer data replaces it with tokens.

**Main flow**
1. The shop joins the PDP platform (UC-18).
2. New customers use the PDP platform from the start.
3. Existing customers are invited to move when they next sign in or order.
4. For each customer who agrees, the PDP platform verifies their contact details and gives the shop a token.
5. The shop deletes the personal data it held for that customer, including in backups as they expire.
6. The shop decides what to do with older records of customers who did not move. Deleting them is recommended, but not a condition of joining.

**After:** The shop holds only tokens for customers who moved. While it keeps other records it is only partly protected, and must not claim otherwise.

**Exceptions**
- *The held data is out of date:* the customer's own entry in the PDP platform is used.
- *The customer declines:* they use one-time checkout (UC-20) in future.

---

## UC-25: A platform leaves, or the PDP platform closes

**Goal:** A shop can leave without losing its customers, and customers do not lose control of their data.

**A shop leaves**
1. The shop gives notice. Its service continues during an agreed notice period.
2. The PDP platform asks each customer whether to pass their details to the shop, or to another provider the shop has chosen.
3. Details are released only for customers who agree.
4. Orders and returns in progress are completed.
5. The shop's tokens are disabled, and retention applies as in UC-8.

**The PDP platform closes**
1. Shops and customers are told well in advance.
2. Customers can download their data (UC-28) or agree to pass it to shops they choose.
3. An independent party holds what is needed to finish this if the PDP platform cannot.
4. All remaining data is deleted, and the deletion is confirmed independently.

**Exceptions**
- *A shop is suspended:* it is told why and can appeal. Notice is given first, unless customers are being harmed. Orders already placed are completed where it is safe.
- *A customer does not answer:* their details are not released.

---

## UC-26: Respond to a breach

**Goal:** The right people are told in time, even though a shop cannot identify its own customers.

**Main flow**
1. The shop or the PDP platform detects a possible breach and tells the other without delay.
2. Each assesses its own part. The time of detection, assessment and every decision is recorded.
3. The PDP platform works out which customers are affected, from the tokens and lookup records, and gives the shop the numbers and countries.
4. Whoever is legally responsible notifies the regulator. The process is planned to the strictest deadline that applies, such as Malaysia's 72 hours.
5. The PDP platform contacts affected customers for the shop, in the shop's name, without revealing their details to it.
6. Affected tokens are replaced, and access is suspended where needed.

**Exceptions**
- *The breach is at the PDP platform:* it notifies regulators, customers and all connected platforms itself.
- *Only orders and tokens were exposed:* it is still assessed, because orders can identify someone.

---

## UC-27: Check a suspicious message

**Goal:** A customer can tell whether a message or call is genuine.

**Main flow**
1. The customer receives a message or call that claims to be from the PDP platform or a shop.
2. They open the PDP app or website themselves, without using anything in the message.
3. If the request is genuine, it is shown there with the company's name and the reason.
4. If it is not there, the customer reports it.
5. The PDP platform checks the report and warns other customers if needed.

**Exceptions**
- *The customer has no account or app:* they call a published phone number, or check on the website with the reference in the message.
- *The customer already gave away a code:* they can lock their account at once, by app or phone.

---

## UC-28: Get a copy of personal data

**Goal:** A customer sees everything held about them and how it was used.

**Main flow**
1. The customer verifies themselves.
2. They see their data, their consents, and which platforms looked up what in at least the past year.
3. They can correct mistakes, or download a copy.
4. They can choose to be alerted when their data is looked up.

**Exceptions**
- *The customer wants records held by a shop, such as orders:* the PDP platform points them to the shop.
- *A law prevents something from being shown:* the customer is told that something is withheld, where that is allowed.
