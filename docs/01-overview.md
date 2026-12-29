# 1. Overview

## Problem

A single online purchase can copy a customer's name, address, phone number and email into the systems of the shop, the delivery company, the messaging provider and the support desk. Each copy can be breached, misused or forgotten, and the customer has little control over any of them.

## Core idea

Personal data is stored once, in the PDP platform's vault. Every other platform stores a token that refers to the customer.

When a platform needs something done that involves personal data, one of three things happens:

1. **Pass on.** The platform hands a token to another platform that will do the work. *The shop asks a delivery company to deliver, without seeing the address.*
2. **Act on behalf.** The PDP platform does the work itself. *The shop asks for an email to be sent, without seeing the email address.*
3. **Look up.** The data is revealed, only because the task cannot be done without it. *The delivery company looks up the address of a parcel it is delivering.*

Looking up is the last resort. Data that is looked up is used and discarded, not stored.

## Participants

| Participant | Role | Example |
| --- | --- | --- |
| **Customer** | The individual whose personal data is protected | A shopper |
| **PDP platform** | Holds the vault, issues tokens, decides on lookups, contacts and verifies customers | This project |
| **Connected platform** | Any system that holds tokens in place of personal data | E-commerce site, delivery platform |
| **Portal** | A connected platform's web interface, made up of a backend and a page running in a browser | A shop's account page |
| **Platform staff** | People working for a connected platform | Support agent, courier |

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

Order contents, prices and delivery status stay with the connected platform. They can still identify someone if they contain personal details, for example a gift message or a delivery note, so free-text fields need particular care (see [Q3](04-open-questions.md#data-and-scope)).

## Scope

**Covered now:** the concept, token behaviour, and use cases centred on e-commerce, delivery, customer communication and support.

**Left for the software specification:** architecture, APIs, data schemas, cryptography, technology choices, performance targets and deployment.

## What this does not solve

- **People can copy what they see.** A courier who sees an address can write it down. The platform can limit and record what is revealed, but preventing copying also needs contracts and audits.
- **Risk is concentrated.** One vault means fewer copies, but a breach or outage there affects every connected platform. Its security and availability must be exceptional.
