# 11 — Apache Kafka: từ bản chất đến vận hành

> Bổ sung cho `01-java-core.md` · `02-sql.md` · `03-multithreading.md` — ở đây **không** lặp lại lý thuyết Java/SQL/MT.
> Ở đây Kafka được luyện **qua hệ thống thật**: sàn TMĐT, ngân hàng, food-delivery, logistics.
> Mục tiêu: hiểu **bản chất** để tự suy luận ra cấu hình — không học thuộc danh sách config.
>
> **Môi trường:** Kafka 4.x — **KRaft** (đã bỏ ZooKeeper hoàn toàn từ 4.0). Bản mới nhất **4.4.0 (22/10/2026)**; Apache chỉ hỗ trợ **3 minor release gần nhất**.
> **Chạy local (KRaft single-node):**
> ```bash
> docker run --name kafka -p 9092:9092 \
>   -e KAFKA_NODE_ID=1 \
>   -e KAFKA_PROCESS_ROLES=broker,controller \
>   -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093 \
>   -e KAFKA_LISTENERS=PLAINTEXT://:9092,CONTROLLER://:9093 \
>   -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
>   -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT \
>   -e KAFKA_INTER_BROKER_LISTENER_NAME=PLAINTEXT \
>   -e KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER \
>   -e KAFKA_LOG_DIRS=/tmp/kraft-combined-logs \
>   -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
>   -e KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1 \
>   -e KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1 \
>   -e KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS=0 \
>   apache/kafka:4.4.0
> ```
> ⚠️ **Vì sao phải set 3 biến `*_REPLICATION_FACTOR=1`?** Vì **internal topic** (`__consumer_offsets`, `__transaction_state`) mặc định RF=3, mà 1 broker không đủ 3 replica → broker **không tạo được** internal topic → consumer group báo `GROUP_COORDINATOR_NOT_AVAILABLE`. Đây là "bẫy số 1" của người mới chạy Kafka single-node — nhớ nguyên tắc: **internal topic cũng là topic, cũng cần đủ replica**.
> (Nếu không muốn truyền env nào cả, dùng `docker compose` chính thức của Kafka: `curl -O https://raw.githubusercontent.com/apache/kafka/trunk/docker/examples/docker-compose-files/single-node/plaintext/docker-compose.yml` rồi `docker compose up -d` — file đó đã đủ cấu hình KRaft single-node.)
> Code mẫu dùng **Kafka client thuần** (`org.apache.kafka.clients.*`) và **Spring Kafka** (`org.springframework.kafka.*`). Java 17+.
> Lưu code của bạn vào `answers/KFx.java`.

---

## PHẦN 0: CÁCH TRẢ LỜI CÂU HỎI KAFKA TRONG PHỎNG VẤN

### 0.1 Công thức 5 bước trả lời

Mọi câu hỏi Kafka đều xoay quanh 5 bước. Nếu bạn nhớ 5 bước này, bạn không bao giờ trả lời kiểu "em dùng Kafka cho realtime".

| Bước | Nội dung | Câu mở đầu nên nói (tiếng Việt) |
|---|---|---|
| **1. Mô hình** | Kafka là **append-only log** phân tán, không phải hàng đợi | *"Kafka về bản chất là một distributed commit log: mỗi partition là một chuỗi record append-only, consumer đọc bằng offset chứ không 'lấy ra khỏi hàng đợi'."* |
| **2. Bốn đảm bảo** | Durability / Ordering / Delivery / Throughput | *"Về đảm bảo: acks=all + min.insync.replicas=2 + idempotent producer → không mất, không trùng ở tầng broker. Ordering chỉ trong 1 partition. Delivery mặc định at-least-once."* |
| **3. Cơ chế** | Tại sao đạt được (ISR, PID+sequence, batch, rebalance) | *"Cơ chế: ISR chọn đủ số replica đồng bộ, producer idempotent gắn PID + sequence number để broker loại trùng, consumer group chia partition và rebalance khi thành viên thay đổi."* |
| **4. Trade-off** | Đánh đổi gì | *"Đánh đổi: acks=all tăng độ trễ (phải chờ đủ ISR), không có 'đọc là xoá' nên không phù hợp workload cần message biến mất, và lag tích tụ nếu consumer chậm."* |
| **5. Vận hành** | Nếu chạy production thì sao | *"Vận hành: đặt cấu hình retention theo nghiệp vụ, monitor lag + under-replicated partitions, có retry topic + DLQ, và dùng Schema Registry để chống breaking change."* |

> 💡 **Mẹo:** luôn mở đầu bằng **"Kafka là append-only log"** chứ **không** mở đầu bằng "Kafka là message queue". Nếu bạn gọi Kafka là "message queue", người phỏng vấn sẽ hỏi tiếp "queue khác Kafka ở chỗ nào?" — và bạn sẽ trả lời sai, vì queue xoá message khi đọc còn Kafka thì không.
> Trả lời ngắn gọn 1–2 phút rồi **dừng lại** để họ đào sâu. Đừng nói liên tục 10 phút.

### 0.2 Bảng "khi nào hỏi gì"

| Nhà tuyển dụng hỏi về… | Dấu hiệu câu hỏi | Bạn phải nói về… |
|---|---|---|
| **Đảm bảo dữ liệu** | "Không được mất message", "message trùng thì sao?", "crash broker mất data không?" | `acks`, ISR, `min.insync.replicas`, idempotence (PID + sequence), transactions, `unclean.leader.election.enable=false` |
| **Thứ tự (ordering)** | "Sự kiện A phải đến trước B", "có đảm bảo thứ tự không?" | Chỉ trong 1 partition; key → hash → partition; sticky partitioner; **không** đảm bảo ordering giữa partition/topic |
| **Scale** | "10 triệu message/ngày", "tăng throughput thế nào?", "consumer nhiều hơn partition thì sao?" | Partition = đơn vị parallelism; tăng partition (giới hạn throughput/lag/consumer); consumer dư → idle; batching + compression |
| **Lỗi & phục hồi** | "Consumer xử lý lỗi thì sao?", "poison message?", "rebalance xảy ra khi nào?" | Retry topic + backoff + DLQ; `max.poll.interval.ms`; eager vs cooperative; KIP-848; rebalance storm |
| **Vận hành** | "Lag cao thì xử lý?", "message mất ở đâu?", "topic bao lâu bị xoá?" | Lag = HW − committed offset; retention (time/size); `__consumer_offsets`; compaction; monitor |

### 0.3 "Câu hỏi đền" trong phỏng vấn Kafka (nếu gặp, hãy chuẩn bị trước)

| Câu hỏi | Trả lời 1 câu |
|---|---|
| "Kafka khác RabbitMQ thế nào?" | Kafka là **log có replay + retention + nhiều consumer độc lập**; RabbitMQ là **queue điểm-đến-điểm, message biến mất sau khi ack** |
| "Có dùng Kafka thay Redis Pub/Sub không?" | Redis Pub/Sub là **fire-and-forget, mất message khi subscriber offline**; Kafka là **durable log**, subscriber đọc lại từ offset |
| "Kafka đảm bảo exactly-once chứ?" | **Chỉ trong phạm vi Kafka** (read_process_write với transaction). Với DB ngoài → phải dùng Outbox + CDC |
| "Message order đảm bảo thế nào?" | Chỉ trong **cùng partition** → dùng **key** để gom; tăng partition = phá vỡ ordering nếu không cẩn thận |
| "Kafka có thay được DB không?" | Không. Kafka **không có index phức tạp, không có transaction xuyên topic, không query được** — dùng cho event streaming, không thay RDBMS |

---

## PHẦN 1: BẢN CHẤT

> Đây là phần quan trọng nhất của file. Mỗi mục trả lời 3 câu: **Nó là gì? · Vì sao thiết kế thế? · Đánh đổi gì / khi nào hỏng?**

### 1.1 Kafka thật sự là gì

**1) Nó là gì?**

Kafka là **hệ thống phân tán, append-only, có replication, đóng vai trò commit log bền vững** cho dòng sự kiện (event stream). Ba từ khóa:

- **append-only**: ghi thêm vào cuối, không sửa, không xoá giữa chừng.
- **partition**: mỗi topic chia thành N partition; **mỗi partition = đúng một append-only log**.
- **offset**: vị trí của một record trong partition (số nguyên tăng dần từ 0). **Offset KHÔNG phải id của message** — nó là "con trỏ đọc".

**2) Vì sao thiết kế thế?**

Lịch sử: Kafka ra đời từ hệ thống **LinkedIn** (2008–2010) để xử lý **pipeline log ở quy mô web**. Vấn đề gốc: hệ thống log truyền thống (Flume, Scribe) chỉ giữ message **vài giờ** và **không replay được**. Kafka chọn hướng ngược lại: **giữ lâu, giữ theo thứ tự, đọc lại được**.

Từ "append-only log" mà ra 4 đặc tính — không phải 4 tính năng được thêm vào, mà là **hệ quả tự nhiên**:

| Đặc tính muốn có | Nó suy ra từ bản chất log thế nào |
|---|---|
| Nhiều consumer độc lập cùng đọc 1 topic | Consumer giữ **offset riêng**, không "lấy-xoá" khỏi hàng đợi → group A và group B đọc cùng data mà không tranh nhau |
| **Replay** (đọc lại từ đầu) | Chỉ cần **set offset = 0** → tạo consumer group mới là chơi lại toàn bộ history |
| **Retention** tự nhiên | Log bản chất đã có "tuổi" và "kích thước" → xoá theo thời gian/size là hành vi mặc định của log, không phải tính năng gắn thêm |
| **Ordering** | Append vào 1 partition = 1 thứ tự duy nhất, không tranh chấp |
| Throughput cao | Ghi tuần tự, không random write, không cần index phức tạp → đọc/ghi đều là append |

**3) Đánh đổi gì / khi nào hỏng?**

> **Bản chất:** Kafka **không lưu "message"** mà lưu **một chuỗi record có thứ tự** trong partition. Message chỉ là một record có offset. Vì bản chất là log nên: (a) consumer đọc bằng offset chứ không bằng cách "lấy ra khỏi hàng đợi" → nhiều consumer độc lập cùng đọc; (b) muốn replay chỉ cần đổi offset về 0; (c) retention theo thời gian/size là bản chất của log, không phải tính năng gắn thêm; (d) append-only ghi tuần tự → không cần random write, phù hợp HDD/SSD và OS page cache.

| Đánh đổi | Hệ quả thực tế |
|---|---|
| Không có "lấy và xoá" | Message **vẫn nằm trong topic sau khi consumer đọc** → tốn disk; phải cấu hình retention; không phù hợp workload cần message biến mất ngay (ví dụ task queue ngắn hạn) |
| Độ trễ thấp hơn hàng đợi thuần | Phải đọc từ disk + replication → latency thường vài ms đến hàng chục ms, không phải sub-ms như Redis |
| Không có "message đã xử lý" | Consumer group chỉ biết "tôi đã commit đến offset N" — không có khái niệm message bị ack bởi consumer A rồi consumer B không thấy |
| Phụ thuộc **partition** | Tăng partition **không thu hẹp** được độ trễ; partition quá nhiều → metadata phình to, file handle nổ, rebalance nặng |

> ⚠️ **Bẫy cổ điển #1:** nói "Kafka là message queue" rồi nói "consumer nhận message và message bị xoá". Với Kafka, message **không bị xoá khi consumer đọc**. Nếu bạn nói vậy, người phỏng vấn sẽ hỏi "vậy topic bao lâu bị xoá?" — bạn không trả lời được.

**ASCII — mô hình producer/consumer group:**

```
        ┌──────────┐
        │ Producer │  send(key="KH01", value="Đặt vé")
        └────┬─────┘
             │  (key hash → partition = 2)
             ▼
   ┌───────────────── TOPIC "dat-ve" ─────────────────┐
   │  partition 0        partition 1       partition 2  │
   │  [0][1][2][3]...   [0][1][2]        [0][1][2][3]  │
   │        ▲                ▲                 ▲       │
   └────────┼────────────────┼─────────────────┼───────┘
            │                │                 │
      ┌─────┴─────┐   ┌──────┴──────┐   ┌──────┴──────┐
      │ Group A   │   │  Group A    │   │  Group A    │
      │ c1 (p0)   │   │  c2 (p1)    │   │  c3 (p2)    │
      └───────────┘   └─────────────┘   └─────────────┘
            └──────── 1 partition chỉ 1 consumer trong 1 group ────────┘

      ┌───────────┐
      │ Group B   │  ← consumer group KHÁC: đọc cùng topic từ offset 0
      │ b1 (p0,p1,p2)  → replay/rebuild state, audit, analytics
      └───────────┘
```

### 1.2 Bên trong broker: file system **là** log

**1) Nó là gì?**

Broker không có "database". Broker lưu topic thành **thư mục**, mỗi partition một thư mục, bên trong là chuỗi **segment file** + 1 **index file** + 1 **time index file**.

**2) Vì sao thiết kế thế?**

Đây là quyết định triết lý nhất của Kafka: **tách "log" (mô hình dữ liệu) khỏi "queue" (cơ chế vận hành)**.

- Log ở mức **partition**: đơn vị lưu trữ và đơn vị thứ tự.
- Kafka **không dùng database**. Nó dùng **file system + OS page cache**. Vì sao?
  - Append-only → ghi tuần tự → **không cần random write, không cần B+tree, không cần transaction log phức tạp** → đơn giản, rẻ, nhanh.
  - Dữ liệu nằm trong **page cache của OS** → đọc nóng gần như từ RAM. Broker không cần tự implement cache, không cần biết disk nhanh hay chậm.
  - **Không dùng `mmap`**: Kafka cố tình dùng `FileChannel.read/write` (có buffer riêng) thay vì `MappedByteBuffer`. Lý do: `mmap` buộc phải quản lý page cache, dễ sinh **page fault storm** khi đọc rải rác, và khó kiểm soát vòng đời file (xoá file khi đang được map). Kafka đánh đổi một chút syscall overhead để lấy sự đơn giản và an toàn khi roll segment.

**3) Đánh đổi gì / khi nào hỏng?**

| Đánh đổi | Khi nào hỏng |
|---|---|
| Phụ thuộc **page cache của OS** | Khi RAM không đủ cho cache → đọc từ disk → latency tăng vọt; broker "chết" vì `fsync` chậm |
| Ghi tuần tự, ghi trước — **không ghi ngay xuống đĩa** | Broker sập điện → mất dữ liệu chưa flush. Đây là lý do `acks=all` **không** đảm bảo "đã trên đĩa vật lý" — chỉ đảm bảo "đã trong ISR" |
| File system phải là **local disk** | Đặt `log.dirs` trên NFS/NAS → hiệu năng tệ, và nguy cơ mất dữ liệu khi NFS cache không đồng bộ |

**Cấu trúc thư mục:**

```
/var/lib/kafka/data/
└── dat-ve-0/                       ← topic-partition
    ├── 00000000000000000000.log     ← segment file: record thực (batch + records)
    ├── 00000000000000000000.index   ← sparse index: offset → vị trí byte trong .log
    ├── 00000000000000000000.timeindex
    ├── 00000000000000000032.log     ← segment tiếp theo (base offset = 32)
    ├── 00000000000000000032.index
    └── ...
```

**Cơ chế sparse index + binary search — đây là phần hay nhất của Kafka:**

```
 .log file:
 ┌──────────────────────────────────────────────────────────────┐
 │ batch(baseOffset=0, 12 records) │ batch(offset=12, 8 recs)  │ │ batch(offset=20, 9 recs) │
 └──────────────────────────────────────────────────────────────┘
   ↑ byte 0                              ↑ byte 1.2MB                ↑ byte 1.9MB

 .index file (sparse — chỉ giữ 1 entry cho mỗi batch đầu tiên của 1 "khối"):
 ┌──────────────┬──────────────┬──────────────┐
 │ offset=0  → 0│ offset=12 →1200│ offset=20→1900│
 └──────────────┴──────────────┴──────────────┘
        ↑ binary search: tìm offset 15 → nằm giữa 12 và 20
          → đọc .log từ byte 1200 → scan tối đa 700 byte → tìm record 15
```

> 💡 **Bản chất:** Kafka **không lưu offset của từng record**. Nó lưu "offset đầu tiên của batch" trong index. Đọc offset N → binary search index → biết vị trí byte gần đúng → scan trong batch. Vì batch thường nhỏ (16KB mặc định), chi phí scan là không đáng kể.
> **Đánh đổi:** index rất nhỏ (vài KB cho cả partition) → **metadata broker nhẹ**, nhưng đọc phải scan thêm 1 đoạn nhỏ. Chấp nhận được vì batch nhỏ.

**Segment, base offset, roll:**

| Khái niệm | Nghĩa là gì | Vì sao cần |
|---|---|---|
| **Segment file** | File chứa một đoạn log liên tục, tối đa `log.segment.bytes` (mặc định **1GB**) hoặc `log.roll.ms` | Xoá theo retention **theo file**, không theo record → không phải rewrite log |
| **Base offset** | Offset của record đầu tiên trong segment | Khi segment cũ bị xoá, consumer cũ có thể đang ở offset 5 → biết "offset 5 đã bị xoá" |
| **High Watermark (HW)** | Offset lớn nhất đã **replicate** tới tất cả replica trong ISR | Đây mới là "điểm an toàn": consumer **chỉ được** đọc tới HW, không đọc record chỉ có ở leader (nếu đọc được, leader chết là mất) |

**Về durability (fsync theo batch):**

Kafka ghi vào page cache OS, và **không** `fsync` từng record. Khi đủ điều kiện (batch đầy, `linger.ms` hết, hoặc flush theo `log.flush.interval.messages`), nó **ghi xuống đĩa theo batch**. Broker dùng `fsync` khi cần (ví dụ khi ISR thay đổi, hoặc theo chu kỳ `log.flush.interval.ms`).

> ⚠️ **Bẫy cổ điển #2:** nói "`acks=all` nghĩa là message đã nằm trên đĩa, không thể mất". **Sai.** `acks=all` = "đã ghi vào **tất cả** replica trong ISR". Nếu **cả 3 replica cùng mất điện** trước khi OS flush → mất data. `acks=all` bảo vệ bạn khỏi **một broker chết**, không bảo vệ khỏi **mất toàn bộ cụm**. Muốn mạnh hơn → tăng RF, dùng `min.insync.replicas`, cân nhắc thêm lớp WAL ngoài (ví dụ tiered storage / mirror).

### 1.3 Luồng Producer: từ `send()` đến khi message nằm trong log

**1) Nó là gì?**

`producer.send(record)` **không** gửi mạng ngay. Nó đưa record vào bộ đệm trong RAM của producer (`RecordAccumulator`), rồi **trả về `Future`**. Một thread riêng (`Sender` thread) gom các record theo partition, đóng gói thành **batch**, nén, và gửi tới broker.

**2) Vì sao thiết kế thế?**

Đây là **quyết định throughput vs latency** kinh điển: **batch + đợi một chút**.

- Gửi từng record → mỗi record 1 request → overhead mạng + round-trip → throughput thấp, latency cao.
- Gom batch → 1 request chứa N record → throughput cao gấp hàng chục lần, nhưng phải chờ `linger.ms` để gom đủ → latency tăng.

Kafka cho bạn **2 đòn bẩy** để cân:

| Đòn bẩy | Ý nghĩa | Tác dụng |
|---|---|---|
| `linger.ms` | Chờ tối đa bao lâu để gom batch — **mặc định `5` từ Kafka 4.0** (trước đó là `0`; đổi theo **KIP-1030**) | Tăng → throughput ↑, latency ↑ |
| `batch.size` | Dung lượng 1 batch (mặc định `16384` = 16KB) | Tăng → throughput ↑, memory ↑ |
| `buffer.memory` | Tổng RAM cho accumulator (mặc định 32MB) | Hết → `send()` bị **block** tới `max.block.ms` rồi ném `TimeoutException` |

> **Bản chất:** `send()` chỉ là **enqueue vào RAM**. Nếu app bị kill trước khi batch được gửi → message mất. Đây là lý do có `acks` và `retries`: chúng bảo vệ **sau khi** đã gửi đi, chứ không bảo vệ phía client.

**3) Đánh đổi gì / khi nào hỏng?**

- `send()` **không ném exception** khi thất bại — lỗi nằm trong `Future` (checked qua `get()` hoặc callback). ⚠️ **Bẫy cổ điển #3: quên `.get()` → im lặng mất message, không có log, không có cảnh báo.**
- `buffer.memory` đầy → `send()` **block** tới `max.block.ms` (mặc định 60s) → rồi `TimeoutException`. Block trong request thread là điều tệ: nó kéo theo cả luồng xử lý của bạn.
- Producer **không tự retry vô hạn** với `delivery.timeout.ms` (mặc định 120s) hết hạn → `TimeoutException`.

**Luồng chi tiết (7 bước):**

```
Producer.send(key, value)
   │
   ├─(1) Metadata cache: partition này có leader ở đâu? còn mới không?
   │       (metadata quá hạn → gọi Metadata API tới controller)
   │
   ├─(2) Partitioner chọn partition
   │       key != null → murmur2(key) % numPartitions
   │       key == null → Sticky Partitioner (KIP-480): gom vào 1 partition "dính"
   │                    cho tới khi batch đủ đầy → đổi partition → giảm hot partition
   │
   ├─(3) Ghi vào RecordAccumulator (RAM, theo partition → deque của batch)
   │       gộp vào batch đang mở nếu còn chỗ → nếu đủ → đóng batch, tạo batch mới
   │       ghi record xuống buffer → dùng buffer của producer làm "scratch"
   │
   ├─(4) Sender thread quét accumulator (nếu đã có batch đủ điều kiện)
   │       điều kiện: batch đầy, OR đã qua linger.ms, OR đang cần gửi gấp
   │
   ├─(5) Nén batch (compression.type): gzip / snappy / lz4 / zstd
   │       → nén CẢ BATCH, không nén từng record (đây là lý do nén hiệu quả với Kafka)
   │
   ├─(6) Gửi ProduceRequest tới leader của partition
   │       broker: ghi vào log, đồng bộ ISR, trả về offset + error
   │
   └─(7) Sender thread callback: commit offset nội bộ, báo Future
           acks=all → chờ đủ ISR; acks=1 → chờ leader; acks=0 → không chờ gì
```

**Compression — vì sao nén ở tầng batch rất hiệu quả:**

Kafka nén **một batch nhiều record** bằng cùng 1 codec (snappy/lz4/gzip/zstd). Message JSON có nhiều trường giống nhau → tỉ lệ nén rất cao (thường 5–10x cho JSON). Nén **từng message** sẽ cho tỉ lệ kém hơn nhiều vì mất context giữa các message.

| Codec | Tốc độ | Tỉ lệ nén | Ghi chú |
|---|---|---|---|
| `none` | nhanh nhất | 1x | **Default của producer**; broker `compression.type` mặc định `producer` = giữ codec của producer |
| `gzip` | chậm nhất | cao nhất (~10x) | CPU đắt |
| `snappy` | nhanh | trung bình (~3-5x) | |
| `lz4` | **rất nhanh** | trung bình | **Lựa chọn mặc định phổ biến** cho hệ thống busy |
| `zstd` | nhanh | cao (~8-12x) | Tốt nhất nếu CPU đủ mạnh (Kafka 4.x khuyến nghị) |

**`acks` — 3 mức, đây là câu hỏi phỏng vấn cày nhất:**

| `acks` | Broker chờ gì | Throughput | Độ trễ | Khi nào mất data |
|---|---|---|---|---|
| `0` | Không chờ, **không gửi ack** | cao nhất | thấp nhất | **Mất ngay cả khi broker nhận được** (fire-and-forget) |
| `1` | Chờ **leader** ghi vào log | trung bình | trung bình | Leader chết **trước khi replicate** → mất record |
| `all` / `-1` | Chờ **tất cả replica trong ISR** | thấp nhất | cao nhất | Chỉ khi **cả ISR** cùng chết (hiếm) |

> **Bản chất:** `acks=all` **không** đảm bảo mọi replica trong cluster đều có — mà là mọi replica **trong ISR** (In-Sync Replicas). ISR = tập replica đã bắt kịp leader. Replica "lạc" bị đưa ra khỏi ISR → `acks=all` chỉ cần chờ các replica còn đồng bộ. Nếu ISR coi lại 1 thì `acks=all` ≈ `acks=1`.
> **Đánh đổi:** độ trễ tăng theo **chiều sâu replication** (RF=3 → phải chờ 3 bản ghi). Với `min.insync.replicas=2` + RF=3 → khi 1 replica chết, ISR còn 2 → vẫn đạt → **ghi tiếp được**. Khi 2 replica chết → ISR = 1 < min.isr=2 → **ghi bị từ chối** (dù `acks=all`) → đây là cơ chế **fail-safe**: thà không nhận còn hơn mất dữ liệu.

**`min.insync.replicas` — công cụ "chấp nhận mất dữ liệu để đổi availability":**

| Cấu hình | ISR khi 1/3 broker chết | Ghi được? | Rủi ro |
|---|---|---|---|
| RF=3, `acks=1`, `min.isr=1` | 2 | ✅ | Leader chết ngay sau đó → mất record chưa replicate |
| RF=3, `acks=all`, `min.isr=1` | 2 | ✅ | **Tương đương `acks=1`** về mặt mất dữ liệu! Vô nghĩa |
| RF=3, `acks=all`, `min.isr=2` | 2 | ✅ | An toàn: chỉ chết 1 broker vẫn OK |
| RF=3, `acks=all`, `min.isr=2` | 1 (chết 2 broker) | ❌ **bị từ chối** | Mất availability nhưng không mất data |

> ⚠️ **Bẫy cổ điển #4:** đặt `acks=all` mà quên `min.insync.replicas=2` → trông như "an toàn" nhưng thực tế **không an toàn hơn `acks=1`** khi ISR co về 1. Đây là điểm phỏng vấn rất hay: "cấu hình nào trông an toàn nhưng thực ra không?"

**Idempotence — chống trùng ở tầng producer:**

**1) Nó là gì?** Producer gán cho mỗi partition một **PID (Producer ID)** + **epoch**, và đánh số **sequence number** tăng dần cho từng record gửi tới partition đó.

**2) Vì sao?** Vấn đề: producer timeout → **không biết** broker đã ghi hay chưa → retry → record **trùng**. Kafka giải quyết bằng cách cho broker **nhớ sequence number cuối cùng** của mỗi (PID, epoch, partition). Broker nhận sequence ≤ last → **bỏ qua** (đã có rồi), sequence = last+1 → ghi bình thường, sequence > last+1 → lỗ (gap).

**Bộ 5 khóa dedup:** `(topic, partition, producerId, epoch, sequenceNumber)`.

**3) Đánh đổi / khi nào hỏng?**

- Idempotence chỉ dedup **trong 1 phiên đời của producer**. Khi producer **restart**, PID mới → không dedup được record cũ đã ghi dở. → Vẫn cần **idempotent consumer** (bên nhận).
- Idempotence **chỉ trong 1 partition**: record trùng ở partition khác sẽ không bị dedup. → Bắt buộc **dùng key** để gom các record cần quan hệ vào cùng partition.
- Từ Kafka **3.0**: `enable.idempotence` **mặc định `true`**, kèm các điều kiện bắt buộc do Kafka tự kiểm tra:
  - `acks=all`
  - `retries > 0` (mặc định `Integer.MAX_VALUE`)
  - `max.in.flight.requests.per.connection <= 5` (mặc định `5`) — cho phép >1 vì sequence number giải quyết được reorder.
- **Transaction KHÔNG bảo vệ phía consumer nếu consumer đọc bằng `read_uncommitted`** — mặc định consumer là `read_uncommitted` → đọc được cả record của transaction đang mở / bị abort. Phải **tự** set `isolation.level=read_committed`.
- **Transaction không "undo" được thứ đã ghi ra ngoài Kafka**: nếu bạn `send()` vào Kafka rồi ghi vào DB trong cùng "transaction" → không có gì rollback DB được. Đây chính là lý do cần **outbox pattern** (xem KF2).

> ⚠️ **Bẫy cổ điển #5:** "idempotent producer đảm bảo không trùng" → sai, nó chỉ chống trùng do **retry của chính producer đó** trong cùng phiên. Trùng do **consumer xử lý lỗi rồi retry** vẫn xảy ra → phải có idempotent consumer.

**Transactions (exactly-once ở tầng Kafka):**

| Khái niệm | Giải thích |
|---|---|
| `transactional.id` | Định danh "danh tính" của producer giao dịch. **Fencing**: producer mới cùng `transactional.id` sẽ **đuổi** producer cũ (producer cũ nhận `ProducerFencedException`) → tránh 2 instance cùng ghi |
| `epoch` | Đếm số lần `transactional.id` được "khởi động lại"; broker từ chối epoch cũ |
| `__transaction_state` | Internal topic, **compacted**, lưu trạng thái transaction đang mở (producer nào đang giữ transaction nào). RF mặc định **3**, `transaction.state.log.min.isr` mặc định **2**, `num.partitions` mặc định **50** |
| **Control records** | Broker ghi 2 loại marker vào partition: `COMMIT` / `ABORT` — consumer chỉ "thấy" record nào sau marker commit |
| `read_committed` | Consumer chỉ đọc tới **điểm commit cuối cùng** của transaction; record của transaction đang mở → **bị ẩn** (chưa thấy); transaction bị abort → không bao giờ thấy |

> **Bản chất:** Transaction của Kafka = **chỉ ghi ra các control record (COMMIT/ABORT marker) vào log**. Không có 2PC, không có undo log. Đây là cách Kafka đạt "atomic" với chi phí gần như bằng 0 — vì log vốn đã append-only, nên "ẩn" record chỉ là vấn đề **offset visibility**, broker biết chỗ nào là điểm commit.
> **Đánh đổi:** transaction chưa commit giữ **lock (fence)** trên các partition → consumer ở `read_committed` bị chặn ở đó (đọc được nhưng không tiến được offset). Một transaction treo (producer crash mà chưa abort) → **consumer bị chặn** cho tới khi `transaction.timeout.ms` hết hạn (mặc định 60s) và broker abort nó.
> Vì vậy `read_committed` có độ trễ **tệ hơn** `read_uncommitted` khi có transaction treo. Đừng bật `read_committed` nếu không thật sự cần.

### 1.4 Luồng Consumer: `poll()` → xử lý → `commit`

**1) Nó là gì?**

Consumer chạy 1 vòng lặp: `poll()` → nhận tối đa `max.poll.records` (mặc định **500**) record từ các partition được gán → xử lý → commit offset đã xử lý.

**2) Vì sao thiết kế thế?**

Vì Kafka là **pull model**, không phải push. Consumer tự quyết định **tốc độ** — broker không đẩy data vào consumer. Đây là điểm khác biệt cốt lõi với RabbitMQ/SQS:

| | Kafka (pull) | RabbitMQ (push) |
|---|---|---|
| Ai điều khiển tốc độ? | **Consumer** | Broker đẩy, consumer phải chịu |
| Consumer chậm | Tự giảm tốc độ (`fetch.min.bytes`, `max.poll.records`) | Broker đẩy hết → **prefetch không giới hạn** → memory phình, hiệu năng tệ |
| Nhiều consumer | Tự chia partition | Round-robin, không kiểm soát được ai nhận cái gì |

**Ba thành phần bên trong consumer:**

| Thành phần | Việc |
|---|---|
| **Fetcher** | Thread nền: gửi FetchRequest tới partition leader, nhận **record batch** về, đưa vào buffer (`fetch.min.bytes` / `max.partition.fetch.bytes`) |
| **Position** | Offset kế tiếp cần đọc, **theo partition**, trong RAM. Khi rebalance → commit position → consumer mới nhận |
| **Consumer coordinator** | Broker đóng vai trò **group coordinator**: nhận `FindCoordinator`, `JoinGroup`, `SyncGroup`, `Heartbeat`, `OffsetCommit`. Trạng thái group lưu trong `__consumer_offsets` |

**`__consumer_offsets` — internal topic:**

| Thuộc tính | Giá trị |
|---|---|
| Loại | Internal topic, **`cleanup.policy=compact`** (giữ record mới nhất theo key) |
| Key | `(groupId, topicName, partition)` → value là offset đã commit |
| `offsets.topic.num.partitions` | **50** (mặc định) — đủ để phân tán tải commit |
| `offsets.topic.replication.factor` | **3** (mặc định broker) |
| Ghi | **Broker** ghi khi nhận `OffsetCommit` — không phải consumer tự ghi |

> **Bản chất:** Vì sao `__consumer_offsets` **compacted**? Vì nó là **bảng state**, không phải log event. Chỉ cần giữ **offset mới nhất** của mỗi `(group, topic, partition)`. Compaction = "state store" rẻ nhất có sẵn. Nếu không compact, topic này phình vô hạn.
> **Đánh đổi:** compacted topic vẫn giữ **tombstone** trong `delete.retention.ms` (mặc định **1 ngày** cấp topic) → đĩa không giảm ngay.

**Offset commit — 2 kiểu, đây là chỗ hay nhất và cũng là nơi nhiều người trả lời sai:**

| Cách | Khi nào commit | Hệ quả khi crash |
|---|---|---|
| **Auto-commit** (`enable.auto.commit=true`, mặc định) | Broker commit **offset đã trả về cho app** (position trước khi poll) mỗi `auto.commit.interval.ms` (mặc định **5s**) | ⚠️ **Mất message**: commit có thể xảy ra **trước khi** app xử lý xong → offset đã đi trước → message bị bỏ qua |
| **Manual commit** (`enable.auto.commit=false`) | App tự gọi `consumer.commitSync()` / `commitAsync()` **sau khi xử lý xong** | **Trùng message**: nếu crash giữa lúc xử lý và lúc commit → offset chưa advance → consumer đọc lại → xử lý lần 2 |

> ⚠️ **Bẫy cổ điển #6:** nghĩ "auto-commit = at-least-once, an toàn hơn". **Sai.** Auto-commit với app xử lý chậm = **at-most-once** trong thực tế, tức **mất message**. Auto-commit chỉ "đúng" với app xử lý tức thời (ví dụ consumer chỉ log).
> **Bản chất:** `auto.commit` commit **position** (offset đã **fetch** về), KHÔNG phải offset đã **xử lý**. Đây là điểm mấu chốt.

**Chuẩn "đúng": commit sau khi xử lý → at-least-once.**

```java
consumer.subscribe(List.of("dat-ve"));
while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
    for (ConsumerRecord<String, String> r : records) {
        process(r.value());                 // xử lý xong MỚI commit
    }
    if (!records.isEmpty()) {
        consumer.commitSync();              // commit sau khi xử lý cả batch
    }
}
```

> ⚠️ **Bẫy cổ điển #7:** commit **từng record** trong vòng lặp → nhiều round-trip, chậm. Và commit từng record **không** làm "chính xác hơn" nếu xử lý nhiều record có liên quan (business atomicity). → Commit **theo batch** sau khi xử lý xong cả batch.

**Đạt effectively-once (đọc-xử lý-ghi) trong phạm vi Kafka:**

Pattern chuẩn: **consumer ghi vào Kafka** (không phải DB) trong cùng 1 transaction với việc commit offset → `sendOffsetsToTransaction()`.

```java
producer.beginTransaction();
producer.send(new ProducerRecord<>("output", key, value));
producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());
producer.commitTransaction();   // cả output lẫn offset cùng "thấy" hoặc cùng "không"
```

> **Đánh đổi:** transaction giữ lock trên partition → **consumer khác** (cùng partition, `read_committed`) bị chặn; producer crash giữa chừng → transaction treo tới `transaction.timeout.ms` (60s). Với Kafka Streams thì có cơ chế restore tự động nên an toàn hơn.

### 1.5 Consumer Group & Rebalance

**1) Nó là gì?**

Consumer group = tập consumer dùng chung `group.id`, chia nhau **partition của 1 topic**. Quy tắc cứng:

> **Một partition, tối đa MỘT consumer trong MỘT group.** Ngược lại 2 consumer cùng đọc 1 partition → offset commit đè lên nhau → mất message.

**2) Vì sao thiết kế thế?**

Đây là cách Kafka hiện thực hoá "scale ngang": **thêm consumer = thêm parallelism**, miễn là partition đủ nhiều. Nhưng cách này có **chi phí rebalance** — mỗi lần thêm/bớt consumer, toàn bộ group phải dừng lại và chia lại partition.

**Rebalance** xảy ra khi: (a) consumer mới join, (b) consumer chết, (c) consumer bị kick do vượt `max.poll.interval.ms`, (d) topic có partition mới, (e) heartbeat timeout.

**3) Đánh đổi gì / khi nào hỏng?**

| Tình huống | Kết quả |
|---|---|
| **Consumer nhiều hơn partition** | Consumer dư → **idle**, không làm gì. Tăng consumer vô ích. (Ví dụ: 3 partition, 5 consumer → 2 consumer ngồi không.) |
| **Consumer ít hơn partition** | Một consumer đọc **nhiều partition** → hot consumer, tải không cân bằng |
| **Consumer chậm (xử lý > `max.poll.interval.ms`)** | Broker coi như **chết** → kick → rebalance → partition chuyển sang consumer khác → consumer cũ quay lại → lại bị kick → **rebalance storm** |
| **Consumer crash giữa lúc commit** | Offset chưa advance → đọc lại → **trùng** (at-least-once) |
| **1 partition, 1 consumer chậm** | **Tất cả consumer trong group bị chặn** — vì eager rebalance dừng cả group |

**Hai kiểu rebalance:**

| | **Eager (stop-the-world)** | **Cooperative (incremental)** |
|---|---|---|
| Cơ chế | Tất cả consumer **trả lại** partition, rồi chia lại | Chỉ partition **cần chuyển** được trả lại, consumer giữ partition đang ổn định |
| `partition.assignment.strategy` | `RangeAssignor`, `RoundRobinAssignor` | `CooperativeStickyAssignor` |
| Ảnh hưởng | **Stop-the-world**: toàn bộ group ngừng xử lý trong lúc rebalance → **tạo gap trong xử lý** | Chỉ 1 phần nhỏ gián đoạn → **ít lag spike** hơn |
| Yêu cầu | — | Mọi consumer trong group phải dùng cùng assignor; **không** trộn eager và cooperative trong 1 group |

> **Default Kafka 4.x:** `partition.assignment.strategy` = `RangeAssignor,CooperativeStickyAssignor` (danh sách mặc định này đã có từ **2.4**, không phải do 4.0 đổi). Với **classic protocol**, nếu chỉ set `CooperativeStickyAssignor` → cooperative. Nếu để default (cả hai) → Kafka sẽ chọn cooperative.
> ⚠️ **Bẫy cổ điển #8:** trộn `RangeAssignor` (eager) và `CooperativeStickyAssignor` (cooperative) trong cùng group → rebalance **hỏng**. Phải thống nhất cho cả group.

**KIP-848 — giao thức rebalance mới (Kafka 4.0):**

| | Classic protocol | **New consumer protocol (KIP-848)** |
|---|---|---|
| Ai quyết định assignment | **Client** (leader consumer tự tính rồi gửi `SyncGroup`) | **Broker** (server-side assignor) |
| Assignor | `RangeAssignor` / `RoundRobinAssignor` / `CooperativeStickyAssignor` (client-side) | `uniform` — assignor chạy **trên broker** (`group.coordinator.rebalance.protocols.consumer.assignors=uniform`) |
| Cấu hình client | `group.protocol=classic` (default) | `group.protocol=consumer` (opt-in ở **client**) |
| `session.timeout.ms` / `heartbeat.interval.ms` | Có ý nghĩa | **Bị bỏ qua** dưới protocol mới (client kiểm soát bằng `max.poll.interval.ms`) |
| `partition.assignment.strategy` | Có ý nghĩa | **Bị bỏ qua** dưới protocol mới |
| Tốc độ | — | Nhanh hơn nhiều (tới **~20x** theo tài liệu), vì không cần round-trip qua leader client |

> **Bản chất:** KIP-848 đưa logic rebalance **từ client lên broker**. Lý do: coordinator đã có metadata đầy đủ về partition, ISR, và member → không cần client leader phải thu thập rồi tính toán rồi phát lệnh (nhiều round-trip). Broker là nơi **duy nhất** có sự thật về cluster.
> **Lưu ý:** server-side đã bật mặc định từ **4.0**, nhưng **client vẫn phải opt-in** bằng `group.protocol=consumer`. Đây là cái bẫy hay gặp: cứ nghĩ broker bật là client tự dùng.
> **Trạng thái 2026:** 4.1 → preview Share Groups; 4.2 → Share Groups "production-ready" + `RENEW` ack (KIP-1222), `ShareAcquireMode` (KIP-1206), adaptive batching (KIP-1224), persistent lag metrics (KIP-1226); 4.4 → **DLQ cho share groups** (KIP-1191) + init share group offset từ file (KIP-1323).

**Static membership (`group.instance.id`):**

> Cho consumer một **ID cố định** (thường = `pod name`). Khi consumer restart, broker coi đây là **cùng một thành viên** → **không rebalance** (trong classic protocol, trừ khi vượt `session.timeout.ms` vì phải quên thành viên cũ). Giải quyết triệt để hiện tượng "deploy → lag spike → rebalance storm".
> **Đánh đổi:** nếu 2 pod có **cùng** `group.instance.id` → broker coi là **fenced** (chỉ 1 sống, kia bị kick) → phải đảm bảo ID là duy nhất (dùng StatefulSet + ordinal, hoặc hostname).
> Trong protocol KIP-848, **mọi consumer đều có ID do broker cấp** → coi như static membership mặc định: restart thì broker vẫn nhận ra "thành viên cũ quay lại" (trong `group.instance.id` thì bạn tự đặt ID; còn với protocol mới, broker tự quản lý danh tính thành viên theo `member.id` mà client sinh ra).

**3 tham số dễ nhầm nhất — nhớ mốc "45s / 5m / 3s":**

| Tham số | Mặc định | Ý nghĩa thật | Khi nào cần chỉnh |
|---|---|---|---|
| `session.timeout.ms` | **45000** (45s) | Client gửi heartbeat **mỗi `heartbeat.interval.ms` (3s)**; nếu broker không thấy heartbeat trong 45s → coi là chết → kick | Broker cho phép `[group.min.session.timeout.ms=6000, group.max.session.timeout.ms=1800000]` |
| `max.poll.interval.ms` | **300000** (5 phút) | Khoảng thời gian tối đa giữa 2 lần `poll()`. Vượt → consumer bị **kick khỏi group** (coi là chết) | **Tăng** nếu xử lý batch lâu (batch lớn + logic nặng). Giảm nếu muốn phát hiện chết consumer nhanh |
| `max.poll.records` | **500** | Số record tối đa mỗi lần `poll()` | **Giảm** → mỗi vòng xử lý nhanh hơn → giảm rủi ro vượt `max.poll.interval.ms`, nhưng **tăng overhead mỗi vòng** |

> ⚠️ **Bẫy cổ điển #9 — "5 phút rồi bị kick"**: nếu xử lý 500 record mà mỗi record gọi API ngoài 200ms → 100s/lần → 5 batch = 500s > 300s → **bị kick giữa chừng** → rebalance → consumer cũ xử lý tiếp batch đang dở → **xử lý trùng**. Cách sửa: giảm `max.poll.records`, tách xử lý chậm ra hàng đợi phụ, hoặc tăng `max.poll.interval.ms`.
> **Bản chất:** `session.timeout.ms` (45s) là "**nghỉ tim**" — trách nhiệm của **heartbeat thread** (chạy nền). `max.poll.interval.ms` (5m) là "**còn sống không**" — trách nhiệm của **main thread** (vòng lặp poll). Chúng khác nhau về **người chịu trách nhiệm**: một cái bảo vệ bạn khỏi GC pause / network blip, một cái bảo vệ bạn khỏi **xử lý chậm**.

**ASCII — timeline rebalance (classic, eager):**

```
t0  C1 được p0, C2 được p1, C3 được p2         (ổn định)
t1  Deploy: C3 chết (SIGTERM)                  → heartbeat ngắt
t2  Broker chờ session.timeout (45s)           → trong 45s này p2 KHÔNG có consumer
t3  Broker kick C3 → bắt đầu rebalance
    ┌──────────── EAGER: STOP-THE-WORLD ────────────┐
    │ C1, C2: revoke TẤT CẢ partition → dừng xử lý │
    │ C1, C2: chờ leader tính assignment            │
    │ leader gửi SyncGroup → C1: p0,p2 | C2: p1     │
    └────────────────────────────────────────────────┘
    → **C1, C2 ngừng xử lý suốt thời gian rebalance** (vài trăm ms → vài giây)
t4  C4 (bản mới) join → lại rebalance → lặp lại nếu deploy nhiều pod cùng lúc
    → **REBALANCE STORM**: deploy 10 pod → rebalance 10 lần liên tiếp
```

**Cách phòng rebalance storm:**

| Cách | Cơ chế | Độ hiệu quả |
|---|---|---|
| **Static membership** (`group.instance.id`) | Broker nhận diện đúng thành viên cũ quay lại → không rebalance | ★★★★★ |
| **Cooperative assignor** | Chỉ 1 partition chuyển, không dừng cả group | ★★★★ |
| **`group.initial.rebalance.delay.ms=3000`** (mặc định) | Broker đợi 3s để các thành viên join xong rồi mới rebalance 1 lần | ★★★ |
| **Rolling deploy** (giảm `maxUnavailable`) | Deploy lần lượt thay vì song song | ★★★ |
| **`max.poll.interval.ms` lớn hơn** | Giảm việc bị kick do chậm | ★★ |
| **Kafka 4.x + `group.protocol=consumer`** | Rebalance do broker điều phối, nhanh hơn nhiều | ★★★★★ |

### 1.6 Lưu trữ & retention

**1) Nó là gì?**

Mỗi partition có **2 chiều giới hạn**: thời gian và kích thước. Vượt → segment bị đánh dấu xoá.

| Cấu hình | Cấp | Mặc định | Ý nghĩa |
|---|---|---|---|
| `log.retention.hours` / `retention.ms` | broker / topic | **168 (7 ngày)** | Giữ message tối đa 7 ngày |
| `log.retention.bytes` / `retention.bytes` | broker / topic | **-1** (vô hạn) | Giới hạn theo **kích thước partition** (không phải cả topic) |
| `log.segment.bytes` / `segment.bytes` | broker / topic | **1GB** | Segment mới roll khi đạt size này |
| `log.roll.ms` / `segment.ms` | broker / topic | 7 ngày (mặc định topic) | Roll theo thời gian |
| `log.retention.check.interval.ms` | broker | **300000 (5 phút)** | Broker quét retention mỗi 5 phút |
| `log.segment.delete.delay.ms` | broker | **60000 (1 phút)** | File đã đánh dấu xoá còn nằm trên disk bao lâu |
| `delete.retention.ms` | topic | **86400000 (1 ngày)** | Giữ tombstone marker bao lâu trong topic compacted |

> **Bản chất:** Retention xoá theo **segment**, không theo record. Nghĩa là: message thực tế có thể sống ** lâu hơn `retention.ms` một chút (tới hết đời segment chứa nó), và nhanh hơn nếu segment đó đã đầy. **Retention là xấp xỉ**, không phải "xóa đúng lúc 7 ngày". Nếu cần chính xác → đặt `segment.ms` nhỏ (vd 1h) + `retention.ms` lớn hơn.
> **Hệ quả thực tế:** `retention.check.interval.ms` = 5 phút nghĩa là **file đã xoá vẫn chiếm disk thêm tới 1–5 phút + `log.segment.delete.delay.ms`**. Đây là lý do "xoá topic nhưng disk chưa giảm" → bình thường, chờ.

**Log compaction — cơ chế quan trọng nhất mà nhiều người bỏ qua:**

**1) Nó là gì?** Thay vì xoá theo thời gian, Kafka **gộp record theo key**, giữ lại **bản mới nhất**.

**2) Vì sao?** Vì có workload mà "chỉ cần trạng thái hiện tại, không cần lịch sử": cấu hình user, giá cổ phiếu hiện tại, trạng thái đơn hàng. Với chúng, log 1TB chỉ để giữ 1 record cuối là lãng phí.

| Khái niệm | Chi tiết |
|---|---|
| `cleanup.policy=compact` | Chỉ chạy compaction, không xoá theo thời gian |
| `cleanup.policy=delete,compact` | Cả hai (mặc định topic là `delete`) |
| **Tombstone** | Record có `value = null` → xoá hẳn key đó (không giữ "last value") |
| `log.cleaner.enable` | Bật cleaner (mặc định `true`) |
| `log.cleaner.delete.retention.ms` | Giữ tombstone 1 ngày (broker) |

**3) Khi nào dùng compaction thay vì delete?**

| | `delete` | `compact` |
|---|---|---|
| Dùng cho | Event log, audit, CDC, analytics | State store: config, cache, snapshot trạng thái |
| Giữ gì | **Mọi** message theo thời gian | **Message mới nhất** cho mỗi key |
| Dung lượng | Tăng theo thời gian | **Bị chặn trên cùng** (khoảng vài GB) |
| Replay | Được (đọc lịch sử đầy đủ) | **Không** được (chỉ state cuối) |

> ⚠️ **Bẫy cổ điển #10:** "chọn compact thay vì delete để tiết kiệm disk". Đúng về disk, **sai về nghiệp vụ**: nếu topic đó cần audit ("ai đã đổi giá lúc 10h") thì compact **xoá mất lịch sử**. Và `compact` **không** đảm bảo topic nhỏ — vẫn cần retention để dọn tombstone.
> **Offset out of range:** nếu consumer đọc offset đã bị compact/xoá → `OffsetOutOfRangeException`. Xử lý: `auto.offset.reset=earliest|latest|none`. Đây là lý do **luôn đặt `auto.offset.reset`** rõ ràng.

### 1.7 KRaft — vì sao bỏ ZooKeeper

**1) Nó là gì?**

KRaft = Kafka Raft metadata. Kafka tự quản lý metadata bằng **Raft consensus** nội bộ, thay cho ZooKeeper. Từ **Kafka 4.0 (18/03/2025), ZooKeeper bị gỡ hoàn toàn** — không còn chế độ ZK.

| Khái niệm | Giải thích |
|---|---|
| **Metadata log** | Một **log append-only riêng** (giống topic) chứa toàn bộ metadata: danh sách broker, topic, partition, config, ACL, ISR, leader... |
| **Controller quorum** | Tập node có vai trò `controller`, chạy Raft, chọn 1 leader controller để áp dụng metadata record |
| **`process.roles`** | `broker`, `controller`, hoặc `broker,controller` (combined) |
| **`node.id`** | ID duy nhất của node trong cluster (thay `broker.id`, đã deprecate ở 4.4 qua KIP-1232) |
| **`controller.quorum.voters`** | Danh sách node controller: `1@host:9093,2@host:9094,...` |

**2) Vì sao bỏ ZooKeeper?**

ZooKeeper từng giữ 4 thứ: broker list, topic config, ACL, controller election. Vấn đề:

| Vấn đề của ZK | Hậu quả |
|---|---|
| **Hai hệ thống state** (ZK + broker) phải đồng bộ | Lệch state → bug khó truy |
| **ZK = hạ tầng riêng** → thêm 3–5 server, thêm failover, thêm monitoring | Vận hành nặng |
| **ZK chậm dần theo số node** (ZooKeeper chạy được ~10 node; quá nhiều node → write latency tăng) | **Giới hạn scale cluster** |
| **Network round-trip** cho mọi thay đổi metadata | Độ trễ thêm vào việc tạo topic, re-assign partition |
| **Một điểm hỏng riêng** (ZK ensemble chết = cả Kafka không khởi động được) | SPOF |

Raft thay thế: **metadata log là một log append-only** — cùng abstraction với dữ liệu. Không cần hạ tầng riêng, không giới hạn số node như ZK, và chỉ cần **quorum** (đa số) sống để tiếp tục.

**3) Đánh đổi / khi nào hỏng?**

| Đánh đổi | Chi tiết |
|---|---|
| **Đơn giản hơn** | 1 hệ thống thay 2. Không cần format ZK, không cần script migration phức tạp |
| **Metadata log phải được chăm sóc** | Metadata log cũng là log → cần retention riêng (`metadata.log.retention.ms`), cần backup. **Format thư mục KRaft = thao tác một lần, không làm lại được** |
| **Migration ZK → KRaft là việc lớn** | Phải dùng `kafka-metadata-upgrade` / tool migration; **không có đường nâng cấp in-place** cho broker |
| **Quorum cần ≥ 3 controller** | Cluster nhỏ (1–2 broker) thì dễ mất quorum. Single-node dev → dùng `process.roles=broker,controller` |
| **Độ trễ metadata** | Vẫn có Raft round-trip, nhưng chỉ khi **thay đổi metadata**, không phải mỗi message → không ảnh hưởng throughput data plane |

**Bảng so sánh ZK mode vs KRaft:**

| Tiêu chí | ZooKeeper mode (≤3.9) | **KRaft (4.0+)** |
|---|---|---|
| Hạ tầng | ZK ensemble 3–5 node + Kafka | Chỉ Kafka |
| Nguồn sự thật metadata | ZK + broker (2 nguồn) | **Metadata log** (1 nguồn) |
| Cơ chế đồng thuận | ZAB (ZooKeeper) | **Raft** |
| Scale giới hạn bởi ZK (~10 node) | Có | Không (lý thuyết không giới hạn) |
| Cân bằng leader | Controller (ZK elect) | Controller quorum (Raft elect) |
| Tạo topic | Ghi vào ZK → broadcast | Ghi vào metadata log → replicate |
| Trạng thái | **Đã bỏ** (không còn trong 4.0) | **Bắt buộc** |
| Còn dùng được không ở 4.x? | ❌ Đã bị gỡ | ✅ |

**Các milestone gần đây (để trả lời khi hỏi "Kafka mới có gì"):**

| Phiên bản | Ngày | Điểm chính |
|---|---|---|
| **4.0** | 18/03/2025 | **Bỏ ZooKeeper hoàn toàn**; KIP-848 new consumer protocol (server-side, **bật mặc định**); Share Groups (KIP-932) |
| **4.1** | 04/09/2025 | Share Groups **preview**; Streams Rebalance Protocol (early access); OAuth cho SASL |
| **4.2** | 20/02/2026 | Share Groups **production-ready**; KIP-1222 `RENEW` ack; KIP-1206 `ShareAcquireMode`; KIP-1224 adaptive batching; KIP-1226 persistent lag metrics; KIP-1071 Streams rebalance protocol **GA**; KIP-1034 DLQ cho Streams |
| **4.3** | 22/05/2026 | 25 KIPs / 600+ commits; 4.4.0 đã đưa **4.1 ra khỏi** bộ 3 release được hỗ trợ |
| **4.4** | 22/10/2026 | 25 KIPs, 963 commits; **KIP-1191 DLQ cho Share Groups**; KIP-1323 init share group offset từ file; **KIP-892 transactional state stores** cho Kafka Streams; KIP-1170 unified metadata bootstrap; KIP-1232 deprecate `broker.id`; KIP-1312 unregister controller; KIP-909 rebootstrap khi DNS fail |

### 1.8 Partitioning, ordering, hot key

**1) Nó là gì?**

`partitioner` quyết định record rơi vào partition nào:

| Partitioner | Điều kiện | Công thức | Kafka version |
|---|---|---|---|
| **Default / `StickyPartitioner`** (KIP-480) | `key == null` | Chọn 1 partition "dính", **đổi partition khi batch đầy** | 3.3+ |
| **Key-hash (murmur2)** | `key != null` | `murmur2(key) % numPartitions` | mọi phiên bản |
| `RoundRobinPartitioner` | key null, cần phân bố tuyệt đối | Round-robin | (ít dùng) |

> **Bản chất — tại sao "sticky" lại tốt hơn "random":**
> Bản chất của việc ghi vào partition là **ghi tuần tự vào một file**. Nếu mỗi record null-key rơi vào 1 partition ngẫu nhiên → mỗi partition đều nhận record lẻ tẻ → **mỗi partition phải mở batch riêng** → 30 partition × batch nhỏ = throughput tệ.
> Sticky partitioner gom **cả batch** vào 1 partition → broker nhận batch lớn → nén tốt → ghi tuần tự → throughput cao hơn nhiều. Khi batch đầy thì "dính" sang partition khác → vẫn cân bằng tổng thể.
> **Đánh đổi:** với key=null, **không** đảm bảo thứ tự giữa các partition → không dùng cho workflow cần ordering.

**2) Vì sao key lại quan trọng đến vậy?**

Vì **key → hash → partition** là cơ chế duy nhất để bảo đảm ordering, và cũng là cơ chế phổ biến nhất gây **hot partition**.

| Có key | Không key |
|---|---|
| Cùng key → cùng partition → **cùng thứ tự** | Mỗi record rơi partition khác nhau → **không thứ tự** |
| Phân bố theo hash → tự cân bằng **nếu** key đa dạng | Sticky → vẫn cân bằng ở mức partition, nhưng không có quan hệ thứ tự |

**3) Đánh đổi / khi nào hỏng — hot key:**

**Hot key** = một key (hoặc một nhóm key nhỏ) chiếm tỉ lệ traffic lớn → dồn vào 1 partition → partition đó nóng, partition khác rảnh → **tái phân bổ parallelism không còn tác dụng**.

> **Bản chất:** partition là **tài nguyên vật lý** (1 leader + N follower, 1 disk, 1 luồng ghi). Consumer chỉ đọc được 1 partition mỗi → 1 partition nóng = 1 consumer nóng. **Tăng partition không giúp**, vì key vẫn hash về 1 partition.

| Nguyên nhân hot key | Ví dụ Việt Nam | Cách xử lý |
|---|---|---|
| Key = 1 giá trị cố định | `customerId = "HOT"` (khách VIP), `productId = "GLOBAL_CONFIG"` | **Tách topic riêng** cho key hot, hoặc thêm **suffix** (`customerId + "-" + shard`) → phân tải, đánh đổi mất ordering toàn cục |
| Key có **phân bố lệch** (Zipf) | `countryCode` — 80% traffic ở "VN" | Thêm phân tầu theo `hash(key) % N` rồi ghép lại khi đọc |
| Một **tenant lớn** trong multi-tenant | 1 khách hàng B2B chiếm 30% volume | Partition theo `tenantId` cho topic tenant, hoặc topic riêng cho tenant lớn |
| **Producer** dùng key `null` cho mọi thứ | Mọi record vào 1 partition nóng (nếu dùng partitioner cũ random → hóa đơn) | Dùng sticky partitioner (mặc định 3.3+) |

**Bảng: tăng partition có phải lời giải cho hot key không?**

| Tình huống | Tăng partition giúp? | Giải thích |
|---|---|---|
| **Lag cao** vì partition **ít** | ✅ **Có** | Tăng parallelism = thêm consumer đọc song song |
| **Lag cao** vì consumer **chậm** (1 consumer xử lý nặng) | ❌ Không | Thêm partition cũng thế, phải tối ưu code / chia nhỏ workload |
| **Hot key** (1 key chiếm 40% traffic) | ❌ **Không** | Key vẫn hash vào 1 partition. Phải **đổi cách đặt key** |
| **Throughput tổng** thấp vì 1 partition nóng | ⚠️ Một phần | Nếu nhiều key khác nhau đều dồn vào cùng partition → tăng partition có ích |
| **Consumer chậm, nhiều partition** | ⚠️ Nhưng tăng partition lại tăng rebalance cost | Cân nhắc KIP-848 + static membership |

> ⚠️ **Bẫy cổ điển #11:** "tăng partition để tăng throughput" — tăng partition có **chi phí cố định**: (a) mỗi partition = 1 leader + N follower → **tăng số file, số connection, số heartbeat**; (b) **metadata log phình** → controller nặng hơn; (c) **rebalance nặng hơn**; (d) consumer giữ mỗi partition 1 buffer → **memory tăng theo số partition**. Quy tắc: partition = **đơn vị parallelism**, đặt theo **số consumer tối đa** bạn dự định scale tới (không hơn).

**ASCII — hash key → partition, và hot key:**

```
key = "KH-1024"  → murmur2("KH-1024") % 6 = 4  → partition 4

Partition 0: ███░░░░░░░░░░░░░░░  (2.1k msg/s)
Partition 1: ████░░░░░░░░░░░░░░░  (2.4k msg/s)
Partition 2: ███░░░░░░░░░░░░░░░  (2.2k msg/s)
Partition 3: ███░░░░░░░░░░░░░░░  (2.0k msg/s)
Partition 4: ██████████████████  (18k msg/s)  ← HOT! 1 key "VN-FLAGSHIP"
Partition 5: ███░░░░░░░░░░░░░░░  (2.3k msg/s)

→ Consumer chỉ 1 consumer đọc partition 4 → 1 consumer nóng, 5 consumer rảnh
→ Tăng partition KHÔNG giúp (key vẫn hash về partition có % phù hợp)
→ Cách sửa: đổi key thành "VN-FLAGSHIP-" + shard   (mất ordering toàn cục)
```

### 1.9 Đảm bảo dữ liệu: `acks` + ISR + `min.insync.replicas`

**1) Nó là gì?**

3 khái niệm khó nhất của Kafka, phải nói trôi chảy:

| Khái niệm | Định nghĩa |
|---|---|
| **Leader / Follower** | Mỗi partition có **1 leader** (phục vụ đọc & ghi) và **N−1 follower** (chỉ replicate). Không có leader election theo kiểu DB primary mở ghi — Kafka chỉ cho **leader** nhận write |
| **ISR (In-Sync Replicas)** | Tập replica đã **bắt kịp** leader (đọc được đến HW của leader). ISR **thu hẹp** khi follower lag quá `replica.lag.time.max.ms` (mặc định 30s), **nở rộng** khi follower bắt kịp |
| **HW (High Watermark)** | Offset lớn nhất đã replicate tới **tất cả** replica trong ISR. Consumer chỉ đọc tới HW |

**2) Vì sao thiết kế thế?**

Kafka chọn **"write vào đủ số bản, không cần đồng thuận toàn cục"**:

- **Leader ghi trước, replicate sau** → write latency = 1 disk write, không phải N.
- **Đọc chỉ tới HW** → nếu leader chết, follower đã có dữ liệu tới HW → không mất gì mà consumer đã đọc.
- **ISR là "hợp đồng"**: broker chỉ cần ISR còn **đủ số** (theo `min.insync.replicas`) là chấp nhận ghi. Nếu ISR xuống dưới ngưỡng → **từ chối ghi** (fail-safe) thay vì chấp nhận mất dữ liệu.

**3) Đánh đổi / khi nào hỏng?**

| Cấu hình | Rủi ro mất dữ liệu | Rủi ro mất availability | Hợp với |
|---|---|---|---|
| `acks=0` | **Cao** (mất cả khi broker nhận) | Rất thấp | Telemetry, log không quan trọng, metrics |
| `acks=1`, RF=3, `min.isr=1` | Trung bình | Thấp | Event thường, chấp nhận reprocess |
| `acks=all`, RF=3, `min.isr=1` | **Trung bình (không cải thiện so với acks=1)** | Thấp | ⚠️ Cấu hình nông — trông an toàn nhưng không |
| **`acks=all`, RF=3, `min.insr=2`** | **Thấp** | Trung bình (chết 2 broker là ngừng ghi) | **Khuyến nghị cho dữ liệu quan trọng** |
| `acks=all`, RF=5, `min.insr=3` | Rất thấp | Cao hơn (chết 3 broker mới ngừng) | Dữ liệu tài chính |

**Leader election & unclean election:**

| Cơ chế | Mô tả |
|---|---|
| Leader chết → controller phát hiện → **bầu leader mới** từ ISR | Leader mới = replica đã đồng bộ nhất → **không mất dữ liệu đã ack** |
| `unclean.leader.election.enable=false` (mặc định) | Nếu **ISR rỗng** (tất cả follower đều lag) → **không bầu** leader nào → partition **offline** → producer nhận `NOT_LEADER_OR_FOLLOWER` |
| `unclean.leader.election.enable=true` | Bầu leader từ **out-of-sync replica** → partition sống lại nhưng **mất record** đã ghi |

> **Bản chất:** `unclean.leader.election.enable` là **lựa chọn giữa "mất availability" và "mất dữ liệu"**. Kafka mặc định chọn **mất availability** (từ chối ghi) — đúng với nguyên tắc "thà không nhận còn hơn mất". Bật `true` chỉ khi **tính sẵn sàng quan trọng hơn tính đúng đắn** (ví dụ log, telemetry).
> **Đánh đổi:** với `unclean=false`, 1 broker chết mà ISR rỗng → **toàn partition dừng** → producer retry vô hạn → backlog dồn. Đây là lý do phải có **alert khi ISR rỗng** và **runbook khôi phục**.

**ASCII — vòng đời ISR khi 1 broker chết:**

```
Ban đầu:  RF=3, acks=all, min.insync.replicas=2
  p0: Leader=Broker1  ISR={B1, B2, B3}   HW=1000
  p0: Follower=B2, Follower=B3

Broker1 chết (leader):
  → controller bầu leader mới từ ISR: Broker2
  → ISR thu hẹp (B1 đã chết) = {B2, B3}
  → min.insr=2 ≤ |ISR|=2  → **vẫn ghi được**, acks=all chờ B2+B3
  → Dữ liệu tới HW=1000: an toàn

Broker3 chết thêm (còn B2):
  → ISR = {B2} , |ISR|=1 < min.insr=2 → **TỪ CHỐI GHI**
  → producer nhận NOT_ENOUGH_REPLICAS → retry → **backlog dồn**
  → ĐÂY LÀ CƠ CHẾ FAIL-SAFE: chấp nhận mất availability để không mất data
```

### 1.10 Exactly-once — hiểu **đúng** phạm vi

**1) Nó là gì?**

Kafka đảm bảo exactly-once **chỉ khi** thỏa cả 3 điều kiện:

| Điều kiện | Cụ thể |
|---|---|
| 1 | Producer bật **transaction** (`transactional.id` + `initTransactions()` + `beginTransaction()`) |
| 2 | Consumer đọc với `isolation.level=read_committed` |
| 3 | Consumer ghi output **vào Kafka** bằng chính transaction đó + `sendOffsetsToTransaction()` |

**2) Vì sao giới hạn ở phạm vi Kafka?**

Vì **Kafka không thể giao dịch 2PC với hệ thống bên ngoài**. "Exactly-once" chỉ có nghĩa khi **toàn bộ read-process-write nằm trong Kafka**. Ghi vào MySQL/Postgres → bạn đã thoát khỏi phạm vi bảo đảm.

**Vấn đề dual write — và đây là bài toán kinh điển cần nói rõ trong phỏng vấn:**

```
Producer ghi vào DB rồi ghi Kafka (hoặc ngược lại):
   T0: INSERT INTO orders ...        ← COMMIT vào DB thành công
   T1: producer.send("order.created") ← **CRASH** ở đây
   → DB có order, Kafka KHÔNG có event  → downstream không bao giờ biết   (MẤT EVENT)
   → hoặc ngược lại: Kafka có event, DB không có order (MẤT DATA)
   → 2PC giữa DB và Kafka là giải pháp rất đắt và Kafka không hỗ trợ tốt
```

**Giải pháp 1 — Outbox pattern (dùng khi bạn tự viết code):**

```sql
CREATE TABLE outbox (
  id           BIGSERIAL PRIMARY KEY,
  aggregate_id VARCHAR(64)  NOT NULL,   -- ví dụ: orderId
  event_type   VARCHAR(64)  NOT NULL,
  payload      JSONB        NOT NULL,
  created_at   TIMESTAMPTZ  NOT NULL DEFAULT now(),
  published    BOOLEAN      NOT NULL DEFAULT false
);
CREATE INDEX idx_outbox_unpublished ON outbox (id) WHERE published = false;
```

| Bước | Thao tác |
|---|---|
| 1 | `BEGIN; INSERT INTO orders ...; INSERT INTO outbox ...; COMMIT;` — **cùng 1 transaction DB** |
| 2 | Một **relay process** (hoặc CDC) đọc outbox chưa publish → `send` lên Kafka → đánh dấu `published=true` |
| 3 | Nếu relay crash → đọc lại → có thể **gửi lại** → **trùng** → consumer phải idempotent |

> **Bản chất:** Outbox **không giải quyết trùng, chỉ giải quyết mất**. Đổi "mất" (inconsistency) lấy "trùng" (duplicate) — vì **trùng thì xử lý được, mất thì không**. Đây là nguyên tắc thiết kế quan trọng: **luôn ưu tiên at-least-once + idempotent consumer hơn at-most-once**.
> **Đánh đổi:** có độ trễ (phải đợi relay poll, vài giây); bảng outbox phải được dọn (partition theo thời gian); cần cơ chế đánh dấu published an toàn.

**Giải pháp 2 — Debezium CDC (không cần viết relay):**

Debezium đọc **WAL/binlog** của DB (Postgres logical replication, MySQL binlog) → phát event thay đổi lên Kafka tự động. Transaction commit ở DB → event tương ứng xuất hiện trên Kafka.

| | Outbox tự viết | Debezium CDC |
|---|---|---|
| Độ trễ | Vài giây (poll) | **Gần như tức thì** (đọc WAL) |
| Code phải viết | Phải sửa mọi service để insert outbox | **Không sửa app** (chỉ cần app insert vào DB) |
| Rủi ro bỏ sót | Dễ quên insert outbox ở 1 chỗ | Thấp hơn |
| Phụ thuộc | Chỉ DB | Phụ thuộc **logical replication** (Postgres) / binlog (MySQL) |

> **Bản chất:** CDC bỏ qua bước "ghi event" bằng tay — nó **suy ra** event từ chính thay đổi dữ liệu. Vì thay đổi DB là **nguồn sự thật duy nhất**, không thể "quên" phát event. Đây là lý do CDC được coi là chuẩn vàng cho outbox.
> **Đánh đổi:** phụ thuộc hạ tầng DB (cần slot/WAL), schema phải tương thích (Debezium đọc được nhiều kiểu), và bạn **mất quyền kiểm soát nội dung event** (phải đọc lại từ DB để thêm metadata).

**`isolation.level` — 2 mức:**

| | `read_uncommitted` (mặc định) | `read_committed` |
|---|---|---|
| Thấy record của transaction **đang mở**? | ✅ Thấy | ❌ **Ẩn** |
| Thấy record của transaction **bị abort**? | ✅ Thấy | ❌ Không bao giờ thấy |
| Độ trễ | Thấp nhất | Có thể **bị chặn** bởi transaction treo |
| Dùng khi | Không dùng transaction | Dùng transaction / cần tính đúng |

### 1.11 Kafka Connect & Schema Registry

**1) Kafka Connect là gì?**

Framework chạy **connector** để đẩy dữ liệu vào/ra Kafka mà **không viết code**:

| Loại | Nguồn → | Ví dụ |
|---|---|---|
| **Source connector** | DB/queue → Kafka | MySQL CDC (Debezium), MongoDB, S3, JDBC, Kafka Connect REST API |
| **Sink connector** | Kafka → đích | Elasticsearch, S3, BigQuery, PostgreSQL, JMS |

| Khái niệm | Giải thích |
|---|---|
| **Connector** | 1 plugin (jar) |
| **Task** | 1 instance đang chạy của connector → **1 task = 1 đơn vị parallelism**. Connector có thể có **nhiều task** → mỗi task đọc 1 tập partition |
| **Offset storage** | Kafka Connect lưu offset vào **internal topic `connect-offsets`** (compacted) → khi restart, tiếp tục đúng chỗ, không đọc lại từ đầu |
| **Converter** | Chuyển đổi byte ↔ object (Avro/JSON/String) |
| **Exactly-once support** | Connect hỗ trợ `exactly.once.source.support=transactional` cho **source connector** dùng Kafka transaction |

**Schema Registry — vì sao cần:**

Kafka chỉ lưu **byte**. Nếu producer đổi format message mà consumer chưa deploy → consumer **crash hoặc đọc rác**. Schema Registry lưu **schema** của message và **kiểm tra tương thích** trước khi cho phép ghi.

| Định dạng | Ghi chú |
|---|---|
| **Avro** | Nhị phân, **có schema**, compact nhất, hỗ trợ tốt nhất |
| **Protobuf** | Nhị phân, có schema |
| **JSON Schema** | Text, dễ đọc |

**4 mức tương thích (compatibility):**

| Mức | Quy tắc | Ví dụ |
|---|---|---|
| **BACKWARD** | Consumer mới đọc được data của producer cũ | Xoá field (có default) ✅ · Thêm field ✅ · Đổi kiểu ❌ |
| **FORWARD** | Consumer cũ đọc được data của producer mới | Thêm field ✅ (bỏ qua) |
| **FULL** | Cả 2 chiều | **Nghiêm ngặt nhất** — dùng khi nhiều team đọc chung topic |
| `NONE` | Không kiểm tra | ❌ Không dùng production |

> **Bản chất:** Schema Registry không "lưu message" — nó lưu **schema đã đăng ký** và áp dụng rule tương thích khi producer đăng ký schema mới. Nếu schema mới **vi phạm** rule → đăng ký bị **từ chối** → producer nhận lỗi → **không** ghi được message vi phạm. Đây là "**schema guard**" ở tầng contract.
> **Đánh đổi:** mỗi message mang theo **schema ID** (4 byte) + có thể payload có schema → tăng kích thước. Bù lại: consumer không cần code riêng cho từng version, và **không bao giờ** đọc nhầm format.

### 1.12 Điều chỉnh hiệu năng

**Producer:**

| Tham số | Mặc định | Tác dụng | Khi nào tăng/giảm |
|---|---|---|---|
| `linger.ms` | `5` | Chờ gom batch | **Tăng** (5→20) khi throughput thấp & chấp nhận latency. **Giảm** (→0) khi cần latency thấp |
| `batch.size` | `16384` | Kích thước batch | **Tăng** (→64KB/128KB) khi message nhỏ & throughput thấp |
| `compression.type` | `none` | Codec nén | **Bật `lz4` hoặc `zstd`** — thường giảm network + disk 3–10x, giảm throughput chút |
| `buffer.memory` | `33554432` (32MB) | RAM accumulator | **Tăng** nếu thấy `BufferExhaustedException`; nhớ `send()` sẽ block |
| `max.in.flight.requests.per.connection` | `5` | Số request chưa nhận ack | Giữ `≤5` khi bật idempotence. Giảm về `1` nếu **tắt** idempotence và cần strict ordering |
| `acks` | `all` | Mức bền vững | `all` cho dữ liệu quan trọng; `1` cho log/telemetry |
| `retries` | `2147483647` | Số lần retry | Giữ mặc định (idempotence cần `>0`) |
| `delivery.timeout.ms` | `120000` | Tổng thời gian chờ ack | Tăng nếu broker chậm; **giảm** nếu cần fail nhanh (deadline nghiệp vụ) |
| `request.timeout.ms` | `30000` | Timeout 1 request | |
| `max.block.ms` | `60000` | Chờ khi buffer đầy / metadata chưa có | Giảm nếu muốn fail nhanh thay vì block thread |
| `transactional.id` | `null` | Định danh transaction | Bắt buộc khi dùng transaction; **phải duy nhất** theo vai trò |

**Consumer:**

| Tham số | Mặc định | Tác dụng | Khi nào điều chỉnh |
|---|---|---|---|
| `max.poll.records` | `500` | Số record/1 lần poll | **Giảm** (→100) nếu xử lý lâu, sợ vượt `max.poll.interval.ms` |
| `fetch.min.bytes` | `1` | Số byte tối thiểu để broker gộp response | **Tăng** (→64KB) khi lag cao & consumer xử lý nhanh → ít round-trip hơn |
| `max.partition.fetch.bytes` | `1048576` (1MB) | Max bytes/partition/1 fetch | Tăng nếu message lớn; **phải ≥** `max.message.bytes` broker |
| `max.poll.interval.ms` | `300000` | Hạn chót giữa 2 lần poll | Tăng nếu xử lý lâu; giảm để phát hiện chết nhanh |
| `session.timeout.ms` | `45000` | Đợi heartbeat | |
| `auto.offset.reset` | `latest` | Vượt offset → đọc từ đâu | **Luôn đặt rõ**: `earliest` (rebuild) hoặc `latest` (chỉ việc mới) |
| `isolation.level` | `read_uncommitted` | Có đọc record chưa commit không | `read_committed` khi dùng transaction |
| `group.instance.id` | `null` | Static membership | Đặt = pod name để tránh rebalance khi restart |

**Broker:**

| Tham số | Mặc định | Tác dụng | Khi nào điều chỉnh |
|---|---|---|---|
| `num.partitions` | `1` | Partition/topic mới | **Tăng** (12–48) — đây là tham số duy nhất **tăng được sau** (tăng partition có thể làm giảm key-to-partition mapping → cần cân nhắc) |
| `log.retention.hours` | `168` | Giữ message | Giảm để tiết kiệm disk; tăng cho audit |
| `log.segment.bytes` | `1073741824` (1GB) | Kích thước segment | Giảm (→256MB) nếu retention theo thời gian cần chính xác hơn |
| `min.insync.replicas` | `1` | Ngưỡng ISR | **Đặt `2`** (hoặc 3 với RF=5) cho dữ liệu quan trọng |
| `default.replication.factor` | `1` | RF của topic mới | **Đặt `3`** — không bao giờ để mặc định trong production |
| `group.initial.rebalance.delay.ms` | `3000` | Chờ member join | Tăng lên 5000 nếu group lớn & thấy rebalance lặp |
| `log.retention.check.interval.ms` | `300000` | Chu kỳ quét retention | |
| `offsets.topic.replication.factor` | `3` | RF `__consumer_offsets` | **Đặt 3+** — mất topic này = mất vị trí consumer = đọc lại toàn bộ |
| `transaction.state.log.min.isr` | `2` | ISR cho `__transaction_state` | Giữ mặc định |

> 💡 **Nguyên tắc chỉnh hiệu năng:** đừng chỉnh tùy tiện. **Đo trước**: metrics `BytesInPerSec`, `BytesOutPerSec`, `RequestHandlerAvgIdlePercent`, `IsrShrinksPerSec`, `UnderReplicatedPartitions`, consumer lag. Chỉnh theo thứ tự: **(1) compression → (2) batching (linger/batch.size) → (3) partition count → (4) broker resources**.

### 1.13 Lag & vận hành

**1) Lag là gì?**

```
lag (partition) = High Watermark − committed offset
```

| Thành phần | Ý nghĩa |
|---|---|
| **High Watermark** | Offset lớn nhất đã được replicate tới **mọi** replica trong ISR |
| **Committed offset** | Offset mà consumer group đã **xác nhận xử lý xong** |
| **Log end offset (LEO)** | Offset lớn nhất đã ghi vào leader (chưa chắc đã replicate) |
| **Current position** | Offset consumer **đang đọc** (chưa commit) |

> **Bản chất:** lag đo **độ trễ** của hệ thống, không phải "còn bao nhiêu message". Nó là **độ chênh giữa cái đã vào log và cái đã xử lý xong**. Vì thế: consumer xử lý nhanh nhưng commit chậm → lag vẫn tăng. Đây là lý do phải commit **ngay sau khi xử lý**, không để batch commit tích tụ.

**2) Vì sao lag lại quan trọng nhất trong vận hành?**

Vì Kafka **không tự báo lỗi** khi consumer chậm. Broker vẫn nhận, vẫn replicate, vẫn ổn. Chỉ khi lag vượt **retention window** thì message bị xoá → consumer đọc offset đã bị xoá → `OffsetOutOfRangeException` → **mất dữ liệu vĩnh viễn**. Đây là hiện tượng **"silent data loss"** — nguy hiểm nhất trong Kafka.

**3) Bảng nguyên nhân lag tăng & cách xử lý:**

| Triệu chứng | Nguyên nhân | Cách kiểm tra | Cách sửa |
|---|---|---|---|
| Lag tăng đều, consumer chưa hết kịp | **Tốc độ xử lý < tốc độ produce** | So `RecordsPerSec` (producer) vs `RecordsConsumedPerSec` | Tăng consumer (cần partition ≥ số consumer), tăng `max.poll.records`, tối ưu logic xử lý |
| Lag nhảy vọt rồi giảm | **Rebalance** (deploy, consumer chết) | `kafka-consumer-groups.sh --describe` xem `CONSUMER-ID` trống → đang rebalance | Static membership + cooperative assignor + rolling deploy |
| Lag tăng dần theo thời gian, **một partition** nóng | **Hot key** | Xem lag theo partition: 1 partition cao, phần còn lại = 0 | Đổi cách đặt key / tách topic |
| Lag tăng, consumer **không restart** | Xử lý chậm (API ngoài, DB chậm) | Thread dump, latency của downstream | Tăng `max.poll.interval.ms`, giảm `max.poll.records`, cache, bất đồng bộ hoá phần chậm |
| Lag = 0 nhưng **mất message** | Consumer **crash liên tục** (đã bị kick) | Log consumer, `OffsetOutOfRangeException` | Xem lý do kick: vượt `max.poll.interval.ms` |
| Lag tăng sau khi **tăng partition** | Consumer chưa scale theo | Số consumer < số partition | Thêm consumer instance |
| Lag tăng và **không giảm** dù consumer đã thêm | Tất cả consumer đang bị kick/rebalance loop | `--describe` + broker log | Tìm consumer chậm, tăng `max.poll.interval.ms` |

**Công cụ vận hành:**

| Công cụ | Dùng để |
|---|---|
| `kafka-consumer-groups.sh --describe` | Xem lag theo partition, consumer id, host |
| `kafka-consumer-groups.sh --reset-offsets` | Reset offset (đầu/cuối/timestamp) |
| `kafka-get-offsets.sh --time -1` | Xem end offset (LEO) của partition — bọc `kafka-run-class.sh org.apache.kafka.tools.GetOffsetShell` |
| **kafka-lag-exporter** | Export lag ra Prometheus → Grafana |
| **JMX** (`kafka.server:type=BrokerTopicMetrics`) | Metrics broker: bytes in/out, request latency, ISR shrink |
| **Cruise Control** (LinkedIn) | Theo dõi & quản lý partition, rebalance tự động |
| **Confluent Control Center / AKHQ** | UI quản lý cluster |

**Metric nên cảnh báo (alert rules):**

| Metric | Ngưỡng gợi ý | Mức độ |
|---|---|---|
| Consumer lag (per group) | > 100.000 hoặc tăng liên tục 15 phút | 🔴 |
| `UnderReplicatedPartitions` | > 0 trong 5 phút | 🔴 |
| `IsrShrinksPerSec` | > 0 | 🟠 |
| `OfflinePartitionsCount` | > 0 | 🔴 |
| Request latency p99 | > 100ms (broker), > 20ms (client) | 🟠 |
| `Producer` errors / `TimeoutException` | > 0 | 🔴 |

### 1.14 Anti-pattern & so sánh với hệ thống khác

**Anti-pattern — 8 lỗi phổ biến:**

| # | Anti-pattern | Tại sao sai | Hậu quả |
|---|---|---|---|
| 1 | **Dùng Kafka làm database** | Không có index phức tạp, không query được, không có transaction xuyên topic, không có unique constraint | Dữ liệu bị "chôn" trong log, không truy vấn được; phải xoá và viết lại |
| 2 | **Topic quá nhiều** (hàng trăm topic nhỏ) | Mỗi topic = 1+ partition × (leader + follower) + file + index → **file descriptor bùng**; broker chậm, metadata phình | Broker không ổn định, restart lâu |
| 3 | **Message quá nhỏ** (vài chục byte) | Overhead của record header + metadata + syscall per batch > payload | Throughput thấp, disk tốn |
| 4 | **Dùng Kafka làm RPC** (request → response) | Kafka là **one-way broadcast**, không có correlation ID chuẩn, không có timeout/reply, độ trễ cao hơn RPC | Request treo, không kiểm soát được |
| 5 | **Không set key** cho event cần ordering | Mỗi record rơi partition khác → mất thứ tự | Bug nghiệp vụ khó truy (vd: "đã thanh toán" đến trước "đã tạo đơn") |
| 6 | **Consumer chậm làm nghẽn cả hệ thống** | Lag tích tụ → đủ lâu → message bị xoá theo retention → mất dữ liệu | Mất dữ liệa âm thầm |
| 7 | **Để `acks=0` cho dữ liệu tài chính** | Fire-and-forget, mất ngay | Mất đơn hàng, mất giao dịch |
| 8 | **Tăng partition vô tội vạ** | File descriptor, metadata, rebalance cost, memory consumer | Broker chết dưới tải |
| 9 | **Không có DLQ / retry** | 1 message lỗi → consumer retry vô hạn → **cả partition bị chặn** (nếu consumer đơn) | **Stuck partition** — toàn bộ flow đứng |
| 10 | **Tin vào Kafka cho "exactly-once" tuyệt đối** | Chỉ đúng trong phạm vi Kafka | Mất dữ liệu khi ghi DB ngoài |

**Bảng so sánh Kafka vs RabbitMQ vs Pulsar vs SQS vs Redis Streams:**

| Tiêu chí | **Kafka** | **RabbitMQ** | **Pulsar** | **AWS SQS** | **Redis Streams** |
|---|---|---|---|---|---|
| Mô hình | **Pull, log** | Push, queue | **Pull, log** (bookkeeper) | Push (poll API) | Pull, stream (radix tree) |
| Message bị xoá khi đọc? | ❌ **Không** (giữ theo retention) | ✅ Có (ack → xoá) | ❌ Không | ✅ Có | ❌ Không (giữ theo `MAXLEN`) |
| **Replay** | ✅ Tự nhiên (offset = 0) | ❌ Không | ✅ | ❌ Không | ✅ (XDEL/XRANGE) |
| Nhiều consumer độc lập | ✅ (khác group) | ✅ (exchange fanout, nhưng "consume" là destructive) | ✅ | ❌ (mỗi msg 1 consumer) | ✅ |
| **Ordering** | Chỉ trong 1 partition | Chỉ 1 queue, không parallel | Chỉ trong 1 partition | Không (standard queue) | Có (theo ID, đơn giản hơn) |
| **Exactly-once** | ✅ (trong phạm vi Kafka, có transaction) | ❌ | ⚠️ | ❌ | ❌ |
| **Độ trễ** | ms (thấp hơn broker-centric nhờ batching) | µs–ms (rất thấp) | ms | ms–hàng chục ms | µs–ms (rất thấp) |
| Throughput | **Rất cao** (hàng trăm MB/s, ngang scale ngang) | Trung bình (~10–50k msg/s) | Rất cao | Cao (nhưng có quota) | Cao (nhưng phụ thuộc RAM) |
| **Quản lý vận hành** | **Nặng** (phải tự scale, monitor lag) | Nhẹ | **Nặng hơn Kafka** (nhiều thành phần) | **Không** (managed) | Nhẹ (đã có Redis) |
| Message tối đa | ~1MB mặc định (`message.max.bytes` = 1.048.588) | 128MB | Không giới hạn (streaming) | 256KB (FIFO: 256KB) | 512MB |
| **Use case** | **Event streaming, log, CDC, streaming analytics, replay** | **Work queue, RPC, task distribution** | Streaming + multi-tenancy + tiered storage (Cloud) | **Job queue đơn giản, không muốn vận hành** | Cache + stream nhỏ, độ trễ thấp, đã có Redis |

> **Cách trả lời khi hỏi "Kafka hay RabbitMQ?":**
> *"Nếu cần **replay**, **nhiều consumer độc lập** đọc cùng dữ liệu, **ordering theo key**, và chấp nhận vận hành cluster → Kafka. Nếu cần **work queue đơn giản**, **route theo key/exchange**, độ trễ cực thấp, và không muốn tự vận hành → RabbitMQ. Nếu đã có hạ tầng AWS và chỉ cần job queue → SQS."*
> **Điểm mấu chốt cần nói:** RabbitMQ **xoá message sau khi ack**; Kafka **giữ lại theo retention**. Đó là khác biệt bản chất, không phải khác biệt tính năng.
---

## PHẦN 2: BÀI TẬP TÌNH HUỐNG (KF1–KF7)

> Mỗi bài 90–150 phút. **Chạy thật** với Docker Kafka 4.4 ở đầu file, đừng chỉ "nghe có vẻ đúng".
> Lưu code vào `answers/KFx.java`.
> **Rubric:** hiểu & giải thích đúng bản chất 4 · code chạy đúng 3 · xử lý lỗi/cạnh 2 · trả lời phỏng vấn 1.

---

## KF1 — Hệ thống đặt vé: ordering theo khách hàng + idempotent consumer ★★★
`Kỹ thuật: key-based partitioning · ordering trong partition · idempotent consumer · commit sau xử lý`

### Bối cảnh

Sàn vé tàu hoành đông phát hành vé online. Mỗi lần khách đặt/đổi/hủy vé, hệ thống phát **event** sang topic `dat-ve.events`. Hệ thống bên dưới (chấm điểm khách hàng, chương trình khuyến mãi, thông báo) đọc topic này. Yêu cầu nghiệp vụ: **với cùng một khách hàng, các event phải được xử lý đúng thứ tự** (không được xử lý "đã hủy vé" trước "đã đặt vé"). Đồng thời, broker có thể **gửi lại** message khi consumer restart giữa chừng → consumer **không được xử lý trùng** (nếu xử lý trùng, khách bị trừ 2 lần điểm).

### Yêu cầu

1. Producer gửi event với **key = `customerId`** → mọi event của 1 khách rơi vào **cùng 1 partition** → giữ thứ tự.
2. Producer cấu hình `acks=all`, `enable.idempotence=true`, `compression.type=lz4`, và **gọi `.get()`** trên future để không nuốt lỗi.
3. Consumer: `enable.auto.commit=false`, `auto.offset.reset=earliest`, `group.id` cố định.
4. Consumer xử lý **idempotent**: giữ tập `eventId` đã xử lý; gặp event lặp → **bỏ qua nhưng vẫn phải tiến offset**.
5. Consumer **commit offset sau khi xử lý xong cả batch** (không commit từng record).
6. In ra `partition` + `offset` của mỗi record để **chứng minh** 3 khách hàng khác nhau nằm ở 3 partition khác nhau, còn 5 event của cùng 1 khách nằm cùng partition và **offset tăng dần**.
7. Xử lý 1 case lỗi: **1 event "PAYMENT_FAILED"** → consumer **không** báo lỗi ra ngoài (không làm hỏng cả partition), chỉ ghi log bỏ qua.
8. In ra tổng số event **đã xử lý thực sự** và số event **bị bỏ qua do trùng** → tỉ lệ phải khớp.

### Code mẫu / khung khởi tạo

```java
import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.CloseOptions;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.clients.producer.RecordMetadata;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;

import java.time.Duration;
import java.util.List;
import java.util.Properties;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutionException;

public class KF1VeMayDatVe {

    // ====================== DOMAIN ======================
    /** eventId: định danh duy nhất, dùng để dedup. customerId: khóa phân vùng. */
    record BookingEvent(String eventId, String customerId, String bookingId, String status, long eventTime) {}

    static final String TOPIC = "dat-ve.events";

    // ====================== PRODUCER ======================
    static final class BookingProducer implements AutoCloseable {
        private final KafkaProducer<String, String> producer;

        BookingProducer(String bootstrapServers) {
            Properties p = new Properties();
            p.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
            p.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
            p.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
            p.put(ProducerConfig.ACKS_CONFIG, "all");
            p.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");
            p.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "lz4");
            p.put(ProducerConfig.LINGER_MS_CONFIG, "5");
            this.producer = new KafkaProducer<>(p);
        }

        void send(BookingEvent e) {
            // value giả lập JSON: eventId|customerId|bookingId|status
            String value = String.join("|", e.eventId(), e.customerId(), e.bookingId(), e.status());
            // KEY = customerId → cùng khách luôn vào cùng partition → giữ thứ tự
            ProducerRecord<String, String> record = new ProducerRecord<>(TOPIC, e.customerId(), value);
            try {
                // TODO 1: gửi record và BẮT LỖI bằng .get() (nếu không gọi .get(), lỗi bị nuốt im lặng)
                // Gợi ý: RecordMetadata md = producer.send(record).get();
                //         in ra md.partition() + md.offset() để quan sát ordering
                producer.send(record).get();
            } catch (InterruptedException ex) {
                Thread.currentThread().interrupt();
                throw new IllegalStateException("Bị gián đoạn khi gửi event", ex);
            } catch (ExecutionException ex) {
                throw new IllegalStateException("Gửi event thất bại: " + e.eventId(), ex);
            }
        }

        @Override
        public void close() {
            producer.close(Duration.ofSeconds(5));
        }
    }

    // ====================== CONSUMER ======================
    static final class IdempotentConsumer implements AutoCloseable {
        private final KafkaConsumer<String, String> consumer;
        /** Lưu eventId đã xử lý → chống xử lý trùng. Trong production nên dùng Redis/DB, không dùng RAM. */
        private final Set<String> processedEventIds = ConcurrentHashMap.newKeySet();
        int processed = 0;
        int skippedDuplicate = 0;

        IdempotentConsumer(String bootstrapServers, String groupId) {
            Properties p = new Properties();
            p.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
            p.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
            p.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
            p.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
            p.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");   // commit thủ công
            p.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
            p.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "100");
            this.consumer = new KafkaConsumer<>(p);
        }

        void run(Duration duration) {
            consumer.subscribe(List.of(TOPIC));
            long deadline = System.nanoTime() + duration.toNanos();
            while (System.nanoTime() < deadline) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                if (records.isEmpty()) {
                    continue;
                }
                for (ConsumerRecord<String, String> r : records) {
                    String[] parts = r.value().split("\\|");
                    String eventId = parts[0];
                    String customerId = parts[1];
                    String status = parts[3];

                    // TODO 2: DEDUP — nếu processedEventIds đã chứa eventId thì BỎ QUA xử lý
                    //         (nhưng vẫn phải để offset tiến tục — commit ở TODO 4 sẽ lo)
                    // TODO 3: xử lý event — ví dụ trừ điểm khách hàng, in log.
                    //         Nếu status == "PAYMENT_FAILED" thì chỉ log, KHÔNG throw
                    //         (một event lỗi không được làm hỏng cả partition)
                    // TODO 4: đánh dấu eventId đã xử lý (processedEventIds.add(eventId))
                    // TODO 5: in ra partition + offset + customerId + eventId để CHỨNG MINH ordering
                    System.out.printf("[p=%d off=%d] khách=%s event=%s status=%s%n",
                            r.partition(), r.offset(), customerId, eventId, status);
                }
                // TODO 6: COMMIT offset SAU KHI đã xử lý xong cả batch (commitSync)
                //         -> đây là mức "at-least-once": crash giữa lúc xử lý và lúc commit
                //            sẽ khiến consumer đọc lại → nhưng TODO 2 sẽ dedup giúp
            }
        }

        @Override
        public void close() {
            // Kafka 4.2+: close(Duration) đã deprecated → dùng CloseOptions.timeout(...)
            // (Kafka 4.0/4.1 thì dùng lại consumer.close(Duration.ofSeconds(5)))
            consumer.close(CloseOptions.timeout(Duration.ofSeconds(5)));
        }
    }

    // ====================== MAIN ======================
    public static void main(String[] args) throws Exception {
        String bootstrap = args.length > 0 ? args[0] : "localhost:9092";

        // --- Bước 1: tạo topic trước (không bật auto.create trong production)
        // kafka-topics.sh --bootstrap-server localhost:9092 --create --topic dat-ve.events \
        //   --partitions 3 --replication-factor 1

        // --- Bước 2: produce
        int soKhach = 3, soEventMoiKhach = 5;
        try (BookingProducer producer = new BookingProducer(bootstrap)) {
            for (int c = 1; c <= soKhach; c++) {
                for (int i = 1; i <= soEventMoiKhach; i++) {
                    String customerId = "KH00" + c;
                    String status = (c == 1 && i == 3) ? "PAYMENT_FAILED" : "CREATED";
                    producer.send(new BookingEvent(
                            "EVT-" + c + "-" + i, customerId, "VE-" + c + "-" + i,
                            status, System.currentTimeMillis()));
                }
            }
        }

        // --- Bước 3: consume (chạy lần 1 rồi chạy lại với CÙNG group.id để thấy dedup)
        try (IdempotentConsumer consumer = new IdempotentConsumer(bootstrap, "cham-diem-khach-hang")) {
            consumer.run(Duration.ofSeconds(15));
            System.out.println("Đã xử lý=" + consumer.processed + ", bỏ qua do trùng=" + consumer.skippedDuplicate);
        }
    }
}
```

### Gợi ý tiếp cận

- **Ordering**: chỉ cần **1 quyết định** — đặt `key = customerId` khi tạo `ProducerRecord`. Partition nào thì broker lo; bạn chỉ cần biết `murmur2(key) % numPartitions`.
- **Dedup**: dùng `Set<String>` (`ConcurrentHashMap.newKeySet()`) với `add()` trả về `true` nếu mới thêm → dùng kết quả `add` làm cờ "mới hay cũ", không cần `contains` + `add` (race).
- **Commit**: gọi `consumer.commitSync()` **một lần sau vòng lặp xử lý**, không gọi trong vòng lặp record (nhiều round-trip, chậm).
- **Test thứ tự**: in `partition` + `offset`. Với 3 khách, kỳ vọng **3 partition khác nhau**; với 5 event cùng khách → **cùng partition, offset tăng dần**.
- **Test dedup**: chạy `main` **2 lần** với **cùng** `group.id` → lần 2 consumer đọc lại từ offset đã commit... (để chứng minh dedup bạn cần **reset offset** về 0 bằng `kafka-consumer-groups.sh --reset-offsets --to-earliest`, rồi chạy lại → lần này event cũ bị bỏ qua).

### Câu hỏi phỏng vấn kèm theo

1. Nếu bỏ `key = customerId` (gửi `null`), chuyện gì xảy ra với thứ tự? → **Đáp án tốt:** mỗi event rơi partition khác nhau (sticky partitioner chỉ gom theo batch, không đảm bảo quan hệ thứ tự giữa các event của cùng khách) → mất ordering → bug kiểu "đã hủy vé" đến trước "đã đặt vé".
2. `max.in.flight.requests.per.connection = 5` có làm mất ordering không? → **Đáp án tốt:** Không, **vì** idempotence dùng sequence number để phát hiện và loại bỏ bản ghi trùng, đồng thời broker giữ đúng thứ tự sequence trong partition. Chỉ khi **tắt** idempotence thì `max.in.flight > 1` mới có thể gây **reorder**.
3. Tại sao commit **sau** khi xử lý lại sinh **trùng**, còn commit **trước** lại sinh **mất**? → **Đáp án tốt:** commit trước → offset đã đi trước, crash là mất message vĩnh viễn; commit sau → offset chưa đi, consumer đọc lại và xử lý lần 2. Vì vậy chọn **at-least-once + idempotent consumer**, đừng chọn at-most-once.
4. Topic có 3 partition nhưng bạn chạy 5 consumer trong cùng group thì chuyện gì xảy ra? → **Đáp án tốt:** 2 consumer **idle** (một partition chỉ được gán cho 1 consumer), 3 consumer hoạt động. Tăng partition để tận dụng hết consumer.
5. Nếu 2 khách hàng có cùng `customerId` (do merge profile), hệ quả? → **Đáp án tốt:** vẫn 1 partition, không sai ordering, nhưng **hot partition** nếu profile đó có lượng event lớn → cần sharding key.

### Tiêu chí chấm

- Producer **gọi `.get()`** (hoặc callback kiểm tra lỗi) — không nuốt lỗi.
- **Key = customerId** trong `ProducerRecord` → in ra bằng chứng 3 khách ở 3 partition khác nhau.
- Consumer **tắt auto-commit** và **commit 1 lần sau cả batch**.
- Dedup hoạt động: chạy lại với offset reset về `earliest` → số "bỏ qua do trùng" = số event cũ.
- Event `PAYMENT_FAILED` **không làm hỏng** vòng lặp consumer.
- Giải thích được: tại sao ordering chỉ trong partition, tại sao at-least-once + dedup là lựa chọn đúng, và đánh đổi của nó.

---

## KF2 — Outbox pattern: đặt hàng + phát event không mất, không sai thứ tự ★★★★

`Kỹ thuật: transactional outbox · dual-write problem · CDC/Debezium · at-least-once + idempotent`

### Bối cảnh

Sàn food-delivery. `OrderService.placeOrder()` phải (1) ghi đơn vào DB PostgreSQL và (2) phát event `order.created` lên Kafka để các service khác (bếp, giao hàng, điểm thưởng) xử lý. Hiện tại team làm **naive**: `insert order` → `producer.send(...)`. Hệ quả đã xảy ra sự cố thật: **một lần server crash sau khi insert DB nhưng trước khi send Kafka** → đơn có trong DB nhưng bếp **không bao giờ nhận được** đơn → khách đã thanh toán mà không có đồ ăn. Bạn được giao sửa triệt để.

### Yêu cầu

1. Viết **SQL schema**: bảng `orders` + bảng `outbox` (có index trên phần chưa publish), và giải thích vì sao index là **partial index**.
2. Viết `OrderService.placeOrder()`: `INSERT orders` + `INSERT outbox` **trong cùng 1 transaction DB**. Nếu insert outbox lỗi → phải `rollback` cả đơn (không được để đơn mà không có event).
3. Viết `OutboxRelay`: đọc các dòng outbox chưa publish → `send` lên Kafka → đánh dấu `published=true`.
4. Relay phải **an toàn khi crash giữa lúc send và lúc đánh dấu published** → chấp nhận **gửi trùng**, giải thích rõ tại sao đây là đánh đổi đúng (at-least-once) và cần **idempotent consumer** ở phía nhận.
5. `event_id` phải **deterministic** (sinh từ `orderId`, không random) để consumer bên nhận dedup được. Giải thích vì sao.
6. Thiết kế để **không có 2 relay chạy song song** gửi cùng 1 dòng → nêu 2 cách (`SELECT ... FOR UPDATE SKIP LOCKED` hoặc `claim` bằng cập nhật trạng thái).
7. Nêu **phương án thay thế bằng Debezium CDC**: khi nào nên dùng, đánh đổi gì.
8. Viết **bằng chứng**: mô tả cách bạn chứng minh (bằng test hoặc log) rằng **không có trường hợp nào đơn có trong DB mà không có event trên Kafka**.

### Code mẫu / khung khởi tạo

```sql
-- ============ SCHEMA ============
CREATE TABLE orders (
  id           BIGSERIAL PRIMARY KEY,
  order_id     VARCHAR(64)  NOT NULL UNIQUE,
  customer_id  VARCHAR(64)  NOT NULL,
  total_amount BIGINT       NOT NULL,
  status       VARCHAR(32)  NOT NULL DEFAULT 'CREATED',
  created_at   TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE TABLE outbox (
  id           BIGSERIAL PRIMARY KEY,
  event_id     VARCHAR(64)  NOT NULL UNIQUE,  -- deterministic: "ORDER:" || order_id
  aggregate_id VARCHAR(64)  NOT NULL,         -- order_id
  event_type   VARCHAR(64)  NOT NULL,         -- ORDER_CREATED
  topic        VARCHAR(128) NOT NULL,
  payload      JSONB        NOT NULL,
  published    BOOLEAN      NOT NULL DEFAULT false,
  created_at   TIMESTAMPTZ  NOT NULL DEFAULT now()
);

-- PARTIAL INDEX: chỉ index những dòng CHƯA publish → index nhỏ, index sạch sau khi publish
CREATE INDEX idx_outbox_pending ON outbox (id) WHERE published = false;
```

```java
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.serialization.StringSerializer;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.ArrayList;
import java.util.List;
import java.util.Properties;

public class KF2OutboxPattern {

    record Order(String orderId, String customerId, long totalAmount) {}

    static final String TOPIC = "order.events";

    // ====================== SERVICE ======================
    static final class OrderService {
        private final String jdbcUrl;
        private final String user;
        private final String password;

        OrderService(String jdbcUrl, String user, String password) {
            this.jdbcUrl = jdbcUrl;
            this.user = user;
            this.password = password;
        }

        /**
         * Đặt hàng + ghi outbox trong CÙNG 1 transaction.
         * Quy tắc bất di bất dịch: hoặc cả 2 thành công, hoặc cả 2 rollback.
         */
        void placeOrder(Order order) {
            try (Connection conn = DriverManager.getConnection(jdbcUrl, user, password)) {
                conn.setAutoCommit(false);
                try {
                    // TODO 1: INSERT INTO orders (order_id, customer_id, total_amount) VALUES (?,?,?)
                    try (PreparedStatement ps = conn.prepareStatement(
                            "INSERT INTO orders (order_id, customer_id, total_amount) VALUES (?,?,?)")) {
                        ps.setString(1, order.orderId());
                        ps.setString(2, order.customerId());
                        ps.setLong(3, order.totalAmount());
                        ps.executeUpdate();
                    }

                    // TODO 2: INSERT INTO outbox (event_id, aggregate_id, event_type, topic, payload)
                    //         event_id PHẢI deterministic: "ORDER:" + orderId
                    //         payload: JSON {"orderId":"...","customerId":"...","totalAmount":123}
                    // TODO 3: conn.commit()  — chỉ commit khi cả 2 lệnh thành công
                    // TODO 4: catch SQLException -> conn.rollback() rồi throw lại (giữ nguyên nguyên nhân)
                    //         Dùng try/catch để rollback TẤT CẢ các lỗi SQL
                    conn.commit();
                } catch (SQLException ex) {
                    conn.rollback();
                    throw ex;
                }
            } catch (SQLException ex) {
                throw new IllegalStateException("Đặt hàng thất bại", ex);
            }
        }
    }

    // ====================== RELAY ======================
    static final class OutboxRelay implements AutoCloseable {
        private final KafkaProducer<String, String> producer;
        private final String jdbcUrl;
        private final String user;
        private final String password;

        OutboxRelay(String jdbcUrl, String user, String password, String bootstrapServers) {
            this.jdbcUrl = jdbcUrl;
            this.user = user;
            this.password = password;
            Properties p = new Properties();
            p.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
            p.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
            p.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
            p.put(ProducerConfig.ACKS_CONFIG, "all");
            p.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");
            this.producer = new KafkaProducer<>(p);
        }

        /** Đọc tối đa 'limit' dòng outbox chưa publish, trả về danh sách. */
        private List<OutboxRow> loadPending(Connection conn, int limit) throws SQLException {
            List<OutboxRow> rows = new ArrayList<>();
            // TODO 5: SELECT id, event_id, aggregate_id, topic, payload FROM outbox
            //         WHERE published = false ORDER BY id LIMIT ?
            //         Gợi ý chống 2 relay chạy song song: dùng
            //         "FOR UPDATE SKIP LOCKED" để mỗi relay lấy được tập dòng KHÁC NHAU
            //         (PostgreSQL 9.5+)
            return rows;
        }

        /** Đánh dấu 1 dòng đã publish. */
        private void markPublished(Connection conn, long id) throws SQLException {
            // TODO 6: UPDATE outbox SET published = true WHERE id = ?
            try (PreparedStatement ps = conn.prepareStatement("UPDATE outbox SET published = true WHERE id = ?")) {
                ps.setLong(1, id);
                ps.executeUpdate();
            }
        }

        int relayOnce(int limit) {
            try (Connection conn = DriverManager.getConnection(jdbcUrl, user, password)) {
                conn.setAutoCommit(false);
                try {
                    List<OutboxRow> pending = loadPending(conn, limit);
                    for (OutboxRow row : pending) {
                        // TODO 7: producer.send(new ProducerRecord<>(row.topic(), row.aggregateId(), row.payload()))
                        //         rồi .get() để chắc chắn message đã nằm trên Kafka
                        // TODO 8: markPublished(conn, row.id())
                        //         ⚠️ Nếu crash GIỮA LÚC 7 và 8 → dòng chưa đánh dấu → gửi lại
                        //         → TRÙNG event. Đây là chấp nhận có chủ đích (at-least-once).
                        //         → Consumer bên nhận PHẢI idempotent, dedup bằng event_id.
                    }
                    conn.commit();
                    return pending.size();
                } catch (Exception ex) {
                    conn.rollback();
                    throw new IllegalStateException("Relay lỗi", ex);
                }
            } catch (SQLException ex) {
                throw new IllegalStateException("Relay lỗi", ex);
            }
        }

        @Override
        public void close() {
            producer.close();
        }
    }

    record OutboxRow(long id, String eventId, String aggregateId, String topic, String payload) {}

    public static void main(String[] args) throws Exception {
        String jdbc = args.length > 0 ? args[0] : "jdbc:postgresql://localhost:5432/orders";
        String bootstrap = args.length > 1 ? args[1] : "localhost:9092";

        // docker run -d --name pg -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:16

        OrderService service = new OrderService(jdbc, "postgres", "postgres");
        service.placeOrder(new Order("ORD-1001", "KH01", 250_000L));
        service.placeOrder(new Order("ORD-1002", "KH02", 180_000L));

        try (OutboxRelay relay = new OutboxRelay(jdbc, "postgres", "postgres", bootstrap)) {
            int n = relay.relayOnce(100);
            System.out.println("Đã relay " + n + " event từ outbox");
        }
    }
}
```

### Gợi ý tiếp cận

- **Dual write**: luôn nói rõ — *"ghi DB rồi ghi Kafka là 2 thao tác không atomic, không có 2PC giữa DB và Kafka, nên sẽ có 1 trong 2 trạng thái: DB có / Kafka không, hoặc ngược lại."*
- **Outbox**: chuyển bài toán "2 hệ thống" thành "1 hệ thống" (1 transaction DB) + 1 tiến trình relay. Đây là ý tưởng cốt lõi: **đổi consistency problem thành duplication problem** (dễ xử lý hơn nhiều).
- **Partial index**: `WHERE published = false` → index nhỏ dần theo thời gian, không phải index toàn bộ bảng.
- **Deterministic event_id**: `"ORDER:" + orderId` → consumer dedup bằng chính ID đó. Nếu random → không dedup được sau khi restart.
- **Chống 2 relay song song**: `SELECT ... FOR UPDATE SKIP LOCKED` (PostgreSQL) là cách chuẩn; cách đơn giản khác là thêm cột `claimed_by`/`claimed_at` và `UPDATE ... WHERE claimed_at IS NULL`.

### Câu hỏi phỏng vấn kèm theo

1. Outbox có đảm bảo **exactly-once** không? → **Đáp án tốt:** **Không.** Nó đảm bảo **at-least-once**. Relay crash giữa lúc gửi và lúc đánh dấu → gửi lại. Muốn exactly-once thật thì phải có transaction Kafka **và** consumer ở `read_committed` — nhưng khi ghi vào DB ngoài thì vẫn không được.
2. Nếu dùng **Debezium CDC** thay vì viết relay thì được gì, mất gì? → **Đáp án tốt:** Được độ trễ gần như tức thì (đọc WAL), không phải sửa code mọi service, không sợ "quên insert outbox". Mất: phụ thuộc logical replication/binlog, không kiểm soát được nội dung event (phải suy ra từ thay đổi DB), và thêm 1 thành phần vận hành.
3. Bảng `outbox` phình to thì xử lý sao? → **Đáp án tốt:** partition theo thời gian (theo `created_at` hoặc hash `order_id`), xoá dòng đã publish sau N ngày, index partial giúp index không phình.
4. Có cách nào **không** cần outbox mà vẫn không mất event không? → **Đáp án tốt:** Có — transactional CDC (đọc WAL trong cùng transaction với DB) là biến thể "outbox không cần bảng". Nhưng nguyên lý giống nhau: **mọi thay đổi phải đi qua một nguồn sự thật duy nhất**.
5. Tại sao đặt `event_id` deterministic lại quan trọng hơn việc consumer tự sinh id? → **Đáp án tốt:** Vì khi event bị gửi lại, consumer phải nhận ra "đây là cùng 1 sự kiện". ID phải **giống nhau giữa các lần gửi** mới dedup được. ID sinh ở consumer sẽ luôn khác → dedup vô dụng.

### Tiêu chí chấm

- `placeOrder` dùng **1 transaction** cho cả 2 bảng, có `rollback` khi lỗi.
- Giải thích được **dual-write problem** và vì sao outbox là câu trả lời (đổi mất → trùng).
- Relay **gọi `.get()`** trước khi đánh dấu `published` — thứ tự này đúng (đánh dấu trước = có thể mất event).
- `event_id` **deterministic** từ `orderId`.
- Có cơ chế chống **2 relay chạy song song** (`FOR UPDATE SKIP LOCKED` hoặc tương đương).
- Nêu được **Debezium CDC** như phương án thay thế kèm đánh đổi, và giải thích vì sao at-least-once + idempotent consumer là lựa chọn đúng.

---

## KF3 — Xử lý đơn hàng lỗi: retry topic + DLQ + backoff ★★★

`Kỹ thuật: Spring Kafka · DefaultErrorHandler · DeadLetterPublishingRecoverer · ExponentialBackOff`

### Bối cảnh

Consumer của sàn TMĐT nhận event `order.created` từ Kafka để trừ kho. Có khoảng **2% event lỗi** (tồn kho bị âm do race, service tồn kho đang bảo trì, dữ liệu sai định dạng). Nếu consumer retry vô hạn ngay lập tức → **1 partition bị kẹt** (consumer đơn không tiến được offset) → toàn bộ luồng đứng. Team cần: retry có **backoff**, retry **giới hạn số lần**, và sau cùng thì **đẩy sang DLQ** để con người xử lý, **không** làm chết partition.

### Yêu cầu

1. Dùng **Spring Kafka** với `@KafkaListener`.
2. Dùng `DefaultErrorHandler` + `DeadLetterPublishingRecoverer`:
   - Retry tối đa **3 lần** với **exponential backoff** (ví dụ `ExponentialBackOff` initial 1s, multiplier 2, max 10s).
   - Sau 3 lần → **publish sang DLQ topic** (tên gợi ý `order.created.DLT`).
   - DLQ message phải **giữ nguyên key** và **headers** có thông tin lỗi (`KafkaHeaders.DLT_EXCEPTION_MESSAGE`, `DLT_ORIGINAL_TOPIC`, `DLT_ORIGINAL_PARTITION`, `DLT_ORIGINAL_OFFSET`).
3. Phân biệt **2 loại lỗi**:
   - **Lỗi tạm thời** (DB timeout, service downstream 503) → retry được.
   - **Lỗi nghiệp vụ/nghiền** (JSON hỏng, thiếu trường bắt buộc, `IllegalArgumentException`) → **không retry** → đi thẳng DLQ (đừng đốt 3 lần retry vô ích).
4. Chứng minh **partition không bị kẹt**: xử lý lỗi 1 message không được làm các message sau trong cùng partition bị dừng lâu.
5. Cấu hình **container factory** sao cho:
   - `ackMode` phù hợp với cơ chế DLQ (giải thích vì sao chọn `RECORD` hay `BATCH`).
   - Có `CommonErrorHandler` (không dùng `DefaultErrorHandler` rời rạc).
6. Viết **consumer cho DLQ**: lưu vào bảng `dead_letter` trong DB để con người xử lý, kèm nút "replay" (đẩy lại message gốc về topic chính).
7. Giải thích: nếu **consumer không configure error handler** mặc định thì chuyện gì xảy ra với message lỗi?

### Code mẫu / khung khởi tạo

```java
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.DefaultKafkaConsumerFactory;
import org.springframework.kafka.core.DefaultKafkaProducerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.core.ProducerFactory;
import org.springframework.kafka.listener.CommonErrorHandler;
import org.springframework.kafka.listener.ContainerProperties;
import org.springframework.kafka.listener.DeadLetterPublishingRecoverer;
import org.springframework.kafka.listener.DefaultErrorHandler;
import org.springframework.kafka.support.ExponentialBackOffWithMaxRetries;

import java.util.HashMap;
import java.util.Map;

public class KF3XuLyDonHangLoi {

    static final String TOPIC = "order.created";
    static final String DLT_TOPIC = "order.created.DLT";

    /** Lỗi tạm thời → được retry. Lỗi nghiền → đi thẳng DLQ. */
    static class TransientStockException extends RuntimeException {
        private static final long serialVersionUID = 1L;
        TransientStockException(String msg) { super(msg); }
    }

    static class PermanentDataException extends RuntimeException {
        private static final long serialVersionUID = 1L;
        PermanentDataException(String msg) { super(msg); }
    }

    // ====================== CONSUMER ======================
    static class OrderCreatedListener {

        /**
         * TODO 1: Thêm tham số để phân biệt lỗi retry được / không retry được
         *         (ví dụ: ConsumerRecord + Acknowledgment, hoặc dùng addErrorHandler)
         */
        @KafkaListener(
                topics = TOPIC,
                groupId = "tru-hang",
                containerFactory = "kafkaListenerContainerFactory")
        public void onOrderCreated(String payload) {
            // TODO 2: parse payload → nếu JSON hỏng / thiếu field → ném PermanentDataException
            //         (KHÔNG ném RuntimeException chung chung, vì sẽ bị retry 3 lần vô ích)
            // TODO 3: gọi kho: trừ tồn kho. Nếu tồn kho âm / DB timeout → ném TransientStockException
            //         (mô phỏng: nếu hashCode() % 10 == 0 thì ném TransientStockException)
            // TODO 4: in log "xử lý OK" kèm partition/offset để đối chiếu với DLQ
            System.out.println("Xử lý order: " + payload);
        }
    }

    // ====================== DLQ CONSUMER ======================
    static class DeadLetterListener {
        /**
         * TODO 5: consumer của DLT: lưu vào bảng dead_letter
         *         Lưu: original_topic, original_partition, original_offset,
         *              exception_message, payload, created_at
         *         → để con người tra cứu và replay
         */
        @KafkaListener(
                topics = DLT_TOPIC,
                groupId = "xu-ly-dlt",
                containerFactory = "kafkaListenerContainerFactory")
        public void onDeadLetter(String payload) {
            System.out.println("Nhận message chết: " + payload);
        }
    }

    // ====================== CONFIG ======================
    @Configuration
    static class KafkaConfig {

        @Bean
        public ProducerFactory<String, String> producerFactory() {
            Map<String, Object> props = new HashMap<>();
            props.put("bootstrap.servers", "localhost:9092");
            props.put("key.serializer", StringSerializer.class);
            props.put("value.serializer", StringSerializer.class);
            props.put("acks", "all");
            props.put("enable.idempotence", "true");
            return new DefaultKafkaProducerFactory<>(props);
        }

        @Bean
        public KafkaTemplate<String, String> kafkaTemplate(ProducerFactory<String, String> pf) {
            return new KafkaTemplate<>(pf);
        }

        @Bean
        public DefaultKafkaConsumerFactory<String, String> consumerFactory() {
            Map<String, Object> props = new HashMap<>();
            props.put("bootstrap.servers", "localhost:9092");
            props.put("group.id", "tru-hang");
            props.put("key.deserializer", StringDeserializer.class);
            props.put("value.deserializer", StringDeserializer.class);
            props.put("auto.offset.reset", "earliest");
            props.put("enable.auto.commit", "false");
            return new DefaultKafkaConsumerFactory<>(props);
        }

        @Bean
        public CommonErrorHandler errorHandler(KafkaTemplate<String, String> template) {
            // DeadLetterPublishingRecoverer: điều hướng sang DLT, GIỮ NGUYÊN key + thêm headers gốc
            DeadLetterPublishingRecoverer recoverer =
                    new DeadLetterPublishingRecoverer(template, (r, e) -> new TopicPartition(DLT_TOPIC, r.partition()));

            // ExponentialBackOffWithMaxRetries: retry tối đa 3 lần, 1s -> 2s -> 4s (giới hạn 10s)
            // (Spring Kafka 4.x đã bỏ class ExponentialBackOff cũ, dùng class này)
            ExponentialBackOffWithMaxRetries backOff = new ExponentialBackOffWithMaxRetries(3);
            backOff.setInitialInterval(1000L);
            backOff.setMultiplier(2.0);
            backOff.setMaxInterval(10_000L);
            backOff.setMaxElapsedTime(30_000L);   // tổng thời gian retry tối đa

            DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, backOff);

            // TODO 6: KHÔNG retry với lỗi nghiền (PermanentDataException) → đi thẳng DLQ
            // Gợi ý: handler.addNotRetryableExceptions(PermanentDataException.class)
            //         hoặc dùng Classifier<Throwable, Boolean> để tự quyết định retry/not

            return handler;
        }

        @Bean
        public ConcurrentKafkaListenerContainerFactory<String, String> kafkaListenerContainerFactory(
                DefaultKafkaConsumerFactory<String, String> cf,
                CommonErrorHandler errorHandler) {

            ConcurrentKafkaListenerContainerFactory<String, String> factory =
                    new ConcurrentKafkaListenerContainerFactory<>();
            factory.setConsumerFactory(cf);
            factory.setCommonErrorHandler(errorHandler);

            // TODO 7: chọn AckMode và giải thích
            //   RECORD: commit sau từng record → 1 record lỗi không chặn record sau
            //   BATCH : commit sau cả batch → 1 record lỗi có thể chặn cả batch
            // TODO 8: concurrency = số consumer trong group; đặt = số partition mong muốn
            factory.setConcurrency(3);

            return factory;
        }
    }

    public static void main(String[] args) {
        System.out.println("Khởi động Spring context để chạy KF3");
    }
}
```

### Gợi ý tiếp cận

- `DefaultErrorHandler(recoverer, backOff)` — trong Spring Kafka 4.x, `backOff` là `org.springframework.kafka.support.ExponentialBackOffWithMaxRetries` (class `ExponentialBackOff` cũ **đã bị bỏ**). Nó kế thừa `org.springframework.util.backoff.ExponentialBackOff`.
- Phân biệt lỗi: `handler.addNotRetryableExceptions(PermanentDataException.class)` — đây là cách **đơn giản và đúng**; nếu cần logic phức tạp hơn thì dùng `Classifier`.
- `DeadLetterPublishingRecoverer` mặc định **giữ nguyên key** và ghi thêm headers `KafkaHeaders.DLT_ORIGINAL_*` → bạn **không cần** tự tạo header.
- Để **chứng minh partition không bị kẹt**: `AckMode.RECORD` + backoff là đủ; nếu dùng `BATCH` thì 1 record lỗi có thể làm cả batch bị re-deliver.
- **Nếu không configure error handler**: Spring Kafka mặc định sẽ **log lỗi và bỏ qua** record (hoặc throw tùy cấu hình) → record **bị mất** mà không ai biết. Đó là lý do phải có DLQ.

### Câu hỏi phỏng vấn kèm theo

1. Retry **vô hạn** với backoff 1s — chuyện gì xảy ra với partition? → **Đáp án tốt:** Consumer sẽ bị **kẹt** ở record lỗi (offset không tiến), **partition bị chặn** → toàn bộ luồng cho partition đó đứng. Phải có retry **giới hạn số lần** + DLQ.
2. DLQ nên dùng **cùng partition** hay **partition khác** với topic gốc? → **Đáp án tốt:** Có thể dùng cùng partition (mặc định của `DeadLetterPublishingRecoverer` là `r.partition()`) để **giữ đúng thứ tự liên quan** và tránh tăng partition count; nhưng khi đó nếu consumer DLT chậm thì DLQ cũng kẹt → nên tách consumer group riêng. Nếu tách topic riêng → mất liên kết partition nhưng **tách bằng chứng tốt hơn**.
3. Nếu consumer **xử lý thành công nhưng crash trước khi commit offset** thì sao? → **Đáp án tốt:** Record được **giao lại** → xử lý lần 2 → **trùng**. Nếu việc xử lý không idempotent (trừ kho 2 lần) → cần **idempotent key** (dùng `event_id`/orderId làm khoá chống trùng).
4. `AckMode.RECORD` vs `BATCH` — khi nào chọn cái nào? → **Đáp án tốt:** `RECORD` → commit sau từng record, **1 record lỗi không chặn** record sau, nhưng nhiều commit hơn (chậm hơn). `BATCH` → commit 1 lần cả batch, **nhưng** lỗi 1 record có thể khiến cả batch phải xử lý lại.
5. DLQ message giữ **header nào** để biết nó đến từ đâu? → **Đáp án tốt:** `KafkaHeaders.DLT_ORIGINAL_TOPIC`, `DLT_ORIGINAL_PARTITION`, `DLT_ORIGINAL_OFFSET`, `DLT_EXCEPTION_MESSAGE`, `DLT_EXCEPTION_STACKTRACE` → đủ để **replay** chính xác về đúng partition/offset gốc.

### Tiêu chí chấm

- `DefaultErrorHandler` + `DeadLetterPublishingRecoverer` + `ExponentialBackOffWithMaxRetries` (3 lần) — đúng package, đúng API Spring Kafka 4.x.
- **Phân biệt lỗi retry được / không retry được** — có `addNotRetryableExceptions` hoặc `Classifier`.
- `AckMode` được chọn **có chủ đích** và giải thích được.
- DLQ consumer **lưu lại** đủ thông tin để replay (topic/partition/offset gốc).
- Giải thích được vì sao **không configure error handler** = mất message im lặng.
- Nêu được cách xử lý **trùng** khi consumer xử lý xong nhưng chưa kịp commit.
---

## KF4 — Consumer Group & Rebalance: mô phỏng hot partition + consumer chậm ★★★★

`Kỹ thuật: consumer group · partition assignment · cooperative vs eager · rebalance storm · đo lag`

### Bối cảnh

Sàn TMĐT có topic `order.created` với **6 partition**, và 3 instance consumer cùng `group.id = "trong-hang"`. Sau khi deploy, team nhận ra: (a) **một instance chậm hơn hẳn** (nó gọi API tồn kho ngoài, mỗi message mất 2 giây) làm **partition của nó tích tụ lag**; (b) mỗi lần deploy, **cả 3 instance** cùng restart → **lag nhảy vọt** rồi mới hồi phục; (c) không ai biết **consumer nào đang giữ partition nào**. Nhiệm vụ: xây dựng công cụ **quan sát** để trả lời 3 câu hỏi trên bằng số liệu, không phải bằng cảm tính.

### Yêu cầu

1. Topic `order.created`: **6 partition**, RF=1 (dev), `retention.ms=3600000` (1 giờ).
2. Chạy **3 consumer** trong **cùng 1 group**. Consumer **C3 cố ý chậm** (`Thread.sleep(2000)` mỗi record) để mô phỏng downstream chậm.
3. Mỗi consumer **in ra** (theo chu kỳ 5s): `consumerId`, **partition được gán**, **offset hiện tại**, **committed offset**, **lag tính được**.
4. Tính **lag đúng cách**: `lag = endOffsets(tp) - position(tp)` (endOffset = LEO của partition; `position` = offset consumer đang đọc tới). Giải thích vì sao **không** dùng `consumer.committed()` để tính lag hiển thị.
5. **Kill C2 giữa chừng** → quan sát: group có rebalance không? Partition của C2 chuyển sang ai? Nhận xét về **stop-the-world** (eager) hay **incremental** (cooperative) — bằng cách so **thời điểm** các consumer ngừng xử lý.
6. Chạy lại với `partition.assignment.strategy=CooperativeStickyAssignor` và `group.instance.id` (static membership) → so sánh **thời gian rebalance** giữa 2 lần chạy.
7. **Kết luận**: consumer chậm có làm **các consumer khác** bị ảnh hưởng không? Trả lời bằng số liệu từ log.
8. Đề xuất **cấu hình sửa** (ít nhất 3 tham số) và giải thích cơ chế.

### Code mẫu / khung khởi tạo

```java
import org.apache.kafka.clients.admin.AdminClient;
import org.apache.kafka.clients.admin.AdminClientConfig;
import org.apache.kafka.clients.admin.NewTopic;
import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;

import java.time.Duration;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Properties;
import java.util.Set;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicBoolean;

public class KF4ConsumerGroupRebalance {

    static final String TOPIC = "order.created";
    static final String GROUP = "trong-hang";
    static final int NUM_PARTITIONS = 6;

    // ====================== TẠO TOPIC ======================
    static void createTopic(String bootstrap) {
        Properties p = new Properties();
        p.put(AdminClientConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
        try (AdminClient admin = AdminClient.create(p)) {
            try {
                admin.createTopics(List.of(new NewTopic(TOPIC, NUM_PARTITIONS, (short) 1))).all().get();
                System.out.println("Đã tạo topic " + TOPIC + " với " + NUM_PARTITIONS + " partition");
            } catch (Exception ex) {
                System.out.println("Topic đã tồn tại hoặc lỗi: " + ex.getMessage());
            }
        } catch (Exception ex) {
            throw new IllegalStateException(ex);
        }
    }

    // ====================== CONSUMER ======================
    static final class Worker implements Runnable {
        private final String bootstrap;
        private final String consumerId;
        private final long delayMsPerRecord;   // C3 chậm hơn để mô phỏng downstream chậm
        private final AtomicBoolean running = new AtomicBoolean(true);
        private final String assignmentStrategy;
        private final String groupInstanceId;

        Worker(String bootstrap, String consumerId, long delayMsPerRecord,
               String assignmentStrategy, String groupInstanceId) {
            this.bootstrap = bootstrap;
            this.consumerId = consumerId;
            this.delayMsPerRecord = delayMsPerRecord;
            this.assignmentStrategy = assignmentStrategy;
            this.groupInstanceId = groupInstanceId;
        }

        @Override
        public void run() {
            Properties p = new Properties();
            p.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
            p.put(ConsumerConfig.GROUP_ID_CONFIG, GROUP);
            p.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
            p.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
            p.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
            p.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
            p.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "10");
            p.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG, assignmentStrategy);
            if (groupInstanceId != null) {
                // Static membership: broker nhận diện đúng thành viên cũ → KHÔNG rebalance khi restart
                p.put(ConsumerConfig.GROUP_INSTANCE_ID_CONFIG, groupInstanceId);
            }

            try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(p)) {
                consumer.subscribe(List.of(TOPIC));
                long lastReport = 0;
                while (running.get()) {
                    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                    for (ConsumerRecord<String, String> r : records) {
                        if (delayMsPerRecord > 0) {
                            try {
                                Thread.sleep(delayMsPerRecord);
                            } catch (InterruptedException ie) {
                                Thread.currentThread().interrupt();
                                running.set(false);
                                return;
                            }
                        }
                    }
                    long now = System.currentTimeMillis();
                    if (now - lastReport >= 5000) {
                        lastReport = now;
                        report(consumer);
                    }
                }
            }
        }

        /** In ra: partition được gán, position, committed offset, lag. */
        private void report(KafkaConsumer<String, String> consumer) {
            Set<TopicPartition> assigned = consumer.assignment();
            if (assigned.isEmpty()) {
                System.out.printf("[%s] chưa được gán partition%n", consumerId);
                return;
            }
            Map<TopicPartition, Long> endOffsets = consumer.endOffsets(new ArrayList<>(assigned));
            Map<TopicPartition, OffsetAndMetadata> committed = consumer.committed(assigned);
            StringBuilder sb = new StringBuilder();
            long totalLag = 0;
            for (TopicPartition tp : assigned) {
                long end = endOffsets.getOrDefault(tp, 0L);
                // TODO 1: lấy position hiện tại của partition (consumer.position(tp))
                //         và tính lag = end - position
                long position = 0;
                try {
                    position = consumer.position(tp);
                } catch (Exception ignored) {
                    // chưa có position (vừa mới được gán) → để 0
                }
                long lag = Math.max(0, end - position);
                totalLag += lag;
                long committedOffset = committed.containsKey(tp) ? committed.get(tp).offset() : -1;
                sb.append(String.format("  p%d[pos=%d committed=%d lag=%d] ",
                        tp.partition(), position, committedOffset, lag));
            }
            System.out.printf("[%s]%s TỔNG LAG=%d%n", consumerId, sb, totalLag);
            // TODO 2: commit offset (sau khi đã xử lý) — ở đây commit mọi record vừa poll
            //         dùng consumer.commitSync() hoặc commitAsync
        }

        void stop() {
            running.set(false);
        }
    }

    public static void main(String[] args) throws Exception {
        String bootstrap = args.length > 0 ? args[0] : "localhost:9092";
        String strategy = args.length > 1 ? args[1] : "org.apache.kafka.clients.consumer.RangeAssignor";
        boolean useStaticMembership = args.length > 2 && "static".equals(args[2]);

        createTopic(bootstrap);

        // --- Dựng topic: 3 khách hàng, 300 đơn
        Properties pp = new Properties();
        pp.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
        pp.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        pp.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        pp.put(ProducerConfig.ACKS_CONFIG, "all");
        try (KafkaProducer<String, String> producer = new KafkaProducer<>(pp)) {
            for (int i = 0; i < 300; i++) {
                producer.send(new ProducerRecord<>(TOPIC, "KH" + (i % 3), "ORD-" + i));
            }
            producer.flush();
        }
        System.out.println("Đã produce 300 event, key = KH0/KH1/KH2 (3 key → 3 partition)");

        ExecutorService pool = Executors.newFixedThreadPool(3);
        Worker c1 = new Worker(bootstrap, "C1", 0, strategy, useStaticMembership ? "pod-c1" : null);
        Worker c2 = new Worker(bootstrap, "C2", 0, strategy, useStaticMembership ? "pod-c2" : null);
        Worker c3 = new Worker(bootstrap, "C3", 2000, strategy, useStaticMembership ? "pod-c3" : null);
        pool.submit(c1);
        pool.submit(c2);
        pool.submit(c3);

        Thread.sleep(20_000);

        System.out.println("\n=== KILL C2 → quan sát rebalance ===");
        c2.stop();

        Thread.sleep(20_000);

        c1.stop();
        c3.stop();
        pool.shutdown();
        pool.awaitTermination(10, TimeUnit.SECONDS);
    }
}
```

> ⚠️ Nhớ import `java.util.Set` nếu bạn dùng `Set<TopicPartition>` (thêm vào import block).

### Gợi ý tiếp cận

- **Lag đúng**: `lag(tp) = consumer.endOffsets(tp) - consumer.position(tp)`. `endOffsets` = **LEO** (offset cuối đã ghi vào leader). `position` = offset consumer **đang đọc tới** (chưa chắc đã xử lý).
- **Vì sao không dùng `committed()`?** Vì `committed` chỉ cập nhật mỗi `auto.commit.interval.ms` (5s) hoặc khi bạn commit → **đọc trễ**, hiển thị lag "nhảy" theo nhịp commit chứ không phản ánh thực tế. `position` cập nhật **tức thời** sau mỗi `poll()`. (Trong production, metric lag chuẩn dùng committed offset — nhưng để **quan sát** trong lúc chạy thì `position` phản ánh thật hơn.)
- **Quan sát rebalance**: in timestamp mỗi lần report → so **khoảng trống** giữa 2 report của các consumer (consumer nào bị dừng, dừng bao lâu).
- **Cooperative**: đặt `partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor` → so thời gian rebalance.
- **Static membership**: đặt `group.instance.id=pod-cX` → restart consumer mà **không** rebalance.

### Câu hỏi phỏng vấn kèm theo

1. 3 consumer, 6 partition — phân bổ ra sao? Có consumer nào rảnh không? → **Đáp án tốt:** Mỗi consumer nhận **2 partition** (Range/RoundRobin chia đều), **không** có consumer rảnh. Ngược lại 3 consumer / 6 partition thì không; nhưng **6 consumer / 3 partition** thì **3 consumer idle** — đó là lý do "số consumer nên ≤ số partition".
2. Consumer chậm ảnh hưởng consumer khác không? → **Đáp án tốt:** Với **eager (stop-the-world)**: có — khi rebalance, **cả group** dừng; và consumer chậm giữ partition có lag cao nhưng **không** kéo lag của partition khác. Với **cooperative**: chỉ partition bị chuyển mới gián đoạn. Tóm lại: consumer chậm **không làm nghẽn** partition khác, nhưng nó **kéo dài thời gian rebalance** (và với eager, làm gián đoạn cả group).
3. Có 3 partition, 5 consumer — consumer thừa làm gì? → **Đáp án tốt:** **Idle**, `poll()` trả về rỗng, không tốn tài nguyên đáng kể (nhưng vẫn tốn heartbeat). Cần cân nhắc `max.poll.interval.ms` vì consumer idle vẫn phải poll để giữ membership.
4. Vì sao `max.poll.interval.ms` mặc định 5 phút mà `session.timeout.ms` chỉ 45 giây? → **Đáp án tốt:** Hai cơ chế khác nhau: `session.timeout` bảo vệ khỏi **lỗi mạng/GC pause** (heartbeat thread), `max.poll.interval` bảo vệ khỏi **xử lý chậm** (main thread). Nếu chỉ có `session.timeout`, xử lý chậm 60s sẽ bị kick dù máy còn sống.
5. Deploy lại toàn bộ consumer mà vẫn muốn **không** rebalance → làm sao? → **Đáp án tốt:** `group.instance.id` (static membership) + rolling deploy (giảm `maxUnavailable`) + KIP-848 (`group.protocol=consumer`). Với static membership, consumer mới lấy lại **đúng** partition cũ → không cần chia lại.

### Tiêu chí chấm

- Tính lag đúng công thức `endOffsets - position` và giải thích vì sao **không** dùng `committed()` để hiển thị.
- Log cho thấy rõ **phân bổ partition** theo từng consumer.
- So sánh được **eager vs cooperative** (thời gian rebalance) và **static membership** (không rebalance).
- Kết luận **bằng số liệu** về ảnh hưởng của consumer chậm.
- Đề xuất ≥ 3 tham số sửa kèm giải thích cơ chế (không chỉ liệt kê tên).
- Nêu được quan hệ: **số consumer ≤ số partition**, và **tăng partition để scale ngang**.

---

## KF5 — Idempotent consumer + Exactly-once (transaction) ★★★★

`Kỹ thuật: Kafka transaction · transactional.id · sendOffsetsToTransaction · isolation.level=read_committed · abort`

### Bối cảnh

Hệ thống chuyển tiền nội bộ của ngân hàng: nhận lệnh chuyển khoản từ topic `payment.request`, kiểm tra số dư, trừ tiền và **ghi kết quả** sang topic `payment.result`. Yêu cầu: (1) **không được trừ tiền 2 lần** cho 1 lệnh; (2) kết quả và việc đánh dấu "đã xử lý" phải **atomic** — hoặc cùng thành công, hoặc cùng không; (3) hệ thống audit đọc cùng topic `payment.request` ở chế độ **không** quan tâm transaction → nó **được phép** thấy cả các bản ghi của transaction đang mở.

### Yêu cầu

1. Producer dùng **transaction API**: `initTransactions()`, `beginTransaction()`, `send()`, `commitTransaction()`, `abortTransaction()`. `transactional.id` **duy nhất** và **ổn định** theo vai trò.
2. Consumer đọc `payment.request` với `isolation.level=read_committed`, xử lý, rồi **ghi kết quả** vào `payment.result` **trong cùng transaction** dùng `sendOffsetsToTransaction(offsets, consumer.groupMetadata())` → rồi `commitTransaction()`.
3. Mô phỏng **1 case abort**: message có `"status":"REJECT"` → producer `abortTransaction()`. Chứng minh:
   - Consumer `read_committed` **KHÔNG** thấy record đó (và cũng không thấy kết quả trong `payment.result`).
   - Consumer `read_uncommitted` **CÓ** thấy record đó.
4. Giải thích **tại sao** `sendOffsetsToTransaction` là mấu chốt của "atomic" — điều gì xảy ra nếu chỉ commit transaction mà **không** commit offset trong transaction đó.
5. Giải thích **fencing**: 2 instance cùng `transactional.id` → instance cũ nhận `ProducerFencedException`. Vì sao đây là **tính năng an toàn** chứ không phải bug?
6. Vì sao **transaction của Kafka không thay thế** được transaction của DB? Nêu cách làm đúng khi cần **cả 2** cùng atomic.
7. Câu hỏi vận hành: transaction bị **treo** (producer crash) thì consumer `read_committed` bị ảnh hưởng thế nào, và bao lâu?

### Code mẫu / khung khởi tạo

```java
import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.ProducerFencedException;
import org.apache.kafka.common.errors.OutOfOrderSequenceException;
import org.apache.kafka.common.errors.AuthorizationException;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;

import java.time.Duration;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Properties;

public class KF5ExactlyOnce {

    static final String IN_TOPIC = "payment.request";
    static final String OUT_TOPIC = "payment.result";
    static final String GROUP = "xu-ly-thanh-toan";

    // ====================== TRANSACTIONAL PRODUCER ======================
    static final class TransactionalProducer implements AutoCloseable {
        private final KafkaProducer<String, String> producer;

        TransactionalProducer(String bootstrap, String transactionalId) {
            Properties p = new Properties();
            p.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
            p.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
            p.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
            p.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, transactionalId);   // DUY NHẤT + ỔN ĐỊNH
            p.put(ProducerConfig.ACKS_CONFIG, "all");
            p.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");
            this.producer = new KafkaProducer<>(p);
            // BẮT BUỘC gọi initTransactions() TRƯỚC khi beginTransaction().
            // Nếu không, broker không biết transactional.id này thuộc về producer nào
            // và producer mới có thể bị "fenced" bởi một producer cũ đang chạy.
            this.producer.initTransactions();
        }

        /** Xử lý 1 message và ghi kết quả. Trả về true nếu commit, false nếu abort. */
        boolean processRecord(ConsumerRecord<String, String> record,
                              KafkaConsumer<String, String> consumer,
                              boolean reject) {
            try {
                producer.beginTransaction();
                producer.send(new ProducerRecord<>(OUT_TOPIC, record.key(),
                        "PAID|" + record.value()));

                // TODO 1: commit offset ĐỒNG THỜI trong transaction
                //   Map<TopicPartition, OffsetAndMetadata> offsets = Map.of(
                //       new TopicPartition(record.topic(), record.partition()),
                //       new OffsetAndMetadata(record.offset() + 1));
                //   producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());

                if (reject) {
                    // TODO 2: producer.abortTransaction() — message + offset đều bị huỷ
                    //         consumer read_committed sẽ KHÔNG thấy message này
                    return false;
                }

                // TODO 3: producer.commitTransaction() — cả output và offset cùng "thấy" hoặc cùng "không"
                return true;
            } catch (ProducerFencedException ex) {
                // Producer khác đã dùng cùng transactional.id → instance này bị fencing, phải dừng
                throw new IllegalStateException("Bị fencing — producer khác đã chiếm transactional.id", ex);
            }
        }

        @Override
        public void close() {
            producer.close(Duration.ofSeconds(5));
        }
    }

    // ====================== CONSUMER ======================
    static void consumeAndProcess(String bootstrap, String isolationLevel, int timeoutSeconds) {
        Properties p = new Properties();
        p.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
        p.put(ConsumerConfig.GROUP_ID_CONFIG, GROUP + "-" + isolationLevel);
        p.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        p.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        p.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        p.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        p.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, isolationLevel);   // read_committed | read_uncommitted

        try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(p);
             TransactionalProducer txProducer = new TransactionalProducer(bootstrap, "tx-" + isolationLevel)) {

            consumer.subscribe(List.of(IN_TOPIC));
            long deadline = System.currentTimeMillis() + timeoutSeconds * 1000L;

            while (System.currentTimeMillis() < deadline) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                for (ConsumerRecord<String, String> r : records) {
                    boolean reject = r.value().contains("REJECT");
                    boolean committed = txProducer.processRecord(r, consumer, reject);
                    System.out.printf("[%s] p=%d off=%d value=%s → %s%n",
                            isolationLevel, r.partition(), r.offset(), r.value(),
                            committed ? "COMMIT" : "ABORT");
                }
            }
        }
    }

    // ====================== MAIN ======================
    public static void main(String[] args) {
        String bootstrap = args.length > 0 ? args[0] : "localhost:9092";

        // B1: tạo topic
        // kafka-topics.sh --bootstrap-server localhost:9092 --create --topic payment.request \
        //   --partitions 3 --replication-factor 1
        // kafka-topics.sh --bootstrap-server localhost:9092 --create --topic payment.result \
        //   --partitions 3 --replication-factor 1

        // B2: produce dữ liệu (producer thường, không transaction)
        Properties pp = new Properties();
        pp.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
        pp.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        pp.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        try (KafkaProducer<String, String> p = new KafkaProducer<>(pp)) {
            p.send(new ProducerRecord<>(IN_TOPIC, "TXN-1", "1000000|VN"));
            p.send(new ProducerRecord<>(IN_TOPIC, "TXN-2", "REJECT-5000000|VN"));
            p.send(new ProducerRecord<>(IN_TOPIC, "TXN-3", "250000|VN"));
            p.flush();
        }

        // B3: consumer read_uncommitted → PHẢI thấy cả TXN-2 (record của transaction bị abort)
        System.out.println("--- read_uncommitted ---");
        consumeAndProcess(bootstrap, "read_uncommitted", 8);

        // B4: consumer read_committed → KHÔNG thấy TXN-2 (transaction bị abort bị ẩn)
        System.out.println("--- read_committed ---");
        consumeAndProcess(bootstrap, "read_committed", 8);
    }
}
```

### Gợi ý tiếp cận

- `initTransactions()` **phải** được gọi 1 lần khi khởi tạo producer, trước mọi `beginTransaction()`.
- `sendOffsetsToTransaction(offsets, consumer.groupMetadata())` — `offsets` map partition → `OffsetAndMetadata(offset + 1)` (**+1** vì offset tiếp theo).
- Để **chứng minh** khác biệt `read_committed` vs `read_uncommitted`: chạy B3 rồi B4 với **2 group id khác nhau** (đã làm trong skeleton: `GROUP + "-" + isolationLevel`), và **đảo thứ tự** để thấy rõ.
- `producer.abortTransaction()` phải nằm trong `try` sau `beginTransaction()`; nếu `commitTransaction()` lỗi → cần `abortTransaction()` trong `catch` (nếu không, transaction treo → chặn consumer).
- Với `read_committed`, consumer **bị chặn** ở record đầu tiên của transaction đang mở → `poll()` có thể trả về **rỗng** trong khi chờ commit.

### Câu hỏi phỏng vấn kèm theo

1. Nếu chỉ `commitTransaction()` mà **không** `sendOffsetsToTransaction` thì mất tính atomic ở đâu? → **Đáp án tốt:** Offset được commit **riêng** (ngoài transaction) → nếu crash **giữa** commit output và commit offset → output đã ghi nhưng offset chưa → consumer đọc lại → **ghi trùng kết quả**. Ngược lại nếu crash sau khi commit offset nhưng trước khi commit transaction → offset đã đi nhưng output bị abort → **mất kết quả**. Gộp cả hai vào 1 transaction là mới đúng.
2. `ProducerFencedException` là lỗi hay là **tính năng**? → **Đáp án tốt:** Là **tính năng** (fencing). Khi instance mới dùng cùng `transactional.id`, broker **chặn** instance cũ ghi tiếp → bảo đảm **chỉ 1 writer** cho 1 transactional.id → tránh 2 instance ghi trùng. Đây là cơ chế **exactly-once fencing** mà ZooKeeper từng làm (ephemeral node) — nay làm ở tầng broker.
3. Transaction bị treo (producer crash) → consumer `read_committed` bị ảnh hưởng gì, bao lâu? → **Đáp án tốt:** Consumer **bị chặn** tại offset của transaction đang mở (đọc được nhưng **không tiến được offset**) cho tới khi broker **timeout & abort** transaction → `transaction.timeout.ms` (mặc định **60s**). Trong 60s đó, partition đó **đứng yên**. Vì vậy transaction không nên giữ lâu.
4. Kafka transaction có thay được **transaction DB** không? → **Đáp án tốt:** **Không.** Kafka không có 2PC với DB. Cách đúng: **Outbox + CDC** (đọc WAL), hoặc dùng **XA/2PC** nếu cả hai hệ thống hỗ trợ — nhưng Kafka **không** hỗ trợ XA. Đây là ranh giới quan trọng của "exactly-once".
5. `read_committed` có tốn độ trễ hơn `read_uncommitted` không? → **Đáp án tốt:** **Có**, vì phải chờ/mốt điểm commit, và có thể **bị chặn** bởi transaction treo. Chỉ bật khi thật sự cần.

### Tiêu chí chấm

- `initTransactions()` được gọi đúng chỗ; `transactional.id` **duy nhất, ổn định**.
- `sendOffsetsToTransaction` dùng **offset + 1** và đúng `consumer.groupMetadata()`.
- Có **abortTransaction** với kết quả quan sát được: `read_committed` **không** thấy record bị abort, `read_uncommitted` **có** thấy.
- Giải thích được **vì sao** cần `sendOffsetsToTransaction` (2 kịch bản crash tạo trùng/mất).
- Giải thích **fencing** và **transaction treo** (chặn 60s).
- Nêu được giới hạn của exactly-once (chỉ trong Kafka) và cách làm đúng khi cần cả DB.
- Xử lý `ProducerFencedException` bằng cách **dừng producer**, không retry mù.

---

## KF6 — Kafka Streams: đếm đơn theo cửa sổ thời gian + Top-K ★★★

`Kỹ thuật: Kafka Streams DSL · KStream/KTable · windowed aggregation · exactly_once_v2 · materialized state`

### Bối cảnh

Sàn TMĐT cần **real-time dashboard**: "số đơn theo cửa sổ 10 giây" và **Top-10 khách hàng** theo giá trị đơn trong cửa sổ đó. Team muốn **không** tự viết consumer + timer + state store (dễ sai thứ tự, dễ mất state khi restart). Kafka Streams làm sẵn: **cùng một framework** xử lý cả stream lẫn state, và **Kafka chính là store** → restart không mất state.

### Yêu cầu

1. Viết topology bằng **Kafka Streams DSL**:
   - Đọc topic `order.created` (key = `customerId`, value = JSON đơn giản `{"amount": 250000}`).
   - **Đếm số đơn theo cửa sổ 10 giây** (tumbling) → `KTable<Windowed<String>, Long>` → ghi ra topic `orders-count-10s`.
   - **Tổng giá trị đơn theo khách hàng** → `KTable<String, Long>` → ghi ra `customer-total`.
2. Bật `processing.guarantee=exactly_once_v2` và giải thích **vì sao** cần `commit.interval.ms` (mặc định 100ms) khi dùng EOS.
3. Với cửa sổ 10s, dùng `TimeWindows.ofSizeWithNoGrace(Duration)` — giải thích **vì sao `grace = 0`** bắt buộc với `exactly_once_v2` (và vì sao có 2 hàm `ofSizeWithNoGrace` / `ofSizeAndGrace` trong API 4.x).
4. **Top-10**: Kafka Streams DSL **không có sẵn** toán tử top-K. Hãy **tự xây** và giải thích **vì sao** cách bạn chọn (bài toán **bounded memory**: không được giữ toàn bộ key trong RAM).
5. Dùng **state store** có materialize (`Materialized.as(...)`) → giải thích **vì sao** phải materialize (không thì store chỉ tồn tại trong RAM, mất khi restart; và bạn mất khả năng **replay chính xác** từ changelog).
6. Giải thích **changelog topic** (`<app-id>-<store>-changelog`) và vai trò của nó khi consumer group rebalance.
7. Nêu cách **scale** topology (số instance, `num.stream.threads`, `application.id`) và cách đảm bảo **chỉ 1 instance active** (standby).

### Code mẫu / khung khởi tạo

```java
import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.common.utils.Bytes;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.StreamsConfig;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.KStream;
import org.apache.kafka.streams.kstream.KTable;
import org.apache.kafka.streams.kstream.Materialized;
import org.apache.kafka.streams.kstream.Produced;
import org.apache.kafka.streams.kstream.TimeWindows;
import org.apache.kafka.streams.kstream.Windowed;
import org.apache.kafka.streams.state.KeyValueStore;
import org.apache.kafka.streams.state.StoreBuilder;
import org.apache.kafka.streams.state.Stores;

import java.time.Duration;
import java.util.Properties;

public class KF6KafkaStreams {

    static final String IN_TOPIC = "order.created";
    static final String COUNT_TOPIC = "orders-count-10s";
    static final String TOTAL_TOPIC = "customer-total";

    public static void main(String[] args) {
        String bootstrap = args.length > 0 ? args[0] : "localhost:9092";

        Properties props = new Properties();
        props.put(StreamsConfig.APPLICATION_ID_CONFIG, "dashboard-don-hang");
        props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
        props.put(StreamsConfig.DEFAULT_KEY_SERDE_CLASS_CONFIG, Serdes.String().getClass());
        props.put(StreamsConfig.DEFAULT_VALUE_SERDE_CLASS_CONFIG, Serdes.String().getClass());
        // TODO 1: bật exactly-once
        // props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, "exactly_once_v2");
        // TODO 2: đặt commit.interval.ms = 100 (mặc định) và GIẢI THÍCH vì sao EOS cần nó
        // props.put(StreamsConfig.COMMIT_INTERVAL_MS_CONFIG, 100);

        StreamsBuilder builder = new StreamsBuilder();

        // ====================== 1. ĐẾM SỐ ĐƠN THEO CỬA SỔ 10 GIÂY ======================
        KStream<String, String> orders = builder.stream(
                IN_TOPIC, Consumed.with(Serdes.String(), Serdes.String()));

        // TODO 3: groupByKey() -> windowedBy(cửa sổ 10s) -> count() -> to(COUNT_TOPIC)
        // Gợi ý API (Kafka 4.x):
        //   TimeWindows win = TimeWindows.ofSizeWithNoGrace(Duration.ofSeconds(10));
        //   orders.groupByKey()
        //        .windowedBy(win)
        //        .count(Materialized.as("so-don-10s"))
        //        .toStream()
        //        .to(COUNT_TOPIC, Produced.with(Serdes.String(), Serdes.Long()));
        // Lưu ý: TimeWindows.ofSizeWithNoGrace(...) là API công khai (org.apache.kafka.streams.kstream).
        //        Lớp TimeWindow (kiểu tham số W) nằm trong package "internals" → KHÔNG import, không dùng trực tiếp.

        // ====================== 2. TỔNG GIÁ TRỊ ĐƠN THEO KHÁCH ======================
        // TODO 4: orders -> map value thành Long amount -> groupByKey -> sum -> to(TOTAL_TOPIC)
        // Gợi ý: .mapValues(v -> Long.parseLong(v))  (giả lập; production nên dùng Serde cho Long)

        // ====================== 3. TOP-10 ======================
        // TODO 5: xây top-K. Gợi ý hướng tiếp cận:
        //   a) Top-K KHÔNG nên làm bằng cách giữ toàn bộ key trong RAM (bounded memory)
        //   b) Có thể dùng store có giới hạn (Stores.keyValueStore + cắt bằng PriorityQueue),
        //      hoặc làm top-K ở tầng ứng dụng đọc topic COUNT_TOPIC/TOTAL_TOPIC
        //   c) Nếu làm ở tầng ứng dụng: đọc topic TOTAL_TOPIC bằng KafkaConsumer,
        //      giữ PriorityQueue có kích thước K, mỗi lần có giá trị mới thì
        //      pollFirst() và so sánh → đẩy ra top-K
        // TODO 6: (tuỳ chọn) materialize một state store để minh hoạ:
        //   StoreBuilder<KeyValueStore<String, Long>> sb = Stores.keyValueStoreBuilder(
        //           Stores.persistentKeyValueStore("bang-xep-hang"),
        //           Serdes.String(), Serdes.Long());
        //   builder.addStateStore(sb);

        // ====================== 6. KHỞI ĐỘNG ======================
        // TODO 7: tạo KafkaStreams, addStateListener (in ra REBALANCING/ERROR),
        //         setUncaughtExceptionHandler, rồi streams.start();
        //         và đăng ký shutdown hook để streams.close() khi app tắt
    }
}
```

### Gợi ý tiếp cận

- **`TimeWindows.ofSizeWithNoGrace`** (Kafka 4.x) thay cho `TimeWindows.of(...)` cũ. Lý do `noGrace`: với `exactly_once_v2`, **grace phải = 0**, vì nếu có grace thì record đến muộn sẽ được ghi vào store ở **cửa sổ đã đóng** → phá vỡ tính xác định (deterministic) mà EOS dựa vào.
- **Lưu ý API 4.x**: `Windows` là **abstract class** (`Windows<W extends Window>`) — **không** có static factory. Factory thật nằm ở `TimeWindows.ofSizeWithNoGrace(...)` / `TimeWindows.ofSizeAndGrace(...)`. Lớp `TimeWindow` (kiểu tham số `W`) nằm trong package `internals` → **không import, không dùng trực tiếp**.
- **Materialized.as("tên-store")** → tạo **changelog topic** `<application.id>-<store>-changelog`, dùng để **restore state** khi instance mới thay thế instance cũ.
- **Top-K**: bài toán chuẩn là "**bounded top-K**" — dùng `PriorityQueue` kích thước K (min-heap theo count), mỗi giá trị mới: thêm vào → nếu size > K thì `poll()` → phần tử nhỏ nhất bị loại. Memory **O(K)** chứ không phải O(số key).
- **EOS v2**: Kafka Streams ghi output + changelog + offset vào **1 transaction** → atomic. `commit.interval.ms=100` là nhịp **flush transaction** → giảm độ trễ output, đổi lại **tăng overhead transaction**.

### Câu hỏi phỏng vấn kèm theo

1. **Kafka Streams khác consumer thuần ở chỗ nào?** → **Đáp án tốt:** Streams cung cấp **state store** (local RocksDB) + **changelog** để state tồn tại qua restart/rebalance, **cùng một framework** xử lý topology → ít code hơn, và việc xử lý **deterministic** (cùng input + cùng seed → cùng output), nền tảng cho EOS. Consumer thuần: bạn tự quản lý state, tự xử lý rebalance.
2. Vì sao `exactly_once_v2` **không** dùng được với window + grace > 0? → **Đáp án tốt:** Vì record đến muộn trong grace period sẽ được ghi vào cửa sổ **đã đóng** → cập nhật store **không xác định** (không phản ánh chỉ input) → phá vỡ tính deterministic mà EOS dựa vào. Nên `grace=0` bắt buộc.
3. **Changelog topic** dùng để làm gì? → **Đáp án tốt:** Là bản sao **changelog của state store** — để khi 1 instance chết / rebalance, instance mới **restore** state từ changelog thay vì đọc lại toàn bộ input từ đầu. Đó là lý do EOS **không** tốn O(n) replay.
4. `num.stream.threads` tăng lên thì được gì, mất gì? → **Đáp án tốt:** Tăng **parallelism** trong 1 instance (mỗi thread xử lý 1 task/partition) → throughput ↑; nhưng **mỗi task có state store riêng** → **tổng RAM tăng** và **changelog topic nhiều partition hơn** → tăng overhead. Và nhớ: số task tổng phải ≤ số partition.
5. 2 instance cùng `application.id` chạy đồng thời thì sao? → **Đáp án tốt:** Chúng là **active/standby**: 1 instance **active** xử lý, các instance còn lại **standby** (hot standby) chờ để **failover** nhanh khi active chết. Cần `replication.factor` cho internal topic ≥ 2 để standby có thể đọc changelog. Không cấu hình standby → mỗi lần active chết phải chờ **rebalance** đầy đủ (chậm hơn).

### Tiêu chí chấm

- Topology **đúng** DSL: `groupByKey().windowedBy(...).count()` và `sum`; output ra topic.
- Dùng `TimeWindows.ofSizeWithNoGrace` và giải thích **vì sao grace = 0** với EOS.
- `exactly_once_v2` + `commit.interval.ms` được bật và giải thích.
- Top-K dùng cấu trúc **bounded memory** (`PriorityQueue` kích thước K), giải thích **vì sao không giữ toàn bộ key**.
- `Materialized.as(...)` dùng đúng chỗ và giải thích vai trò của **changelog**.
- Nêu được cơ chế **active/standby** và cách scale an toàn.

---

## KF7 — Vận hành: thiết kế topic/partition/retention cho 10M event/ngày ★★★★

`Kỹ thuật: capacity planning · partition sizing · retention · hot key · monitoring & alerting`

### Bối cảnh

Công ty logistics muốn đưa **toàn bộ sự kiện vận hành** lên Kafka: mỗi lần đơn hàng đổi trạng thái (tạo → lấy hàng → giao → hoàn tất), mỗi lần tài xế cập nhật vị trí (chuẩn 1 event / 30 giây / xe), mỗi lần quét mã vạch. Ước tính: **10 triệu event/ngày**, trung bình **1.2 KB/event**, đỉnh **gấp 4** vào 12h–14h. Yêu cầu: **không mất event**, **consumer lag không vượt 2 phút**, **replay được 7 ngày**, và **giảm chi phí disk**.

### Yêu cầu

1. **Tính toán dung lượng** (điền số):
   - Volume/ngày = 10M × 1.2KB = ? GB
   - Volume giữ 7 ngày = ? TB (chưa tính replication)
   - Volume thực tế trên đĩa = ? (nhân RF, cộng chỉ số overhead)
2. **Thiết kế topic**: tách theo loại event hay gộp? Với mỗi topic chọn: **số partition**, **RF**, **retention**, **`cleanup.policy`**, **`compression.type`**, **`segment.bytes`**. Nêu **lý do** cho từng lựa chọn.
3. **Số partition**: chọn con số cụ thể cho topic vận hành. Tính từ: throughput đỉnh ÷ throughput 1 partition ÷ số consumer tối đa. Giải thích **vì sao không chia quá nhỏ** và **vì sao không chia quá lớn**.
4. **Hot key**: giải thích hiện tượng hot key với key `driverId` (một tài xế chạy chuyến liên tục 12h → 1 key sinh rất nhiều event). Đề xuất **2 phương án** xử lý và đánh đổi của mỗi phương án.
5. **Retention**: chọn `retention.ms` + `cleanup.policy` cho từng loại topic. Giải thích vì sao **không** đặt cùng 1 giá trị cho mọi topic.
6. **Monitoring**: nêu **≥ 8 metric** cần theo dõi (tên metric JMX/Prometheus), và viết **3 alert rule** (Prometheus) kèm điều kiện.
7. **Runbook**: viết quy trình xử lý khi (a) **lag tăng vọt** lúc 12h, (b) **1 broker chết**, (c) **consumer restart liên tục**.
8. **Bằng chứng**: đưa ra lệnh CLI để kiểm chứng từng kết luận của bạn (topic config, lag, ISR, log dir size).

### Code mẫu / khung khởi tạo

```bash
# ============ 1. TẠO TOPIC ============
# TODO 1: điền số partition / RF / config theo thiết kế của bạn

# Topic vận hành (đơn hàng + vị trí): 10M event/ngày, cần replay 7 ngày
kafka-topics.sh --bootstrap-server $BROKER --create \
  --topic logistics.ops \
  --partitions 24 \
  --replication-factor 3 \
  --config compression.type=lz4 \
  --config retention.ms=604800000 \
  --config segment.bytes=536870912 \
  --config min.insync.replicas=2 \
  --config unclean.leader.election.enable=false \
  --config retention.bytes=-1

# Topic trạng thái tài xế (compact): chỉ cần trạng thái HIỆN TẠI, không cần lịch sử
kafka-topics.sh --bootstrap-server $BROKER --create \
  --topic logistics.driver-state \
  --partitions 12 \
  --replication-factor 3 \
  --config cleanup.policy=compact \
  --config compression.type=lz4 \
  --config min.insync.replicas=2

# TODO 2: tạo thêm topic cho dữ liệu có quy mô/tính chất khác (ví dụ topic cảnh báo, topic DLQ)

# ============ 2. KIỂM TRA ============
# TODO 3: các lệnh kiểm chứng:
#   - cấu hình topic:  kafka-configs.sh --bootstrap-server $BROKER --describe --entity-type topics --entity-name logistics.ops
#   - lag:             kafka-consumer-groups.sh --bootstrap-server $BROKER --describe --group <group>
#   - ISR & leader:   kafka-topics.sh --bootstrap-server $BROKER --describe --topic logistics.ops --under-replicated-partitions
#   - độ dài log:     kafka-get-offsets.sh --bootstrap-server $BROKER --topic logistics.ops --time -1
#   - dung lượng:     du -sh /var/lib/kafka/data/logistics.ops-*
#   - cấu hình broker: kafka-configs.sh --bootstrap-server $BROKER --describe --entity-type brokers --entity-name 1
```

```java
import org.apache.kafka.clients.admin.AdminClient;
import org.apache.kafka.clients.admin.AdminClientConfig;
import org.apache.kafka.clients.admin.Config;
import org.apache.kafka.clients.admin.DescribeTopicsResult;
import org.apache.kafka.clients.admin.TopicDescription;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.clients.admin.ConsumerGroupDescription;
import org.apache.kafka.common.Node;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.config.ConfigResource;
import org.apache.kafka.common.TopicPartitionInfo;

import java.util.List;
import java.util.Map;
import java.util.Properties;
import java.util.concurrent.ExecutionException;

/** Công cụ kiểm kê vận hành: đọc mô tả topic, ISR, lag, dung lượng (qua Admin API). */
public class KF7VanHanh {

    public static void main(String[] args) throws Exception {
        String bootstrap = args.length > 0 ? args[0] : "localhost:9092";

        Properties p = new Properties();
        p.put(AdminClientConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrap);
        try (AdminClient admin = AdminClient.create(p)) {

            // ---- 0. Cluster còn sống? ----
            System.out.println("== Kiểm kê vận hành @ " + bootstrap + " ==");
            // ⚠️ Kafka 4.x đã XOÁ DescribeClusterResult.leader() → dùng controller() (broker đang làm controller)
            System.out.println("Controller broker id: " + admin.describeCluster().controller().get().id());

            // ---- 1. Mô tả topic: số partition, leader, replica, ISR ----
            // TODO 1: dùng admin.describeTopics(List.of("logistics.ops")) rồi in ra
            //   topic, partition, leader, replicas, isr
            //   → nếu isr.size() < replicas.size() → partition ĐANG LỆCH → cảnh báo

            // ---- 2. Mô tả consumer group: trạng thái + lag ----
            // TODO 2: dùng admin.listConsumerGroups() và admin.describeConsumerGroups(ids)
            //   → in ra: groupId, state (Stable/Rebalancing/Dead), số thành viên
            //   → dùng admin.listConsumerGroupOffsets(groupId) để lấy committed offset
            //   → lag = (endOffset - committedOffset) — endOffset lấy từ đâu? (gợi ý bên dưới)

            // ---- 3. Cấu hình topic đang áp dụng ----
            // TODO 3: admin.describeConfigs(List.of(new ConfigResource(ConfigResource.Type.TOPIC, "logistics.ops")))
            //   → in ra retention.ms, cleanup.policy, min.insync.replicas, compression.type
            //   → so sánh với thiết kế, phát hiện "drift" cấu hình
        }
    }
}
```

> **Gợi ý lấy `endOffset` (LEO) để tính lag:** dùng `admin.listOffsets(Map<TopicPartition, OffsetSpec>)` với `OffsetSpec.latest()` (Kafka 3.x+) — đây là API chính thức, không cần mở consumer.

### Gợi ý tiếp cận

- **Bảng tính dung lượng**: `10M × 1.2KB = 12 GB/ngày` (dùng 1KB = 1024 byte, 1GB = 1024³) → 7 ngày ≈ **84 GB** → × RF=3 ≈ **252 GB** → cộng **index + overhead (~10–20%)** → **~300 GB**. Đừng quên: **disk phải dùng cả 3 broker** → mỗi broker ~100GB.
- **Số partition**: đỉnh 12h–14h ≈ `10M/24h × 4 = ~1.67M event/ngày → ~700 event/s trung bình giờ cao điểm`... hãy tính kỹ: đỉnh gấp 4 → nếu TB = 700 evt/s thì đỉnh ≈ 2.800 evt/s. Một partition với `lz4` + consumer đọc được ~5.000–20.000 evt/s → **24 partition** là dư sức nhưng **cho phép scale 24 consumer**. Quy tắc: **partition ≥ số consumer tối đa dự kiến**, và **≤ 2.000 partition/broker**.
- **Hot key với `driverId`**: 1 tài xế chạy 12h × 1 event/30s = **1.440 event/ngày/tài xế** — thực ra **không** quá nóng nếu có nhiều tài xế. Nhưng nếu dùng key = `shipmentId` cho event vị trí → 1 chuyến xe tạo hàng nghìn event → **nóng**. → Phương án: (a) thêm **timestamp bucket** vào key (`driverId + "-" + (ts/60)`) → giảm nóng nhưng phá vỡ ordering theo driver; (b) **tách topic** cho location (không cần ordering chính xác) → chấp nhận eventual.
- **Retention khác nhau**: `logistics.ops` = 7 ngày (audit + replay); `logistics.driver-state` = **compact** (chỉ trạng thái cuối, không xoá theo thời gian); topic **metrics/analytics** = **1 ngày** + **compact** (chỉ cần số liệu gần nhất) → tiết kiệm disk nhiều nhất.

### Câu hỏi phỏng vấn kèm theo

1. Vì sao **không** đặt cùng 1 `retention.ms` cho mọi topic? → **Đáp án tốt:** Vì **giá trị của dữ liệu theo nhóm khác nhau**: audit cần 7 ngày (còn cũ hơn thì bị phạt), trạng thái hiện tại thì **compact** là đủ (giữ bản mới nhất theo key), metric chỉ cần vài giờ. Đặt chung sẽ hoặc **tốn disk thừa** hoặc **mất dữ liệu cần thiết**.
2. `min.insync.replicas=2` với RF=3 nghĩa là gì về availability? → **Đáp án tốt:** Chịu được **1 broker chết** mà vẫn ghi được; chết **2 broker** là **từ chối ghi** (fail-safe) thay vì mất dữ liệu. Đánh đổi: mất availability để giữ tính đúng đắn.
3. Khi lag tăng vọt lúc 12h, bạn kiểm tra gì **đầu tiên**? → **Đáp án tốt:** (1) lag **phân bố theo partition** hay đồng đều → nếu 1 partition nóng → hot key; nếu đều → thiếu consumer hoặc consumer chậm; (2) consumer có đang **rebalance** không (`--describe` xem CONSUMER-ID); (3) **bên nhận** có chậm không (DB, API ngoài) → đó là phía downstream, không phải Kafka; (4) producer có tăng burst không.
4. Consumer restart liên tục → nghi phạm số 1? → **Đáp án tốt:** Vượt `max.poll.interval.ms` (xử lý chậm) → bị kick → rebalance → kick lại → **vòng lặp**. Kiểm tra log broker (`AbstractCoordinator` / `Member ... has left the group`) và so thời gian xử lý 1 batch với `max.poll.interval.ms`. Cách sửa: giảm `max.poll.records`, tách xử lý chậm, tăng `max.poll.interval.ms`, dùng static membership.
5. Vì sao **không** dùng `cleanup.policy=compact` cho `logistics.ops`? → **Đáp án tốt:** Vì đó là **event log** cần **lịch sử đầy đủ** để audit & replay. Compact sẽ **xoá** các phiên bản cũ của cùng key → mất lịch sử. Compact chỉ đúng cho **state** (trạng thái hiện tại).

### Tiêu chí chấm

- Số học **dung lượng** đúng, có tính RF + overhead + phân bố trên các broker.
- Thiết kế topic có **số partition cụ thể** kèm **phép tính** từ throughput đỉnh.
- **Retention/cleanup.policy khác nhau** theo nhóm dữ liệu, giải thích lý do.
- **Hot key**: nêu 2 phương án + đánh đổi (mất ordering vs thêm tài nguyên).
- **≥ 8 metric** + **3 alert rule** cụ thể (điều kiện định lượng).
- **Runbook** 3 tình huống vận hành, mỗi tình huống có bước kiểm tra cụ thể bằng **lệnh CLI**.
- Nêu **giới hạn vận hành**: số partition/broker, `file descriptor`, thời gian rebalance.
---

## PHẦN 3: 30 CÂU HỎI PHỎNG VẪN

> Tự trả lời **trước**, không mở tài liệu. Đáp án ở ngay dưới, 1–2 câu — đọc xong đánh giá lại mình.

### Nhóm 1 — Cơ bản (1–10)

**1. Kafka khác message queue truyền thống ở điểm bản chất nào?**
→ Kafka là **append-only log**: consumer đọc bằng **offset**, message **không bị xoá** khi đọc, còn queue xoá message sau khi ack. Nhờ vậy Kafka có **replay** và **nhiều consumer độc lập** đọc cùng dữ liệu.

**2. Partition là gì và tại sao nó quan trọng?**
→ Partition là **đơn vị lưu trữ** và **đơn vị parallelism** của Kafka; **mỗi partition là một append-only log riêng** và là nơi **duy nhất** thứ tự được đảm bảo. Số partition quyết định số consumer có thể scale ngang.

**3. Offset là gì, có phải ID của message không?**
→ Không. Offset là **vị trí** (số thứ tự) của record trong partition. Nó có thể **trùng lặp giữa các partition** và **không có ý nghĩa toàn cục**.

**4. `acks=all` nghĩa là gì? Có đảm bảo dữ liệu không mất tuyệt đối không?**
→ Nghĩa là broker chỉ ack khi record đã được ghi vào **tất cả replica trong ISR**. Nó **không** bảo đảm tuyệt đối: nếu **cả ISR** cùng chết trước khi OS flush xuống đĩa thì vẫn mất.

**5. Vì sao cần `min.insync.replicas` nếu đã đặt `acks=all`?**
→ Vì `acks=all` chỉ chờ ISR **hiện tại**; nếu ISR co về 1 thì `acks=all` ≡ `acks=1`. `min.insync.replicas=2` (RF=3) buộc broker **từ chối ghi** khi ISR xuống dưới 2 → **fail-safe**, chấp nhận mất availability thay vì mất dữ liệu.

**6. Kafka đảm bảo ordering thế nào?**
→ Chỉ **trong 1 partition**. Bảo đảm ordering giữa các partition và giữa các topic là **không**. Muốn có ordering theo nghiệp vụ → dùng **key** để gom các record liên quan vào cùng partition.

**7. Consumer group hoạt động thế nào?**
→ Các consumer trong cùng `group.id` được broker **chia nhau các partition** của topic; **1 partition chỉ có 1 consumer** trong 1 group. Consumer nhiều hơn partition → phần dư **idle**.

**8. Rebalance là gì, khi nào xảy ra?**
→ Là quá trình **chia lại partition** trong group. Xảy ra khi: consumer mới join, consumer chết, consumer bị kick vì vượt `max.poll.interval.ms`, hoặc topic có partition mới.

**9. Kafka có đảm bảo message không trùng không?**
→ **Không** theo mặc định. Delivery mặc định là **at-least-once**. Producer idempotent chống trùng do **retry của chính producer**; consumer vẫn phải **idempotent** để chống trùng do xử lý lỗi rồi retry.

**10. `enable.auto.commit=true` (mặc định) có an toàn không?**
→ **Không** nếu app xử lý chậm: auto-commit commit **offset đã fetch** chứ không phải offset **đã xử lý** → có thể **mất message**. Production nên `enable.auto.commit=false` và commit **sau khi xử lý**.

### Nhóm 2 — Trung bình (11–20)

**11. Idempotent producer hoạt động thế nào?**
→ Broker gán **PID + epoch** cho producer và đánh số **sequence number** mỗi record. Broker nhớ sequence cuối của mỗi `(PID, epoch, partition)`; sequence ≤ last → **bỏ qua** (trùng), > last+1 → lỗi. Bộ 5 khóa dedup: `topic-partition-producerId-epoch-seq`.

**12. Vì sao `max.in.flight` được phép tăng lên 5 mà vẫn giữ ordering?**
→ Vì **sequence number** cho phép broker phát hiện và loại bỏ bản ghi trùng/misordered, và broker chỉ append theo đúng sequence. Chỉ khi **tắt idempotence** thì `max.in.flight > 1` mới có thể gây reorder.

**13. Kafka transaction hoạt động thế nào?**
→ Producer có `transactional.id`; broker ghi **control record** `COMMIT`/`ABORT` vào log. Consumer `read_committed` chỉ thấy record **trước** điểm commit cuối; transaction đang mở hoặc bị abort đều **bị ẩn**.

**14. `isolation.level` khác nhau thế nào?**
→ `read_uncommitted` (mặc định) thấy **mọi** record kể cả của transaction đang mở/aborted. `read_committed` chỉ thấy record đã commit → **độ trễ cao hơn**, có thể **bị chặn** bởi transaction treo.

**15. Exactly-once của Kafka áp dụng được khi nào?**
→ **Chỉ trong phạm vi Kafka**: producer dùng transaction + consumer `read_committed` + `sendOffsetsToTransaction`. Ghi ra DB/Redis bên ngoài thì **vượt phạm vi** → phải dùng Outbox + CDC.

**16. Vấn đề "dual write" là gì, giải pháp nào?**
→ Ghi DB **và** ghi Kafka là 2 thao tác không atomic → có thể mất event hoặc mất data. Giải pháp: **Transactional Outbox** (ghi cả 2 vào cùng transaction DB, relay phát lên Kafka) hoặc **Debezium CDC** (đọc WAL/binlog, tự phát event).

**17. Eager và cooperative rebalance khác nhau gì?**
→ **Eager (stop-the-world)**: mọi consumer **trả lại toàn bộ partition** rồi chia lại → cả group gián đoạn. **Cooperative**: chỉ partition **cần chuyển** được trả lại → gián đoạn ít hơn. Kafka 4.x đã thêm `CooperativeStickyAssignor` vào danh sách mặc định.

**18. `max.poll.interval.ms` và `session.timeout.ms` khác nhau gì?**
→ `session.timeout.ms` (45s) theo dõi **heartbeat** (bảo vệ khỏi lỗi mạng/GC pause). `max.poll.interval.ms` (5 phút) là hạn chót giữa 2 lần **poll** (bảo vệ khỏi **xử lý chậm**). Vượt cái thứ hai → consumer bị kick khỏi group.

**19. Vì sao tăng partition lại làm **chậm** hệ thống?**
→ Mỗi partition = thêm file + index + leader/replica + heartbeat + buffer ở consumer → tăng **file descriptor**, **metadata log**, **chi phí rebalance** và **RAM consumer**.

**20. Hot key là gì và xử lý thế nào?**
→ Một key chiếm tỉ lệ lớn → dồn 1 partition → partition nóng, consumer nóng. **Tăng partition không giúp** (hash vẫn về 1 partition). Cách xử lý: **shard key** (thêm suffix → mất ordering toàn cục) hoặc **tách topic riêng**.

### Nhóm 3 — Nâng cao (21–30)

**21. Vì sao Kafka bỏ ZooKeeper?**
→ ZooKeeper tạo **2 nguồn sự thật** (ZK + broker) phải đồng bộ, cần hạ tầng riêng, giới hạn ~10 node và thêm round-trip cho mọi thay đổi metadata. KRaft gom metadata vào **1 log append-only** dùng **Raft** → đơn giản hơn, không giới hạn node, không cần hạ tầng riêng.

**22. KRaft đánh đổi gì?**
→ Metadata log **phải được chăm sóc** (backup, retention riêng, `kafka-storage format` là thao tác một lần). Ngoài ra cần **≥ 3 controller** để có quorum → cluster nhỏ phải dùng `process.roles=broker,controller`.

**23. KIP-848 thay đổi gì?**
→ Chuyển logic rebalance **từ client lên broker**: broker có sẵn metadata về partition/ISR/member nên không cần round-trip qua leader client → rebalance nhanh hơn nhiều. Server-side **bật mặc định từ 4.0**, nhưng **client phải opt-in** bằng `group.protocol=consumer`.

**24. Static membership (`group.instance.id`) giải quyết vấn đề gì?**
→ Khi consumer restart, broker nhận diện **đúng thành viên cũ** → **không rebalance** → không còn "deploy → lag spike". Đánh đổi: `group.instance.id` phải **duy nhất** (trùng → bị fencing/kick), nên dùng StatefulSet + ordinal hoặc hostname.

**25. Log compaction hoạt động thế nào, khi nào dùng?**
→ Cleaner gộp record theo key và giữ **bản mới nhất**; record `value=null` là **tombstone** để xoá hẳn key. Dùng cho **state** (trạng thái hiện tại, config, cache) — **không** dùng cho event log vì sẽ mất lịch sử cần audit/replay.

**26. `OffsetOutOfRangeException` xảy ra khi nào, xử lý sao?**
→ Khi consumer đọc offset đã bị **xoá** (hết retention) hoặc bị **compact**. Xử lý: đặt `auto.offset.reset` rõ ràng (`earliest` để rebuild state, `latest` để chỉ việc mới), và luôn theo dõi **lag** để không để nó vượt retention.

**27. Vì sao producer dùng `buffer.memory` và khi nào `send()` bị block?**
→ `RecordAccumulator` giữ batch chưa gửi trong RAM (mặc định 32MB). Hết chỗ → `send()` **block** tới `max.block.ms` (60s) rồi ném `TimeoutException`. Block trong request thread là rủi ro lớn → cần đủ RAM hoặc giảm `max.poll.records` phía consumer.

**28. Lỗi `NotLeaderOrFollowerException` xử lý thế nào?**
→ Producer phải **refresh metadata** và **retry** (client đã tự làm, cần `retries>0` và `enable.idempotence`). Nếu lặp lại liên tục → kiểm tra **leader election** (broker vừa restart) hoặc `unclean.leader.election.enable`.

**29. Vì sao **không** dùng Kafka làm database?**
→ Kafka không có index phức tạp, không query được, không có unique constraint, không có transaction xuyên nhiều hệ thống, và **giá dữ liệu phải trả theo thời gian/size**. Dùng làm nguồn sự kiện; muốn tra cứu → đọc sang hệ thống chuyên dụng.

**30. Kafka, RabbitMQ, SQS — chọn gì?**
→ Cần **replay + nhiều consumer độc lập + ordering theo key** và chấp nhận vận hành cluster → **Kafka**. Cần **work queue/routing**, độ trễ cực thấp, không muốn tự vận hành → **RabbitMQ**. Cần **job queue đơn giản** trên AWS → **SQS**. Mấu chốt: RabbitMQ **xoá message sau khi ack**; Kafka **giữ theo retention**.

---

## PHẦN 4: CHEAT SHEET

### 4.1 Bảng lệnh CLI thường dùng

> Đặt `BROKER=localhost:9092` cho gọn. Script nằm ở `/opt/kafka/bin/` (bản Docker) hoặc `KAFKA_HOME/bin`.

| Mục đích | Lệnh | Giải thích nhanh |
|---|---|---|
| **Tạo topic** | `kafka-topics.sh --bootstrap-server $BROKER --create --topic <t> --partitions 12 --replication-factor 3` | RF=3 + `min.insync.replicas=2` là mặc định chuẩn production |
| **Tạo topic có config** | `... --config compression.type=lz4 --config retention.ms=604800000 --config min.insync.replicas=2` | Nhớ `--config` lặp nhiều lần |
| **Xem danh sách topic** | `kafka-topics.sh --bootstrap-server $BROKER --list` | |
| **Mô tả topic** | `kafka-topics.sh --bootstrap-server $BROKER --describe --topic <t>` | In partition, leader, replicas, **ISR** |
| **Topic lệch ISR** | `kafka-topics.sh --bootstrap-server $BROKER --describe --under-replicated-partitions` | ⚠️ Có dòng = **sự cố** |
| **Topic không có leader** | `kafka-topics.sh --bootstrap-server $BROKER --describe --unavailable-partitions` | ⚠️ Partition offline |
| **Xem/sửa config topic** | `kafka-configs.sh --bootstrap-server $BROKER --describe --entity-type topics --entity-name <t>` <br> `kafka-configs.sh --bootstrap-server $BROKER --alter --entity-type topics --entity-name <t> --add-config retention.ms=3600000` | Dùng để phát hiện **config drift** |
| **Xem config broker** | `kafka-configs.sh --bootstrap-server $BROKER --describe --entity-type brokers --entity-name 1` | |
| **Đọc message từ đầu** | `kafka-console-consumer.sh --bootstrap-server $BROKER --topic <t> --from-beginning --max-messages 20` | `--from-beginning` = đọc từ offset 0 |
| **Đọc message có key** | `kafka-console-consumer.sh --bootstrap-server $BROKER --topic <t> --property print.key=true --property print.partition=true --property print.offset=true` | **Bắt buộc** khi debug ordering |
| **Đọc theo partition/timestamp** | `kafka-console-consumer.sh --bootstrap-server $BROKER --topic <t> --partition 3 --offset 12345` | Chính xác hơn cho việc tái hiện lỗi |
| **Produce từ CLI** | `kafka-console-producer.sh --bootstrap-server $BROKER --topic <t> --property "parse.key=true" --property "key.separator=:"` | Gõ `key:value` |
| **Xem consumer group** | `kafka-consumer-groups.sh --bootstrap-server $BROKER --describe --group <g>` | Cột `LAG` + `CURRENT-OFFSET` + `LOG-END-OFFSET` |
| **Xem group đang rebalance** | `kafka-consumer-groups.sh --bootstrap-server $BROKER --describe --group <g> --members` | `CONSUMER-ID` trống = đang rebalance |
| **Reset offset về đầu** | `kafka-consumer-groups.sh --bootstrap-server $BROKER --group <g> --topic <t> --reset-offsets --to-earliest --execute` | **Phải consumer đã dừng** |
| **Reset offset về cuối** | `... --reset-offsets --to-latest --execute` | |
| **Reset offset đến timestamp** | `... --reset-offsets --to-datetime 2026-11-30T10:00:00.000 --execute` | |
| **Dừng 1 consumer** | `kafka-consumer-groups.sh --bootstrap-server $BROKER --group <g> --delete --topic <t>` | Xoá group (consumer phải dừng) |
| **Xem LEO (end offset)** | `kafka-get-offsets.sh --bootstrap-server $BROKER --topic <t> --time -1` | Output `topic:partition:offset` — đây là **LEO**. `--time -2` = offset đầu. ⚠️ Từ Kafka 2.4 tool đã đổi package: `org.apache.kafka.tools.GetOffsetShell` (package cũ `kafka.tools.*` **đã bị xoá**) |
| **Xem HW (high watermark)** | Không có CLI riêng → đọc JMX broker (`kafka.server:type=ReplicaManager` → `RecordLag`, `IsrShrinksPerSec`) | HW = offset cuối đã **replicate** tới follower; nếu HW < LEO thì follower đang lag |
| **Kiểm tra tính toàn vẹn** | `kafka-dump-log.sh --files /var/lib/kafka/data/<t>-0/*.log --print-data-log` | Đọc thẳng file log. Tương đương `kafka-run-class.sh org.apache.kafka.tools.DumpLogSegments` |
| **Test acks / độ trễ** | `kafka-producer-perf-test.sh --topic <t> --num-records 1000000 --record-size 200 --acks all --throughput -1` | Mới ở **4.4** (KIP-1299): `--key-distribution none\|range\|random` + `--record-key-range` + `--random-seed` để benchmark workload **có key** (trước 4.4 tool luôn gửi key=null → benchmark lạc quan, và không test được topic compact) |
| **Test consumer** | `kafka-consumer-perf-test.sh --topic <t> --num-records 1000000 --group-id perf-test` | |
| **Xem metadata quorum** | `kafka-metadata-quorum.sh --bootstrap-server $BROKER describe --status` | Raft: current voters, ISR |
| **Xem API version** | `kafka-cluster.sh --bootstrap-server $BROKER api-versions` | Mới từ 4.4 (KIP-1220), thay `kafka-broker-api-versions.sh` |
| **Dừng broker sạch** | `kafka-server-stop.sh` | |

### 4.2 Bảng "triệu chứng → nguyên nhân → cách kiểm tra → cách sửa"

| Triệu chứng | Nguyên nhân khả dĩ | Cách kiểm tra | Cách sửa |
|---|---|---|---|
| **Lag tăng liên tục** | Consumer xử lý chậm hơn tốc độ produce | `kafka-consumer-groups.sh --describe --group <g>`; so `RecordsConsumedPerSec` (consumer) với `RecordsPerSec` (producer) | Tăng số consumer (cần ≥ số partition); giảm `max.poll.records`; tối ưu xử lý; tách phần chậm ra hàng đợi phụ |
| **Lag tăng vọt rồi tụt** (lúc deploy) | **Rebalance** do consumer restart | `--describe --members` xem `CONSUMER-ID` trống; log broker `Member ... has left the group` | `group.instance.id` (static membership); `CooperativeStickyAssignor`; rolling deploy; KIP-848 `group.protocol=consumer` |
| **Lag tích tụ ở đúng 1 partition** | **Hot key** | `--describe` → cột LAG theo partition: 1 cái cao, phần còn lại = 0 | Shard key (thêm suffix) hoặc tách topic; **tăng partition không giúp** |
| **Consumer restart liên tục** | Vượt `max.poll.interval.ms` → bị kick → rebalance → kick lại | Log: `Member ... sending LeaveGroup`; đo thời gian xử lý 1 batch | Giảm `max.poll.records`; tách xử lý chậm; tăng `max.poll.interval.ms`; `group.instance.id` |
| **Consumer không nhận được partition nào** | Số consumer > số partition | `--describe --members` so số consumer với số partition | Tăng partition (khi đã cân nhắc hot key) hoặc giảm số consumer |
| **Message bị mất (không phải do hết retention)** | Producer dùng `acks=0`; hoặc `send()` không `.get()` → nuốt lỗi | Đọc log producer tìm `TimeoutException`; kiểm tra config `acks` | `acks=all` + `enable.idempotence=true`; **luôn `.get()`** hoặc dùng callback |
| **`OffsetOutOfRangeException`** | Offset đã bị xoá do retention/compaction | Log consumer; kiểm tra `retention.ms` vs độ trễ thực tế | Đặt `auto.offset.reset` rõ ràng; tăng retention; **giảm lag** (nguyên nhân gốc) |
| **`NotLeaderOrFollowerException` liên tục** | Leader vừa chuyển / broker restart | `kafka-topics.sh --describe --topic <t>` xem leader thay đổi | Client tự retry; kiểm tra `unclean.leader.election.enable`; xem log broker |
| **Broker OOM** | `buffer.memory` phía producer quá lớn + quá nhiều partition; `replica.fetch.max.bytes`; cache segment quá nhiều | JMX `kafka.server:type=BrokerTopicMetrics`; `kafka.server:type=java-memory`; `top` | Giảm `buffer.memory`; giảm số partition/broker; tăng heap `-Xmx`; giảm `log.cleaner` cache; dùng `num.io.threads` cân bằng |
| **Broker chậm (p99 latency cao)** | Disk chậm / page cache không đủ / quá nhiều partition / ISR shrink liên tục | `RequestHandlerAvgIdlePercent`; `linux-disk-...` metrics (KIP-1291, 4.4); `iostat` | Dùng **SSD/NVMe**; tăng RAM để page cache; giảm partition; bật compression; kiểm tra `unclean`/leader election |
| **ISR shrink liên tục** | Follower lag > `replica.lag.time.max.ms` (30s) → network/disk chậm | `kafka-topics.sh --describe --under-replicated-partitions`; metric `IsrShrinksPerSec` | Tăng `replica.fetch.max.bytes`; kiểm tra NIC/disk; cân bằng tải giữa broker; tăng `replica.lag.time.max.ms` (nếu chấp nhận rủi ro) |
| **Rebalance storm khi deploy** | Nhiều pod restart cùng lúc | Log coordinator: số lần rebalance trong 1 phút | `group.instance.id`; rolling deploy (`maxUnavailable=1`); tăng `group.initial.rebalance.delay.ms` |
| **Topic không nhận được message** | `auto.create.topics.enable` tắt + topic chưa tạo | `kafka-topics.sh --list` | Tạo topic trước; bật `auto.create` chỉ ở dev |
| **Consumer bị "kẹt" 1 record** | Message lỗi → retry vô hạn → partition đứng | Log consumer lặp lại 1 offset | Retry **giới hạn số lần** + backoff + **DLQ** (`DefaultErrorHandler` + `DeadLetterPublishingRecoverer`) |

### 4.3 Bảng "default quan trọng" (Kafka 4.x) — dùng để trả lời nhanh

| Nhóm | Tham số | Mặc định 4.x |
|---|---|---|
| **Producer** | `acks` | `all` |
| | `enable.idempotence` | `true` |
| | `max.in.flight.requests.per.connection` | `5` |
| | `retries` | `2147483647` |
| | `delivery.timeout.ms` / `request.timeout.ms` | `120000` / `30000` |
| | `linger.ms` / `batch.size` | `5` / `16384` |
| | `compression.type` / `buffer.memory` | `none` / `33554432` |
| **Consumer** | `enable.auto.commit` / `auto.commit.interval.ms` | `true` / `5000` |
| | `max.poll.records` / `max.poll.interval.ms` | `500` / `300000` |
| | `session.timeout.ms` / `heartbeat.interval.ms` | `45000` / `3000` |
| | `fetch.min.bytes` / `max.partition.fetch.bytes` | `1` / `1048576` |
| | `isolation.level` | `read_uncommitted` |
| | `partition.assignment.strategy` | `RangeAssignor,CooperativeStickyAssignor` |
| **Broker** | `min.insync.replicas` / `default.replication.factor` | `1` / `1` — `min.insync.replicas` **cũng override được ở cấp topic** |
| | `num.partitions` | `1` |
| | `log.retention.hours` / `log.retention.bytes` | `168` / `-1` |
| | `log.segment.bytes` | `1073741824` (1GB) |
| | `log.retention.check.interval.ms` | `300000` |
| | `log.segment.delete.delay.ms` | `60000` |
| | `log.cleaner.delete.retention.ms` | `86400000` (1 ngày) |
| | `group.initial.rebalance.delay.ms` | `3000` |
| | `group.min/max.session.timeout.ms` | `6000` / `1800000` |
| | `offsets.topic.replication.factor` / `num.partitions` | `3` / `50` |
| | `transaction.state.log.replication.factor` / `min.isr` / `num.partitions` | `3` / `2` / `50` |
| **Topic** | `cleanup.policy` | `delete` |
| | `retention.ms` / `retention.bytes` | `604800000` (7 ngày) / `-1` |
| | `segment.bytes` / `segment.ms` | `1073741824` / `604800000` |
| | `delete.retention.ms` | `86400000` (1 ngày) — giữ tombstone |
| | `unclean.leader.election.enable` | `false` |
| | `message.max.bytes` | `1048588` (~1MB) |

> ⚠️ **Ba điểm dễ sai:**
> 1. `offsets.topic.replication.factor` mặc định là **3**; con số **50** là `offsets.topic.num.partitions` (số partition), **không** phải replication factor.
> 2. `delete.retention.ms` ở **cấp topic** = **1 ngày** (giữ tombstone của compaction); cấp broker có `log.segment.delete.delay.ms` = **60s** (file đã đánh dấu xoá còn nằm disk bao lâu) và Kafka 4.x đã bổ sung `delete.retention.ms` cấp broker = **7 ngày**.
> 3. **Bảng này gộp 3 tầng khác nhau — đừng trộn khi trả lời phỏng vấn:**
>    - **Client-side** (đặt trong code / `application.properties`): `acks`, `enable.idempotence`, `linger.ms`, `batch.size`, `compression.type`, `buffer.memory`, `max.in.flight.requests.per.connection`, `enable.auto.commit`, `max.poll.records`, `isolation.level`, `partition.assignment.strategy`…
>    - **Broker-level** (`server.properties`, **không** override được ở cấp topic): `default.replication.factor`, `num.partitions`, `log.retention.hours`, `log.segment.bytes`, `group.initial.rebalance.delay.ms`, `group.min/max.session.timeout.ms`, `offsets.topic.*`, `transaction.state.log.*`
>    - **Topic-level** (`kafka-topics.sh --create --config` / `kafka-configs.sh --alter`): `cleanup.policy`, `retention.ms`, `retention.bytes`, `segment.bytes`, `segment.ms`, `delete.retention.ms`, `unclean.leader.election.enable`, `message.max.bytes`, **`min.insync.replicas`**
>
>    → Lưu ý quan trọng: `min.insync.replicas` và `retention.*` / `segment.bytes` có **hai tầng**: giá trị broker là **mặc định**, topic có thể **ghi đè**. Vì vậy câu hỏi *"set `min.insync.replicas` riêng cho từng topic được không?"* → **Được**:
>    ```bash
>    kafka-topics.sh --bootstrap-server $BROKER --create --topic orders \
>      --partitions 6 --replication-factor 3 --config min.insync.replicas=2
>    ```
>    nhưng `default.replication.factor` thì **không** — topic đã tạo thì RF cố định, muốn đổi phải tạo topic mới (tăng RF cần `kafka-reassign-partitions`).

### 4.4 Timeline Kafka 4.x (để trả lời câu "Kafka mới có gì")

| Phiên bản | Ngày | Điểm nhấn |
|---|---|---|
| 3.0 | 2022 | `enable.idempotence=true` mặc định; `acks=all`; `max.in.flight=5` |
| 3.3 | 2023 | **KIP-480** Sticky Partitioner (key=null) |
| 3.9 | 2024 | KIP-1053 `Windows` API; KIP-1048 early access cho share groups |
| **4.0** | 18/03/2025 | **Bỏ ZooKeeper**; KIP-848 server-side rebalance (bật mặc định); Share Groups |
| **4.1** | 04/09/2025 | Share Groups **preview** (KIP-932); Streams Rebalance Protocol early access; OAuth cho SASL |
| **4.2** | 20/02/2026 | Share Groups production-ready; KIP-1222 `RENEW`; KIP-1206 `ShareAcquireMode`; KIP-1224 adaptive batching; KIP-1226 persistent lag metrics; KIP-1071 Streams rebalance **GA**; KIP-1034 Streams DLQ; hỗ trợ Java 25 |
| **4.3** | 22/05/2026 | 25 KIPs / 600+ commits; 4.4.0 đã đưa **4.1 ra khỏi** bộ 3 release được hỗ trợ |
| **4.4** | 22/10/2026 | 25 KIPs / 963 commits; **KIP-1191 DLQ cho Share Groups**; KIP-1323 init share group offset từ file; **KIP-892 transactional state stores**; KIP-1170 unified metadata bootstrap; KIP-1232 deprecate `broker.id`; KIP-1312 unregister controller; KIP-909 rebootstrap khi DNS fail |

---

## GHI CHÚ CUỐI — 5 CÂU NÊN THUỘC LÒNG

1. **"Kafka là append-only log, không phải message queue."** — mở đầu mọi câu trả lời.
2. **"Ordering chỉ trong 1 partition; để giữ ordering thì dùng key."** — và hot key là hệ quả của chính điều đó.
3. **"`acks=all` + `min.insync.replicas=2` + idempotent producer = không mất, không trùng ở tầng broker."** — nhưng exactly-once **chỉ trong phạm vi Kafka**.
4. **"Tăng partition = thêm parallelism, không phải thêm tốc độ vô hạn."** — kèm chi phí cố định.
5. **"Consumer chậm là lỗi thiết kế, không phải lỗi Kafka."** — vì Kafka **không** báo lỗi khi consumer chậm; nó chỉ **xoá message** khi đủ tuổi.

> **Lộ trình gợi ý:** đọc Phần 0 → Phần 1 (đặc biệt 1.1, 1.3, 1.5, 1.9, 1.10) → làm **KF1** và **KF4** trước (chạm core) → **KF2** và **KF5** (đảm bảo dữ liệu) → **KF3, KF6, KF7** → ôn lại bằng Phần 3.
> **Chạy thật:** Docker Kafka 4.4 KRaft ở đầu file. Mọi bài đều nên **chạy và quan sát log**, không chỉ đọc code.




