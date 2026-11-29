---
title: "Why PocketBase Left GitHub: Open-Source Independence and Architecture Breakdown"
date: 2026-11-29T00:52:46Z
slug: "pocketbase-has-moved-off-github"
description: "PocketBase has migrated off GitHub. Explore the reasons behind the move, its Go and SQLite architecture, and how to self-host the backend."
tags: ["AI", "Open Source", "Developer Tools"]
draft: false
---

The decision by PocketBase maintainer Gani Georgiev to migrate the project's primary development and issue tracking away from GitHub marks a significant moment for the open-source backend ecosystem. PocketBase, an embedded backend-as-a-service (BaaS) built on Go and SQLite, has accumulated tens of thousands of stars and a dedicated community looking for an alternative to heavyweight multi-container setups like Supabase or proprietary clouds like Firebase. 

GitHub has long served as the default home for open-source software, but maintainers increasingly face friction. Algorithmic notifications, uncurated AI-generated issues, automated pull requests that waste maintainer bandwidth, and platform lock-in have pushed established maintainers toward self-hosted infrastructure or focused community platforms. PocketBase's transition emphasizes a growing demand for maintainer autonomy and zero-noise development environments.

For developers relying on PocketBase, this transition alters where code is contributed and tracked, while reinforcing the project's core philosophy: complete software self-reliance in a single binary.

---

## Executive Overview: The Driver Behind the Migration

PocketBase delivers a complete backend—embedded database, real-time subscriptions, file storage, authentication, and an administrative UI—packaged into one executable file. Unlike systems requiring PostgreSQL clusters, Redis caches, and separate API gateways, PocketBase compiles directly to a standalone binary that runs on a $4/month VPS.

The project's migration off GitHub reflects operational realities:

- **Maintainer Burnout and Triage Fatigue:** High-profile repositories receive hundreds of low-effort bug reports, feature demands, and bot-generated spam weekly. Migrating the primary tracker to an independent platform (such as a self-hosted Forgejo/Gitea instance or Codeberg) acts as a natural filter, prioritizing high-intent contributors.
- **Platform Decentralization:** Reliance on Microsoft-owned infrastructure runs counter to the ethos of self-sovereign open-source software. Centralized changes to GitHub’s Terms of Service, telemetry, and automated code-scraping models have spurred independent developers to retain custody of their Git trees and release pipelines.
- **Uninterrupted Downstream Stability:** The Git migration targets development operations; release binaries, Go module proxies, and client-side SDKs (JavaScript/TypeScript, Dart, Python) retain full semantic compatibility without breaking existing consumer builds.

---

## Key Technical Features & Architecture

To understand why developers defend PocketBase so fiercely, it is necessary to examine how its internals eliminate typical operational complexity.

```
+-------------------------------------------------------------+
|                     PocketBase Binary                       |
|                                                             |
|  +-------------------+  +--------------------------------+  |
|  | Embedded Admin UI |  | Realtime Event Engine (SSE)   |  |
|  +-------------------+  +--------------------------------+  |
|                                                             |
|  +-------------------------------------------------------+  |
|  | Echo Web Framework Routing & Middlewares              |  |
|  +-------------------------------------------------------+  |
|                                                             |
|  +-------------------------------------------------------+  |
|  | Record & Auth Services (OAuth2, Email/Pass, MFA)      |  |
|  +-------------------------------------------------------+  |
|                                                             |
|  +-------------------------------------------------------+  |
|  | SQLite Storage Engine (WAL Mode, CGO-Free Driver)     |  |
|  +-------------------------------------------------------+  |
+-------------------------------------------------------------+
```

### 1. Pure Go Compilation and Embedded SQLite

PocketBase leverages a modern pure-Go SQLite driver (typically `modernc.org/sqlite`), eliminating the requirement for CGO during compilation. This makes cross-compiling for Linux AMD64, ARM64, Windows, and macOS trivial. 

The SQLite engine runs in **Write-Ahead Logging (WAL)** mode by default with customized pragma settings:

- `PRAGMA journal_mode = WAL;` allows simultaneous readers without blocking writers.
- `PRAGMA synchronous = NORMAL;` optimizes disk I/O while ensuring integrity across crashes.
- `PRAGMA busy_timeout = 10000;` prevents concurrency exceptions by allowing write transactions to wait up to 10 seconds for locks to release.

### 2. Built-in Admin Dashboard and Schema Builder

The web dashboard is written in Svelte and compiled directly into the Go binary via Go's `embed` package. When launching the executable, the user accesses an administrative UI served from memory:

- Real-time schema migrations with field-level constraints.
- Granular API access control using declarative query rules (e.g., `@request.auth.id != "" && status = "public"`).
- Built-in logging with query duration metrics and request inspection.

### 3. Realtime Subscriptions via Server-Sent Events (SSE)

Unlike WebSocket-heavy architectures requiring dedicated connection managers and sticky sessions, PocketBase uses HTTP Server-Sent Events (SSE) for its real-time layer:

- Clients subscribe to collection-level or record-level updates using standard HTTP streaming.
- PocketBase evaluates access rules per-subscriber before dispatching events, ensuring unauthorized users never receive mutations intended for privileged scopes.
- SSE drastically reduces transport overhead and works cleanly across standard HTTP reverse proxies without custom socket upgrade negotiations.

### 4. Dual Extensibility: Go Framework vs. JavaScript Hooks

Developers extend PocketBase in two distinct ways:

- **As a Go library:** PocketBase can be imported into a standard `main.go` application, allowing custom Go services, background workers, and endpoints to wire directly into the database lifecycle.
- **Embedded JavaScript Engine (Goja):** For teams that do not write Go, PocketBase bundles Goja, an ECMAScript 5.1+ runtime executed inside Go. Developers place `.pb.js` scripts inside a `pb_hooks` directory to intercept events (`onRecordBeforeCreateRequest`, `onMailerBeforeRecordResetPasswordSend`) without recompiling the binary.

---

## Comparison Table

| Metric | PocketBase | Supabase | Firebase |
| :--- | :--- | :--- | :--- |
| **Ease of Use** | **High.** Single binary run locally or on a VPS with zero external service dependencies. | **Medium.** Complex Docker Compose stack locally; straightforward via cloud dashboard. | **High.** Managed Google Cloud platform with rapid onboarding, but complex CLI emulators. |
| **Performance** | **Exceptional.** Microsecond latency on local NVMe storage; handles 10,000+ req/sec on modest hardware. | **High.** Scalable PostgreSQL foundation; performance depends on connection pooling and instance sizing. | **High.** Autoscaling managed infrastructure; occasional cold starts on cloud functions. |
| **Pricing / License** | **Free / MIT.** Self-host on any compute instance from $4/month without hidden costs. | **Apache 2.0 / Commercial.** Self-hostable, but cloud tiers scale based on compute, active users, and storage. | **Proprietary.** Pay-as-you-go based on read/write counts, storage, bandwidth, and function invocations. |
| **Best Use Case** | Small-to-medium web/mobile apps, internal tooling, MVPs, and single-node production environments. | Multi-tenant SaaS, enterprise systems needing deep PostgreSQL extensions, and complex relational models. | Rapid prototypes heavily reliant on the Google Cloud integration ecosystem without self-hosting requirements. |

---

## Practical Implementation: From Zero to API

Getting started with PocketBase requires no package managers or runtime installations. 

### 1. Running the Standalone Executable

Download the release binary for your operating system and start the server:

```bash
# Download and unzip the binary (example for Linux AMD64)
wget https://github.com/pocketbase/pocketbase/releases/latest/download/pocketbase_0.22.0_linux_amd64.zip
unzip pocketbase_0.22.0_linux_amd64.zip -d ./pocketbase-app
cd pocketbase-app

# Launch the daemon
./pocketbase serve --http="0.0.0.0:8090"
```

Navigating to `http://127.0.0.1:8090/_/` brings up the initial admin setup screen.

### 2. Extending PocketBase with Custom Go Logic

For production workloads, importing PocketBase directly into Go yields maximum performance and type safety.

Create a new Go project:

```bash
mkdir pb-custom && cd pb-custom
go mod init pb-custom
go get github.com/pocketbase/pocketbase
```

Create a `main.go` file:

```go
package main

import (
	"log"
	"net/http"

	"github.com/pocketbase/pocketbase"
	"github.com/pocketbase/pocketbase/core"
)

func main() {
	app := pocketbase.New()

	// Register a custom HTTP endpoint
	app.OnBeforeServe().Add(func(e *core.ServeEvent) error {
		e.Router.GET("/api/v1/healthcheck", func(c echo.Context) error {
			return c.JSON(http.StatusOK, map[string]string{
				"status":  "operational",
				"storage": "sqlite-wal",
			})
		})
		return nil
	})

	// Intercept record creation to apply business logic
	app.OnRecordBeforeCreateRequest("posts").Add(func(e *core.RecordCreateEvent) error {
		title := e.Record.GetString("title")
		if len(title) < 5 {
			return core.NewBadRequestError("Title must be at least 5 characters long", nil)
		}
		return nil
	})

	if err := app.Start(); err != nil {
		log.Fatal(err)
	}
}
```

Run the compiled server:

```bash
go run main.go serve
```

### 3. Querying with the JavaScript SDK

Interacting with the API from a client (React, Vue, SvelteKit, or Node.js) requires the official client library:

```javascript
import PocketBase from 'pocketbase';

const pb = new PocketBase('http://127.0.0.1:8090');

// Authenticate an administrative user or collection user
await pb.collection('users').authWithPassword('user@example.com', 'securePassword123');

// Subscribe to real-time additions to the 'posts' collection
pb.collection('posts').subscribe('*', function (e) {
    console.log('Action:', e.action);
    console.log('Record:', e.record);
});

// Create a new record
const newRecord = await pb.collection('posts').create({
    title: 'Migrating Off GitHub',
    content: 'PocketBase chooses independence.',
    published: true,
});
```

---

## Limitations & Trade-offs

While PocketBase drastically reduces architectural overhead, engineers must understand its boundaries before choosing it for enterprise workloads.

- **Vertical Scaling Only (Single-Node Architecture):** PocketBase writes to a single SQLite database file. You cannot scale write traffic horizontally across multiple application nodes. For applications exceeding 10,000 writes per second, a distributed relational engine like PostgreSQL with read replicas is necessary.
- **SQLite Concurrency Contention:** Although WAL mode allows thousands of concurrent readers, write transactions lock the entire database file sequentially. Long-running transactions or heavy bulk imports will block other mutations, surfacing `database is locked` errors if the busy timeout threshold is exceeded.
- **Memory Footprint of Goja (JS Hooks):** Using JavaScript hooks introduces a runtime reflection cost compared to native Go code. Projects executing complex business logic on every database hook should compile their logic directly in Go to avoid memory spikes under load.
- **Backup and High Availability Setup:** High Availability requires tooling like Litestream to continuously stream SQLite WAL changes to cloud object storage (AWS S3, Cloudflare R2). Automated failover requires orchestration beyond what PocketBase ships out of the box.

---

## Frequently Asked Questions (FAQ)

### What triggered PocketBase's decision to move off GitHub?
The move is primarily driven by maintainer ergonomics, the desire to escape GitHub's increasing automated spam and notification overhead, and a deliberate strategy to run core development on open, independent infrastructure without third-party platform lock-in.

### Will PocketBase Go module imports and existing packages break?
No. Go relies on module proxying and canonical import paths. The project maintains vanity import redirects and mirrors, ensuring that existing `go get` commands, client libraries, and production build pipelines continue to resolve dependencies seamlessly.

### Can PocketBase handle production applications with millions of users?
Yes, provided the workload fits single-node write characteristics. A modern NVMe-based VPS running PocketBase handles tens of millions of database reads daily with sub-millisecond latencies. However, if your architecture demands multi-region, active-active write nodes, standard PostgreSQL-backed systems like Supabase remain the appropriate choice.

## Related Technical Guides
- [AI made self-hosting fun again](/posts/ai-made-self-hosting-fun-again/)
- [The group chat where your AI talks behind your back](/posts/the-group-chat-where-your-ai-talks-behind-your-back/)
- [Google's DeepCrossAttention achieves comparable model quality up to 3x faster](/posts/google-s-deepcrossattention-achieves-comparable-model-quality-up-/)
- [Farewell](/posts/farewell/)
