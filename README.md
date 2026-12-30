<h1 align="center">Manques.</h1>

<p align="center">
  <strong>Live together, no matter the distance.</strong><br />
  A social app for iPhone built around shared photos and private conversations.
</p>

<p align="center">
  <a href="https://apps.apple.com/fr/app/manques/id6761126845">Download on the App Store</a>
  &nbsp;·&nbsp;
  <a href="https://manques.app/">Explore Manques</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Zapotichnyi06">Created by Roman Zapotichnyi</a>
</p>

---

## Two friends, one post

On your walk home, you take a photo of the rain on your street. A friend in another city replies with a photo of the view from their kitchen. **Duo Shot** brings both photos together in one post.

I wanted friends to be able to make something together even when their schedules don’t line up. That’s why a Duo Shot invitation gives your friend up to 24 hours to add their photo.

## Through both cameras

You can also use both cameras on one iPhone to capture the view in front of you and your reaction to it.

<table>
  <tr>
    <td width="25%"><img src="assets/moment-1.webp" alt="A walk through town, shared on Manques" width="220" /></td>
    <td width="25%"><img src="assets/moment-2.webp" alt="An evening by the Eiffel Tower, shared on Manques" width="220" /></td>
    <td width="25%"><img src="assets/moment-3.webp" alt="A cat by a shop window, shared on Manques" width="220" /></td>
    <td width="25%"><img src="assets/moment-4.webp" alt="A forest walk, shared on Manques" width="220" /></td>
  </tr>
</table>

[Watch the 12-second gallery preview](assets/moments-preview.mp4) · [See the original gallery on manques.app](https://manques.app/)

## Sharing on iPhone

- **Posts.** Take photos or record video with one or both cameras. Add a song, tag friends, include a place and choose who can see the post.
- **Conversations.** Share a post in a chat, reply with a voice message or send a photo that opens once.
- **Listening rooms.** See what friends are playing and join their Spotify Jam from the conversation list.

### In the iOS development build

- **Duo Shot calendar.** Each pair of friends can look back through their shared photos and see how many days in a row they’ve completed a Duo Shot.
- **Quick photos.** Send the same photo to several friends in separate private chats. You have three seconds to cancel. The gallery shows the photo once, with a delivery status for each friend.
- **Home Screen widgets.** Check the time left on a Duo Shot invitation, see your longest active streak or open the camera directly.

## My role

I created Manques and designed the camera, feed and messaging experience. I develop the native iPhone app, manage App Store releases and maintain the [product website](https://manques.app/). I also built the backend for publishing, media uploads, real-time chat and notifications.

## Architecture

```mermaid
flowchart TD
    IOS["iPhone app<br/>Post queue and chat outbox"]
    WIDGETS["Home Screen widgets<br/>WidgetKit"]
    API["HTTP API<br/>Next.js"]
    LIVE["Real-time service<br/>Socket.IO"]
    MEDIA["Object storage<br/>S3-compatible"]
    DB[("PostgreSQL")]
    WORKER["Notification worker"]
    APNS["Push notifications<br/>APNs"]

    IOS -->|Shared snapshot| WIDGETS
    IOS <-->|HTTPS| API
    IOS <-->|Live events| LIVE
    IOS -->|Direct uploads| MEDIA
    API <--> DB
    LIVE <--> DB
    DB -->|Queued notifications| WORKER
    WORKER --> APNS
```

The iPhone app asks the API for a signed upload URL, then sends the file directly to object storage. The API stores the post and its media references in PostgreSQL.

Socket.IO carries live events while the app is connected. A background worker sends queued notifications through APNs.

| Area | Technologies |
| --- | --- |
| iPhone app and camera | Swift, SwiftUI, UIKit, AVFoundation |
| Widgets | WidgetKit, App Groups |
| Website and API | TypeScript, React, Next.js, Node.js |
| Messaging and notifications | Socket.IO, APNs |
| Data and media | PostgreSQL, S3-compatible object storage |

## Engineering decisions

### Recovering a photo post after a timeout

The server can save a photo post even if the response never reaches the phone. I built a persistent queue that keeps track of the uploaded photos. After reconnecting, the app checks recent posts for those same photos. If it finds a match, it marks the post as published and skips the retry.

### Handling the same Duo Shot reply twice

The server locks the invitation while processing the reply. A single PostgreSQL transaction saves the joint post, records the day for the pair’s streak and queues the notification. If the phone resends the reply, the server returns the existing result. Even if the pair shares several posts in a day, their streak advances only once.

### Resuming chat after a disconnect

The app compares its local outbox with recent messages in each affected chat. It removes confirmed messages from the queue and retries the rest in order. If a message needs the sender’s attention, the app marks it as failed and lets later messages go through.

### Keeping the feed and profile in sync

A feed request can finish after someone edits or deletes a post from their profile. Both screens use a shared post store. It tracks changes made while requests are in flight and ignores deleted post IDs, so a late response can’t put a deleted post back on screen.

## About this repository

This public case study contains the gallery images and a short video made from them. The application source code is private.

Manques branding and presentation materials remain the property of their respective rights holders.

[App Store](https://apps.apple.com/fr/app/manques/id6761126845) · [Website](https://manques.app/) · [Telegram](https://t.me/Zapotichnyi_06) · [Email](mailto:romanzapotichnyi184@gmail.com)
