# FsChatApp (`com.firos.chat`)

Complete \$0-forever real-time chat application with a native Kotlin + Jetpack Compose Android client (`com.firos.chat`), a Node.js + Express + Socket.IO backend, MongoDB Atlas M0 storage, Cloudinary direct media uploads, bundled original static sticker packs, 1-to-1 and group chats, Firebase Cloud Messaging (Spark plan) push notifications, and Koyeb Free deployment setup.

---

## App Identity
- **App name:** `FsChatApp`
- **Android `applicationId` / `namespace`:** `com.firos.chat`
- **Kotlin base package:** `com.firos.chat.*`
- **Deep link scheme:** `fschat://chat`
- **Phone OTP toggle (v1 disabled):** `ENABLE_PHONE_AUTH=false`

---

## Features Implemented
1. **Authentication & Security**
   - Email-only registration + 6-digit OTP verification (Brevo HTTP v3 API in production, console logger in local dev)
   - Argon2id password hashing (19 MiB memory cost tuned for 512 MB Koyeb instances)
   - HMAC-SHA256 normalized email lookup index + AES-256-GCM encrypted email storage
   - Short-lived JWT access tokens + rotating refresh tokens with reuse-detection family revocation and `logout-all`
   - Forgot / Reset password via email OTP
   - Strict DTO allowlists — emails, phone numbers, password hashes, and internal fields never appear in public or peer payloads
   - Helmet security headers, strict Zod request validation, CORS allowlist, and Express + Socket.IO rate limiting

2. **Profiles, Privacy, & Moderation**
   - Unique case-insensitive username (`usernameLower`) with preserved display casing (`3–24` chars `a-zA-Z0-9_`)
   - Profile picture upload to Cloudinary with EXIF rotation + automatic scaling to fit `<= 2 MB` (`512px`)
   - Exact username search (`@username` prefix/exact, without leaking emails or phone numbers)
   - `Last seen & online` toggle (`Everyone` / `Nobody`)
   - Block / unblock users, report users, change password, logout all devices, and in-app permanent account deletion

3. **Real-Time 1-to-1 & Group Chats + Offline Cache**
   - Room local database (`FsChatDatabase` v4) + offline outbox (`PENDING` retry on reconnect)
   - Socket.IO real-time messaging, delivered/read receipts (`Sent` -> `Delivered` -> `Read`), typing indicators, and `sync:since` delta catch-up
   - Koyeb cold-start banner (`Connecting...`, `Waking up server (~5s)...`, `Offline — showing cached messages`)
   - Reply-to message quote, Delete for me, Unsend for everyone
   - **Group chats:** create groups (`2–50` members), `@senderUsername` labels on group bubbles, view members & roles, admin rename/add/remove members, leave group (with automatic admin handoff)

4. **Media & Bundled Stickers**
   - **Images:** compressed client-side (`<= 5 MB`, `<= 1600px`) and uploaded directly to Cloudinary (`signed` upload params from backend)
   - **Videos:** transcoded/compressed client-side via Media3 `Transformer` (`720p`, `<= 60s`, `<= 25 MB`) and played via Media3 `ExoPlayer`
   - **Voice messages:** in-app `.m4a` AAC recording (max `5 min` / `5 MB`) with live amplitude waveform and speed-controlled playback (`1x`, `1.5x`, `2x`)
   - **Stickers:** 3 bundled original PNG packs (`pack_reactions`, `pack_blobcat`, `pack_greetings`, 24 stickers total) in `android/app/src/main/assets/stickers/` — MongoDB stores only `packId` + `stickerId`

5. **Push Notifications (Firebase Spark Plan — \$0)**
   - Backend uses `firebase-admin` HTTP v1 (`sendEachForMulticast`) when `FIREBASE_SERVICE_ACCOUNT_JSON` is configured, targets offline recipients (`!isUserOnline`), and automatically prunes unregistered tokens
   - Android uses conditional `com.google.gms.google-services` plugin (`BuildConfig.FCM_CONFIGURED`), `NotificationChannel("messages")`, Android 13+ `POST_NOTIFICATIONS` permission flow, foreground banner suppression while inside the open chat, and deep-link navigation straight into `ChatRoomScreen` on tap

---

## Backend API Summary

### Health & Auth (`/api/auth`)
- `GET /health` — server + MongoDB status
- `POST /api/auth/signup` — create pending account & send OTP
- `POST /api/auth/verify-otp` — verify 6-digit email OTP & issue tokens
- `POST /api/auth/resend-otp` — resend OTP
- `POST /api/auth/login` — login via username or email
- `POST /api/auth/refresh` — rotate refresh token (revokes entire token family on reuse)
- `POST /api/auth/logout` — revoke current device session
- `POST /api/auth/logout-all` — revoke all sessions & disconnect live sockets
- `POST /api/auth/forgot-password` / `POST /api/auth/reset-password` — password recovery

### Users (`/api/users`)
- `GET /api/users/me` — authenticated self profile
- `PATCH /api/users/me` — update username, bio, `privacy.lastSeen`, or `avatarMediaId`
- `PUT /api/users/me/fcm-token` — register or clear current device's FCM token (`deviceId`, `fcmToken`)
- `POST /api/users/me/change-password` — change password & rotate session
- `POST /api/users/me/delete` — permanently delete account
- `GET /api/users/search?q=...` — search active users by username
- `GET /api/users/blocked` — list blocked users
- `GET /api/users/:id` — public profile
- `POST /api/users/:id/block` / `DELETE /api/users/:id/block` — block/unblock
- `POST /api/users/:id/report` — submit abuse report

### Conversations, Groups & Messages (`/api/conversations`, `/api/messages`)
- `GET /api/conversations` — list direct and group chats
- `POST /api/conversations/direct` — get or create 1-to-1 chat
- `POST /api/conversations/group` — create a group chat (`title`, `memberIds`)
- `PATCH /api/conversations/:id` — rename group (admin only)
- `POST /api/conversations/:id/members` — add group members (admin only)
- `DELETE /api/conversations/:id/members/:userId` — remove member (admin) or leave group (self)
- `POST /api/conversations/sync` — catch-up sync after reconnect/wakeup
- `GET /api/conversations/:id/messages` — paginated history (`beforeSeq` / `afterSeq`)
- `POST /api/conversations/:id/messages` — idempotent message fallback (`clientMessageId`, `type`, `text`, `mediaId`, `sticker`, `replyToMessageId`)
- `POST /api/conversations/:id/delivered` / `POST /api/conversations/:id/read` — delivery & read receipts
- `DELETE /api/messages/:id?scope=me|everyone` — delete for me or unsend for everyone

### Media (`/api/media`)
- `POST /api/media/upload-signature` — short-lived Cloudinary signed params
- `POST /api/media/confirm` — verify Cloudinary HTTPS host + store metadata

### Socket.IO Events
- **Client -> Server:** `sync:since`, `message:send`, `message:delivered`, `message:read`, `message:delete`, `typing:start`, `typing:stop`
- **Server -> Client:** `message:new`, `message:status`, `message:deleted`, `typing:update`, `presence:update`, `conversation:updated`, `conversation:removed`, `session:revoked`

---

## Environment Variables (`backend/.env` / Koyeb)
| Variable | Purpose |
| --- | --- |
| `NODE_ENV` | `development` locally, `production` on Koyeb |
| `PORT` | HTTP listen port (default `3000`) |
| `TRUST_PROXY` | Set `1` behind Koyeb reverse proxy |
| `MONGODB_URI` | MongoDB Atlas M0 connection string (`eu-central-1`) |
| `JWT_ACCESS_SECRET` | `>= 32` chars random secret |
| `JWT_ACCESS_EXPIRES_IN` | Default `15m` |
| `REFRESH_TOKEN_PEPPER` | `>= 32` chars random secret |
| `REFRESH_TOKEN_TTL_DAYS` | Default `30` |
| `EMAIL_HMAC_PEPPER` | `>= 32` chars random secret |
| `OTP_HMAC_PEPPER` | `>= 32` chars random secret |
| `DATA_ENCRYPTION_KEY` | Exact `64`-char hex string (32 bytes AES-256-GCM) |
| `OTP_PROVIDER` | `console` (dev) or `brevo` (prod) |
| `BREVO_API_KEY` | Brevo transactional API key (when `OTP_PROVIDER=brevo`) |
| `BREVO_SENDER_EMAIL` / `BREVO_SENDER_NAME` | Verified sender identity |
| `ENABLE_PHONE_AUTH` | Must stay `false` in v1 |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | Cloudinary free-tier media upload signing |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Optional raw single-line JSON or Base64-encoded JSON of Firebase service account for FCM push notifications |

---

## Firebase Push Notifications Setup (Spark Plan — \$0, No Credit Card)
1. Open the [Firebase Console](https://console.firebase.google.com/) and create a project on the **Spark (Free)** plan (disable Google Analytics if you don't need it).
2. Add an **Android app** with package name **`com.firos.chat`**.
3. Download **`google-services.json`** and place it at `d:\FsChatApp\android\app\google-services.json` (gitignored so it stays local and is never committed).
4. In Firebase Console -> **Project Settings** -> **Service accounts** -> **Generate new private key** to download the service account JSON file.
5. Keep that file outside git (it matches `.gitignore`'s `**/*service-account*.json`), Base64-encode it into a single line so Koyeb preserves newlines reliably:
   ```powershell
   [Convert]::ToBase64String([IO.File]::ReadAllBytes("C:\path\to\service-account.json")) | Set-Clipboard
   ```
6. Paste the clipboard value into Koyeb as environment variable `FIREBASE_SERVICE_ACCOUNT_JSON`, and rebuild the Android APK so `BuildConfig.FCM_CONFIGURED` becomes `true`.

---

## Local Development & Verification

### Backend Tests & Server
```powershell
cd d:\FsChatApp\backend
npm.cmd install
npm.cmd test
npm.cmd start
```

### Android Unit Tests & Debug APK
Ensure `d:\FsChatApp\android\local.properties` sets `sdk.dir` and `FSCHAT_API_BASE_URL=https://<your-koyeb-domain>/`, then run:
```powershell
cd d:\FsChatApp\android
.\gradlew.bat testDebugUnitTest assembleDebug --no-daemon
```
Output APK: `d:\FsChatApp\android\app\build\outputs\apk\debug\app-debug.apk`.

---

## Security Checklist
- [ ] All `.env`, `local.properties`, `google-services.json`, and Firebase service-account JSON files remain untracked by git (`.gitignore`)
- [ ] All production secrets (`JWT_ACCESS_SECRET`, `REFRESH_TOKEN_PEPPER`, `EMAIL_HMAC_PEPPER`, `OTP_HMAC_PEPPER`, `DATA_ENCRYPTION_KEY`) are high-entropy random values unique per environment
- [ ] Rotate any Cloudinary API secret or token ever pasted into terminal logs/chats and update Koyeb env vars
- [ ] Koyeb service runs with `NODE_ENV=production`, `TRUST_PROXY=1`, and `OTP_PROVIDER=brevo`
- [ ] Brevo sender domain/email is verified and DKIM/SPF configured for reliable OTP delivery
- [ ] MongoDB Atlas network access restricted appropriately and cluster stays in `eu-central-1` alongside Koyeb `fra`

## Known Free-Tier Limits
- **Koyeb Free (`fra`):** 1 Free Web Service (`0.1 vCPU`, `512 MB RAM`); sleeps after ~60 minutes of zero inbound HTTP/WebSocket traffic (`~3–8s` cold wake-up; Android shows wake-up status banner)
- **MongoDB Atlas M0:** `512 MB` storage, `100` shared connections, free forever without credit card
- **Brevo Free:** Up to `300` transactional emails/day (email OTP signup, resend, password reset)
- **Cloudinary Free:** `25` monthly credits (`25 GB` storage or `25 GB` monthly bandwidth combined); client-side compression limits avatars (`<= 2 MB`), photos (`<= 5 MB`), videos (`<= 25 MB` / `60s`), and voice (`<= 5 MB` / `5 min`)
- **Firebase Cloud Messaging (Spark Plan):** Free unlimited push notifications with no credit card; background delivery latency can depend on Android Doze / OEM battery optimization
