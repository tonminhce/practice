# Thư mục nộp bài

Đặt **code của bạn** vào đây. Quy ước tên file:

| Nhóm bài | Đặt file | Ghi chú |
|---|---|---|
| `C1`–`C6` (Java Core) | `C1.java` … `C6.java` | |
| `S1`–`S5` (SQL) | `S1.sql` … `S5.sql` | |
| `M1`–`M7` (Multithreading) | `M1.java` … `M7.java` | |
| `O1`–`O12` (OOP) | `O1.java` … `O12.java` | |
| `DB1`–`DB4` (DB/Index) | `DB1.sql` … `DB4.sql` | |
| `JC1`–`JC8` (Java Core tình huống) | `JC1.java` … `JC8.java` | |
| `SQ1`–`SQ8` (SQL tình huống) | `SQ1.sql` … `SQ8.sql` | |
| `CTS1`–`CTS8` (Concurrency tình huống) | `CTS1.java` … `CTS8.java` | |
| `RED1`–`RED8` (Redis) | `RED1.java` … `RED8.java` | Cần Redis chạy: `docker run -p 6379:6379 redis:8.10` |
| `KF1`–`KF7` (Kafka) | `KF1.java` … `KF7.java` | Cần Kafka KRaft: xem lệnh docker ở đầu `11-kafka-deep-dive.md` |

## Quy trình nộp

1. Copy nguyên văn code khung từ file `.md` vào file của bạn.
2. Điền implementation (KHÔNG dùng autocomplete).
3. Tự test bằng `javac` / `java` — bài concurrency phải chạy **≥ 100 vòng** với **≥ 10 thread**.
4. Gửi cho tôi theo mẫu:

   ```
   ### Bài: O1 — Cổng thanh toán MoMo/ZaloPay

   ```java
   // code của bạn
   ```

   **Tự đánh giá:** tôi nghĩ đã đúng OCP vì thêm VNPay không cần sửa code cũ, nhưng chưa chắc phần COD refund.
   **Câu hỏi của tôi:** COD không refund được thì xử lý thế nào?
   ```

## Compile nhanh

```bash
cd C:/temp/java-mid-interview/answers
javac O1.java && java O1
```

Chạy nhiều file cùng lúc: `javac *.java` — nhưng chạy từng bài một để dễ debug.

## Lưu ý

- **SQL**: file `08-sql-scenarios.md` dùng **PostgreSQL 14+**. Nếu bạn dùng MySQL 8, ghi chú chuyển đổi nằm ngay trong từng bài.
- **Concurrency**: nếu dùng virtual thread / `record` / `sealed` → cần **JDK 17+** (khuyến nghị JDK 21).
- Không xoá file bài cũ. Tôi sẽ chấm vào đúng file, dễ tra lại.
