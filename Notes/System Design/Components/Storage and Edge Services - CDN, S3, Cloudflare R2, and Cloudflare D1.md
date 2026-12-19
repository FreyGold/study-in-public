

## Overview and Purpose

| Service | Category | Primary Purpose | Key Advantage |
| :--- | :--- | :--- | :--- |
| **CDN** | Edge Caching | Cache and deliver content geographically close to users | Low latency, reduced origin server load |
| **AWS S3** | Object Storage | Store arbitrary unstructured files (images, backups, logs) | High durability (99.999999999%), vast ecosystem integration |
| **Cloudflare R2** | Object Storage | S3-compatible unstructured file storage | Zero egress bandwidth fees |
| **Cloudflare D1** | Edge Relational DB | Store structured tabular data queried close to users | Serverless SQLite at the edge, low read latency |

---

## Architectural Breakdown

### 1. Content Delivery Network (CDN)
* **What it is:** A geographically distributed network of proxy servers (Points of Presence, or PoPs).
* **How it is built:**
* Uses Anycast routing or GeoDNS to direct client requests to the nearest edge PoP.
    * **Anycast routing**: Multiple PoPs announce the same IP address through BGP. Network routers forward client packets along the topologically shortest BGP path. Failover is automatic when an edge router withdraws the BGP route, but unstable routing paths can interrupt stateful TCP or TLS connections.
    * **GeoDNS**: Authoritative nameservers return the IP address of the PoP nearest to the user, based on the DNS resolver IP or EDNS Client Subnet (ECS) data. This method avoids complex BGP configurations, but DNS caching delays failovers and third-party resolvers can route clients to suboptimal PoPs.
  * Terminates TLS connections close to the end user.
  * Caches static assets (and cacheable API responses) in local memory and SSD tiers based on HTTP cache-control headers.
  * Proxies cache misses back to the designated origin server and caches the response on the return trip.

### 2. AWS S3 (AWS Buckets)
* **What it is:** A highly scalable, managed object storage system accessed via HTTP/REST APIs.
* **How it is built:**
  * Data is stored as key-value pairs (buckets and keys), not in a POSIX filesystem hierarchy.
  * Internally partitions data across large clusters of storage nodes.
  * Replicates each object across multiple independent Availability Zones (AZs) for high fault tolerance and durability.
  * Employs separate internal control planes for metadata management (indices, permissions) and data planes for byte streaming.

### 3. Cloudflare R2
* **What it is:** Cloudflare's object storage system designed to match the AWS S3 API.
* **How it is built:**
  * Integrates directly into Cloudflare’s global Anycast edge network.
  * Replicates object data across internal underlying storage regions while serving reads from adjacent edge nodes.
  * Eliminates standard egress data transfer charges by routing traffic natively over Cloudflare's private backbone.

### 4. Cloudflare D1
* **What it is:** A distributed, serverless SQL database designed to run with Cloudflare Workers.
* **How it is built:**
  * Built on SQLite engines running at edge locations.
  * Separates read and write operations: writes route through a single primary location to ensure consistency, while read replicas distribute across regional edges.
  * Automatically backs up and syncs database changes across Cloudflare's network.

---

## When to Use Each

### Use a CDN when:
* Serving web assets (HTML, JS, CSS, fonts, public images, video segments).
* Global users require low latency through localized TLS termination and edge caching.
* Origin servers need shielding from high traffic spikes or DDoS attacks.

### Use AWS S3 when:
* Storing large volumes of unstructured data: backups, data lake files, user-uploaded assets, or application artifacts.
* Operating inside the AWS ecosystem (leveraging IAM, Athena, Glue, or direct EC2/Lambda access).
* Requiring advanced lifecycle policies, multi-region replication tiers, or archival pricing (such as S3 Glacier).

### Use Cloudflare R2 when:
* Storing assets that clients or third parties download frequently, where AWS egress bandwidth fees would be expensive.
* Building applications running on Cloudflare Workers that need fast, zero-egress asset storage.
* Requiring an S3-compatible API without AWS account or billing overhead.

### Use Cloudflare D1 when:
* Building applications on Cloudflare Workers requiring structured, relational data queries via standard SQL.
* Query patterns are heavily read-dominant and benefit from edge execution.
* Managing moderate data volumes (e.g., user profiles, settings, metadata, session records) rather than large relational data warehouses.