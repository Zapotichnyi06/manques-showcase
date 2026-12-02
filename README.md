<h1 align="center">Manques.</h1>

<p align="center">
  <strong>Live together, no matter the distance.</strong><br />
  A social app built around everyday moments and the people who matter.
</p>

<p align="center">
  <a href="https://apps.apple.com/fr/app/manques/id6761126845">Download on the App Store</a>
  &nbsp;·&nbsp;
  <a href="https://manques.app/">Explore Manques</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Zapotichnyi06">Created by Roman Zapotichnyi</a>
</p>

<p align="center"><strong>iOS available · Android in development</strong></p>

---

## The idea

Distance changes how people share their lives. A quick photo, a voice message, or a small moment from the day can make someone feel closer.

I created Manques to bring those interactions into one place: capture what is happening around you, include your own perspective, and keep the conversation going with friends.

## Moments from Manques

<table>
  <tr>
    <td width="25%"><img src="assets/moment-1.webp" alt="A walk through town, shared on Manques" width="220" /></td>
    <td width="25%"><img src="assets/moment-2.webp" alt="An evening by the Eiffel Tower, shared on Manques" width="220" /></td>
    <td width="25%"><img src="assets/moment-3.webp" alt="A cat by a shop window, shared on Manques" width="220" /></td>
    <td width="25%"><img src="assets/moment-4.webp" alt="A forest walk, shared on Manques" width="220" /></td>
  </tr>
</table>

*Examples of shared moments from the [Manques website](https://manques.app/), showing both camera perspectives.*

[Watch the 12-second gallery preview](assets/moments-preview.mp4) — a sequence using the same website images.

## What people can do

- **Share their world.** Create photo and video posts with front and back camera perspectives, captions, music, places, mentions, and privacy controls.
- **Stay in touch.** Send direct messages, voice messages, and quick notes.
- **Make memories together.** Take part in Daily Moments and Duo Shot experiences with friends.
- **Keep up with friends.** Explore profiles and posts, follow people, and receive activity and message notifications.

## My role

Manques is my own product. My work spans the experience people see and the systems behind it:

- Product direction, interface design, and interaction flows.
- Native iOS development and App Store releases.
- Native Android development, with the Android app still in progress.
- Backend APIs, real-time communication, data, and media integration.
- The public product website and ongoing maintenance.

## Engineering focus

Building a social app involves more than its initial screens. Much of my work goes into what happens when the connection drops, a request finishes late, or the same content appears in several places.

| Challenge | Approach | User-facing goal |
| --- | --- | --- |
| Publishing on an unstable connection | A persistent photo publishing queue, visible progress, retry controls, and reconciliation after uncertain submissions. | Keep pending work understandable and avoid duplicate posts when recovering from interruptions. |
| Keeping conversations current | Real-time updates alongside pending-message state and reconnection handling. | Keep sending and retry states clear as connectivity changes. |
| Updating content across screens | Coordinated local state, cache updates, pagination, and explicit loading, unavailable, and error states. | Keep feeds, profiles, and shared content consistent after changes. |

### System overview

```mermaid
flowchart TD
    IOS["iOS app · Swift / SwiftUI / UIKit"]
    ANDROID["Android app · Kotlin / Jetpack Compose<br/>In development"]
    LOCAL["On-device state, cache and pending work"]
    API["Application APIs · Next.js / Node.js"]
    LIVE["Real-time communication · Socket.IO"]
    DATA["Application data · PostgreSQL"]
    MEDIA["Media · S3-compatible object storage"]
    WEB["Product website · React / Next.js"]

    IOS --- LOCAL
    IOS <--> API
    ANDROID <--> API
    IOS <--> LIVE
    ANDROID <--> LIVE
    API --> DATA
    LIVE --> DATA
    API --> MEDIA
    WEB -. "Introduces the product" .-> IOS
```

This diagram presents the main responsibilities at a high level.

### Technology in context

| Area | Technologies |
| --- | --- |
| iOS | Swift, SwiftUI, UIKit, AVFoundation |
| Android | Kotlin, Jetpack Compose |
| Web and APIs | TypeScript, React, Next.js, Node.js |
| Real-time communication | Socket.IO |
| Data and media | PostgreSQL, S3-compatible object storage |

## Try Manques

The iPhone app is available on the [App Store](https://apps.apple.com/fr/app/manques/id6761126845). Visit [manques.app](https://manques.app/) to explore the product. Android is in development.

## About this repository

This repository is a public portfolio case study. The application source code is private. It contains only this presentation, selected images already published on the Manques website, and a short gallery video made from those images.

Manques branding and presentation materials remain the property of their respective rights holders.

For collaboration or technical conversations: [Telegram](https://t.me/Zapotichnyi_06) · [Email](mailto:romanzapotichnyi184@gmail.com).
