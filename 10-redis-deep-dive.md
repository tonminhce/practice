# 10 — Redis: từ bản chất đến vận hành

> Bổ sung cho `01-java-core.md` (Java Core), `02-sql.md` (SQL).
> Ở đây Redis được luyện **qua hệ thống thật**: cache sản phẩm, giỏ hàng, chống oversell, rate limit, hàng đợi trễ, lock phân tán.
> **Trọng tâm: hiểu BẢN CHẤT.** Không phải "nhớ lệnh", mà là **"tại sao nó hoạt động như vậy, và đánh đổi gì"**.
>
> **Môi trường:** Redis 8.x — bản feature mới nhất **8.10.0 (07/2026)**, patch mới nhất **8.10.2 (10/2026)**. Redis **không có bản Windows chính thức** từ 3.x → dùng **Docker** (`docker run -p 6379:6379 redis:8.10`) hoặc **WSL2**, hoặc **Memurai** (Windows-native, API tương thích).

---

## PHẦN 0: CÁCH TRẢ LỜI CÂU HỎI REDIS TRONG PHỎNG VẪN

### Công thức 5 bước

```
1. ĐỊNH NGHĨA    → Redis là gì, giải quyết vấn đề gì
2. BẢN CHẤT     → Vì sao thiết kế như vậy (đây là phần phân biệt Middle vs Senior)
3. ĐÁNH ĐỔI     → Mất gì khi dùng nó, khi nào KHÔNG nên dùng
4. TÌNH HUỐNG   → Trong hệ thống của tôi, tôi dùng nó thế nào
5. VẬN HÀNH     → Nó chết thì sao? TTL, eviction, persistence, monitoring
```

### Bảng "câu hỏi nào hỏi gì"

| Câu hỏi phỏng vấn | Đáp án bắt buộc có |
|---|---|
| "Redis dùng để làm gì?" | Cache, distributed lock, counter, rate limit, leaderboard, delay queue, pub/sub — kèm **1 ví dụ nghiệp vụ thật** |
| "Vì sao nhanh?" | In-memory + O(1) + single-thread không lock + event loop + OS page cache |
| "Cache 3 vấn đề?" | Penetration / Breakdown / Avalanche — phải phân biệt được **cơ chế**, không nói mơ hồ |
| "Mất dữ liệu thì sao?" | RDB/AOF, mất tối đa 1s với `everysec`, và **quyết định: cache thì được mất, lock/durable thì không** |
| "Lock phân tán có an toàn không?" | `SET NX PX` + release bằng Lua + **fencing token** → nói rõ **giới hạn của Redlock** |
| "Cache và DB lệch nhau thì sao?" | TTL + delayed double delete / binlog CDC (Canal/Debezium) + versioning |
| "Redis cluster hay sentinel?" | Chọn theo: cần sharding không? cần tự failover không? |
| "Big key / hot key?" | Nhận diện + hậu quả + cách xử lý cụ thể |

> 💡 **Mẹo:** Câu hỏi "vì sao nhanh" của Redis là **bẫy**. Ai chỉ trả lời "vì in-memory" thì đó là học sinh. Trả lời chuẩn phải nói: *"In-memory là điều kiện cần, nhưng không phải lý do chính. Lý do chính là **mô hình single-thread không cần lock**, nên không có context switch, không có race, cache CPU luôn nóng — kết hợp với cấu trúc dữ liệu O(1) và I/O multiplexing (epoll) thay vì 1 thread/1 connection."*

---

## PHẦN 1: BẢN CHẤT — 12 chủ đề, đọc kỹ phần này trước khi làm bài

### 1.1 Redis thật sự là gì

> **Bản chất:** Redis là **một cấu trúc dữ liệu lớn nằm trong RAM**, được truy cập qua giao thức text (RESP) hoặc binary. Nó **không phải** database theo nghĩa ACID, **không** có join, **không** có query planner.
>
> Ba điều kiện cùng lúc tạo nên đặc tính của Redis:
> 1. **Dữ liệu nằm trong RAM** → không có đĩa I/O trong đường đi chính.
> 2. **Một thread duy nhất thực thi lệnh** → không cần lock, không cần context switch giữa các thread khi xử lý lệnh.
> 3. **Cấu trúc dữ liệu chuyên biệt, O(1) hoặc O(log N)** → không phải bảng băm bình thường.

**Điều KHÔNG đúng về Redis — hay gặp trong phỏng vấn:**

| Người phỏng vấn hỏi | Câu trả lời sai | Câu trả lời đúng |
|---|---|---|
| "Redis là database?" | "Là database NoSQL" | Nó là **cache / data structure server**. Không có schema, không có transaction ACID đầy đủ, không có foreign key. Nó **không thay thế** DB chính. |
| "Vì sao nhanh?" | "Vì in-memory" | In-memory là **điều kiện cần**, lý do chính là **single-thread không lock + O(1)**. In-memory một mình thì Memcached cũng vậy mà vẫn chậm hơn khi tải cao. |
| "Redis không bị block?" | "Không, vì single thread mà" | Single thread = **một lệnh chậm chặn TẤT CẢ**. `KEYS *` trên 10M key chặn server vài giây. Không có "đa luồng" cứu bạn — có I/O threads (chỉ đọc/ghi socket) và background threads (fork, rewrite, defrag). |
| "Redis có ACID không?" | "Có, MULTI/EXEC" | MULTI/EXEC **không rollback**: lệnh 1 lỗi thì lệnh 2 vẫn chạy. Chỉ có **atomicity** (không ai xen vào giữa), không có **isolation/durability** đầy đủ. |
| "Redis thay thế DB?" | "Được" | Chỉ dùng cho dữ liệu **dựng lại được** (cache, session, counter, rate limit). Không dùng cho dữ liệu chỉ có ở Redis. |

---

### 1.2 Kiến trúc bên trong: event loop, I/O threads, background threads

> **Bản chất:** Redis chia làm **3 nhóm thread**:
> - **Main thread** (1): thực thi lệnh + chạy cron + `serverCron`.
> - **I/O threads** (Redis 6+, mặc định `io-threads 0` = tắt; bật khi cần ~4): chỉ **đọc/ghi socket**, không xử lý logic.
> - **Background threads**: `BGSAVE` (fork), `BGREWRITEAOF` (fork), **lazy free** (`UNLINK` — giải phóng bộ nhớ nền), **active defrag** (nén lại heap).

**Event loop — 2 loại sự kiện:**

```
        ┌──────────────────────── MAIN THREAD ────────────────────────┐
        │                                                            │
  file events (đọc/ghi socket)          time events (cron định kỳ)    │
        │                                                            │
        │  ┌──────────────────────────────────────────┐              │
        └─▶│  fileEventHandler()  →  beforeSleep()    │◀─────────────┘
           │        ↓                    ↓              │
           │  đọc query từ client    activeExpireCycle()│  (quét key hết hạn)
           │        ↓                incrementalRehash()│  (rehash từng bước)
           │  processCommand()        databasesCron()    │
           │        ↓                                 │
           │  call() → trả reply                      │
           └──────────────────────────────────────────┘
                    (không có lock, không context switch)
```

**Vì sao single-thread lại NHANH?**

| Lý do | Giải thích |
|---|---|
| **Không cần lock** | Không có race → không cần `synchronized`, không cần CAS loop → code đơn giản, không có đường code chậm bất ngờ. |
| **Không context switch** | Thread I/O + context switch tốn vài µs; lệnh Redis trung bình ~1µs → nếu phải switch mỗi lệnh thì hỏng hệ thống. |
| **CPU cache luôn nóng** | Dữ liệu thường xuyên truy cập nằm trong L1/L2/L3 của 1 core. |
| **Không phải chờ I/O** | Dữ liệu trong RAM → không chờ đĩa. |
| **I/O multiplexing** | `epoll` (Linux) xử lý hàng nghìn connection trên **1 thread** thay vì 1 thread/connection (kiểu blocking I/O). |

**Đánh đổi — khi nào single-thread trở thành vấn đề:**

| Tình huống | Hậu quả | Cách xử lý |
|---|---|---|
| `KEYS *` trên 10M key | Chặn server vài giây | Dùng `SCAN` (incremental) |
| Lệnh quá nặng: `SORT` trên list 1M phần tử, `KEYS`, `HGETALL` trên hash 1M field | Chặn | Tách dữ liệu, dùng `HSCAN`/`SSCAN`/`ZSCAN` |
| Lua script dài | Chặn toàn bộ server (Lua chạy đồng bộ) | Script ngắn & idempotent, cân nhắc `FUNCTION` + `shebang` |
| `BGSAVE` fork | Copy-on-write làm **tăng RSS** tức thời, có thể OOM | `vm.overcommit_memory=1`, tránh fork đúng lúc tải cao |
| Value quá lớn (>10MB) | Serialization/deserialization chiếm thời gian, block | Tách nhiều key nhỏ, dùng hash field |
| `DEL` key 1GB | Giải phóng đồng bộ → block | Dùng `UNLINK` (giải phóng nền) |

> ⚠️ **Sai lầm phổ biến:** tưởng Redis "đa luồng nên nhanh". I/O threads **không** xử lý lệnh. Một lệnh nặng vẫn chặn mọi client.

---

### 1.3 Storage engine: SDS, dict, listpack, skiplist, intset

Đây là phần **ít ai nói** nhưng là phần "bản chất" thật sự. Redis **không** lưu mọi thứ bằng `String` + `HashMap<String,String>` như Java.

#### 1.3.1 SDS — Simple Dynamic String (chuỗi)

Thay vì dùng `char*` + `strlen()` (O(n) mỗi lần), Redis dùng SDS:

```
  ┌──────────┬──────────┬──────────┬──────────┬───────────────────────┐
  │ len (8B) │alloc(8B) │ flags(4B)│ buf ...  │ '\0' (null terminator) │
  └──────────┴──────────┴──────────┴──────────┴───────────────────────┘
      độ dài      capacity      loại header    dữ liệu
```

- `len` lưu sẵn → `strlen` là O(1).
- `alloc` biết trước capacity → `APPEND` không cần cấp phát lại mỗi lần.
- **Binary-safe**: chứa được `\0` bên trong → khác `char*` của C.
- 5 header: `sdshdr5` (3B) / `sdshdr8` (16B) / `sdshdr16` / `sdshdr32` / `sdshdr64` → chọn header nhỏ nhất vừa đủ.

**2 kiểu lưu string:**
| Encoding | Khi nào | Vì sao |
|---|---|---|
| `embstr` | len ≤ 44 byte | Gộp header SDS + object header vào **1 allocation** → 1 con trỏ thay vì 2, giảm số lần malloc, cache locality tốt hơn. |
| `raw` | len > 44 byte | Header `sdshdr8` (16B) + buffer vượt ngưỡng allocator size-class 64B của jemalloc → tách thành 2 allocation. |

> 💡 **Bài học bản chất:** con số **44** không phải ngẫu nhiên — nó là ranh giới mà `16 (object header) + 3 (sdshdr5) + len + 1` vừa nằm trong size-class 64 byte của jemalloc. Redis **tối ưu theo allocator**, chứ không theo lý thuyết.

#### 1.3.2 dict — bảng băm + incremental rehashing

```
  ┌───────────┐   ┌───────────┐   ┌───────────┐
  │  hash     │──▶│  ht[0]    │   │  ht[1]    │  ◀── bảng "mới" (đang mở rộng)
  │  table    │   │ (cũ)      │   │ (mới)     │
  └───────────┘   └───────────┘   └───────────┘
        rehashidx ─────────────────────────────────►
```

- Redis **không** rehash một lần (dừng server vài giây với dict lớn).
- Nó **rehash từng bước**: mỗi lần chạy lệnh, xử lý `rehashidx` bucket → tăng dần → server không bao giờ bị nghẽn.
- `dictExpand()` khi `used/size > 1` → size luôn là lũy 2.
- Hash: `siphash` (mặc định từ 3.2, chống hash-flooding DoS).

#### 1.3.3 listpack / quicklist / intset — nén cấu trúc

| Cấu trúc | Dùng cho | Nguyên lý |
|---|---|---|
| **listpack** (thay `ziplist` từ 7.0) | Hash nhỏ, ZSet nhỏ | Mảng byte liên tục, chiều dài mỗi entry dạng **varint**. Không con trỏ → ít overhead, không phân mảnh heap, cache-friendly. |
| **quicklist** | List | Linked list **của các listpack**. Redis 7 gộp quicklist cũ (node = ziplist) thành node = listpack. |
| **intset** | Set chỉ chứa số nguyên | Mảng số nguyên **sorted** + binary search. Chỉ dùng khi mọi phần tử là int. |
| **skiplist** | ZSet lớn | Cấu trúc phân tầng giống链表跳表: tìm theo score O(log N). ZSet = **skiplist + dict** (dict để tra score → member O(1)). |
| **embstr/raw** | String | xem 1.3.1 |

#### 1.3.4 Bảng encoding — `OBJECT ENCODING key`

| Kiểu | Encoding nhỏ (nén) | Encoding lớn (đầy đủ) | Ngưỡng chuyển |
|---|---|---|---|
| String | `embstr` | `raw` | 44 byte |
| Hash | `listpack` | `hashtable` | `hash-max-listpack-entries` (mặc định **128**) hoặc `hash-max-listpack-value` (**64** byte) |
| List | `listpack` (quicklist) | `quicklist` | `list-max-listpack-size` (128) |
| Set | `listpack` (chỉ số nguyên) | `intset` (chỉ số nguyên) | `set-max-intset-entries` (512) |
| Set | `listpack` | `hashtable` | `set-max-listpack-entries` (128) |
| ZSet | `listpack` | `skiplist` | `zset-max-listpack-entries` (128) |

> 💡 **Vì sao quan trọng:** Một hash 200 field nhưng mỗi field nhỏ → vẫn `listpack` → **rất** ít memory. Một hash 100 field nhưng 1 field là 100KB → `hashtable`. Đây là lý do `OBJECT ENCODING` là câu hỏi phỏng vấn hay: *"bạn có biết Redis đang lãng phí memory không?"*

**Ví dụ memory thực tế (một hash 100 field, field name dài 20 ký tự):**
- `listpack`: ~2.5 KB
- `hashtable`: ~8 KB (mỗi entry có overhead entry + dictEntry + sds riêng)

#### 1.3.5 RedisObject — header 16 byte

```
 4 bit type | 4 bit encoding | 24 bit LRU/LFU | 16 bit refcount | 8 bit pointer
 ├──────────┴────────────────┴───────────────┴───────────────┴──────────┐
 │                              16 bytes header                          │
 └──────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
                              pointer tới giá trị thực
```

- `refcount` → **reference counting**, tự free khi về 0 (không cần GC).
- `LRU` 24 bit → lưu timestamp rời nhất (LRU) hoặc counter (LFU) → dùng cho eviction.

> **Bản chất:** Redis **không có GC**. Bộ nhớ được giải phóng bằng refcount + lazy free. Đó là lý do "một lệnh có thể chặn" — `DEL` 1 triệu phần tử = 1 triệu lần `free()`.

---

### 1.4 Expiration & Eviction — hai cơ chế KHÁC NHAU

Đây là điểm hay bị nhầm. **Hết hạn ≠ bị loại khỏi memory**.

#### 1.4.1 Expiration (TTL) — 2 cơ chế

```
  (1) LAZY EXPIRATION
      Đọc key → thấy đã hết hạn → trả nil + xoá (DEL)
      → CHỈ xảy ra khi có ai đọc key đó

  (2) ACTIVE EXPIRATION (chạy trong serverCron mỗi 100ms)
      → lấy NGẪU NHIÊN 20 key từ các db có TTL
      → xoá những key đã hết hạn
      → nếu > 25% mẫu đã hết hạn → lặp lại (cho tới khi còn <25%)
```

- **Độ chính xác TTL**: Redis đếm theo **mili-giây**, nhưng trả về `TTL` làm tròn **giây** → key có TTL 1ms có thể hiện `TTL = 1`.
- **Replica**: replica **không** tự quét xoá; nó chờ `DEL` từ master. Master xoá → gửi `DEL` qua replication stream.
- **Không có TTL** → `PERSIST`.

#### 1.4.2 Eviction — khi RAM đầy

Khi `used_memory > maxmemory`, Redis **phải** loại bỏ key để sống sót, theo `maxmemory-policy`:

| Policy | Loại bỏ key nào | Dùng khi |
|---|---|---|
| `noeviction` | Không loại → **lệnh ghi trả lỗi OOM** | Redis là **database** (không được mất dữ liệu) — nên trả lỗi để app xử lý |
| `allkeys-lru` | Key bất kỳ, loại cái ít dùng nhất | **Cache thuần** — phổ biến nhất |
| `allkeys-lfu` | Key bất kỳ, loại cái ít dùng nhất (theo tần suất) | Cache có xu hướng truy cập lệch (skew) |
| `allkeys-random` | Ngẫu nhiên | Chống "pollution" bằng key quá lớn |
| `volatile-lru` / `volatile-lfu` / `volatile-random` / `volatile-ttl` | **Chỉ** key có TTL | Khi key không có TTL là dữ liệu quan trọng không được xoá |

> ⚠️ **Bẫy phỏng vấn:** `volatile-lru` với nhiều key **không có TTL** → Redis **không loại được gì** → vẫn OOM, và có thể còn loại hết key có TTL trong khi key quan trọng vẫn ở lại. Đây là lý do `allkeys-lru` an toàn hơn cho cache.

#### 1.4.3 TTL cho cache — quy tắc thiết kế

| Loại dữ liệu | TTL | Ghi chú |
|---|---|---|
| Dữ liệu tĩnh (danh mục, cấu hình) | Không TTL hoặc rất dài (24h) | Invalidate bằng sự kiện |
| Dữ liệu có hạn (flash sale) | TTL = thời gian còn lại của sự kiện | Không dùng TTL cố định |
| Cache trang list | 5–10 phút + **jitter** (xem 1.6.3) | |
| Session | 30 phút – 7 ngày, refresh khi active | |
| Counter / rate limit | Bằng đúng window (vd 60s) | TTL = window |
| Lock | TTL ngắn (5–30s) + watchdog gia hạn | |

---

### 1.5 Persistence — Redis có mất dữ liệu không?

> **Bản chất:** Redis là cache, nên **mất dữ liệu là chấp nhận được** trong phần lớn trường hợp. Nhưng "chấp nhận được" khác "không kiểm soát". Bạn phải **biết chính xác** mất được bao nhiêu và trong bao lâu.

#### 1.5.1 RDB — snapshot toàn bộ dataset

```
t0: BGSAVE → fork() → child ghi dataset ra file dump.rdb
              │
              └── parent vẫn phục vụ, nhưng mọi thay đổi trong lúc
                  child ghi → COW (copy-on-write) copy page bị sửa
                  → RSS tăng tạm thời (có thể +50-100% RAM)
t1: child xong → đổi tên file → báo "Background saving terminated with success"
```

- Ưu: file nhỏ gọn, nạp nhanh, chỉ ghi **1 lần/định kỳ**.
- Nhược: **mất dữ liệu kể từ lần snapshot cuối**.
- `rdbcompression yes` (mặc định), `rdbchecksum yes` (mặc định, phát hiện file hỏng).
- Cần `vm.overcommit_memory=1` — nếu không, `fork()` fail khi RAM gần đầy.

#### 1.5.2 AOF — append mọi lệnh ghi

| `appendfsync` | Bảo đảm | Throughput | Khi nào |
|---|---|---|---|
| `always` | Không mất (tính cả OS cache) | **Rất thấp** (fsync mỗi lệnh) | Dữ liệu không được mất 1 byte |
| `everysec` (mặc định) | Mất tối đa ~1 giây | Cao | **Mặc định, hợp lý cho 99% trường hợp** |
| `no` | Mất theo OS (có thể vài giây–phút) | Cao nhất | Chỉ cache, không quan tâm |

- `BGREWRITEAOF`: khi file AOF phình to → fork child viết lại file AOF gọn (chỉ giữ trạng thái cuối) → atomic replace.
- `aof-use-rdb-preamble yes` (mặc định): AOF bắt đầu bằng **đoạn RDB snapshot** rồi mới append lệnh → vừa nhỏ vừa nạp nhanh.

#### 1.5.3 Bảng chọn

| Kịch bản | Cấu hình | Mất được |
|---|---|---|
| Cache thuần (không cần sống sót) | `save ""` + `appendonly no` | Mất tất cả khi restart (OK) |
| Session store | `appendonly yes`, `appendfsync everysec` | ≤ 1s |
| Redis làm hàng đợi nghiệp vụ | `appendonly yes`, `appendfsync everysec` | ≤ 1s — **hoặc** dùng Kafka, đừng dùng Redis làm queue bền vững |
| Dữ liệu không được mất | `appendfsync always` + Sentinel/Cluster | Không mất (nhưng chậm, và vẫn mất nếu cả cluster chết) |

> 💡 **Bản chất sâu hơn:** `appendfsync always` **không** đảm bảo không mất dữ liệu nếu ổ đĩa hỏng hoặc cả cluster chết. Nó chỉ đảm bảo dữ liệu đã vào OS. Đảm bảo thật sự cần **replication + đủ số replica + quorum**.

---

### 1.6 Ba vấn đề cache kinh điển — phải phân biệt được CƠ CHẾ

> ⚠️ Đây là câu hỏi **phổ biến nhất** trong phỏng vấn backend VN. Nếu bạn trả lời cả 3 là "cache hết hạn → DB nhiều request" thì bạn **chưa hiểu**.

#### 1.6.1 Cache Penetration (缓存穿透) — truy cận key **không tồn tại**

```
Request "product:999999" (không có trong DB)
   → Redis: MISS (vì thật sự không có)
   → DB: query → không có
   → Cache: không cache gì (vì null)
   → Lặp lại mãi → mỗi request đều xuyên thẳng xuống DB
```

| Nguyên nhân | Cách chữa |
|---|---|
| ID không tồn tại, attacker quét tuần tự | **Cache giá trị null** với TTL ngắn (30–60s) → `GET` trả "không có" |
| Dữ liệu lớn, không cache hết được | **Bloom filter** (RedisBloom `BF.EXISTS`) → chặn trước khi gọi DB |
| | Kiểm tra input (id > 0, định dạng) |

#### 1.6.2 Cache Breakdown (缓存击穿) — **một** key **nóng** hết hạn

```
key "product:hot-1" ( bestseller, 100k req/s ) hết hạn đúng lúc này
   → 100.000 request cùng lúc → tất cả MISS → tất cả gọi DB
   → DB bị đánh sập bởi MỘT key
```

| Cách chữa | Cách làm | Đánh đổi |
|---|---|---|
| **Mutex / Single-flight** | 1 thread được phép load, others chờ | Phức tạp, cần timeout chống deadlock |
| **Logical expiry** | Giữ key cũ trong cache + đánh dấu "hết hạn logic"; request lấy giá trị cũ ngay, **1 background thread** refresh | Trả dữ liệu cũ 1 lần — chấp nhận được vì dữ liệu cache |
| **Không đặt TTL** + chủ động invalidate khi data đổi | Luôn có dữ liệu | Phải có cơ chế invalidate đúng (xem 1.9) |
| **Preload** | Job nền refresh trước khi hết hạn | Tốn tài nguyên, nhiều job |

#### 1.6.3 Cache Avalanche (缓存雪崩) — **nhiều** key hết hạn **cùng lúc**

```
100.000 key được set CÙNG LÚC với TTL = 3600s
   → đúng 1 giờ sau, tất cả hết hạn đồng loạt
   → 100% request xuyên DB → DB chết
```
(Hoặc biến thể tệ hơn: **Redis sập** → toàn bộ traffic dồn vào DB.)

| Cách chữa | Chi tiết |
|---|---|
| **TTL jitter** | `TTL = base + random(0, 300s)` → phân tán mốc hết hạn |
| **Staggered TTL theo tầng** | key nóng TTL 5 phút, key lạnh TTL 1 giờ |
| **Multi-level cache** | L1 (Caffeine, trong JVM) đệm cho L2 (Redis) → Redis chết vẫn còn L1 |
| **Circuit breaker + rate limit** | Khi Redis lỗi → chặn traffic vào DB, trả fallback |
| **Redis HA** | Sentinel/Cluster + replicas → failover nhanh |

> 💡 **Phân biệt bằng 1 câu:**
> - **Penetration**: key **không tồn tại** → fix bằng null-cache / bloom filter.
> - **Breakdown**: **một** key **tồn tại** nhưng hết hạn → fix bằng mutex / logical expiry.
> - **Avalanche**: **nhiều** key cùng hết hạn (hoặc Redis chết) → fix bằng **jitter** / multi-level / breaker.

---

### 1.7 Distributed Lock — và **giới hạn thật** của nó

#### 1.7.1 Cách làm đúng: `SET key token NX PX ttl` + release bằng Lua

```bash
# acquire
SET lock:order:123 "token-uuid-abc" NX PX 30000
# → OK nếu thành công, nil nếu đã bị giữ

# release (PHẢI so sánh token, và PHẢI atomic)
EVAL "if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) else return 0 end" 1 lock:order:123 token-uuid-abc
```

**Vì sao phải so sánh token?**
- Nếu A giữ lock hết TTL → B lấy được lock → A xoá nhầm lock của B → **2 holder cùng lúc**. So sánh token chặn đúng việc này.

**Vì sao release phải bằng Lua?**
- `GET` rồi `DEL` là 2 lệnh → có thể bị lệch vào giữa (context switch). Lua chạy **atomic** trong Redis.

#### 1.7.2 Gia hạn (watchdog)

Lock có TTL để tránh deadlock, nhưng nếu task chạy lâu hơn TTL → lock hết hạn → người khác vào → 2 người cùng xử lý.
→ **Watchdog**: thread định kỳ (mỗi TTL/3) `SET lock token XX PX ttl` nếu token vẫn là của mình.
→ **Redisson** (`org.redisson:redisson`) implement sẵn: `RLock lock = redisson.getLock("x"); lock.lock(); try {...} finally { lock.unlock(); }`.

#### 1.7.3 Redlock — thuật toán và **vì sao nó còn tranh luận**

```
  acquire trên N=5 master độc lập (không replica của nhau):
    t0 = now
    SET key token NX PX 30000   (mỗi node, có timeout 50ms)
    đếm số node thành công
    acquired = (số thành công >= 3) && (elapsed < 30000 - drift)
  unlock: DEL ở tất cả node (chỉ xoá nếu token khớp)
```

**Phản biện của Martin Kleppmann** — hiểu để trả lời phỏng vấn:
1. **Không có fencing token** → nếu process của bạn bị **GC pause 30 giây**, lock hết hạn, người khác vào, nhưng process cũ tỉnh dậy và **vẫn ghi dữ liệu** → hỏng dữ liệu.
2. **Phụ thuộc đồng hồ** → cần đồng hồ đồng bộ và giới hạn drift.
3. **Không an toàn khi dùng cho mutual exclusion với tài nguyên bên ngoài** (file, DB).

**Cách đúng để giải quyết (và đây là đáp án "Senior"):**

> **Dùng fencing token.** Mỗi lần lấy lock, tăng một số thứ tự (monotonic). Tài nguyên bên ngoài (DB) **kiểm tra token** khi ghi và từ chối nếu token cũ hơn token đã thấy.
> - Với **etcd/consul/Zookeeper**: dùng `CreateRevision` / `ModifyIndex` làm fencing token.
> - Với **MySQL/Postgres**: thêm cột `lock_version`, `UPDATE ... WHERE lock_version < ?`.
> - Với **Redis**: `INCR lock:fence` trong cùng transaction với `SET NX` → token tăng đơn điệu.

#### 1.7.4 Bảng chọn

| Nhu cầu | Dùng gì |
|---|---|
| Lock 1 instance, task ngắn (< 30s) | `SET NX PX` + Lua release — **đủ dùng** |
| Lock 1 instance, task dài / không kiểm soát thời gian | Redisson `RLock` (watchdog) |
| Lock nhiều instance, cần **đúng tuyệt đối** | etcd/consul lease + **fencing token** (không dùng Redlock) |
| Mutex trong 1 JVM | `ReentrantLock` — đừng dùng Redis (xem `03-multithreading.md`) |

> ⚠️ **Câu hỏi hay:** *"Tại sao không dùng `SELECT ... FOR UPDATE` / `LockManager` của DB?"*
> Trả lời: DB lock chặn transaction, giữ connection, gây chờ và deadlock, và phạm vi chỉ trong 1 DB. Redis lock nhẹ hơn nhưng **không atomic với DB** → phải có outbox/CDC nếu cần atomicity xuyên suốt.

---

### 1.8 Cluster, Sentinel, Replication — bản chất & khi nào dùng gì

#### 1.8.1 Replication (master–replica)

```
  Client
    │
    ▼
 ┌────────┐  replication stream  ┌────────┐
 │ master │ ────────────────────▶ │ replica│
 └────────┘                       └────────┘
   đọc/ghi                          chỉ đọc
```

- **Full sync**: replica hỏi `PSYNC` → master `BGSAVE` + stream RDB qua socket → replica nạp → rồi nhận stream lệnh.
- **Partial resync**: nếu replica có đúng `replicationid` + offset nằm trong `repl-backlog` của master → master chỉ gửi **phần delta**. → `repl-backlog-size` (mặc định 1MB) + `repl-backlog-ttl` (3600s).
- `repl-diskless-sync yes` (mặc định từ 6.0) → không ghi RDB ra đĩa, stream thẳng qua socket → **nhanh hơn nhiều** cho dataset lớn.
- **Chained replication**: replica cũng là master của replica khác → giảm tải cho master.
- `WAIT numreplicas timeout` → client chờ tới khi N replica đã nhận → **"durable enough"** mà không cần fsync.

> 💡 **Bản chất:** Replica là **bản sao bất đồng bộ**. `acks=1` + replica chưa kịp nhận → mất data khi master chết. Muốn chắc: `WAIT 1 1000` sau mỗi lệnh ghi quan trọng, hoặc `min-replicas-to-write 1` + `min-replicas-max-lag 10` (master từ chối ghi nếu replica quá trễ).

#### 1.8.2 Sentinel — HA cho 1 master

```
  ┌──────────┐  ┌──────────┐  ┌──────────┐
  │ sentinel │  │ sentinel │  │ sentinel │   quorum = 2
  └────┬─────┘  └────┬─────┘  └────┬─────┘
       │ monitor     │             │
       ▼             ▼             ▼
   ┌─────────┐                    (tự động failover:
   │ master  │                     promote replica
   └─────────┘                     đổi config client)
```
- Sentinel **không** phân tán dữ liệu — vẫn 1 master chịu toàn bộ ghi.
- Quorum = số sentinel tối thiểu phải đồng ý failover.
- Tự động chuyển master + cập nhật cấu hình client (qua Sentinel client).

#### 1.8.3 Cluster — sharding 16384 slot

```
  key "user:1001"  ──CRC16(key) % 16384──▶ slot 5781  ──▶ node B
  key "{user:1001}:profile" ──CRC16("user:1001")──▶ slot 5781 ──▶ node B
                    ▲
                    └── HASH TAG: chỉ phần trong {} được hash
                        → mọi key cùng {} nằm cùng slot (multi-key ops được)
```

- **16384 slot** cố định, mỗi node giữ một dải slot.
- `MOVED` = slot **đã** chuyển hẳn sang node khác → client phải hỏi node đó.
- `ASK` = slot **đang** migrate → hỏi node khác tạm thời rồi redirect.
- **Cluster bus**: node giao tiếp với nhau qua **cổng riêng** (mặc định `port + 10000`), dùng **gossip** để lan toả trạng thái → không cần ZooKeeper (từ 3.0).
- **Failover tự động** qua gossip: node nhận biết master chết → bầu replica → promote.
- **MOVED/ASK** chỉ là *redirect*, client phải **tự** theo (driver như Lettuce/Jedis làm giúp).

| | Standalone | Sentinel | Cluster |
|---|---|---|---|
| Tự failover | ❌ | ✅ | ✅ |
| Sharding | ❌ | ❌ | ✅ 16384 slot |
| Multi-key cùng lệnh | ✅ (cùng db) | ✅ | ⚠️ phải cùng slot (dùng hash tag) |
| Độ phức tạp vận hành | Thấp | TB | Cao |
| Khi nào | Dev, cache 1 instance | Production 1 master | Khi dữ liệu **không vừa 1 node** |

> 💡 **Bản chất của hash slot:** cluster dùng **hash tag** `{...}` để gom nhiều key vào 1 slot → cho phép `MGET k1 k2` hay transaction multi-key. Nhưng đây là **đánh đổi**: gom key vào 1 slot → **hot slot** nếu quá nhiều key cùng tag. Đây chính là nguồn gốc của "hot key" trong cluster.

---

### 1.9 Cache và DB — giữ dữ liệu nhất quán thế nào?

#### 1.9.1 Cache-Aside (pattern phổ biến nhất)

```
  READ:
    → cache HIT? → trả cache
    → cache MISS → đọc DB → set cache (TTL) → trả

  WRITE:
    → ghi DB → XOÁ cache (invalidate)
```
> **Vì sao invalidate (xoá) chứ không update (ghi)?** Vì **concurrent write có thể ghi đè nhau**: A ghi cache=1, B ghi cache=2, A ghi cache=1 sau → cache sai. Xoá thì lần đọc sau luôn lấy từ DB → **đúng**. Đây là lý do cache-aside dùng delete, không dùng write-through.

#### 1.9.2 Race condition của Cache-Aside (câu hỏi hay!)

```
T1 (read):  cache MISS → đọc DB → thấy giá 100
T2 (write): ghi DB → giá 200 → XOÁ cache
T1:                                      → set cache = 100  ❌ CACHE SAI
```
→ Cache giữ giá cũ tới hết TTL.

**Cách chữa:**

| Cách | Cơ chế | Đánh đổi |
|---|---|---|
| **Delayed double delete** | Xoá cache → cập nhật DB → ngủ 500ms–2s → xoá cache lần 2 | Có cửa sổ race; phụ thuộc "ngủ" → không đẹp nhưng rất phổ biến ở VN |
| **Binlog CDC** (Canal / Debezium) | Đọc binlog/WAL → phát event → xoá cache tương ứng | **Chính xác nhất**; thêm hạ tầng (Debezium + Kafka) |
| **Version / timestamp trong cache** | Cache lưu version; đọc cache so với version DB → lệch thì bỏ qua | Query DB mỗi lần → mất ý nghĩa của cache |
| **TTL ngắn** | Chấp nhận sai sống thời gian ngắn | Đơn giản nhất, thực tế dùng nhiều |
| **Write-through + lock** | Khoá ghi → không cho read cache → update cache | Giảm throughput |

> 💡 **Đáp án "Senior" khi hỏi "làm sao cache luôn nhất quán với DB?":**
> *"Về mặt kỹ thuật, cache-aside **luôn** có một cửa sổ sai sống (stale read). Không có cách nào đảm bảo tuyệt đối mà không phải ghi vào DB và cache trong cùng transaction — điều mà Redis không làm được. Vì vậy, ngành chọn: (1) đặt TTL phù hợp để sai sống có giới hạn, (2) dùng CDC từ binlog để invalidate gần như tức thời, hoặc (3) nếu thực sự cần tuyệt đối nhất quán thì **không dùng cache**, hãy dùng view/materialized view trong DB."*

---

### 1.10 Redis dùng làm gì ngoài cache (và bẫn của từng cái)

| Use case | Cấu trúc | Cơ chế | Bẫn |
|---|---|---|---|
| **Counter** | String `INCR` | Atomic tăng | Không có TTL cố định → phải tự set expire, và **INCR + EXPIRE không atomic** → dùng Lua |
| **Distributed lock** | String + `SET NX PX` | 1.7 | Redlock caveats |
| **Rate limit** | String (fixed window) / ZSet (sliding) / Lua (token bucket) | Atomic bằng Lua | Fixed window cho phép burst 2x ở ranh giới |
| **Leaderboard** | ZSet (score = điểm) | `ZREVRANK`, `ZREVRANGE` | Top-K lớn → dùng `ZPOPMIN` hoặc giới hạn range |
| **Delayed queue** | ZSet, score = timestamp | poll `ZRANGEBYSCORE` | Poll liên tục → tốn CPU; cần script + `ZREM` atomic |
| **Idempotency** | String `SETNX token EX ttl` | set-if-not-exists | Phải xoá sau khi xử lý xong, nếu không → request lại bị chặn oan |
| **Session store** | Hash / String + TTL | | |
| **Pub/Sub** | Pub/Sub channel | **Fire-and-forget, không lưu, không ACK** | Consumer offline → **mất message**. Dùng **Streams** nếu cần bền vững |
| **Streams** | Stream + Consumer Group | `XADD/XREADGROUP/XACK` | Cần xử lý `XPENDING` (message bị bỏ sót) → `XAUTOCLAIM` |
| **Distributed semaphore** | ZSet / Lua | | |
| **Bloom filter** | RedisBloom `BF.*` | | False positive → có thể "sai" rằng key tồn tại |
| **Statistics** | HyperLogLog (`PFADD`) | ~12KB, sai số 0.81% | Dùng để **ước lượng** số unique, không dùng để đếm chính xác |
| **Bitmap** | String (bit) | 1 bit/user | Key phải có offset rõ; `SETBIT` mở rộng → mất memory nếu id lớn rải rác |

#### 1.10.1 Pub/Sub vs Streams — bảng so sánh

| | Pub/Sub | Streams |
|---|---|---|
| Lưu lại message? | ❌ | ✅ (tới khi trim/XDEL) |
| Consumer offset? | ❌ | ✅ (consumer group, XPENDING) |
| ACK? | ❌ | ✅ (`XACK`) |
| Replay? | ❌ | ✅ (`XRANGE` từ offset) |
| Đọc nhiều consumer | Mỗi consumer **nhận bản sao** | **Phân chia** message giữa các consumer trong group |
| Ứng dụng | Thông báo realtime, fanout, **không quan tâm mất** | Job queue bền vững, audit, event sourcing nhẹ |

> ⚠️ **Bẫy phỏng vấn kinh điển:** *"Dùng Redis Pub/Sub làm message queue, hệ thống crash thì sao?"* → **Mất message**, vì Pub/Sub không lưu, consumer chết là mất. Đáp án: dùng **Streams** (consumer group) hoặc **Kafka**.

---

### 1.11 Hiệu năng: đọc nhanh nhưng vẫn có thể chết

| Vấn đề | Nguyên nhân | Cách xử lý |
|---|---|---|
| `KEYS *` chặn server | O(N) toàn bộ keyspace | `SCAN cursor COUNT 100` — incremental, không block |
| **Big key** (1 key chứa 100k phần tử) | 1 lệnh = 1 response cực lớn, `DEL` chặn, replicate chậm, `HGETALL` OOM client | Tách thành nhiều key nhỏ; dùng `HSCAN`/`SSCAN`; `UNLINK` thay `DEL`; `redis-cli --bigkeys` |
| **Hot key** (1 key được gọi 100k/s) | 1 shard nóng, 1 core nóng | Key + random suffix → nhiều shard; **local cache L1** (Caffeine); đọc từ replica; thêm replica |
| **Cache stampede** | Nhiều thread cùng miss 1 key | Mutex/singleflight, logical expiry, `sync=true` |
| Round-trip nhiều | 1 lệnh = 1 RTT | **Pipeline** (gửi nhiều lệnh 1 lần), `MGET`/`MSET` |
| Connection chết hàng loạt | Timeout/keepalive sai | `timeout`, `tcp-keepalive`, Lettuce connection pool |
| **Lua script chặn** | Script chạy đồng bộ | Script ngắn; `SCRIPT LOAD` + `EVALSHA` (cache script, tránh gửi lại code) |
| Fork fail | `overcommit_memory=0` | `sysctl vm.overcommit_memory=1`; `THP` disable (`transparent_hugepage off`) |
| Latency đột biến | AOF rewrite / RDB fork | `LATENCY MONITOR`, `LATENCY DOCTOR`; chạy rewrite giờ thấp điểm |

**Pipeline vs Transaction vs Lua — 3 cách giảm round-trip:**

| | Pipeline | Transaction (MULTI/EXEC) | Lua script |
|---|---|---|---|
| Giảm RTT | ✅ | ✅ | ✅ |
| Atomic? | ❌ | ✅ (chỉ atomic, **không rollback**) | ✅ |
| Trả về kết quả từng lệnh | ✅ | ✅ | ✅ (RETURN) |
| Blocking lệnh chậm | Không chặn server (chờ ở client) | ⚠️ lệnh chậm trong MULTI chặn cả server | ⚠️ chặn toàn bộ server |
| Dùng khi | Nhiều lệnh độc lập | Cần atomicity nhưng logic đơn giản | Cần **atomic + logic phức tạp** (rate limit, lock) |

---

### 1.12 Spring Boot + Redis — cấu hình đúng, bẫy thường gặp

#### 1.12.1 Lettuce vs Jedis

| | **Lettuce** (mặc định Spring Boot 3) | **Jedis** |
|---|---|---|
| Thread-safety | ✅ connection thread-safe, share được | ❌ connection KHÔNG thread-safe → phải pool |
| Mô hình | Reactive + sync trên cùng connection | Blocking, cần pool |
| Blocking command (BLPOP) | ❌ không dùng được trên connection shared | ✅ |
| Khi nào | 99% trường hợp | Cần blocking command hoặc app cũ |

#### 1.12.2 Serializer — chọn sai là mất cả cache + mất security

| Serializer | Đặc điểm | Khi nào |
|---|---|---|
| `JdkSerializationRedisSerializer` (**mặc định**) | Nhị phân, chậm, **dễ dính gadget deserialization RCE** | Không dùng |
| `StringRedisSerializer` | Text thuần | Key, giá trị đơn giản |
| `GenericJackson2JsonRedisSerializer` | JSON + polymorphic type info | Dễ đọc, **nhưng cần bật `activateDefaultTyping` → cẩn thận** |
| `Jackson2JsonRedisSerializer<T>` | JSON theo class cụ thể | An toàn hơn, deserialize cần đúng kiểu |

> ⚠️ **Bẫy bảo mật thật sự:** Redis **không mã hoá**. Ai cũng đọc được key của bạn. Không bao giờ bật `activateDefaultTyping` với `enableDefaultTyping` mặc định → deserialization gadget. Và **không bao giờ** để Redis không có auth + bind `0.0.0.0` + firewall.

#### 1.12.3 `@Cacheable` — cạm bẫy

```java
@Cacheable(cacheNames = "product", key = "#id")
public Product getProduct(Long id) { ... }
```

| Vấn đề | Giải thích | Cách xử lý |
|---|---|---|
| **Cache `null` mặc định** | Spring cache **có** cache null → key không tồn tại bị cache → penetration | `unless = "#result == null"` |
| **Không phân biệt key `null`** | `key = "#id"` với id null → NPE hoặc key rác | `key = "#id ?: 'unknown'"` |
| **`sync=true` KHÔNG hoạt động với Redis** | `Cache.get(key, Callable)` của `RedisCache` **không atomic** → vẫn stampede | Dùng **Redisson RLock** hoặc Caffeine (`sync=true` hoạt động với Caffeine vì dùng `ConcurrentHashMap.computeIfAbsent`) |
| Self-invocation | `@Cacheable` trên method mà class tự gọi → proxy không kích hoạt | Tách service, hoặc `AopContext.currentProxy()` |
| Key explosion | `key` chứa biến động (timestamp) → cache vô hạn | Chuẩn hoá key |
| Không có TTL | Mặc định **vô hạn** → cache phình | `RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(10))` |

#### 1.12.4 Key design

```
VỀ ĐẶT TÊN:     {business}:{entity}:{id}:{sub}      vd  product:detail:1001
                ví dụ: shop:123:cart:user:456
DÙNG HASH TAG:  {shop:123}:product:1001   → cùng shop nằm cùng slot (cluster)
TTL:            luôn có, trừ dữ liệu bất biến
KÍCH THƯỚC:     không để value > 10KB; tách field ra Hash
```

> ⚠️ **Hash tag dùng sai rất phổ biến:** dùng `{shop:123}` cho *mọi* key của shop → **toàn bộ shop dồn 1 slot** → hot slot. Chỉ dùng hash tag khi bạn *cần* multi-key operation cùng slot.

### 1.13 Điểm mốc phiên bản — cái gì đáng biết để phỏng vấn

| Phiên bản | Điểm đáng nhớ | Vì sao quan trọng |
|---|---|---|
| **6.0** | `io-threads`; `repl-diskless-sync=yes` mặc định | Nền tảng cho "Redis có đa luồng" (chỉ I/O) |
| **6.2** | Client-side caching (tracking) | App tự cache → giảm round-trip; phải xử lý invalidation |
| **7.0** | `FUNCTION` (thay `EVAL` đơn lẻ), `ziplist` → **`listpack`**; **`HEXPIRE`** chưa có (đến 7.4) | Nền tảng memory compact |
| **7.2** | `CLIENT NO-TOUCH` (không update LRU khi đọc) | Đọc "xem" không làm nhiễu chính sách eviction |
| **7.4** | **Hash field expiration** (`HEXPIRE`): TTL cho từng field trong hash | Rất tiện cho session/cache với TTL khác nhau trong 1 hash |
| **8.0** (05/2025) | **Vector Set** (beta) · gộp Redis Stack vào bản OSS → "Redis Open Source" · **AGPLv3** (song song RSALv2/SSPLv1) · >30 cải tiến hiệu năng (tới 87% giảm latency) | Vector search cho AI/RAG; **thay đổi license** → cần biết khi đánh giá rủi ro pháp lý |
| **8.2 / 8.4 / 8.6 / 8.8** (2025–2026) | Bảo trì, tối ưu, vá lỗi bảo mật | |
| **8.10** (07/2026) | **Compact hash** (tên field lưu 1 lần cho nhiều key cùng schema) + `HIMPORT` · `LMOVEM`/`BLMOVEM` · `SUNIONCARD`/`SDIFFCARD` · lệnh `BACKUP` (backup node-side qua multi-part AOF) | Compact hash = giảm mạnh memory cho workload hash đồng dạng |

> 💡 **Bài học bản chất:** Redis 8.10 **compact hash** cho thấy hướng phát triển của Redis **không phải** thêm cấu trúc dữ liệu mới (đã có đủ), mà là **giảm memory footprint** — vì memory là tài nguyên khan hiếm nhất của Redis. Cùng hướng với `listpack` (7.0) và `embstr`.
>
> ⚠️ **Lưu ý pháp lý khi đi làm:** từ 8.0 Redis dùng **AGPLv3** (kèm RSALv2/SSPLv1). AGPL có nghĩa vụ **nguồn mở** khi sửa đổi và cung cấp dịch vụ qua mạng. Nếu sản phẩm của bạn là **SaaS đóng** và sửa Redis → cần rà soát pháp lý hoặc dùng **Valkey** (fork của Redis do Linux Foundation quản lý, Apache 2.0) / **ElastiCache**.

---

## PHẦN 2: BÀI TẬP TÌNH HUỐNG (RED1–RED8)

> **Mỗi bài 60–120 phút.** Lưu vào `answers/REDx.java` (hoặc `.sql`).
> **Rubric (10 điểm):** logic đúng 4 · thiết kế 3 · clean code 2 · giải thích 1.
> **Bắt buộc:** test thật bằng Docker (`docker run -p 6379:6379 redis:8.10`) — dùng `redis-cli` và `docker exec`.

---

### RED1 — Giỏ hàng & tồn kho chống oversell ★★☆

`Kỹ thuật: Lua script atomic · Idempotency · Không dùng lock để chống oversell`

**Bối cảnh**
Sàn TMĐT bán 1.000 chiếc iPhone 15, mở bán 12:00. Đồng thời 50.000 người bấm "Mua". Kho chỉ có 1 instance Redis.

**Yêu cầu**
1. `addToCart(userId, sku, qty)` — cộng dồn số lượng trong giỏ (giỏ = Hash `cart:{userId}`, field = sku). Giỏ hết hạn sau 7 ngày (TTL refresh mỗi lần thêm).
2. `reserveStock(sku, qty)` — trừ tồn kho **không được âm**, **không được oversell**, dùng **1 script Lua atomic** (không dùng `GET` rồi `DECR` ở Java — giải thích vì sao sai).
3. `checkout(orderId, userId, items)` — **idempotent**: gọi 2 lần cùng `orderId` chỉ tạo 1 đơn, lần 2 trả kết quả cũ.
4. Mỗi hàm phải **trả về mã lỗi rõ ràng** (không đủ tồn tại / hết hàng / trùng đơn), **không** dùng exception cho case nghiệp vụ thường gặp.
5. Script Lua phải trả về **cấu trúc** (`{code, message, value}`) — giải thích vì sao Lua trả `nil` trong mảng là lỗi (`nil` cắt mảng trong Lua!).

**Code mẫu / khung khởi tạo**
```java
import io.lettuce.core.api.StatefulRedisConnection;
import io.lettuce.core.api.sync.RedisCommands;
import io.lettuce.core.ScriptOutputType;

import java.math.BigDecimal;
import java.util.List;
import java.util.Map;

/**
 * Bổ sung: docker run -p 6379:6379 redis:8.10
 * Yêu cầu: lettuce-core, slf4j-simple
 */
public class RED1CartStock {

    /** Mã lỗi nghiệp vụ */
    public enum Code { OK, OUT_OF_STOCK, NOT_FOUND, DUPLICATE_ORDER, INVALID_QTY }

    public record Result(Code code, String message, Object value) {
        public boolean ok() { return code == Code.OK; }
    }

    public record CartItem(String sku, int qty, BigDecimal unitPrice) {}

    // ---- TODO: khai báo script Lua cho từng nghiệp vụ ----
    private static final String RESERVE_STOCK_LUA = """
            -- TODO: viết script atomic:
            -- 1. KEYS[1] = key tồn kho (String số nguyên)
            -- 2. ARGV[1] = số lượng muốn trừ
            -- 3. Nếu key không tồn tại -> trả {0, 'NOT_FOUND', 0}
            -- 4. Nếu tồn kho < số lượng -> trả {1, 'OUT_OF_STOCK', tồn kho hiện tại}
            -- 5. Ngược lại DECRBY rồi trả {2, 'OK', tồn kho còn lại}
            -- LƯU Ý: KHÔNG được trả nil trong bảng Lua (nil sẽ cắt mảng) -> dùng 0 hoặc chuỗi rỗng
            """;

    private static final String RESERVE_STOCK_SHA = ""; // TODO: ScriptLoad -> sha, cache lại

    private final StatefulRedisConnection<String, String> conn;
    private final RedisCommands<String, String> cmd;

    public RED1CartStock(StatefulRedisConnection<String, String> conn) {
        this.conn = conn;
        this.cmd = conn.sync();
        // TODO: load script 1 lần rồi lưu sha để dùng EVALSHA (nhanh hơn EVAL)
    }

    // TODO: cấu hình stock key, cart key, order key theo quy ước đã đề (vd "stock:IP15", "cart:{userId}")
    private static String stockKey(String sku) { return "stock:" + sku; }
    private static String cartKey(String userId) { return "cart:" + userId; }

    /** Thêm vào giỏ. TTL 7 ngày, mỗi lần thêm lại refresh TTL. */
    public Result addToCart(String userId, CartItem item) {
        // TODO: dùng HINCRBY + EXPIRE
        // Lưu ý: HINCRBY rồi EXPIRE là 2 lệnh riêng -> không atomic.
        //        Cân nhắc viết script Lua, hoặc chấp nhận cửa sổ mất TTL rất nhỏ.
        return null;
    }

    /** Trừ tồn kho, atomic bằng Lua. */
    public Result reserveStock(String sku, int qty) {
        // TODO: EVALSHA RESERVE_STOCK_SHA, 1, stockKey(sku), qty
        // Nhớ kiểm tra lỗi NOSCRIPT -> fallback sang EVAL (script vừa bị flush)
        return null;
    }

    /** Checkout idempotent theo orderId. */
    public Result checkout(String orderId, String userId, List<CartItem> items) {
        // TODO: dùng SET order:{orderId} <payload> NX EX 86400
        // Nếu SET trả null -> đơn đã tồn tại -> trả DUPLICATE_ORDER kèm payload cũ (GET)
        // Nếu thành công -> trừ tồn kho cho từng item, xoá giỏ
        // CÂU HỎI: nếu bước trừ tồn kho fail giữa chừng thì xử lý thế nào? (gợi ý: compensation / rollback)
        return null;
    }

    public Map<String, String> getCart(String userId) {
        return cmd.hgetall(cartKey(userId));
    }

    public static void main(String[] args) {
        // TODO: kết nối, seed dữ liệu, chạy thử:
        //  - thêm 2 món vào giỏ, kiểm tra giỏ
        //  - reserve 3 cái khi chỉ còn 2 -> phải OUT_OF_STOCK
        //  - checkout 2 lần cùng orderId -> lần 2 DUPLICATE_ORDER
    }
}
```

**Gợi ý tiếp cận**
- Tìm hiểu `EVALSHA` vs `EVAL`: tại sao `SCRIPT LOAD` 1 lần rồi `EVALSHA` lại nhanh hơn?
- Script Lua có atomic với Redis command khác không? Trả lời: Redis chạy script **trên main thread, không xen command khác vào giữa** → atomic.
- Nhớ: Lua **không** được gọi `redis.call` tới những lệnh không deterministic (vd `RANDOMKEY`) trong script có write — sẽ bị lỗi.

**Câu hỏi phỏng vấn kèm theo**
1. *"Vì sao không dùng `GET` rồi `DECR` trong Java?"* → **Đúng là thiếu atomic**: giữa `GET` và `DECR` có thể có request khác xen vào → oversell. → Trả lời tốt: **check-then-act không atomic**; cần Lua/`WATCH`/transaction.
2. *"Tại sao không dùng `WATCH` + `MULTI/EXEC`?"* → Optimistic locking, retry phải do client lo → phức tạp, round-trip nhiều. Lua **tốt hơn cho logic 1 bước**.
3. *"Lua trả về mảng mà có `nil` thì sao?"* → `nil` trong bảng Lua **cắt mảng** (`{1, nil, 3}` → độ dài 1) → phải dùng `false` hoặc `0`/chuỗi rỗng.
4. *"Checkout fail giữa chừng thì làm sao?"* → **Compensation** (hoàn lại tồn kho đã trừ) hoặc **dùng transaction DB làm nguồn sự thật**; không nên rollback phức tạp trong Lua.
5. *"Idempotency key nên sống bao lâu?"* → **≥ TTL của đơn hàng + thời gian retry tối đa của client**. Nếu client retry sau khi key hết hạn → tạo đơn trùng.

**Tiêu chí chấm**
- Reserve stock **không bao giờ** âm, **không bao giờ** oversell, kể cả khi chạy song song 50 thread (tự test).
- Script Lua atomic, trả mã lỗi có cấu trúc, **không** trả `nil` trong bảng.
- Checkout **idempotent** — gọi lại 5 lần vẫn 1 đơn.
- Có xử lý lỗi `NOSCRIPT` (script bị `SCRIPT FLUSH`) → fallback `EVAL`.
- Giải thích được vì sao không dùng `GET`+`DECR`.
- Không dùng `synchronized` trong Java (đó là lỗi hiểu bản chất — phải là atomic ở tầng Redis).

---

### RED2 — Rate limiter & chống abuse ★★☆

`Kỹ thuật: Lua + Token bucket · Fixed window vs Sliding window · Atomicity`

**Bối cảnh**
API đặt vé của bạn bị scraper gọi 10.000 lần/phút từ 1 IP. Chỉ được phép **60 request/phút/IP**. Nhiều instance backend (4 pod Kubernetes) — phải tính chung.

**Yêu cầu**
1. Implement **3** thuật toán, cùng 1 interface: (a) **fixed window** (`INCR` + `EXPIRE`), (b) **sliding window** (ZSet), (c) **token bucket** (Lua).
2. Tất cả phải **atomic** khi có nhiều instance gọi đồng thời (dùng Lua cho cả 3).
3. `allow(userId)` trả về: cho phép / từ chối + **số request còn lại** + **thời điểm reset** (để client set `Retry-After`).
4. **Vẽ ASCII** đồ thị throughput của cả 3 thuật toán khi có burst, và giải thích bằng lời: thuật toán nào cho phép burst vượt giới hạn, và vì sao.
5. So sánh với cách làm của Nginx (`limit_req`) và API Gateway (AWS/WAF) — khi nào dùng cái nào (nhớ: **fail-open vs fail-closed** khi Redis chết).

**Code mẫu / khung khởi tạo**
```java
import io.lettuce.core.api.StatefulRedisConnection;
import io.lettuce.core.api.sync.RedisCommands;

public class RED2RateLimiter {

    public interface Limiter {
        /** @param key  ví dụ "ratelimit:ip:1.2.3.4"
         *  @param nowMillis thời điểm hiện tại (inject để test deterministic) */
        Decision allow(String key, long nowMillis);
    }

    public record Decision(boolean allowed, long remaining, long resetAtMillis, String algorithm) {}

    public RED2RateLimiter(StatefulRedisConnection<String, String> conn) {
        // TODO: chuẩn bị script
    }

    /** (a) Fixed window: 60 request / 60s / key. */
    public static class FixedWindow implements Limiter {
        // TODO: script Lua:
        //  local current = redis.call('INCR', KEYS[1])
        //  if current == 1 then redis.call('PEXPIRE', KEYS[1], ARGV[1]) end
        //  ttl = redis.call('PTTL', KEYS[1])
        //  return {current <= limit and 1 or 0, limit - current, now + ttl}
        public FixedWindow(RedisCommands<String, String> cmd, long limit, long windowMillis) { }
        @Override public Decision allow(String key, long nowMillis) { return null; }
    }

    /** (b) Sliding window: giữ timestamp của từng request trong ZSet, xoá cái cũ. */
    public static class SlidingWindow implements Limiter {
        // TODO: script Lua:
        //  1. ZREMRANGEBYSCORE key 0 (now - window)
        //  2. count = ZCARD key
        //  3. nếu count < limit -> ZADD key now member(uniquify!) ; return allowed
        //  4. nếu count >= limit -> lấy ZRANGE 0 0 WITHSCORES -> resetAt = score + window
        // LƯU Ý: member phải unique (vd now + random) nếu không ZADD sẽ ghi đè → đếm sai
        public SlidingWindow(RedisCommands<String, String> cmd, long limit, long windowMillis) { }
        @Override public Decision allow(String key, long nowMillis) { return null; }
    }

    /** (c) Token bucket: refill theo tốc độ, giới hạn burst bằng số token tối đa. */
    public static class TokenBucket implements Limiter {
        // TODO: script Lua:
        //  Hash key chứa {tokens, lastRefillMillis}
        //  1. tokens = HGET key 'tokens'  (mặc định = capacity nếu chưa có)
        //  2. last = HGET key 'ts'
        //  3. elapsed = now - last; tokens = min(capacity, tokens + elapsed * refillPerMs)
        //  4. nếu tokens >= 1 -> tokens = tokens - 1 -> HSET -> allowed
        //  5. ngược lại -> retryAfterMs = ceil((1 - tokens) / refillPerMs)
        public TokenBucket(RedisCommands<String, String> cmd, double capacity, double refillPerMs) { }
        @Override public Decision allow(String key, long nowMillis) { return null; }
    }

    public static void main(String[] args) {
        // TODO: chạy 3 thuật toán với 100 request trong 1 giây -> so sánh allowed count
        // TODO: chạy 2 thread gọi đồng thời -> chứng minh không vượt limit
    }
}
```

**Gợi ý tiếp cận**
- Bắt đầu từ **bằng chứng**: vẽ đồ thị "số request được phép theo thời gian" cho burst 100 req ở giây 59 và giây 61.
- Fixed window: cho phép **2× limit** trong 1 giây ở ranh giới 2 cửa sổ.
- Sliding window: chính xác nhưng tốn memory (1 ZSet entry/request).
- Token bucket: cho phép burst tới `capacity`, rồi điều tiết theo tốc độ.

**Câu hỏi phỏng vấn kèm theo**
1. *"Fixed window với sliding window khác nhau thế nào?"* → Fixed: 1 cửa sổ cố định, rẻ, **burst 2x ở ranh giới**. Sliding: cửa sổ trượt, chính xác, tốn memory.
2. *"Token bucket cho phép burst bao nhiêu?"* → Tối đa `capacity` token dồn lại được (nếu không dùng trong thời gian refill). Đây là **tính năng**, không phải bug.
3. *"Redis chết thì rate limit có hoạt động không?"* → Phải chọn **fail-open** (cho qua, ưu tiên availability) hay **fail-closed** (chặn, ưu tiên bảo vệ tài nguyên). Với API public → thường **fail-open + limit tại tầng Nginx/Gateway** (fail-closed ở tầng dưới).
4. *"Dùng Nginx `limit_req` thay Redis được không?"* → Được, và **nhanh hơn nhiều** (ở tầng proxy, không cần round-trip). Nhưng phân tán theo IP ở nhiều node → cần shared store hoặc consistent hashing. Chọn: Nginx cho rate limit gross, Redis/app cho rate limit theo **user/API key/business rule**.
5. *"Vì sao `INCR` rồi `EXPIRE` là 2 lệnh mà vẫn thấy nhiều người dùng?"* → Nếu process chết giữa chừng → key tồn tại vô hạn → IP bị block vĩnh viễn. → **Lua** hoặc `SET key 0 EX 60 NX` rồi `INCR`.

**Tiêu chí chấm**
- Cả 3 thuật toán **atomic** (Lua), chạy 100 thread song song **không vượt** limit.
- Fixed window **minh hoạ** được hiện tượng burst 2x ở ranh giới cửa sổ (bằng test hoặc đồ thị).
- Trả `remaining` và `resetAt` chính xác.
- Giải thích được fail-open vs fail-closed, và chọn 1 + nêu lý do.
- Biết khi nào dùng Nginx thay Redis.

---

### RED3 — Cache product & giải quyết 3 vấn đề cache ★★★

`Kỹ thuật: Cache-Aside · TTL jitter · Null cache · Bloom filter · Logical expiry`

**Bối cảnh**
Trang chi tiết sản phẩm có **3 triệu lượt view/ngày**, 80% vào 2 sản phẩm hot. Bạn đang trả `SELECT * FROM products WHERE id = ?` mỗi lần. DB đang chậm.

**Yêu cầu**
1. Implement `ProductCache` với **cache-aside**: đọc → cache miss → DB → set cache (TTL).
2. **TTL jitter**: TTL = 10 phút + random 0–120 giây. Giải thích vì sao điều này chống avalanche.
3. **Null cache**: khi sản phẩm không tồn tại → cache giá trị null với TTL **ngắn (60s)** → chống penetration.
4. **Big key** trong catalog: sản phẩm có 200 biến thể (màu/size) → **không** để 1 key chứa list 200 phần tử. Tách thành nhiều key và dùng **hash tag** để cùng slot.
5. **Hot key**: sản phẩm hot được đọc 100k lần/s → thiết kế **2 tầng cache**: L1 trong JVM (Caffeine, TTL 1s) + L2 Redis. Vẽ sơ đồ luồng đọc.
6. Viết `WarmupOnStartup` — job nạp sẵn N sản phẩm hot lúc startup.
7. Viết **bảng so sánh** bằng code: 3 phiên bản xử lý "hot key hết hạn" — (a) không làm gì, (b) mutex bằng `SET NX`, (c) logical expiry. Nêu ưu/nhược của từng cái.

**Code mẫu / khung khởi tạo**
```java
import io.lettuce.core.api.StatefulRedisConnection;
import io.lettuce.core.api.sync.RedisCommands;

import java.time.Duration;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.ThreadLocalRandom;

/** Giả lập DB — trong bài thật thay bằng repository thật. */
interface ProductRepository {
    Optional<Product> findById(String id);
    List<Product> findHotProducts(int limit);
}
record Product(String id, String name, String description, java.math.BigDecimal price, List<Variant> variants) {}
record Variant(String sku, String color, String size) {}

public class RED3ProductCache {

    static final Duration TTL_BASE = Duration.ofMinutes(10);
    static final Duration TTL_JITTER = Duration.ofSeconds(120);
    static final Duration TTL_NULL = Duration.ofSeconds(60);

    private final RedisCommands<String, String> cmd;
    private final ProductRepository repo;

    public RED3ProductCache(RedisCommands<String, String> cmd, ProductRepository repo) {
        this.cmd = cmd; this.repo = repo;
    }

    private static String productKey(String id) { return "product:detail:" + id; }
    private static String variantKey(String productId, String sku) { return "product:{detail:" + productId + "}:variant:" + sku; }

    /** TTL có jitter — chống cache avalanche. */
    private Duration ttlWithJitter() {
        return TTL_BASE.plusSeconds(ThreadLocalRandom.current().nextLong(TTL_JITTER.getSeconds() + 1));
    }

    public Optional<Product> getProduct(String id) {
        // TODO:
        // 1. GET productKey(id)
        // 2. Nếu có giá trị:
        //      - nếu giá trị là marker NULL_VALUE -> trả Optional.empty()
        //      - ngược lại deserialize -> trả
        // 3. Nếu không có -> đọc DB
        // 4. Nếu DB không có -> SET productKey = marker với TTL_NULL
        // 5. Nếu DB có -> serialize + SET với ttlWithJitter()
        return Optional.empty();
    }

    /** Tách biến thể ra key riêng, dùng hash tag để cùng slot. */
    public List<Variant> getVariants(String productId) {
        // TODO: MGET các key variant (dùng hash tag {detail:productId} -> cùng slot -> 1 round-trip)
        // Gợi ý: pipelining nếu số lượng lớn
        return List.of();
    }

    /** L1 cache trong JVM (Caffeine) - chống hot key. */
    public Optional<Product> getProductWithL1(com.github.benmanes.caffeine.cache.Cache<String, Product> l1, String id) {
        // TODO:
        // 1. l1.getIfPresent(id) -> trả luôn
        // 2. L2 (Redis) -> nếu hit -> đưa vào l1 với TTL ngắn (1s) -> trả
        // 3. L2 miss -> DB -> set L2 -> set L1 -> trả
        // CÂU HỎI: tại sao TTL của L1 phải RẤT ngắn? (vì L1 không bị invalidate được khi data đổi)
        return Optional.empty();
    }

    /** Nạp sẵn sản phẩm hot lúc startup. */
    public void warmup(int hotCount) {
        // TODO: repo.findHotProducts -> set cache với TTL dài hơn (vd 1h) -> đồng thời set TTL cho L1
    }

    /** Invalidate khi sản phẩm được sửa (gọi từ event CDC hoặc sau khi update DB). */
    public void invalidate(String productId) {
        // TODO: DEL productKey + DEL các variantKey (dùng SCAN theo pattern "product:{detail:id}:variant:*")
        // Gợi ý: dùng UNLINK thay DEL cho key lớn
    }

    public static void main(String[] args) {
        // TODO: test
        //  - getProduct lần 1 (miss) -> lần 2 (hit)
        //  - getProduct cho id không tồn tại -> lần 2 phải HIT cache null (không gọi DB)
        //  - in ra TTL thực tế bằng: cmd.ttl(key) -> chứng minh có jitter
    }
}
```

**Gợi ý tiếp cận**
- Vẽ **3 sơ đồ**: read path thường, read path khi miss, read path với L1.
- Marker cho null: dùng chuỗi riêng biệt `"__NULL__"` — giải thích vì sao **không** dùng chuỗi rỗng.
- Với invalidate theo pattern → dùng `SCAN` với `MATCH`, **không** `KEYS`.

**Câu hỏi phỏng vấn kèm theo**
1. *"TTL của L1 phải bao nhiêu?"* → **Rất ngắn (1–5s)**. Vì L1 nằm trong RAM mỗi pod, **không** nhận được thông báo invalidate từ Redis/DB → nếu TTL dài, dữ liệu stale lan rộng. Trade-off: TTL ngắn → hit rate L1 thấp hơn nhưng vẫn cắt được phần lớn traffic hot.
2. *"Cache null có nhược điểm gì?"* → Sản phẩm **tạo sau** sẽ bị "không tồn tại" trong tối đa TTL null (60s) → TTL càng ngắn càng ít ảnh hưởng.
3. *"Vì sao không dùng Bloom filter thay null cache?"* → Bloom filter **không** phân biệt "chắc chắn không có" và "có thể có" (false positive) → có thể chặn nhầm sản phẩm có thật. Null cache **chính xác** nhưng tốn 1 key cho mỗi id không tồn tại. → Thực tế: dùng **cả hai** (Bloom trước để chặn phần lớn, null cache để xử lý phần sót).
4. *"Đồng thời 100 thread đọc 1 key vừa hết hạn thì sao?"* → **Cache stampede**. → Mutex (`SET NX` + TTL + unlock Lua) hoặc **logical expiry** (giữ giá trị cũ, 1 thread refresh nền). Nêu đánh đổi: trả dữ liệu cũ 1 lần.
5. *"Làm sao biết Redis đang chậm?"* → `SLOWLOG GET`, `LATENCY MONITOR`, `LATENCY DOCTOR`, `INFO commandstats` (`usec_per_call`), `INFO latencystats`.

**Tiêu chí chấm**
- Cache-aside đúng, có null cache, có jitter (**chứng minh bằng `TTL` thực tế**).
- Biến thể tách key đúng, dùng hash tag, `MGET` 1 round-trip.
- Có 2 tầng L1/L2 và giải thích vì sao TTL L1 ngắn.
- Phân biệt đúng 3 loại vấn đề cache + biết cách chữa riêng từng loại.
- Giải thích được vì sao `KEYS` không được dùng để invalidate pattern.

---

### RED4 — Idempotency & chống duplicate order ★★☆

`Kỹ thuật: Idempotency key · Atomic Lua · Token-based · Race giữa 2 request`

**Bối cảnh**
Khách bấm nút "Đặt hàng" 3 lần do mạng chậm → 3 đơn hàng, 3 lần trừ tiền. Yêu cầu từ product: "1 click = 1 đơn".

**Yêu cầu**
1. `POST /orders` nhận `Idempotency-Key` header (UUID do client sinh).
2. Cùng key + cùng request body → trả **cùng response** (200, cùng orderId), **không** tạo đơn mới.
3. Cùng key + **khác** body → trả **409 Conflict** (phát hiện vi phạm idempotency).
4. Xử lý **race**: 2 request cùng key đến **đồng thời** → chỉ 1 được tạo, request kia phải **chờ** rồi nhận kết quả (không phải lỗi 409 sai).
5. Key hết hạn sau 24h. Giải thích vì sao chọn 24h và điều gì xảy ra nếu client retry sau 25h.
6. Trả lời: **vì sao không dùng DB unique constraint?** (Gợi ý: dùng cả hai — DB là lưới an toàn cuối, Redis là lớp nhanh).

**Code mẫu / khung khởi tạo**
```java
import io.lettuce.core.api.StatefulRedisConnection;
import io.lettuce.core.api.sync.RedisCommands;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.time.Duration;

public class RED4Idempotency {

    public enum State { IN_PROGRESS, DONE }

    public record Stored(String state, String bodyHash, String response) {}

    private final RedisCommands<String, String> cmd;

    public RED4Idempotency(RedisCommands<String, String> cmd) { this.cmd = cmd; }

    private static String key(String idemKey) { return "idem:" + idemKey; }

    static String hashBody(String body) {
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            return java.util.HexFormat.of().formatHex(md.digest(body.getBytes(StandardCharsets.UTF_8)));
        } catch (Exception e) { throw new IllegalStateException(e); }
    }

    /**
     * @return null nếu request này được phép thực thi (đã claim được key)
     *         Stored nếu đã có kết quả trước đó (cần trả lại)
     */
    public Stored claim(String idemKey, String requestBody, Duration ttl) {
        // TODO: dùng Lua atomic:
        //  local cur = redis.call('GET', KEYS[1])
        //  if not cur then
        //      redis.call('SET', KEYS[1], 'IN_PROGRESS|'..ARGV[1], 'PX', ARGV[2])
        //      return nil                      -- caller được quyền thực thi
        //  end
        //  local sep = string.find(cur, '|')
        //  local state = string.sub(cur, 1, sep-1)
        //  local bh = string.sub(cur, sep+1)
        //  return state .. '|' .. bh
        // -> caller so sánh bodyHash: khác -> 409; bằng + DONE -> trả response cũ;
        //    bằng + IN_PROGRESS -> chờ (poll) rồi lấy response
        return null;
    }

    /** Hoàn tất: lưu response và đánh dấu DONE. */
    public void complete(String idemKey, String requestBody, String responseJson, Duration ttl) {
        // TODO: SET key 'DONE|<hash>|<response>' PX ttl  (phải giữ nguyên TTL cũ, đừng reset)
    }

    public static void main(String[] args) {
        // TODO: test
        //  - gọi claim 2 lần cùng key -> lần 2 phải trả về state khác null
        //  - gọi claim cùng key nhưng body khác -> phải phát hiện khác
        //  - 20 thread claim cùng key đồng thời -> đúng 1 thread được quyền thực thi
    }
}
```

**Gợi ý tiếp cận**
- Vẽ **timeline** 2 request song song: R1 claim, R2 claim (thấy IN_PROGRESS) → R2 **poll** với backoff (50ms, 100ms, 200ms, tối đa 5s).
- Cân nhắc: nếu R1 **chết giữa chừng** (crash sau claim, trước complete) → key kẹt IN_PROGRESS 24h → các retry sau bị chặn. → Cần **timeout ngắn hơn cho IN_PROGRESS** (vd 60s) + TTL dài cho DONE. Giải thích sự khác biệt này.
- Nghĩ về **hash của body** tại sao cần (phát hiện client dùng lại key với payload khác).

**Câu hỏi phỏng vấn kèm theo**
1. *"Tại sao không dùng unique constraint trong DB?"* → Vẫn **nên** dùng (lưới an toàn cuối cùng, chống race ở tầng DB). Nhưng DB unique index **không** cho trả lại response cũ, và round-trip chậm hơn; Redis cho fast path + trả response cũ. Trả lời tốt: **hai lớp**.
2. *"Idempotency key TTL nên bao lâu?"* → ≥ thời gian retry tối đa của client + TTL caching ở CDN/proxy. 24h là quy ước ngành (Stripe cũng 24h).
3. *"Nếu request chết giữa chừng?"* → Dùng **2 TTL khác nhau**: `IN_PROGRESS` TTL ngắn (60s) → hết hạn thì request sau được claim lại; `DONE` TTL dài (24h).
4. *"Client dùng lại key với body khác thì sao?"* → Trả **409** — dấu hiệu bug phía client (thường là retry sai cách). Không nên âm thầm xử lý.
5. *"Có cần distributed lock không?"* → **Không** — claim bằng `SET NX` **đã là** atomic mutual exclusion cho key đó. Lock tổng quát hơn và nặng hơn.

**Tiêu chí chấm**
- Claim atomic: **đúng 1** trong N thread đồng thời được quyền (test 20–100 thread).
- Phát hiện body khác → 409.
- IN_PROGRESS vs DONE có **TTL khác nhau** và giải thích được vì sao.
- Trả lại response cũ khi DONE (không tạo lại side-effect).
- Nêu được vai trò của DB unique constraint như lớp thứ 2.
- Không dùng `synchronized` để "giải quyết" race.

---

### RED5 — Distributed lock & bài toán fencing ★★★

`Kỹ thuật: SET NX PX · Lua release · Watchdog · Fencing token`

**Bối cảnh**
Hệ thống xử lý "trừ kho flash sale" chạy trên 10 pod. Yêu cầu: **chỉ 1 pod** được quyền xử lý đơn hàng của SKU `IP15` tại 1 thời điểm, để tránh 2 pod cùng ghi log tồn kho.

**Yêu cầu**
1. Implement `DistributedLock` với `SET NX PX`, **release bằng Lua** (so sánh token).
2. Implement **watchdog**: gia hạn TTL mỗi `ttl/3` nếu token vẫn hợp lệ — dùng `ScheduledExecutorService`. Phải **dừng watchdog** khi unlock, và **không** gia hạn sau khi đã unlock (race kinh điển).
3. Implement **fencing token**: mỗi lần acquire → `INCR lock:fence` → token tăng đơn điệu. Trả token cho caller. Giải thích **vì sao token này bảo vệ được** trước tình huống GC pause.
4. Viết `StaleWriter` minh hoạ: một thread giữ lock, bị "đóng băng" (sleep), lock hết hạn, thread khác acquire với token mới và ghi, rồi thread cũ tỉnh dậy ghi → **chứng minh fencing token cứu được**, còn không có token thì hỏng.
5. Trả lời: **khi nào KHÔNG nên dùng Redis lock** (VD: cần lock ở tầng DB, cần đảm bảo tuyệt đối, cần transaction).

**Code mẫu / khung khởi tạo**
```java
import io.lettuce.core.api.StatefulRedisConnection;
import io.lettuce.core.api.sync.RedisCommands;

import java.util.UUID;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicBoolean;

public class RED5DistributedLock {

    private static final String RELEASE_LUA = """
            if redis.call('GET', KEYS[1]) == ARGV[1] then
                return redis.call('DEL', KEYS[1])
            else
                return 0
            end
            """;

    private static final String RENEW_LUA = """
            if redis.call('GET', KEYS[1]) == ARGV[1] then
                return redis.call('PEXPIRE', KEYS[1], ARGV[2])
            else
                return 0
            end
            """;

    private final RedisCommands<String, String> cmd;
    private final ScheduledExecutorService scheduler;
    private final boolean useWatchdog;
    private final long ttlMillis;

    public RED5DistributedLock(RedisCommands<String, String> cmd, long ttlMillis, boolean useWatchdog) {
        this.cmd = cmd;
        this.ttlMillis = ttlMillis;
        this.useWatchdog = useWatchdog;
        this.scheduler = Executors.newScheduledThreadPool(1, r -> {
            Thread t = new Thread(r, "lock-watchdog"); t.setDaemon(true); return t;
        });
    }

    public record LockHandle(String key, String token, long fencingToken) {}

    /** Acquire, có hoặc không watchdog. */
    public LockHandle tryLock(String key, Duration wait) {
        // TODO:
        //  token = UUID.randomUUID().toString()
        //  vòng lặp: SET key token NX PX ttl -> nếu OK -> break
        //  nếu không được -> sleep ngắn (50-100ms) và thử lại cho tới hết wait
        //  fencingToken = INCR key + ":fence"  (sau khi đã acquire)
        //  nếu useWatchdog -> schedule gia hạn mỗi ttl/3
        return null;
    }

    /** Release: dừng watchdog TRƯỚC, rồi DEL bằng Lua. */
    public boolean unlock(LockHandle handle) {
        // TODO:
        // 1. hủy future watchdog (và chờ nó dừng hẳn — dùng CountDownLatch để chắc chắn)
        // 2. EVAL RELEASE_LUA 1 key token
        return false;
    }

    /** Chứng minh fencing token cần thiết. */
    public void demonstrateFencing() throws Exception {
        // TODO:
        // Thread A: acquire (token=1) -> sleep 2s (giả lập GC pause dài hơn TTL)
        // Thread B: sau khi TTL hết -> acquire (token=2) -> ghi record version=2
        // Thread A: tỉnh -> ghi record version=1  <-- stale write
        // -> với fencing: hàm ghi kiểm tra "version mới nhất đã thấy" -> từ chối
        // -> implement AtomicLong latestSeen: writer chỉ ghi nếu token > latestSeen.get()
    }

    public static void main(String[] args) {
        // TODO: test
        //  - 50 thread tranh 1 key -> đúng 1 giữ lock tại 1 thời điểm
        //  - giữ lock lâu hơn TTL với watchdog -> lock KHÔNG bị mất
        //  - gọi unlock 2 lần -> lần 2 phải false (không xoá nhầm lock của người khác)
    }
}
```

**Gợi ý tiếp cận**
- Vẽ **timeline** của kịch bản GC pause để thấy vì sao "so sánh token" **không đủ** (token cũ vẫn khớp key nếu chưa có người nào ghi đè).
- Với watchdog: dùng `ScheduledFuture` + `AtomicBoolean released` để chắc chắn gia hạn dừng.
- Với fencing: `AtomicLong latestSeen` mô phỏng cái mà DB/etcd làm (so sánh version).

**Câu hỏi phỏng vấn kèm theo**
1. *"Redlock có an toàn không?"* → **Còn tranh luận**. Kleppmann chỉ ra: (a) phụ thuộc đồng hồ đồng bộ + giới hạn drift, (b) **không có fencing token** → GC pause dài có thể gây hỏng dữ liệu. → Đáp án mạnh: *"Tôi dùng `SET NX PX` + Lua release cho lock đơn giản, và **luôn** kèm fencing token khi tài nguyên bên ngoài cần đảm bảo."*
2. *"Vì sao release phải dùng Lua?"* → `GET` + `DEL` là 2 lệnh → không atomic → có thể xoá nhầm lock của người khác.
3. *"Vì sao cần watchdog?"* → Task có thể chạy lâu hơn TTL (GC pause, I/O chậm, dependency lỗi). Không có watchdog → lock mất → 2 worker chạy song song.
4. *"Watchdog có rủi ro gì?"* → Nếu process bị pause > TTL, watchdog cũng không chạy → lock mất. → Vì vậy **fencing token** mới là cách bảo vệ cuối cùng, watchdog chỉ là tối ưu.
5. *"So sánh lock Redis vs lock DB (`SELECT FOR UPDATE`)"* → DB lock giữ transaction + connection, gây chờ và deadlock, chỉ có tác dụng trong 1 DB. Redis lock nhẹ, nhưng **không atomic với DB** → cần outbox/CDC để đảm bảo giao dịch chỉ 1 lần.

**Tiêu chí chấm**
- 50 thread tranh 1 key → **đúng 1** holder tại mỗi thời điểm (test bằng `AtomicInteger` đếm holder).
- Unlock 2 lần → lần 2 `false`, **không** xoá lock người khác.
- Watchdog gia hạn đúng, **dừng** sau unlock, không gia hạn sau khi release.
- Có demo fencing token chứng minh chặn được stale write.
- Giải thích được giới hạn của Redlock (không chỉ nói "Redlock tốt").

---

### RED6 — Hàng đợi trễ (Delayed queue) & hệ thống lịch ★★☆

`Kỹ thuật: Sorted Set + polling · Lua atomic pop · Đối chiếu với Kafka delay / hệ thống lịch`

**Bối cảnh**
App giao hàng cần gửi "Nhắc đơn chưa thanh toán sau 30 phút", "Huỷ đơn sau 2 giờ nếu chưa xác nhận", "Đánh giá đơn sau 3 ngày". Hàng nghìn đơn. Không được dùng cron job quét toàn bảng DB.

**Yêu cầu**
1. Implement `DelayedQueue` dùng **Sorted Set**: member = taskId, score = thời điểm cần thực thi (epoch millis).
2. `schedule(taskId, executeAtMillis)`, `pollDue(nowMillis, limit)`, `cancel(taskId)`.
3. `pollDue` phải **atomic**: lấy các task đến hạn **và** xoá khỏi ZSet trong 1 thao tác Lua (tránh 2 worker lấy trùng). Trả về danh sách taskId.
4. Xử lý **task hỏng**: task đã lấy ra nhưng xử lý fail → cần cơ chế **retry với backoff** (chuyển lại ZSet với score mới) và **dead-letter** sau N lần.
5. **Giải thích**: tại sao polling là O(log N) mỗi lần nhưng tổng CPU lại tăng tuyến tính theo số task? Đề xuất cách giảm (sleep thay vì busy-poll, `ZPOPMIN` với score điều kiện không có sẵn → phải dùng `ZRANGEBYSCORE` + `ZREM`).
6. So sánh với: **Kafka delay topic** (không có sẵn — phải tự làm bằng timestamp + consumer check), **Quartz/XXL-JOB**, **RabbitMQ TTL + DLX**, **Postgres `pg_cron`**. Bảng so sánh độ trễ, độ tin cậy, độ phức tạp.

**Code mẫu / khung khởi tạo**
```java
import io.lettuce.core.api.StatefulRedisConnection;
import io.lettuce.core.api.sync.RedisCommands;

import java.util.List;

public class RED6DelayedQueue {

    private static final String POP_DUE_LUA = """
            local items = redis.call('ZRANGEBYSCORE', KEYS[1], '-inf', ARGV[1], 'LIMIT', 0, ARGV[2])
            if #items > 0 then
                redis.call('ZREM', KEYS[1], unpack(items))
            end
            return items
            """;

    private final RedisCommands<String, String> cmd;

    public RED6DelayedQueue(RedisCommands<String, String> cmd) { this.cmd = cmd; }

    private static String queueKey(String queue) { return "delayq:" + queue; }

    public void schedule(String queue, String taskId, long executeAtMillis) {
        // TODO: ZADD queueKey(queue) score=executeAtMillis member=taskId
        // Gợi ý: cân nhắc member = taskId + "|" + payload -> 1 round-trip cho cả schedule lẫn consume
    }

    /** Lấy & xoá atomic các task đến hạn. */
    public List<String> pollDue(String queue, long nowMillis, int limit) {
        // TODO: EVALSHA POP_DUE_LUA 1 key now limit
        // LƯU Ý: unpack() trong Lua chỉ dùng được tới ~8000 phần tử -> giới hạn limit <= 500
        // LƯU Ý 2: nếu danh sách rỗng, unpack({}) lỗi -> phải kiểm tra #items > 0 TRƯỚC khi ZREM
        return List.of();
    }

    /** Task fail -> đưa lại vào queue với score mới (backoff). */
    public void retryLater(String queue, String taskId, long executeAtMillis, int attempt) {
        // TODO: ZADD lại với score mới
    }

    public void cancel(String queue, String taskId) {
        // TODO: ZREM
    }

    public long pendingCount(String queue) {
        // TODO: ZCARD
        return 0;
    }

    public static void main(String[] args) {
        // TODO: test
        //  - schedule 3 task: 1 task quá khứ, 2 task tương lai
        //  - pollDue -> đúng 1 task
        //  - 2 thread poll cùng lúc -> mỗi task chỉ được lấy 1 lần
    }
}
```

**Gợi ý tiếp cận**
- Bắt đầu từ **vì sao không dùng cron quét DB**: đọc 1 triệu hàng mỗi phút tốn IO, và độ trễ phụ thuộc chu kỳ.
- Với Kafka delay: consumer nhận message ngay, nhưng **phải park** nó cho tới khi đến hạn → lại cần cơ chế delay tương tự → về bản chất vẫn là delayed queue.
- Với RabbitMQ TTL+DLX: TTL trên message có độ trễ chính xác tuyệt đối nhưng **head-of-line blocking** (message TTL ngắn đứng trước message TTL dài ở cùng queue).

**Câu hỏi phỏng vấn kèm theo**
1. *"Vì sao ZSet và không phải List?"* → Cần truy vấn theo **khoảng score** ("lấy tất cả task ≤ now") → ZSet cho O(log N + M). List phải quét toàn bộ O(N).
2. *"Đây có phải distributed queue đúng nghĩa không?"* → **Không**. Nó là **delayed set**, không đảm bảo phân phối message (phải tự xử lý). Và mất task nếu Redis mất dữ liệu.
3. *"Task bị mất khi consumer crash sau khi poll thì sao?"* → Đây là **at-most-once**. → Cần: (a) không xoá khỏi ZSet cho tới khi **ack** (dùng 2 ZSet: pending + done, như Redis Streams), hoặc (b) chấp nhận at-most-once và có cơ chế đối soát (reconciliation job).
4. *"Độ trễ chính xác cỡ nào?"* → Redis: **giây** (tùy polling interval). Kafka: **ms** nhưng phải tự làm delay. Quartz: ms nhưng cần DB.
5. *"Khi nào KHÔNG nên dùng Redis delayed queue?"* → Khi cần **độ trễ chính xác tới ms** và **không được mất task** → dùng hệ thống lịch chuyên dụng (Quartz/XXL-JOB) hoặc DB.

**Tiêu chí chấm**
- `pollDue` atomic: 2 thread cùng poll → **không** lấy trùng task.
- Lua xử lý đúng case danh sách rỗng (không lỗi `unpack`).
- Biết giới hạn `unpack` (~8000 phần tử) và giới hạn `limit`.
- Có retry + backoff + dead-letter.
- Bảng so sánh 4 phương án lịch — có lập luận, không chỉ liệt kê.

---

### RED7 — Đồng bộ cache với DB bằng binlog CDC ★★★

`Kỹ thuật: Delayed double delete vs Debezium/Canal · Version · Tính nhất quán`

**Bối cảnh**
Đã có cache-aside. Giờ product yêu cầu: "sau khi admin sửa giá, khách phải thấy giá mới trong **5 giây**, không phải 10 phút".

**Yêu cầu**
1. Vẽ **timeline** của race condition cache-aside (T1 read, T2 write, T1 set cache) và giải thích vì sao TTL 10 phút không đạt yêu cầu.
2. Implement **2 phương án** invalidate và so sánh:
   - (a) **Delayed double delete** (delete → update DB → sleep → delete lại).
   - (b) **CDC**: đọc binlog (Postgres WAL / MySQL binlog) qua **Debezium** → publish Kafka → consumer **xoá cache**.
3. Cho code mẫu phần **consumer** của (b) (Spring Kafka), và code phần publish sự kiện (dùng **Outbox pattern**: ghi event vào bảng `outbox` trong **cùng transaction** với update product → job đọc outbox → publish Kafka).
4. Vẽ **sơ đồ kiến trúc** đầy đủ (App → DB + Outbox → Debezium → Kafka → Cache Invalidator → Redis).
5. Trả lời các câu:
   - CDC có **delay** không? Bao nhiêu? Làm sao giảm?
   - Nếu Kafka down thì cache có bị stale mãi không?
   - Nếu 1 sản phẩm bị sửa **nhiều lần** trong 1 giây thì xử lý thế nào (coalesce)?
   - Có cách nào **không cần** CDC mà vẫn đạt 5 giây không? (Gợi ý: TTL ngắn 5s + chấp nhận tải DB cao hơn; hoặc **version trong cache**)
6. **Đánh đổi**: độ trễ vs tải DB vs độ phức tạp hạ tầng — trình bày dạng bảng.

**Code mẫu / khung khởi tạo**
```java
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

/** Interface tối giản — bạn tự viết phần implementation dùng RedisTemplate. */
interface CacheService {
    void evict(String key);
    /** Trả true nếu lần gọi này là lần đầu (dùng để chống xoá lặp khi event trùng). */
    boolean markIfAbsent(String key, java.time.Duration ttl);
}

/**
 * Consumer invalidate cache. Trong bài thật: topic = "cdc.products" do Debezium publish.
 * Payload mẫu (Debezium envelope):
 * { "op": "u", "after": { "id": "P1001", "price": 29900000 }, "source": {...} }
 */
@Component
public class RED7CacheInvalidator {

    private final CacheService cacheService;

    public RED7CacheInvalidator(CacheService cacheService) {
        this.cacheService = cacheService;
    }

    @KafkaListener(topics = "cdc.products", groupId = "cache-invalidator",
                   properties = { "enable.auto.commit=false", "isolation.level=read_committed" })
    public void onProductChanged(String envelopeJson) {
        // TODO:
        // 1. Parse envelope -> lấy id sản phẩm + op (c=create, u=update, d=delete)
        // 2. op=d -> DEL cache key
        //    op=u/c -> DEL cache key (xoá, KHÔNG set giá trị mới — vì cache-aside sẽ load lại từ DB)
        // 3. Xử lý "coalesce": nếu cùng id bị update nhiều lần liên tiếp -> chỉ xoá 1 lần
        //    (gợi ý: dùng cache.setIfAbsent("invalidated:"+id, "1", ttl) để chặn xoá lặp)
        // 4. Commit offset THỦ CÔNG (ackMode MANUAL_IMMEDIATE) SAU khi xoá xong
        //    -> nếu crash giữa chừng -> message được xử lý lại (at-least-once) -> xoá lại vô hại
    }
}
```

**Gợi ý tiếp cận**
- Vẽ sơ đồ trước, code sau.
- Nhớ: invalidate là **xoá**, không phải set — vì set có thể ghi đè giá trị mới hơn bằng giá trị cũ.
- Nghĩ kỹ về **thứ tự commit offset**: commit trước khi xoá → mất event → cache stale mãi. Commit sau → có thể xoá lặp → vô hại.

**Câu hỏi phỏng vấn kèm theo**
1. *"Tại sao không update cache mà phải xoá?"* → **Race giữa read và write**: nếu set, có thể ghi giá trị cũ lên giá trị mới. Xoá → lần đọc sau luôn lấy từ DB → đúng. Ngoài ra set cần biết **toàn bộ** giá trị mới, còn invalidate chỉ cần id.
2. *"Delayed double delete có đảm bảo không?"* → **Không** — có cửa sổ race (đặc biệt nếu T1 đọc DB rất lâu). Và cửa sổ càng dài khi T1 chậm. → Nó là **giảm xác suất**, không phải bảo đảm. Đáp án "Senior" nói rõ điều này.
3. *"CDC có chính xác không?"* → Event mang **giá trị sau khi thay đổi** (nếu bật `REPLICA IDENTITY FULL`) → đủ để invalidate và thậm chí update cache. Nhưng cần xử lý **out-of-order** và **duplicate**.
4. *"Nếu Kafka down?"* → Dùng **Debezium + Kafka với `offset.storage.replication.factor` cao**, hoặc nối trực tiếp Debezium → Kafka connector; và có **fallback TTL ngắn** để tự chữa lành. Đáp án tốt: *"Tôi luôn đặt TTL là **thần cứu** cuối cùng, không phụ thuộc 100% vào đường event."*
5. *"Có cách nào đơn giản hơn đạt 5 giây?"* → TTL 5s (tăng tải DB ~12x so với 10 phút — chấp nhận được nếu query rẻ và có read replica), hoặc **cache version**: lưu `version` cùng data; khi đọc, so version với header/DB → nếu lệch → reload (vẫn cần đọc DB).
6. *"Outbox pattern giải quyết vấn đề gì?"* → **Dual write**: ghi DB và publish Kafka là 2 thao tác độc lập → có thể 1 thành công 1 thất bại. Outbox: ghi event vào **cùng transaction** với dữ liệu → **atomic**; rồi job relay đọc outbox và publish (at-least-once → consumer phải idempotent).

**Tiêu chí chấm**
- Vẽ được timeline race condition chính xác (tên T1/T2 và thứ tự thao tác).
- Có cả 2 phương án với **đánh đổi rõ ràng**, nêu rõ phương án nào **không** đảm bảo tuyệt đối.
- Code consumer commit offset **đúng thứ tự** (sau khi xử lý).
- Giải thích được dual write + outbox.
- Trả lời được "nếu Kafka down" với **fallback TTL**.

---

### RED8 — Vận hành Redis: đo, soi, và xử lý sự cố ★★★

`Kỹ thuật: INFO · SLOWLOG · LATENCY MONITOR · MEMORY USAGE · bigkeys/hotkeys · Pipeline`

**Bối cảnh**
Sản phẩm chạy 2 năm. Redis dùng 8GB RAM, đang 7.2GB. Kỹ sư support báo "Redis đôi lúc chậm 2 giây". PM hỏi: "có cách gì nhanh hơn không, hay phải nâng cấp máy?"

**Yêu cầu**
1. Viết **checklist chẩn đoán** theo thứ tự: memory → latency → big keys → hot keys → slow commands → persistence → replication.
2. Cho từng bước, **lệnh cụ thể** và **cách đọc kết quả**:
   - `INFO memory` (`used_memory`, `used_memory_peak`, `mem_fragmentation_ratio`, `used_memory_rss`)
   - `MEMORY USAGE <key>` + `OBJECT ENCODING <key>`
   - `redis-cli --bigkeys` / `--memkeys`
   - `SLOWLOG GET 20` (hiểu `duration` là **microsecond**)
   - `LATENCY MONITOR` / `LATENCY DOCTOR`
   - `INFO commandstats` (`usec_per_call`) → tìm command chậm
3. Cho **hit rate** tính bằng `keyspace_hits / (keyspace_hits + keyspace_misses)`. Nếu < 80% → cache không hiệu quả → kiểm tra lại TTL và pattern truy cập.
4. Đưa ra **quyết định cuối cùng** trong 3 kịch bản (kèm lý do):
   - (a) Fragmentation cao → **không** phải do data; có thể do `used_memory_peak` khác xa `used_memory` → kích thước bộ nhớ Redis không đổi theo data (không tự co) → dùng `activedefrag` hoặc restart.
   - (b) Có big key → tách key, `UNLINK`, dùng hash field.
   - (c) Không có big key, latency vẫn cao → kiểm tra `LATENCY DOCTOR` (thường là **fork chậm** khi `vm.overcommit_memory=0` hoặc **AOF rewrite** trùng giờ cao điểm) → `sysctl vm.overcommit_memory=1`, `transparent_hugepage off`, dời rewrite.
5. Viết **code Java** để **đo hit rate** định kỳ và **cảnh báo** khi < ngưỡng (dùng `INFO` qua Lettuce, parse text, đẩy metric). Nêu rõ đây **không** phải là "dùng Redis để đo Redis" (tránh tự truy cập cache trong code đo).

**Code mẫu / khung khởi tạo**
```java
import io.lettuce.core.api.StatefulRedisConnection;
import io.lettuce.core.api.sync.RedisCommands;

import java.util.Map;

public class RED8RedisDiagnostics {

    private final RedisCommands<String, String> cmd;

    public RED8RedisDiagnostics(RedisCommands<String, String> cmd) { this.cmd = cmd; }

    /** INFO <section> -> Map<key, value> (bỏ qua dòng comment '#') */
    public Map<String, String> info(String section) {
        // TODO: cmd.info(section) -> parse "key:value" theo dòng
        return Map.of();
    }

    /** Top N command theo usec_per_call (chậm nhất trước). */
    public Map<String, Long> slowestCommands(int topN) {
        // TODO: info("commandstats") -> key dạng "cmdstat_get:calls=1000,usec=5000,usec_per_call=5.00"
        //      -> parse usec_per_call -> sort desc -> top N
        return Map.of();
    }

    /** Hit rate của keyspace. */
    public double hitRate() {
        // TODO: info("stats") -> keyspace_hits, keyspace_misses
        // CẢNH BÁO: nếu tổng = 0 (chưa có request nào) -> trả 1.0, tránh NaN
        return 0;
    }

    /** Dò key lớn bằng SCAN (KHÔNG dùng KEYS). */
    public Map<String, Long> findBigKeys(int sampleSize, long thresholdBytes) {
        // TODO:
        //  - SCAN cursor COUNT 100 (dùng cmd.scan() trả iterator)
        //  - MEMORY USAGE key -> nếu > threshold -> ghi nhận
        //  - giới hạn sampleSize để không quét cả DB
        // Gợi ý: dùng StatefulRedisConnection.async() để pipeline MEMORY USAGE cho nhiều key
        return Map.of();
    }

    public static void main(String[] args) {
        // TODO: in báo cáo chẩn đoán theo checklist ở trên
    }
}
```

**Gợi ý tiếp cận**
- Bắt đầu từ **câu hỏi**: "chậm" là chậm ở đâu — mạng, Redis, hay DB? Đo từ tầng app (`Micrometer`/`Prometheus` cho Redis command latency) trước.
- `mem_fragmentation_ratio` > 1.5 → phân mảnh; > 3 → nghiêm trọng. Nhưng **luôn** so với `used_memory_peak`.
- `SLOWLOG` chỉ ghi lệnh **chạy lâu hơn `slowlog-log-slower-than`** (mặc định 10.000 µs = 10ms).

**Câu hỏi phỏng vấn kèm theo**
1. *"Redis chậm, bạn debug từ đâu?"* → Từ tầng app trước (network RTT, pool exhaustion) → rồi `LATENCY MONITOR`/`DOCTOR` → `SLOWLOG` → `INFO commandstats` → `MEMORY` → `fork`. **Không** bắt đầu bằng "tăng RAM".
2. *"`mem_fragmentation_ratio` cao nghĩa là gì?"* → Redis đã cấp phát nhiều hơn dữ liệu thực → **phân mảnh bộ nhớ**. Nguyên nhân: xoá key liên tục (jemalloc không trả về OS), `used_memory_peak` lớn hơn nhiều. Xử lý: `activedefrag yes`, restart.
3. *"Hit rate thấp thì sao?"* → Cache không hiệu quả → (a) TTL quá ngắn so với tần suất đọc, (b) key bị xoá sớm, (c) pattern truy cận quá rộng, (d) `maxmemory-policy` loại bỏ key quá sớm → kiểm tra `evicted_keys` trong `INFO stats`.
4. *"Vì sao `KEYS` bị cấm?"* → O(N) trên **main thread** → chặn toàn bộ server. `SCAN` trả từng lần → không chặn lâu.
5. *"Làm sao phát hiện hot key?"* → `redis-cli --hotkeys` (cần policy LFU), `MONITOR` (rất tốn, chỉ dùng ngắn), hoặc đếm ở tầng app → rồi giải quyết bằng shard key + L1 cache.

**Tiêu chí chấm**
- Checklist có **thứ tự** và mỗi bước có **lệnh cụ thể + cách đọc kết quả** (không chỉ liệt kê tên lệnh).
- Biết `SLOWLOG` đơn vị là **microsecond** và `slowlog-log-slower-than` mặc định 10ms.
- Biết `SCAN` thay `KEYS`, và `redis-cli --bigkeys` là công cụ chuẩn.
- Phân biệt được phân mảnh bộ nhớ vs dữ liệu lớn thật.
- Đưa ra quyết định cuối cùng có **lý do**, không phải "nâng RAM".

---

## PHẦN 3: 30 CÂU HỎI PHỎNG VẪN

### Nhóm cơ bản

1. **Redis là gì? Vì sao nhanh?** → In-memory + O(1) + single-thread không lock + event loop + epoll. Nói rõ in-memory là *điều kiện cần*, không phải lý do chính.
2. **Redis có phải database không?** → Không. Không schema, không join, không ACID đầy đủ. Dùng cho dữ liệu dựng lại được.
3. **`MULTI/EXEC` có rollback không?** → Không. Chỉ atomic (không lệnh nào chen vào), không isolation, không durability.
4. **TTL hết hạn thì key bị xoá lúc nào?** → Lazy (khi đọc) + active cycle (cron mỗi 100ms, lấy mẫu ngẫu nhiên 20 key).
5. **`maxmemory-policy` khác `expire` như thế nào?** → Expire = hết hạn theo TTL (tự xoá). Eviction = loại bỏ khi RAM đầy (chọn key theo policy).
6. **RDB vs AOF?** → RDB = snapshot định kỳ, file nhỏ, nạp nhanh, mất dữ liệu từ lần snapshot. AOF = ghi mọi lệnh, `everysec` mất ≤1s, chậm hơn khi `always`.
7. **Sentinel vs Cluster?** → Sentinel = HA cho 1 master. Cluster = sharding 16384 slot + HA.
8. **Cache-aside là gì?** → Đọc: cache miss → DB → set cache. Ghi: DB → **xoá** cache (không update).
9. **3 vấn đề cache?** → Penetration (key không tồn tại) / Breakdown (1 key nóng hết hạn) / Avalanche (nhiều key cùng hết hạn hoặc Redis chết). Mỗi loại có cơ chế riêng.
10. **Cache stampede là gì?** → Nhiều thread cùng miss 1 key nóng → cùng gọi DB. Fix: mutex/singleflight, logical expiry, L1 cache.

### Nhóm trung bình

11. **`SET NX PX` + release bằng Lua — vì sao?** → NX = chỉ set khi chưa có; PX = TTL tự giải phóng nếu chết. Lua = so sánh token + DEL **atomic** → không xoá nhầm lock người khác.
12. **Redlock an toàn không?** → Còn tranh luận: phụ thuộc đồng hồ, **không có fencing token** → GC pause dài gây stale write. Giải pháp: fencing token (etcd/consul/DB version).
13. **Redis lock vs DB lock?** → Redis nhẹ, phân tán, nhưng không atomic với DB. DB lock giữ transaction, chậm, chỉ trong 1 DB.
14. **Big key là gì, hậu quả?** → 1 key chứa quá nhiều dữ liệu → response cực lớn, `DEL` chặn, replicate chậm, OOM client. Dò bằng `--bigkeys`, tách key, `UNLINK`, `HSCAN`.
15. **Hot key là gì, hậu quả?** → 1 key được truy cập quá nhiều → 1 shard/core nóng, mất cân bằng. Fix: L1 cache, shard key, đọc replica.
16. **`SCAN` vs `KEYS`?** → `KEYS` O(N) trên main thread → chặn server. `SCAN` incremental, mỗi lần O(count).
17. **Pipeline vs Transaction vs Lua?** → Pipeline: giảm RTT, không atomic. Transaction: atomic nhưng không rollback. Lua: atomic + logic phức tạp, nhưng chặn server.
18. **Pub/Sub vs Streams?** → Pub/Sub: không lưu, không ACK, mất message khi consumer offline. Streams: lưu, có consumer group, ACK, replay.
19. **Token bucket vs sliding window vs fixed window?** → Token bucket cho phép burst có kiểm soát; sliding window chính xác, tốn memory; fixed window rẻ nhưng cho phép burst 2x ở ranh giới.
20. **Cache và DB mất đồng bộ?** → Race của cache-aside. Fix: TTL, delayed double delete, hoặc **CDC từ binlog** (Debezium/Canal) — và **luôn để TTL làm lưới an toàn**.

### Nhóm nâng cao

21. **`OBJECT ENCODING` cho biết điều gì?** → Encoding hiện tại của key (listpack/hashtable/skiplist/intset/embstr/raw) → quyết định memory. Nếu không như mong đợi → vượt ngưỡng `*-max-listpack-entries`.
22. **Vì sao Redis không có GC?** → Reference counting + lazy free. Nhưng `DEL` giải phóng **đồng bộ** → chặn. Dùng `UNLINK`.
23. **Redis single-thread mà chịu được 100k ops/s?** → Vì lệnh O(1) và trong RAM; đổi lại: **một lệnh nặng chặn tất cả**. Đây là đánh đổi cố ý.
24. **I/O threads của Redis làm gì?** → Chỉ đọc/ghi socket, **không** xử lý lệnh. Main thread vẫn thực thi → không cứu được lệnh nặng.
25. **Làm sao cache luôn nhất quán với DB tuyệt đối?** → **Không thể** với cache-aside mà không ghi cùng transaction. Thực tế: TTL + CDC + chấp nhận cửa sổ stale; nếu cần tuyệt đối → dùng view/materialized view trong DB.
26. **Kafka vs Redis Streams khi nào chọn cái nào?** → Kafka: replay xa, nhiều consumer group, hệ sinh thái, độ trễ thấp hơn nhiều. Redis Streams: đơn giản, rẻ, cùng hạ tầng cache, latency vài ms, phù hợp job queue nhỏ.
27. **`WAIT` dùng khi nào?** → Sau lệnh ghi quan trọng, để chờ replica xác nhận → "durable enough" mà không cần `appendfsync always`.
28. **Tại sao `INCR` rồi `EXPIRE` không tốt?** → 2 lệnh không atomic → process chết giữa chừng → key không TTL → block vĩnh viễn. Fix: Lua, hoặc `SET key 0 EX 60 NX` rồi `INCR`.
29. **Redis Cluster multi-key operation giới hạn thế nào?** → Chỉ key **cùng slot**. Dùng hash tag `{...}` để gom. Nhưng gom quá nhiều → hot slot. Đây là trade-off cố ý.
30. **Bạn sẽ thiết kế cache cho hệ thống nào?** → Trả lời có **số liệu**: tỉ lệ đọc/ghi, hot keys, SLA độ trễ, độ chịu được stale, tần suất thay đổi dữ liệu, và **chi phí hạ tầng**. Rồi chọn TTL, có/không CDC, có/không L1, eviction policy — và nói rõ **đánh đổi**.

---

## PHẦN 4: CHEAT SHEET

### 4.1 Lệnh chẩn đoán thường dùng

```bash
# --- Memory ---
INFO memory                      # used_memory, used_memory_peak, mem_fragmentation_ratio, used_memory_rss
MEMORY USAGE <key>              # bytes của 1 key
MEMORY DOCTOR                   # gợi ý tối ưu
OBJECT ENCODING <key>           # listpack | hashtable | skiplist | intset | embstr | raw
redis-cli --bigkeys              # dò key lớn (theo element count)
redis-cli --memkeys              # dò key lớn (theo memory bytes)

# --- Latency ---
SLOWLOG GET 20                  # duration tính bằng MICROSECOND
CONFIG GET slowlog-log-slower-than   # mặc định 10000 (10ms)
LATENCY MONITOR                  # đo độ trễ từng event (đã đăng ký)
LATENCY DOCTOR                   # chẩn đoán tự động
LATENCY HISTORY <event>
INFO commandstats                # usec_per_call theo từng command
INFO stats                       # keyspace_hits / keyspace_misses / evicted_keys

# --- Keys ---
SCAN 0 MATCH "user:*" COUNT 100 # KHÔNG dùng KEYS
DBSIZE
TTL <key>
TYPE <key>

# --- Cluster / Sentinel ---
CLUSTER INFO
CLUSTER NODES
CLUSTER SLOTS
CLUSTER KEYSLOT <key>           # key này thuộc slot nào
SENTINEL MASTERS
SENTINEL GET-MASTER-ADDR-BY-NAME <name>

# --- Replica ---
INFO replication                 # role, connected_slaves, master_repl_offset
WAIT 1 1000                     # chờ 1 replica xác nhận (tối đa 1s)
```

### 4.2 Bảng "triệu chứng → nguyên nhân → kiểm tra → sửa"

| Triệu chứng | Nguyên nhân thường gặp | Kiểm tra | Sửa |
|---|---|---|---|
| `OOM command not allowed` | `maxmemory` đầy, policy `noeviction` | `INFO memory`, `CONFIG GET maxmemory-policy` | Tăng maxmemory / đổi policy / bớt dữ liệu |
| Latency tăng vọt theo chu kỳ | `BGSAVE`/`BGREWRITEAOF` fork chậm | `LATENCY DOCTOR`, `INFO persistence` | `vm.overcommit_memory=1`, `THP off`, dời rewrite |
| `used_memory` nhỏ nhưng RSS lớn | Phân mảnh bộ nhớ | `mem_fragmentation_ratio` | `activedefrag yes`, restart |
| `evicted_keys` tăng | Cache lớn hơn RAM | `INFO stats` | Tăng RAM / TTL ngắn / policy khác |
| Key bị mất sớm | TTL quá ngắn, hoặc policy `volatile-*` không đủ key có TTL | `TTL`, `INFO stats` | `allkeys-lru` |
| `MISCONF` khi dùng cluster | Key nằm ở slot khác node | `CLUSTER KEYSLOT` | Dùng hash tag `{}` |
| `NOSCRIPT` | Script bị `SCRIPT FLUSH` | `SCRIPT EXISTS` | Fallback `EVAL` |
| Connection đóng bừa | Timeout / pool / server-maxclients | `CLIENT LIST`, `INFO clients` | Tăng timeout, giảm pool size |
| Command chạy lâu | `KEYS`, `SORT`, script nặng | `SLOWLOG GET` | `SCAN`, tách script, `UNLINK` |
| Replica lag tăng | Ghi quá nhiều, mạng yếu | `master_repl_offset` vs replica offset | Tăng `repl-backlog-size`, kiểm tra băng thông |

### 4.3 Cấu hình `redis.conf` tối thiểu cho production

```conf
# --- Memory ---
maxmemory 4gb
maxmemory-policy allkeys-lru      # cache thuần; nếu Redis giữ dữ liệu quan trọng -> noeviction
activedefrag yes

# --- Persistence (cache: tắt; dữ liệu bền: bật) ---
# save ""                          # tắt RDB
appendonly yes
appendfsync everysec
aof-use-rdb-preamble yes

# --- Fork ---
# sysctl: vm.overcommit_memory=1 ; transparent_hugepage off

# --- Network ---
bind 127.0.0.1
protected-mode yes
requirepass <secret>
# đặt ACL cho từng user thay vì 1 password chung (Redis 6+)
aclfile /etc/redis/users.acl
maxclients 10000
timeout 0

# --- Replica ---
repl-diskless-sync yes
repl-backlog-size 128mb
repl-backlog-ttl 3600
min-replicas-to-write 1
min-replicas-max-lag 10

# --- Slow log ---
slowlog-log-slower-than 10000    # microsecond
slowlog-max-len 256
```

### 4.4 Điều KHÔNG được làm

| ❌ Đừng | ✅ Nên |
|---|---|
| `KEYS *` trong code production | `SCAN` hoặc `redis-cli --bigkeys` ngoài production |
| `DEL` key lớn | `UNLINK` (giải phóng nền) |
| `INCR` rồi `EXPIRE` | Lua, hoặc `SET k 0 EX 60 NX` + `INCR` |
| Cùng 1 key cho mọi tenant | Hash tag hoặc prefix tenant → tránh hot slot |
| `JdkSerializationRedisSerializer` | Jackson với type cụ thể hoặc String |
| Redis không có auth, bind `0.0.0.0` | `requirepass` + ACL + firewall + TLS |
| Cache không có TTL | Luôn có TTL |
| Dùng Redis làm nguồn dữ liệu duy nhất | Redis **luôn** là dữ liệu dựng lại được |
| `synchronized` trong Java để "chống race" | Lua script / atomic command ở tầng Redis |
| Dùng Pub/Sub làm message queue bền vững | Streams, hoặc Kafka |
  