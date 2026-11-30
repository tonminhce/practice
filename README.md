# Lộ trinh luyện tập — Middle Java (SQL · Java Core · Multithreading · OOP · DB/Index · Redis · Kafka)

> Mục tiêu: đạt chuẩn **Middle** trong ~16 ngày tự học có hướng dẫn, chủ động giải quyết bài tập tay và ôn lại toàn bộ lý thuyết.
>
> **7 nhóm bài tập — mỗi bài đều là một tình huống nghiệp vụ kèm code khung sẵn để bạn điền.**
> `05` (OOP), `07` (Java Core), `08` (SQL), `09` (Concurrency), `10` (Redis), `11` (Kafka) là **bài tập tình huống** — đọc đề, điền code, tự test.
>
> 🧠 **Cách đọc "bản chất":** mỗi khái niệm trong `05/06/10/11/12` được trả lời theo 3 câu: **là gì → tại sao thiết kế như vậy → đánh đổi gì / khi nào hỏng**. Đó là phần phân biệt Middle với Senior.
>
> 📚 **File 12** (`12-interview-question-bank.md`) là **bank 190 câu hỏi phỏng vấn 2 giờ** + 15 bài system design + 3 kịch bản mock — dùng để **tự kiểm tra** trước khi vào phòng thi.

---

## 0. Cách làm việc với tôi (quy trình)

Đây là mô hình **"bạn viết — tôi chấm"**. Mỗi bài đi qua 5 bước:

1. **Đọc phần Theory** của topic tương ứng (file `01-`, `02-`, `03-`, `06-`, `10-`, `11-`). File `05-`, `07-`, `08-`, `09-` là **bài tập tình huống** — không cần đọc theory trước, cứ làm rồi tôi sẽ trỏ lại đúng mục lý thuyết cần xem.
2. **Chấm điểm nhanh**: tự trả lời các câu hỏi "Test nhanh" ở cuối mỗi theory mà **KHÔNG mở tài liệu**. Ghi ra giấy.
3. **Làm bài tập code tay** — viết trong `answers/<ID>.java` (bài SQL dùng `answers/<ID>.sql`), **KHÔNG dùng IDE autocomplete**, biên dịch bằng `javac`, chạy bằng `java`. Mục tiêu: **code đúng logic, tự giải thích được từng dòng**.
4. **Gửi cho tôi** theo mẫu:

   ```
   ### Bài: C1 - Mở rộng equals/hashCode
   ```java
   // code của bạn
   ```
   **Tự đánh giá:** tôi nghĩ độ phức tạp O(n), tôi không chắc phần equals với null...
   **Câu hỏi của tôi:** có cần hashCode khi không vào HashMap không?
   ```

5. **Tôi chấm** theo rubric ở mục 5 bên dưới, trả về: điểm, lỗi cụ thể (kèm vị trí dòng), cách sửa, và **1 biến thể khó hơn** để bạn tự luyện tiếp.

### Không được làm
- Không paste code từ AI/Google vào bài nộp.
- Không dùng IntelliJ/VS Code autocomplete khi làm bài tay (mục tiêu là đánh vận tay với API, không phải autocomplete).
- Không bỏ qua phần "Giải thích" — ở phỏng vấn, **cách bạn nói** quan trọng ngang với code đúng.

---

## 1. Timeline gợi ý (14 ngày)

| Ngày | Topic | File | Bài tập | Mock |
|---|---|---|---|---|
| 1 | Java Core – OOP, String, equals/hashCode | `01-java-core.md` | C1–C2 | |
| 2 | Java Core – Collections | `01-java-core.md` | C3–C4 | |
| 3 | Java Core – Exception, Generic, Stream, JVM | `01-java-core.md` | C5–C6 | |
| 4 | **OOP / Design Patterns** — Strategy, Factory, SOLID | `05-oop-patterns.md` | O1–O3 | |
| 5 | **OOP / Design Patterns** — State, Observer, Decorator, refactor | `05-oop-patterns.md` | O4–O8 | |
| 6 | SQL – JOIN, GROUP BY, Subquery | `02-sql.md` | S1–S2 | |
| 7 | SQL – Window function, Transaction, MVCC | `02-sql.md` | S3–S5 | |
| 8 | **DB / Index hâu sâu** — B+tree, composite, covering, EXPLAIN | `06-db-index-deep-dive.md` | DB1–DB2 | |
| 9 | **DB / Index hâu sâu** — lock, deadlock, partition, sharding | `06-db-index-deep-dive.md` | DB3–DB4 | |
| 10 | Multithreading – Thread, synchronized, volatile, JMM | `03-multithreading.md` | M1–M2 | |
| 11 | Multithreading – ThreadPool, Concurrent Collections | `03-multithreading.md` | M3–M4 | |
| 12 | Multithreading – CompletableFuture, Deadlock, ThreadLocal | `03-multithreading.md` | M5–M7 | |
| 13 | **Redis** – storage engine, cache 3 vấn đề, lock, CDC | `10-redis-deep-dive.md` | RED1–RED3 | |
| 14 | **Kafka** – append-only log, ISR, rebalance, exactly-once | `11-kafka-deep-dive.md` | KF1–KF3 | |
| 15 | **Bài tình huống tổng hợp** (code mẫu + đề nghiệp vụ) | `07-` `08-` `09-` `10-` `11-` | 1 bài/topic | |
| 16 | **Mock interview** | `04-mock-interview.md` | — | 1 buổi 60' |

> Nếu bạn chỉ có **7 ngày**: ngày 1–2 = Java Core + OOP, ngày 3 = SQL + DB/Index, ngày 4–5 = Multithreading, ngày 6 = bài tình huống, ngày 7 = Mock + sửa bài.
>
> **Bắt đầu ở đâu?** Nếu bạn muốn đúng tinh thần yêu cầu (OOP + code mẫu) → mở `05-oop-patterns.md`, làm **O1 (MoMo vs ZaloPay)** ngay.

---

## 2. Tám trụ cột kiến thức

### A. Java Core
OOP, `==` vs `equals`/`hashCode`, String & immutability, Collections (HashMap/HashSet/ArrayList), Exception hierarchy, Generics & type erasure, Stream API, Optional, JVM memory model, GC, class loading, Java 8/11/17/21/25 features.

### B. SQL
JOIN (inner/left/right/full/cross/self), `GROUP BY` vs `HAVING` vs `WHERE`, aggregate & window function (`ROW_NUMBER`, `RANK`, `LAG/LEAD`, `SUM OVER`), CTE & recursive CTE, Index (B-tree, composite, covering), transaction & ACID, isolation level & MVCC, locking & deadlock, execution plan, N+1, pagination.

### C. Multithreading
Thread/Runnable/Callable/CompletableFuture, `synchronized`/`ReentrantLock`, `volatile`, `AtomicInteger` & CAS, Java Memory Model & happens-before, `ExecutorService`/`ThreadPoolExecutor`, `ConcurrentHashMap`, `BlockingQueue`, producer-consumer, `ReadWriteLock`/`StampedLock`, `ThreadLocal`, deadlock, virtual thread (Java 21).

### D. OOP & Design Patterns (`05-oop-patterns.md`)
SOLID (SRP/OCP/LSP/ISP/DIP) — hỏi cả về **vì sao vi phạm** chứ không chỉ định nghĩa. 16 pattern: Strategy, Factory, Abstract Factory, Builder, Singleton, Observer, State, Template Method, Adapter, Decorator, Facade, Proxy, Repository, Null Object, Iterator, Command. Bài tập là **refactor code có mùi** thành design đúng, không phải viết từ đầu.

### E. DB / Index hâu sâu (`06-db-index-deep-dive.md`)
B+tree & page/extent, clustered vs secondary, **回表**, covering index, leftmost prefix, composite index thứ tự Equality→Range→Order, các nguyên nhân optimizer **không dùng** index, đọc `EXPLAIN` (`type`/`Extra`), MVCC & read view, record/gap/next-key lock, deadlock + retry, redo vs binlog vs 2PC, `innodb_flush_log_at_trx_commit`, partition vs shard, bloat/fragmentation, 30 câu hỏi phỏng vấn.

### F. Redis hâu sâu (`10-redis-deep-dive.md`)
Event loop & I/O threads, storage engine (**SDS, dict + incremental rehash, listpack, quicklist, intset, skiplist**), `OBJECT ENCODING` & tối ưu memory, expire (lazy + active) **khác** eviction, RDB vs AOF, replication + PSYNC, Sentinel vs Cluster (16384 slot + hash tag), `MULTI/EXEC` vs Lua vs Pipeline, **3 vấn đề cache** (penetration/breakdown/avalanche), cache-aside race & CDC (Debezium/Canal), distributed lock + **fencing token** (giới hạn của Redlock), rate limiter (3 thuật toán), delayed queue, big key / hot key, chẩn đoán vận hành (`INFO`/`SLOWLOG`/`LATENCY`/`--bigkeys`), Spring Boot (Lettuce, serializer, `@Cacheable` bẫy), 30 câu hỏi phỏng vấn.

### G. Kafka hâu sâu (`11-kafka-deep-dive.md`)
**Append-only log** (partition = log, offset = vị trí, không phải id), file system là log (segment + sparse index + page cache), luồng Producer (RecordAccumulator, batching, nén, `acks`, ISR, idempotence PID+sequence, transactions), luồng Consumer (offset commit, `__consumer_offsets`, at-least-once), **consumer group & rebalance** (eager vs cooperative, KIP-848, 3 tham số dễ nhầm), retention & compaction, **KRaft** (vì sao bỏ ZooKeeper), partitioning/hot key/sticky partitioner, exactly-once **đúng phạm vi** + dual write → outbox + Debezium, Connect & Schema Registry, điều chỉnh hiệu năng, lag & vận hành, anti-pattern, so sánh RabbitMQ/Pulsar/SQS/Redis Streams, 30 câu hỏi phỏng vấn.

### H. Hạ tầng & phỏng vấn 2 giờ (`12-interview-question-bank.md`)
**Docker** (25): client/daemon/containerd/runc/moby, image layer + overlayfs + whiteout, multi-stage build, BuildKit cache mount, Compose v5 (`depends_on` ≠ healthy), resources, capabilities/seccomp/read-only, `docker.sock` là rủi ro, CI/CD + cosign + SBOM.
**Kubernetes** (50): control plane & reconcile loop, Pod/Deployment/StatefulSet/DaemonSet, scheduling & QoS & taints, Service/DNS/Ingress/NetworkPolicy/CNI, ConfigMap/Secret, PV/PVC/StatefulSet volume, liveness vs readiness vs startup, HPA/VPA/Cluster Autoscaler/KEDA, rolling update & canary, RBAC/Pod Security Admission/supply chain, **troubleshooting** (Pending, CrashLoopBackOff, OOMKilled, ImagePullBackOff, service không route, conntrack).
**System Design** (khung + 15 bài + 12 câu): framework 5 bước, 12 câu hỏi phải hỏi khách hàng, công thức QPS/storage/bandwidth/Little's Law, URL shortener, chat, news feed, flash sale, rate limiter, notification, video streaming, search, ride-hailing, payment ledger, job scheduler, analytics, multi-tenant SaaS, upload, recommendation.
**Ngoài ra**: 32 câu Kafka đào sâu, 22 câu Redis, 30 câu Java/SQL/OOP rapid-fire, 18 câu observability/CI-CD/security, 3 kịch bản mock 2 giờ, cheat sheet "triệu chứng → nguyên nhân → kiểm tra → sửa".

---

## 3. Rubric chấm điểm (mỗi bài 10 điểm)

| Tiêu chí | Điểm | Mô tả |
|---|---|---|
| **Đúng logic** | 4 | Output đúng với mọi case (kể cả edge case: null, empty, rỗng, concurrent) |
| **Concurrency correctness** | 2 | Không race condition, không deadlock, đúng visibility (riêng cho topic MT) |
| **Clean code / OOP** | 2 | Đặt tên rõ, tách hàm, không code smell, xử lý lỗi hợp lý |
| **Complexity** | 1 | Nêu được Big-O, biết khi nào tối ưu được |
| **Giải thích** | 1 | Tự nói rõ flow, trade-off, vì sao chọn cách này |

**Ngưỡng chuẩn bị phỏng vấn Middle:** ≥ 8/10 và không có lỗi ở tiêu chí "Đúng logic" hoặc "Concurrency correctness".

> **Riêng bài tình huống (`05/07/08/09`):** ngoài 10 điểm trên, tôi chấm thêm
> **"Trả lời được câu hỏi phỏng vấn kèm theo"** — mỗi bài đều có 2–4 câu hỏi phỏng vấn
> đính kèm. Trả lời sai/thiếu ở phần này = mất điểm ở tiêu chí "Giải thích".

---

## 4. Danh sách bài tập (tổng quan) — 73 bài

### 4.1 Bài lý thuyết gốc (file `01`–`03`)

**Java Core (6 bài):** C1 equals/hashCode · C2 String & StringBuilder · C3 HashMap mini · C4 LRU cache · C5 xử lý Exception & custom exception · C6 Stream API xử lý dữ liệu

**SQL (5 bài):** S1 truy vấn báo cáo JOIN + GROUP BY · S2 subquery/NOT EXISTS · S3 window function (top-N, running total, streak) · S4 thiết kế index & phân tích truy vấn chậm · S5 tổng hợp: thiết kế schema hệ thống đặt vé

**Multithreading (7 bài):** M1 counter thread-safe (4 cách) · M2 producer-consumer `BlockingQueue` · M3 `ThreadPoolExecutor` tuỳ chỉnh + shutdown graceful · M4 LRU cache thread-safe · M5 deadlock & cách phá · M6 `CompletableFuture` + `ThreadLocal` · M7 rate limiter + circuit breaker

### 4.2 OOP / Design Patterns (12 bài) — `05-oop-patterns.md`

| ID | Bài | Pattern chính |
|---|---|---|
| **O1** | **Cổng thanh toán: MoMo / ZaloPay / COD / Thẻ quốc tế** ★★★ | Strategy + Factory, ISP (COD không refund) |
| **O2** | Gửi thông báo: Email / SMS / Push / In-App ★★☆ | Strategy + Factory + Template Method |
| **O3** | Vòng đời đơn hàng ★★★ | State pattern (chuyển trạng thái hợp lệ) |
| **O4** | Engine khuyến mãi: nhiều luật cùng chạy ★★★ | Chain of Responsibility + Strategy |
| **O5** | Tách lớp Repository & Service ★★☆ | Repository + Dependency Inversion |
| **O6** | Builder: dựng request phức tạp ★★☆ | Builder + validation |
| **O7** | Tích hợp legacy: Adapter ★★★ | Adapter (bọc API cũ) |
| **O8** | Tính giá: Decorator ★★★ | Decorator (cộng dồn phí) |
| **O9** | Pipeline xử lý file ★★★ | Template Method |
| **O10** | Multi-tenant: Abstract Factory ★★★ | Abstract Factory (mỗi tenant một bộ) |
| **O11** | Singleton & Configuration ★★☆ | Singleton thread-safe + DI caveat |
| **O12** | **Refactoring: từ code smell đến SOLID** ★★★ | Bảng "code smell → pattern" + chứng minh không đổi hành vi |

### 4.3 DB / Index (4 bài) — `06-db-index-deep-dive.md`

**DB1** Thiết kế index cho 3 query (composite + covering, giải thích leftmost prefix) ★★★ ·
**DB2** Tìm & sửa query chậm ★★★ ·
**DB3** Deadlock & transaction trong "chuyển tiền" ★★★ ·
**DB4** Phân tích & tối ưu từ slow query log ★★★★

### 4.4 Java Core tình huống (8 bài) — `07-java-core-scenarios.md`

**JC1** Mã đơn hàng + parse mã giảm giá (String/regex) · **JC2** Value object `Money` & `ProductId` (BigDecimal) · **JC3** Kho nhiều chi nhánh (EnumMap/EnumSet) · **JC4** Luồng đặt hàng null-safe (Optional) · **JC5** Báo cáo doanh số + top-K (Stream/PriorityQueue) · **JC6** Xếp hạng khách hàng (Comparator) · **JC7** Event domain bằng `record` + `sealed` (Java 17) · **JC8** Validation & Result pattern

### 4.5 SQL tình huống (8 bài) — `08-sql-scenarios.md`

**SQ1** Tồn kho đa kho (JOIN + GROUP BY + pivot) · **SQ2** Danh mục phân cấp + điểm đánh giá có trọng số (recursive CTE) · **SQ3** Bảng giá theo bậc + coupon + flash sale (CASE + cap) · **SQ4** Star schema analytics (cohort, RFM, share %) · **SQ5** Funnel event tracking (cửa hộp thư + phát hiện thiếu event) · **SQ6** Transaction & concurrency (atomic UPDATE, idempotency, deadlock retry) · **SQ7** 5 truy vấn chậm — tìm & sửa (index) · **SQ8** Thiết kế hệ thống food-delivery (7+ bảng)

### 4.6 Concurrency tình huống (8 bài) — `09-concurrency-scenarios.md`

**CTS1** Pipeline đơn hàng song-parallel (CompletableFuture) · **CTS2** Rate limiter token bucket vs sliding window · **CTS3** **Flash sale — 4 cách implement + so sánh** (CAS / ReentrantLock / synchronized / check-then-act hỏng) · **CTS4** LRU + TTL cache thread-safe · **CTS5** Import file lớn (producer-consumer, poison pill) · **CTS6** Graceful shutdown (ThreadFactory, dead-letter, k8s) · **CTS7** Circuit breaker + bulkhead · **CTS8** ThreadLocal/MDC + virtual thread (Java 21)

### 4.7 Redis tình huống (8 bài) — `10-redis-deep-dive.md`

**RED1** Giỏ hàng & chống oversell (Lua atomic, idempotency) · **RED2** Rate limiter — 3 thuật toán (fixed/sliding/token bucket) · **RED3** Cache product & 3 vấn đề cache (jitter, null cache, L1+L2) · **RED4** Idempotency & chống duplicate order (claim atomic, IN_PROGRESS vs DONE) · **RED5** Distributed lock + **fencing token** (chứng minh stale write) · **RED6** Hàng đợi trễ (ZSet + Lua pop + DLQ) · **RED7** Đồng bộ cache với DB bằng **binlog CDC** (outbox + Debezium) · **RED8** Vận hành Redis (chẩn đoán memory/latency/big key)

### 4.8 Kafka tình huống (7 bài) — `11-kafka-deep-dive.md`

**KF1** Đặt vé: partition theo key + ordering + idempotent consumer · **KF2** Outbox pattern (dual write → CDC) · **KF3** Retry topic + DLQ + backoff (Spring Kafka) · **KF4** Consumer group, hot partition & xử lý lag · **KF5** Exactly-once: idempotent consumer + transaction API · **KF6** Kafka Streams: windowed count + top-K · **KF7** Vận hành: thiết kế topic/partition/retention cho 10M event/ngày

**Mock:** 1 buổi phỏng vấn 60 phút (vòng lý thuyết 20' + code tay 30' + hỏi ngược 10') — xem `04-mock-interview.md`.

---

## 5. Cấu trúc thư mục

```
java-mid-interview/
├── README.md                  <- file này
├── 01-java-core.md            <- theory + bài tập Java Core (C1–C6)
├── 02-sql.md                  <- theory + bài tập SQL (S1–S5)
├── 03-multithreading.md       <- theory + bài tập MT (M1–M7)
├── 04-mock-interview.md       <- kịch bản mock + câu hỏi nhà tuyển dụng
├── 05-oop-patterns.md         ★ O1–O12  (OOP + 16 pattern + SOLID)
├── 06-db-index-deep-dive.md   ★ DB1–DB4 (index hâu sâu + 30 câu hỏi)
├── 07-java-core-scenarios.md  ★ JC1–JC8 (bài tình huống, code mẫu)
├── 08-sql-scenarios.md        ★ SQ1–SQ8 (bài tình huống SQL, PostgreSQL 14+)
├── 09-concurrency-scenarios.md★ CTS1–CTS8 (bài tình huống concurrency)
├── 10-redis-deep-dive.md      ★ RED1–RED8 (Redis bản chất + 30 câu hỏi)
├── 11-kafka-deep-dive.md      ★ KF1–KF7  (Kafka bản chất + 30 câu hỏi)
├── 12-interview-question-bank.md ★ 190 câu hỏi + 15 bài system design + 3 mock 2h
│                                  (Docker 25 · K8s 50 · Kafka 32 · Redis 22
│                                   · System Design 27 · Java/SQL/OOP 30
│                                   · Observability/CI-CD/Security 18)
└── answers/                   <- bạn lưu code của mình vào đây
    ├── C1.java
    ├── O1.java
    ├── JC1.java
    ├── SQ1.sql
    ├── CTS1.java
    ├── RED1.java
    ├── KF1.java
    └── ...
```

Compile nhanh (Windows, Git Bash):
```bash
cd C:/temp/java-mid-interview/answers
javac O1.java && java O1
```

> **Mẹo:** file `08-sql-scenarios.md` giả định **PostgreSQL 14+** (có `FILTER`, `GENERATE_SERIES`, CTE, `RETURNING`). Nếu công ty bạn dùng MySQL 8, mỗi bài có ghi chú chuyển đổi.

---

## 6. Bắt đầu

**Có 4 lối vào, chọn theo tình huống:**

**Lối A — muốn ôn lý thuyết chắc trước:** mở `01-java-core.md`, đọc **Phần 1: Lý thuyết** + **Phần 2: Test nhanh** (15 câu), trả lời 15 câu đó cho tôi **bằng câu chữ, không cần đúng hết** — tôi sẽ chấm và đưa bạn vào C1.

**Lối B — muốn làm bài tình huống ngay (đúng tinh thần yêu cầu):** mở `05-oop-patterns.md`, làm **O1** — bài "Payment: MoMo vs ZaloPay, thêm gateway mới không được sửa code cũ". Bài đó có sẵn code khung `BadPaymentProcessor` để bạn refactor, kèm câu hỏi phỏng vấn và tiêu chí chấm.

**Lối C — đã đi qua Java/SQL/MT, giờ mở rộng sang hạ tầng:** đọc `10-redis-deep-dive.md` rồi `11-kafka-deep-dive.md`. Hai file này viết theo kiểu **"bản chất"**: mỗi khái niệm trả lời *là gì → tại sao thiết kế như vậy → đánh đổi gì*. Đọc Phần 1 trước, làm bài tập sau.

**Lối D — sắp vào phòng phỏng vấn 2 giờ, cần biết sẽ bị hỏi gì:** mở `12-interview-question-bank.md`. File này có **190 câu hỏi** (Docker 25 · Kubernetes 50 · Kafka 32 · Redis 22 · System Design 27 · Java/SQL/OOP 30 · Observability 18) + **15 bài system design** + **3 kịch bản mock 2 giờ**. Bắt đầu ở **PHẦN 0** (khung 2 giờ, time-box, bảng "câu nào hỏi khi nào") — đó là thứ quyết định bạn có hỏi đúng hướng không.

Lưu ý: **đừng tra Google khi trả lời test nhanh** — mục tiêu là biết mình nhớ được bao nhiêu. Với bài tình huống thì được phép tra lý thuyết, nhưng **không được tra lời giải**.
