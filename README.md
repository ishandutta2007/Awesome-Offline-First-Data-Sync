# Awesome-Offline-First-Data-Sync

# Top Offline-First Data Sync Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Local-First Databases, Sync Engines & Conflict Resolution*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Offline-First Data Sync**. These tools let applications read and write to a local database—instantaneous, zero-latency, and fully functional without connectivity—then synchronize changes with a server or peer devices when the network returns, handling conflicts and partial replication along the way.

**Examples** include MongoDB Atlas Device Sync (discontinued), PowerSync, ElectricSQL, RxDB, Couchbase Mobile (Sync Gateway), Firebase, AWS AppSync, Ditto, WatermelonDB, Replicache, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong and active open-source presence**, though the landscape shifted significantly with MongoDB's discontinuation of Atlas Device Sync. **PowerSync** is the most complete open-source sync engine—server-client architecture with SQLite on the client, MongoDB/Postgres/MySQL connectors, and a self-hostable Open Edition . **ElectricSQL** provides a read-path sync engine for Postgres with partial replication via Shapes . **RxDB** offers a NoSQL client database with multiple replication plugins including WebRTC P2P . **Couchbase Sync Gateway** is the mature enterprise option with version-vector conflict resolution and multi-tier ISGR . The gap versus SaaS is **managed infrastructure and turnkey conflict resolution**—Ditto provides self-organizing mesh networking across Bluetooth/WiFi/LAN , and AWS AppSync bundles GraphQL with built-in offline delta sync .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[AWS AppSync](https://aws.amazon.com/appsync/)**  
  Managed GraphQL service with **built-in offline data access and delta sync**—when a device reconnects, AppSync automatically syncs only the updates that occurred while disconnected, not the entire dataset . **Conflict resolution**: user-customizable server-side conflict detection and resolution, including auto-merge, optimistic concurrency, or custom Lambda functions . **Real-time subscriptions** across millions of devices . **Best for**: teams already on AWS wanting managed GraphQL with offline capabilities.

- **[Couchbase Capella App Services](https://www.couchbase.com/)**  
  Managed version of Sync Gateway—the self-hosted sync engine for Couchbase Mobile . Provides bidirectional replication, version-vector conflict resolution, and granular access control down to document and field level . **Best for**: enterprises wanting Couchbase Mobile without operating Sync Gateway.

- **[Ditto](https://ditto.live/)**  
  **Commercial P2P database for edge and mobile** . **Self-organizing mesh networking**—automatically discovers nearby devices to form wireless networks via **Bluetooth Low Energy, Peer-to-Peer Wi-Fi, and LAN**, plus opportunistically with the cloud . **Offline-first**: continues operating without reliance on network hardware or cloud services . **Conflict resolution** optimized to sync only deltas, enabling concurrent edits . **Best for**: apps needing device-to-device sync without WiFi, servers, or cloud—especially field service, retail, and edge environments.

- **[Firebase](https://firebase.google.com/)**  
  Google's app platform with Firestore offline persistence and sync. **Best for**: mobile and web developers wanting Google-backed offline sync within the Firebase ecosystem.

- **[MongoDB Atlas Device Sync](https://www.mongodb.com/)**  
  **Discontinued**—MongoDB deprecated Atlas Device Sync, leaving thousands of developers without an official real-time sync solution . **Migration paths**: PowerSync (MongoDB connector GA, production-proven) , Ditto (mesh networking, MongoDB connector) , or Flutter Realm Sync (open-source, MIT) . **Best for**: **migration reference only**—do not adopt for new deployments.

## Open-Source GitHub Projects

- **[PowerSync](https://github.com/powersync-ja/powersync-service)**  
  **Open-source sync engine** with server-client architecture . **Server-side**: PowerSync Service connects to MongoDB (GA, developed with MongoDB) or Postgres/MySQL, pre-processes and pre-indexes data, syncs relevant subsets via **Sync Streams** (server-defined, more flexible than Realm Flexible Sync) . **Client-side**: SQLite database under the hood—schemaless JSON synced, dynamic client-side schema applied via SQLite views . **Writes**: client writes directly to SQLite, mutations placed in **upload queue** (outbox), drained via `uploadData()` function you define—sequential, with automatic retry on failure . **Reads**: Sync Streams control which users access which data . **Self-hostable**: Open Edition, or PowerSync Cloud . **Best for**: teams migrating from Atlas Device Sync or wanting a proven SQLite-based sync engine with MongoDB/Postgres support.

- **[ElectricSQL](https://github.com/electric-sql/electric)**  
  **Read-path sync engine for Postgres**—partial replication using **Shapes** (like live queries for syncing) . **How it works**: connects to Postgres via `DATABASE_URL`, consumes logical replication stream, fans out data into Shapes; clients consume over HTTP API that works with CDNs to scale to millions of concurrent users . **Writes**: Electric **only handles read-path syncing**—writes go through your existing API . **Agnostic**: works with any client (HTTP+JSON), any store (in-memory, SQLite, PGlite), any data model including Postgres extensions . **Best for**: teams wanting read-path sync out of Postgres with flexible write patterns.

- **[RxDB](https://github.com/pubkey/rxdb)**  
  **NoSQL client database** with a **Sync Engine** supporting multiple replication plugins . **Client-server sync**: requires checkpoint (last synced state), change detection (internal `_meta` field + revision), and conflict handling (per-document revisions, customizable handler) . **WebRTC P2P replication**: bypasses central servers—peers connect via signaling server, then sync documents directly; **no master-slave concept**; conflict handling works in decentralized setup . **Features**: live replications (always live for P2P), peer validation via `isPeerValid()`, exponential backoff reconnects (500ms–15s), chunked messages for documents exceeding WebRTC data channel limits (as low as 64 KiB) . **Best for**: teams wanting a NoSQL client database with both client-server and P2P sync options.

- **[Couchbase Sync Gateway](https://github.com/couchbase/sync_gateway)**  
  **Self-managed sync engine for Couchbase Mobile** . **Architecture**: moves data between Couchbase Server, Couchbase Edge Server, and Couchbase Lite on devices—**star, hierarchical, peer-to-peer, or hybrid topologies** from one set of components . **Bidirectional replication**: networks pause and resume without losing state or context . **Conflict resolution**: **version-vector handling** resolves competing writes across time zones and clock-skewed clients; customizable merge policies . **Access control**: RBAC down to user, role, document, and field level; sync functions for programmable document-level routing . **Scale**: shared-nothing nodes, horizontal scaling to millions of devices; **ISGR (Sync Gateway-to-Sync Gateway Replication)** chains tiers without custom middleware . **Best for**: enterprises needing multi-tier edge-to-cloud sync with granular access control.

- **[WatermelonDB](https://github.com/Nozbe/WatermelonDB)**  
  **Reactive database for React Native** with built-in **`synchronize()`** function . **Sync protocol**: implement `pullChanges` (fetch server changes since `lastPulledAt`) and `pushChanges` (send local changes); server must provide consistent snapshot and atomic push . **Changes format**: per-table `created`, `updated`, `deleted` arrays; raw records use snake_case column names . **Configuration**: `migrationsEnabledAtVersion`, `sendCreatedAsUpdated`, custom `conflictResolver`, diagnostic `log`, callbacks (`onDidPullChanges`, `onWillApplyRemoteChanges`) . **Best for**: React Native apps wanting a proven sync protocol with explicit server contract.

- **[Replicache](https://github.com/rocicorp/replicache)**  
  **In-browser persistent key-value store**—"git-like under the hood" . **How it works**: app reads/writes to Replicache at memory-fast speed; changes sync to server in background . **Sync model**: **Pull** (periodically fetches latest canonical state as diff over key-value space); **Push** (local changes batched and run through server-side mutators) . **Conflict handling**: local speculative changes are **re-applied on top of new canonical state** before revealing to app—effects visible without double-application . **Guarantees**: local changes guaranteed to push; pulled changes merged sensibly and predictably . **Best for**: teams wanting optimistic UI with principled conflict resolution in the browser.

### Additional Strong Open-Source Options

- **PouchDB** — JavaScript database that syncs between browsers and servers, enabling offline-first web apps . **Best for**: web apps wanting CouchDB-compatible sync.
- **Automerge** — Real-time data sync between edge devices; CRDT-based, GPL-3.0 . **Best for**: collaborative apps needing conflict-free replicated data types.
- **Triplit** — Full-stack database with built-in sync and optimistic updates . **Best for**: teams wanting an integrated database + sync layer.
- **Zero** — Local-first reactive database sync for TypeScript . **Best for**: TypeScript teams wanting reactive local-first sync.
- **Flutter Realm Sync** — MIT-licensed community successor to Atlas Device Sync; Socket.IO-powered bidirectional sync with Realm, self-hosted TypeScript server . **Best for**: Flutter developers migrating from Atlas Device Sync.

**Frameworks for building custom systems**: For **SQLite-based sync with MongoDB/Postgres**, **PowerSync** provides a proven server-client architecture with upload queue and Sync Streams . For **read-path Postgres sync with flexible writes**, **ElectricSQL** uses Shapes and logical replication . For **NoSQL client database with client-server and P2P options**, **RxDB** offers multiple replication plugins including WebRTC . For **enterprise multi-tier edge sync**, **Couchbase Sync Gateway** provides version-vector conflict resolution and ISGR . For **React Native**, **WatermelonDB** offers a proven sync protocol . For **optimistic UI in the browser**, **Replicache** provides git-like speculative change merging . **No open-source project matches Ditto's self-organizing mesh networking** across Bluetooth/WiFi/LAN without cloud dependency .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Read-path vs. write-path vs. full sync are distinct**: **ElectricSQL** handles **read-path only**—writes go through your existing API . **PowerSync** handles **both reads and writes**—reads via Sync Streams, writes via upload queue to your backend . **Couchbase Sync Gateway** and **RxDB** handle **bidirectional sync** . Choose based on whether you need read-only sync, full bidirectional sync, or write-path flexibility.
- **MongoDB Atlas Device Sync is discontinued**: Do not adopt for new deployments . **PowerSync** (MongoDB connector GA, production-proven) , **Ditto** (mesh networking, MongoDB connector) , and **Flutter Realm Sync** (MIT, community-driven)  are migration paths.
- **Conflict resolution models vary significantly**: **Couchbase Sync Gateway** uses **version-vector** conflict resolution across clock-skewed clients . **Replicache** re-runs local speculative changes on top of new canonical state . **RxDB** uses per-document revisions and customizable conflict handlers . **PowerSync** results in **last-write-wins** conflict resolution . Verify your conflict semantics before committing.
- **Self-hosting requires operational ownership**: PowerSync Open Edition, ElectricSQL, RxDB, and Couchbase Sync Gateway all require you to manage server infrastructure, scaling, and monitoring. "Free" software still incurs operational cost.

---

**Made for mobile developers, platform engineers, and architects evaluating offline-first data sync and local-first database infrastructure.**  
Let's make offline-first sync choices more open, conflict-aware, and honestly scoped.
