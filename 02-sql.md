# 02 — SQL

> Hầu hết phỏng vấn Middle ở VN hỏi SQL bằng cách cho bạn **viết query trên giấy** hoặc **trên màn hình chia đôi**, thường là MySQL/PostgreSQL.
> Nếu JD có ghi MySQL → dùng syntax MySQL. Nếu không rõ, viết SQL chuẩn ANSI và **nói rõ bạn giả định DB nào**.

---

# PHẦN 1: LÝ THUYẾT

## 1.1. JOIN

| Loại | Kết quả |
|---|---|
| `INNER JOIN` | chỉ dòng khớp ở cả 2 bảng |
| `LEFT JOIN` (outer) | tất cả bảng trái + phần khớp bên phải (không khớp → `NULL`) |
| `RIGHT JOIN` | ngược lại |
| `FULL OUTER JOIN` | cả hai chiều (không có trong MySQL → dùng `UNION` 2 lần LEFT JOIN) |
| `CROSS JOIN` | tích Descartes |
| `SELF JOIN` | join chính bảng với chính nó (cây phân cấp, nhân viên–quản lý) |

**Bẫy kinh điển:** `LEFT JOIN` + điều kiện ở `WHERE` → biến thành `INNER JOIN`.
```sql
-- SAI: dòng không khớp bị loại vì WHERE t.A = B.A NULL
SELECT * FROM orders o LEFT JOIN customers c ON o.cid = c.id WHERE c.tier = 'GOLD';
-- ĐÚNG: điều kiện lọc phải nằm trong ON
SELECT * FROM orders o LEFT JOIN customers c ON o.cid = c.id AND c.tier = 'GOLD';
```
→ Với điều kiện "chỉ lấy khách hàng GOLD" thì đôi khi `INNER JOIN` lại đúng hơn. **Luôn nói rõ ý định khi phỏng vấn.**

## 1.2. WHERE vs GROUP BY vs HAVING

- `WHERE` — lọc **dòng** **trước** khi gom nhóm. Không dùng được hàm aggregate.
- `GROUP BY` — gom các dòng có cùng giá trị thành 1 nhóm.
- `HAVING` — lọc **nhóm** (dùng `COUNT`/`SUM`...).
- `ORDER BY` — sắp xếp kết quả cuối. Có thể dùng alias của `SELECT`.

> Chỉ cột trong `GROUP BY` (hoặc aggregate) mới được chọn ra ở `SELECT` — nguyên tắc SQL chuẩn. MySQL bật `ONLY_FULL_GROUP_BY` → đúng chuẩn.

## 1.3. Aggregate functions

`COUNT(*)`, `COUNT(col)` (bỏ NULL), `COUNT(DISTINCT col)`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP_CONCAT` (MySQL) / `STRING_AGG` (PG).

## 1.4. Window functions (phần được hỏi nhiều nhất — học kỹ)

Cú pháp: `func(...) OVER (PARTITION BY ... ORDER BY ... ROWS/RANGE BETWEEN ...)`.
Window function **không gộp dòng** như `GROUP BY` — mỗi dòng vẫn giữ nguyên, kèm giá trị tính theo "cửa sổ" xung quanh.

| Hàm | Ý nghĩa |
|---|---|
| `ROW_NUMBER()` | đánh số tuần tự, **không** có tie (1,2,3,4) |
| `RANK()` | có tie → cùng hạng, hạng tiếp bị **bỏ trống** (1,1,3) |
| `DENSE_RANK()` | có tie → cùng hạng, hạng tiếp **liên tục** (1,1,2) |
| `NTILE(n)` | chia thành n nhóm (phân vị) |
| `LAG(col, n, default)` | giá trị n dòng **trước** |
| `LEAD(col, n, default)` | giá trị n dòng **sau** |
| `SUM(...) OVER (ORDER BY ...)` | **running total** (tích luỹ) |
| `AVG(...) OVER (PARTITION BY ...)` | so sánh với trung bình cùng nhóm |
| `FIRST_VALUE` / `LAST_VALUE` | giá trị đầu/cuối trong cửa sổ |

**Bẫy `LAST_VALUE`:** mặc định frame là `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` → `LAST_VALUE` trả về giá trị **hiện tại**, không phải cuối cùng. Phải viết:
```sql
LAST_VALUE(x) OVER (ORDER BY y ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)
```

**Bẫy `RANK` vs `ROW_NUMBER`:** dùng `ROW_NUMBER` khi cần "top 1 mỗi nhóm" mà có thể trùng → phải thêm tiêu chí phá tie (vd `ORDER BY salary DESC, employee_id`) để **tất định**.

**Cửa sổ (frame):**
- `ROWS` — theo số dòng; `RANGE` — theo giá trị (dòng có `ORDER BY` value bằng nhau gộp chung).
- Mặc định: `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (khi có `ORDER BY`).

## 1.5. Subquery, CTE, EXISTS

- **Subquery vô hướng (scalar)** → trả 1 giá trị, dùng trong `WHERE col = (SELECT ...)`.
- **Subquery hướng vào (IN / EXISTS / ANY / ALL)**.
  - `IN` + `NOT IN` → **cẩn thậng NULL**: `NOT IN (subquery có NULL)` → **luôn FALSE/unknown** → trả về 0 dòng! Rất hay hỏi.
  - `EXISTS` → chỉ cần "có tồn tại", **short-circuit**, thường **nhanh hơn `IN`** trên tập lớn (semi-join).
- **CTE (`WITH`)**: đặt tên truy vấn con → đọc dễ, tái sử dụng, **`WITH RECURSIVE`** cho cây phân cấp / Fibonacci.
- **Derived table** (subquery trong `FROM`): phải có alias.
- MySQL 8+ hỗ trợ CTE; MySQL 5.x thì không.

## 1.6. Index

**Cấu trúc:** B-tree (B+tree ở MySQL InnoDB) — node chứa nhiều key, đọc theo thứ tự → hỗ trợ range query, sort, `LIKE 'abc%'`, `ORDER BY`, `GROUP BY`.

**Khi nào **KHÔNG** dùng index:**
- Cột có **độ chọn lọc thấp** (ví dụ `gender` có 2 giá trị trên 1 triệu dòng) → optimizer thường **full scan** nhanh hơn.
- `WHERE f(x)` (hàm bao quanh cột) → index không dùng được (trừ functional index).
- **Implicit conversion**: cột `VARCHAR` so sánh với số → MySQL đổi cột thành số → mất index. Luôn so sánh cùng kiểu!
- `LIKE '%abc'` (wildcard đầu) → không dùng được B-tree.
- `OR` giữa 2 cột: có thể dùng **index merge**, không phải luôn tệ.
- Dữ liệu phân bố bất thường.

**Composite index (đa cột):** thứ tự cột **rất quan trọng** — nguyên tắc "**Equality first, then Range, then Order**".
Ví dụ query `WHERE status = 'PAID' AND created_at > ? ORDER BY created_at` → index `(status, created_at)` dùng được cho cả 3. Nếu tạo `(created_at, status)` → chỉ dùng được `created_at`, phải filter status.

**Covering index:** index chứa **đủ cột** cần đọc → không phải tra bảng (Extra = `Using index`). Rất nhanh.

**Chỉ mục khác:** unique index, full-text, hash (InnoDB adaptive hash), functional index, partial index (PG).

**Chi phí:** mỗi index = tốn **disk + RAM + thời gian ghi**. Index trên cột `NULL` nhiều cũng ít hiệu quả. Ghi (INSERT/UPDATE) chậm hơn.

## 1.7. Transaction & Isolation

**ACID:** Atomicity · Consistency · Isolation · Durability.

**Isolation levels** (từ thấp → cao):

| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| READ UNCOMMITTED | ✅ | ✅ | ✅ |
| READ COMMITTED | ❌ | ✅ | ✅ |
| REPEATABLE READ | ❌ | ❌ | ✅ (InnoDB: hầu như không — gap lock) |
| SERIALIZABLE | ❌ | ❌ | ❌ |

- **MySQL InnoDB** mặc định **REPEATABLE READ**. **PostgreSQL** mặc định **READ COMMITTED**.
- **Dirty read**: đọc được dữ liệu chưa commit.
- **Non-repeatable read**: đọc 2 lần trong cùng transaction ra 2 kết quả khác.
- **Phantom read**: `SELECT ... WHERE age > 20` lần 1 ra 5 dòng, lần 2 ra 6 dòng (do có dòng mới chèn khớp điều kiện).

**MVCC**: mỗi transaction thấy **snapshot** nhất quán → đọc không bị chặn bởi ghi. Bản ghi lưu `trx_id` + `undo log` để dựng version cũ.
**InnoDB**: `READ COMMITTED` → mỗi **statement** lấy snapshot mới; `REPEATABLE READ` → mỗi **transaction** lấy 1 snapshot.

**Isolation vs Concurrency:** càng cao càng an toàn, càng chậm.

## 1.8. Locking & Deadlock

- **Row lock** (InnoDB, `SELECT ... FOR UPDATE`), **Table lock** (MyISAM, `LOCK TABLES`).
- **Shared lock (`S`)** — đọc, nhiều được cùng giữ. **Exclusive lock (`X`)** — ghi, loại trừ.
- **Optimistic locking** (`version` column + `WHERE version = ?`) → không khóa, thất bại thì retry. Dùng cho conflict **hiếm**.
- **Pessimistic locking** (`SELECT ... FOR UPDATE`) → khóa trước. Dùng cho conflict **thường xuyên**.
- **Deadlock**: 2 transaction chờ lẫn nhau. InnoDB **tự phát hiện** (deadlock detector, chạy mỗi ~1s) và **rollback** 1 transaction.
- **Cách tránh:** giữ transaction **ngắn**, **thống nhất thứ tự** khóa giữa các transaction, dùng `NOWAIT`/`SKIP LOCKED`, retry khi bị deadlock.
- **Gap lock / Next-Key Lock** (InnoDB RR): khoá cả "khoảng trống" giữa các record → chống phantom, nhưng **giảm concurrency** (gây deadlock nhiều hơn).
- `SELECT ... FOR UPDATE` **không có index** → **lock toàn bảng** (rất tệ) → luôn đảm bảo `WHERE` được index cover.

## 1.9. Execution Plan & tối ưu

- `EXPLAIN` / `EXPLAIN ANALYZE` (PG & MySQL 8.0.18+) → cột quan trọng: `type` (access method), `key` (index dùng), `rows`, `filtered`, `Extra`.
- `type` tốt → xấu: `const` → `eq_ref` → `ref` → `range` → `index` → `ALL` (full scan).
- `Extra`: `Using index` (covering, tốt), `Using index condition` (ICP, tốt), `Using filesort` (tệ — sort trong RAM), `Using temporary` (tệ — có bảng tạm).
- **Nguyên tắc tối ưu:** đừng tối ưu trước khi **đo** (slow query log, APM, `EXPLAIN`).
- **N+1 query problem** (rất hay hỏi!): trong JPA, `for (Order o : orders) { o.getCustomer().getName(); }` → 1 query lấy orders + N query lấy customer. Fix: `JOIN FETCH`, `@EntityGraph`, `batch_size`, `IN` clause.
- **Pagination:** `LIMIT offset, size` → offset lớn thì DB vẫn phải **đọc & bỏ qua** offset dòng → chậm dần. Fix: **keyset/seek pagination** `WHERE id > lastId ORDER BY id LIMIT size`.
- `COUNT(*)` trên bảng lớn: dùng **estimated count** (`EXPLAIN` rows), bảng thống kê, hoặc đếm gần đúng.

## 1.10. DDL/DML & câu lệnh khác

- **DDL**: `CREATE`, `ALTER`, `DROP`, `TRUNCATE` (xoá nhanh, **reset auto_increment**, không rollback được trong MySQL).
- **DML**: `INSERT`, `UPDATE`, `DELETE`, `MERGE`.
- `DELETE` (ghi log từng dòng, rollback được) vs `TRUNCATE` (nhanh, không rollback, reset identity).
- **Upsert**: `INSERT ... ON DUPLICATE KEY UPDATE` (MySQL), `INSERT ... ON CONFLICT DO UPDATE` (PG), `MERGE INTO` (chuẩn).
- **Anti-join**: `LEFT JOIN ... WHERE b.id IS NULL` hoặc `NOT EXISTS`.
- `COALESCE` / `NULLIF` / `CASE WHEN`.
- **Date:** dùng `DATE`, `DATE_TRUNC`, `EXTRACT`, `DATE_ADD`. Nhớ múi giờ — `TIMESTAMP` tự đổi theo server timezone, `DATETIME` thì không. Luôn lưu UTC.

## 1.11. Normalization

- **1NF**: giá trị nguyên tử, không có cột lặp/lặp nhóm.
- **2NF**: 1NF + không phụ thuộc một phần vào khóa tổng hợp.
- **3NF**: 2NF + không phụ thuộc phiên xuyên vào khóa tổng hợp.
- **BCNF**: mọi FD đều ổn định.
- Denormalization: cố ý phá 1NF/2NF/3NF để **tăng tốc đọc** (chấp nhận trùng lặp, phải có quy trình đồng bộ).

---

# PHẦN 2: TEST NHANH (15 câu — trả lời không tra cứu)

1. `LEFT JOIN` + điều kiện trong `WHERE` → khác gì so với đặt trong `ON`? Cho ví dụ cụ thể.
2. `COUNT(*)`, `COUNT(col)`, `COUNT(DISTINCT col)` khác nhau thế nào?
3. `WHERE` vs `HAVING` — chạy trước hay sau?
4. `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()` cho ra gì với điểm `100, 90, 90, 80`?
5. `NOT IN` nguy hiểm khi nào?
6. `EXISTS` thường nhanh hơn `IN` vì lý do gì? (semi-join, short-circuit)
7. `WITH RECURSIVE` dùng cho bài toán nào?
8. Composite index `(a, b, c)` — query `WHERE b = ?` có dùng được không? `WHERE a = ? AND c = ?` thì sao?
9. Vì sao `WHERE YEAR(created_at) = 2024` không dùng được index? Cách viết lại?
10. 4 mức isolation của SQL Server/MySQL khác nhau ở đâu? (mỗi mức cho phép hiện tượng nào)
11. MVCC giải quyết vấn đề gì? Nó thay thế việc khóa đọc bằng cách nào?
12. Optimistic vs pessimistic locking — khi nào dùng cách nào?
13. Deadlock xảy ra khi nào? InnoDB xử lý thế nào? Lập trình viên nên làm gì?
14. `LIMIT 1000000, 20` chậm vì sao? Cách phân trang tốt hơn?
15. N+1 query là gì? Liệt kê 3 cách fix.

---

# PHẦN 3: BÀI TẬP

> Chạy được trên **MySQL 8** hoặc **PostgreSQL 14+** (khuyến nghị dùng PostgreSQL hoặc SQLite để không cài server). Mỗi bài ghi kèm **schema + data mẫu** để tự test.

---

## S1 — Báo cáo JOIN + GROUP BY (độ khó: ★★☆)

**Schema:**
```sql
CREATE TABLE departments (
  id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL
);

CREATE TABLE employees (
  id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  dept_id INT,              -- FK -> departments(id)
  salary DECIMAL(12,2) NOT NULL,
  hired_at DATE NOT NULL,
  status VARCHAR(10) NOT NULL DEFAULT 'ACTIVE'  -- ACTIVE | RESIGNED
);

CREATE TABLE projects (
  id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL,
  dept_id INT,
  budget DECIMAL(14,2) NOT NULL
);

CREATE TABLE assignments (
  id INT PRIMARY KEY,
  employee_id INT,
  project_id INT,
  role VARCHAR(30),
  hours DECIMAL(8,1) NOT NULL
);
```

**Yêu cầu (viết query cho từng câu):**
1. Danh sách mỗi phòng ban: tên phòng, tổng số nhân viên **ACTIVE**, tổng lương, lương trung bình. Phòng ban **không có nhân viên** vẫn phải xuất hiện (tổng = 0).
2. Nhân viên có tổng lương **thấp hơn** mức lương trung vị của phòng ban → liệt kê tên, lương, tên phòng.
3. Mỗi phòng ban: tổng `hours` đã phân công, số dự án, và **tỷ lệ dự án chưa có ai phụ trách** (project budget > 0 nhưng không có assignment nào).
4. Nhân viên **không được phân công dự án nào** → hiển thị cả những người đã nghỉ (`RESIGNED`) và không có nhân viên nào ở phòng ban chưa ai xử lý.

**Câu hỏi bắt buộc:**
- Câu 1: nếu bỏ `LEFT JOIN` thành `INNER JOIN` thì kết quả khác ở đâu? Giải thích bằng dữ liệu.
- Câu 3: dùng `NOT EXISTS` hay `LEFT JOIN ... IS NULL` — khi nào nên dùng cách nào?
- Viết lại câu 1 bằng **subquery/CTE** → so sánh khác biệt.

---

## S2 — Subquery / NOT EXISTS / anti-join (độ khó: ★★☆)

**Dùng lại schema S1. Yêu cầu:**
1. Tìm nhân viên có lương **cao hơn mức lương trung bình** của **toàn bộ** phòng ban họ đang làm việc.
2. Tìm nhân viên có lương **cao hơn mức lương trung bình** của **chính phòng ban** đó.
3. Tìm nhân viên **không có phòng ban** (`dept_id IS NULL`) hoặc thuộc phòng ban không tồn tại (orphan).
4. Tìm phòng ban **không có dự án nào** được phân bổ ngân sách > 100.000.
5. Tính **lương trung vị** (median) theo phòng ban — bằng **window function** `PERCENT_RANK` hoặc `PERCENTILE_CONT`.

**Câu hỏi:**
- Vì sao `NOT IN (SELECT dept_id FROM departments)` **nguy hiểm** nếu bảng `departments` có một `dept_id` NULL? Viết lại an toàn.
- Median khác average ở chỗ nào? Cho ví dụ dữ liệu.
- Câu 1 và 2 khác nhau thế nào về ý nghĩa? Viết cùng 1 câu truy vấn dùng CTE.

---

## S3 — Window functions (độ khó: ★★★) — *bài quan trọng nhất*

**Schema thêm:**
```sql
CREATE TABLE sales (
  id INT PRIMARY KEY,
  customer_id INT NOT NULL,
  product VARCHAR(50) NOT NULL,
  amount DECIMAL(14,2) NOT NULL,
  sold_at DATE NOT NULL
);
```

**Yêu cầu:**
1. **Top 3 sản phẩm theo doanh thu mỗi tháng** (dùng `ROW_NUMBER` trong `PARTITION BY`).
2. **Top 1 khách hàng theo tổng chi tiêu** — nếu có nhiều người cùng tổng thì lấy **tất cả** (dùng `RANK` = 1).
3. **Running total doanh thu theo ngày** (`SUM(...) OVER (ORDER BY sold_at)`).
4. **So sánh doanh thu mỗi ngày với trung bình động của 7 ngày gần nhất** (`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`).
5. **Streak (chuỗi ngày liên tiếp)**: với mỗi khách hàng, tìm các chuỗi ngày mua **liên tiếp** ≥ 3 ngày → trả về `customer_id`, `start_date`, `end_date`, `length`. *(Bài này dùng `date - row_number()` grouping trick — hãy tự nghĩ ra cách, hoặc tự mô tả ý tưởng rồi hỏi tôi.)*
6. **Phân vị (percentile)**: mỗi sản phẩm nằm ở percentile nào so với doanh thu trung bình của các sản phẩm khác.

**Câu hỏi bắt buộc:**
- Giải thích khác biệt `ROW_NUMBER` vs `RANK` vs `DENSE_RANK` bằng ví dụ số liệu cụ thể.
- Vì sao `LAST_VALUE` mặc định trả về **không phải** giá trị cuối cùng? Sửa thế nào?
- Vì sao "top 1 mỗi nhóm" hay dùng `ROW_NUMBER` + `WHERE rn = 1` hơn `MAX(...) OVER (PARTITION BY ...)`? Khi nào cách nào **sai**?

---

## S4 — Index, execution plan & truy vấn chậm (độ khó: ★★★)

**Yêu cầu:**
1. Với truy vấn này, hãy **thiết kế index**:
```sql
SELECT id, customer_id, amount
FROM sales
WHERE customer_id = ? AND sold_at BETWEEN ? AND ? AND amount > ?
ORDER BY sold_at DESC
LIMIT 50;
```
   - Đề xuất index tối ưu + **giải thích thứ tự cột** (dựa trên nguyên tắc Equality → Range → Order).
   - Index đó có **covering** không? Phân tích.
2. Tương tự với:
```sql
SELECT * FROM sales WHERE sold_at >= '2024-01-01' AND YEAR(sold_at) = 2024;
```
   → viết lại để dùng được index.
3. Cho 3 truy vấn mà **cố ý không dùng index** và giải thích tại sao (kể cả case "cột chọn lọc thấp nhưng index vẫn nên dùng").
4. **Viết `EXPLAIN` output** (giả lập) và chỉ ra cột nào báo hiệu vấn đề (`Using filesort`, `Using temporary`, `type = ALL`).
5. Đề xuất **partitioning** (range partition theo tháng) cho bảng `sales` — khi nào đáng làm?

**Câu hỏi:**
- Index có làm chậm `INSERT` không? Bao nhiêu? Khi nào nên bỏ?
- "Cột có độ chọn lọc thấp thì không nên index" — hãy phản biện/đối chiếu với thực tế optimizer hiện đại (MySQL 8 dùng cost-based optimizer).
- Vi phạm nào khiến **implicit conversion** và mất index? Cho ví dụ cụ thể.

---

## S5 — Bài tổng hợp: "Phỏng vấn SQL" (độ khó: ★★★)

**Bài này giống bài thật trong phỏng vấn — không cho schema sẵn, bạn tự thiết kế.**

Yêu cầu: *Hệ thống đặt vé máy bay.* Viết:
1. Schema (ít nhất 4 bảng: `flights`, `passengers`, `bookings`, `tickets` hoặc `payments`) — chỉ rõ PK, FK, index đề xuất, và **kiểu dữ liệu đã chọn** (VARCHAR vs TEXT, DECIMAL vs INT).
2. Query: **doanh thu theo tháng** (chỉ tính booking đã thanh toán), kèm **% tăng trưởng** so với tháng trước.
3. Query: **tìm chuyến bay còn chỗ** cho tuyến + ngày, không bị bán quá số ghế.
4. Query: **top 5 khách hàng giá trị nhất** trong 12 tháng gần nhất, dùng window function.
5. Query: **chống double-booking** — ghế đã bán trong cùng chuyến bay. Và nói rõ: **làm sao đảm bảo tính đúng này khi 2 người đặt cùng lúc?** (trả lời về transaction + isolation + lock + unique constraint).

**Đánh giá:** trọng tâm là **tư duy thiết kế**, không phải cú pháp.

---

# PHẦN 4: Câu hỏi phỏng vấn SQL thường gặp (có "đáp án cần nói")

1. *"Viết query tìm 3 sản phẩm bán chạy nhất."* (có tie → dùng `RANK`/`DENSE_RANK`)
2. *"Truy vấn chậm, bạn làm gì?"* → check slow query log → `EXPLAIN` → index / viết lại query / giảm tải.
3. *"Index nhiều quá có sao không?"*
4. *"Khác biệt giữa `UNION` và `UNION ALL`?"* (`UNION` distinct + sort → tốn hơn; `UNION ALL` giữ nguyên, nhanh hơn)
5. *"So sánh `INNER JOIN` và `SUBQUERY`. Khi nào subquery tốt hơn?"*
6. *"Có 1 bảng 100 triệu dòng, query cần quét toàn bộ — làm sao?"* → partition, index, cache, materialized view, đổi kiến trúc (OLTP → OLAP / data warehouse).
7. *"Transaction isolation level nào bạn chọn cho hệ thống ngân hàng?"* → thường `SERIALIZABLE` cho số dư, hoặc `REPEATABLE READ` + `SELECT FOR UPDATE` cho chuyển tiền; nói rõ trade-off.
8. *"Soft delete vs hard delete?"*
9. *"Làm sao đảm bảo idempotency khi retry payment?"* → unique constraint trên `idempotency_key`.
10. *"Sharding vs partitioning vs replica?"*
