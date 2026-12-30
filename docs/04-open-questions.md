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
| A11 | Platforms keep their own business records, such as transactions or medical records, linked to a token. The vault holds only personal data. |
| A12 | The PDP platform performs identity verification (**confirmed**). Platforms receive only the result and its date, not the evidence (to be confirmed). |
| A13 | Emergency access exists for situations such as urgent medical care, with every use recorded and reviewed. |
| A14 | A platform can broadcast only to its own customers, not to everyone in the vault. |
| A15 | Marketing goes only to customers who have agreed to it. |
| A16 | Broadcasts to very small groups are refused, and platforms see only totals. |
| A17 | After closure, biometrics are kept until the retention period ends, like the rest of the data, rather than being deleted immediately. |
| A18 | A closed account is inactive during retention: no lookups, transfers or messages. |
| A19 | A platform is told that biometrics were not provided, but not the reason, which could reveal a disability or belief. |

## Open questions

The five marked **Priority** affect the most other decisions. Answered questions stay here as a record of the decision.

### Data and scope

- **Q1. Who is the PDP platform's customer relationship with?** *Answered.* Individuals have their own account with the PDP platform. It stores their personal and identity information and performs identity verification at four levels (see [Overview](01-overview.md#customer-accounts-and-identity-verification)).
- **Q2. Which laws apply?** *Answered.* The goal is to guard against leaks of personal data, not to implement a particular law. Compliance with personal data protection rules is expected to follow largely from that, but has not been checked. Duties on connected platforms are covered in Q14, and biometrics in Q19.
- **Q3. How is personal data in free text handled?** *Partly answered.* Text written by a platform uses placeholders, such as "Dear $given_name", which the PDP platform fills in. **Still open:** text typed by people, such as gift messages, clinical notes, payment references and support chats, and uploaded photos. Placeholders cannot prevent someone typing a name or phone number there.
- **Q4. Can platforms receive derived facts?** *Partly answered.* It depends on what the facts are for. One confirmed use is customer segmentation inside the PDP platform for marketing broadcasts and tailored advertising (UC-15), where the facts need not leave it. **Still open:**
  - Can a platform receive a fact about one customer, such as "over 18" or "delivery zone 4"?
  - Which data may be used for segmentation? Biometrics are ruled out, as they are used only to verify identity (Q19). Using identity documents or health-related facts would also undermine customers' trust.
  - Does segmentation use only PDP data, or also platforms' own records, such as purchase history?
  - Are adverts sent only as messages by the PDP platform, or also through outside advertising networks? The latter would mean sharing data.

### Delivery

- **Q5. Priority: How do labels, routing and sorting work without storing the address?** Options include labels with only a scannable code, routing performed by the PDP platform, or a time-limited exception to P5. Also, does an address change apply to a delivery already under way?

### Portal and browser

- **Q6. Priority: Who may reveal data on a portal?** Only customers viewing their own data, or also staff viewing a customer's? Staff access carries much greater risk and would need its own controls.
- **Q7. What happens when a device has no usable secure enclave?** Options are refusing, a weaker fallback, or sending the user to the PDP platform. How is a new browser enrolled and tied to the right person?
- **Q8. Should revealed data be isolated from the portal's page?** If the portal's own code can read what is displayed, it could send it back to its backend, defeating P6. Displaying the data in an area controlled by the PDP platform would prevent this.

### Communication and support

- **Q9. How are message content and replies handled?** Are messages free-form or approved templates? Are replies relayed through the PDP platform?
- **Q10. How is a caller found when they have no reference number?** The agent cannot search by name or phone number because the platform does not hold them. The PDP platform could identify the caller and return that platform's token.

### Operations and governance

- **Q11. Priority: What happens when the PDP platform is unavailable?** Deliveries, messages and support would all stop, and hospitals could not confirm who a patient is. Temporary copies would help, but weaken P5.
- **Q12. How are platforms approved?** Who decides which platforms may join, which fields they may look up and for what purpose, and how is "look up, don't store" enforced?
- **Q13. How do other parties that need personal data fit in?** Payment networks, other banks, insurers, tax and customs often need a name or address. What happens when they are not connected to the PDP platform?

### Sectors and regulation

- **Q14. Priority: What happens when a sector's rules require a platform to hold personal data itself?** Banks and healthcare providers commonly have identity and record-keeping duties. Options are guaranteed long-term lookup rights, the PDP platform keeping records on the platform's behalf, or a defined exception to P1. For example, a bank may have to keep a copy of the identity document, but the PDP platform deletes the image after checking it (Q19). This needs legal advice for each country.
- **Q15. Is sector-specific sensitive data in scope?** A11 leaves medical records and transactions with each platform. Should the vault also protect any of them, such as allergies, account numbers or insurance numbers?
- **Q16. How do people act for someone else?** Parents, guardians, carers and holders of legal authority may need to provide data, verify identity or give consent for another person.
- **Q17. Priority: Which sector comes first?** The concept suits all of them, but the requirements differ greatly. Membership and e-commerce are simpler starting points; banking and healthcare raise the hardest legal and safety questions.
- **Q18. Can the same person be linked across sectors?** The PDP platform can see that one person uses a particular bank, clinic and club, which is sensitive in itself. Should it be designed so that even its operators cannot easily see this?

### Identity verification

These follow from the answer to Q1.

- **Q19. What happens to verification evidence?** *Answered.*
  - Only the biometric data needed for matching is kept. It is used only to verify identity, including periodic repeat checks. Original videos and document images are not kept.
  - Biometrics are deleted after the account is closed and the retention period has ended.
  - If a customer does not provide biometrics, the platform is told and decides whether to proceed.
  - Legal differences between countries are handled through configurable retention. The actual rules for each country are covered in Q23.
- **Q20. Do the levels build on each other?** *Answered.* A customer may hold only some levels. The platform using the information decides which it needs, and the PDP platform collects whatever is missing. Level 3 as described includes a verified identity, so it is taken to need level 2.
- **Q21. How long does a level last?** *Answered.* There is no single expiry. Each platform sets how recent a verification must be and checks the date of the last one. If it is too old, the platform sends a collection request to the PDP platform, which performs the verification again.
- **Q22. What exactly do levels 3 and 4 check?** For level 3, is the address compared with the customer's device location, a document, or both? For level 4, does the authorisation check confirm a valid card in the customer's name, or assess creditworthiness? These are very different checks.

### Account closure and retention

- **Q23. What are the retention rules in detail?** *Partly answered.* Periods are configurable by customer location and platform, the longest one decides when data is deleted, and each platform's own period decides whether the account can be reopened for it. **Still open:**
  - What are the actual periods for each country? Some laws limit how long data may be kept, or let a person demand deletion. Keeping data for the longest period could break the rules of the country with the shorter one.
  - When one platform's period ends, is data that only that platform needed deleted then, or kept until the longest period ends?
  - If the customer's location and the platform's location give different periods, which sets that platform's reopening period?
  - Does a customer who withdraws access from one platform (UC-8) get the same chance to change their mind?
