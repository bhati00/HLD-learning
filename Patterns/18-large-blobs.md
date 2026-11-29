# 18 — Handling Large Blobs

Spine: Hello Interview's [Handling Large Blobs](https://www.hellointerview.com/learn/system-design/patterns/large-blobs) (the body is Premium; only the intro and outline are public: *the problem (server as a proxy) → the solution (simple direct upload, simple direct download, resumable uploads, state synchronization challenges, cloud provider terminology) → when to use in interviews → deep dives on upload failing at 99%, preventing abuse, handling metadata, fast downloads*). Everything below follows that outline; the depth is standard industry knowledge. Figures marked *(approx)* are ballparks.

Shape per step: Problem, Mechanism, Trade-off, When, Anchor.

---

## 0. The one idea

**Don't carry the heavy box yourself. Hand the customer a key to the warehouse and let them carry it.**

Imagine you run a storage business. A customer arrives with a 2 GB crate. The *slow* way: they hand it to your receptionist, who lugs it to the back warehouse. Your receptionist is now busy for ten minutes, and if five customers show up, the front desk is jammed and nobody can even ask a simple question.

The *smart* way: the receptionist checks who they are, then hands over a **one-time key card that opens exactly one shelf in the warehouse for the next 15 minutes**. The customer walks the crate to the warehouse themselves. The receptionist stays free.

Map it:

| Storage business | System |
|---|---|
| Receptionist | API server |
| Warehouse | **Blob storage** (S3 / GCS / Azure Blob) |
| One-time key card for one shelf | **Presigned URL** |
| Customer carrying the crate | Client uploads straight to blob storage |
| Delivery truck network near your home | **CDN** |
| Ledger of what's on which shelf | **Metadata in your DB** |

The whole pattern: **your servers handle small control messages (who, where, how big); the big bytes travel client ↔ blob storage directly.**

Interview framing: *"I won't proxy a 2 GB video through my API. The API authenticates the user, creates a metadata row, and returns a presigned URL. The client uploads directly to S3, and downloads come from a CDN."*

---

## 1. The problem (server as a proxy)

Step one is already solved in your head: big files do **not** go in the database.

- A 100 MB BLOB in Postgres bloats tables, slows backups, and gets copied by every replica.
- Object stores (S3 etc.) are built for this: effectively unlimited capacity, **11 nines durability**, cheap per-GB pricing, and storage scales independently from compute.
- **Rule of thumb:** over ~10 MB and no need for SQL over the contents → blob storage.

But there's a second problem people forget. Even with S3, the *naive flow* is:

```
Upload:    Client ──2 GB──▶ API server ──2 GB──▶ S3
Download:  S3 ──2 GB──▶ API server ──2 GB──▶ Client
```

The API server is a **proxy**, and that hurts:

- **Double the bandwidth.** Every byte crosses your network twice (in and out), and you pay for it.
- **Tied-up connections.** A slow phone uploading 2 GB holds a server connection for many minutes. A few hundred of those and the server can't answer normal requests.
- **Memory/disk pressure.** Buffering big files to disk or RAM before forwarding.
- **Timeouts.** Load balancers and gateways cut requests at roughly 30-60 s *(approx)*; also many gateways cap body size (API Gateway ~10 MB, for instance *(approx)*).
- **Scaling the wrong thing.** You'd scale your whole API fleet just to move bytes, which is a job the storage service is already great at.

Works for small avatars. Falls over for video, big PDFs, datasets.

---

## 2. The solution

### 2.1 Simple direct upload

**Problem.** The server shouldn't touch the bytes, but the client shouldn't get blanket access to your bucket either.

**Mechanism.** The **presigned URL**:

1. Client → API: `POST /files {name, size, content_type}`.
2. API checks auth and limits, generates a random blob key (e.g. `uploads/{uuid}`), inserts a metadata row (`status = PENDING`), and asks the storage SDK for a **presigned PUT URL** (a URL with a cryptographic signature baked in, valid for a short time, for that one key and operation).
3. API returns the URL. Client does `PUT <url>` with the file **directly to S3**.
4. Storage tells you it's done (event notification, see 2.4), or the client calls `POST /files/{id}/complete`. Metadata flips to `COMPLETED`.

```
Client ──(1) POST /files──▶ API ──(2) metadata row PENDING──▶ DB
   ◀────(3) presigned URL──┘
   │
   └──(4) PUT bytes ───────────────────────────▶ Blob storage
                                                      │ (5) event: object created
                                                      ▼
                                          API/worker marks row COMPLETED
```

**Why it's safe.** The signature is computed with your secret credentials. The client never sees them; it just gets a URL that works for *that key, that verb, for a few minutes* (5-15 min typical for uploads *(approx)*). Tamper with the key or extend the expiry and the signature check fails.

**Trade-off.** Extra round trip (ask for URL, then upload). You also give up inspecting bytes in-flight; validation moves to after-the-fact (see 4.2).

**Anchor.** S3 presigned URLs, GCS signed URLs, Azure SAS tokens.

### 2.2 Simple direct download

Same trick in reverse.

- **Private content:** API checks "is this user allowed?", then returns a **presigned GET URL** (or a signed CDN URL) that expires soon. Client downloads straight from storage/CDN.
- **Public content** (product images): no signing needed; serve it from a CDN in front of the bucket.

The server again only moves a tiny JSON, not the file.

A nice bonus: because the URL is just HTTP, the client can send **Range** requests (`Range: bytes=1000000-1999999`) to fetch pieces: resume downloads, seek in a video, or fetch parts in parallel.

### 2.3 Resumable (multipart) uploads for large files

**Problem.** A single PUT of 5 GB over hotel Wi-Fi. At 4.9 GB the connection drops. Start over from zero? Painful. Also a single stream is slow, and S3 caps a single PUT at about 5 GB *(approx)*.

**Mechanism.** Break the file into **parts**, upload each part separately, then ask storage to stitch them together.

Using S3 multipart as the example:

1. **API server** calls `CreateMultipartUpload` on S3 (with its own credentials). **S3 creates and returns the `uploadId`**; the API stores it in the metadata row and sends it to the client.
2. **Client** slices the file into parts locally (min **5 MB** each except the last, up to **10,000 parts**, so up to 5 TB total *(approx)*).
3. For each part, the **API server signs a presigned URL for that part number** (local computation, no call to S3). The `uploadId` and `partNumber` are baked into the URL's query string. The client then makes **one separate `PUT` per part directly to S3**, several in parallel, and keeps each part's **ETag** (receipt) from the response.
4. **Client** sends `(uploadId, [ (partNo, ETag), ... ])` to the API, which calls `CompleteMultipartUpload` on S3. Storage assembles the object atomically.
5. If it breaks halfway: call `ListParts(uploadId)` to see what already arrived, upload **only the missing parts**.

Think of moving house with many small boxes instead of one giant piano: a dropped box costs you one box, not the whole move, and four friends can carry boxes at once.

**Gains:** resume after failure, parallel throughput, per-part retry, and a natural **progress bar** (parts done / total).

**Trade-offs:** more client logic (chunking, tracking part numbers, retries), more API calls, and **abandoned uploads leave orphaned parts that you pay for** until cleaned up (add a lifecycle rule to abort incomplete multipart uploads after, say, 7 days).

**Anchor.** S3 Multipart Upload, GCS resumable upload sessions, Azure block blobs (`PutBlock` + `PutBlockList`), the open **tus** protocol for resumable uploads.

**Rule of thumb:** small file (< ~100 MB *(approx)*) → single presigned PUT; big files or flaky networks (mobile) → multipart.

### 2.4 State synchronization challenges

Here's the subtle bit that separates real designs from toys. You now have **two sources of truth**: the blob store (has the bytes) and your DB (has the metadata). And the client uploads *behind your back*, so they can disagree:

- Row says `PENDING`, but the file is fully uploaded (your "complete" call never arrived).
- Row says `COMPLETED` (client lied or buggy), but there's no object.
- The client got a URL, never used it. A `PENDING` row sits forever.
- Object exists with no row at all (orphan), e.g. DB insert failed after URL was issued, or the row was deleted.

**Fixes:**

1. **Don't trust the client to say "done."** Let the storage service tell you: **S3 event notifications** (ObjectCreated → SQS/SNS/Lambda) or GCS Pub/Sub notifications. A consumer flips the row to `COMPLETED` (and can verify size/checksum).
2. **Status lifecycle:** `PENDING → UPLOADED → PROCESSED/READY` (or `FAILED`). Users only see `READY` files.
3. **Reconciliation job** (the janitor): periodically find `PENDING` rows older than the URL expiry + slack, and check storage (`HEAD object`). Exists → mark complete; missing → mark expired/delete the row.
4. **Lifecycle rules** on a `uploads/` prefix to auto-delete stale/orphaned objects and abort incomplete multipart uploads.
5. Use **random keys** (UUID) rather than the user's filename so uploads never collide or overwrite.

Same flavor as the dual-write problem from earlier patterns: when two systems must agree, pick **one event as the trigger** (the storage notification) and add a **periodic repair job** for the cracks.

### 2.5 Cloud provider terminology

| Concept | AWS | GCP | Azure |
|---|---|---|---|
| Blob / object storage | S3 | Cloud Storage (GCS) | Blob Storage |
| Temporary scoped URL | Presigned URL | Signed URL | SAS token |
| Chunked upload | Multipart Upload | Resumable upload | Block blobs (`PutBlock`) |
| CDN | CloudFront | Cloud CDN | Azure CDN / Front Door |
| "Object created" event | S3 Event Notifications | Pub/Sub notifications | Event Grid |

In an interview, say "S3 + presigned URLs + CloudFront" and move on; just show you know the names map across clouds.

---

## 3. Trade-offs of the whole pattern

**You gain**

- API servers stay small, cheap, and fast; they never carry file bytes.
- Storage and CDN scale effectively without limit, independent of your compute.
- Faster transfers (direct path, parallel parts, edge delivery) and resumability.
- Lower bandwidth bill on your servers.

**You lose / must handle**

- Client complexity (chunking, retries, progress).
- Two sources of truth to keep in sync (2.4).
- Validation and security move *after* the upload (virus scan, type check) because you didn't see the bytes.
- Presigned URLs are **bearer tokens**: anyone holding one can use it until it expires.

---

## 4. Common deep dives

### 4.1 "What if the upload fails at 99%?"

This is *the* question the multipart section is built for.

- With a single PUT: you start over. That's the pain.
- With multipart: client calls `ListParts(uploadId)` (or your API tracks parts), re-uploads only missing/failed parts, then completes. At 99% you re-send maybe one part.
- Retry each part with **exponential backoff + jitter**; idempotent since re-uploading the same part number just overwrites it.
- Persist the `uploadId` (and part ETags) client-side (localStorage / app storage) so it survives a page refresh or app restart; the API can also store it so a different device can resume.
- Verify integrity: send a **checksum** (Content-MD5 / SHA-256) per part so corruption is caught, not silently stored.
- Clean up truly abandoned uploads with the lifecycle rule (2.3).

### 4.2 "How do you prevent abuse?"

Your bucket is now reachable by the internet through the URLs you mint, so mint carefully:

- **Authenticate and authorize before issuing a URL.** No auth → no URL.
- **Short expiry** (minutes) and **scope to one key + one verb**.
- **Limit size and type.** A plain presigned PUT doesn't enforce max size well; use a **presigned POST with a policy** (`content-length-range`, `Content-Type` conditions), or validate server-side after upload and delete violators. Also declare the expected size up front and reject absurd values.
- **Quotas and rate limits** per user (files/day, GB/month), checked when issuing URLs.
- **Quarantine + scan.** Upload to a private `uploads/` (quarantine) prefix, run virus/malware/content-moderation scan (async worker, like the long-running-tasks pattern), then move or mark as `READY`. Never serve unscanned user content from your main domain.
- **Never let the user pick the key** (path traversal, overwriting others' files). Use your UUID keys.
- **Downloads:** private bucket + signed URLs/cookies; block public access by default.
- Block **hotlinking / bandwidth theft** with signed URLs, referrer checks, or CDN WAF rules.

### 4.3 "How do you handle metadata?"

The blob store is great at bytes and bad at queries ("show me all PDFs of user 7 uploaded last week"). So:

- Keep **metadata in a DB** (Postgres/DynamoDB): `file_id`, `owner_id`, `blob_key`, `size`, `content_type`, `checksum`, `status`, `created_at`, plus whatever the product needs (folder, name, tags, permissions).
- The row stores a **pointer** (the blob key), never the bytes. Search, listing, sharing, and permissions all hit the DB; only "get the bytes" goes to storage/CDN.
- Original filename lives in the DB; the object key is a random ID.
- Derived data (thumbnails, transcodes, extracted text) are **separate objects** with their own rows/keys, produced by a worker triggered from the upload event.
- Deleting = delete the row, then the object (or soft-delete and let lifecycle rules reclaim storage). Order matters so you don't leave rows pointing at nothing.

### 4.4 "How do you ensure downloads are fast?"

- **CDN in front of blob storage.** First request fills the edge cache near the user; later ones are served locally. Cuts latency and origin cost.
- **Signed CDN URLs / cookies** for private content (CloudFront signed URLs) so you get caching *and* access control.
- **Range requests + parallel download** for big files; clients can resume and fetch chunks concurrently.
- **Video:** don't serve one giant MP4. Transcode into multiple bitrates and chunk (HLS/DASH) for **adaptive streaming**, so playback starts immediately and adapts to bandwidth.
- **Right-size variants:** serve thumbnails/resized images, not the 20 MB original.
- **Compression and caching headers** (`Cache-Control`, ETag) for compressible/static content.
- For global *uploads*, use **transfer acceleration** (upload to the nearest edge, then over the provider's backbone) or regional buckets.

---

## 5. When to use it (and when not to)

**Use it when:** users upload/download files that are MBs to GBs: video (YouTube, TikTok, Netflix), file sync (Dropbox, Google Drive), photo sharing (Instagram), chat attachments (WhatsApp, Slack), document/PDF storage, ML datasets, backups, user-generated content.

**Don't bother when:**

- Files are tiny (a few KB, JSON payloads). Normal API calls are simpler.
- The server must process the bytes *synchronously before replying* (e.g. instant image validation in the request). Then you proxy on purpose, usually with strict size limits.
- The data is really structured and queried (rows, not files): that's a database.
- It's not the interesting part of the problem. If the question is about a rate limiter, don't spend 10 minutes on S3.

---

## 6. Interview script (60 seconds)

> "Files over about 10 MB go to blob storage like S3, with metadata in the DB. I won't proxy the bytes through my API, which would double bandwidth and tie up connections. Instead the client asks the API for an upload URL. I authenticate, create a `PENDING` metadata row with a UUID key, and return a short-lived presigned URL. The client uploads directly to S3; for big files I use multipart so I can upload parts in parallel and resume after failures. S3 fires an event on completion, which flips the row to `COMPLETED` and kicks off async processing like virus scanning or thumbnails. A reconciliation job cleans up stale pending rows and orphaned objects. Downloads use a CDN with signed URLs so access stays private but delivery is fast and edge-cached."

---

## 7. Worked example: Dropbox-style file upload

1. `POST /files {name, size, hash}` → API checks quota, inserts row `PENDING`, calls `CreateMultipartUpload`, returns `uploadId` + part URLs (client chunks at ~8 MB *(approx)*).
2. Client uploads parts in parallel, retries failures, persists `uploadId` locally.
3. Client calls `complete`; API calls `CompleteMultipartUpload`. S3 event confirms → row `UPLOADED` → scan worker → `READY`.
4. Sync clients detect `READY` rows (via polling/WebSocket) and download via signed CDN URLs, with Range requests for resume.
5. Janitor: aborts incomplete multipart uploads after 7 days; deletes `PENDING` rows with no object.

---

## 8. Cheat sheet

- Blob storage for files > ~10 MB; DB holds **metadata + pointer**.
- **Never proxy bytes.** Presigned URL = short-lived, single-key, single-verb permission.
- Upload: API (auth, row, URL) → client → storage. Download: signed URL / CDN.
- **Multipart** for big files: parallel, resumable (`ListParts`), progress; min part 5 MB, max 10k parts *(approx)*.
- **Two sources of truth:** trust storage events, not the client; status lifecycle; reconciliation job; lifecycle rules.
- **Abuse:** auth first, short expiry, size/type policy (presigned POST), quotas, quarantine + scan, UUID keys.
- **Fast downloads:** CDN, signed CDN URLs, range requests, adaptive streaming, resized variants.
- Names: S3/GCS/Azure Blob; presigned/signed/SAS; CloudFront/Cloud CDN/Front Door.

---

## 9. Self-test

1. Why is proxying a 2 GB upload through your API a bad idea? Name at least three costs.
2. What exactly does a presigned URL grant, and why is it safe to give to a client?
3. An upload dies at 99%. Walk through how multipart handles it versus a single PUT.
4. The row says `PENDING` but the object is in S3. How did that happen, and how do you prevent/repair it?
5. How do you stop a user from uploading a 50 GB file with a presigned URL?
6. Where do filenames, owners, and permissions live, and why not in the blob store?
7. How would you serve a private 4K video to a global audience quickly?
