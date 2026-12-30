# 6. Review findings

Outcome of a review of documents 1 to 5 on 30 December 2026, from four viewpoints.

**Status:** all four decisions were agreed on 30 December 2026, and the changes have been made to documents 1 to 5. [What was done](#what-was-done) shows where, and what is still left. The findings below describe the documents as they were *before* those changes.

**How the review was done:** four AI reviewers each read the documents separately, in the role of a company's chief information security officer (CISO), an entrepreneur, a customer and a data protection regulator. These are simulated viewpoints, useful for finding gaps. They do not replace real customers, a real CISO or a lawyer.

## Verdicts

| Reviewer | Verdict | Reason |
| --- | --- | --- |
| **CISO** of an e-commerce company | Yes, with conditions | Removes the largest breach exposure, but makes one supplier critical, with duties on the company and almost none on the PDP platform |
| **Entrepreneur** | Viable if changed | The token design is coherent, but no buyer is proven and shops are asked to give up their customer list |
| **Customer** in Singapore | Only if it is quick, and real messages can be told from scams | The extra steps are obvious, while the benefit is hard to see |
| **Regulator** (Singapore and Malaysia) | Supportable with changes | Good data minimisation and logging, but nobody is named as legally accountable |

## What the reviewers liked

- A different random ID for each platform, so stolen tokens are of little use (CISO, regulator)
- QR-only labels, and parcels that cannot be redirected by a later address change (CISO)
- Caller ID treated only as a hint, and the OTP never told to the agent (CISO, customer)
- A second shop needs no retyping (customer)
- Customers can see who looked up their data, and cut them off (customer, regulator)
- Customers never pay (customer, entrepreneur)
- Openness about what the design does not solve (all four)

## Findings

Severity is the highest given by any reviewer who raised the point.

### Critical

| ID | Finding | Raised by | Proposed change |
| --- | --- | --- | --- |
| R1 | **Legal roles and accountability are not defined.** Platforms are audited and accept responsibility, but the PDP platform has no matching duties. | All four | Table of who is responsible for each activity; independent audits of the PDP platform; liability; a data protection officer; one complaints route for customers |
| R2 | **There is no exit plan.** After moving to tokens, a shop cannot contact its own customers if it leaves, is suspended, or the PDP platform closes. | CISO, entrepreneur | New use case for leaving or closure, with a notice period and an export that customers approve |
| R3 | **The PDP platform does not check that a delivery is genuine** (UC-1). A hacked shop could request labels for customers who ordered nothing, and an accomplice at the delivery company could read the addresses. | CISO | The customer confirms the delivery directly with the PDP platform. Full addresses need that delivery's label token, which has a maximum lifetime |

### High

| ID | Finding | Raised by | Proposed change |
| --- | --- | --- | --- |
| R4 | **First checkout is too long** (UC-1, UC-5). The customer counted about nine steps, plus device setup. | Customer, entrepreneur | Make one-time checkout (UC-20) the default, and offer an account after purchase |
| R5 | **An old device could stop a sale** (UC-2). The customer would give up when asked to install an app. | Customer, entrepreneur | Show a masked address, such as "Home, ending 123". Typing a new address needs no app or secure enclave |
| R6 | **Real requests look like scams** (UC-3, UC-14, UC-19, UC-24). | Customer | Every request also appears in the app; messages carry no links; publish what will never be asked; add a use case for suspicious messages |
| R7 | **No proven buyer.** Customers gain the privacy, shops pay and couriers do the work. | Entrepreneur | Name one type of buyer and test willingness to pay |
| R8 | **Shops lose their marketing tools** (Q4, UC-15). Purchase history cannot be used. | Entrepreneur | Shops choose customers from their own orders by token; the PDP platform checks consent and sends |
| R9 | **Forced deletion is a deal-breaker** (UC-24, step 6). | Entrepreneur | Start with new orders only, and let the shop decide about older records |
| R10 | **Couriers must change their systems, for little gain** (UC-1, UC-6, UC-22). | Entrepreneur | First version books couriers through their existing systems, with a normal label |
| R11 | **Delivery companies are lightly checked** although they see the most addresses (Standard tier). | CISO, regulator | Set tiers by volume as well as sensitivity; audit delivery companies; limit lookups; tie each to a named courier |
| R12 | **Level 1 accounts are easy to take over** by hijacking a phone number (A32, UC-23). | CISO | Second factor or waiting period, with stored data hidden until it ends |
| R13 | **An outage stops the whole shop,** not just deliveries (Q11). | CISO | Set an availability target before the pilot, and a reduced mode that still takes orders |
| R14 | **Breach duties are unwritten** (Q30, UC-9). Platforms cannot identify who was affected without the PDP platform. | Regulator, CISO | Breach use case covering who assesses, who notifies and by when |
| R15 | **Keeping data after closure needs a stronger reason** (UC-16, A17, Q23). Biometrics are the hardest to justify. | Regulator | Offer "delete now"; make the reopening period the customer's choice; delete biometrics at closure unless a law requires them |
| R16 | **Biometrics and children need more care** (A32, UC-14, UC-17). A32 also undercuts the promise that biometrics are not forced. | Regulator | Separate explicit consent, a non-biometric route everywhere, an impact assessment, and no marketing to children by default |
| R17 | **Marketing rules are missing** (UC-15). The PDP platform may count as a sender. | Regulator | Consent for each platform and channel, off by default; Do Not Call checks; sender identity and unsubscribe in every message |
| R18 | **National ID numbers are not covered.** Singapore's regulator has told organisations to stop using NRIC numbers for authentication by 31 December 2026. | Regulator | Never use an ID number as a login, caller check or lookup key; record the legal reason each time one is collected |
| R19 | **Helping an elderly parent is too hard** (UC-17). The parent must send the invitation, and the helper needs an identity check. | Customer | "Delivery helper" option, set up together, limited to orders and parcels |

### Medium

| ID | Finding | Raised by | Proposed change |
| --- | --- | --- | --- |
| R20 | **Protection inside a browser is overstated** (Q8). A dishonest page could show a fake form. | CISO | Make isolation mandatory, or use the PDP app; test browser support |
| R21 | **Fraud, disputes and product recalls are not covered** (A36, UC-20). | CISO | Reason categories, proof of delivery, and a safety or legal contact route |
| R22 | **Passing data to unconnected recipients relies on a declaration** (Q13). Gift recipients are not told either (UC-19). | Regulator | Binding contracts, a named recipient and purpose, and a notice to gift recipients |
| R23 | **Access requests and log retention are missing.** "The data is gone" conflicts with keeping logs. | Regulator | Use case for getting a copy of one's data; a separate, disclosed period for logs |
| R24 | **A wrong address means cancelling** (UC-1, Q5). | Customer | Allow corrections before dispatch if the charge is unchanged, and warn which orders keep the old address |
| R25 | **Wording and accessibility** (customers would not understand "token", "vault" or "secure enclave"). | Customer | Plain wording, four languages for Singapore, large text, screen readers and a phone option |
| R26 | **Competitors are not analysed,** including Apple's private email, Myinfo and privacy vault providers. | Entrepreneur | Add a comparison; consider Myinfo instead of building identity checks |
| R27 | **Costs and pricing are not modelled** (Q31). | Entrepreneur | Work out cost per order; defer biometrics and multi-cloud; define insurance |

## Corrections

All of these have been made.

| Where | Statement | Problem |
| --- | --- | --- |
| Q2 | Compliance is "expected to follow largely" from preventing leaks | Wrong. Consent, notice, access, retention, transfer and marketing duties are separate |
| UC-9 | A breach "exposes no personal data" | Records kept beside tokens can still identify someone |
| UC-20 | "The shop still receives no personal data" | The shop still sees IP address, device details and order history |
| Document 2 | A token "does not identify anyone" | True for a thief, not for a platform with lookup rights. Never describe tokens as anonymous |
| Document 5 | Malaysia's 72 hours start "at the breach itself" | Official documents differ: the circular says from the breach, the reporting form says after becoming aware. Plan for the stricter reading |
| Document 5 | One country "avoids transfers between countries" | Only if hosting, support and suppliers are all local. Singapore also has transfer conditions |
| Overview and UC-14, UC-17, UC-23 | Operators see data only for a *verified* customer | Manual reviews need people to see documents before verification is complete |
| UC-1 and UC-6 | Courier contacts the customer without seeing the number | The UC-1 diagram returns contact details to the delivery company |
| UC-1 | The delivery platform does not store the address | It may hold the day's addresses (A30), so the goal should say so |

## Where the reviewers disagreed

| Topic | Views | Suggested compromise |
| --- | --- | --- |
| Marketing | Entrepreneur wants purchase history used; regulator wants tighter consent | The shop picks customers by token from its own orders. The PDP platform checks consent and sends, without receiving the purchase history |
| Verification | Entrepreneur and customer want fewer steps; CISO wants stronger accounts | Low-risk one-time checkout may skip the OTP. Saved accounts get stronger protection |
| Labels | CISO likes QR-only labels; entrepreneur says couriers will not support them at first | Normal labels in the pilot, QR labels once a courier joins |

## Decisions

| ID | Decision | Recommendation | Decided |
| --- | --- | --- | --- |
| D1 | Should the first version work without connected couriers? The shop would still not see the address, but it would be printed on the parcel. | Yes, for the pilot | Agreed |
| D2 | Should one-time checkout be the default, with an account offered after purchase? | Yes | Agreed |
| D3 | Should the other proposed changes and corrections be applied, including the compromises? | Yes | Agreed |
| D4 | Should shops be interviewed before the full software specification is written? | Yes, about 20 | Agreed |

## What was done

| Finding | Where it was applied | Still left |
| --- | --- | --- |
| R1 | [Overview](01-overview.md#who-is-responsible-for-what) | A lawyer confirms the roles; contract terms |
| R2 | UC-25 | Notice periods; who the independent party is |
| R3 | UC-1, A39 | Maximum lifetime of a label token |
| R4 | UC-20, UC-5 | Test with real customers |
| R5 | UC-2, [Token model](02-token-model.md#revealing-data-on-a-customers-device) | Test on older devices |
| R6 | UC-3, UC-27 | The public "we will never ask" list |
| R7 | Overview (first version) | **Not proven.** Depends on the shop interviews |
| R8 | UC-15, Q4 | None |
| R9 | UC-24 | None |
| R10 | UC-1, Overview (first version) | Choose a courier; check its booking system |
| R11 | [Overview](01-overview.md#joining-as-a-platform) | Lookup limits |
| R12 | Token model, UC-23 | Length of the waiting period |
| R13 | [Overview](01-overview.md#hosting-and-resilience) | **The target itself** |
| R14 | UC-26 | Full response plan |
| R15 | Overview, UC-16, A17 | Legal advice on periods |
| R16 | UC-14, UC-17, A32 | Explicit consent wording and an impact assessment, before any biometrics are built |
| R17 | [Overview](01-overview.md#marketing-rules), UC-15 | Legal advice |
| R18 | [Overview](01-overview.md#national-id-numbers), UC-4 | None |
| R19 | UC-17 | Test with older people and helpers |
| R20 | Token model, Q8 | Test browser support |
| R21 | A36, UC-3, UC-20 | Proof of delivery and handling of payment disputes |
| R22 | Overview, UC-19 | Contract terms |
| R23 | UC-28, A38 | Length of time lookup records are kept |
| R24 | UC-1, UC-7 | None |
| R25 | [Overview](01-overview.md#plain-language-and-accessibility) | Test the wording with customers |
| R26 | [Research notes](05-research-notes.md#what-else-could-a-shop-use-instead-r26) | A closer comparison, including prices |
| R27 | Q31, Overview (hosting) | **Not done.** Needs real costs from the pilot |

## Suggested pilot

From the entrepreneur's review: one store plug-in, 3 to 5 independent Singapore shops starting with one, for 8 to 12 weeks. No connected courier and no customer account needed.

| Riskiest assumption | Cheap test | Stop if |
| --- | --- | --- |
| Shops will pay and give up raw data | About 20 interviews, ending in a paid pilot letter | Fewer than 3 commit money, or most insist on keeping contact lists |
| Checkout does not lose sales | Compare normal and PDP checkout on one live shop | Completed orders fall by more than about 2%, and one redesign does not fix it |
| It works without courier changes | Run 100 real orders by hand | It costs more than shops agreed to pay, or staff often need the raw data |

The thresholds are the reviewer's suggestions, not industry standards.

## Sources used by the reviewers

These were cited by the reviewers. Only the Malaysian breach circular was also read separately. A lawyer should confirm every legal point.

- Singapore regulator: [key concepts guidelines](https://www.pdpc.gov.sg/assets/34058be5-ae13-4c40-89e6-1c945d19f65c), [NRIC guidelines](https://www.pdpc.gov.sg/-/media/files/pdpc/pdf-files/advisory-guidelines/advisory-guidelines-for-nric-numbers---310818.pdf), [NRIC authentication deadline](https://www.pdpc.gov.sg/media-events/organisations-to-cease-the-use-of-nric-numbers-for-authentication-by-31-december-2026), [Do Not Call guidelines, 2021](https://www.pdpc.gov.sg/-/media/Files/PDPC/PDF-Files/Advisory-Guidelines/Advisory-Guidelines-on-the-DNC-Provisions-1-Feb-2021.pdf)
- Malaysia (in Malay): [Personal Data Protection Act](https://www.pdp.gov.my/wp-content/uploads/2026/10/Akta-709-cetakan-semula-2026-BM.pdf), [breach circular](https://www.pdp.gov.my/wp-content/uploads/2025/02/Pekeliling-DBN.pdf), [breach reporting form](https://www.pdp.gov.my/wp-content/uploads/2025/03/PDPC_DBN_Form_BI_07032025.pdf), [impact assessment guideline](https://www.pdp.gov.my/wp-content/uploads/2026/04/GARIS-PANDUAN-PENILAIAN-IMPAK-PERLINDUNGAN-DATA-DPIA-1.pdf)
- Market: [checkout abandonment research](https://baymard.com/blog/cart-abandonment-rate-statistics), [Lazada masking buyer details](https://www.bigseller.pro/blog/articleDetails/4218/lazada-privacy-update-2026.htm), [Apple private email](https://support.apple.com/en-ng/105078), [Myinfo](https://docs.developer.singpass.gov.sg/docs/products/singpass-myinfo/faq)

**Not verified by the reviewers:** the text of Singapore's Act (the site refused access), Singapore's spam law, Malaysia's age rule for children, rules on authority demands, and the size of Singapore's independent shop market.
