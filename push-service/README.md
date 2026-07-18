# NotifyStation (working name)

Self-hosted, Pushover-like push notification service — **server + Android app + web console** — designed to run in Docker on Hostinger alongside the roster app.

> Full design in **[SPEC.md](./SPEC.md)**.

## What it does
- **HTTP API** ingests messages (`source`, `category`, `topic`, `urgency`, rich HTML/Markdown body, image/document attachments, action buttons).
- **Aggregates** non-urgent messages over a **5-minute window** into a single push; **urgent** messages deliver immediately and repeat until acknowledged.
- **Delivers** to Android phones via **FCM** (+ a foreground service for heartbeat / "don't sleep"), and to browsers via **Web Push**.
- **Stores** everything in PostgreSQL + a filesystem attachment volume; **web console** to view/search, manage users, and create API tokens.
- **Export** by source/category/topic for a period (1m/3m/6m/1y/all) to JSON/NDJSON/CSV + attachment **zip**; per-source/category **retention** with archive/delete.

## Stack
- **Server:** ASP.NET Core (.NET 8), EF Core, PostgreSQL, SignalR
- **Android:** native Kotlin (Jetpack Compose, Room, WorkManager, FCM)
- **Web:** React + TypeScript
- **Deploy:** Docker Compose

## Status
Spec approved. Implementation proceeds in phases — see [SPEC.md §16](./SPEC.md#16-implementation-phases).
