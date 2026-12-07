<div align="center">

<img src="images/logo.svg" alt="FsChatApp logo" width="120" height="120">

# FsChatApp

### Fast, private, real-time chat for Android

Chat one-on-one or in groups. Share photos, videos, voice notes, and stickers.<br>
Free to use, with your privacy built in.

[![Download](https://img.shields.io/github/v/release/FsBotzTg/FsChatApp-Release?label=Download&style=for-the-badge&logo=android&logoColor=white&color=3DDC84)](https://github.com/FsBotzTg/FsChatApp-Release/releases/latest/download/FsChatApp.apk)
![Platform](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Price](https://img.shields.io/badge/Price-Free-blue?style=for-the-badge)

</div>

---

## ✨ Highlights

| | |
|---|---|
| 💬 **Real-time messaging** | Instant delivery with typing indicators and Sent → Delivered → Read receipts |
| 👥 **Group chats** | Create groups of up to 50 people with admin controls |
| 🖼️ **Rich media** | Optimized photos, 720p videos, waveform voice messages, and 24 stickers |
| 📴 **Works offline** | Read cached chats offline and queue messages to auto-send when back online |
| 🔔 **Push notifications** | Get notified even when the app is closed, with deep links straight to the chat |
| 🔄 **In-app updates** | Quiet background GitHub checks on launch with direct in-app APK download & install |
| 🔒 **Privacy first** | Email-only sign-up (no phone number needed) and your email is never shown to others |

---

## 📸 Screenshots

<div align="center">

<img src="images/1.png" alt="FsChatApp chats list" width="240">
<img src="images/2.png" alt="FsChatApp chat room with voice notes and stickers" width="240">
<img src="images/3.png" alt="FsChatApp settings and privacy controls" width="240">

</div>

---

## 📲 Features

### 🔐 Secure Accounts
- Sign up with your **email** and verify with a 6-digit OTP code (no phone number required)
- Log in with your **username or email**
- Forgot your password? Reset it with a one-time email code
- Log out of a single device, or **all devices at once**
- Delete your account permanently, right from **Settings**

### 👤 Profile, Theme & Privacy
- Pick a unique username (3–24 characters: letters, numbers, underscore)
- Add a profile picture and short bio (up to 160 characters)
- Choose **Appearance**: *Light*, *Dark*, or *System*
- Choose who can see your **last seen privacy**: *Everyone* or *Nobody*
- Find people by `@username` search (`2+` characters with prefix priority)
- **Block** or **report** users any time

### 💬 Chatting
- One-to-one and group conversations with **All**, **Unread**, **Groups**, and **Blocked** filter tabs
- **Reply** to a specific message with a quoted preview
- **Delete for me** or **Unsend for everyone**
- Typing indicators and **Sent → Delivered → Read** receipts
- Offline mode keeps cached conversations readable and queues pending messages until reconnected

### 👥 Groups
- Create groups with **2 to 50 members**
- See who sent each message with `@username` labels
- View members and roles in Group Info
- Admins can rename the group and add or remove members
- Leave any time — admin rights transfer automatically when needed

### 🎞️ Media & Stickers
| Type | What you get |
|---|---|
| 📷 **Photos** | Auto-oriented and optimized (`≤ 5 MB`, `≤ 1600px`) for fast sending |
| 🎬 **Videos** | Client-side compressed to 720p (`≤ 60s`, `≤ 25 MB`) with built-in Media3 playback |
| 🎙️ **Voice messages** | Record `.m4a` audio up to 5 minutes with a live waveform and **1×, 1.5×, or 2×** playback speed |
| 😄 **Stickers** | 24 original offline stickers across 3 packs: *Reactions*, *Blob Cat*, and *Chat Vibes* |

### 🔔 Notifications & In-App Updates
- Receive push notifications when someone messages you while away; tap to jump straight into that conversation
- Notification banners stay quiet while you are already viewing the open chat
- **Built-in GitHub updater:** Quietly checks GitHub Releases in the background every time the app opens without interrupting usage, prompts with **Update** / **Remind me later** when a newer version is available, downloads the APK directly inside the app (no browser needed), and launches the Android installer (toggle or manually check anytime in **Settings**)

---

## 🚀 Getting Started

1. **Requirements:** Android 8.0 Oreo (`API 26`) or higher
2. **Download** [`FsChatApp`](https://github.com/FsBotzTg/FsChatApp-Release/releases/latest/download/FsChatApp.apk) directly or view all versions on the [**Releases page**](https://github.com/FsBotzTg/FsChatApp-Release/releases)
3. Open `FsChatApp.apk` on your Android phone
4. If prompted, allow **Install unknown apps** for your browser or file manager (and choose **More details → Install anyway** if Play Protect asks on a preview build)
5. Launch **FsChatApp**, sign up with your email, and enter the 6-digit verification code
6. Choose a username and start chatting! 🎉

> **Tip:** On Android 13 and above, allow the notification permission when asked so you don't miss messages. After your initial install, future GitHub releases can download and update directly from inside the app.

---

## ⏱️ Good to Know

- **First open may take a few seconds.** FsChatApp runs on a free server that sleeps when idle. If you see *"Waking up server…"*, give it a few seconds and you're in.
- **Offline?** Your cached chats stay readable and queued messages sync once you reconnect.
- **Notification timing** can vary on some phones because of battery-saver settings. If notifications are delayed, set FsChatApp to *Unrestricted* battery usage.
- **Email codes** can occasionally land in your spam folder, so check there if yours doesn't arrive.

---

## 🛡️ Your Privacy

- Phone numbers are not collected in v1, and your email is **never visible** to other users
- Passwords are stored using Argon2id one-way hashing
- Emails are stored encrypted with AES-256-GCM and HMAC lookup indexing
- Sessions use short-lived JWT access tokens + rotating refresh tokens, and signing out of all devices is one tap away
- You can permanently delete your account and data at any time

---

## 🐞 Feedback & Support

Found a bug or have an idea? [**Open an issue**](https://github.com/FsBotzTg/FsChatApp-Release/issues) and let me know.

---

<div align="center">

Made with ❤️ by <strong>Firos</strong>

⭐ If you enjoy FsChatApp, consider giving the repo a star!

</div>
