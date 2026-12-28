---
title: Boo
status: concluded
started: 2026-12-22
ended: 2026-12-28
category: product-investigation
location: Kenya
platforms:
  - Boo
tags:
  - privacy
---

# Boo

[Back to investigation](../investigation.md) · [Back to experiment README](../README.md) · [Methodology](../methodology.md)

## How Boo is supposed to work

*Sourced product background. This describes the published product design, not a verified account of how the algorithm behaves in Kenya.*

Boo presents itself as a personality-based dating and social app. Sign-up includes a 30-question personality test mapping users to a 16-type framework, and the Match page serves profiles ranked by compatibility; likes are sent as "love" requests, and mutual love creates a match ([Boo FAQ](https://boo.world/faq)). Boo also runs **Universes**, interest-based community feeds where users can post and interact outside the swipe deck.

Free access includes a **finite daily allowance of souls/swipes** (Boo's FAQ cites 30 compatible souls shown each day for free), reset after 24 hours. The limit can be increased through a **Boo Infinity** subscription or by engaging in the community to earn Love and level up crystals, which raises the daily soul allowance; the user's experience was that it could be replenished by buying Boo Infinity or **answering the question of the day** ([Boo FAQ: Matching on Boo](https://boo.world/faq), [Coins, Love, and Crystals](https://boo.world/faq)). Boo Infinity also unlocks seeing who sent you love and unlimited daily souls.

Boo requires account verification before chatting, using a selfie compared against the first profile photo ([Boo FAQ: Verification](https://boo.world/faq)). Verification confirms account ownership, not that every other photograph on a profile is authentic.

## First-hand observations

### Recorded activity

- **3 Likes.**
- **1 match.**
- **2 conversations initiated independently of Likes.**
- **1 additional connection reported** during the experiment; the notes do not establish whether it was separate from the two conversations, so it is not counted as a third conversation or an additional match.

### Incoming likes and interaction history

- Boo showed **the name** of people who had liked you.
- Boo also showed **everyone who had interacted with you and everyone you had interacted with**, but their **faces were blurred** when you opened that page.

### Free-tier restrictions and passing

- Boo had a **finite number of swipes**, replenishable by buying Boo Infinity or answering the question of the day.
- A **passing-on-profile prompt appeared once** during a session of heavy left-swiping. It did not show up anywhere else, and no reason or written explanation was mandatory.

### Profile assessment

- The user assessed Boo as having **average** profile attractiveness, lower than Tinder and Bumble.

### Account deletion

- Boo had **"hella pages"** — multiple pages before deletion could be completed.
- The buttons were clearly labelled and **no reason was required**.

### Technical observation

- When using scrcpy to mirror the Android device to a PC, Tinder and Bumble displayed normally, while Boo and Pendova displayed black screens. This may be related to screen-capture protection or compatibility, but the cause was not confirmed. A black screen alone is not evidence of a security vulnerability.

## Interpretation

Boo is an important reminder that Likes alone do not capture all activity. Its one match and two independently initiated conversations are distinct from its three incoming Likes and should be reported separately. Its personality-matching premise and community features distinguish it from the swipe-first apps, but the multi-page deletion flow and finite swipes were the more memorable parts of the user experience.

> [!IMPORTANT]
> **Privacy:** No screenshots of other users' profiles, names or messages are published here. Future screenshots of in-app processes will be shared only with identifying details removed.

---

[Back to investigation](../investigation.md) · [Back to experiment README](../README.md)
