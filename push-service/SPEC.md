# NotifyStation — Self-Hosted Push Notification Service

**Specification & Implementation Plan**

> **Working name:** *NotifyStation* (server + Android app + web console). Placeholder — rename freely.
> **Status:** Draft spec, approved for build.
> **Repo:** `ilyakb1/StockMastery.TraidingStation` · branch `claude/pushover-notification-service-6mvoej`

---

## 1. Context

A **self-hosted, Pushover-like notification platform** to run in Docker on Hostinger alongside the existing "roster app." Three parts:

1. **Server** — HTTP API that ingests messages onto a queue, aggregates non-urgent messages over a 5-minute window into a single message, stores everything, and delivers to registered Android phones.
2. **Android app** (native Kotlin) — receives messages in the background, shows them grouped by source/category/topic, searches, opens documents, plays sounds, mutes channels, and pops up urgent alerts.
3. **Web console** — view/search stored messages online, manage users, create API tokens.

Greenfield product living in this repo but **architecturally independent** of the TradingStation solution (its own solution, Dockerfile, compose file).

### Why build vs. use ntfy/Gotify
The closest off-the-shelf options are **ntfy** (Go, HTTP pub/sub) and **Gotify** (Go, WebSocket). Neither delivers the exact requested combination: **5-minute server-side aggregation**, **rich HTML/Markdown + document attachments**, **per-source/category/topic mute + retention**, **team topics with per-user isolation**, **export-to-zip/JSON with archival**, and a **custom Android UX** (urgent pop-ups, grouped lists, in-app document viewing). A purpose-built service on the team's .NET stack is the right call.

---

## 2. Confirmed Decisions

| Area | Decision |
|---|---|
| **Backend stack** | ASP.NET Core (.NET 8) |
| **Delivery to phones** | **Firebase Cloud Messaging (FCM)** high-priority data messages + a lightweight **foreground service** for heartbeat/connection-status |
| **Android app** | **Native Kotlin** (Jetpack Compose, WorkManager, Room, Media3) |
| **Database + files** | **PostgreSQL** + **filesystem volume** for attachments |
| **Optional features (all selected)** | Web browser push, message action buttons, delivery & read receipts, end-to-end encryption |
| **Urgent behavior** | **Repeat until acknowledged** (Pushover "emergency" model) |
| **Tenancy** | **Multi-user, isolated + team topics** |
| **Retention** | **Configurable per source/category**, manual delete/export |

### Tension to accept up front — E2E encryption vs. server features
End-to-end encryption means the server stores **ciphertext it cannot read**, which limits three requested server-side features:
- **Aggregation** of encrypted messages can only merge by envelope metadata (source/category/topic/count), **not** by content.
- **Web viewing & full-text search** of encrypted content must happen **client-side** after decryption with a key the server never holds.
- **Server-side rich rendering** (HTML/MD → preview) isn't possible for encrypted payloads.

**Resolution:** E2E is an **opt-in, per-topic mode**. Non-E2E topics get the full feature set; E2E topics get envelope-only aggregation, ciphertext storage, and **client-side** decryption/search. Scoped as **Phase 5** so the core product ships first.

---

## 3. Comparable Apps (research)

| App | Stack | Delivery | Model we borrow |
|---|---|---|---|
| **Pushover** (commercial) | — | APNs/FCM | Priority −2…+2; **emergency = repeat until acknowledged**; 2.5 MB attachments; receipts |
| **ntfy** (OSS) | Go, SQLite/PG | HTTP pub/sub, UnifiedPush/FCM/WS | Topics; priorities; **action buttons**; attachments; ACL |
| **Gotify** (OSS) | Go | **Persistent WebSocket + foreground service** | App-token publishing; self-hosted background delivery |
| **Novu / Apprise / OneSignal** | Various | Multi-channel | Multi-channel routing, templating (not our focus) |

Sources: pushover.net/api · github.com/binwiederhier/ntfy · github.com/gotify · firebase.google.com/docs/cloud-messaging

---

## 4. System Architecture

```
Publishers (scripts, roster app, monitors)
      │  HTTPS POST /api/v1/messages   (Bearer app-token)
      ▼
┌─────────────────────────── ASP.NET Core API ───────────────────────────┐
│  Ingress Controller → validation → enqueue                              │
│  Message Queue  (in-proc Channel<T> + PG-backed outbox; Redis optional) │
│  ├─ Urgent path  → deliver immediately                                  │
│  └─ Normal path  → Aggregation Buffer (5-min window per group key)      │
│  Aggregation Worker (BackgroundService, timer per open window)          │
│  Delivery Worker → FCM sender (+ Web Push sender)                        │
│  Persistence: PostgreSQL (messages, users, tokens, devices, acks)       │
│  Attachment store: mounted volume  /data/attachments                    │
│  SignalR hub (web console live updates) + Web Push (browser)            │
└─────────────────────────────────────────────────────────────────────────┘
      │ FCM high-priority data msg              │ Web Push
      ▼                                         ▼
Android app (Kotlin)                        Web console (React SPA)
  FCM receiver → foreground service           live list, search, admin,
  Room cache, grouped UI, urgent pop-up        token mgmt, export/zip
```

**Clean/onion layering (mirrors repo convention):**
- `NotifyStation.Domain` — entities, enums, value objects
- `NotifyStation.Contracts` — interfaces & DTOs
- `NotifyStation.Application` — aggregation, delivery orchestration, services, validators (FluentValidation)
- `NotifyStation.Infrastructure` — EF Core (PostgreSQL via Npgsql), FCM client, Web Push, attachment storage, repositories
- `NotifyStation.Api` — controllers, SignalR hub, auth middleware, Swagger

---

## 5. Data Model (PostgreSQL / EF Core)

**User** — Id, Email, DisplayName, PasswordHash, Role (Admin/User), IsActive, CreatedAt.

**ApiToken** — Id, UserId, Name, TokenHash, Scope (Publish/Read), IsActive, LastUsedAt, ExpiresAt. *(raw token shown once)*

**Device** — Id, UserId, Name, Platform (Android/Web), **FcmToken**/WebPushSubscription, LastHeartbeatAt, AppVersion, IsActive.

**Topic** — Id, Name, OwnerUserId (null = team topic), IsTeamTopic, IsE2EEnabled, CreatedAt.
**TopicSubscription** — TopicId, UserId, Muted.

**Message** — Id, UserId (recipient owner), Source, Category, Topic, Urgency (Low/Normal/High/**Urgent**), Title, Body, BodyFormat (Text/Html/Markdown), IsAggregated, AggregatedCount, AggregationGroupKey, IsEncrypted, Ciphertext (nullable), CreatedAt, ExpiresAt, RequireAck, AckRepeatSeconds, AckExpireSeconds.

**Attachment** — Id, MessageId, FileName, ContentType (image/*, application/pdf, text/markdown, …), SizeBytes, StoragePath, IsArchived.

**MessageAction** — Id, MessageId, Label, ActionType (OpenUrl/Http/Ack), Url/Payload. *(action buttons)*

**DeliveryReceipt** — Id, MessageId, DeviceId, State (Queued/Delivered/Read/Acked), Timestamp. *(receipts + urgent ack)*

**RetentionPolicy** — Id, Scope (Source/Category), ScopeValue, RetentionDays, AutoArchive, ArchiveThenDelete.

**Indexes:** Message(UserId, CreatedAt), Message(Source, Category, Topic), Message(AggregationGroupKey), DeliveryReceipt(MessageId, DeviceId).

---

## 6. Public API (v1)

Publish/read endpoints require `Authorization: Bearer <api-token>`. Admin endpoints require an Admin session.

**Publish**
- `POST /api/v1/messages` — multipart or JSON. Fields: `source, category, topic, urgency, title, body, body_format, expires_in, require_ack, ack_retry, ack_expire, actions[]`, plus file parts for `attachments[]`. Returns `{ id, aggregated, receipt_url }`.
  - `urgency=urgent` ⇒ bypass aggregation, deliver immediately, repeat-until-ack.
  - otherwise ⇒ buffered into the 5-minute window for its group key.
- `GET /api/v1/messages/{id}/receipt` — delivery/read/ack status.

**Read (app + web)**
- `GET /api/v1/messages?source=&category=&topic=&from=&to=&q=&cursor=` — filtered, paginated, full-text search (`q`) over non-E2E content.
- `GET /api/v1/attachments/{id}` — stream a file (auth-checked).
- `POST /api/v1/messages/{id}/ack` — acknowledge urgent (stops repeat).
- `POST /api/v1/messages/{id}/read` — mark read (receipt).

**Devices & mute**
- `POST /api/v1/devices` — register FCM token / web-push subscription; `PUT /devices/{id}/heartbeat`.
- `PUT /api/v1/subscriptions/{topicId}/mute` — mute/unmute source, category, or topic.

**Export / archive**
- `POST /api/v1/export` — `{ scope, value, period: 1m|3m|6m|1y|all, format: json|ndjson|csv, include_attachments }` → async job → downloadable **zip**.
- `DELETE /api/v1/messages?scope=&value=&before=` — delete archived data (admin).

**Admin (web console, session auth)**
- `POST /admin/users`, `GET/DELETE /admin/users/{id}`
- `POST /admin/tokens`, `DELETE /admin/tokens/{id}`
- `GET/POST /admin/retention-policies`
- `GET/POST /admin/topics` (create team topics, manage ACL)

OpenAPI/Swagger at `/swagger`.

---

## 7. Aggregation Engine (5-minute window)

- **Group key** = `(recipientUserId, source, category, topic)` (configurable which fields form the key; default all four).
- First normal message for a key opens a window + 5-minute timer; subsequent normals for the same key append to the buffer.
- On flush: build **one** aggregated `Message` — title like `"{n} updates in {source}/{category}"`, body = concatenated/rendered items, `AggregatedCount=n`, attachments preserved (capped). Deliver once via FCM.
- **Urgent** messages skip buffering → immediate delivery + ack-repeat loop.
- **E2E topics:** aggregate by envelope only (count + metadata).
- Buffer is **PG-backed** (outbox) so a restart mid-window doesn't drop messages.
- **Limits:** max items/window and max total attachment bytes/window (e.g. 50 items, 20 MB) — overflow flushes early.

---

## 8. Delivery Pipeline & "Don't Sleep"

- **FCM high-priority data messages** wake the app even in Doze; the app builds the notification locally and fetches large/rich content + attachments authenticated from the API (avoids FCM's 4 KB limit).
- **Foreground service** runs a persistent low-priority notification, sends a **heartbeat** every N minutes, and drives the **urgent repeat-until-ack** loop locally — powering **connection status + last-heartbeat** in Settings and the **don't-sleep** requirement.
- **Boot receiver + WorkManager** re-establish the service after reboot; battery-optimization-exemption prompt on first run.
- **Web Push** (VAPID) delivers to subscribed browsers.
- **Delivery/read/ack receipts** posted back by clients.

---

## 9. Android App (native Kotlin)

**Tech:** Jetpack Compose, Material 3 (dark/light + dynamic color), Room (offline cache), WorkManager, Retrofit/OkHttp, Media3/ExoPlayer (sounds), Coil (images), Markwon (Markdown), PDF/doc via `FileProvider` + intent or in-app viewer.

**Screens/features**
- **Grouped inbox** — collapsible groups by **source → category → topic**; unread badges; pull-to-refresh; infinite scroll from Room + API.
- **Search** — cached (title/body/source/category/topic) + server search for older/non-E2E.
- **Message detail** — render HTML/Markdown/text; inline images; attachment list; **action buttons**; **copy message / copy image**; open document **in-app** or **external viewer**.
- **Urgent pop-up** — full-screen/high-priority Activity with **distinct looping sound**, vibration, **Acknowledge** button that stops the repeat and posts ack.
- **Mute** — per **source / category / topic** (local + synced).
- **Notification sounds** — normal vs urgent channels with different sounds; respects mute.
- **Settings** — server URL, **hardcoded auth token**, **connection status**, **last heartbeat time**, theme (dark/light/system), battery-optimization toggle, sound choices, E2E passphrase.
- **Background** — FCM receiver + foreground service; boot restart; keeps device registered.

---

## 10. Web Console (React SPA)

**Tech:** React 18 + TypeScript + Redux Toolkit (aligns with the repo's planned frontend), served by the API container or nginx.

**Features**
- **Login** (user/admin) → session/JWT.
- **Message viewer** — filter by source/category/topic/urgency/date; full-text search; rich HTML/MD rendering; attachment preview/download; **live updates via SignalR** + **Web Push** opt-in.
- **Copy** message text/images.
- **Export UI** — scope + period (1m/3m/6m/1y/all) + format (JSON/NDJSON/CSV) → download **zip** (with/without attachments).
- **Archive/delete** — delete archived data by scope/date.
- **Admin** — user CRUD + roles, **API token creation** (shown once), team-topic management + ACL, **retention policy** editor (per source/category).
- **E2E topics** — client-side decrypt with the user's passphrase.

---

## 11. Auth, Users & Tokens

- **Publishers** authenticate with **API tokens** (Bearer), scoped (Publish/Read), hashed at rest, shown once, revocable, optional expiry.
- **Android app** uses a token **hardcoded in app Settings** for now; design leaves room for a device-pairing flow later.
- **Web console** users log in (Argon2/PBKDF2 or ASP.NET Core Identity). **Admin** manages users, tokens, topics, retention.
- **Tenancy:** every message/token/device owned by a user; queries scoped to owner. **Team topics** fan out to all subscribers (respecting each user's mute); ACL checked on read and subscription.

---

## 12. End-to-End Encryption (Phase 5, opt-in per topic)

- Client derives a topic key from a **user passphrase** (Argon2id/PBKDF2). Publishers encrypt payload (libsodium `crypto_secretbox`) → server stores **ciphertext + envelope metadata** only.
- Server can still route, fan out, **envelope-aggregate**, apply retention, store attachments (encrypted).
- Server **cannot** render, content-search, or content-aggregate E2E messages.
- App & web console decrypt locally; search over E2E content is **client-side**.
- Clearly labeled; non-E2E is the default so all other features stay fully functional.

---

## 13. Retention, Export, Archive

- **RetentionPolicy** per **source/category**: `RetentionDays`, `AutoArchive`, `ArchiveThenDelete`.
- Nightly `BackgroundService`: messages past retention are **archived** (attachments packed into a per-scope zip on the volume, rows flagged `IsArchived`), then optionally deleted.
- **Export** produces a zip: `messages.json|ndjson|csv` + `attachments/` for a chosen scope + period.
- **Delete archived data** removes archived rows + their zip.

---

## 14. Deployment (Docker on Hostinger, beside the roster app)

- `docker-compose.yml`: `api` (ASP.NET Core), `db` (postgres:16), optional `redis` (queue scale-out), reverse-proxy (Caddy/nginx or the roster app's existing proxy) for TLS.
- Volumes: `pgdata`, `attachments` (`/data/attachments`), `exports`.
- Config via env vars: DB connection, **Firebase service-account JSON** (FCM), VAPID keys (web push), JWT signing key, aggregation window/limits, retention defaults.
- Health endpoint `/health`; Serilog structured logs; runs alongside the roster container.
- **Firebase prerequisite:** a Firebase project + service-account credentials are required for FCM (external dependency of the FCM choice).

---

## 15. Repository Layout

```
/push-service/                         # this directory
  NotifyStation.sln
  src/
    Core/NotifyStation.Domain/
    Core/NotifyStation.Contracts/
    Application/NotifyStation.Application/
    Infrastructure/NotifyStation.Infrastructure/
    Presentation/NotifyStation.Api/
  web/                                 # React + TS console
  android/                             # Kotlin app (Gradle)
  deploy/docker-compose.yml, Dockerfile, .env.example
  tests/NotifyStation.UnitTests/, NotifyStation.IntegrationTests/
  README.md
  SPEC.md                              # this file
```

---

## 16. Implementation Phases

1. **Phase 1 — Core server + ingest + storage.** Solution scaffold, EF Core + PostgreSQL, message model, publish/read API, tokens & users, Swagger, unit tests. *Deliverable: POST a message and read it back.*
2. **Phase 2 — Aggregation + FCM delivery + urgent.** 5-min aggregation worker (PG outbox), FCM sender, urgent immediate path + ack model, receipts. *Deliverable: normals batch, urgents deliver instantly.*
3. **Phase 3 — Android app.** FCM receiver + foreground service, grouped inbox, detail/rich render, urgent pop-up, mute, search, document viewing, copy, settings, sounds.
4. **Phase 4 — Web console + web push + admin.** React viewer/search, SignalR live, Web Push, admin (users/tokens/topics/retention), export-to-zip, archive/delete.
5. **Phase 5 — Advanced.** Action buttons end-to-end, team-topic ACL polish, **E2E encryption** (opt-in), retention automation.
6. **Phase 6 — Deploy.** Docker compose beside roster app, TLS, Firebase wiring, docs.

---

## 17. Testing & Verification

- **Unit:** aggregation grouping/flush, urgency routing, retention evaluation, token hashing/scoping, ACL. (xUnit + FluentAssertions + Moq.)
- **Integration:** API + PostgreSQL (Testcontainers), FCM sender against a mock, export-zip contents, receipt lifecycle.
- **Manual E2E:** `docker compose up`; POST 3 normal + 1 urgent via Swagger/curl; confirm urgent arrives immediately and the 3 normals arrive as **one aggregated** message after 5 min; install the Android app, verify background delivery, urgent pop-up + ack stops repeat, mute, document open; log into the web console, verify live update, search, export zip, archive/delete.

---

## 18. Open Items / Risks

- **FCM requires Firebase** (external Google dependency) — slight tension with "fully self-hosted," accepted per delivery choice. WebSocket fallback can be added later.
- **E2E vs. server features** — scoped as opt-in (§2/§12).
- **Attachment size limits** — default 2.5 MB/file (Pushover-like), 20 MB/window; tune to taste.
- **Product name** — "NotifyStation" is a placeholder; Android app name TBD.
