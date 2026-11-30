# 09 — Concurrency theo kịch bản nghiệp vụ

> Bổ sung cho `03-multithreading.md` (lý thuyết) và `01-java-core.md`.
> Ở đây concurrency được luyện **qua hệ thống thật**: checkout e-commerce, flash sale, API gateway, import file, report, Spring Boot shutdown.
> Mỗi bài 60–120 phút. **Bắt buộc**: viết code **và** test chứng minh đúng (không chỉ "nghe có vẻ đúng").
> Lưu code vào `answers/CTSx.java`. JDK 17+ (virtual thread & `record` cần JDK 21).

---

## ⚙️ Quy tắc bắt buộc cho mọi bài concurrency

1. **Test với N thread** (≥ 10, khuyến nghị 50–100) và **assert** kết quả cuối.
2. **Chạy test nhiều lần** (≥ 100 vòng) — race condition có thể không xuất hiện ở lần đầu.
3. **Không dùng `Thread.sleep` để "giả lập đồng bộ"** trong lõi logic (chỉ dùng để giả lập I/O chậm).
4. **Giải thích bằng lời**: cơ chế đồng bộ bạn chọn, **vì sao**, và **đánh đổi** gì.
5. Nếu bài có bẫy deadlock/race → **viết thêm 1 phiên bản SAI** để thấy nó hỏng thật, rồi giải thích.

**Rubric:** concurrency đúng 4 · test chứng minh 2 · clean code 2 · complexity 1 · giải thích 1.

---

## CTS1 — Pipeline xử lý đơn hàng ★★★
`Chủ đề: ExecutorService · CompletableFuture · timeout · xử lý lỗi`

**Bối cảnh:** Sàn TMĐT nhận 1.000 đơn/ngày. Mỗi đơn cần: (1) lấy thông tin khách, (2) kiểm tra tồn kho, (3) gọi cổng thanh toán. Ba bước này **độc lập với nhau** (khác đơn) → chạy **song song**. Bước thanh toán chậm nhất (~300ms).

**Yêu cầu kỹ thuật:**
1. `OrderProcessor.process(Order)` trả `CompletableFuture<OrderResult>`.
2. 3 bước: `fetchCustomer` (150ms), `checkStock` (100ms), `chargePayment` (300ms).
3. Xử lý **hàng loạt**: `processAll(List<Order>)` → 1 `CompletableFuture` hoàn tất khi **tất cả** xong, trả `List<OrderResult>`.
4. **Timeout**: nếu 1 đơn vượt 2 giây → `orTimeout` → đánh dấu `TIMEOUT`, **không** làm hỏng cả lô.
5. **Lỗi 1 đơn** (giả lập 10% đơn lỗi thanh toán) → đơn đó thất bại, các đơn khác vẫn thành công.
6. **Hiệu năng**: đo thời gian **tuần tự** vs **song song** cho 50 đơn → chứng minh song song nhanh hơn ~3x (bước chậm nhất giới hạn).
7. Dùng **`ThreadPoolExecutor` tự tạo** với `ArrayBlockingQueue` có capacity + `CallerRunsPolicy` (không dùng `Executors.newFixedThreadPool`).

**Code mẫu / khung khởi tạo:**
```java
import java.math.BigDecimal;
import java.util.*;
import java.util.concurrent.*;

public class OrderPipelineSkeleton {

    record Order(String id, String customerId, String sku, BigDecimal amount) {}
    enum Status { SUCCESS, TIMEOUT, FAILED }
    record OrderResult(String orderId, Status status, String transactionId, String message) {}

    interface CustomerApi { String name(String customerId) throws Exception; }
    interface StockApi    { boolean available(String sku) throws Exception; }
    interface PaymentApi { String charge(String orderId, BigDecimal amount) throws Exception; }

    static final class OrderProcessor {
        private final CustomerApi customerApi;
        private final StockApi stockApi;
        private final PaymentApi paymentApi;
        private final ExecutorService executor;

        OrderProcessor(CustomerApi c, StockApi s, PaymentApi p, ExecutorService ex) {
            this.customerApi = c; this.stockApi = s; this.paymentApi = p; this.executor = ex;
        }

        CompletableFuture<OrderResult> process(Order order) {
            // TODO: 3 bước, timeout 2s, lỗi -> OrderResult FAILED
            return CompletableFuture.failedFuture(new UnsupportedOperationException());
        }

        CompletableFuture<List<OrderResult>> processAll(List<Order> orders) {
            // TODO
            return CompletableFuture.failedFuture(new UnsupportedOperationException());
        }
    }

    public static void main(String[] args) throws Exception {
        ThreadPoolExecutor pool = new ThreadPoolExecutor(
                4, 8, 60, TimeUnit.SECONDS, new ArrayBlockingQueue<>(200),
                new ThreadPoolExecutor.CallerRunsPolicy());

        OrderProcessor p = new OrderPipelineSkeleton.OrderProcessor(
                id -> { Thread.sleep(150); return "Khách " + id; },
                sku -> { Thread.sleep(100); return true; },
                (id, amt) -> { Thread.sleep(300); return "TX-" + id; },
                pool);

        List<OrderPipelineSkeleton.Order> orders = new ArrayList<>();
        for (int i = 0; i < 50; i++)
            orders.add(new OrderPipelineSkeleton.Order("O" + i, "C" + i, "CF-001", new BigDecimal("100000")));

        long t0 = System.nanoTime();
        List<OrderPipelineSkeleton.OrderResult> results = p.processAll(orders).get(60, TimeUnit.SECONDS);
        long ms = (System.nanoTime() - t0) / 1_000_000;
        System.out.println("Xong " + results.size() + " đơn trong " + ms + "ms");
        pool.shutdown();
    }
}
```

**Gợi ý tiếp cận:**
- `CompletableFuture.supplyAsync(supplier, executor)` — **luôn truyền `executor`**.
- 3 bước độc lập → `supplyAsync` × 3 rồi `thenCombine` hoặc `allOf` + `thenApply`.
- `orTimeout(2, TimeUnit.SECONDS)` + `exceptionally` để bắt `TimeoutException`.
- `allOf(list.toArray(new CompletableFuture[0]))` → `thenApply(v -> ...)`.

**Câu hỏi phỏng vấn kèm theo:**
1. `thenApply` vs `thenApplyAsync` — chính xác khác nhau thế nào, thread nào chạy?
2. `allOf` trả về kiểu gì? Làm sao lấy được list kết quả? (`thenApply` với mảng kết quả.)
3. `exceptionally` vs `handle` — khác nhau gì? `handle` có xử lý `CancellationException` không?
4. `supplyAsync` không truyền `executor` → chạy ở pool nào? Rủi ro khi app có nhiều task?
5. Vì sao `orTimeout` **không hủy** task đang chạy? Cần làm gì thêm? (Cần hủy thật: `future.cancel(true)` / dùng `Future` + `cancel`.)
6. "1 đơn lỗi" — vì sao **không** nên để exception propagate ra `processAll`? (1 đơn hỏng làm hỏng cả lô.)
7. Nếu 3 bước **không** độc lập (bước 3 cần kết quả bước 2) → viết lại thế nào? (`thenCompose` vs `thenApply` — `flatMap`.)

**Tiêu chí chấm:**
- `processAll` **không** bị 1 đơn lỗi làm hỏng.
- Timeout **được xử lý** và đánh dấu đúng.
- Đo được thời gian tuần tự vs song song, **giải thích** vì sao song song nhanh hơn (giới hạn bởi bước chậm nhất).
- Dùng `ThreadPoolExecutor` tự tạo, giải thích từng tham số.
- Nói được `thenApply` vs `thenApplyAsync` chạy ở thread nào.

---

## CTS2 — Rate limiter cho API gateway ★★★
`Chủ đề: Semaphore · AtomicReference · token bucket`

**Bối cảnh:** Gateway giới hạn **100 request/giây** cho mỗi `clientId`. Khi vượt → trả 429. Nhiều instance của gateway chạy song song → limiter phải **đúng trong 1 process** (bài này giả định 1 process; multi-instance cần Redis).

**Yêu cầu kỹ thuật:**
1. `RateLimiter` với 2 phương án:
   - **(a) Token bucket**: giới hạn **burst** (cho phép dồn token) + tốc độ trung bình.
   - **(b) Sliding window**: đếm chính xác trong 1 giây gần nhất (chính xác hơn nhưng tốn hơn).
2. Mỗi phương án có `tryAcquire()` (không chặn) và `acquire()` (chặn có timeout).
3. **Thread-safe** — dùng `Semaphore` cho (a) và `AtomicReference<Window>` cho (b).
4. **Test**: 200 thread đồng thời gọi `tryAcquire()` → **không được** vượt quota; đo throughput thực tế.
5. Giải thích **vì sao dùng `tryAcquire` chứ không `acquire`** ở tầng HTTP (không muốn giữ thread request khi đã vượt quota).
6. Mô tả cách làm **multi-instance** (Redis + Lua script để atomic) — không cần code.

**Code mẫu / khung khởi tạo:**
```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class RateLimiterSkeleton {

    interface RateLimiter {
        boolean tryAcquire(String key);
        boolean acquire(String key, Duration timeout) throws InterruptedException;
    }

    // TODO: TokenBucketLimiter (Semaphore + scheduled refill)
    // TODO: SlidingWindowLimiter (AtomicReference<long[]> hoặc deque trong lock)

    public static void main(String[] args) throws Exception {
        RateLimiter limiter = null; // TODO
        int threads = 200, perThread = 10;
        AtomicInteger allowed = new AtomicInteger();
        AtomicInteger rejected = new AtomicInteger();

        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch start = new CountDownLatch(1);
        CountDownLatch done = new CountDownLatch(threads);
        for (int t = 0; t < threads; t++) {
            pool.submit(() -> {
                try {
                    start.await();
                    for (int i = 0; i < perThread; i++) {
                        if (limiter.tryAcquire("client-1")) allowed.incrementAndGet();
                        else rejected.incrementAndGet();
                    }
                } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
                finally { done.countDown(); }
            });
        }
        start.countDown();
        done.await(30, TimeUnit.SECONDS);
        pool.shutdown();
        System.out.println("allowed=" + allowed + " rejected=" + rejected);
        // Mong đợi: allowed <= quota, rejected = tổng - allowed
    }
}
```

**Gợi ý tiếp cận:**
- Token bucket: `Semaphore(maxTokens)` + 1 thread `ScheduledExecutorService` **refill** đều mỗi tick → `semaphore.release(tokensPerTick)`.
- Sliding window: mảng `long[] timestamps` của N request gần nhất, dùng `AtomicReference` + `compareAndSet` (CAS) để cập nhật **nguyên tử**; hoặc `ReentrantLock` cho dễ.

**Câu hỏi phỏng vấn kèm theo:**
1. Token bucket vs sliding window — khác nhau thế nào về độ chính xác và burst?
2. Vì sao `tryAcquire` (không chặn) phù hợp hơn ở tầng HTTP? Còn ở tầng **worker nội bộ** thì sao?
3. Token bucket refill bằng `ScheduledExecutorService` có vấn đề gì? (Độ trễ refill, thread không chết, cân nhắc `scheduleAtFixedRate` vs `scheduleWithFixedDelay`.)
4. **Multi-instance** → vì sao `Semaphore` trong JVM không đủ? Giải pháp? (Redis + Lua atomic; hoặc gateway API của Kong/Envoy.)
5. Vì sao rate limit **không phải** biện pháp bảo mật chính? (Chỉ giảm tải; cần thêm auth, WAF.)
6. `Semaphore` vs `RateLimiter` thư viện (Guava) — khi nào dùng cái nào?

**Tiêu chí chấm:**
- **Không vượt quota** trong test (assert cứng).
- Cả 2 phương án đều thread-safe, có test.
- Giải thích đúng trade-off token bucket vs sliding window.
- Nêu được giải pháp multi-instance.
- Giải thích vì sao `tryAcquire` cho HTTP.

---

## CTS3 — Flash sale: giữ chỗ tồn kho ★★★
`Chủ đề: race condition · CAS · ReentrantLock · check-then-act`

**Bối cảnh:** Flash sale 12h, chỉ còn **10 món** hàng giới hạn. **100 request** đến cùng lúc. Yêu cầu: **không bao giờ** bán quá 10 món, mỗi request thành công hoặc thất bại rõ ràng, và **thứ tự ưu tiên** theo thời điểm đến (càng sớm càng được).

**Yêu cầu kỹ thuật:**
1. Implement `FlashSaleService.reserve(String userId, int qty)` với **3 phiên bản**:
   - **(a) SAI — check-then-act** (`if (sold < total) { sold++; }` **không đồng bộ**) → dùng để **chứng minh** race.
   - **(b) `AtomicInteger` + CAS loop** (`compareAndSet`).
   - **(c) `ReentrantLock`**.
2. **Test**: 100 thread × 1 món, chỉ 10 món → assert `sold == 10` **và** số request thành công **== 10**. Chạy **100 lần** → không được lần nào sai.
3. **Bổ sung phiên bản (d)**: `synchronized` — so sánh **performance** với (b) và (c) (đo thời gian 100.000 lượt).
4. **Mô phỏng DB thật**: giải thích SQL tương đương:
   ```sql
   UPDATE flash_sale_stock SET sold_qty = sold_qty + 1
   WHERE sku = 'CF-001' AND sold_qty < total_qty
   RETURNING sold_qty;
   ```
   → giải thích vì sao câu này **atomic** và không cần `SELECT ... FOR UPDATE`.
5. **Bảo mật**: chống 1 user mua nhiều lần → giải thích dùng `Set`/`Map` thread-safe + idempotency key.

**Code mẫu / khung khởi tạo:**
```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.concurrent.locks.*;

public class FlashSaleSkeleton {

    enum Result { SUCCESS, OUT_OF_STOCK, DUPLICATE }

    // TODO: FlashSaleService với 4 phiên bản (a)(b)(c)(d)
    // TODO: reserve(String userId, int qty)

    public static void main(String[] args) throws Exception {
        int total = 10, threads = 100;
        // TODO: chạy 100 thread cùng lúc, đếm SUCCESS / OUT_OF_STOCK
        // TODO: assert sold == 10 && successCount == 10
        // TODO: chạy vòng lặp 100 lần, in "vòng X: sold=10 success=10 OK"
    }
}
```

**Gợi ý tiếp cận:**
- Bản (a): dùng `int sold` không `volatile` → **không chỉ** sai về atomicity mà còn **không nhìn thấy** giá trị mới → 2 lỗi.
- Bản (b): CAS loop:
  ```java
  while (true) {
      int cur = sold.get();
      if (cur >= total) return OUT_OF_STOCK;
      if (sold.compareAndSet(cur, cur + 1)) return SUCCESS;
  }
  ```
- Bản (c): `lock.lock(); try { ... } finally { lock.unlock(); }`.
- Dùng `CountDownLatch` để **cùng khởi động** thật sự (không thì thread chạy lệch nhau → không hiện race).

**Câu hỏi phỏng vấn kèm theo:**
1. **Check-then-act** là gì? Cho 2 ví dụ khác (check-then-act trong `if (!map.containsKey(k)) map.put(k, v)` → có thể **mất** giá trị).
2. Vì sao `volatile int sold` **không** giải quyết được? (Không atomic; `sold++` = read-modify-write 3 lệnh.)
3. CAS là gì? So với `synchronized` thì ưu/nhược thế nào? (`synchronized` **có thể** chặn, an toàn tuyệt đối; CAS không chặn nhưng **có thể phải thử lại** nhiều → **liveness**.)
4. Vì sao cần `CountDownLatch` trong test? (Đảm bảo thread **thật sự** chạy đồng thời.)
5. Trong DB, vì sao `UPDATE ... WHERE sold_qty < total_qty` **tốt hơn** `SELECT ... FOR UPDATE` + `UPDATE`? (1 statement, 1 round-trip, không giữ lock lâu.)
6. **Fairness**: bản CAS có đảm bảo người đến sớm được trước không? (`ReentrantLock(true)` → fair; CAS → không.)
7. Flash sale thật sự ở production dùng gì? (Redis Lua script + hàng đợi MQ, chốt đơn theo thứ tự, giới hạn 1 req/user qua rate limit + token.)

**Tiêu chí chấm:**
- Phiên bản (a) **thật sự hỏng** trong test → có bằng chứng (số liệu sai).
- (b), (c), (d) đều **assert đúng** qua 100 vòng.
- Có **so sánh performance**.
- Giải thích đúng cơ chế CAS và vì sao `volatile` không đủ.
- Trả lời được phiên bản SQL tương đương + lý do atomic.

---

## CTS4 — Cache phía trước: LRU + TTL đa luồng ★★★
`Chủ đề: ConcurrentHashMap · ReadWriteLock · StampedLock · TTL`

**Bối cảnh:** Service có 3 nơi gọi DB nhiều. Thêm cache in-memory: đọc rất nhiều, ghi ít, TTL 5 phút, giới hạn 10.000 entry (LRU evict).

**Yêu cầu kỹ thuật:**
1. `ConcurrentCache<K,V>` với `get(key)`, `put(key, value, ttl)`, `invalidate(key)`.
2. **Thread-safe thật sự** → `ConcurrentHashMap` + `ReentrantReadWriteLock` (hoặc `StampedLock`).
3. **LRU evict** khi vượt giới hạn → dùng `LinkedHashMap` accessOrder **bên trong** `ReentrantLock`, hoặc `ConcurrentHashMap` + `LinkedHashSet` thứ tự.
4. **TTL**: entry hết hạn → `get` trả `null` và xoá.
5. **Vì sao `ConcurrentHashMap` một mình KHÔNG đủ?** (Cấu trúc LRU + TTL cần thao tác nhiều bước → phải atomic → cần lock.)
6. **Vì sao `LinkedHashMap` accessOrder=true không thread-safe?** (LinkedHashMap dùng `afterNodeInsertion`/`afterNodeAccess` sửa linked list → race → có thể **mất node** / **corrupt list**.)
7. **Test**: 50 thread đọc/ghi đồng thời → không exception, không mất entry, không `ConcurrentModificationException`, TTL hoạt động đúng.
8. **So sánh 3 cách**: (a) `synchronized` toàn bộ, (b) `ReentrantReadWriteLock`, (c) `StampedLock` optimistic read → **đo performance** và giải thích.

**Code mẫu / khung khởi tạo:**
```java
import java.time.Duration;
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.locks.*;

public class CacheSkeleton {

    interface Cache<K, V> {
        V get(K key);
        void put(K key, V value, Duration ttl);
        void invalidate(K key);
        int size();
    }

    static final class ConcurrentCache<K, V> implements Cache<K, V> {
        private final int maxSize;
        private final ConcurrentHashMap<K, Entry<V>> map = new ConcurrentHashMap<>();
        private final ReentrantLock lock = new ReentrantLock();
        private final LinkedHashMap<K, Boolean> lru = new LinkedHashMap<>(16, 0.75f, true);
        // TODO: 4 method + inner record Entry<V>(V value, long expiresAt)
    }

    public static void main(String[] args) throws Exception {
        ConcurrentCacheSkeleton.ConcurrentCache<String, String> cache =
            new ConcurrentCacheSkeleton.ConcurrentCache<>(100);
        cache.put("a", "1", Duration.ofSeconds(1));
        System.out.println(cache.get("a"));   // 1
        Thread.sleep(1100);
        System.out.println(cache.get("a"));   // null (hết TTL)
        // TODO: test 50 thread đọc/ghi
    }
}
```

**Gợi ý tiếp cận:**
- Bản **đúng** (b) `ReentrantReadWriteLock`: `get` → read lock; `put` → write lock; thao tác LRU dưới write lock.
- Bản **tối ưu** (c) `StampedLock`: `get` → `tryOptimisticRead` → đọc map → `validate(stamp)`; nếu fail → `readLock()`.
- Bản **đơn giản** (a) `synchronized` trên mọi method.

**Câu hỏi phỏng vấn kèm theo:**
1. Vì sao `ConcurrentHashMap` + `LinkedHashMap` accessOrder cần **2** cấu trúc? Có cách nào chỉ 1 không?
2. `StampedLock` **không reentrant** — hậu quả? (Không dùng được `lock()` rồi `lock()` lại trong cùng thread; và phải unlock đúng stamp.)
3. Optimistic read dùng khi nào hợp lý? (Read nhiều, write hiếm, dữ liệu không nhạy cảm.) Rủi ro của nó?
4. Với 95% hit rate và 10.000 req/s, bạn có dùng cache in-memory không, hay Caffeine/Redis? (Trả lời: Caffeine có **W-TinyLFU** + **tính tỷ lệ hit thực tế** + refresh async → tốt hơn `LinkedHashMap` tự viết.)
5. **Cache stampede** (nhiều request cùng lúc đều miss 1 key) → cách chống? (`computeIfAbsent` / single-flight / TTL jitter.)
6. **Cache invalidation** khi DB đổi: TTL vs pub/sub vs event-driven? Với microservice?
7. Vì sao `get` TTL hết hạn mà **không xoá ngay** có thể gây rò rỉ bộ nhớ? (→ cần janitor thread hoặc xoá lúc đọc.)

**Tiêu chí chấm:**
- Test 50 thread **không lỗi**, entry không mất, TTL đúng.
- Giải thích rõ vì sao cần lock (không chỉ "để an toàn").
- **Đo performance** 3 cách và giải thích kết quả.
- Nêu được `computeIfAbsent` của CHM có **cảnh báo deadlock** khi lambda cập nhật chính map.
- Trả lời được về cache stampede.

---

## CTS5 — Import file lớn song song ★★★
`Chủ đề: producer-consumer · BlockingQueue · partition · bounded memory`

**Bối cảnh:** Hàng đối tác gửi file CSV **5 triệu dòng** (~800MB) mỗi đêm. Máy có 2GB RAM. Cần import vào DB mà **không OOM**, và **nhanh hơn** xử lý tuần tự.

**Yêu cầu kỹ thuật:**
1. Đọc file bằng `BufferedReader` (dòng), **không** `Files.readAllLines`.
2. **Producer** đọc file → đưa vào `BlockingQueue` (capacity hữu hạn, VD 10.000).
3. **4 consumer** parse + `persist` (batch 1.000 dòng/lần).
4. **Cờ dừng an toàn**: producer dừng khi hết file → **đẩy 4 "poison pill"** (`null`) để mỗi consumer thoát → **không deadlock**.
5. **Bẫy chính**: giải thích vì sao dùng `queue.put()` + cờ `done` **không có poison pill** → **deadlock** (consumer đã thoát nhưng producer kẹt trong `put`).
6. **Bộ nhớ**: đo RAM khi xử lý 5 triệu dòng → phải **ổn định** (O(batch + queue), không O(file)).
7. **Song song hóa thật**: chia file thành N lô theo **byte offset** (vì file CSV có header) → mỗi lô 1 task → đo tuần tự vs song song.
8. **Báo cáo**: tổng số dòng, số lỗi parse, số lô lỗi.

**Code mẫu / khung khởi tạo:**
```java
import java.io.*;
import java.nio.file.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class ImportSkeleton {

    record Row(int lineNo, String raw) {}

    static final class CsvImporter {
        private final Path file;
        private final BlockingQueue<String> queue = new ArrayBlockingQueue<>(10_000);
        private final AtomicLong parsed = new AtomicLong();
        private final AtomicLong failed = new AtomicLong();

        CsvImporter(Path file) { this.file = file; }

        void importAll(int consumers) throws Exception {
            // TODO: producer thread + N consumer threads + poison pill
        }

        List<String> readBatch(List<String> buffer, int batchSize) {
            // TODO: lấy tối đa batchSize dòng từ queue (bằng poll với timeout),
            //       trả về list đã parse
            return List.of();
        }
    }

    public static void main(String[] args) throws Exception {
        // TODO: tạo file CSV 200k dòng để test, chạy importer, in thống kê + thời gian
    }
}
```

**Gợi ý tiếp cận:**
- Poison pill: `queue.put(null)` — nhưng `ArrayBlockingQueue` **không cho null**! → dùng **sentinel object** (`Row.END`) thay vì `null`. (**Đây là chi tiết hay bị sót — `ArrayBlockingQueue.put(null)` ném `NullPointerException`!**)
- Hoặc dùng cờ `volatile boolean done` + `queue.offer(x, 100, MILLISECONDS)` để không kẹt.
- `take()` (chặn) cho consumer; `poll(timeout)` cho batch.

**Câu hỏi phỏng vấn kèm theo:**
1. Vì sao **không** dùng `Files.readAllLines()` với file 800MB? (`readAllLines` đọc hết vào RAM → OOM; dùng `Files.lines()` (lazy) hoặc `BufferedReader`.)
2. `Files.lines()` trả `Stream<String>` — nó **đóng** file không? (Không tự đóng → phải dùng trong try-with-resources.)
3. Poison pill: vì sao `ArrayBlockingQueue` **không cho phép null**? Dùng sentinel thay thế thế nào?
4. Bẫy deadlock "producer kẹt trong `put` khi consumer đã dừng" — giải thích dòng thời gian và 2 cách tránh.
5. Vì sao `LinkedBlockingQueue` **không giới hạn** là rủi ro? (`new LinkedBlockingQueue<>()` → capacity = `Integer.MAX_VALUE` → OOM nếu producer nhanh hơn consumer.)
6. Chia file theo **byte offset** — vì sao không chia theo số dòng? Và làm sao xử lý **dòng bị cắt** ở ranh giới lô? (Đọc thêm đến hết dòng.)
7. Vì sao batch insert (1.000/lần) nhanh hơn insert từng dòng? (Giảm round-trip + overhead transaction.)
8. Back-pressure nếu DB chậm hơn đọc file → queue đầy → producer chặn → **đây là điều bạn muốn**. Giải thích.

**Tiêu chí chấm:**
- Import 200k dòng **không OOM** (đo RAM hoặc lý luận về bộ nhớ).
- Không deadlock, không mất dòng (assert tổng parsed = tổng dòng).
- Poison pill dùng **sentinel hợp lệ** (không dùng `null` với `ArrayBlockingQueue`).
- Giải thích được bẫy `put` + cờ `done`.
- Đo & so sánh tuần tự vs song song.

---

## CTS6 — Graceful shutdown & resource management (Spring Boot) ★★★
`Chủ đề: ThreadPoolExecutor · shutdown · RejectedExecutionHandler · ThreadFactory`

**Bối cảnh:** Service Spring Boot xử lý job gửi email hàng loạt. Khi deploy/k8t scale-in, app phải **dừng nhận job mới** nhưng **chờ job đang chạy xong** (không mất email). Hiện tại job đôi khi **bị mất** khi pod bị kill.

**Yêu cầu kỹ thuật:**
1. Tạo `ThreadPoolExecutor` với: `core=4`, `max=8`, `keepAlive=60s`, `ArrayBlockingQueue(200)`, `ThreadFactory` tự đặt tên `email-worker-N`, `RejectedExecutionHandler` tự viết.
2. `RejectedExecutionHandler` tự viết: khi reject → log + **đẩy vào hàng đợi dự phòng** (`BlockingQueue`) để không mất job.
3. **Shutdown an toàn**:
   - `@PreDestroy` → `executor.shutdown()` → `awaitTermination(30s)` → nếu chưa xong → `shutdownNow()`.
   - Dùng `Runtime.getRuntime().addShutdownHook(...)` khi không dùng Spring.
4. **Test**:
   - Submit 1.000 job vào queue 200 → chứng minh **không mất job** (đếm đủ 1.000) với `CallerRunsPolicy` hoặc handler tự viết.
   - Gọi `shutdown()` giữa chừng → job đang chạy **vẫn hoàn thành**, job chưa bắt đầu **không bị mất** (với `shutdown()`, task trong queue vẫn được chạy!).
   - `shutdownNow()` → task đang chạy bị `interrupt()` → task phải **bắt `InterruptedException`** và trả về `status = CANCELLED` (không nuốt).
5. **Đo**: số job hoàn thành / timeout / reject / thời gian chờ trung bình trong queue.
6. Giải thích **vì sao `Executors.newFixedThreadPool` nguy hiểm** (queue không giới hạn → OOM) và **vì sao `CallerRunsPolicy` có thể nguy hiểm ở tầng web** (giữ thread request → thread exhaustion → timeout hàng loạt).

**Code mẫu / khung khởi tạo:**
```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;
import java.util.concurrent.locks.*;

public class GracefulShutdownSkeleton {

    record Job(String id, String payload) {}

    static final class EmailWorker {
        private final ThreadPoolExecutor executor;
        private final BlockingQueue<Job> deadLetter = new LinkedBlockingQueue<>();
        private final AtomicInteger completed = new AtomicInteger();
        private final AtomicInteger failed = new AtomicInteger();
        private final AtomicInteger rejected = new AtomicInteger();

        EmailWorker() {
            ThreadFactory tf = new ThreadFactory() {
                private final AtomicInteger seq = new AtomicInteger(1);
                public Thread newThread(Runnable r) {
                    Thread t = new Thread(r, "email-worker-" + seq.getAndIncrement());
                    t.setDaemon(false);   // để shutdown() có thời gian chờ
                    return t;
                }
            };
            this.executor = new ThreadPoolExecutor(
                    4, 8, 60, TimeUnit.SECONDS, new ArrayBlockingQueue<>(200),
                    tf, this::onRejected);
        }

        private void onRejected(Runnable r, ThreadPoolExecutor ex) {
            // TODO: log + đẩy job vào deadLetter + rejected.incrementAndGet()
        }

        void submit(Job job) {
            executor.execute(() -> {
                try {
                    process(job);
                    completed.incrementAndGet();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    failed.incrementAndGet();
                } catch (Exception e) {
                    failed.incrementAndGet();
                }
            });
        }

        void process(Job job) throws InterruptedException {
            Thread.sleep(50);   // giả lập gọi SMTP
        }

        void shutdown() {
            // TODO: shutdown -> awaitTermination -> shutdownNow
        }
    }

    public static void main(String[] args) throws Exception {
        // TODO: test 1000 job, shutdown giữa chừng, in thống kê
    }
}
```

**Gợi ý tiếp cận:**
- `ThreadFactory` đặt tên thread → **cực kỳ quan trọng khi debug** (jstack).
- `t.setDaemon(false)` vs `true`: daemon thread bị kill đột ngột khi JVM thoát → mất job.
- `RejectedExecutionHandler` custom: cần giữ reference tới `Job` — vì `Runnable` đã bị wrap, hãy dùng 1 `Job` wrapper class có `run()` và giữ `Job` bên trong.

**Câu hỏi phỏng vấn kèm theo:**
1. `shutdown()` vs `shutdownNow()` khác nhau thế nào? Task đang chạy xử lý ra sao?
2. `awaitTermination` trả về `false` → làm gì? Timeout nên đặt bao nhiêu?
3. Vì sao `@PreDestroy` quan trọng hơn `shutdown hook` trong Spring? (Spring quản lý vòng đời bean → `@PreDestroy` chạy đúng thứ tự.)
4. Trong **Kubernetes**, pod bị `SIGTERM` → có bao lâu để xử lý? (`terminationGracePeriodSeconds` mặc định 30s — phải **ngắn hơn** thời gian shutdown của bạn.)
5. `CallerRunsPolicy` ở tầng web: chuyện gì xảy ra khi queue đầy? (Thread request bị chiếm → **thread exhaustion** → toàn bộ request timeout.) Vì sao `AbortPolicy` đôi khi an toàn hơn cho web?
6. "Không mất job" — nếu app **vẫn bị kill cứng** (OOM killer) thì sao? (→ cần **durable queue**: Kafka/RabbitMQ/SQS, không phải in-memory.)
7. Vì sao `Executors.newCachedThreadPool` nguy hiểm? (`maxPoolSize = Integer.MAX_VALUE`.)

**Tiêu chí chấm:**
- Test **không mất job** (assert đủ 1.000) và shutdown **không đứt**.
- `ThreadFactory` đặt tên đúng, task bắt `InterruptedException` đúng cách.
- Giải thích `shutdown` vs `shutdownNow` và vì sao cần `awaitTermination`.
- Nêu được giới hạn của in-memory queue (không bền vững) → durable queue.
- Giải thích rủi ro `CallerRunsPolicy` ở tầng web.

---

## CTS7 — Circuit breaker + timeout + retry ★★★
`Chủ đề: state machine · thread-safe transition · Semaphore bulkhead · backoff + jitter`

**Bối cảnh:** Service đặt vé gọi API của hãng bay. API đôi khi timeout hoặc trả 500. Bạn không muốn 10.000 request đồng thời đổ hết lên API chết (làm nó chết hẳn).

**Yêu cầu kỹ thuật:**
1. `CircuitBreaker` với 3 trạng thái: `CLOSED` → `OPEN` → `HALF_OPEN`.
   - `CLOSED`: cho qua, đếm lỗi liên tiếp.
   - Quá `failureThreshold` → `OPEN`: **fail fast** (ném exception, **không** gọi service).
   - Sau `openDuration` → `HALF_OPEN`: cho tối đa `halfOpenMaxCalls` request thử.
     - Tất cả thành công → `CLOSED` (reset bộ đếm).
     - Có 1 thất bại → `OPEN` lại (reset timer).
2. **Tất cả transition phải thread-safe** (nhiều thread cùng gọi).
3. **Bulkhead**: tối đa **K** request đồng thời đi ra service → `Semaphore`.
4. **Timeout**: mỗi call có timeout (VD 2s).
5. **Retry**: tối đa 2 lần, **exponential backoff + jitter**.
6. **Test**:
   - Mô phỏng service luôn fail → sau `failureThreshold` lần, breaker **mở** → các call sau **fail fast** (đo: service **không** còn được gọi).
   - Mô phỏng service hồi phục → sau `openDuration`, breaker **HALF_OPEN** → 1 call thành công → **CLOSED** → service được gọi lại bình thường.
   - 200 thread đồng thời với bulkhead K=10 → **không bao giờ** có quá 10 request đồng thời tới service (đếm bằng `AtomicInteger`).
7. **Vẽ state diagram ASCII** trong bài nộp.

**Code mẫu / khung khởi tạo:**
```java
import java.time.Duration;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class CircuitBreakerSkeleton {

    enum State { CLOSED, OPEN, HALF_OPEN }

    @FunctionalInterface
    interface Service { String call() throws Exception; }

    static final class CircuitBreaker {
        private final int failureThreshold;
        private final Duration openDuration;
        private final int halfOpenMaxCalls;
        private final Semaphore bulkhead;

        private volatile State state = State.CLOSED;
        private final AtomicInteger consecutiveFailures = new AtomicInteger();
        private final AtomicInteger halfOpenCalls = new AtomicInteger();
        private volatile long openedAt;

        CircuitBreaker(int failureThreshold, Duration openDuration, int halfOpenMaxCalls, int bulkheadSize) {
            // TODO
            this.failureThreshold = failureThreshold;
            this.openDuration = openDuration;
            this.halfOpenMaxCalls = halfOpenMaxCalls;
            this.bulkhead = new Semaphore(bulkheadSize);
        }

        <T> T execute(Service s) throws Exception {
            // TODO: check state -> tryAcquire bulkhead -> call -> ghi nhận success/failure
            throw new UnsupportedOperationException();
        }

        State state() { return state; }
    }

    public static void main(String[] args) throws Exception {
        // TODO: test mở/đóng breaker, test bulkhead với 200 thread
    }
}
```

**Gợi ý tiếp cận:**
- `state` là `volatile` để các thread thấy trạng thái mới.
- Transition `OPEN → HALF_OPEN` cần **atomic**: dùng `AtomicReference<State>` + `compareAndSet` để chỉ **một** thread thắng việc mở cửa HALF_OPEN.
- `halfOpenCalls` đếm số request đã được cho qua trong HALF_OPEN → vượt `halfOpenMaxCalls` → reject.
- Với `Semaphore`, `acquire` trong `try/catch/finally` → `release()` **luôn** trong `finally`.

**Câu hỏi phỏng vấn kèm theo:**
1. Circuit breaker khác **timeout** và khác **retry** thế nào? Khi nào dùng cái nào?
2. Vì sao cần **jitter** trong exponential backoff? (Không có jitter → nhiều client cùng retry **đúng lúc** → lại làm service chết.)
3. Vì sao cần **bulkhead** nếu đã có circuit breaker? (CB ngắt mạch nhưng vẫn cho **tối đa K** request lọt qua → bảo vệ tài nguyên hạn chế như connection pool.)
4. Retry có nguy hiểm gì? (Retry storm → **retry amplification**; retry thao tác **không idempotent** → trùng lặp.)
5. Vì sao HALF_OPEN cần **giới hạn số request** thử? (Cho 1.000 request lọt qua thì service chết lại ngay.)
6. State machine này có **race** nào không? (2 thread cùng thấy OPEN → cùng chuyển HALF_OPEN → `AtomicReference` + CAS giải quyết.)
7. Trong production, dùng thư viện (Resilience4j) hay tự viết? Vì sao?

**Tiêu chí chấm:**
- Test chứng minh **fail fast** (service không còn được gọi sau khi mở).
- Test chứng minh **đóng lại** sau khi hồi phục.
- Bulkhead test: **không quá K** request đồng thời.
- Transition thread-safe, giải thích được race và cách chặn.
- Vẽ được state diagram + giải thích vì sao cần jitter & bulkhead.

---

## CTS8 — Request context (ThreadLocal/MDC) & virtual thread ★★★
`Chủ đề: ThreadLocal · memory leak · CompletableFuture context · virtual thread`

**Bối cảnh:** Mỗi HTTP request có 1 `traceId` ghi vào log. Team dùng `ThreadLocal` để lưu `traceId` và `userId`. Khi xử lý **bất đồng bộ** (`CompletableFuture`) hoặc chuyển sang thread khác, `traceId` **biến mất** → log rối, không truy vết được. Và khi deploy lên Java 21, team muốn chuyển sang **virtual thread**.

**Yêu cầu kỹ thuật:**
1. `RequestContext` với `ThreadLocal<String> traceId` + `ThreadLocal<String> userId`.
2. **Chứng minh** `traceId` **bị mất** khi qua `CompletableFuture` (in `Thread.currentThread().getName()` + `traceId` ở từng stage).
3. **Sửa lại** theo 2 cách:
   - (a) Truyền `traceId` **tường minh** qua tham số / `Map` của context.
   - (b) **Wrapper** (`TaskDecorator`-style): `wrap(Runnable)` → copy context của thread hiện tại sang thread đích.
4. **Memory leak**: chứng minh `ThreadLocal` không bị GC trong thread pool → sửa bằng `remove()` trong `finally`.
5. **Virtual thread** (Java 21+): viết 1 ví dụ so sánh:
   - Platform thread pool 200 thread xử lý 5.000 task **I/O-bound** (giả lập `sleep(100ms)`).
   - Virtual thread per task (`Executors.newVirtualThreadPerTaskExecutor()`).
   - Đo thời gian → giải thích vì sao virtual thread **thắng áp đảo** cho I/O-bound.
   - **Trên JDK 17** (máy bạn): dùng `newFixedThreadPool` để minh hoạ **cùng ý tưởng**, và ghi rõ khác biệt.
6. Giải thích **giới hạn** của virtual thread: (a) không tăng CPU-parallelism; (b) `ThreadLocal` trong VT → mỗi VT 1 entry → memory; (c) vẫn cần **giới hạn connection pool**; (d) `synchronized` + blocking → trước Java 24 **pin** carrier thread.

**Code mẫu / khung khởi tạo:**
```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class ContextSkeleton {

    static final class RequestContext {
        private static final ThreadLocal<String> TRACE_ID = new ThreadLocal<>();
        private static final ThreadLocal<String> USER_ID = new ThreadLocal<>();
        static void setTraceId(String id) { TRACE_ID.set(id); }
        static String traceId() { return TRACE_ID.get(); }
        static void clear() { TRACE_ID.remove(); USER_ID.remove(); }
    }

    static Runnable wrap(Runnable task) {
        // TODO: copy context của thread hiện tại, chạy task, finally remove() trong thread đích
        return task;
    }

    static String describe(String stage) {
        return stage + " [thread=" + Thread.currentThread().getName()
             + ", traceId=" + RequestContext.traceId() + "]";
    }

    public static void main(String[] args) throws Exception {
        RequestContext.setTraceId("trace-abc");
        System.out.println(describe("main"));

        ExecutorService pool = Executors.newFixedThreadPool(2);
        CompletableFuture<String> f = CompletableFuture
                .supplyAsync(() -> describe("supplyAsync"), pool)
                .thenApply(s -> s + " | " + describe("thenApply"))
                .thenApplyAsync(s -> s + " | " + describe("thenApplyAsync"), pool);
        System.out.println(f.get());
        pool.shutdown();
    }
}
```

**Gợi ý tiếp cận:**
- `wrap`: capture `traceId`/`userId` ở thread gọi → trong `run()` của thread đích: `set` → `task.run()` → `finally { clear(); }`.
- Chứng minh memory leak: tạo `ThreadLocal` với object lớn, đưa vào thread pool, để thread sống → đo heap không giảm (`jmap -histo`).
- Virtual thread: `Executors.newVirtualThreadPerTaskExecutor()` (Java 21+). Trên JDK 17 → `newFixedThreadPool(200)` và **ghi chú** rằng đây là mô phỏng.

**Câu hỏi phỏng vấn kèm theo:**
1. `ThreadLocal` trong `InheritableThreadLocal` — rủi ro gì khi dùng thread pool? (Giá trị của thread cha bị "mang" vào thread con → rò rỉ.)
2. Vì sao `ThreadLocal` **không** bị GC khi thread sống? (Entry giữ strong ref tới value trong `Thread.threadLocals`.)
3. `CompletableFuture` + `ThreadLocal`: ngoài việc mất context, còn vấn đề gì? (VD Spring `SecurityContextHolder`, `RequestContextHolder`, `MDC`.)
4. Spring có sẵn cơ chế nào? (`TaskDecorator` + `@Async` → copy context; `TransmittableThreadLocal` của Alibaba là 1 giải pháp phổ biến.)
5. Virtual thread: khi nào **không** dùng? (CPU-bound; cần pin thread lâu; `ThreadLocal` nặng; cần `synchronized` trên critical section dài → trước Java 24 pin carrier.)
6. Virtual thread có thay thế được thread pool không? (Không — vẫn cần **giới hạn** số request đồng thời ở tầng DB.)
7. Java 24 (JEP 491) sửa điều gì về `synchronized` + virtual thread? (Không còn pin carrier thread.)

**Tiêu chí chấm:**
- **Chứng minh** context bị mất (có output thật) và **sửa được** (có output sau khi sửa).
- Giải thích memory leak + có `remove()` trong `finally`.
- So sánh platform vs virtual thread **có số liệu**.
- Nêu được 3-4 giới hạn của virtual thread.
- Nêu được cơ chế của Spring (`TaskDecorator`).

---

# PHẦN 2: CHECKLIST TỰ ĐÁNH GIÁ (15 câu)

1. `synchronized` và `ReentrantLock` khác nhau ở 4 điểm nào?
2. `volatile` đảm bảo gì và **không** đảm bảo gì? Ví dụ counter sai.
3. "Happens-before" nghĩa là gì? Liệt kê 5 quan hệ.
4. Vì sao `Executors.newFixedThreadPool` nguy hiểm trong production?
5. `ThreadPoolExecutor` xử lý task mới theo thứ tự nào? Khi nào reject?
6. `ConcurrentHashMap` (Java 8) khác `Hashtable` ở điểm nào?
7. `BlockingQueue`: `put` vs `offer`, `take` vs `poll` — khác nhau gì?
8. Vì sao consumer trong producer-consumer **bắt buộc** try/catch?
9. `thenApply` vs `thenApplyAsync` — thread nào chạy?
10. `ThreadLocal` gây memory leak thế nào? Cách chống?
11. Deadlock: 4 điều kiện? 3 cách phá?
12. `CountDownLatch` vs `CyclicBarrier` vs `Semaphore` — dùng khi nào?
13. Circuit breaker 3 trạng thái? Vì sao cần jitter khi retry?
14. Bulkhead khác thread pool size thế nào?
15. Virtual thread khác platform thread? Khi nào **không** dùng?

---

# PHẦN 3: CHEAT SHEET DEBUG

```bash
# Dump thread (tìm DEADLOCK, BLOCKED)
jstack <pid> > threads.txt
jcmd <pid> Thread.print

# Histogram object (tìm memory leak)
jmap -histo:live <pid> | head -40
jcmd <pid> GC.class_histogram

# Heap dump
jmap -dump:live,format=b,file=heap.hprof <pid>

# GC stats
jstat -gcutil <pid> 1000

# Flight Recorder (profiler miễn phí trong JDK)
java -XX:StartFlightRecording=duration=60s,filename=app.jfr -jar app.jar
jcmd <pid> JFR.start name=x duration=60s filename=app.jfr

# Phân tích thread dump online
# https://fastthread.io
```
