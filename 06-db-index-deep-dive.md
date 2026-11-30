# 06 — DB & Index (deep dive)

> Đây là phần **hỏi sâu nhất** mà bạn yêu cầu. Ở vòng phỏng vấn Middle, câu hỏi index thường đi từ:
> *"Index là gì?"* → *"Composite index order thế nào?"* → *"Tại sao có index vẫn full scan?"* → *"Clustered index khác secondary index thế nào?"*
> Trả lời được tới tầng 3-4 là **vượt trội so với ứng viên trung bình**.

---

# PHẦN 1: INDEX LÀ GÌ — BẾ TRONG MÁY

## 1.1. Vì sao index nhanh: đọc ít trang (page) hơn

Disk I/O là nút thắt. Đọc 1 trang 16KB từ SSD/HDD tốn ~0.1ms (SSD) đến ~10ms (HDD). RAM: ~100ns.

**Bảng 10 triệu dòng × 100 byte = 1GB** → 65.536 trang 16KB.
- **Full scan**: đọc ~65.536 trang.
- **Index lookup**: đọc ~3-4 trang (root → internal → leaf).

> **Quy tắc số 1 của index:** index chỉ có ích nếu giảm được **số trang phải đọc**. Đó là lý do index trên cột chọn lọc thấp thường **không dùng** — đọc 3 trang index + 65.536 trang bảng = tệ hơn full scan.

## 1.2. B-Tree (B+tree) — cấu trúc thật

```
                        ┌───────────────┐
                        │   ROOT NODE   │  [key=50 | ptr=..]
                        └───┬───────┬───┘
                    ┌───────┘       └───────┐
            ┌───────▼──────┐        ┌───────▼──────┐
            │ INTERNAL     │        │ INTERNAL     │   [key | ptr | key | ptr]
            └──┬─────┬─────┘        └──┬─────┬─────┘
       ┌───────┘     └───────┐         └────┘  └───────┐
  ┌────▼─────┐  ┌───────────▼─┐   ┌──────▼───┐  ┌──────▼───────┐
  │  LEAF    │  │    LEAF     │   │   LEAF   │  │    LEAF      │
  │ 1,3,5,7  │  │ 9,11,13,15  │   │ 51,53,.. │  │ 61,63,65,67  │
  │ ptr ptr  │  │ ptr ptr ptr  │   │  ptr...  │  │  ptr ptr ptr  │
  └──────────┘  └─────────────┘   └──────────┘  └──────────────┘
        ▲                                    ▲
        └────────► LIÊN KẾT NGANG ◄─────────┘   ← ĐÂY LÀ ĐIỂM MẤU CHỐT
```

**Đặc điểm của B+tree (khác B-tree):**
1. **Chỉ lá (leaf) chứa data**, internal node chỉ chứa **key + pointer** → internal node nhỏ → **nhiều key hơn** → cây thấp hơn.
2. **Leaf liên kết ngang (doubly linked list)** → **range scan** (`WHERE id BETWEEN ? AND ?`) chỉ đọc liên tiếp từ leaf đầu → rất nhanh.
3. **Cân bằng** → độ sâu O(log_B N). Với N = 1 tỷ dòng, B=16 → sâu ~6-7.

**Vì sao B-tree thắng B+tree thuần:** B-tree (data ở mọi node) → 1 lần đọc trang là có data, nhưng range scan phải nhảy cây. B+tree → index scan liên tục, nhưng phải đọc thêm trang lá chứa data (hoặc là trang lá chứa PK → xem clustered index).

**So sánh với Hash index:** Hash = O(1) lookup nhưng **không range scan, không sort, không prefix match**. `WHERE id BETWEEN 1 AND 100` với hash index → full scan. InnoDB dùng **adaptive hash index** ở tầng trên B-tree, tự động bật/tắt.

## 1.3. Inode: "page" là đơn vị I/O thật

InnoDB đọc/ghi theo **trang 16KB**. Các khái niệm phái sinh:
- **Extent** = 1MB = 64 trang (đơn vị cấp phát).
- **Segment** = danh sách extent.
- **Tablespace** = file vật lý (`.ibd` trong MySQL 8 / file-per-table).

**Hệ quả thực tế:** 1 row rộng > 8KB → overflow page (BLOB/TEXT lớn) → đọc thêm I/O. Và **một index key dài (VD: `VARCHAR(500)`) → nhiều trang hơn** → index phình.

---

# PHẦN 2: CLUSTERED INDEX vs SECONDARY INDEX (InnoDB)

## 2.1. Clustered index — "bảng chính là index"

Trong InnoDB, **dữ liệu của bảng nằm trong leaf của clustered index**, được sắp theo **Primary Key**.

```
CLUSTERED INDEX (theo PK)
┌─────────┬──────────┬─────────┬──────────────┬───────────┐
│ PK (id) │ other col│ ...     │ ...          │ ...       │  ← ĐÂY LÀ DỮ LIỆU BẢNG
└─────────┴──────────┴─────────┴──────────────┴───────────┘
```

**Hệ quả cực quan trọng:**

| Câu hỏi | Trả lời |
|---|---|
| Table có **nhiều** clustered index không? | **Không** — chỉ 1. Bảng **không có** PK → InnoDB dùng **index ẩn** tự sinh (6 byte, tăng dần, `GEN_CLUST_INDEX`) |
| PK có phải `NOT NULL` không? | **Bắt buộc NOT NULL** — vì leaf là B-tree key. Nếu không, MySQL sẽ chuyển NULL thành giá trị ẩn |
| `SELECT *` không có `WHERE` → gọi gì? | Full scan **clustered index** (đọc tuần tự) — **không** phải "full scan bảng" + lookup |
| PK là `UUID`/`random string` thì sao? | **Insert phân tán → page split liên tục → 70% không gian bị lãng phí → index bloated → hiệu năng tệ** |
| Tự thêm cột `id BIGINT AUTO_INCREMENT` vào mọi bảng? | ✅ Là cách **chuẩn** để đảm bảo insert tuần tự. Nhưng nếu cần PK toàn cục (sharding) → dùng **Snowflake / Sonyflake / ID generator theo shard** |

> **Câu hỏi phỏng vấn cực hay:** *"Vì sao auto-increment PK lại nhanh hơn UUID PK?"*
> Trả lời: (1) UUID random → insert vào giữa cây → **page split** → phân mảnh trang, cache hit thấp; (2) UUID là 36 ký tự → **key dài** → B-tree to hơn, nhiều trang hơn; (3) secondary index phải lưu PK dài → **mọi secondary index phình theo**. Fix: UUID **binary(16)** hoặc `UUID_TO_BIN(uuid, 1)` (tối ưu insert).

## 2.2. Secondary index + "回表" (lookup về bảng)

Secondary index lưu: **cột index + PK** (không lưu toàn bộ row).

```
SECONDARY INDEX trên (customer_id)
┌───────────────┬──────────┐
│ customer_id   │ PK (id)  │
└───────────────┴──────────┘
        │
        └──► tìm được id=105 ──► quay lại CLUSTERED INDEX ──► đọc trang lá có id=105 ──► lấy các cột khác
              (đây là "回表" / table lookup)
```

**Hệ quả:**
- Mỗi row khớp = **2 lần đọc trang**. Nếu query cần **nhiều dòng** khớp → **tốn kém** (random I/O).
- Nếu query cần **chỉ cột index + PK** → **không cần quay lại** → gọi là **Covering Index** → cực nhanh.

**Ví dụ covering index:**
```sql
CREATE INDEX idx_orders_cust ON orders(customer_id, status);

-- Covering: cần customer_id, status, id → id nằm trong secondary index (PK ẩn) → KHÔNG cần 回表
SELECT id, customer_id, status FROM orders WHERE customer_id = ?;
```
> **Trong MySQL**, `EXPLAIN` hiện `Extra = Using index` (covering) vs `Using where` (có 回表).

**Câu hỏi phỏng vấn:** *"Vì sao `SELECT *` gần như luôn chậm hơn `SELECT` đúng cột cần?"*
→ `SELECT *` buộc phải **回表** cho **mọi dòng khớp**; chọn đúng cột → covering → **không đọc bảng**. Với `SELECT *` trên bảng 20 cột mà cần 2 cột → đọc gấp ~10 lần data.

## 2.3. Index "đẹp" nhưng optimizer không dùng — 8 nguyên nhân

| # | Nguyên nhân | Ví dụ | Cách sửa |
|---|---|---|---|
| 1 | **Hàm bao quanh cột** | `WHERE YEAR(created_at) = 2024` | → functional index, hoặc **range**: `created_at >= '2024-01-01' AND created_at < '2025-01-01'` |
| 2 | **Implicit type conversion** | cột `VARCHAR` vs so sánh số `WHERE phone = 123` | → luôn ép về cùng kiểu ở **phía literal** |
| 3 | **Leading wildcard** | `WHERE name LIKE '%son'` | → fulltext index, hoặc đảo chuỗi, hoặc search engine |
| 4 | **Cột chọn lọc thấp** | `WHERE gender = 'M'` trên 10M dòng | → thường bỏ index; nhưng xem thêm #8 |
| 5 | **Thứ tự cột composite sai** | index `(a,b)`, query `WHERE b=?` | → đổi thứ tự hoặc tạo index riêng |
| 6 | **Không có index phù hợp** | query lọc theo cột khác | → tạo index |
| 7 | **Optimizer ước lượng sai** | stats cũ → nghĩ index tệ hơn full scan | → `ANALYZE TABLE`, cập nhật stats |
| 8 | **`OR` giữa 2 cột** | `WHERE a=? OR b=?` | → thử `UNION` 2 query, hoặc index merge |
| 9 | **Số lượng row khớp quá lớn** (> 20-30% bảng) | `WHERE status='ACTIVE'` khớp 50% bảng | → optimizer chọn full scan **đúng** |
| 10 | **Cột NULL nhiều** | index trên cột nullable | → xem xét index partial (`WHERE col IS NOT NULL`) |

> **Điểm hay để hỏi:** *"Cột chọn lọc thấp thì không nên index"* — đây là **sai trong tuyệt đối** ở DB hiện đại.
> MySQL 8 / PostgreSQL dùng **cost-based optimizer** với **histogram** → nếu index nhỏ và nằm gọn trong memory thì vẫn dùng. Sự thật: index trên `status` (2 giá trị) **vẫn được dùng** nếu truy vấn chọn 1 giá trị hiếm. Cách trả lời đúng: *"chọn lọc thấp làm index **bị lãng phí dung lượng và chi phí ghi**, nhưng optimizer hiện đại vẫn dùng nếu lợi ích đọc > chi phí. Quyết định cuối cùng dựa vào `EXPLAIN` + `EXPLAIN ANALYZE`, không phải quy tắc ngón tay."*

## 2.4. Quy tắc thứ tự cột trong composite index

**Nguyên tắc: Equality → Range → Order By**

```sql
-- Query:
SELECT id, customer_id FROM orders
WHERE customer_id = ? AND created_at >= ? ORDER BY created_at;

-- Index tối ưu:
CREATE INDEX idx_cust_created ON orders(customer_id, created_at);
--   ^ equality      ^ range + order
-- → dùng được cho CẢ 3 điều kiện
```

**Ví dụ đối chiếu — tại sao thứ tự quan trọng:**

| Index | Query `WHERE customer_id=? AND created_at>=?` | Query `WHERE created_at>=? AND customer_id=?` |
|---|---|---|
| `(customer_id, created_at)` | ✅ dùng cả 2 (equality + range) | ✅ (đảo thứ tự điều kiện **không** quan trọng) |
| `(created_at, customer_id)` | ⚠️ chỉ dùng `created_at` (range → **cột sau bị mất**) | ⚠️ tương tự |

> **Quy tắc "leftmost prefix":** index `(a,b,c)` dùng được cho:
> - `(a)`, `(a,b)`, `(a,b,c)` ✅
> - `(a,c)` ❌ (thiếu `b` → không dùng được `c` hiệu quả)
> - `(b)`, `(c)`, `(b,c)` ❌ (thiếu cột đầu `a`)

**Ngoại lệ quan trọng:** MySQL 8 có **skip scan** và **index condition pushdown**, đôi khi vẫn dùng được index thiếu cột đầu. Nhưng **đừng** dựa vào nó — hãy thiết kế index đúng.

## 2.5. Ví dụ phân tích: thiết kế index cho 1 query thật

```sql
SELECT id, customer_id, amount
FROM orders
WHERE customer_id = ? 
  AND created_at BETWEEN ? AND ? 
  AND amount > ?
ORDER BY created_at DESC
LIMIT 50;
```

**Phân tích từng điều kiện:**

| Điều kiện | Loại | Cột index cần |
|---|---|---|
| `customer_id = ?` | **Equality** | cột 1 |
| `created_at BETWEEN ? AND ?` | **Range** | cột 2 |
| `amount > ?` | Range | cột 3 — nhưng **sau** range → không dùng được để lọc hiệu quả |
| `ORDER BY created_at DESC` | Sort | đã được cột 2 cover → **không cần sort** |
| `LIMIT 50` | | dùng index → **đọc 50 dòng đầu rồi dừng** (không cần đọc hết) |

**Index đề xuất:** `(customer_id, created_at)` — **covering index** (chứa `id`=PK, `customer_id`, `created_at`; nhưng `amount` thì không có → vẫn cần 回表).

- Nếu thêm `amount` vào index → `(customer_id, created_at, amount)` → **covering hoàn toàn**, nhưng index **rộng hơn** → ghi chậm hơn, tốn disk. Đánh đổi nào tốt hơn? → **đo** (`EXPLAIN ANALYZE`).

**Nếu thêm `ORDER BY created_at DESC`:** MySQL 8 có thể đọc index ngược → vẫn được. Nhưng với `BETWEEN` + `DESC` thì thường **không** dùng được index ngược → thêm `filesort`. Kiểm tra bằng `EXPLAIN`.

---

# PHẦN 3: ĐỌC `EXPLAIN` — ĐỌC NHƯ MỘT KỸ SƯ

## 3.1. Các cột quan trọng

```
EXPLAIN SELECT ...;

+-----------+------+------------+------+---------+---------+---------------------+
| id        | type | key        | rows | filtered | Extra   | ...                 |
+-----------+------+------------+------+---------+---------+---------------------+
```

**Cột `type` — access method (tốt → xấu):**

| type | Ý nghĩa | Đánh giá |
|---|---|---|
| `system` | 1 dòng, bảng hệ thống | ⭐⭐⭐ |
| `const` | PK/unique khớp chính xác, tối đa 1 dòng | ⭐⭐⭐ |
| `eq_ref` | join theo PK/unique, mỗi dòng bên trái → tối đa 1 dòng | ⭐⭐⭐ |
| `ref` | join theo index không unique | ⭐⭐ |
| `range` | scan 1 khoảng trong index | ⭐⭐ |
| `index` | full scan **index** (không phải bảng) | ⭐ |
| `ALL` | **full scan bảng** | ❌ |

> **`ALL` không phải luôn xấu** — với bảng nhỏ (< vài nghìn dòng) hoặc khi cần đọc >30% bảng thì full scan **đúng** và nhanh hơn.

**Cột `key`** — index được chọn. `key = NULL` → **không dùng index** → điều tra.

**Cột `rows`** — **ước lượng** số dòng sẽ đọc. Giá trị này **sai là thường gặp** → dùng `EXPLAIN ANALYZE` (thực thi thật) để so sánh.

**Cột `Extra`** — tín hiệu quan trọng nhất:

| Extra | Nghĩa | Tốt/Xấu |
|---|---|---|
| `Using index` | **Covering index** — không cần đọc bảng | ✅ Tốt |
| `Using index condition` | **ICP** — đẩy điều kiện xuống tầng index để lọc sớm | ✅ Tốt |
| `Using where` | cần đọc bảng rồi mới lọc (回表) | 🟡 |
| `Using filesort` | phải **sort trong RAM/disk** | ❌ Xấu |
| `Using temporary` | dùng **bảng tạm** (GROUP BY nhiều cột, DISTINCT) | ❌ Xấu |
| `Using join buffer (hash join)` | join không dùng index | ❌ |
| `Using MRR` | Multi-Range Read — tối ưu 回表 bằng random→sequential | 🟡 |
| `Impossible WHERE` | điều kiện luôn false | 🟡 |
| `Select tables optimized away` | không cần đọc bảng (VD: `COUNT(*)` trên index) | ✅ |

## 3.2. `EXPLAIN ANALYZE` (MySQL 8.0.18+) — đo thật

```sql
EXPLAIN ANALYZE SELECT ...;
```
→ Chạy query thật và trả về **thời gian thực tế + số dòng thực tế** ở từng node. So sánh `rows` ước lượng vs thực tế → nếu lệch lớn → **stats sai** → `ANALYZE TABLE`.

> **Câu hỏi phỏng vấn:** *"Làm sao biết index của bạn thực sự được dùng?"* → `EXPLAIN` + `EXPLAIN ANALYZE` + slow query log + APM. Đặc biệt: **index tồn tại ≠ index được dùng**.

## 3.3. `Filesort` và `Using temporary` — nguyên nhân & cách tránh

**`Using filesort`:** không phải "ghi ra file đĩa" — thường là sort **trong RAM** (`sort_buffer_size`), chỉ spill ra disk khi hết buffer.

Nguyên nhân: query có `ORDER BY` mà index **không khớp thứ tự cột** → không lấy được thứ tự từ index → phải sort.

```sql
-- Query: WHERE customer_id = ? ORDER BY created_at
CREATE INDEX idx_cust_created ON orders(customer_id, created_at);  -- ✅ đúng, khỏi filesort
CREATE INDEX idx_cust ON orders(customer_id);                       -- ❌ → filesort
```

**`Using temporary`:** xảy ra khi `GROUP BY` / `DISTINCT` trên **nhiều cột** mà index không khớp, hoặc `UNION` (không phải `UNION ALL`).

**Cách tránh:**
- Thêm index đúng thứ tự: `(customer_id, status)` cho `GROUP BY customer_id, status`.
- Dùng `UNION ALL` thay `UNION` khi không cần distinct.
- Với `GROUP BY` trên cột có **low cardinality** → cân nhắc **loose index scan** (`GROUP BY` không cần đọc hết bảng nếu index phù hợp).

---

# PHẦN 4: MVCC, LOCKING & TRANSACTION (DB sâu)

## 4.1. MVCC — đọc không bị chặn bởi ghi

**Cơ chế:**
1. Mỗi row có ẩn 3 cột hệ thống: `DB_TRX_ID` (id transaction ghi lần cuối), `DB_ROLL_PTR` (trỏ tới undo log), `DB_ROW_ID` (nếu không có PK).
2. **Undo log**: lưu lại ảnh chụp cũ của row mỗi lần update.
3. **Read View**: snapshot chứa "transaction nào đang active tại thời điểm tạo read view".
4. Đọc 1 row: nếu `DB_TRX_ID` **visible** theo read view → trả về. Nếu không → đi theo undo log **lùi về phiên bản cũ** cho tới khi tìm được bản visible.

```sql
-- Bản gốc
BEGIN;
SELECT * FROM accounts WHERE id = 1;   -- đọc ở isolation REPEATABLE READ
-- Transaction khác UPDATE accounts SET balance = 0 WHERE id = 1; COMMIT;
SELECT * FROM accounts WHERE id = 1;   -- VẪN thấy balance cũ (đọc snapshot)
COMMIT;
```

**Read view được tạo khi nào?**

| Isolation | Read view tạo khi | Hệ quả |
|---|---|---|
| `READ COMMITTED` | mỗi **statement** | 2 lần đọc cùng 1 câu có thể ra kết quả khác → **non-repeatable read** |
| `REPEATABLE READ` | mỗi **transaction** (lần đầu đọc) | nhất quán trong cả transaction → **repeatable read** |

**Purge thread**: undo log chỉ giữ được tới khi **không còn transaction nào cần đọc version cũ** → `READ COMMITTED` giảm `history list length` nhanh hơn → ít "undo chain dài" → hiệu năng tốt hơn.

> **Câu hỏi phỏng vấn:** *"Vì sao PostgreSQL mặc định READ COMMITTED còn MySQL mặc định REPEATABLE READ?"*
> → MySQL RR bổ sung **gap lock/next-key lock** nên chống phantom → phù hợp hơn cho ứng dụng tài chính cần tính nhất quán trong transaction. PostgreSQL bù lại bằng `SELECT FOR UPDATE` + `SERIALIZABLE` (SSI) khi cần.

## 4.2. Ba loại lock trong InnoDB

| Loại | Khoá gì | Khi nào dùng |
|---|---|---|
| **Record Lock** | **1 record/index entry** cụ thể | `WHERE id = 5` (unique) |
| **Gap Lock** | **khoảng trống** giữa 2 record (chưa tồn tại) | `WHERE id BETWEEN 5 AND 10`, `WHERE name = 'x'` (index không unique) |
| **Next-Key Lock** | **record + gap** phía trước | mặc định ở RR |

**Ví dụ minh hoạ gap lock:**
```
Index trên id (giá trị 1, 5, 10)
SELECT * FROM t WHERE id BETWEEN 5 AND 10 FOR UPDATE;
→ khoá: record 5, record 10, VÀ gap (5,10)
→ INSERT INTO t VALUES (7)  → BỊ BLOCK (chờ)
```
→ Đây là cơ chế **chống phantom** ở RR.

**Hệ quả (rất hay hỏi):** gap lock **giảm concurrency** nghiêm trọng khi **không có index phù hợp** → khoá **toàn bảng** → mọi insert đều block → **deadlock hàng loạt**.

> **Câu hỏi vàng:** *"Tại sao `SELECT ... FOR UPDATE` trên cột không có index lại rất nguy hiểm?"*
> → InnoDB phải **quét toàn bảng** để tìm row khớp → khoá **mọi record** trong quá trình scan → **lock toàn bảng** → mọi ghi khác bị chặn → deadlock hàng loạt, timeout.
> **Fix:** luôn đảm bảo cột `FOR UPDATE` có index.

## 4.3. Deadlock ở tầng DB

**Ví dụ kinh điển (2 tài khoản, chuyển tiền A→B và B→A):**
```
T1: SELECT balance FROM acc WHERE id=1 FOR UPDATE;   -- giữ lock id=1
T2: SELECT balance FROM acc WHERE id=2 FOR UPDATE;   -- giữ lock id=2
T1: UPDATE acc SET ... WHERE id=2;  -- chờ T2
T2: UPDATE acc SET ... WHERE id=1;  -- chờ T1  → DEADLOCK
```

**InnoDB xử lý:**
- **Deadlock detector** (mặc định) chạy mỗi ~1s → phát hiện → chọn victim (transaction có **rollback rẻ nhất** — ít thay đổi nhất) → **ROLLBACK** → raise error 1213.
- `innodb_deadlock_detect=OFF` + `innodb_lock_wait_timeout` (mặc định 50s) → chờ hết timeout → error 1205.

**Ứng dụng PHẢI xử lý:**
```java
try {
    transfer(...);
} catch (DeadlockLoserDataAccessException e) {   // Spring translate
    // retry với backoff — có thể 1-3 lần
}
```
> **Deadlock là bình thường** trong hệ thống thật — điều quan trọng là **retry** và **giữ transaction ngắn**.

**Cách phòng tránh:**
1. **Thống nhất thứ tự khóa** (luôn sort id trước khi `FOR UPDATE`) → phá vòng tròn.
2. **Transaction ngắn** — không gọi HTTP/Redis trong transaction.
3. **`NOWAIT` / `SKIP LOCKED`** — `SELECT ... FOR UPDATE NOWAIT` (báo lỗi ngay) hoặc `SKIP LOCKED` (bỏ qua dòng đang bị lock → dùng cho hàng đợi job).
4. **Đừng giữ lock khi cần điều khiển luồng** (không `return` sớm trong transaction mà chưa commit).

## 4.4. Isolation level — bảng quyết định

| Level | Dirty | Non-repeatable | Phantom | Ghi đè (lost update) |
|---|---|---|---|---|
| READ UNCOMMITTED | ✅ | ✅ | ✅ | ✅ |
| READ COMMITTED | ❌ | ✅ | ✅ | ✅ |
| REPEATABLE READ | ❌ | ❌ | ✅* | ❌ |
| SERIALIZABLE | ❌ | ❌ | ❌ | ❌ |

*\* InnoDB RR: gap lock chặn phantom ở mức "insert", nhưng **không** chặn **update** giá trị của một row đã match → vẫn có thể thấy dữ liệu "ma thuật" trong RR. Đây là điểm hay để hỏi.*

**Lost update — ví dụ kinh điển (cả 2 thread đọc cùng 1 giá trị):**
```sql
-- Cả 2 đọc balance = 100
UPDATE acc SET balance = 100 - 10 WHERE id = 1;   -- T1
UPDATE acc SET balance = 100 - 20 WHERE id = 1;   -- T2 → kết quả 80, mất 10
```
→ Cách chống: `SELECT ... FOR UPDATE` ( pessimistic) hoặc `UPDATE ... SET balance = balance - 10 WHERE balance >= 10` (atomic, tự chống) hoặc optimistic version column.

## 4.5. Redo log / Binlog / 2PC — cơ chế bền vững

```
        Ghi dữ liệu
             │
    ┌────────┴────────┐
    ↓                 ↓
REDO LOG (InnoDB)   BINLOG (MySQL Server)
(bản ghi thay đổi    (thay đổi logic, dùng cho
 trên đĩa, crash-     replication + CDC + PITR)
 recovery)
```

- **Redo log**: ghi ở mức **page** (physiological logging) → sau crash, InnoDB cuộn lại redo log để khôi phục → **đảm bảo Durability**.
- **Binlog**: ghi ở mức **statement hoặc row** → dùng cho replication, `mysqlbinlog` để audit, CDC sang Kafka.
- **2PC (two-phase commit)** giữ redo log và binlog **nhất quán**: prepare → commit.
- `innodb_flush_log_at_trx_commit`:
  - `1` (mặc định) → **đồng bộ** mỗi commit → an toàn nhất, chậm nhất.
  - `2` → ghi vào OS cache mỗi commit, flush 1s → **mất dữ liệu tối đa 1s** khi crash máy (không mất khi crash process).
  - `0` → flush mỗi 1s → mất nhiều hơn, **nhanh nhất**.
- `sync_binlog=1` (mặc định) → đồng bộ binlog.

> **Câu hỏi phỏng vấn:** *"ACID — 'C' (Consistency) khác 3 cái còn lại thế nào?"*
> → A/I/D là **cơ chế**; C là **kết quả tổng thể** (ràng buộc toàn vẹn, business rules) → phụ thuộc vào **application logic** chứ không chỉ DB. Và "Consistency" là thuộc tính của **toàn hệ thống**, không chỉ 1 transaction.

---

# PHẦN 5: THIẾT KẾ INDEX (checklist thực chiến)

## 5.1. Checklist 12 câu hỏi khi review index

1. **Cột index có null nhiều không?** → cân nhắc partial index.
2. **Độ dài cột index bao nhiêu byte?** → càng ngắn càng tốt (prefix index `KEY (col(20))`).
3. **Collation khớp không?** → cột `utf8mb4` so sánh với literal `utf8` → **implicit conversion** → mất index. Luôn khai báo `COLLATE` giống nhau.
4. **Cột index có được dùng để JOIN không?** → cột FK nên có index (InnoDB tự tạo nếu chưa có).
5. **Có query nào chỉ cần đọc index?** → thêm cột vào index để thành covering.
6. **Có bao nhiêu index trên bảng?** → mỗi index = chi phí ghi. Thường **≤ 5-7 index/table**.
7. **Index có bị **thống kê sai** không?** → `ANALYZE TABLE` định kỳ; MySQL 8 có `innodb_stats_persistent`.
8. **Có query `ORDER BY` không dùng index?** → `EXPLAIN` xem `Using filesort`.
9. **Có query `GROUP BY` không dùng index?** → `Using temporary`.
10. **Index có bao gồm cột `updated_at` không?** → thường có, vì query lọc theo thời gian.
11. **Primary key là gì?** → `BIGINT AUTO_INCREMENT` (hoặc UUID binary nếu cần PK toàn cục).
12. **Đã đo chưa?** → không tối ưu index mà không có `EXPLAIN ANALYZE` + số liệu.

## 5.2. Index thường cần có trên bảng "order"

```sql
CREATE TABLE orders (
  id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
  customer_id BIGINT UNSIGNED NOT NULL,
  status VARCHAR(20) NOT NULL,
  created_at DATETIME(3) NOT NULL,
  updated_at DATETIME(3) NOT NULL,
  total_amount DECIMAL(14,2) NOT NULL,
  ...
  KEY idx_cust_created (customer_id, created_at),        -- lịch sử đơn của khách
  KEY idx_status_created (status, created_at),           -- admin lọc trạng thái + sort
  KEY idx_created (created_at),                          -- report theo ngày, purge
  CONSTRAINT fk_order_customer FOREIGN KEY (customer_id) REFERENCES customers(id)
);
```
→ `idx_cust_created` là **covering index** cho query "đơn của khách, sắp xếp mới nhất" (chỉ cần `id`, `customer_id`, `status`, `created_at` → nhớ `status` cũng nên có trong index nếu query lấy nó).

## 5.3. Index và "covering index" — công thức chọn cột

```
Query cần đọc:  SELECT  c1, c2, c3  FROM t WHERE k = ? ORDER BY s
                 ─────────────  ───────────  ──────────────
Covering index:  (k, s, c1, c2, c3)   ← đặt cột cần đọc VÀO index
                 └─┬─┘ └─┬┘ └──────────┘
                equality sort  covering
```
→ `Extra: Using index` → **không đọc bảng** → nhanh nhất.

## 5.4. Khi nào **KHÔNG** tạo index

- Cột có **rất ít giá trị khác nhau** (`boolean`, `status` 3 giá trị) và **không** dùng trong JOIN/ORDER → index phí.
- Bảng **nhỏ** (< 1000 dòng) → full scan luôn nhanh hơn.
- Cột **thường NULL** và query không lọc theo nó.
- Cột có **chỉ số độc lập** đã phục vụ mục đích đó → không nhân bản.
- Index **trùng tiền tố** với index khác (VD: `(a)` và `(a,b)` → `(a)` thường thừa vì `(a,b)` phục vụ được truy vấn chỉ lọc `a`).

## 5.5. Index bloat & phân mãn

- **Bloat**: index phình hơn mức cần do nhiều lần insert/delete/update (InnoDB không tự co lại).
- **Fragmentation**: trang đầy một nửa → đọc tốn I/O hơn.
- **Cách xử lý**: `OPTIMIZE TABLE` (MySQL) hoặc `REINDEX` (PG) → **rất tốn tài nguyên**, chạy off-peak, và cần **replication lag** trong lúc đó.
- `innodb_file_per_table=ON` → mỗi bảng 1 file `.ibd` → `OPTIMIZE TABLE` chỉ rebuild bảng đó.
- **Dấu hiệu bloat**: `SHOW TABLE STATUS` → `Data_free` lớn so với `Data_length`.

---

# PHẦN 6: SCALE VÀ TRUY VẤN NÂNG CAO

## 6.1. Partitioning

**Chia 1 bảng lớn thành nhiều partition** (theo RANGE / LIST / HASH / KEY).
- **Không phải** thay thế cho sharding (vẫn 1 máy, 1 instance).
- **Lợi ích**: (1) prune partition → query nhanh hơn nếu `WHERE` có cột partition; (2) drop partition nhanh hơn `DELETE` (VD: log theo tháng → `DROP PARTITION` thay vì xoá 30 triệu dòng); (3) quản lý bảng dữ liệu dài hạn dễ hơn.
- **MySQL**: chỉ **partition RANGE/LIST** mới hỗ trợ **partition pruning** tốt (HASH/KEY phải scan tất cả partition). **PG**: declarative partitioning (RANGE/LIST/HASH) → prune tốt hơn.
- **Lưu ý:** mỗi partition = 1 index riêng → **unique constraint phải chứa cột partition**.
- **Câu hỏi hay:** *"Khi nào partition thay index?"* → khi query lọc theo **khoảng thời gian** (log, event) → partition theo tháng + index trên cột lọc.

## 6.2. Sharding

| Chiến lược | Cách | Khi nào |
|---|---|---|
| **Range sharding** | theo ID/khoảng | ít ghi, không cân bằng → **tránh** (hot shard) |
| **Hash sharding** | `hash(key) % N` | phân bố đều, nhưng **range query phải fan-out** tất cả shard |
| **Directory sharding** | bảng mapping key→shard | linh hoạt, thêm/bớt shard dễ |
| **Consistent hashing** | vòng băm | cache (Redis Cluster), dùng khi số node đổi |

**Vấn đề cốt lõi của sharding:** **cross-shard query** (join, transaction nhiều shard, report) → giải pháp: CQRS, denormalize, pre-aggregate, hoặc chấp nhận eventual consistency.

## 6.3. Các kỹ thuật tối ưu truy vấn nâng cao

| Kỹ thuật | Vấn đề giải quyết |
|---|---|
| **Covering Index** | tránh 回表 |
| **Index Pushdown (ICP)** | lọc ở tầng index thay vì đọc row |
| **MRR (Multi-Range Read)** | gom các rowid rồi đọc tuần tự thay vì random |
| **Index Merge** | gộp kết quả 2 index (`UNION`/`INTERSECT`) |
| **Materialized View** | query đắt, tính trước, refresh định kỳ |
| **CTE / Derived table** | `MySQL 8` **merge** CTE vào query; `PG` có thể **materialize** → `MATERIALIZED` / `NOT MATERIALIZED` |
| **Window function** | thay self-join + GROUP BY (nhanh hơn nhiều) |
| **Read replica** | đọc nhiều → đọc từ replica (nhớ **read-after-write** inconsistency!) |
| **Cache (Redis)** | giảm tải DB, nhớ **cache stampede** (dùng TTL jitter + single-flight) |
| **Batch insert** | `INSERT ... VALUES (...),(...),(...)` thay vì N lần insert |
| **`SELECT` cụ thể cột** | giảm I/O, tăng khả năng covering |

---

# PHẦN 7: BÀI TẬP

> Mỗi bài ghi kèm **kết quả mong đợi** và **lệnh `EXPLAIN` bạn dự đoán** — rồi mới chạy thật để so sánh.
> DB đề xuất: **PostgreSQL 14+** hoặc **MySQL 8**. Có thể dùng SQLite cho bài đơn giản, nhưng **không** dùng để học index (SQLite không có index phức tạp).

---

## DB1 — Thiết kế index cho 3 query (độ khó: ★★★)
> Lưu câu trả lời của bạn vào `answers/DB1.sql` (DDL + câu query đã tối ưu).

**Schema:**
```sql
CREATE TABLE orders (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  customer_id BIGINT NOT NULL,
  status VARCHAR(20) NOT NULL,          -- CREATED, PAID, SHIPPING, DONE, CANCELLED
  channel VARCHAR(20) NOT NULL,         -- WEB, APP, POS, PARTNER
  total_amount DECIMAL(14,2) NOT NULL,
  coupon_code VARCHAR(50),
  created_at DATETIME NOT NULL,
  updated_at DATETIME NOT NULL,
  KEY idx_customer (customer_id)
);
-- 2 triệu dòng dữ liệu giả (dùng script sinh)
```

**Yêu cầu:**
1. Với mỗi query dưới đây: (a) dự đoán index tối ưu, (b) viết `CREATE INDEX`, (c) dự đoán `EXPLAIN` (`type`, `key`, `rows`, `Extra`), (d) **chạy thật** và so sánh.
2. Thêm bảng `order_items` và viết query lấy **10 đơn gần nhất** kèm items → index cho **cả 2 bảng**, giải thích **join** dùng index nào (và tại sao `Using index` hay `Using where`).

```sql
-- Q1
SELECT * FROM orders WHERE customer_id = 1001 ORDER BY created_at DESC LIMIT 20;

-- Q2
SELECT id, total_amount FROM orders
WHERE status = 'PAID' AND created_at >= '2026-01-01'
ORDER BY created_at DESC LIMIT 100;

-- Q3
SELECT COUNT(*) FROM orders WHERE channel = 'APP' AND created_at >= '2026-01-01';

-- Q4
SELECT customer_id, SUM(total_amount) FROM orders
WHERE created_at >= '2026-01-01' GROUP BY customer_id ORDER BY 2 DESC LIMIT 10;

-- Q5
SELECT * FROM orders WHERE coupon_code = 'FREESHIP' AND created_at >= '2026-01-01';
```

**Câu hỏi bắt buộc:**
- Q3: tại sao count theo index có thể **không** đọc hết index? (`Select tables optimized away`)
- Q4: tại sao `GROUP BY customer_id` + `ORDER BY SUM(...)` **không** tránh được `Using temporary` + `Using filesort`? Có cách nào tránh không? (index `(created_at, customer_id, total_amount)` → vẫn filesort vì sort theo SUM)
- Q1: nếu index là `(customer_id, created_at)` → **covering** không? `SELECT *` cần gì?

---

## DB2 — Tìm & sửa query chậm (độ khó: ★★★)

**Cho trước 5 query chậm** (bạn tự viết schema + dữ liệu ~500k dòng). Mỗi query phải **có 1 lỗi thiết kế cố ý**:

| # | Lỗi cố ý |
|---|---|
| 1 | Hàm bao quanh cột trong `WHERE` |
| 2 | Implicit type conversion |
| 3 | Leading wildcard `LIKE` |
| 4 | Thiếu index trên cột JOIN/FK |
| 5 | `ORDER BY` không khớp thứ tự index → `filesort` |

**Yêu cầu:** với mỗi query: (a) giải thích **vì sao chậm**, (b) viết lại + index, (c) `EXPLAIN` trước/sau, (d) **đo thời gian thực tế** (`EXPLAIN ANALYZE` hoặc `time`).

**Câu hỏi:** "Viết lại query giống hệt về mặt ngữ nghĩa" — bạn có **chắc** là giống hệt không? (VD: `YEAR(x)=2024` vs range → **NULL `created_at` xử lý khác nhau**!)

---

## DB3 — Deadlock & transaction trong "chuyển tiền" (độ khó: ★★★)

**Yêu cầu:**
1. Viết 2 transaction chuyển tiền (A→B và B→A) **gây deadlock** — chạy song song 2 session, quan sát lỗi 1213.
2. Sửa bằng **thống nhất thứ tự khóa** → không còn deadlock.
3. Sửa bằng **`NOWAIT` / retry**.
4. Viết **Java code** xử lý deadlock: `try/catch` + **retry có backoff + jitter**, tối đa 3 lần.
5. Trả lời: transaction này có cần isolation `SERIALIZABLE` không? Phân tích lỗi **lost update** trong kịch bản rút tiền (2 lần rút cùng lúc).
6. Thêm `idempotency_key` UNIQUE để chống **retry trùng** (mô phỏng client retry do network timeout).

**Câu hỏi bắt buộc:**
- Vì sao không nên gọi HTTP service (VD: call API thông báo) **bên trong** transaction?
- `REPEATABLE READ` vs `SERIALIZABLE` cho bài toán này — chọn gì, đánh đổi gì?
- Vì sao `SELECT ... FOR UPDATE` cần index? (→ quay lại gap lock)

---

## DB4 — Phân tích & tối ưu từ slow query log (độ khó: ★★★★)

**Yêu cầu:**
1. Bật slow query log (MySQL: `slow_query_log`, `long_query_time=0.5`; PG: `log_min_duration_statement`) → sinh traffic giả lập.
2. Đọc log, **phân loại** theo "dấu vết" (fingerprint) → xác định **top 5 query** gây chậm.
3. Với top 3: `EXPLAIN ANALYZE` → tìm dấu hiệu (`Using filesort`, `Using temporary`, `rows` ước lượng sai, `Using join buffer`).
4. **Sửa** (index + viết lại query) → đo lại **trước/sau** (p50/p95).
5. Đề xuất **index trên cột** và **đánh đổi** (chi phí ghi, dung lượng).

**Câu hỏi bắt buộc:**
- "Fingerprint" là gì và vì sao cần gom nhóm query?
- Vì sao `rows` ước lượng **sai** → optimizer chọn sai plan? Cách sửa (`ANALYZE TABLE`, histogram)?
- Làm sao biết index mới **không làm chậm** thao tác ghi? (đo `INSERT`/`UPDATE` throughput trước/sau)

---

# PHẦN 8: CÂU HỎI PHỎNG VẤN VỀ INDEX & DB (30 câu)

## Nhóm cơ bản
1. Index là gì? Vì sao B-tree mà không phải Hash hay B+tree thuần?
2. Clustered index vs secondary index khác nhau thế nào?
3. Một bảng có bao nhiêu clustered index? Nếu không có PK?
4. "回表" là gì? Khi nào không cần 回表?
5. Covering index là gì? Làm sao biết query đang covering?
6. Leftmost prefix rule.
7. Composite index: thứ tự cột quyết định điều gì?
8. Vì sao index trên cột `VARCHAR` mà query so sánh với số lại không dùng index?
9. `YEAR(col)` làm mất index — giải thích cơ chế và cách sửa.
10. `LIKE '%x'` và `LIKE 'x%'` — khác nhau thế nào về index?

## Nhóm trung bình
11. Đọc `EXPLAIN`: `type`, `key`, `rows`, `Extra` — ý nghĩa từng cột.
12. `Using filesort` / `Using temporary` / `Using index` — nghĩa là gì, cách tránh?
13. Vì sao có index mà optimizer vẫn full scan? Liệt kê 5 lý do.
14. "Cột chọn lọc thấp không nên index" — đồng ý hay phản biện?
15. Index nhiều quá có hại không? Bao nhiêu là nhiều?
16. Prefix index là gì? Khi nào dùng?
17. Vì sao PK nên là `BIGINT AUTO_INCREMENT` chứ không phải UUID?
18. `Using join buffer` nghĩa là gì? Khi nào xảy ra?
19. Sơ đồ hóa: 1 bảng có clustered + 3 secondary index → data được lưu mấy lần?
20. Tại sao `SELECT *` chậm hơn `SELECT` đúng cột?

## Nhóm nâng cao
21. MVCC là gì? Undo log dùng thế nào? Read view tạo khi nào (RC vs RR)?
22. 3 loại lock InnoDB. Gap lock chống được gì? Cái giá của nó?
23. Vì sao `SELECT ... FOR UPDATE` trên cột không index rất nguy hiêm?
24. Deadlock ở DB: nguyên nhân, cách InnoDB xử lý, app phải làm gì?
25. Redo log vs binlog khác nhau? 2PC giải quyết vấn đề gì?
26. `innodb_flush_log_at_trx_commit` ảnh hưởng thế nào tới ACID?
27. Index bloat là gì? Dấu hiệu nhận biết? Cách xử lý?
28. Partitioning khác sharding thế nào? Khi nào dùng?
29. Có 1 query chậm 10s. Bạn debug theo trình tự nào? (đo trước, không đoán)
30. Viết 1 câu trả lời cho: *"Bạn từng làm gì để tối ưu hiệu năng DB? Đo được bao nhiêu?"* — **phải có số liệu**.

---

# PHẦN 9: GHI CHÚ NHANH (cheat sheet)

```
-- Tìm query chậm
SHOW VARIABLES LIKE 'slow_query_log';  SET GLOBAL slow_query_log = ON;
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 20;

-- Xem index của bảng
SHOW INDEX FROM orders;
EXPLAIN FORMAT=JSON SELECT ...;     -- JSON nhiều thông tin hơn
EXPLAIN ANALYZE SELECT ...;         -- MySQL 8.0.18+ / PG 13+

-- Bảo trì
ANALYZE TABLE orders;                -- cập nhật statistics
OPTIMIZE TABLE orders;               -- rebuild + chống fragmentation (tốn tài nguyên)

-- Xem kích thước
SELECT table_name, table_rows, data_length, index_length, data_free
FROM information_schema.tables WHERE table_schema = 'mydb'
ORDER BY data_length + index_length DESC;

-- Tìm query không dùng index (PG)
SELECT calls, query FROM pg_stat_statements
ORDER BY calls DESC LIMIT 20;

-- Bật slow log PG
ALTER SYSTEM SET log_min_duration_statement = '500ms';
SELECT pg_reload_conf();
```
