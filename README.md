# Watch together

**Share screens, together.** Create a room, send the code, and watch each other's screens live while you chat, with cameras, stickers and GIFs, from any device.

### 🔗 Live app: **[watchtogether-ej.onslate.in](https://watchtogether-ej.onslate.in)**

![A room: a shared screen, live cameras and chat](screenshots/02-room.png)

---

## Features

### Screen sharing
- **Everyone can share**: a whole screen, one window or a single browser tab, **with sound**.
- **Several people at once**: up to 4 screens can be shared side by side in the same room.
- **Real-time picture**: direct browser-to-browser connections (WebRTC) for the lowest delay, with an automatic fallback through the server when a direct connection isn't possible.
- **Adaptive quality**: the picture steps down on a slow connection and climbs back up (240p to 1080p) without freezing or restarting.
- **Sync button**: jump back to live in one tap; late joiners start watching in under a second.
- **Fullscreen viewing** with controls that hide themselves.

### Live cameras and microphone
- Turn your camera and mic on while you watch; faces appear beside the chat, not over the shared screen.
- Up to 9 cameras per room, each with a mic indicator.
- Layouts adapt: a column on desktop, a strip under the screen on phones and tablets.

### Chat
- Text chat with **emoji**, a set of **original animated stickers**, and **GIF search** (powered by GIPHY).
- Send **pictures** from your device, or paste them straight into the chat.
- Make **personal stickers** from your own pictures.
- People who join later see the chat history.

### Rooms
- One click to create a room; invite friends with a **short room code**.
- Your last room is remembered on your account, so everyone who was in it can come back to the same room, on any device.
- A live **People** list shows who is sharing and who is watching.

### Accounts
- Sign up with email confirmation (a 4-digit code sent by email).
- **Strong passwords** with a live checklist and strength meter.
- Forgot-password flow, profile page, and sign-out on every device after a password change.

### Works everywhere
- Desktop, tablet and phone; Wi-Fi or mobile data.
- **Light and dark theme**.
- Can be installed as an app from the browser (PWA).

> Phones and tablets can watch, chat and use their camera. Sharing a screen needs a desktop browser (mobile browsers don't allow screen capture).

---

## Screenshots

| Home | Dark theme |
|---|---|
| ![Home page with the saved room](screenshots/01-home.png) | ![The room in dark theme](screenshots/03-dark.png) |

| Stickers | People |
|---|---|
| ![Sticker picker in the chat](screenshots/04-stickers.png) | ![People list: who is sharing and watching](screenshots/05-people.png) |

| Sign in | Sign up with a strong password |
|---|---|
| ![Sign-in page](screenshots/07-signin.png) | ![Sign-up page with the password checklist](screenshots/08-signup.png) |

<p align="center"><img src="screenshots/06-phone.png" alt="Watching on a phone" width="320" /></p>
<p align="center"><em>Watching on a phone: shared screen, cameras and the room controls.</em></p>

*Screenshots use made-up people and a demo page made for this showcase.*

---

## Built with

| Part | Technology |
|---|---|
| App | React, Tailwind CSS |
| Real-time | Socket.IO, WebRTC (direct streams), WebCodecs (server relay with in-sync picture and sound) |
| Server | Node.js |
| Hosting | Zoho Catalyst (Slate for the app, AppSail for the server) |
| Accounts | Email codes, scrypt password hashing, signed sessions |
| Bot protection | Cloudflare Turnstile |
| GIFs | GIPHY |

## Security

Security was tested with a dedicated set of attack tests before release. Highlights:

- Passwords are hashed (scrypt) and never stored or sent in plain text; new passwords must be strong.
- Sign-in, sign-up and password reset are protected against bots and guessing, without letting strangers lock someone out.
- The sign-up page never reveals which emails already have an account.
- Saved rooms are encrypted; room codes are long and random, so rooms can't be guessed.
- Only signed-in members of a room can see its chat pictures, streams and people.
- Limits against flooding: chat, room size, connections, uploads and memory use.
- Strict Content Security Policy, no source maps or test code in the published app, and all secret keys kept on the server only.

---

## About

The source code of this project is private. This repository showcases the app; try it live at **[watchtogether-ej.onslate.in](https://watchtogether-ej.onslate.in)**.

© 2026 Watch together. All rights reserved.
