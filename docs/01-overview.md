# 1. Overview

## Problem

Every organisation a person deals with keeps its own copy of their personal data: their bank, hospital, gym, and the shops they buy from. Many pass it on to others. One online purchase can copy a name, address and phone number to the shop, the delivery company and the messaging provider. One hospital visit can copy them to a laboratory, a pharmacy and an insurer.

Each copy can be breached, misused or forgotten, and the person has little control over any of them.

## Core idea

Personal data is stored once, in the PDP platform's vault. Every other platform stores a token that refers to the customer.

When a platform needs something done that involves personal data, one of three things happens:

1. **Pass on.** The platform hands a token to another platform that will do the work. *A shop asks a delivery company to deliver, without seeing the address.*
2. **Act on behalf.** The PDP platform does the work itself. *A hospital asks for an appointment reminder to be sent, without holding the phone number.*
3. **Look up.** The data is revealed, only because the task cannot be done without it. *A delivery company looks up the address of a parcel it is delivering.*

Looking up is the last resort. Data that is looked up is used and discarded, not stored.

## Benefits

- **For customers:** personal data is in one place under their control. They do not retype their details or repeat identity checks for each new platform.
- **For platforms:** a breach exposes far less. Joining is also quicker for customers, which is expected to increase sign-ups. This should be measured with the first platforms.

## Where it applies

The platform is not tied to one industry. The same three patterns apply wherever personal information is used:

| Sector | Pass on | Act on behalf | Look up |
| --- | --- | --- | --- |
| **Banking** | Refer a customer to an insurer or card courier | Send a payment alert | Check identity details when opening an account |
| **Healthcare** | Refer a patient to a laboratory or specialist | Send an appointment reminder | Confirm a patient's identity before treatment |
| **Membership** | Refer a member to a partner club | Send a renewal notice | Show a member's name at the front desk |
| **E-commerce** | Hand a parcel to a delivery company | Send an order confirmation | Show the address to a courier |

Sectors differ in how sensitive their data is and in what the law requires them to keep. Banking and healthcare are the most demanding.

**Order of work:** e-commerce first, then membership and banking. Healthcare is set aside for now because it is harder to serve; its scenarios stay here to test the design. The [research notes](05-research-notes.md#which-sectors-are-most-affected-by-breaches-q17) give the breach figures and reasoning.

## Participants

| Participant | Role | Example |
| --- | --- | --- |
| **Customer** | The individual whose personal data is protected. Used throughout for any such person, whatever the sector calls them | Bank customer, patient, member, shopper |
| **PDP platform** | Holds the vault, issues tokens, decides on lookups, contacts and verifies customers | This project |
| **Connected platform** | Any system that holds tokens in place of personal data | Bank, hospital, membership system, e-commerce site, delivery platform |
| **Portal** | A connected platform's website or app, made up of a backend and a part running on the customer's device | Online banking, patient portal, shop account page |
| **PDP operator** | People who run the PDP platform. They cannot see customers' data, except for customer support and manual reviews | Operations and support staff |
| **Platform staff** | People working for a connected platform | Bank teller, nurse, front-desk staff, support agent, courier |

## Customer accounts and identity verification

Each customer has their own account with the PDP platform and deals with it directly. The account holds their personal data, including identity information, and the PDP platform verifies who they are.

| Level | What is verified | How |
| --- | --- | --- |
| **1. Contact** | Email address or phone number | The customer shows they control it |
| **2. Identity** | The customer is the person on their identity document | Video liveness check, with biometrics compared to the document |
| **3. Address and financial** | Verified identity, plus address and credit or debit standing | Address and geolocation checks, and authorisation checks |

Address and financial checks were first described as separate levels 3 and 4. They are treated as one level for now, and could be split later if platforms need only one of them.

Connected platforms rely on these checks instead of repeating them. Each decides what it needs:

| Platform | Levels likely needed |
| --- | --- |
| E-commerce site | 1, or none for a low-risk one-time order |
| Bank | 2, and 3 for services that need it |

How the levels work:

- **Collected when needed.** A customer may hold only some levels. When a platform needs one the customer lacks, the PDP platform carries out the extra steps.
- **Each platform decides how recent a check must be.** It sees when the level was last verified. If that is too long ago for its needs, it asks the PDP platform to verify again.
- **Results are shared, evidence is not.** A platform learns whether a level was met and when. It does not receive the video, biometrics or documents behind it **(A12)**.
- **Biometrics have one purpose.** They are kept by the PDP platform so that identity can be verified again periodically, and are used for nothing else. Only the biometric data needed for matching is kept; the original video and document images are deleted after the check. The one exception is a document that a platform must keep by law (see [below](#documents-a-platform-must-keep-by-law)).
- **Biometrics are not forced on anyone.** A customer can choose a manual review instead. The platform is told that biometrics were not provided, and decides whether to proceed.

What the level 3 checks involve exactly is still to be settled in [Q22](04-open-questions.md#identity-verification).

## What PDP operators can see

Operators keep the platform running. They do not need to know who the customers are or which platforms they use, so the design must prevent them from finding out.

- **No direct access.** Operators cannot look up a customer's data, or see that a person uses a particular bank, clinic or club.
- **Segmentation without viewing.** The system may use age and preferences to choose who receives marketing. Operators see totals, never the people or their details.
- **Exception 1: customer support.** When a customer asks for help and their identity has been verified, an operator may see what is needed to help that customer, such as whether a message was delivered. Access is limited to that customer and that request, ends with it, and is recorded **(A28)**.
- **Exception 2: manual review.** Trained reviewers may see a document when an automatic check cannot decide, or when someone proves they can act for another person. This can happen before the customer is verified. Reviewers see only that case, are separate from the staff who run the systems, and every view is recorded **(A37)**.

## What happens to messages

The PDP platform processes message content and then discards it. It does not build up an archive of what platforms and customers say to each other.

- Email and SMS content is discarded once sent. Only the delivery status is kept.
- A message to be opened in the PDP app is kept until it is read or expires **(A33)**.
- Because content is discarded, operators normally have only the delivery status to look at, even when supporting a verified customer.

This covers messages passing through the PDP platform. Notes that a platform collects itself, such as a gift message typed at checkout, stay with that platform and may contain personal details. Platforms should ask only for what they need and warn customers not to include them.

## Joining as a platform

Every platform goes through onboarding. The more sensitive the data it needs, the stricter the process **(A29)**:

| Access tier | What the platform can do | Onboarding | Compliance |
| --- | --- | --- | --- |
| **Basic** | Send messages and marketing through the PDP platform. No lookups | Open to any business; minimal information | Self-declaration |
| **Standard** | Look up everyday details for a small number of customers | Business checks, a stated purpose for each item, and evidence checked before access | Contract and declaration, with spot checks |
| **High** | Use identity documents, financial or health-related data, or look up everyday details in large volumes, as delivery companies do | Full review before approval | Independent audit, with results uploaded to the PDP platform |

Basic is not free of checks. Without confirming that the business is real, scammers could use the PDP platform to send convincing messages. Customers must also still have agreed to marketing **(A15)**.

Every platform that looks up data has limits on how many lookups it can make. Each lookup is tied to a named person, such as a courier and their route. One user or depot can be suspended without stopping the whole platform.

Access tiers describe platforms. They are separate from verification levels, which describe customers.

## Documents a platform must keep by law

Some platforms, such as banks, may have to keep a copy of an identity document. There are two ways to do this without an ordinary copy sitting in the bank's systems:

| | A. Kept in the vault | B. Encrypted copy at the bank |
| --- | --- | --- |
| Where the document is | PDP platform | Bank, but unreadable on its own |
| How the bank opens it | Looks it up with its token | Gets the key from the PDP platform |
| If the bank's data is stolen | Nothing to steal | The copy is unreadable without the key |
| When it is no longer needed | Deleted from the vault | Bank deletes its copy; destroying the key makes any leftover copy unreadable |
| Best suited to | Most cases | Where the law says the bank must hold the document itself |

Option A is the default and B the fallback **(A25)**. In both, the document is kept only for the platform that needs it, follows that platform's retention period, and every opening is recorded. Whether regulators accept each option needs legal advice.

## Closing an account and retention

When a customer closes their account, they choose between:

- **Delete now.** Everything is deleted, except what a law requires to be kept.
- **Keep for a while.** The data is kept for a short **retention period** in case they want to reopen the account, then deleted.

In both cases **biometrics are deleted at closure,** unless a law requires them **(A17)**. The customer is told what is still held, for whom, and the date it will be deleted.

- **Configurable.** The period depends on the customer's location and on the platforms using the data.
- **It also applies to leaving one platform.** The customer's PDP account and other platforms carry on as normal.
- **Data belongs to the platforms that use it.** Each item is linked to the platforms that need it, and deleted when the last of their periods ends. An item used only by one platform goes when that platform's period ends, even if the customer is still active elsewhere. An item may be kept for a platform only while that platform still has its own reason for it, which the customer has been told.
- **Each platform's own period decides reopening.** Once a platform's period has ended, the account cannot be reopened for that platform, even if the data is still held because of another.
- **Longer retention is internal.** A platform is not told that data is still held for another platform. The customer is told.
- **Records of lookups are kept separately.** They show who looked up what, not the data itself. They have their own period, which the customer is told about, because deleting them would remove the evidence needed after a breach **(A38)**.

Example, with made-up periods, for a customer whose data is used by platforms in Singapore (30 days) and Malaysia (90 days):

| Days since closing | Reopen for Singapore platform? | Reopen for Malaysia platform? | Data used only by Singapore | Data used by Malaysia or both |
| --- | --- | --- | --- | --- |
| 0 to 30 | Yes | Yes | Kept | Kept |
| 31 to 90 | No | Yes | Deleted | Kept |
| After 90 | No | No | Deleted | Deleted |

[UC-16](03-use-cases.md#uc-16-close-and-reopen-an-account) shows the flow, and [Q23](04-open-questions.md#account-closure-and-retention) lists what is still open.

## Hosting and resilience

- **Highly resilient.** The PDP platform runs across more than one cloud provider, so that the loss of one does not stop the service. The pilot may start with one provider.
- **A target set before the pilot.** This states how often the service may be unavailable, and how fast it must recover.
- **Close to the customer.** Edge computing keeps response times short. Edge locations must not hold personal data outside the country it has to stay in **(A20)**.
- **In-country where required.** If data must stay in a country, it is hosted in a data centre there.
- **Cloud first.** The service starts on public cloud and may move to its own infrastructure as it grows.

**If it is unavailable anyway,** or a platform loses its connection, what happens depends on what the platform uses it for:

| Situation | Approach |
| --- | --- |
| Marketing and other messages that can wait | Wait and retry |
| A shop taking orders | Reduced mode: take the order, and confirm the delivery details when the service returns |
| Work is under way and cannot pause, as with a courier on a route | Load the day's addresses in advance and delete them at the end of the day |
| Waiting could harm someone, as with patient care | Retrieve the data in advance and keep a temporary local copy, or run a local mirror for critical systems |

A **temporary local copy** is an exception to P5, with limits **(A30)**: only for that day's deliveries, or people currently in the platform's care or expected soon, only the details needed, encrypted, recorded, and deleted when the need ends, such as at the end of the day or at discharge.

A **local mirror** would hold more data for longer, so it needs its own plan. It is for later, since healthcare is not in the first releases.

## Who is responsible for what

The PDP platform has duties of its own, not only the platforms that connect to it. This split is a starting point for a lawyer to confirm in each country.

| Activity | Mainly responsible |
| --- | --- |
| Customer accounts, the vault, identity verification, retention | PDP platform |
| Choosing marketing audiences by age and preferences | PDP platform and the platform that asks |
| Sending messages | The platform that asks. The PDP platform may also count as a sender |
| Looking up data and using it | The platform that looks it up |
| Business records kept beside a token | The connected platform |
| Documents kept because of a law | The platform the law applies to, with the PDP platform storing them for it |

The PDP platform commits to:

- a yearly independent audit and security test, with results shared with connected platforms
- a named data protection officer
- telling affected platforms quickly about a breach (UC-26)
- accepting liability for its own failures, with limits and insurance set out in contracts
- giving each platform access to its own lookup records
- **one place for customers to complain,** with a phone number, a response time and details of the regulator. The shop owns problems with an order from start to finish; the PDP platform owns problems with personal data

## National ID numbers

A national ID number, such as an NRIC number, is never used as a login, a way to verify a caller, or a way to look someone up. This applies to partial numbers too. One is collected only where a law requires it or a high level of certainty about identity is needed, and the legal reason is recorded each time.

## Marketing rules

- Consent is separate for each platform and each channel, such as email or SMS. It is off by default, and is not part of signing up.
- Evidence of consent is kept, and Do Not Call registers are checked where they apply.
- Every message names the sender and has a way to unsubscribe.
- Children are not included in marketing by default.

## Plain language and accessibility

Customers never need to know words such as "token", "vault" or "secure enclave". They see "your saved details", "this phone" and "deleted on 30 January". In Singapore the service is planned in English, Chinese, Malay and Tamil, with large text, screen reader support and a phone option.

## Principles

| ID | Principle |
| --- | --- |
| P1 | **One home for personal data.** It is stored in readable form only in the PDP platform. |
| P2 | **No transfer between platforms.** Platforms exchange tokens, never personal or identifiable information. The one exception is a recipient that is not connected to the PDP platform (see below). |
| P3 | **Only as needed.** Each lookup returns only what the task requires. |
| P4 | **No global token.** Every token is specific to the platform it was issued for, and is useless to any other. |
| P5 | **Look up, don't store.** Platforms authorised to look up data may use it but not keep it. The exceptions are limited temporary local copies to cover outages, and documents that must be kept by law. |
| P6 | **Reveal only on the customer's own device.** A portal shows personal data only to the customer it belongs to. Their browser or app gets it directly from the PDP platform. It never passes through the portal's backend and the portal's own code cannot read it. |
| P7 | **PDP handles contact.** Emails and other messages to customers are sent by the PDP platform. |
| P8 | **PDP handles identity checks.** One-time passwords (OTPs), identity challenges and all verification levels are run by the PDP platform. |
| P9 | **Every lookup is accountable.** Who looked up what, when and why is recorded. **(A1)** |
| P10 | **Operators cannot look.** People who run the PDP platform cannot see customers' data or which platforms they use, except to support a verified customer or carry out a manual review. |

## What counts as personal data

Working definition **(A2)**: anything that identifies, locates or contacts an individual, such as name, postal address, phone number, email address, date of birth, government ID numbers, identity documents and biometrics.

Each platform keeps its own business records, such as bank transactions, medical records, membership history or orders, linked to a token rather than to a name **(A11)**. Where needed, the vault can also hold sensitive items for a sector, such as allergies, account numbers or insurance numbers. These are linked to the platform they belong to and follow its retention period.

Removing the name does not make such records harmless. A rare diagnosis, a pattern of transactions or a free-text note can still identify someone, so these records remain sensitive and still need protecting (see [Q3](04-open-questions.md#data-and-scope)).

## Recipients that are not connected

The aim is an ecosystem in which every party uses tokens. Until then, some recipients, such as a payment network or customs authority, will still need actual personal data.

A platform with lookup rights may look up the data and pass it on, if it:

- uses the data only for that task and does not store it
- has a binding contract, and has declared its compliance with these rules
- names the recipient, the country and the purpose each time
- is audited where its [access tier](#joining-as-a-platform) requires it, with the result uploaded to the PDP platform
- accepts responsibility if the data leaks from its side. This does not remove the PDP platform's own duty to protect the data it holds

The PDP platform records each lookup, which helps trace a leak. It is evidence rather than proof, because several platforms may have looked up the same data. The PDP platform also cannot control what the recipient keeps.

## If something goes wrong at the PDP platform

- **Breach.** UC-26 covers who assesses it, who is told and by when, and how affected tokens are replaced.
- **Demands from authorities.** Data is released only for a valid legal order, limited to what the order covers, and every request is recorded.

## Who pays

Connected platforms pay according to use. Customers never pay. Marketing fees should not become the main income, because that would reward sending customers more marketing.

## Scope

**Covered now:** the concept, token behaviour, and use cases common to all sectors, and specific scenarios from e-commerce, banking, healthcare and membership.

**First version (pilot):**

- 3 to 5 independent shops in Singapore, starting with one, for 8 to 12 weeks. The likely buyer is a mid-sized brand that sells directly to customers.
- One-time checkout is the default, with an account offered after purchase.
- Couriers do not need to be connected. The PDP platform books them through their existing systems with a normal label, so the address is visible on the parcel. The courier should print the label at collection or drop-off, because a label printed by the shop would put the address in the shop's systems. QR labels follow once a courier joins.
- No identity checks above level 1, marketing broadcasts, banking or healthcare.
- Before the full software specification, about 20 shops are interviewed to see whether they would pay (see [Review findings](06-review-findings.md#suggested-pilot)).

**First markets:** Singapore or Malaysia. Singapore first is recommended (see the [research notes](05-research-notes.md#what-do-singapore-and-malaysia-require-q2-q23-q25)). Retention periods, breach deadlines, invoice rules and hosting location are settings for each country, not fixed in the design.

**Covered in the [software specification](../spec/README.md):** architecture, APIs, data schemas, cryptography, technology choices, performance targets and deployment.

## What this does not solve

- **People can copy what they see.** A courier who sees an address can write it down. The platform can limit and record what is revealed, but preventing copying also needs contracts and audits.
- **Devices reveal information by themselves.** Connected platforms still see IP addresses, cookies and device details, which can help identify someone. The PDP platform does not hide these. The compliance declaration limits how they may be used, and shops can ask for a fraud signal instead of collecting more data **(A36)**.
- **Risk is concentrated.** One vault means fewer copies, but a breach or outage there affects every connected platform. Its security and availability must be exceptional, all the more because it holds identity documents and biometrics, and a face cannot be changed like a password.
