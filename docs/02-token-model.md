# 2. Token model

A token is a reference to a customer's data in the vault. It contains no personal data itself, and nothing can be worked out from it without the PDP platform **(A3)**.

## Token types

| Token | Issued to | Purpose | Can be stored? |
| --- | --- | --- | --- |
| **Local token** | One connected platform | That platform's lasting reference to a customer, created when the customer joins it. It is random, not calculated from personal data | Yes, by that platform |
| **Transfer token** | One named receiving platform | Carries a customer reference from one platform to another | No; it is exchanged for a local token |
| **Label token** | One named delivery platform | Printed as a QR code on a parcel. Can be scanned many times, until the delivery ends **(A21)** | Yes, on the label |
| **Portal token** | One session of one portal, on one browser or app | Lets that device reveal specific data on screen | No **(A4)** |

Two platforms serving the same customer hold different local tokens. They cannot match their records by comparing tokens, and a token on its own does not identify anyone. The records kept beside it still might, so they need protecting too (see [Overview](01-overview.md#what-counts-as-personal-data)).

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

## Facts instead of data

Sometimes a platform needs an answer, not the data behind it. It can ask for a permitted fact, such as "over 18", to decide which services it may offer. The answer is yes or no where possible, so a date of birth is never revealed. A fraud signal works the same way: the shop learns that an order looks risky, not why **(A36)**. Which facts a platform may ask for is agreed when it joins, and each request is recorded like a lookup.

## Revealing data on a customer's device

Only the customer sees their data on a portal, and only on their own device. Platforms with lookup rights, such as a delivery company, look data up for a task under the rules above, not through a portal **(A22)**.

A portal token is bound to one browser or app. The device proves its identity using a key held in a secure enclave (protected storage on the device that the key cannot be copied out of). A portal token copied to another device therefore does not work.

The portal's backend handles only the token. The personal data goes straight from the PDP platform to the browser. [UC-2](03-use-cases.md#uc-2-reveal-personal-data-on-a-portal) shows the full flow.

This protects against a stolen token and a compromised backend database. To protect against malicious code in the portal's own page, the data should, where possible, be displayed in an area that the page's code cannot read.

**No secure enclave:** the portal shows a QR code. The customer scans it with the PDP app on a phone that has a secure enclave, and sees the data there. The app names the platform and asks the customer to confirm, because a fraudster could send someone a genuine QR code **(A23)**. Customers without such a phone can use another device with a secure enclave, such as a recent laptop or tablet.

### Adding a device

This covers customers who can still sign in. For those who cannot, see [UC-23](03-use-cases.md#uc-23-recover-an-account).

| Situation | How the new device is authorised |
| --- | --- |
| Customer has an enrolled device | Approve a message on that device, or use an OTP or other two-factor authentication (2FA) |
| First device, or no enrolled device available | 2FA, OTP or biometrics |

For customers verified to level 2 or above, an OTP alone should not be enough when no enrolled device is available. Someone who takes over a phone number would receive the OTP and gain the whole account. Biometrics should be required as well **(A32)**. Existing devices and contact details are notified whenever one is added.

## Who holds what

**E-commerce:** a customer orders from a shop that uses a delivery company.

| | Shop | Delivery platform | PDP platform |
| --- | --- | --- | --- |
| Name, address, phone, email | No; shown only on the customer's own device | Looked up when needed, not stored | **Stored** |
| Order contents | Stored | Only parcel details | No |
| Customer reference | Shop's local token | Delivery platform's local token | Knows both belong to the same customer |

**Healthcare:** a hospital sends a patient's sample to a laboratory.

| | Hospital | Laboratory | PDP platform |
| --- | --- | --- | --- |
| Name, date of birth, contact details | Looked up when needed, not stored | Looked up only if needed, not stored | **Stored** |
| Medical records | Stored | Only the test request and result | No |
| Patient reference | Hospital's local token | Laboratory's local token | Knows both belong to the same patient |
