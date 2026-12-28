---
title: Kenyan Dating App Investigation
status: concluded
started: 2026-12-22
ended: 2026-12-28
category: product-investigation
location: Kenya
platforms:
  - Tinder
  - Bumble
  - Boo
  - Pendova
tags:
  - privacy
---

# Kenya's Dating Apps: A First-Hand Investigation

![Kenya's Dating Apps banner](assets/banner.svg)

| | |
|---|---|
| **Platforms** | Tinder, Bumble, Boo and Pendova |
| **Experiment period** | 22–28 December 2026 |
| **Locations** | Naivasha and Kiambaa / Muguga |
| **Accounts** | Same name, age and photographs across all four |
| **Status** | Experiment concluded |
| **Prepared** | 28 December 2026 |

> **At a glance:** 18 recorded Likes · 2 confirmed matches · 2 Boo conversations · 4 platforms tested

---

## Contents

- [Executive summary](#executive-summary)
- [Sign-up screens](#sign-up-screens)
- [Purpose and scope](#purpose-and-scope)
- [Methodology and limitations](methodology.md)
- [Recorded activity and statistics](statistics.md)
- [Platform-by-platform observations](#platform-by-platform-observations)
- [Incoming likes and subscription prompts](#incoming-likes-and-subscription-prompts)
- [Profile presentation and authenticity](#profile-presentation-and-authenticity)
- [Monetisation and the free experience](#monetisation-and-the-free-experience)
- [Passing on profiles and account deletion](#passing-on-profiles-and-account-deletion)
- [Technical observations: scrcpy](#technical-observations-scrcpy)
- [How each platform is supposed to work](#how-each-platform-is-supposed-to-work)
- [Comparative assessment](statistics.md#comparative-assessment)
- [What the experiment suggests](#what-the-experiment-suggests)
- [Implications for a future dating platform](#implications-for-a-future-dating-platform)
- [Overall conclusion](#overall-conclusion)
- [Confirmed figures and evidence status](statistics.md#confirmed-figures-and-evidence-status)
- [Reporting principles](methodology.md#reporting-principles)

---

## Executive summary

This investigation documents a first-hand comparison of four dating platforms used in Kenya: Tinder, Bumble, Boo and Pendova.

The experiment looked beyond the number of Likes received. It also considered profile presentation, conversations, visible Premium membership, free-tier restrictions, the experience of passing on profiles, account deletion and the general quality of the user experience.

The final recorded Like totals were:

| Platform | Likes received | Confirmed matches | Other interactions |
|---|:---:|:---:|---|
| **Tinder** | 5 | 1 | No conversations |
| **Bumble** | 3 | 0 | No conversations |
| **Pendova** | 7 | 0 | No conversations |
| **Boo** | 3 | 1 | 2 conversations initiated independently of Likes; 1 additional connection reported, relationship to those conversations unclear |

Across the four platforms, this gives **18 recorded Likes** and **2 confirmed matches**: 1 on Tinder and 1 on Boo. Boo also had two conversations initiated independently of its incoming Likes. Tinder, Bumble and Pendova had no conversations. Pendova recorded the most Likes but no matches or conversations, and Bumble also had no matches or conversations. These figures should not be combined into a single “success” count: Likes, matches, connections and conversations measure different things.

> [!TIP]
> **The main impression:** Engagement, perceived profile quality, meaningful interaction and user experience are not the same thing. Pendova recorded the most Likes, while Tinder and Bumble were assessed as having more physically attractive profiles and Boo and Pendova as average — the main point was that there were more attractive people on Tinder and Bumble. Boo generated two independently initiated conversations. Each platform presented different strengths and frustrations.

> [!NOTE]
> **Scope note:** This is a personal comparative case study, not a representative survey of Kenyan dating-app users or a controlled test of each platform's algorithm.

> [!IMPORTANT]
> **Privacy tag:** This investigation is published with both the author's privacy and the privacy of ordinary users on the apps in mind. Any further screenshots of the author using the apps, or of in-app processes, will only be shared with identifying details removed. Other people's profile photographs, names, usernames and messages are not published without consent.

## Sign-up screens

Screenshots captured during sign-up for Boo, Tinder and Bumble. Pendova is not shown here.

| Boo | Tinder | Bumble |
|:---:|:---:|:---:|
| <img src="boo.png" alt="Boo sign-up screen" width="220"> | <img src="tinder.png" alt="Tinder sign-up screen" width="220"> | <img src="bumble.png" alt="Bumble sign-up screen" width="220"> |
| <sub>Boo sign-up</sub> | <sub>Tinder sign-up</sub> | <sub>Bumble sign-up</sub> |

## Purpose and scope

The purpose was to examine what using popular dating apps in Kenya actually feels like, rather than relying only on app-store descriptions, marketing claims or online reviews.

The investigation was also intended to inform a possible future dating platform, Stack Trace. However, the findings are useful as a standalone examination of the existing apps and should not be treated simply as an advertisement for a proposed competitor.

The investigation covered:

- Initial activity and incoming Likes.
- Matches, connections and conversations.
- Profile photographs and presentation.
- Visible Premium membership and monetisation.
- Free-tier browsing restrictions and how incoming Likes are shown.
- Passing on profiles and feedback prompts.
- Account deletion and exit friction.
- Screen mirroring behaviour using scrcpy.
- Potential lessons for safer and more user-centred dating products.

## Methodology and limitations

See [methodology.md](methodology.md) for locations, account start dates, profile consistency, important limitations and reporting principles.

## Recorded activity

See [statistics.md](statistics.md) for final recorded figures, totals, the comparative assessment and the evidence status of each claim.

## Platform-by-platform observations

| Platform | Notes |
|---|---|
| [4.1 Tinder](platforms/tinder.md) | Likes, 1 match, incoming-like visibility, attractive profile pool, deletion |
| [4.2 Bumble](platforms/bumble.md) | Likes, blurred incoming likes, attractive profile pool, deletion |
| [4.3 Boo](platforms/boo.md) | Likes, 1 match, 2 conversations, finite swipes, passing prompt, deletion |
| [4.4 Pendova](platforms/pendova.md) | 7 Likes, face in like notifications, swipe limit, deletion |

## Incoming likes and subscription prompts

What a free user can see before paying differed sharply between the four apps:

| Platform | What incoming likes showed |
|---|:---:|
| **Tinder** | The age of people who had liked you |
| **Bumble** | Just a blur, plus whether the person had been recently online |
| **Boo** | The name; Boo also showed everyone who had interacted with you and everyone you had interacted with, though their faces were blurred on that page |
| **Pendova** | The face in like notifications, but blurred inside the app |

On **Bumble and Tinder**, subscriptions were not forced in your face during ordinary swiping. Prompts appeared when you pressed Super Like or were likely to exhaust your like swipes, and they really reared their head when you went to view your likes — that is how they get you.

## Profile presentation and authenticity

A recurring theme during browsing was the way users present themselves through photographs.

It is worth keeping three separate concepts distinct:

- **Profile attractiveness:** The user's personal assessment of the profiles encountered.
- **Image authenticity:** Whether a photograph genuinely represents the person.
- **Identity verification:** Whether the account belongs to the person claiming to own it.

These are three different issues. A verified account does not automatically mean every photograph is authentic.

### AI-generated or AI-altered photographs

The user repeatedly encountered profile photographs that appeared to be AI-generated or heavily AI-enhanced across the four apps and across two locations, Naivasha and Kiambaa / Muguga.

This raises questions about authenticity and verification:

- Does a verification process establish that the person is real, or that every photograph represents them accurately?
- Can a profile pass selfie verification while still using synthetic or heavily altered photographs elsewhere?
- What level of editing should be disclosed?
- How reliably can users distinguish a synthetic image from a real but heavily edited photograph?

A photograph that looks AI-generated should not automatically be labelled as synthetic. Visual suspicion is not proof. The report should distinguish between fully generated images, AI-assisted editing, ordinary retouching and photographs that simply look unusual.

### Duck-face poses and butt-focused photographs

The user observed that duck-face poses and two or more butt-focused photographs were prevalent in a substantial amount of profiles across the apps.

> [!WARNING]
> **Observation caveat:** This is a subjective browsing observation, not a measured statistic or a formal sample of Kenyan dating profiles. It may reflect common selfie conventions and social-media presentation habits, but the experiment did not establish why people choose these photographs, and the intent behind an individual image cannot be reliably inferred from it.

### Lifestyle signalling

The user also noticed profiles featuring beach trips, expensive-looking accommodation, Kilimani stays and other lifestyle-oriented settings.

This raises a broader question about aspirational presentation and the role of perceived wealth or lifestyle in dating. Photographs of expensive-looking experiences do not establish a person's actual income or financial circumstances.

## Monetisation and the free experience

The experiment surfaced several areas where the free experience and paid features deserve closer examination.

### Visible Premium membership

Pendova appeared to have more users displaying Premium membership than the other platforms.

This is worth recording, but it is not a subscriber-rate comparison. The apps may display paid status differently, and the total number of users on each platform is unknown.

### Restrictions on basic discovery

Pendova's swipe limit affected both Likes and Passes. This is a notable design choice because passing on a profile is part of ordinary discovery, not simply an optional premium interaction.

Boo also had a finite number of swipes, which could be replenished by buying Boo Infinity or by answering the question of the day.

A fair comparison would need to document:

- The number of free actions allowed.
- Whether Likes and Passes share the same allowance.
- When the allowance resets.
- What paid tiers change.
- Whether users can still access existing conversations and connections.

### Engagement versus value

The experiment does not establish which platform offers the best value for money. More visible Premium badges or more incoming Likes do not necessarily mean that users are getting better dating outcomes.

A useful consumer-focused comparison would look at what each paid tier actually unlocks, what remains available for free, and whether the paid features materially improve the user's ability to make meaningful connections.

## Passing on profiles and account deletion

The ability to reject a profile and the ability to leave a platform are both parts of user autonomy.

### Passing on a profile

A passing-on-profile prompt appeared once on Boo during a session of heavy left-swiping. It did not show up anywhere else, and no mandatory reason or written explanation for passing on a profile was confirmed on any of the four apps.

### Deleting an account

| Platform | Deletion experience |
|---|---|
| **Tinder** | Up to two pages: a reason step where giving a reason was not required, then a confirmation page asking whether the user truly wanted to delete. The user described this as great. |
| **Bumble** | Up to two pages: a reason step where giving a reason was not required, then a confirmation page asking whether the user truly wanted to delete. The user described this as great. |
| **Boo** | Multiple pages, with clearly labelled buttons and no reason required. |
| **Pendova** | Required the user to select a reason for deleting the account and then provide a written explanation of at least 50 characters; described as particularly frustrating. |

Account deletion should be secure and deliberate, but the process should also be clear and proportionate. A confirmation step can prevent accidental deletion. Repeated steps or mandatory explanations may create friction.

The investigation cannot establish whether any app intended to discourage deletion. That would require further evidence, such as repeatable tests, documented interface flows, policy disclosures or statements from the companies.

## Technical observations: scrcpy

The user used scrcpy to mirror and control an Android device from a PC.

Observed behaviour:

- **Tinder:** displayed normally.
- **Bumble:** displayed normally.
- **Boo:** displayed a black screen.
- **Pendova:** displayed a black screen.

![Pendova displayed through scrcpy (black screen)](pendova-scrcpy.png)

One possible explanation is that Boo and Pendova use Android screen-capture restrictions such as secure-window flags. A compatibility issue is another possibility. The cause was not verified.

> [!CAUTION]
> This behaviour should not be described as a confirmed security vulnerability. It may be a deliberate privacy or content-protection measure.

Any further security testing should be limited to accounts and systems the tester is authorised to assess. A legitimate bug-bounty finding would need to demonstrate an in-scope security impact, not merely an inability to mirror an app's screen.

## How each platform is supposed to work

The sections below combine **sourced product background** (how each app describes or is documented as working) with **the user's first-hand observations**. Sources are linked in each platform file; product descriptions are not treated as proof of how the recommendation algorithms actually behave in Kenya.

| Platform | Core design | First-hand notes |
|---|---|---|
| [Tinder](platforms/tinder.md) | Location-based swipe deck; mutual Likes create a match; Gold/Platinum unlock the Likes You grid and unlimited Likes | More attractive people; shows the age of people who liked you; subscription prompts appear when viewing likes |
| [Bumble](platforms/bumble.md) | Swipe to match, historically women-first messaging (evolved in August 2026); Premium unlocks the full Liked You list | More attractive people; incoming likes shown as a blur plus recently-online status |
| [Boo](platforms/boo.md) | Personality/quiz-based matching plus interest communities; free daily soul cap, Boo Infinity for unlimited loves | Names shown for likes; finite swipes replenished via Boo Infinity or question of the day |
| [Pendova](platforms/pendova.md) | Swipe, match and chat, with WhatsApp number unlocking and paid Premium, Boost and Spotlight features | Most Likes but no matches or conversations; face shown in like notifications, blurred in-app |

## Comparative assessment

See [statistics.md](statistics.md#comparative-assessment) for the full side-by-side comparison.

## What the experiment suggests

The strongest finding is not that one app is definitively better than the others. It is that the platforms appear to differ across several dimensions that users often treat as if they were one thing.

### Attraction is not engagement

The user preferred the profile pool on Tinder and Bumble, where there were more physically attractive people; Boo and Pendova were assessed as average. Pendova, however, generated the highest number of incoming Likes. Those are different measures.

### Likes are not conversations

Pendova recorded seven Likes with no matches or conversations, and Bumble recorded three Likes with no matches or conversations, while Boo recorded three Likes, one match and two conversations initiated independently of those Likes. Tinder recorded five Likes and one match, with no conversations. A platform's usefulness cannot be judged from incoming Likes alone.

### Engagement is not satisfaction

Pendova generated the highest Like count but also drew the strongest criticism around its swipe and deletion flows.

### Monetisation is not proof of value

More visible Premium memberships may indicate stronger paid-feature visibility or a different user mix. It does not establish subscriber penetration or better outcomes. On Tinder and Bumble, the subscription prompt shows up most pointedly exactly when you want to see who liked you.

### User autonomy matters

Passing on profiles and deleting an account should be straightforward. Tinder and Bumble show that a short, clear deletion flow with a confirmation step is workable; Pendova's mandatory written explanation and Boo's multi-page flow create more friction.

## Implications for a future dating platform

The findings suggest several product principles worth considering for Stack Trace or any future dating platform.

1. **Do not restrict the ability to pass.** Users should be able to decline a profile without being forced to spend a limited Like allowance.
2. **Make incoming interest transparent.** Explain clearly what users can see for free and what requires payment.
3. **Treat verification as more than a badge.** Clearly explain what has been verified, and distinguish identity verification from photo authenticity.
4. **Make conversations easy to start.** Do not optimise the product around Likes alone.
5. **Avoid unnecessary feedback friction.** Optional feedback can help improve recommendations without interrupting every ordinary pass.
6. **Make account deletion clear and proportionate.** Explain consequences, ask for deliberate confirmation, and avoid unnecessary hurdles.
7. **Design safety features around consent.** Location sharing and date-safety tools should be explicit, time-limited, revocable and controlled by the people sharing their information.
8. **Measure meaningful outcomes.** Track conversations and user-reported experience, not just swipes, Likes or time spent in the app.

These are product hypotheses informed by a small first-hand investigation. They should be validated with more users before being treated as established market requirements.

## Overall conclusion

The four platforms demonstrate that engagement, perceived profile quality, meaningful interaction and user experience are not the same thing.

Pendova recorded the most Likes, but no matches or conversations, and Bumble also recorded no matches or conversations. Tinder and Bumble were assessed as having more physically attractive profiles, with Boo and Pendova assessed as average — the main point was that there were more attractive people on Tinder and Bumble. Boo produced one match and two conversations initiated independently of incoming Likes, while Tinder had one match and no conversations. Pendova's mandatory explanation and Boo's multi-page flow stood out for different kinds of deletion friction, while Tinder and Bumble had short, clear deletion flows.

None of these observations is enough to declare a universal winner. The experiment was limited in duration, geography, sample size and exposure data. Nevertheless, it provides a useful first-hand account of how these apps behaved for one user in the Kenyan market during December 2026.

The most useful question is therefore not simply, “Which app got the most Likes?”

It is:

> **Which platform gives people the best overall experience of discovering others, expressing interest, starting conversations, staying safe, and remaining in control of their own accounts?**

That is the question this investigation raises—and the standard a better dating platform should try to meet.

---

[Back to experiment README](README.md) · [Back to randombs](../../README.md)
