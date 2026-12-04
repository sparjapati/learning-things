# BLOBs and Storing Large Objects

> "Data is a precious thing and will last longer than the systems themselves."
> — Tim Berners-Lee
>
> *The reason the "where do the bytes live" decision outlives the app that made it: a URL in a column, a LOB segment, or an S3 key is a commitment you'll still be honouring years later.*

**BLOB** stands for **Binary Large OBject**: a database column holding **raw bytes that the database itself does not interpret**. No character set, no structure, no ability to index or query the contents — the database stores it, replicates it, backs it up, and hands it back byte-for-byte.

Its sibling is **CLOB** (Character Large OBject): the same idea for *text*, so it does carry a character set and collation, and can participate in text search. Rule of thumb: **BLOB for bytes** (images, PDFs, encrypted payloads, a serialized Java object), **CLOB/TEXT for characters** (long descriptions, HTML, JSON as text).

## Real-life analogy: the sealed envelope in a filing cabinet

A BLOB column is a **sealed envelope filed inside a customer's folder** (**the table row**). The cabinet's index cards let you find the folder instantly by name or account number (**the row's ordinary indexable columns**), but the clerk never opens the envelope (**the database cannot index, filter, or search inside BLOB bytes**) — they just hand it over whole (**your application reads the bytes and interprets them**).

When envelopes get bulky, the drawer doesn't hold them at all: it holds a slip saying "shelf 12, box 4" (**a LOB locator / off-page pointer stored in the row, with the bytes living in a separate LOB segment or overflow page**). And every bulky envelope still goes into the nightly photocopy of the whole office (**the database backup**) and gets couriered to every branch office (**each replica**).

Take the analogy one step further and the envelope isn't in the building at all — the folder holds a courier tracking number (**an object-storage key, with the bytes in S3/GCS/Azure Blob Storage**). Customers collect parcels straight from the courier's depot with a time-limited collection slip (**a pre-signed URL**), so they never queue at the clerk's desk (**your app servers and database**).

## The word "blob" means four different things

Like "serialize," "blob" is overloaded — worth disambiguating before a confusing conversation:

| Usage | What it is |
|---|---|
| **SQL `BLOB` column** | A database type for uninterpreted bytes (this note's main subject) |
| **Azure Blob Storage / "blob storage"** | An **object storage service** — the S3 equivalent, where "blob" means "a stored object with a key" |
| **JavaScript `Blob`** | A browser File-API object representing immutable raw data, used with `File`, `fetch`, and `URL.createObjectURL` |
| **Git blob** | Git's internal object type holding a file's *contents* (as opposed to trees and commits) |

All four share the same core idea: **an opaque bag of bytes identified from outside, never interpreted by the thing storing it.**

## How databases actually store them

The important mechanic: large values are usually **not stored inline in the row**, because rows live in fixed-size pages and a multi-megabyte value would destroy page density.

![Three places the bytes can live: inline in the row for small values, an off-page LOB segment with a locator in the row, or external object storage with only a key and metadata in the row](images/blobs-and-large-object-storage-eraser.png)

| Database | Types | Storage behaviour |
|---|---|---|
| **MySQL/InnoDB** | `TINYBLOB` (255 B), `BLOB` (64 KB), `MEDIUMBLOB` (16 MB), `LONGBLOB` (4 GB); `TEXT` family for characters | With the default `DYNAMIC` row format, when a row is too big for its page (roughly half of a 16 KB page), long values are moved **whole** to **overflow pages**, leaving a 20-byte pointer in the row. `max_allowed_packet` limits how big a single value can be sent/received |
| **PostgreSQL** | `bytea` (up to 1 GB), plus separate **Large Objects** (`lo_*`, up to 4 TB) | `bytea` is subject to **TOAST**: once a row passes about 2 KB, values are compressed and/or moved to a side table automatically. Large Objects are chunked in `pg_largeobject` and support true streaming/seeking |
| **Oracle** | `BLOB`, `CLOB` (up to 4 GB × block size) | Row holds a **LOB locator**; bytes live in a LOB segment. `SecureFiles` adds dedup, compression, encryption |
| **SQL Server** | `VARBINARY(MAX)` (up to 2 GB), `NVARCHAR(MAX)` | Off-row once the row passes about 8 KB; `FILESTREAM`/`FileTable` keep bytes on NTFS while remaining transactional |

Because the bytes live elsewhere with a pointer in the row, **a query that doesn't select the column doesn't read them**: `SELECT id, title` stays cheap, while `SELECT *` (or an ORM loading the whole entity) chases every pointer and drags the bytes along.

## What big BLOBs cost the database

Off-row storage keeps pages dense, but the bytes are still *the database's* bytes. Every one of them is paid for in several places:

- **Every read that touches the column.** A list page that needs 20 titles but runs `SELECT *` over a table of 2 MB photos reads 40 MB instead of a few KB. Naming the columns fixes it, until an ORM entity with an eagerly loaded `ByteArray` field quietly undoes it.
- **The buffer pool / cache.** Blob pages compete with your hot index and row pages for the same memory. Reading a few large values can evict the pages every other query needed, so unrelated queries get slower.
- **The write-ahead log, and every replica.** A 2 MB insert writes 2 MB to the redo log/WAL (and to MySQL's binlog), and each replica must receive and apply those 2 MB. A burst of uploads shows up as replication lag for every other query reading from replicas (see [write-ahead-log](write-ahead-log.md)).
- **Backups and restores.** Every full backup copies every byte again, and point-in-time recovery archives every blob write. A 200 GB database of photos with 20 MB of real metadata takes 10,000× longer to restore than it needs to, and restore time is your recovery time.
- **Serving them.** A download goes client → app → database and back, holding a database connection and an app thread for as long as a slow mobile client takes to receive the bytes. A few hundred concurrent downloads can exhaust the connection pool, which takes down requests that never touched a blob.
- **Memory in your app.** Drivers often buffer a whole value (see the Java section below), so concurrent large reads multiply into heap pressure.

None of this is a problem at small sizes. A 2006 Microsoft Research study ("To BLOB or Not To BLOB", Sears, van Ingen and Gray), comparing SQL Server with a filesystem, found objects under about 256 KB were better kept in the database, objects over about 1 MB better kept outside it, with the range in between depending on the workload. Hardware has changed since, but the shape of the answer hasn't: small and tightly bound to the row → database; large or numerous → object storage.

## Reading and writing one from Kotlin

```kotlin
// JDBC: pass a stream rather than building one big ByteArray in your own code
conn.prepareStatement("INSERT INTO doc(id, body) VALUES (?, ?)").use { ps ->
    ps.setLong(1, id)
    ps.setBinaryStream(2, input, length)
    ps.executeUpdate()
}

conn.prepareStatement("SELECT body FROM doc WHERE id = ?").use { ps ->
    ps.setLong(1, id)
    ps.executeQuery().use { rs ->
        if (rs.next()) rs.getBinaryStream("body").use { it.copyTo(out) }
        // or: val b = rs.getBlob("body"); val n = b.length(); b.free()
    }
}
```

```kotlin
// JPA: @Lob maps the field to the dialect's BLOB/CLOB type
@Entity
class Document(
    @Id val id: Long,

    @Lob @Basic(fetch = FetchType.LAZY)   // LAZY on a basic field needs bytecode enhancement
    var body: ByteArray,                  // ByteArray → BLOB;  String → CLOB/TEXT

    @Lob var streamed: java.sql.Blob,     // locator-based, for streaming where the driver supports it
)
```

Gotchas that bite in practice:

- **`ByteArray` loads the entire value into heap.** A 200 MB document in a 512 MB container is an OOM.
- **`@Basic(fetch = LAZY)` is only a hint without bytecode enhancement**, so entities silently drag their blobs into memory on every load.
- **"Streaming" depends on the driver.** `getBinaryStream` keeps the value out of your own arrays, but pgjdbc reads a whole `bytea` into memory anyway (only Postgres Large Objects truly stream), and MySQL Connector/J buffers the entire result set unless you turn on streaming results.
- **A `Blob` locator is only valid while its transaction is open**, so reading it after the transaction closes throws.
- **Hibernate's default mapping can differ per dialect**: `bytea` vs `oid` on Postgres has caused many migrations.

## Storing a serialized object in a BLOB — and why to think twice

This is the historical reason Java developers meet BLOBs at all: take an object, run it through `ObjectOutputStream`, store the bytes in a column (see [java-serialization](../java/java-serialization.md)).

It works, and it's almost always the wrong long-term choice:

- The column is **opaque to SQL** — you cannot filter, aggregate, or index anything inside it. Every question about that data requires loading rows into the app and deserializing them.
- It **couples stored data to class definitions**. Rename a field and years-old rows become unreadable; the class becomes undeletable.
- It's **unreadable to every other tool** — no BI query, no `psql` inspection, no other language.
- Deserializing rows written by someone else is a **remote-code-execution surface**.

Modern alternative for structured data: a **`JSON`/`JSONB` column** (Postgres `jsonb`, MySQL `JSON`). You keep the schema flexibility that made a blob attractive, but the database can now index and query inside the value (`jsonb` GIN indexes, MySQL functional indexes on `JSON_EXTRACT`). Reserve BLOBs for data that genuinely *is* opaque bytes: images, PDFs, archives, ciphertext.

## Decision checklist: where should the bytes live?

| Question | In-database BLOB | Real-life example (BLOB) | External object storage | Real-life example (object storage) |
|---|---|---|---|---|
| How **big** are the values? | Small — up to tens/low hundreds of KB | A user's signature image, a generated PDF receipt, a QR code | Large or unbounded | Video uploads, MRI scans, ML training data |
| Must the bytes commit **atomically with the row**? | Yes — one transaction, one rollback | A signed consent document that must never exist without its record | No — eventual consistency is acceptable, with an orphan-cleanup job | A profile photo upload; a stray object is harmless |
| Does the client need to **download it directly at scale**? | No — traffic flows through your app and DB | An internal admin tool serving a few files a day | Yes — pre-signed URLs and CDN offload | Public product images served worldwide |
| How important are **backup size and restore time**? | Blobs inflate every dump, replica, and PITR archive | A small dataset where simplicity wins | Object storage is backed up independently and cheaply | A 4 TB media library that would make DB backups unusable |
| Are writes **frequent enough to load the WAL and replicas**? | No — a trickle of small values | A few hundred receipts a day | Yes — the blob bytes would dominate replication traffic | A chat app where users post thousands of photos a minute |
| Do you need **streaming/range reads** (seek, resume, partial)? | Awkward — possible via locators, but not what DBs optimise for | Reading a 50 KB thumbnail whole | Native — HTTP `Range`, multipart upload, resumable | Video seeking; resuming a failed 2 GB upload |
| What are your **ops constraints**? | Fewer moving parts: one system to secure, back up, and monitor | A small internal app with no cloud storage available | Requires bucket policies, lifecycle rules, credentials, cleanup | Anything already running in AWS/GCP/Azure |

If you need to **query inside** the content, it isn't a BLOB question at all: text belongs in `TEXT` (with full-text search), structured data in `JSON`/`JSONB`. For a file you need to filter on, extract what you need at upload time (a photo's dimensions, a PDF's page count) into ordinary columns of the metadata row.

**Practical default:** keep **metadata in the database** (owner, filename, content type, size, checksum, upload time, status) and the **bytes in object storage**, referenced by key. Store bytes in the database only when they're small and must be transactionally inseparable from the row.

## The default in practice: pre-signed URLs and a two-phase upload

- **Pre-signed URLs** — the client uploads/downloads directly to storage; your app only issues a time-limited signed URL. Bytes never touch your servers or your database.
- **Two-phase upload** — insert the metadata row as `PENDING`, let the client upload the object, then flip the row to `READY`. A background job sweeps stale `PENDING` rows and orphaned objects, which is how you get "close enough" atomicity across two systems (see [idempotency](idempotency.md) and [saga-pattern-compensating-transactions](saga-pattern-compensating-transactions.md) — this is a small saga).

The flow, step by step:

1. **Client → app: "I want to upload `cat.jpg`, 2 MB, `image/jpeg`."** The app checks the user may upload, inserts a row `{id, owner, key, size, type, status: PENDING}`, and returns a pre-signed PUT URL for that key, valid for about 15 minutes.
2. **Client → object storage: PUT the bytes** to the signed URL. Your app sees none of this traffic.
3. **Client → app: "upload `id` is done."** The app does **not** trust the client: it `HEAD`s the object to confirm it exists and its size (and checksum, if you required one) matches the row, then sets `READY`. Instead of waiting for the client, the app can also react to the storage's own "object created" event (S3 event notifications, GCS Pub/Sub notifications).
4. **Readers** fetch the row, see `READY`, and get a pre-signed GET URL or a CDN URL. Rows still `PENDING` are invisible.

```kotlin
// Step 1: record the upload, then hand back a short-lived URL (AWS SDK for Java v2)
fun startUpload(userId: Long, fileName: String, size: Long, contentType: String): UploadTicket {
    val key = "uploads/$userId/${UUID.randomUUID()}"
    val id = photos.insert(userId, key, fileName, size, contentType, status = Status.PENDING)
    val url = presigner.presignPutObject { req ->
        req.signatureDuration(Duration.ofMinutes(15))
            .putObjectRequest { it.bucket(BUCKET).key(key).contentType(contentType) }
    }.url()
    return UploadTicket(id, url)
}

// Step 3: confirm the object really is there and matches before trusting it
fun completeUpload(id: Long) {
    val photo = photos.find(id)
    val head = s3.headObject { it.bucket(BUCKET).key(photo.key) }   // throws NoSuchKeyException if absent
    require(head.contentLength() == photo.size) { "size mismatch" }
    photos.markReady(id)
}
```

What can go wrong, and who cleans it up:

| Failure | What's left behind | Cleanup |
|---|---|---|
| Client asks for a URL, then never uploads | A `PENDING` row, no object | Sweeper deletes `PENDING` rows older than, say, 24 hours |
| Client uploads, then never calls "done" (app closed, network dropped) | A `PENDING` row **and** an object | Sweeper `HEAD`s the key: if the object is there and valid, mark `READY` (or delete both, if that's the policy) |
| Client uploads after the URL expired | Nothing: storage rejects the PUT with 403 | Client asks for a new URL |
| Client uploads something other than what it declared (wrong size, a 2 GB file) | An object that doesn't match its row | Step 3's `HEAD` check rejects it; delete the object. A pre-signed PUT doesn't cap the size by itself; a pre-signed **POST** policy can (`content-length-range`) |
| A multipart upload of a large file is abandoned halfway | Invisible uploaded parts you still pay for | A bucket lifecycle rule that aborts incomplete multipart uploads after a few days |
| The row is deleted but the object isn't (or the reverse) | An orphan in one system | Delete the row first, then the object; a periodic reconciliation lists objects with no row |

## Key takeaways

- A BLOB is bytes the database stores but never interprets: no charset, no structure, no indexing or querying inside it. CLOB/TEXT is the character equivalent, and does have a charset.
- "Blob" is overloaded: a SQL column type, Azure's object-storage service, the browser File API type, and Git's content object — all meaning "opaque bag of bytes."
- Large values are stored **off-row** (InnoDB overflow pages, Postgres TOAST, Oracle LOB segments) with a pointer in the row, so queries that don't select the column stay cheap and `SELECT *` quietly gets expensive.
- The bytes are still the database's: they cost buffer-pool memory, WAL and replication traffic, backup size and restore time, and connections held while downloads trickle out.
- In Kotlin/Java, `ByteArray` pulls the whole value into heap, and many drivers buffer it even behind `getBinaryStream`; a `Blob` locator dies with its transaction.
- Storing a serialized object in a BLOB couples your database to your class definitions and blinds SQL to the content — prefer `JSON`/`JSONB` for structured data, and keep BLOBs for genuinely opaque bytes.
- Default architecture: **metadata rows in the database, bytes in object storage**, with pre-signed URLs for transfer, a `PENDING` → `READY` two-phase upload that verifies the object, and a sweeper for whatever a failed client leaves behind.

## See also

- [java-serialization](../java/java-serialization.md) — what those opaque bytes usually are when a Java app writes them, and why serialized objects make poor stored data.
- [choosing-sql-vs-nosql](choosing-sql-vs-nosql.md) — the neighbouring decision about where structured data belongs.
- [mysql-table-vs-mongo-document](mysql-table-vs-mongo-document.md) — row vs document shape, including where large fields hurt.
- [caching-fundamentals](caching-fundamentals.md) — why a CDN in front of object storage removes most read traffic.
- [database-sharding-partitioning-replication](database-sharding-partitioning-replication.md) — moving large columns off the primary is a step on the scaling ladder, and often removes the pressure that looked like a sharding problem.
- [write-ahead-log](write-ahead-log.md) — why every blob byte is written twice and shipped to every replica.
