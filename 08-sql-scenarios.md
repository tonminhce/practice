# 08 — SQL theo kịch bản nghiệp vụ

> Bổ sung cho `02-sql.md` (lý thuyết) và `06-db-index-deep-dive.md` (index sâu).
> Ở đây SQL được luyện qua **bài toán có thật**, mỗi câu đều **kiểm chứng được** bằng data mẫu.

---

## ⚙️ Giả định & cách dùng

- **DB chính: PostgreSQL 14+** (cú pháp chuẩn, `INTERVAL`, `FILTER`, `DATEDIFF`). Nếu bạn dùng MySQL 8, chỉ cần đổi: `DATE_TRUNC('month', x)` → `DATE_FORMAT(x,'%Y-%m-01')`, `FILTER (WHERE ...)` → `SUM(CASE WHEN ...)`.
- **Cài nhanh:** Docker `docker run --name psql -e POSTGRES_PASSWORD=postgres -p 5432:5432 -d postgres:16` rồi `psql -h localhost -U postgres`.
- Mỗi bài 45–90 phút. Viết câu hỏi + đáp án vào `answers/SQx.sql`, **rồi chạy thật** để so với kết quả mong đợi.
- **Rubric:** SQL đúng & tách được bước 4 · xử lý edge case 2 · hiệu năng & index 2 · giải thích 1 · trả lời phỏng vấn 1.

> **Nguyên tắc:** viết **trước** khi chạy. Nếu bạn phải chạy để biết câu trả lời thì bạn chưa học được gì.

---

## SQ1 — Quản lý tồn kho đa kho ★★☆
`Chủ đề: JOIN · GROUP BY · HAVING · CASE · COALESCE`

**Bối cảnh:** Chuỗi cà phê có 3 kho (HN, HCM, Đà Nẵng), mỗi SKU tồn ở nhiều kho. Cần báo cáo tồn khả dụng (`on_hand - reserved`), cảnh báo sắp hết, tổng hợp theo danh mục, và tìm hàng sắp hết hạn.

**Schema + data:**
```sql
CREATE TABLE warehouses (
  id INT PRIMARY KEY,
  name VARCHAR(50) NOT NULL
);

CREATE TABLE products (
  sku VARCHAR(20) PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  category VARCHAR(50) NOT NULL,
  price DECIMAL(12,2) NOT NULL
);

CREATE TABLE stock (
  sku VARCHAR(20) NOT NULL REFERENCES products(sku),
  warehouse_id INT NOT NULL REFERENCES warehouses(id),
  on_hand INT NOT NULL DEFAULT 0,
  reserved INT NOT NULL DEFAULT 0,
  expiry_date DATE,
  PRIMARY KEY (sku, warehouse_id)
);

INSERT INTO warehouses VALUES (1,'Kho Hà Nội'), (2,'Kho HCM'), (3,'Kho Đà Nẵng');
INSERT INTO products VALUES
  ('CF-001','Cà phê rang xay','Đồ uống',25000),
  ('CF-002','Bánh mì đặc trưng','Đồ ăn',35000),
  ('CF-003','Trà tắc','Đồ uống',20000),
  ('CF-004','Bánh trứng cuộn','Đồ ăn',12000);
INSERT INTO stock VALUES
  ('CF-001',1,100,20,NULL),
  ('CF-001',2, 50, 0,NULL),
  ('CF-002',1, 30,10,'2026-12-01'),
  ('CF-002',3,  0, 0,NULL),
  ('CF-003',1, 15, 5,NULL);
```

**Yêu cầu (6 câu) + kết quả mong đợi:**

1. Tồn **khả dụng** của mỗi SKU ở mỗi kho, kèm tên kho; chỉ hiện kho **có tồn thực** (`on_hand > 0`).
   → *Đáp án mong đợi:* CF-001/HN 80 · CF-001/HCM 50 · CF-002/HN 20 · CF-003/HN 10.
2. SKU nào có tồn khả dụng **< 30** ở **bất kỳ kho nào** → SKU + danh sách kho bị cảnh báo.
   → *Đáp án:* CF-002 (HN, 20) · CF-003 (HN, 10).
3. Tổng tồn khả dụng theo **danh mục** (gồm cả danh mục không có hàng bán được → 0).
   → *Đáp án:* Đồ uống = 140 · Đồ ăn = 20.
4. Sản phẩm sắp hết hạn trong 30 ngày tới **vẫn còn tồn khả dụng** → SKU, kho, ngày hết hạn, tồn.
   → *Đáp án:* CF-002 / Kho Hà Nội / 2026-12-01 / 20. *(Chạy trong khoảng 30/11/2026 – 01/12/2026 để khớp.)*
5. Kho nào có **tổng tồn khả dụng lớn nhất** — dùng **window function** `RANK` để xử lý đồng hạng.
   → *Đáp án:* Kho Hà Nội = 110, HCM = 50, Đà Nẵng = 0.
6. Sản phẩm **chưa từng có** bản ghi tồn ở kho nào → dùng `NOT EXISTS` (và viết lại bằng `LEFT JOIN ... IS NULL`).
   → *Đáp án:* CF-004.

**Câu hỏi phỏng vấn kèm theo:**
1. Câu 6 nếu viết bằng `NOT IN (SELECT sku FROM stock)` thì có rủi ro gì? (Cột có NULL → luôn FALSE.)
2. Câu 3 dùng `JOIN` hay `LEFT JOIN`? Vì sao? Kết quả khác nhau thế nào?
3. Câu 5: `RANK` vs `DENSE_RANK` vs `ROW_NUMBER` — chọn cái nào cho "kho có tồn lớn nhất"? Nếu 2 kho bằng nhau thì bạn muốn trả cả 2 hay 1?
4. Câu 2: `HAVING SUM(...) < 30` khác `HAVING MIN(...) < 30` thế nào? (Tổng < 30 nghiêm ngặt hơn.)
5. Index nào nên tạo cho bảng `stock`? (`PRIMARY KEY (sku, warehouse_id)` đã cover; thêm index trên `expiry_date` cho câu 4.)

**Tiêu chí chấm:**
- Câu 1: dùng `on_hand - reserved` và **lọc `on_hand > 0` đúng chỗ** (không lọc nhầm `available > 0`).
- Câu 3: dùng `COALESCE` để danh mục không có hàng ra **0** chứ không bị mất dòng.
- Câu 6: dùng `NOT EXISTS` **hoặc** `LEFT JOIN ... IS NULL` và giải thích lựa chọn.
- Câu 5: có `RANK` + xử lý đồng hạng.
- Nêu index đề xuất.

---

## SQ2 — Sàn TMĐT: người bán, danh mục cây, đánh giá ★★★
`Chủ đề: self-join · WITH RECURSIVE · window function · anti-join`

**Bối cảnh:** Marketplace có nhiều seller, danh mục **phân cấp nhiều cấp** (Đồ gia dụng → Đồ bếp → Nồi chảo), sản phẩm có đánh giá và chỉ số bán hàng.

**Schema + data:**
```sql
CREATE TABLE categories (
  id INT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  parent_id INT REFERENCES categories(id)
);

CREATE TABLE sellers (
  id INT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  rating DECIMAL(3,2) NOT NULL DEFAULT 0,
  created_at DATE NOT NULL
);

CREATE TABLE products (
  id INT PRIMARY KEY,
  seller_id INT NOT NULL REFERENCES sellers(id),
  category_id INT NOT NULL REFERENCES categories(id),
  name VARCHAR(200) NOT NULL,
  price DECIMAL(14,2) NOT NULL,
  sold_count INT NOT NULL DEFAULT 0,
  status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'   -- ACTIVE | HIDDEN | BANNED
);

CREATE TABLE reviews (
  id INT PRIMARY KEY,
  product_id INT NOT NULL REFERENCES products(id),
  rating INT NOT NULL CHECK (rating BETWEEN 1 AND 5),
  comment TEXT,
  created_at DATE NOT NULL
);

INSERT INTO categories VALUES
  (1,'Đồ gia dụng',NULL),
  (2,'Đồ bếp',1),
  (3,'Nồi chảo',2),
  (4,'Thời trang',NULL),
  (5,'Giày dép',4);

INSERT INTO sellers VALUES
  (1,'Shop An', 4.5, '2024-01-01'),
  (2,'Shop Bình', 4.1, '2025-06-01'),
  (3,'Shop Chi', 3.8, '2026-03-01');

INSERT INTO products VALUES
  (1,1,3,'Chảo inox 28cm', 350000, 120, 'ACTIVE'),
  (2,1,3,'Nồi cơm điện', 890000, 40,  'ACTIVE'),
  (3,2,5,'Giày da nam', 1200000, 10, 'ACTIVE'),
  (4,2,1,'Bàn học gỗ', 1500000, 5,  'HIDDEN'),
  (5,3,5,'Giày nữ basic', 690000, 0,  'ACTIVE');

INSERT INTO reviews VALUES
  (1,1,5,'Tốt', '2026-01-05'),
  (2,1,4,'Ổn', '2026-02-05'),
  (3,2,3,'Tạm được','2026-01-20'),
  (4,3,5,'Ngon','2026-03-01');
```

**Yêu cầu (6 câu) + kết quả mong đợi:**

1. **Danh mục đầy đủ đường dẫn** của mỗi sản phẩm (VD: `Đồ gia dụng > Đồ bếp > Nồi chảo`) — dùng **`WITH RECURSIVE`**.
   → *Đáp án:* SP1 & SP2 → `Đồ gia dụng > Đồ bếp > Nồi chảo`; SP3 & SP5 → `Thời trang > Giày dép`; SP4 → `Đồ gia dụng`.
2. **Top 3 sản phẩm bán chạy nhất trong mỗi danh mục cấp 1** — dùng `PARTITION BY` + `ROW_NUMBER`.
3. **Điểm đánh giá trung bình** của mỗi sản phẩm (có đánh giá) — dùng `LEFT JOIN` để **giữ cả sản phẩm chưa có đánh giá** (SP5, SP4).
   → *Đáp án:* SP1 = 4.5 (2 đánh giá) · SP2 = 3 · SP3 = 5 · SP4 = NULL · SP5 = NULL.
4. **Seller có tổng `sold_count` lớn hơn 100** → tên seller + tổng; dùng `GROUP BY` + `HAVING`.
   → *Đáp án:* Shop An = 160.
5. **Sản phẩm `ACTIVE` chưa từng có đánh giá** (anti-join) — viết bằng `NOT EXISTS` **và** `LEFT JOIN ... IS NULL`.
   → *Đáp án:* SP5 (SP4 bị loại vì HIDDEN).
6. **Điểm đánh giá trung bình của seller** = trung bình của trung bình các sản phẩm (có cả sản phẩm chưa có đánh giá?) — hãy **tự chọn** cách tính và **giải thích** vì sao "trung bình của trung bình" có thể sai, rồi tính đúng bằng **weighted average** (theo số đánh giá).
   → *Đáp án đúng (weighted):* Shop An = (4.5*2 + 3*1)/3 = 4.0 · Shop Bình = 5.0 (1 đánh giá, 1 sản phẩm chưa có) · Shop Chi = NULL.
   > Nói rõ: nếu tính "trung bình của trung bình" (chỉ sản phẩm có đánh giá) → Shop An = 3.75 — **sai**.

**Câu hỏi phỏng vấn kèm theo:**
1. `WITH RECURSIVE` — cấu trúc query? Có cần `UNION ALL` hay `UNION`? Tại sao? (`UNION ALL` nhanh hơn; `UNION` chống cycle nhưng tốn.)
2. Dùng `ROW_NUMBER` cho câu 2 — nếu 2 sản phẩm có cùng `sold_count` thì có công bằng không? Sửa thế nào?
3. Câu 6: giải thích **vì sao trung bình của trung bình không đúng** (ví dụ: 1 sản phẩm 5 đánh giá trung bình 5.0 + 1 sản phẩm 1 đánh giá trung bình 1.0 → "trung bình của trung bình" = 3.0 nhưng weighted = (5*5 + 1*1)/6 = 4.33).
4. Câu 3: vì sao `LEFT JOIN` lại **đúng** hơn `INNER JOIN` ở đây? Điều gì xảy ra nếu dùng `INNER JOIN`?
5. Index đề xuất cho câu 1 và câu 4?

**Tiêu chí chấm:**
- CTE đệ quy **đúng**, tạo đường dẫn đầy đủ.
- Câu 3 giữ được sản phẩm **không có đánh giá** (NULL, không phải 0).
- Câu 6 tính **weighted average** đúng và giải thích lý do.
- Câu 2 dùng `PARTITION BY` đúng, có cân nhắc tie.
- Nêu index cho câu hỏi quan trọng.

---

## SQ3 — Bảng giá, coupon & flash sale ★★★
`Chủ đề: subquery lồng · CASE · EXISTS · điều kiện coupon`

**Bối cảnh:** Sàn bán vé máy bay + bán lẻ. Giá theo **bậc số lượng** (mua ≥ 5 giảm 10%, ≥ 10 giảm 15%), có **coupon** (mã giảm tiền cố định / giảm % / free ship), có giới hạn số lần dùng và thời hạn.

**Schema + data:**
```sql
CREATE TABLE price_tiers (
  product_id INT NOT NULL REFERENCES products(id),
  min_qty INT NOT NULL,
  unit_price DECIMAL(14,2) NOT NULL,
  PRIMARY KEY (product_id, min_qty)
);

CREATE TABLE coupons (
  code VARCHAR(30) PRIMARY KEY,
  type VARCHAR(20) NOT NULL,           -- FIXED | PERCENT | FREE_SHIP
  value NUMERIC(12,2),                  -- số tiền, hoặc % (PERCENT), NULL (FREE_SHIP)
  max_discount DECIMAL(14,2),          -- trần giảm tối đa (NULL = không giới hạn)
  min_order_amount DECIMAL(14,2) NOT NULL DEFAULT 0,
  starts_at DATE NOT NULL,
  ends_at DATE NOT NULL,
  usage_limit INT,                     -- NULL = không giới hạn
  used_count INT NOT NULL DEFAULT 0,
  active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE coupon_redemptions (
  id BIGSERIAL PRIMARY KEY,
  coupon_code VARCHAR(30) NOT NULL REFERENCES coupons(code),
  order_id INT NOT NULL,
  redeemed_at TIMESTAMP NOT NULL DEFAULT now()
);

-- giả sử products(id, name, base_price) đã có:
INSERT INTO products VALUES (1,'Vé máy bay HCM-HN', 1200000), (2,'Vé máy bay HCM-DN', 900000);

INSERT INTO price_tiers VALUES
  (1, 1, 1200000), (1, 5, 1080000), (1, 10, 1020000),
  (2, 1,  900000), (2, 5,  810000);

INSERT INTO coupons VALUES
  ('WELCOME10','PERCENT', 10,  100000, 500000,  '2026-01-01','2026-12-31', 1000, 12, TRUE),
  ('FIXED50K','FIXED',    50000, NULL, 300000,  '2026-01-01','2026-12-31', NULL, 300, TRUE),
  ('FREESHIP','FREE_SHIP',NULL, NULL, 0,       '2026-06-01','2026-06-30', NULL, 50,  TRUE),
  ('EXPIRED','PERCENT',   50,  NULL, 0,        '2026-01-01','2026-01-31', NULL, 10,  TRUE),
  ('OUTOFSTOCK','FIXED', 200000,NULL, 0,       '2026-01-01','2026-12-31', 100, 100, TRUE);
```

**Yêu cầu (6 câu) + kết quả mong đợi:**

1. **Đơn giá áp dụng** cho mỗi sản phẩm theo số lượng mua (dùng `min_qty` lớn nhất **≤** số lượng) — dùng **subquery** `MAX(min_qty)` hoặc window function `RANK`/`ROW_NUMBER`.
   → *Đáp án:* SP1 qty=1 → 1.200.000 · qty=5 → 1.080.000 · qty=10 → 1.020.000 · SP2 qty=3 → 900.000 · SP2 qty=6 → 810.000.
2. **Coupon nào **hợp lệ** cho đơn hàng** (thời hạn, còn hiệu lực, chưa vượt `usage_limit`, đơn đủ `min_order_amount`) — dùng `CASE WHEN EXISTS`.
3. **Tính giá cuối cùng** cho: SP1 × 6, coupon `WELCOME10` → áp dụng bậc giá 10 (1.080.000) → tổng 6.480.000 → giảm 10% = 648.000 nhưng **trần 100.000** → giảm 100.000 → **cuối 6.380.000**.
4. Trường hợp coupon `FIXED50K` với đơn **6.380.000** → giảm 50.000 (không vượt trần vì FIXED không có trần) → cuối 6.330.000.
5. **Danh sách coupon của 1 đơn** — viết query trả về mọi coupon **hợp lệ** kèm **số lần đã dùng / còn lại**.
6. **Tăng `used_count`** khi dùng coupon — trả lời bằng **transaction**: cần `SELECT ... FOR UPDATE` để tránh race (2 request dùng cùng coupon cùng lúc → vượt `usage_limit`).

**Câu hỏi phỏng vấn kèm theo:**
1. Vì sao câu 1 không dùng đơn giản `MAX(unit_price)`? (Bậc giá **giảm** theo số lượng → phải chọn đúng bậc, không phải giá cao nhất.)
2. Coupon `PERCENT` + `max_discount` → viết công thức `LEAST(value% * tổng, max_discount)`. Vì sao `LEAST` chứ không `MIN`? (Khác nhau ở NULL.)
3. Câu 6: vì sao `SELECT ... FOR UPDATE` lấy được? Nó khóa **dòng** hay **cột**? Cần index trên cột nào?
4. Vì sao `usage_limit` check + update phải **cùng 1 transaction**?
5. Coupon có `active = FALSE` → có nên dùng index trên `active` không? (Cột boolean → chọn lọc thấp → thường **không** index riêng.)
6. Nếu 2 người dùng cùng 1 coupon `usage_limit = 1` cùng lúc → thiết kế nào đảm bảo chỉ 1 người dùng? (Row lock + check lại trong lock; hoặc `UPDATE ... SET used_count = used_count+1 WHERE used_count < usage_limit RETURNING *` → **atomic update có điều kiện** — kỹ thuật rất hay hỏi.)

**Tiêu chí chấm:**
- Chọn đúng bậc giá (có xử lý trường hợp không có bậc nào khớp).
- Coupon: lọc đủ **4 điều kiện** (thời hạn, active, usage, min amount).
- Tính `%` + trần đúng, dùng `LEAST`.
- Câu 6 giải thích **race condition** và đưa ra cách chống cụ thể (`UPDATE ... WHERE` atomic hoặc `FOR UPDATE`).
- Nêu index: `coupons(code)` (PK), `coupon_redemptions(coupon_code)`, `price_tiers(product_id, min_qty)` (PK cover).

---

## SQ4 — Analytics: star schema, growth, cohort, RFM ★★★★
`Chủ đề: window function nâng cao · conditional aggregation · cohort`

**Bối cảnh:** Bộ phân tích cho chuỗi bán lẻ. Dữ liệu ở dạng **star schema**: 1 bảng fact + nhiều bảng dimension.

**Schema + data (rút gọn):**
```sql
CREATE TABLE dim_date (
  date_key DATE PRIMARY KEY,
  year INT NOT NULL, month INT NOT NULL, quarter INT NOT NULL, month_name VARCHAR(20) NOT NULL
);
CREATE TABLE dim_product (
  product_key INT PRIMARY KEY, sku VARCHAR(20) NOT NULL, category VARCHAR(50) NOT NULL, product_name VARCHAR(200) NOT NULL
);
CREATE TABLE dim_customer (
  customer_key INT PRIMARY KEY, customer_id VARCHAR(30) NOT NULL, city VARCHAR(50), signup_date DATE NOT NULL
);
CREATE TABLE fact_sales (
  id BIGSERIAL PRIMARY KEY,
  date_key DATE NOT NULL REFERENCES dim_date(date_key),
  product_key INT NOT NULL REFERENCES dim_product(product_key),
  customer_key INT NOT NULL REFERENCES dim_customer(customer_key),
  quantity INT NOT NULL,
  amount DECIMAL(14,2) NOT NULL,
  discount DECIMAL(14,2) NOT NULL DEFAULT 0
);

INSERT INTO dim_date VALUES
 ('2026-01-31',2026,1,1,'Tháng 1'),('2026-02-28',2026,2,1,'Tháng 2'),('2026-03-31',2026,3,1,'Tháng 3');
INSERT INTO dim_product VALUES
 (1,'CF-001','Đồ uống','Cà phê'),(2,'CF-002','Đồ ăn','Bánh mì'),(3,'CF-003','Đồ uống','Trà tắc');
INSERT INTO dim_customer VALUES
 (1,'C1','Hà Nội','2026-01-05'),(2,'C2','HCM','2026-01-20'),(3,'C3','Hà Nội','2026-02-10');
INSERT INTO fact_sales VALUES
 (1,'2026-01-31',1,1, 2, 50000, 0),
 (2,'2026-01-31',2,1, 1, 35000, 0),
 (3,'2026-02-28',1,2, 3, 75000, 5000),
 (4,'2026-02-28',3,2, 1, 20000, 0),
 (5,'2026-03-31',1,3, 4,100000,10000),
 (6,'2026-03-31',2,3, 1, 35000, 0);
```

**Yêu cầu (6 câu) + kết quả mong đợi:**

1. **Doanh thu theo tháng** (net = amount − discount) + **% tăng trưởng** so với tháng trước (dùng `LAG`) + làm tròn 2 chữ số.
   → *Đáp án:* T1 = 85.000 (0%) · T2 = 90.000 (5.88%) · T3 = 125.000 (38.89%).
2. **Doanh thu theo tháng × danh mục** (`GROUP BY` 2 chiều) + **pivot** sang dạng cột theo danh mục (dùng `MAX(...) FILTER (WHERE ...)` hoặc `CASE`).
   → *Đáp án pivot:* T1: Đồ uống 50.000, Đồ ăn 35.000 · T2: Đồ uống 75.000, Đồ ăn 0 · T3: Đồ uống 100.000, Đồ ăn 35.000.
3. **Cohort retention**: nhóm khách theo **tháng đăng ký**, tính % khách còn mua hàng ở tháng thứ 1, 2, 3.
   → *Đáp án:* Cohort 2026-01 (C1, C2): T1 = 2/2 = 100% · T2 = 1/2 = 50% · T3 = 1/2 = 50%. Cohort 2026-02 (C3): T2 = 1/1 = 100% · T3 = 1/1 = 100%.
4. **RFM scoring**: tính `Recency` (ngày mua gần nhất), `Frequency` (số lần mua), `Monetary` (tổng chi) → gán điểm 1-5 bằng `NTILE(5)` → phân khúc.
   → *Đáp án (nháp):* C1: R = T1 (tháng 1, xa nhất → điểm thấp), F = 2, M = 85.000. C3: R = T3 (gần nhất), F = 1, M = 135.000.
5. **Doanh thu theo sản phẩm** với **phần trăm đóng góp** (`SUM(...) OVER ()`) + **xếp hạng** (`RANK`).
   → *Đáp án:* CF-001 = 225.000 (60%) hạng 1 · CF-002 = 105.000 (28%) hạng 2 · CF-003 = 20.000 (5.4%) hạng 3.
6. **Pivot động** (số danh mục không cố định) — nêu cách làm và **giới hạn** (không có `PIVOT` chuẩn ở PG/MySQL → phải viết tay hoặc dùng `crosstab`/`json_object_agg`).

**Câu hỏi phỏng vấn kèm theo:**
1. Vì sao `LAG` thay vì `SELF JOIN` với bảng tháng trước? (Không cần bảng lịch, xử lý thiếu tháng tốt hơn.)
2. `% tăng trưởng` khi tháng trước = 0 → chia cho 0 → làm gì? (`NULLIF(doanh_thu_truoc, 0)` → `NULL`.)
3. Cohort: khách đăng ký tháng 2026-01 nhưng **chưa mua gì** → có tính vào mẫu số không? (Có — cohort là khách **đăng ký**, không phải khách mua. Nói rõ quy ước.)
4. `NTILE(5)` vs `PERCENT_RANK()` — khác nhau thế nào khi có nhiều giá trị bằng nhau? (`NTILE` chia **số lượng** dòng → nhóm có thể lệch nhau; `PERCENT_RANK` tính theo **thứ hạng** → đồng hạng có cùng điểm.)
5. Star schema khác 3NF ở chỗ nào? Đánh đổi gì? (Truy vấn nhanh hơn, nhưng **dữ liệu trùng lặp** + phải có ETL đồng bộ.)
6. Fact table 100 triệu dòng → báo cáo này chạy mất bao lâu? Những gì nên tối ưu? (Partition theo tháng, materialized view, index trên `date_key`, pre-aggregate.)

**Tiêu chí chấm:**
- Câu 1: dùng `LAG` **đúng** (PARTITION BY nếu cần), xử lý chia 0.
- Câu 2: pivot bằng `FILTER`/`CASE` cho ra đúng ma trận.
- Câu 3: cohort tính **đúng** từng chỉ số tháng (dùng `COUNT(DISTINCT customer_key)`).
- Câu 4: `NTILE`/`PERCENT_RANK` dùng đúng và giải thích khác biệt.
- Nêu được index + partition cho bảng fact.

---

## SQ5 — Event tracking & phân tích phễu ★★★
`Chủ đề: window function · self-join · funnel · dedupe`

**Bối cảnh:** App theo dõi hành vi người dùng: `view_product`, `add_to_cart`, `begin_checkout`, `purchase`, `exit`. Cần: đếm phiên, xây phễu chuyển đổi, và tìm sản phẩm bị **xem nhiều nhưng không mua**.

**Schema + data:**
```sql
CREATE TABLE events (
  id BIGSERIAL PRIMARY KEY,
  user_id VARCHAR(30) NOT NULL,
  session_id VARCHAR(40) NOT NULL,
  event_name VARCHAR(40) NOT NULL,
  product_id INT,
  occurred_at TIMESTAMP NOT NULL
);

INSERT INTO events VALUES
 (1,'U1','S1','view_product',   10,'2026-01-01 10:00:00'),
 (2,'U1','S1','add_to_cart',     10,'2026-01-01 10:01:00'),
 (3,'U1','S1','purchase',        10,'2026-01-01 10:05:00'),
 (4,'U1','S2','view_product',    20,'2026-01-01 14:00:00'),
 (5,'U1','S2','add_to_cart',     20,'2026-01-01 14:02:00'),
 (6,'U1','S2','exit',            20,'2026-01-01 14:10:00'),
 (7,'U2','S3','view_product',    10,'2026-01-02 09:00:00'),
 (8,'U2','S3','begin_checkout',  10,'2026-01-02 09:01:00'),
 (9,'U2','S3','exit',            10,'2026-01-02 09:20:00'),
 (10,'U3','S4','view_product',   30,'2026-01-03 11:00:00'),
 (11,'U3','S4','view_product',   30,'2026-01-03 11:05:00'),  -- xem lại cùng SP
 (12,'U3','S4','purchase',       30,'2026-01-03 11:30:00');
```

**Yêu cầu (6 câu) + kết quả mong đợi:**

1. **Số phiên & số event** theo `user_id` → *Đáp án:* U1: 2 phiên / 6 event · U2: 1 / 3 · U3: 1 / 3.
2. **Thời lượng phiên** (event cuối − event đầu) → dùng `FIRST_VALUE`/`LAST_VALUE` window function.
   → *Đáp án:* S1 = 5 phút · S2 = 10 phút · S3 = 20 phút · S4 = 30 phút.
3. **Phễu chuyển đổi** theo phiên: đã `view_product` → `add_to_cart` → `begin_checkout` → `purchase`, tính **số phiên** đạt từng bước + **tỷ lệ** so với bước đầu.
   → *Đáp án:* view 4 phiên (100%) · cart 2 (50%) · checkout 1 (25%) · purchase 2 (50%) ⚠️ *purchase > checkout là bất thường — nhận ra và giải thích: U1/S1 purchase mà không có begin_checkout (checkout không được track). Đây là insight quan trọng.*
4. **Sản phẩm bị xem nhiều nhưng không mua**: số lượt xem (distinct session) vs số lượt mua → tính **tỷ lệ bỏ giỏ**.
   → *Đáp án:* SP10: 2 phiên xem (S1, S3) · 1 phiên mua → bỏ 50% · SP20: 1 xem, 0 mua → bỏ 100% · SP30: 1 xem, 1 mua → 0%.
5. **Dedupe**: đếm event `view_product` **mỗi phiên 1 lần** cho mỗi sản phẩm (U3 xem SP30 2 lần trong S4).
   → *Đáp án:* SP30 ở S4 = 1 (thay vì 2).
6. **Event theo giờ trong ngày** → dùng `EXTRACT(HOUR FROM occurred_at)` + `GROUP BY` + biểu đồ giờ cao điểm.

**Câu hỏi phỏng vấn kèm theo:**
1. Câu 2: vì sao `LAST_VALUE` cần `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`?
2. Câu 3: làm sao định nghĩa "đạt bước" (một phiên có `view_product` rồi `add_to_cart` ở **bất kỳ thời điểm nào** trong phiên, hay phải **đúng thứ tự**)? Nêu 2 cách implement.
3. Câu 4: tại sao dùng `COUNT(DISTINCT session_id)` chứ không `COUNT(*)`? (1 phiên có thể xem nhiều lần.)
4. Bảng `events` 500 triệu dòng → index? Partition theo tháng? Có cần **materialized view** cho báo cáo phễu?
5. Vì sao sự kiện `purchase` ở S1 xuất hiện **không có `begin_checkout`**? Đây là lỗi **tracking** hay lỗi **dữ liệu**? Phát hiện kiểu lỗi này bằng truy vấn nào?
6. Dữ liệu event thường **ghi append-only** → dùng `BIGSERIAL` + partition theo ngày/tháng, cắt bằng `DROP PARTITION` thay vì `DELETE`.

**Tiêu chí chấm:**
- Câu 2: dùng window function đúng, ra đúng thời lượng.
- Câu 3: phễu tính đúng + **nhận ra** hiện tượng `purchase > checkout` và giải thích.
- Câu 4: dùng `COUNT(DISTINCT ...)` đúng.
- Câu 5: dedupe đúng.
- Câu 6: index + partition + materialized view có lý do.

---

## SQ6 — Transaction & concurrency ở tầng DB ★★★★
`Chủ đề: transaction · isolation · locking · idempotency`

**Bối cảnh:** Ví điện tử. Ba tình huống kinh điển: chuyển tiền, **bán hàng flash sale** (quá số lượng), và **retry** do mất mạng (giao dịch chạy 2 lần).

**Schema + data:**
```sql
CREATE TABLE wallets (
  id INT PRIMARY KEY,
  user_id INT NOT NULL,
  balance DECIMAL(16,2) NOT NULL CHECK (balance >= 0),
  version INT NOT NULL DEFAULT 0
);
CREATE TABLE ledger (
  id BIGSERIAL PRIMARY KEY,
  wallet_id INT NOT NULL REFERENCES wallets(id),
  amount DECIMAL(16,2) NOT NULL,
  ref VARCHAR(50),
  created_at TIMESTAMP NOT NULL DEFAULT now()
);
CREATE TABLE flash_sale_stock (
  sku VARCHAR(20) PRIMARY KEY, total_qty INT NOT NULL, sold_qty INT NOT NULL DEFAULT 0
);
CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  user_id INT NOT NULL, sku VARCHAR(20) NOT NULL, qty INT NOT NULL,
  total DECIMAL(16,2) NOT NULL,
  idempotency_key VARCHAR(64) UNIQUE,     -- chống retry trùng
  created_at TIMESTAMP NOT NULL DEFAULT now()
);

INSERT INTO wallets VALUES (1,1, 1000000.00, 0), (2,2, 500000.00, 0);
INSERT INTO flash_sale_stock VALUES ('CF-001', 10, 0);
```

**Yêu cầu (6 câu):**

1. **Chuyển tiền** an toàn từ ví 1 → ví 2 số tiền 200.000: viết transaction đúng thứ tự, giải thích **vì sao phải `FOR UPDATE`** và **vì sao phải `SELECT` theo đúng thứ tự** (tránh deadlock).
2. Chứng minh **race condition "lost update"** nếu không dùng lock: 2 transaction cùng rút 600.000 từ ví 1 (số dư 1.000.000) → kết quả sai. Viết lại query có điều kiện **atomic**: `UPDATE wallets SET balance = balance - ? WHERE id = ? AND balance >= ?` → giải thích vì sao câu này **an toàn hơn** cả `FOR UPDATE`.
3. **Flash sale**: 100 request mua 10 món → viết câu `UPDATE` **atomic có điều kiện** để **không bao giờ** bán quá số lượng, kèm `RETURNING` để biết có thành công không.
4. **Idempotency**: client retry do timeout → `UNIQUE(idempotency_key)` trên `orders`. Giải thích cách dùng nó để trả lại **kết quả cũ** thay vì tạo order mới.
5. **Isolation level**: chọn level cho từng tình huống (chuyển tiền, flash sale, báo cáo) và giải thích trade-off.
6. **Deadlock**: viết 2 transaction chuyển tiền ngược chiều → giải thích cách phát hiện (`pg_stat_activity`, `pg_locks`, log `deadlock detected`) và cách **retry**.

**Câu hỏi phỏng vấn kèm theo:**
1. Vì sao **không** gọi HTTP service (gửi thông báo, gọi API vận chuyển) **bên trong** transaction? (Giữ lock lâu → giảm throughput, tăng deadlock, và side-effect không rollback được.)
2. `FOR UPDATE` + `SKIP LOCKED` dùng cho bài toán nào? (Hàng đợi job / xử lý hàng đợi song song nhiều worker.)
3. Vì sao `UPDATE ... WHERE balance >= ?` atomic **tốt hơn** `SELECT ... FOR UPDATE`? (Ít lock hơn, không cần giữ transaction dài, không deadlock dễ xảy ra.) Nhưng nó **không** giải quyết được mọi bài toán — khi nào?
4. `CHECK (balance >= 0)` ở tầng DB — tại sao vẫn cần check ở tầng app? (DB là lưới an toàn cuối; app cần message lỗi thân thiện.)
5. Idempotency key do client tạo hay server? (Client tạo, trước khi gọi → gửi lại **cùng key** khi retry.)
6. Vì sao `isolation = SERIALIZABLE` không dùng mặc định? (Giảm đồng thời, tăng deadlock/serialization failure.)

**Tiêu chí chấm:**
- Câu 1: đúng thứ tự khóa (theo `id` tăng dần), giải thích deadlock.
- Câu 3: `UPDATE ... WHERE sold_qty < total_qty` **atomic**, có `RETURNING`.
- Câu 4: giải thích cơ chế `INSERT ... ON CONFLICT DO NOTHING` rồi `SELECT` → trả kết quả cũ.
- Câu 5: chọn isolation có lý do + nêu trade-off.
- Câu 6: biết cách phát hiện & retry có backoff.

---

## SQ7 — Truy vấn chậm & tối ưu ★★★
`Chủ đề: EXPLAIN · index · viết lại query`

**Cho trước schema (1 triệu dòng):**
```sql
CREATE TABLE customers (
  id INT PRIMARY KEY, email VARCHAR(120) NOT NULL, name VARCHAR(100),
  tier VARCHAR(20) NOT NULL, city VARCHAR(50), created_at TIMESTAMP NOT NULL
);
CREATE TABLE orders (
  id BIGSERIAL PRIMARY KEY,
  customer_id INT NOT NULL,
  code VARCHAR(32) NOT NULL,
  channel VARCHAR(20) NOT NULL,        -- WEB | APP | POS | PARTNER
  status VARCHAR(20) NOT NULL,
  total_amount DECIMAL(14,2) NOT NULL,
  note VARCHAR(500),
  created_at TIMESTAMP NOT NULL
);
```

**5 query có lỗi cố ý — hãy tìm & sửa:**

| # | Query | Lỗi cố ý |
|---|---|---|
| 1 | `SELECT * FROM orders WHERE EXTRACT(YEAR FROM created_at) = 2026;` | hàm bao quanh cột |
| 2 | `SELECT * FROM orders WHERE customer_id = '1001';` | implicit type conversion (`customer_id` INT vs literal string) |
| 3 | `SELECT * FROM orders WHERE note LIKE '%giao hàng%';` | leading wildcard |
| 4 | `SELECT o.*, c.name FROM orders o JOIN customers c ON o.customer_id = c.id WHERE o.status = 'PAID';` | thiếu index trên `customer_id` (FK) |
| 5 | `SELECT * FROM orders WHERE channel = 'APP' ORDER BY total_amount DESC LIMIT 20;` | `ORDER BY` không khớp index → filesort |

**Yêu cầu với mỗi query:**
1. Giải thích **vì sao chậm** (chỉ ra bằng chứng từ `EXPLAIN`).
2. Viết lại query + `CREATE INDEX` tối ưu.
3. `EXPLAIN` trước/sau → so sánh `type`, `key`, `rows`, `Extra`.
4. **Đo thời gian thực tế** (`EXPLAIN ANALYZE`).
5. Nêu **đánh đổi** của index mới (chi phí ghi, dung lượng).

**Câu hỏi phỏng vấn kèm theo:**
1. Query 2: viết lại bằng **cả 2** cách (ép kiểu literal vs ép kiểu cột) → cách nào **đúng** và tại sao? (Ép cột có thể làm **hỏng index** nếu cột có index! → phải ép **literal**.)
2. Query 3: giải pháp thay thế cho full-text search trong PostgreSQL? (`tsvector` + GIN index, hoặc Elasticsearch.)
3. Query 5: index nào khớp cả filter lẫn sort? (`(channel, total_amount DESC)`) — và vì sao `ORDER BY ... LIMIT` rất hữu ích với index (đọc **dừng** ở 20 dòng).
4. Sau khi thêm 4 index, câu `INSERT` chậm hơn bao nhiêu? Cách đo? (Đo throughput trước/sau.)
5. Nếu `orders` đạt 200 triệu dòng → partition theo tháng + archive bảng cũ.

**Tiêu chí chấm:**
- Tìm đúng **5 lỗi** và giải thích cơ chế.
- Query viết lại **tương đương về ngữ nghĩa** (chú ý: `EXTRACT(YEAR FROM NULL)` vs range → **NULL xử lý khác nhau**!).
- `EXPLAIN` trước/sau có bằng chứng thật.
- Nêu đánh đổi của index.

---

## SQ8 — Bài tổng hợp: thiết kế hệ thống ★★★★

**Bối cảnh:** *Nền tảng giao đồ ăn nhiều nhà hàng.* Bạn được giao thiết kế DB từ đầu.

**Yêu cầu (7 phần):**

1. **Schema** (ít nhất 7 bảng): người dùng, nhà hàng, món ăn, đơn hàng, chi tiết đơn, đặt bàn, đánh giá, khuyến mãi, thanh toán. Với mỗi bảng: PK, FK, kiểu dữ liệu **đã chọn và lý do** (VD: `DECIMAL` vs `INT` cho tiền, `VARCHAR` vs `TEXT`, `TIMESTAMPTZ` vs `TIMESTAMP`).
2. **Index đề xuất** cho từng bảng + giải thích bằng **query cụ thể** sẽ dùng index đó.
3. **5 query nghiệp vụ thật** (kèm kết quả mong đợi):
   - Top 10 nhà hàng theo doanh thu tháng này.
   - Tìm món ăn được đặt nhiều nhất theo quận (có **search theo vị trí**: dùng `earthdistance`/`PostGIS` hoặc giả lập bằng khoảng cách Manhattan).
   - Thống kê đơn hủy theo lý do.
   - Doanh thu theo giờ trong ngày (heatmap).
   - Khách hàng "chưa quay lại trong 60 ngày" → gửi chiến dịch winback.
4. **Truy vấn chậm** tưởng tượng trong hệ thống này → phân tích & tối ưu.
5. **2 câu hỏi về khả năng mở rộng**: khi 1 triệu đơn/ngày thì DB cần gì? (partition, read replica, sharding, caching, materialized view.)
6. **Tính nhất quán**: quy trình đặt bàn + thanh toán — ở đâu cần transaction, ở đâu không?
7. **Bảo mật**: dữ liệu PII (số điện thoại, địa chỉ) → mã hoá? mask? ai được quyền xem?

**Câu hỏi phỏng vấn kèm theo:**
1. Vì sao chọn `TIMESTAMPTZ` thay vì `TIMESTAMP`? (Luôn lưu UTC + hiển thị theo múi giờ → không nhập nhằng.)
2. Soft delete vs hard delete — chọn gì cho bảng `orders`? (Soft delete + lý do + index.)
3. `money` lưu `DECIMAL(14,2)` — còn phí vận chuyển, phí dịch vụ, hoa hồng? Có cần bảng riêng cho **dòng tiền**? (Bảng `payment_transactions` tách khỏi `orders` → đối soát dễ.)
4. Nếu cần **lịch sử thay đổi trạng thái đơn hàng** → bảng riêng `order_status_history` — viết query "thời gian ở mỗi trạng thái".
5. Multi-tenant (chuỗi nhiều thương hiệu giao đồ ăn)? Thêm `tenant_id` vào mọi bảng + index `(tenant_id, ...)`.

**Tiêu chí chấm:**
- Schema **hợp lý, chuẩn hoá vừa đủ**, giải thích được lựa chọn kiểu dữ liệu.
- Index đi kèm **query cụ thể** (không index "cho có").
- 5 query đúng ngữ nghĩa, có kết quả mong đợi.
- Trả lời được câu mở rộng + nhất quán + bảo mật.
- Nói rõ **trade-off** của denormalization (nếu có).

---

# PHẦN 2: CHECKLIST TỰ ĐÁNH GIÁ (15 câu)

1. `LEFT JOIN` + `WHERE` khác `ON` thế nào? Cho ví dụ.
2. `COUNT(*)`, `COUNT(col)`, `COUNT(DISTINCT col)` khác nhau ra sao?
3. `WHERE` vs `GROUP BY` vs `HAVING` — thứ tự thực thi?
4. `ROW_NUMBER` vs `RANK` vs `DENSE_RANK` — cho ví dụ số liệu.
5. `NOT IN` nguy hiểm khi nào?
6. `WITH RECURSIVE` giải quyết bài toán nào? Cấu trúc?
7. Index composite: thứ tự cột theo quy tắc nào? Ví dụ.
8. Vì sao `WHERE YEAR(col) = 2026` mất index? Sửa thế nào?
9. `LIMIT 1000000, 20` chậm vì sao? Cách phân trang tốt hơn?
10. MVCC là gì? `READ COMMITTED` vs `REPEATABLE READ` khác nhau ở đâu?
11. Gap lock chống được gì? `FOR UPDATE` không có index thì sao?
12. Deadlock ở DB: InnoDB/PG xử lý thế nào, app phải làm gì?
13. `ORDER BY` + index: khi nào có `Using filesort`? Cách tránh?
14. Index composite nào phục vụ cả `WHERE` lẫn `ORDER BY`? Ví dụ.
15. N+1 query là gì? 3 cách fix trong JPA?

---

# PHẦN 3: CHEAT SHEET

```sql
-- EXPLAIN
EXPLAIN SELECT ...;
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT ...;   -- PostgreSQL
EXPLAIN ANALYZE SELECT ...;                             -- MySQL 8.0.18+

-- Postgres: top query theo thời gian (cần pg_stat_statements)
SELECT query, calls, mean_exec_time, total_exec_time
FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 20;

-- Postgres: index chưa dùng / chưa có index
SELECT relname, indexrelname, idx_scan FROM pg_stat_user_indexes WHERE idx_scan = 0;
SELECT tablename, indexname FROM pg_indexes WHERE schemaname='public';

-- MySQL: index chưa dùng
SELECT object_schema, object_name, index_name FROM performance_schema.table_io_waits_summary_by_index_usage
WHERE index_name IS NOT NULL AND count_star = 0;

-- Tìm query chậm trong log
SELECT * FROM postgres.slow_log ORDER BY start_time DESC LIMIT 20;
```
