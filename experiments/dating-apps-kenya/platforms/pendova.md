---
title: Pendova
status: concluded
started: unknown (added during the experiment)
ended: 2026-12-28
category: product-investigation
location: Kenya
platforms:
  - Pendova
tags:
  - privacy
---

# Pendova

[Back to investigation](../investigation.md) · [Back to experiment README](../README.md) · [Methodology](../methodology.md)

## How Pendova is supposed to work

*Sourced product background. This describes the published product design, not a verified account of how the algorithm behaves in Kenya.*

Pendova is a swipe-to-match app built around moving conversations to WhatsApp: its own site describes a flow of Discover, Connect, Chat ("Unlock Whatsapp Numbers and continue the conversation there") and Meet ([Pendova](https://www.pendova.com); [How it works](https://www.pendova.com/how-it-works)). Accounts sign in with a WhatsApp number, and Pendova offers selfie-based profile verification plus privacy settings controlling how and when your WhatsApp number is shared ([Pendova: Safety](https://www.pendova.com/safety)).

Paid options listed in Pendova's FAQ include **Pendova Premium, Boost, Spotlight and a WhatsApp Plan** ([Pendova FAQs](https://www.pendova.com/faqs)). As with Boo's verification, a verified badge indicates an identity check, not that every photograph on a profile is genuine.

## First-hand observations

### Recorded activity

- **7 Likes.**
- **No confirmed matches or conversations.**

### Incoming likes

- Like notifications **showed the face** of the person who liked you.
- **Inside the app, the face was blurred.**

### Premium visibility

- The user observed **more people displaying Premium membership** on Pendova than on the other apps. This is a visual observation, not a verified comparison of subscriber rates. Visible Premium indicators do not reveal the percentage of users who pay.

### Free-tier restrictions

- The user encountered a **swipe limit that prevented both liking and passing on profiles**. In other words, the restriction affected both sides of the basic discovery action, rather than only limiting Likes.
- This is worth examining as a product-design and monetisation decision. The exact reset period and the full relationship between the restriction and paid plans would need to be documented before making stronger claims.

### Profile assessment

- The user assessed Pendova as having **average** profile attractiveness, lower than Tinder and Bumble.

### Account deletion

- The user described Pendova's deletion process as **particularly frustrating**.
- Pendova required the user to **select a reason for deleting the account** and then provide a **written explanation of at least 50 characters**.

This can be documented as an observed source of friction. It does not, by itself, establish the platform's intention or prove that the process is designed to prevent users from leaving.

### Technical observation

- When using scrcpy to mirror the Android device to a PC, Pendova displayed a black screen. See [Technical observations: scrcpy](../investigation.md#technical-observations-scrcpy).

## Interpretation

Pendova recorded the highest Like count in the experiment, but no confirmed matches or conversations, and also attracted some of the strongest usability criticisms. This contrast is one of the most interesting findings: higher engagement on one metric does not necessarily mean a better overall user experience.

> [!IMPORTANT]
> **Privacy:** No screenshots of other users' profiles, names or messages are published here. Future screenshots of in-app processes will be shared only with identifying details removed.

---

[Back to investigation](../investigation.md) · [Back to experiment README](../README.md)
