# 2. Token model

A token is a reference to a customer's data in the vault. It contains no personal data itself, and nothing can be worked out from it without the PDP platform **(A3)**.

## Token types

| Token | Issued to | Purpose | Can be stored? |
| --- | --- | --- | --- |
| **Local token** | One connected platform | That platform's lasting reference to a customer | Yes, by that platform |
| **Transfer token** | One named receiving platform | Carries a customer reference from one platform to another | No; it is exchanged for a local token |
| **Portal token** | One browser session of one portal | Lets that browser reveal specific data on screen | No **(A4)** |

Two platforms serving the same customer hold different local tokens. They cannot match their records by comparing tokens.

## Moving a customer reference between platforms

```mermaid
sequenceDiagram
    participant A as Platform A
    participant PDP as PDP platform
    participant B as Platform B
    A->>PDP: Request transfer to Platform B (A's local token, purpose)
    PDP->>PDP: Check A may refer customers to B for this purpose
    PDP-->>A: Transfer token, usable only by B
    A->>B: Transfer token and non-personal details
    B->>PDP: Exchange transfer token
    PDP->>PDP: Confirm the caller is B
    PDP-->>B: B's own local token
    B->>B: Store local token
```

- An intercepted transfer token is useless to anyone except Platform B.
- Platform A never learns Platform B's local token.
- Platform A requests the transfer token from the PDP platform **(A5)**.
- A transfer token works once and expires quickly **(A6)**.

## Lookup rules

Holding a token is not enough to see data. The PDP platform allows a lookup only when all of these are true:

1. **Right holder:** the caller is the platform, or browser, the token was issued to.
2. **Right to look up:** the platform has been granted lookup rights. A platform that only passes tokens on may have none.
3. **Right fields:** only fields needed for the purpose are returned. A courier gets an address, not a date of birth. A nurse confirming identity gets a name and date of birth, not an email address.
4. **Right time:** access is still valid, for example because the delivery, hospital visit or account application is still in progress **(A7)**.

Otherwise the lookup is refused and the refusal is recorded **(A1)**.

## Revealing data in a browser

A portal token is bound to one browser. The browser proves its identity using a key held in a secure enclave (protected storage on the device that the key cannot be copied out of). A portal token copied to another device therefore does not work.

The portal's backend handles only the token. The personal data goes straight from the PDP platform to the browser. [UC-2](03-use-cases.md#uc-2-reveal-personal-data-on-a-portal) shows the full flow.

This protects against a stolen token and a compromised backend database. It does not by itself protect against malicious code in the portal's own page, which could read data once displayed (see [Q8](04-open-questions.md#portal-and-browser)).

## Who holds what

**E-commerce:** a customer orders from a shop that uses a delivery company.

| | Shop | Delivery platform | PDP platform |
| --- | --- | --- | --- |
| Name, address, phone, email | No | Looked up when needed, not stored | **Stored** |
| Order contents | Stored | Only parcel details | No |
| Customer reference | Shop's local token | Delivery platform's local token | Knows both belong to the same customer |

**Healthcare:** a hospital sends a patient's sample to a laboratory.

| | Hospital | Laboratory | PDP platform |
| --- | --- | --- | --- |
| Name, date of birth, contact details | Looked up when needed, not stored | Looked up only if needed, not stored | **Stored** |
| Medical records | Stored | Only the test request and result | No |
| Patient reference | Hospital's local token | Laboratory's local token | Knows both belong to the same patient |
