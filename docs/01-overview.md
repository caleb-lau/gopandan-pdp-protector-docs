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

## Where it applies

The platform is not tied to one industry. The same three patterns apply wherever personal information is used:

| Sector | Pass on | Act on behalf | Look up |
| --- | --- | --- | --- |
| **Banking** | Refer a customer to an insurer or card courier | Send a payment alert | Check identity details when opening an account |
| **Healthcare** | Refer a patient to a laboratory or specialist | Send an appointment reminder | Confirm a patient's identity before treatment |
| **Membership** | Refer a member to a partner club | Send a renewal notice | Show a member's name at the front desk |
| **E-commerce** | Hand a parcel to a delivery company | Send an order confirmation | Show the address to a courier |

Sectors differ in how sensitive their data is and in what the law requires them to keep. Banking and healthcare are the most demanding (see [Q14 and Q15](04-open-questions.md#sectors-and-regulation)).

## Participants

| Participant | Role | Example |
| --- | --- | --- |
| **Customer** | The individual whose personal data is protected. Used throughout for any such person, whatever the sector calls them | Bank customer, patient, member, shopper |
| **PDP platform** | Holds the vault, issues tokens, decides on lookups, contacts and verifies customers | This project |
| **Connected platform** | Any system that holds tokens in place of personal data | Bank, hospital, membership system, e-commerce site, delivery platform |
| **Portal** | A connected platform's web interface, made up of a backend and a page running in a browser | Online banking, patient portal, shop account page |
| **Platform staff** | People working for a connected platform | Bank teller, nurse, front-desk staff, support agent, courier |

## Principles

| ID | Principle |
| --- | --- |
| P1 | **One home for personal data.** It is stored only in the PDP platform. |
| P2 | **No transfer between platforms.** Platforms exchange tokens, never personal or identifiable information. |
| P3 | **Only as needed.** Each lookup returns only what the task requires. |
| P4 | **No global token.** Every token is specific to the platform it was issued for, and is useless to any other. |
| P5 | **Look up, don't store.** Platforms authorised to look up data may use it but not keep it. |
| P6 | **Reveal at the edge.** When a portal shows personal data, the browser gets it directly from the PDP platform. It never passes through the portal's backend. |
| P7 | **PDP handles contact.** Emails and other messages to customers are sent by the PDP platform. |
| P8 | **PDP handles identity checks.** One-time passwords (OTPs) and identity challenges are run by the PDP platform. |
| P9 | **Every lookup is accountable.** Who looked up what, when and why is recorded. **(A1)** |

## What counts as personal data

Working definition **(A2)**: anything that identifies, locates or contacts an individual, such as name, postal address, phone number, email address, date of birth and government ID numbers.

Each platform keeps its own business records, such as bank transactions, medical records, membership history or orders, linked to a token rather than to a name **(A11)**. The PDP platform does not hold them.

Removing the name does not make such records harmless. A rare diagnosis, a pattern of transactions or a free-text note can still identify someone, so these records remain sensitive and still need protecting (see [Q3](04-open-questions.md#data-and-scope) and [Q15](04-open-questions.md#sectors-and-regulation)).

## Scope

**Covered now:** the concept, token behaviour, and use cases common to all sectors, and specific scenarios from e-commerce, banking, healthcare and membership.

**Left for the software specification:** architecture, APIs, data schemas, cryptography, technology choices, performance targets and deployment.

## What this does not solve

- **People can copy what they see.** A courier who sees an address can write it down. The platform can limit and record what is revealed, but preventing copying also needs contracts and audits.
- **Risk is concentrated.** One vault means fewer copies, but a breach or outage there affects every connected platform. Its security and availability must be exceptional.
