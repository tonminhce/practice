# 04 — Mock Interview

---

## 0. Dàn hình một buổi phỏng vấn Middle (60 phút)

| Thời gian | Nội dung |
|---|---|
| 0–5' | **Intro**: giới thiệu bản thân, dự án gần nhất (STAR) |
| 5–20' | **Lý thuyết** (nhà tuyển dụng hỏi 4–6 câu) |
| 20–50' | **Code tay** (1–2 bài, bạn viết trên giấy/whiteboard) |
| 50–60' | **Câu hỏi ngược lại** + tổng kết |

> Đây là mô hình phổ biến ở VN (FPT, Viettel, Vinsoft, các công ty product). Với JD ghi "SQL + Java core + multithreading" thì **code tay là phần quyết định**.

---

## 1. Kịch bản code tay chuẩn bị sẵn (chọn 1, không báo trước)

### Bài MOCK-1 — "Tính tổng theo nhóm" (SQL + Java)
> Cho bảng `orders(id, user_id, product, amount, created_at)`.
> 1. Viết SQL lấy doanh thu theo `product`, chỉ tính `amount > 0`, sắp xếp giảm dẫn.
> 2. Viết SQL lấy **top 3 sản phẩm theo doanh thu mỗi tháng** (window function).
> 3. Chuyển sang Java: cho 1 list `Order` trong memory, viết hàm trả về `Map<String, BigDecimal>` tổng theo product.
> 4. Viết hàm trả về `Map<YearMonth, List<String>>` top-3 sản phẩm mỗi tháng — **không dùng thư viện sort** phải tự nghĩ.

### Bài MOCK-2 — "Bộ đếm đồng thời" (Concurrency + Java core)
> 1. Implement `SafeCounter` dùng `AtomicInteger` — giải thích tại sao `volatile int` không đủ.
> 2. 10 thread × 100.000 lần increment → kết quả? Viết test.
> 3. Viết `ThreadPoolExecutor` với 5 thread, queue 100, `CallerRunsPolicy` — giải thích từng tham số.
> 4. "Nếu queue đầy và tất cả thread đều bận, điều gì xảy ra?" → trả lời 4 policy.

### Bài MOCK-3 — "LRU Cache" (Java core + Design)
> 1. Implement LRU cache O(1) — không dùng `LinkedHashMap`.
> 2. Vẽ cấu trúc class trên giấy trước khi code.
> 3. Thread-safe thì làm thế nào? → `ConcurrentHashMap` + `ReadWriteLock`.
> 4. "Với 10.000 request/giây và 95% hit rate, bạn thiết kế khác gì?" (Caffeine, cache 2 tầng, TTL)

### Bài MOCK-4 — "Xử lý dữ liệu dòng" (Java core + Functional)
> Cho 1 file log 1 triệu dòng: `timestamp level message`.
> 1. Đếm số lỗi theo level (Stream).
> 2. Tìm 10 message phát sinh nhiều nhất (top-K) — **không dùng `sort` toàn bộ** (dùng `PriorityQueue` size 10).
> 3. "File 10GB, RAM 2GB — làm sao?" → streaming + external sort / `HashMap` thay vì giữ list.
> 4. "Nếu cần đếm theo từ khóa trong message, memory tăng thế nào?" → đánh đổi cardinality.

---

## 2. Bộ câu hỏi lý thuyết (chọn ngẫu nhiên 6)

### Java Core
1. `HashMap` hoạt động thế nào? Vì sao không thread-safe?
2. `==` vs `equals` vs `hashCode` — contract ra sao?
3. Vì sao `String` immutable? Lợi ích cụ thể?
4. `ArrayList` vs `LinkedList` — khi nào chọn cái nào? (Câu này không có "đáp án hay" — hãy trả lời **hiện đại**: gần như luôn dùng `ArrayList`)
5. Exception checked vs unchecked — khi nào dùng cái nào?
6. `Stream` và vòng lặp `for` — khi nào dùng cái nào?
7. Generics: type erasure ảnh hưởng gì?
8. JVM: heap vs stack? Khi nào `OutOfMemoryError`, khi nào `StackOverflowError`?
9. GC nào đang chạy? G1 vs ZGC?
10. `Optional` dùng sai chỗ nào?

### SQL
11. `INNER` vs `LEFT JOIN` — ví dụ thực tế khi nào dùng cái nào?
12. `GROUP BY` + `HAVING` vs subquery — khi nào cách nào?
13. Giải thích index composite và thứ tự cột.
14. Isolation level nào? MVCC hoạt động thế nào?
15. "Truy vấn chậm 5 giây, bạn debug thế nào?" (quy trình từng bước)
16. N+1 là gì?
17. Window function khác group by thế nào?
18. Deadlock ở tầng DB? Xử lý sao?

### Multithreading
19. `synchronized` vs `ReentrantLock`.
20. `volatile` đảm bảo gì, không đảm bảo gì?
21. Happens-before là gì?
22. Thread pool sizing thế nào?
23. `ConcurrentHashMap` khác `Hashtable` ra sao?
24. Deadlock: nguyên nhân + cách phòng.
25. `CompletableFuture` khác `Future`.
26. `ThreadLocal` + memory leak.
27. Virtual thread khác platform thread.

---

## 3. Câu hỏi hành vi / tình huống (rất phổ biến ở VN)

Chuẩn bị câu trả lời **STAR** (mỗi câu ~2 phút):

1. *"Kể một bug khó nhất bạn đã sửa."*
2. *"Kể một lần bạn phải tối ưu hiệu năng."* → **phải có số liệu**: trước/sau, cách đo, công cụ dùng.
3. *"Bạn đã làm việc với concurrency ở đâu?"*
4. *"Bạn cãi nhau với đồng nghiệp về technical gì? Bạn đã giải quyết thế nào?"*
5. *"Một lần bạn giao việc cho người mới."*
6. *"Bạn muốn làm gì trong 2–3 năm tới?"*
7. *"Câu hỏi của bạn cho chúng tôi là gì?"* → **luôn hỏi 2–3 câu**, ví dụ:
   - "Team đang dùng framework/library gì cho concurrency và caching?"
   - "Vòng code review và testing của team thế nào?"
   - "Hệ thống đang phục vụ bao nhiêu request/giây, DB là gì?"
   - "Điều gì là thách thức lớn nhất về mặt kỹ thuật của hệ thống hiện tại?"

---

## 4. Check-list ngày trước phỏng vấn

- [ ] Đọc lại JD → xác định tech stack (Spring Boot? MySQL? Kafka? Redis? Docker?)
- [ ] Chuẩn bị 3 câu chuyện STAR từ dự án thật của bạn (có số liệu)
- [ ] Cài sẵn: JDK 17/21, Maven, IntelliJ, Git, Docker
- [ ] Push code lên GitHub (1 repo "java-interview-playground" — dùng chính các bài tập này)
- [ ] Dùng `git log --oneline` để xem lại lịch sử commit
- [ ] Kiểm tra camera/mic, mạng (nếu online)
- [ ] Chuẩn bị câu hỏi ngược lại
- [ ] Trước 10 phút: uống nước, hít thở, nhớ — **đây là phỏng vấn 2 chiều, họ cũng đang cần người giỏi**

---

## 5. Sai lầm phổ biến cần tránh

| Sai lầm | Sửa |
|---|---|
| Im lặng khi không biết | "Em chưa dùng nhiều, nhưng theo em hiểu là ... em có thể suy luận từ ... , em sẽ đọc lại phần này" |
| Nói quá | Đừng nói "chưa từng gặp" cho thứ bạn biết — nói "ở dự án X em dùng ... ở quy mô ... " |
| Chỉ giải thích code, không nói **trade-off** | Luôn kèm "em chọn cách này vì ... , đánh đổi là ..." |
| Bỏ qua yêu cầu "viết bằng tay" | Làm đúng tinh thần: viết tay, nói rõ tên hàm/biến, giải thích từng dòng |
| Không hỏi lại khi đề bài mơ hồ | Hỏi 1 câu làm rõ yêu cầu → **được điểm** vì đây là kỹ năng nghề nghiệp |
| Chỉ nói "em sẽ dùng Stream API" | Nói rõ **vì sao** và **overhead** khi nào |
| Không chạy được code | Nếu viết tay, hãy **đọc lại code 1 lần** tìm lỗi trước khi nộp — interviewer cũng làm vậy |
