# 4. Assumptions and open questions

## Assumptions

These fill gaps in the project brief. Each needs confirming or correcting.

| ID | Assumption |
| --- | --- |
| A1 | Every lookup, allowed or refused, is recorded with who, what, when and why. |
| A2 | Personal data means anything that identifies, locates or contacts an individual. |
| A3 | Tokens are meaningless on their own; no personal data can be derived from them. |
| A4 | Portal tokens are short-lived and not stored. |
| A5 | The sending platform requests the transfer token from the PDP platform, naming the receiver. |
| A6 | Transfer tokens work once and expire quickly. |
| A7 | Lookup rights are tied to a task and end when it does, for example after delivery. |
| A8 | Customers can opt out of non-essential messages, and the PDP platform enforces it. |
| A9 | **Confirmed.** During support calls, the customer's identity is verified by the PDP platform. |
| A10 | Customers enter personal data directly with the PDP platform, never through a connected platform. |
| A11 | Platforms keep their own business records, such as transactions or medical records, linked to a token. **Amended:** the vault can also hold sensitive items for a sector where needed (Q15). |
| A12 | The PDP platform performs identity verification (**confirmed**). Platforms receive only the result and its date, not the evidence (to be confirmed). |
| A13 | Emergency access exists for situations such as urgent medical care, with every use recorded and reviewed. |
| A14 | A platform can broadcast only to its own customers, not to everyone in the vault. |
| A15 | Marketing goes only to customers who have agreed to it. |
| A16 | Broadcasts to very small groups are refused, and platforms see only totals. |
| A17 | After closure, biometrics are kept until the retention period ends, like the rest of the data, rather than being deleted immediately. |
| A18 | A closed account is inactive during retention: no lookups, transfers or messages. The exception is a lookup a platform needs for a legal duty, such as a regulator's request to a bank. |
| A19 | A platform is told that biometrics were not provided, but not the reason, which could reveal a disability or belief. |
| A20 | Edge locations do not hold personal data outside the country it must stay in. |
| A21 | **Confirmed.** The QR code on a parcel holds a separate label token. It can be scanned many times, unlike a transfer token, and ends with the delivery. |
| A22 | **Confirmed.** "Revealed only on the customer's own device" applies to portals. Platforms with lookup rights, such as delivery companies, can still look up data for a task. |
| A23 | When a QR code is used because a device has no secure enclave, the data is shown on the phone, not on the original device, and the customer confirms first. |
| A24 | Delivery charges are worked out from the delivery area, not the full address. |
| A25 | Where a document must be kept by law, keeping it in the vault is the default. An encrypted copy at the platform is used only if the law requires the platform to hold it. |
| A26 | The preferred name given to a support agent is chosen by the customer, shown for the call and not stored. |
| A27 | A platform's phone system does not keep callers' numbers after passing the call on. |
| A28 | Operator access for customer support is limited to one verified customer and one request, ends with it, and is recorded. |
| A29 | Platforms join in three access tiers: Basic, Standard and High. The PDP platform approves them. |
| A30 | Temporary local copies are allowed only for a courier's deliveries that day, or where an outage could harm someone. For the second, they cover only people in the platform's care or expected soon. They are encrypted, recorded and deleted when no longer needed. |
| A31 | A delivery uses the address confirmed at checkout, even if the customer later changes the address in their account. |
| A32 | For customers verified to level 2 or above, adding a device without an enrolled one needs biometrics, not only an OTP. |
| A33 | Messages opened in the PDP app are kept until read or expired, then discarded. |
| A34 | Delivery companies that quoted a price but were not chosen have their tokens disabled. |

## Open questions

Those marked **Priority** should be settled before the e-commerce software specification starts. Answered questions stay here as a record of the decision.

### Data and scope

- **Q1. Who is the PDP platform's customer relationship with?** *Answered.* Individuals have their own account with the PDP platform. It stores their personal and identity information and performs identity verification at several levels (see [Overview](01-overview.md#customer-accounts-and-identity-verification)).
- **Q2. Which laws apply?** *Answered.* The goal is to guard against leaks of personal data, not to implement a particular law. Compliance with personal data protection rules is expected to follow largely from that, but has not been checked. Duties on connected platforms are covered in Q14, and biometrics in Q19.
- **Q3. How is personal data in free text handled?** *Answered.* Text written by a platform uses placeholders, such as "Dear $given_name", which the PDP platform fills in. Messages passing through the PDP platform are processed and then discarded, so personal details typed in them are not kept (see [Overview](01-overview.md#what-happens-to-messages)). Notes a platform collects itself remain its responsibility.
- **Q4. Can platforms receive derived facts?** *Answered.* Yes, permitted facts can be provided so that a platform can limit which services it offers, such as "over 18" (see [Token model](02-token-model.md#facts-instead-of-data)). Segmentation for marketing happens inside the PDP platform, using age and marketing preferences only (UC-15). Biometrics, identity documents and health-related facts are never used. Platforms' own records, such as purchase history, are not used in the first release. Adverts are sent only as messages by the PDP platform, never through outside advertising networks, because that would mean sharing data.

### Delivery

- **Q5. How do labels, routing and sorting work without storing the address?** *Answered.* The customer confirms the address on their own device. The delivery platform works out the charge from the token. The shipping label shows only a QR code holding a token, which the delivery platform scans to look up the details without storing them. An address change after ordering does not redirect the parcel, because it can change the cost. The customer cancels and orders again (UC-1).

### Portal and browser

- **Q6. Who may reveal data on a portal?** *Answered.* Only customers, viewing their own data on their own device. The data never passes through the platform's backend.
- **Q7. What happens when a device has no usable secure enclave?** *Answered.* The customer is asked to use a device that has one. A QR code opens the PDP app on their phone. Customers without a suitable phone can use another device with a secure enclave, such as a recent laptop or tablet. A new device is approved from an enrolled one or by OTP or 2FA; a first device needs 2FA, OTP or biometrics (see [Token model](02-token-model.md#adding-a-device)).
- **Q8. Should revealed data be isolated from the portal's page?** *Answered.* Yes, where possible. How to do this is for the software specification.

### Communication and support

- **Q9. How are messages and replies handled?** *Answered.* Transactional, alert and marketing messages use approved templates. Conversations are free text. The PDP platform relays replies so contact details stay hidden (UC-3). It may receive and process message content, but an operator can see it only to support a customer whose identity has been verified. Email and SMS can be read by others, so sensitive messages, such as from a clinic, are better sent as "You have a message" and opened in the PDP app (suggestion).
- **Q10. How is a customer found when they phone support without a reference number?** *Answered.* The platform forwards the call and caller ID to the PDP platform, which finds the profile and verifies the customer, for example by OTP. It then returns the call with the platform's own ID for the customer and their preferred name (UC-4).

### Operations and governance

- **Q11. What happens when the PDP platform is unavailable?** *Mostly answered.* It must be highly resilient, run on more than one cloud provider and use edge computing close to the customer. Most platforms wait and retry. Couriers may load the day's addresses in advance, encrypted and deleted at the end of the day (see [Overview](01-overview.md#hosting-and-resilience)). **Deferred:** the target for how long an outage may last is set in the software specification. Critical systems, such as hospitals, need a separate plan.
- **Q12. How are platforms and customers brought on board?** *Answered.* **Customers** can create an account on a platform through the PDP platform, which issues a random ID that is different for every platform (see the [analysis](05-research-notes.md#how-should-platforms-identify-a-customer-q12)). **Platforms** go through onboarding that depends on the data they need: minimal for communication and marketing, stricter for more sensitive data (see [Overview](01-overview.md#joining-as-a-platform) and UC-18).
- **Q13. How do other parties that need personal data fit in?** *Mostly answered.* The aim is an ecosystem of connected platforms. For a recipient that is not connected, the platform may look up the data and use it only for that task, without storing it. The platform declares its compliance and is responsible for leaks from its side (see [Overview](01-overview.md#recipients-that-are-not-connected)). Platforms in the High tier have an independent audit and upload the result. **Still open:** how often, and what happens after a failure? Suggestion: yearly, with lookup rights suspended until problems are fixed.

### Sectors and regulation

- **Q14. What happens when a sector's rules require a platform to hold personal data itself?** *Mostly answered.* The PDP platform holds it on their behalf, in the country if required. A bank can look up identity documents with its token, or hold an encrypted copy whose key stays with the PDP platform (see [Overview](01-overview.md#documents-a-platform-must-keep-by-law)). Hosting starts on cloud and may later use its own infrastructure. **Still open:**
  - Do regulators in each country accept either option? In particular, a bank may have to produce a document even if the PDP platform is unavailable. This needs legal advice.
  - If a customer and a platform are in different countries, which country's hosting rule applies?
- **Q15. Is sector-specific sensitive data in scope?** *Answered.* Yes, where needed. Each item is linked to the platform it belongs to. When the customer leaves that platform and its retention period ends, the item is deleted, even if their PDP account is still active elsewhere.
- **Q16. How do people act for someone else?** *Answered.* Each person has their own account, and a verified link lets one act for another. Parents create accounts for young children with proof such as a birth certificate. Adults invite their own carers. Legal documents are needed when an adult cannot decide. See UC-17 and the [research notes](05-research-notes.md#how-do-people-prove-they-can-act-for-someone-else-q16). Age limits and accepted documents still need setting for each country.
- **Q17. Which sector comes first?** *Answered.* E-commerce first, with membership and banking to follow. The order should reflect which industries are most affected by breaches. The [research notes](05-research-notes.md#which-sectors-are-most-affected-by-breaches-q17) recommend e-commerce, membership, banking, then healthcare. Healthcare is set aside for now.
- **Q18. Can the same person be linked across sectors?** *Answered.* Not by operators. They keep the platform running and cannot retrieve specific information about anyone, including which platforms they use. The system may use facts such as age and preferences for marketing segments, without showing operators who is in them (see [Overview](01-overview.md#what-pdp-operators-can-see)). The software specification must enforce this technically, not only by policy.

### Identity verification

These follow from the answer to Q1.

- **Q19. What happens to verification evidence?** *Answered.*
  - Only the biometric data needed for matching is kept. It is used only to verify identity, including periodic repeat checks. Original videos and document images are not kept, unless a platform must keep a document by law (Q14).
  - Biometrics are deleted after the account is closed and the retention period has ended.
  - If a customer does not provide biometrics, the platform is told and decides whether to proceed.
  - Legal differences between countries are handled through configurable retention. The actual rules for each country are covered in Q23.
- **Q20. Do the levels build on each other?** *Answered.* A customer may hold only some levels. The platform using the information decides which it needs, and the PDP platform collects whatever is missing. Level 3 as described includes a verified identity, so it is taken to need level 2.
- **Q21. How long does a level last?** *Answered.* There is no single expiry. Each platform sets how recent a verification must be and checks the date of the last one. If it is too old, the platform sends a collection request to the PDP platform, which performs the verification again.
- **Q22. What exactly do levels 3 and 4 check?** *Partly answered.* They are treated as one level for now, level 3. **Still open:** is the address compared with the customer's device location, a document, or both? Does the authorisation check confirm a valid card in the customer's name, or assess creditworthiness? This can wait until work on banking starts.

### Account closure and retention

- **Q23. What are the retention rules in detail?** *Mostly answered.* Periods are configurable by customer location and platform. Each platform's own period decides whether the customer can return to it. Each item is deleted when the last period of the platforms using it ends. The same applies when a customer leaves only one platform. **Still open:**
  - What are the actual periods for each country? Some laws limit how long data may be kept, or let a person demand deletion. Shared data kept for the longer period could break the rules of the country with the shorter one.
  - If the customer's location and the platform's location give different periods, which sets that platform's period?

### Gaps found in review

These came from checking the e-commerce flow from start to finish.

- **Q24. Priority: How does a customer send something to someone else?** A gift or an order for a relative needs the recipient's name and address, and the recipient may have no PDP account. Suggestion: the customer enters the recipient's details directly with the PDP platform, for that delivery only, and they are deleted afterwards. If the recipient has an account, they could be asked to supply their own address, so the sender never sees it.
- **Q25. Priority: How do payments and invoices work?** Card payments may need a cardholder name and billing address, and tax invoices may need the customer's name. Suggestion: the customer pays on the payment provider's own page, so the shop receives no card or billing details. The PDP platform produces or completes any invoice that must show a name.
- **Q26. Priority: What about customers who do not want a PDP account, or shops that already hold customer data?** Suggestion: allow a one-time checkout with level 1 verification and automatic deletion after delivery and returns. Existing shops move customers over in stages and delete the old data. The protection is only complete once that is done.
- **Q27. How do returns and failed deliveries work?** The label token ends at delivery, but a return needs a collection address, and a failed delivery needs another attempt. Suggestion: a failed delivery keeps its token active, and a return gets a new label token.
- **Q28. What about information a device reveals by itself?** A shop still sees IP addresses, cookies and device details, which can help identify someone and are also used to detect fraud. Suggestion: say plainly that the PDP platform does not hide these, limit them through the compliance declaration, and offer shops a fraud signal instead of personal data.
- **Q29. How does a customer recover their account?** Losing both phone and phone number would lock them out of every connected platform, and weak recovery is an easy way in for an attacker. Suggestion: repeat identity verification with biometrics at level 2 and above, with a waiting period and a notice to all known contacts.
- **Q30. What happens if the PDP platform itself is breached, or an authority demands data?** Suggestion: an agreed plan for telling customers and platforms, and a rule that official requests need a valid legal order, are recorded, and are limited to what the order covers.
- **Q31. Who pays?** The brief does not say whether platforms or customers pay, or for what. Suggestion: platforms pay by use and customers never pay. Marketing fees should not become the main income, since that would reward sending more marketing.
