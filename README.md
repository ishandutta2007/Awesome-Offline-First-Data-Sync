# Awesome-Offline-First-Data-Sync

![Awesome Offline-First Data Sync Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Offline-First-Data-Sync/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Offline-First-Data-Sync?style=flat-square&logo=github&color=yellow" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Offline-First-Data-Sync/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Offline-First-Data-Sync?style=flat-square&logo=github&color=blue" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Offline-First-Data-Sync/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Offline-First-Data-Sync?style=flat-square&logo=github&color=red" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Offline-First-Data-Sync/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Offline-First-Data-Sync?style=flat-square&color=green" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

## 📊 Sector Overview & Market Dynamics

The **offline-first data sync market** is estimated at **$2.8–4.2B** (2024) spanning mobile databases, edge sync platforms, and real-time collaboration tools, growing at **~22% CAGR** driven by mobile-first apps, IoT edge computing, and local-first software movement. The sector is **moderately fragmented** — no single winner-take-all; instead, distinct segments have clear leaders: **Ditto** dominates peer-to-peer mesh (edge/field), **PowerSync** leads open-source SQLite sync (post-MongoDB Atlas), **ElectricSQL** owns read-path Postgres sync, **Couchbase** holds enterprise multi-tier, and **Firebase/AppSync** capture managed cloud mindshare. Consolidation risk is low — protocols (CRDTs, WebRTC, logical replication) differ fundamentally.

---

## 🏢 SaaS / Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue/Valuation) | Description |
|---------|------------------------|------------------|----------------------------------|-------------|
| **Firebase** (Firestore) | **$0.06/GB/day** stored + **$0.18/100K reads** + **$0.06/100K writes** (Blaze pay-as-you-go) | **Spark Plan (Free forever):** 1 GB stored, 50K reads/day, 20K writes/day, 20K deletes/day, 10 GB/month network egress | **Google** ($305B revenue, $2.1T market cap) | Google's app platform with Firestore offline persistence and sync. Best for mobile/web developers wanting Google-backed offline sync within the Firebase ecosystem. |
| **AWS AppSync** | **$4.00/million queries** (GraphQL) + **$2.00/million mutations** + **$1.00/million real-time updates** + data transfer | **AWS Free Tier (12 months):** 2M queries/month, 500K mutations/month, 500K real-time updates/month, 50 MB data storage | **Amazon** ($575B revenue, $1.9T market cap) | Managed GraphQL service with built-in offline data access and delta sync. Conflict resolution: auto-merge, optimistic concurrency, or custom Lambda. Real-time subscriptions across millions of devices. |
| **Couchbase Capella App Services** | **$0.30/hour** per node (~$219/month/node) for managed Sync Gateway; **$0.05/GB/month** storage | **Capella Free Tier:** 1 node (2 vCPU, 4 GB RAM), 20 GB storage, 1M ops/month — **free forever** for development | **Couchbase** (~$200M ARR, $1.2B valuation, IPO 2024) | Managed Sync Gateway for Couchbase Mobile. Bidirectional replication, version-vector conflict resolution, granular access control (document/field level). Best for enterprises wanting Couchbase Mobile without operating Sync Gateway. |
| **Ditto** | **Custom/Enterprise** — starts ~**$2,000–5,000/month** for team plans (contact sales); per-device pricing at scale | **Developer Plan (Free forever):** Up to **5 devices**, 100 MB storage/device, unlimited peer-to-peer sync, community support | **Ditto** (~$50M ARR est., $200M+ valuation, Series B 2023) | Commercial P2P database for edge/mobile. Self-organizing mesh via Bluetooth LE, P2P Wi-Fi, LAN + cloud. Offline-first without network hardware. Best for field service, retail, edge environments needing device-to-device sync. |
| **MongoDB Atlas Device Sync** | **Discontinued** (deprecated 2023) — was **$0.10/GB/day** sync + **$0.15/GB/month** storage | **Was:** 5 GB sync/month free (Atlas M0 cluster) — **no longer available for new deployments** | **MongoDB** ($1.68B revenue, $28B market cap) | **Discontinued** — MongoDB deprecated Atlas Device Sync. Migration paths: PowerSync (MongoDB connector GA), Ditto (mesh + MongoDB connector), Flutter Realm Sync (MIT, community). Reference only — do not adopt for new deployments. |

> **Sort Order:** By company size (revenue/valuation) descending → Google → Amazon → Couchbase → Ditto → MongoDB (reference)

---

## 🔓 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description |
|---------|---------|-------------|
| **[RxDB](https://github.com/pubkey/rxdb)** | <a href="https://github.com/pubkey/rxdb/stargazers"><img src="https://img.shields.io/github/stars/pubkey/rxdb?style=social&color=white" alt="RxDB Stars"/></a> | **NoSQL client database** with Sync Engine supporting multiple replication plugins. Client-server sync (checkpoint + revision + conflict handling) + **WebRTC P2P replication** (no master-slave, decentralized conflict handling). Live replications, peer validation, exponential backoff, chunked messages. Best for teams wanting NoSQL client DB with both client-server & P2P sync. |
| **[WatermelonDB](https://github.com/Nozbe/WatermelonDB)** | <a href="https://github.com/Nozbe/WatermelonDB/stargazers"><img src="https://img.shields.io/github/stars/Nozbe/WatermelonDB?style=social&color=white" alt="WatermelonDB Stars"/></a> | **Reactive database for React Native** with built-in `synchronize()`. Pull/push protocol with consistent snapshot & atomic push. Per-table `created/updated/deleted` arrays, migrations, custom `conflictResolver`, diagnostics, callbacks. Best for React Native apps wanting proven sync protocol with explicit server contract. |
| **[PouchDB](https://github.com/pouchdb/pouchdb)** | <a href="https://github.com/pouchdb/pouchdb/stargazers"><img src="https://img.shields.io/github/stars/pouchdb/pouchdb?style=social&color=white" alt="PouchDB Stars"/></a> | **JavaScript database** syncing between browsers & servers, enabling offline-first web apps. CouchDB-compatible replication protocol. Best for web apps wanting CouchDB-compatible sync. |
| **[ElectricSQL](https://github.com/electric-sql/electric)** | <a href="https://github.com/electric-sql/electric/stargazers"><img src="https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white" alt="ElectricSQL Stars"/></a> | **Read-path sync engine for Postgres** — partial replication via **Shapes** (live queries for syncing). Consumes logical replication stream, fans out via HTTP API (CDN-scalable). **Writes go through your existing API**. Works with any client/store (SQLite, PGlite, in-memory). Best for teams wanting read-path Postgres sync with flexible writes. |
| **[Automerge](https://github.com/automerge/automerge)** | <a href="https://github.com/automerge/automerge/stargazers"><img src="https://img.shields.io/github/stars/automerge/automerge?style=social&color=white" alt="Automerge Stars"/></a> | **Real-time data sync between edge devices**; CRDT-based, GPL-3.0. Conflict-free replicated data types for collaborative apps. Best for collaborative apps needing CRDTs. |
| **[Replicache](https://github.com/rocicorp/replicache)** | <a href="https://github.com/rocicorp/replicache/stargazers"><img src="https://img.shields.io/github/stars/rocicorp/replicache?style=social&color=white" alt="Replicache Stars"/></a> | **In-browser persistent key-value store** — "git-like under the hood". Pull (diff over KV space) + Push (batched mutators). Conflict handling: local speculative changes re-applied on new canonical state. Guarantees: local changes always push, pulled changes merge predictably. Best for optimistic UI with principled conflict resolution in browser. |
| **[PowerSync](https://github.com/powersync-ja/powersync-service)** | <a href="https://github.com/powersync-ja/powersync-service/stargazers"><img src="https://img.shields.io/github/stars/powersync-ja/powersync-service?style=social&color=white" alt="PowerSync Stars"/></a> | **Open-source sync engine** (server-client). Server: connects to MongoDB (GA, co-developed), Postgres, MySQL; **Sync Streams** for flexible data subsets. Client: **SQLite** under the hood, schemaless JSON, dynamic schema via views. Writes → upload queue (outbox) → `uploadData()`. Self-hostable Open Edition or PowerSync Cloud. Best for teams migrating from Atlas Device Sync or wanting SQLite-based sync with MongoDB/Postgres. |
| **[Couchbase Sync Gateway](https://github.com/couchbase/sync_gateway)** | <a href="https://github.com/couchbase/sync_gateway/stargazers"><img src="https://img.shields.io/github/stars/couchbase/sync_gateway?style=social&color=white" alt="Couchbase Sync Gateway Stars"/></a> | **Self-managed sync engine for Couchbase Mobile**. Star/hierarchical/P2P/hybrid topologies. Bidirectional replication (pause/resume without state loss). **Version-vector conflict resolution** across clock-skewed clients; customizable merge. RBAC down to user/role/document/field. ISGR for multi-tier chaining. Best for enterprises needing multi-tier edge-to-cloud sync with granular access control. |
| **[Triplit](https://github.com/triplit/triplit)** | <a href="https://github.com/triplit/triplit/stargazers"><img src="https://img.shields.io/github/stars/triplit/triplit?style=social&color=white" alt="Triplit Stars"/></a> | **Full-stack database with built-in sync and optimistic updates**. Unified schema, real-time queries, offline-first. Best for teams wanting integrated database + sync layer. |
| **[Zero](https://github.com/rocicorp/zero)** | <a href="https://github.com/rocicorp/zero/stargazers"><img src="https://img.shields.io/github/stars/rocicorp/zero?style=social&color=white" alt="Zero Stars"/></a> | **Local-first reactive database sync for TypeScript**. Built on Replicache principles, TypeScript-native. Best for TypeScript teams wanting reactive local-first sync. |
| **[Flutter Realm Sync](https://github.com/realm/realm-sync)** | <a href="https://github.com/realm/realm-sync/stargazers"><img src="https://img.shields.io/github/stars/realm/realm-sync?style=social&color=white" alt="Flutter Realm Sync Stars"/></a> | **MIT-licensed community successor to Atlas Device Sync**; Socket.IO-powered bidirectional sync with Realm, self-hosted TypeScript server. Best for Flutter developers migrating from Atlas Device Sync. |

> **Sort Order:** By GitHub_Stars descending (live badges link to each repo's stargazers page)

---

## 🏗️ Frameworks for Building Custom Systems

| Use Case | Recommended Framework | Why |
|----------|----------------------|-----|
| **SQLite-based sync with MongoDB/Postgres** | **PowerSync** | Proven server-client architecture, upload queue, Sync Streams |
| **Read-path Postgres sync with flexible writes** | **ElectricSQL** | Shapes + logical replication, works with any client |
| **NoSQL client DB with client-server & P2P** | **RxDB** | Multiple replication plugins including WebRTC |
| **Enterprise multi-tier edge sync** | **Couchbase Sync Gateway** | Version-vector conflict resolution, ISGR, granular RBAC |
| **React Native apps** | **WatermelonDB** | Proven sync protocol, explicit server contract |
| **Optimistic UI in browser** | **Replicache** | Git-like speculative change merging |
| **Peer-to-peer mesh (no cloud)** | **Ditto** (SaaS) | **No open-source project matches** self-organizing mesh across Bluetooth/WiFi/LAN |

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit** entries in `README.md` (follow existing format)
3. **Include:** name, link, 1–2 sentence description, and whether it's SaaS or open-source
4. **Submit PR** with a short explanation

⭐ **Star the repo** if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Read-path vs. write-path vs. full sync are distinct**: **ElectricSQL** handles **read-path only** — writes go through your existing API. **PowerSync** handles **both reads and writes** — reads via Sync Streams, writes via upload queue to your backend. **Couchbase Sync Gateway** and **RxDB** handle **bidirectional sync**. Choose based on whether you need read-only sync, full bidirectional sync, or write-path flexibility.
- **MongoDB Atlas Device Sync is discontinued**: Do not adopt for new deployments. **PowerSync** (MongoDB connector GA, production-proven), **Ditto** (mesh networking, MongoDB connector), and **Flutter Realm Sync** (MIT, community-driven) are migration paths.
- **Conflict resolution models vary significantly**: **Couchbase Sync Gateway** uses **version-vector** conflict resolution across clock-skewed clients. **Replicache** re-runs local speculative changes on top of new canonical state. **RxDB** uses per-document revisions and customizable conflict handlers. **PowerSync** results in **last-write-wins** conflict resolution. Verify your conflict semantics before committing.
- **Self-hosting requires operational ownership**: PowerSync Open Edition, ElectricSQL, RxDB, and Couchbase Sync Gateway all require you to manage server infrastructure, scaling, and monitoring. "Free" software still incurs operational cost.

---

## 💖 Support

Thank you for checking out **Awesome Offline-First Data Sync**! 🙏

If this curated list helped you discover the right offline-first sync solution, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 🔗 **Sharing** with colleagues and on social media
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every contribution helps maintain and expand this resource!

Your support keeps this list updated, accurate, and useful for the entire offline-first community. Together, let's make offline-first sync choices more open, conflict-aware, and honestly scoped. 🚀

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Offline-First-Data-Sync&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Offline-First-Data-Sync&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Offline-First-Data-Sync&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Offline-First-Data-Sync&type=date&legend=top-left)

---

<p align="center">
  <strong>Made for mobile developers, platform engineers, and architects evaluating offline-first data sync and local-first database infrastructure.</strong><br>
  Let's make offline-first sync choices more open, conflict-aware, and honestly scoped.
</p>
