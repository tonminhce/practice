# 03 — Multithreading / Concurrency

> Đây là phần **phân biệt Middle và Senior**. Câu hỏi "vì sao code này sai?" là dấu hiệu bạn đã vượt Middle.
> Phỏng vấn thường hỏi: **thread-safe không? Vì sao? Nếu 100 thread chạy cùng lúc thì sao?**

---

# PHẦN 1: LÝ THUYẾT

## 1.1. Tạo thread

| Cách | Đặc điểm |
|---|---|
| `new Thread(runnable).start()` | không quản lý được, không join, không trả kết quả |
| `implements Runnable` | **nên dùng** — tách task khỏi logic, tái sử dụng được |
| `implements Callable<V>` | có thể **trả về kết quả** và **ném exception** → dùng với `Future` |
| `ExecutorService` | **chuẩn production** — quản lý pool, queue, shutdown |
| `CompletableFuture` | xử lý bất đồng bộ + composition |
| `parallelStream()` | CPU-bound, ngắn; **không** dùng cho I/O-blocking |
| **Virtual Thread** (Java 21+) | nhẹ, 1:1 với carrier thread → hàng triệu thread OK; **không dùng để tăng CPU-parallelism** |

**Luồng:**

```java
public class MyTask implements Runnable {
    @Override public void run() { /* ... */ }
}
new Thread(new MyTask(), "worker-1").start();

public class MyCall implements Callable<String> {
    @Override public String call() throws Exception { return "ok"; }
}
Future<String> f = executor.submit(new MyCall());
```

> `Callable` **không** được phép ném checked exception khi gọi trực tiếp → bọc `FutureTask`.

## 1.2. `synchronized` vs `ReentrantLock`

| | `synchronized` | `ReentrantLock` |
|---|---|---|
| Cú pháp | keyword | object, phải `unlock` trong `finally` |
| Tự release? | ✅ (cả khi throw) | ❌ (phải `finally`) |
| `tryLock` / `tryLock(timeout)` | ❌ | ✅ |
| `lockInterruptibly` | ❌ | ✅ |
| Có thể **fair** (công bằng) | ❌ | ✅ (`new ReentrantLock(true)`) |
| Hỗ trợ nhiều điều kiện (`Condition`) | ❌ (chỉ `wait/notify` trên 1 monitor) | ✅ (`newCondition()`) |
| `ReentrantReadWriteLock` | ❌ | ✅ (đọc song song, ghi loại trừ) |
| Điều chỉnh hiệu năng (JVM tối ưu lock) | ✅ (biased locking, coarse-grained) | ❌ |

**Vấn đề kinh điển của `synchronized`:**
- **Không reentrant?** → Có, là reentrant (cùng thread vào lại monitor). OK.
- **Không interrupt được** khi đang chờ monitor → dùng `ReentrantLock.lockInterruptibly()`.
- **Không timeout** → `tryLock`.
- **Hold lock quá lâu** → block cả thread khác.

> `ReentrantLock` **luôn** phải `unlock` trong `finally`:
> ```java
> lock.lock();
> try { /* ... */ } finally { lock.unlock(); }
> ```

## 1.3. `volatile` và Java Memory Model (JMM)

**JMM quy định 3 thứ có thể "sai":**
1. **Visibility** — thread khác không thấy giá trị mới.
2. **Atomicity** — lệnh bị chia nhỏ, đọc-ghi không nguyên tử.
3. **Ordering (reordering)** — CPU/JIT đảo thứ tự lệnh.

**`volatile` đảm bảo:**
- ✅ **Visibility**: giá trị ghi vào main memory, thread khác đọc thấy.
- ✅ **Ordering**: không reorder lệnh đọc/ghi volatile với lệnh trước/sau nó (acquire/release semantics).
- ❌ **KHÔNG đảm bảo atomicity**.

**Ví dụ kinh điển — `volatile` không đủ:**
```java
volatile int counter = 0;
void increment() { counter++; }   // read-modify-write: KHÔNG atomic
```
→ vẫn sai khi nhiều thread chạy. Phải dùng `AtomicInteger`, `synchronized`, `LongAdder`.

**Visibility (không cần atomicity):**
```java
volatile boolean running = true;
// thread khác đọc `running` → luôn thấy giá trị mới nhất
```

**Ví dụ "tính năng lạ" của `volatile`:**
```java
private volatile boolean stop = false;
void run() { while (!stop) { ... } }
void shutdown() { stop = true; }   // thread khác sẽ thoát vì volatile đảm bảo visibility
```
(Đây là lý do `Thread.interrupt()` cho tốc độ shutdown, nhưng `volatile` vẫn cần khi dùng cờ cờ.)

**Các cơ chế khác tạo happens-before:**
- `synchronized` (monitor enter → exit)
- `Lock.unlock()` → `lock()` của lock khác (cùng lock)
- `Thread.start()` → mọi ghi trong thread cha **trước** `start()` → thread con
- **Mọi hành động trong thread** → `Thread.join()` trả về
- `ExecutorService.submit()` → `Future.get()` trả về
- `CountDownLatch.countDown()` → `await()` trả về
- `BlockingQueue.put()` → `take()`
- `AtomicXxx` (volatile semantics bên trong)

> **Happens-before là "đường may" duy nhất để JMM đảm bảo bạn nhìn thấy giá trị mới.** Nếu không có happens-before, đọc là **hoàn toàn hợp lệ** về mặt JMM → race condition.

## 1.4. Atomic & CAS

- `AtomicInteger`, `AtomicLong`, `AtomicBoolean`, `AtomicReference`, `AtomicIntegerArray`.
- **CAS** = Compare-And-Swap (`compareAndSet`) → thao tác **lock-free** (không khoá), dựa trên `sun.misc.Unsafe`/`VarHandle`.
- **ABA problem**: giá trị A → B → A, CAS không nhận ra đã thay đổi. Giải pháp: `AtomicStampedReference`, version number.
- **`LongAdder`**: khi contention cao → nhiều `Cell` (stripe) cộng dồn → **scale tốt hơn `AtomicLong`** cho counter đọc nhiều ghi ít. (Đọc = tổng các cell, không atomic tuyệt đối → dùng khi cần xấp xỉ.)
- `java.util.concurrent.atomic` vs `synchronized`: atomic thường nhanh hơn khi critical section ngắn.

## 1.5. `ExecutorService` & `ThreadPoolExecutor`

**7 tham số cốt lõi:**
```java
new ThreadPoolExecutor(
    corePoolSize,          // số thread tối thiểu giữ sống
    maximumPoolSize,       // số thread tối đa
    keepAliveTime,         // thời gian sống thread dư
    unit,                  // đơn vị thời gian
    workQueue,             // hàng đợi task
    threadFactory,         // đặt tên thread (rất quan trọng khi debug)
    rejectionHandler       // xử lý khi queue đầy & đã max thread
);
```

**Luồng xử lý task:**
```
task đến
  → nếu số thread hiện tại < corePoolSize          → tạo thread mới
  → else nếu workQueue chưa đầy                     → task vào queue
  → else nếu số thread < maximumPoolSize            → tạo thread mới
  → else                                             → reject theo policy
```

**4 `RejectedExecutionHandler`:**
- `AbortPolicy` (mặc định) → ném `RejectedExecutionException`.
- `CallerRunsPolicy` → **thread gọi** chạy task → giảm tải hệ thống (back-pressure), nhưng có thể block caller.
- `DiscardPolicy` → **im lặng bỏ** task (nguy hiểm — mất dữ liệu).
- `DiscardOldestPolicy` → bỏ task cũ nhất rồi thử lại.

**`Executors` — tại sao KHÔNG dùng trong production:**
| Factory | Vấn đề |
|---|---|
| `newFixedThreadPool(n)` | queue là `LinkedBlockingQueue` **không giới hạn** → task tích tụ vô hạn → **OOM** |
| `newSingleThreadExecutor()` | như trên |
| `newCachedThreadPool()` | queue `SynchronousQueue` + `max = Integer.MAX_VALUE` → **tạo vô hạn thread** khi task đến nhanh → OOM |
| `newScheduledThreadPool(n)` | `ScheduledThreadPoolExecutor` dùng `DelayedWorkQueue` — **không giới hạn** |

→ **Luôn `new ThreadPoolExecutor(...)` với `ArrayBlockingQueue` có capacity hữu hạn + `CallerRunsPolicy`.**

**Sizing pool:**
- **CPU-bound**: `cores + 1`.
- **I/O-bound**: `cores * (1 + W/C)` (W = thời gian wait, C = thời gian compute) — vd `2 * (1 + 200/50) = 10`.
- Bắt đầu bằng `cores * 2` rồi **đo lại** (metric `activeCount`, `queue size`, `task latency`).

**Shutdown:**
```java
executor.shutdown();                                    // không nhận task mới, chờ task đang chạy
executor.awaitTermination(30, TimeUnit.SECONDS);
if (!executor.isTerminated()) executor.shutdownNow();   // ép dừng
```
> **`shutdown()` trong `@PreDestroy`** để không mất task khi app shutdown.

## 1.6. Concurrent Collections

| Collection | Đặc điểm |
|---|---|
| `ConcurrentHashMap` | Java 8: **CAS + bucket-level lock** (không lock cả bảng). Cấu trúc: array `Node[]` + linked list → tree. `null` key/value **không cho phép**. Iterator **weakly consistent** (không ném CME). `computeIfAbsent`/`merge` an toàn. |
| `CopyOnWriteArrayList` | Mọi thao tác ghi → **copy toàn bộ mảng** → cực nhanh khi đọc nhiều ghi ít (listener list, cache nhỏ). **O(n) mỗi lần ghi**. |
| `CopyOnWriteArraySet` | Tương tự, dựa trên COWList. |
| `ConcurrentLinkedQueue` | Lock-free queue không giới hạn. |
| `LinkedBlockingQueue` / `ArrayBlockingQueue` | **Blocking**, có capacity (Array) hoặc không (Linked), `put`/`take` block. Hàng đợi chuẩn cho producer-consumer. |
| `SynchronousQueue` | capacity 0 — `put` chỉ thành công nếu có `take` đang chờ. |
| `PriorityBlockingQueue` | có thứ tự ưu tiên. |
| `DelayQueue` | element chỉ sẵn sàng sau một delay. |
| `ConcurrentSkipListMap` | bản concurrent của `TreeMap` (ordered). |
| `ConcurrentHashMap.newKeySet()` | tập hợp concurrent, nhanh hơn `CopyOnWriteArraySet` khi ghi nhiều. |

> **Java 8 vs 7 trong `ConcurrentHashMap`**: Java 7 dùng phân đoạn (segment, 16 mảng con, mỗi segment 1 lock) → Java 8 bỏ segment, dùng CAS cho insert bucket rỗng + synchronized trên bucket đầu (head node) cho bucket có đụng độ. **Chi tiết này hay được hỏi.**

## 1.7. `BlockingQueue` & Producer-Consumer

**4 phương thức chính:**
| Method | Chặn? | Ném exception? |
|---|---|---|
| `put(e)` | ✅ khi đầy | ❌ |
| `take()` | ✅ khi rỗng | ❌ (trả `InterruptedException`) |
| `offer(e)` | ❌ | ✅ `false` khi đầy |
| `poll(timeout)` | ✅ có timeout | ❌ (trả `null` khi hết timeout) |

→ **`offer`/`poll` KHÔNG ném `InterruptedException`; `put`/`take` CÓ.**

**Pattern đúng:**
```java
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100);

// producer
while (!Thread.currentThread().isInterrupted()) {
    queue.put(task);          // chặn khi đầy
}

// consumer
while (true) {
    Task t = queue.take();     // chặn khi rỗng
    try { process(t); }
    catch (Exception e) { log.error(e); }   // BẮT BUỘC, nếu không consumer chết → mất task
}
```
> **Bẫy kinh điển:** exception trong consumer làm thread chết → producer đầy queue → deadlock toàn hệ thống. Luôn try/catch trong vòng lặp consumer.

## 1.8. `ReadWriteLock`, `StampedLock`, `Semaphore`, `CountDownLatch`, `CyclicBarrier`

- **`ReentrantReadWriteLock`**: nhiều reader cùng lúc, writer loại trừ. **Không reentrant cho write khi đang giữ read** → có thể deadlock. Vẫn **không reentrant cho read→write upgrade** → `IllegalMonitorStateException`.
- **`StampedLock`**: có **optimistic read** (`tryOptimisticRead` → `validate(stamp)`), nhanh hơn nhiều khi read nhiều. **Không reentrant, không hỗ trợ Condition.** Phải unlock đúng stamp → dễ sai.
- **`Semaphore`**: giới hạn số lượng tài nguyên đồng thời (VD: tối đa 10 request ra DB). `acquire()`/`release()` (phải release trong `finally`), `tryAcquire(timeout)`.
- **`CountDownLatch`**: đếm xuống 0 → `await()` đi qua. 1 lần. Dùng để "chờ tất cả task xong".
- **`CyclicBarrier`**: N thread chờ đủ rồi cùng đi tiếp, có thể dùng lại.
- **`Phaser`**: mở rộng của barrier, dynamic parties.

## 1.9. `Future` & `CompletableFuture`

```java
Future<String> f = executor.submit(() -> "hello");
String r = f.get();     // block
```

**`Future` hạn chế:** chỉ `get()` (block), không compose, không callback, không exception tốt.

**`CompletableFuture`:**
```java
CompletableFuture<String> cf = CompletableFuture
    .supplyAsync(() -> fetchUser(), executor)      // có giá trị trả về
    .thenApply(u -> u.getName())                   // <-- CHẠY TRONG CÙNG THREAD
    .thenApplyAsync(u -> enrich(u), executor)      // <-- chạy thread khác
    .thenAccept(System.out::println)
    .exceptionally(ex -> { log.error(ex); return "fallback"; });
```

**Điểm phải nhớ (rất hay hỏi):**
- `thenApply` **không** tạo thread mới → chạy trên thread hoàn thành stage trước. Nếu stage trước chạy trong common pool thì `thenApply` **cũng chạy trong common pool** → có thể **chiếm cạn thread của common pool**.
- `thenApplyAsync` → chạy trên `ForkJoinPool.commonPool()` **trừ khi** truyền `executor`.
- **Luôn truyền `executor` riêng** cho các task CPU-bound nặng, tránh khiến `commonPool` bị nghẽn (common pool = `cores - 1` thread).
- `allOf(...)` → `CompletableFuture<Void>`; `thenApply(v -> ...)` để gom kết quả. `anyOf` → chạy song song, lấy cái đầu xong.
- `exceptionally` chỉ xử lý **exception**, không xử lý `CancellationException`.
- `handle((r, ex) -> ...)` xử lý cả hai.
- **`orTimeout`** (Java 9+) → hoàn thành với `TimeoutException` nếu quá hạn.
- **Cancellation:** `future.cancel(true)` → `CancellationException` khi `get()`.

**Cẩn thận:** `CompletableFuture.supplyAsync` **không giữ context thread-local** của caller (trừ khi dùng `ThreadLocal` wrapper cụ thể) → `MDC` (log context), `SecurityContext`, `RequestContext` **mất** khi bất đồng bộ → dùng `TaskDecorator` (Spring) hoặc truyền context thủ công.

## 1.10. `ThreadLocal`

- Mỗi thread có **bản riêng** của biến → không cần `synchronized`.
- Dùng cho: `MDC` (log traceId), `SecurityContextHolder`, `RequestContext`, `SimpleDateFormat` (không thread-safe).
- **Bẫy memory leak (rất hay hỏi):** thread-local của thread pool **không bị GC** khi thread sống lâu → **phải `remove()` trong `finally`**:
  ```java
  try { context.set(v); doWork(); }
  finally { context.remove(); }
  ```
- Với `InheritableThreadLocal`: child thread **copy** giá trị lúc tạo → có thể gây leak trong thread pool (giá trị của thread cha bị "mang" vào).

## 1.11. Deadlock

**4 điều kiện cần đồng thời:**
1. **Mutual exclusion** (loại trừ lẫn nhau).
2. **Hold and wait** (giữ lock A, chờ lock B).
3. **No preemption** (không cưỡng chế lấy lại lock).
4. **Circular wait** (vòng tròn chờ).

**Ví dụ kinh điển:**
```java
// Thread 1
synchronized (a) { synchronized (b) { } }
// Thread 2
synchronized (b) { synchronized (a) { } }
```

**Cách phòng tránh:**
- **Thống nhất thứ tự khóa** (luôn khóa theo thứ tự alphabet của tên/id) → phá vòng tròn.
- **Giảm phạm vi lock** (khóa nhỏ nhất có thể).
- **Dùng `tryLock` + timeout** thay vì `lock()`:
  ```java
  if (!lock1.tryLock(1, TimeUnit.SECONDS)) return;
  try { if (!lock2.tryLock(1, TimeUnit.SECONDS)) return; try { ... } finally { lock2.unlock(); } }
  finally { lock1.unlock(); }
  ```
- **Tránh nested lock** — ưu tiên cấu trúc dữ liệu không cần lock (đọc nhiều → `CopyOnWriteArrayList`, `ConcurrentHashMap`).
- `ThreadMXBean.findDeadlockedThreads()` để phát hiện.
- **`jstack <pid>`** để dump thread → tìm "Found one Java-level deadlock".

## 1.12. Liveness & Memory model nâng cao

- **Starvation** (đói): thread không bao giờ được cấp CPU/lock vì thread khác chiếm → giải pháp: `fair` lock, `yield`, `Thread.yield()`.
- **Livelock**: các thread cứ "nhường nhau" mà không tiến triển.
- **Race condition:** hành vi phụ thuộc timing.
- **`Thread.sleep` không đảm bảo thứ tự** — chỉ là "nghỉ tối thiểu".

## 1.13. Virtual Threads (Java 21+) — *hot topic 2026*

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    IntStream.range(0, 1_000_000).forEach(i ->
        executor.submit(() -> handle(i)));
}
```

**Đặc điểm:**
- **1:1 với OS thread?** → **Không.** Virtual thread = **user-mode thread** chạy trên **carrier thread** (platform thread) của `ForkJoinPool`.
- **Rẻ** (~ vài KB stack, được lưu trong heap) → tạo hàng triệu thread OK.
- **Blocking I/O không chặn carrier thread** (dùng continuation + `AsyncTask`) → đây là điểm mạnh lớn nhất.
- **KHÔNG dùng `synchronized` pin carrier thread** khi block (Java 21/22) → Java 24 (JEP 491) đã sửa: `synchronized` **không còn pin** carrier thread.
- **Phù hợp:** I/O-bound (call API, đọc DB, HTTP server xử lý hàng trăm nghìn request đồng thời).
- **KHÔNG phù hợp:** CPU-bound (vẫn giới hạn bởi số core → dùng platform thread pool), hay khi cần `ThreadLocal` nặng (mỗi virtual thread 1 ThreadLocal entry → memory).
- **Pin:** `synchronized` + `Object.wait()`, native method, và trước Java 24 → pin carrier → giảm throughput.
- **`ThreadLocal` trong virtual thread** → cần cẩn trọng về memory (mỗi VT có bản riêng).
- Vẫn cần **giới hạn** số request đồng thời ở tầng connection pool (DB chỉ chịu được N connection) → dùng `Semaphore`.

**Khuyến nghị thực tế:** Java 17 (LTS phổ biến) → dùng thread pool platform cho hầu hết. Khi lên 21+ và app I/O-bound (API gateway, proxy, crawler) → virtual thread là lựa chọn mạnh.

## 1.14. Debug & công cụ

- `jstack <pid>` — dump thread, tìm deadlock.
- `jmap -histo:live <pid>` — histogram object (tìm memory leak).
- `jcmd <pid> Thread.print` — giống jstack.
- `jstat -gcutil <pid> 1000` — theo dõi GC.
- **Heap dump:** `jmap -dump:live,format=b,file=heap.hprof <pid>` → mở bằng Eclipse MAT / VisualVM → tìm **dominator tree**, **leak suspects**.
- **Thread dump phân tích:** tìm thread `BLOCKED`, `WAITING (parking)`, `RUNNABLE` bị giữ lâu.
- **async-profiler** / **JFR** (Java Flight Recorder, free trong JDK): `-XX:StartFlightRecording=duration=60s,filename=app.jfr` → phân tích với JMC.
- Công cụ online: `https://fastthread.io` để phân tích thread dump.

---

# PHẦN 2: TEST NHANH (18 câu — trả lời không tra cứu)

1. `synchronized` và `ReentrantLock` khác nhau 6 điểm? Liệt kê.
2. `volatile` đảm bảo 2 điều gì? **Không** đảm bảo điều gì? Cho ví dụ counter sai.
3. `i++` trong 10 thread chạy đồng thời → kết quả? 3 cách sửa?
4. "Happens-before" nghĩa là gì? Liệt kê 5 quan hệ happens-before bạn biết.
5. `LongAdder` khác `AtomicLong` khi nào?
6. Vì sao KHÔNG dùng `Executors.newFixedThreadPool` trong production?
7. `ThreadPoolExecutor` xử lý task mới theo thứ tự nào? Khi nào reject?
8. 4 `RejectedExecutionHandler` — khác nhau gì? Handler nào "an toàn" nhất cho web server?
9. `ConcurrentHashMap` (Java 8) khác `Hashtable` và `Collections.synchronizedMap` ở điểm nào?
10. `CopyOnWriteArrayList` dùng khi nào? Chi phí là gì?
11. `put` vs `offer` trong `BlockingQueue` — khác nhau gì? `take` vs `poll`?
12. Vì sao consumer trong producer-consumer **bắt buộc** phải try/catch?
13. `thenApply` vs `thenApplyAsync` — khác nhau gì? Khi nào cái nào chạy ở thread nào?
14. `CompletableFuture` dùng `commonPool` mặc định — bao nhiêu thread? Rủi ro khi dùng?
15. `ThreadLocal` gây memory leak thế nào? Cách chống?
16. 4 điều kiện của deadlock? 2 cách phá?
17. `CountDownLatch` vs `CyclicBarrier` vs `Semaphore` — dùng khi nào?
18. Virtual thread là gì? Có thay thế được thread pool không? Khi nào **KHÔNG** dùng?

---

# PHẦN 3: BÀI TẬP

> **Quy tắc bắt buộc cho mọi bài concurrency:** viết code, sau đó **chứng minh tính đúng đắn bằng test** (chạy nhiều thread, đếm kết quả), và **chứng minh bạn hiểu vấn đề race condition** bằng cách viết thêm 1 phiên bản **SAI** (để thấy fail) và giải thích vì sao sai.

---

## M1 — Counter thread-safe, 3 cách (độ khó: ★★☆)

**Yêu cầu:** `Counter` có `increment()`, `decrement()`, `get()`.
1. **Cách 1:** `synchronized`.
2. **Cách 2:** `AtomicInteger`.
3. **Cách 3:** `LongAdder`.
4. **Cách 4 (bonus):** `ReentrantLock`.

**Test bắt buộc:** 10 thread × 100.000 lần `increment()` → kết quả cuối **phải** = 1.000.000. Chạy **nhiều lần** (vòng lặp 100 lần) vì race condition **có thể không xuất hiện ở lần chạy đầu**.

**Ghi vào bài nộp:**
- Phiên bản **sai** (không đồng bộ) → kết quả thực tế thường ra bao nhiêu? Giải thích vì sao.
- So sánh **performance** (đo thời gian của 4 cách, chạy 3 lần lấy trung bình).
- Với 100 thread thay vì 10 → cách nào nhanh nhất? Tại sao `LongAdder` thắng?
- **`synchronized` trên 1 method có tốn hơn `synchronized` trên 1 biến không?** Giải thích (bias locking / coarse-grained locking trong JVM).

---

## M2 — Producer-Consumer với `BlockingQueue` (độ khó: ★★★)

**Yêu cầu:**
- 1 `BlockingQueue<Task>` (capacity 100).
- **3 producer** sinh task (id 1..1000 mỗi producer), **4 consumer** xử lý.
- Consumer xử lý task **mất thời gian ngẫu nhiên** (giả lập I/O: `Thread.sleep(random)`).
- Kết thúc: **không deadlock, không mất task, không trùng task**.

**Bắt buộc:**
- Dùng `ArrayBlockingQueue`.
- **Cơ chế dừng an toàn:** dùng **cờ `volatile boolean done`** + `queue.offer(task, timeout)` để tránh producer chết khi queue đầy và consumer đã dừng (đây là **bẫy kinh điển**: dùng `put()` vô điều kiện + cờ cờ → **deadlock**).
- Consumer bắt buộc `try/catch` bên trong vòng lặp.
- Đếm số task đã xử lý và **assert = 3000**.

**Câu hỏi bắt buộc:**
- Vì sao `put()` trong producer + cờ `done` gây **deadlock**? Giải thích dòng thời gian.
- Nếu 1 consumer bị `throw exception` không catch → chuyện gì xảy ra? Minh hoạ.
- Đổi `ArrayBlockingQueue` → `LinkedBlockingQueue` → khác gì (lock, throughput)?
- Nếu thay `BlockingQueue` bằng `ConcurrentLinkedQueue` (non-blocking) thì code cần đổi gì? Phải xử lý "rỗng" bằng cách nào?

---

## M3 — `ThreadPoolExecutor` tùy chỉnh + shutdown graceful (độ khó: ★★★)

**Yêu cầu:** Xây dựng 1 executor cho app "gửi email":
- `corePoolSize = 4`, `maximumPoolSize = 8`, `keepAlive = 60s`, `ArrayBlockingQueue(200)`, `CallerRunsPolicy`.
- **`ThreadFactory` tự định nghĩa** để thread có tên `email-worker-1`, `email-worker-2`... (quan trọng khi debug).
- Mỗi task có **timeout 5 giây** → `Future.get(5, SECONDS)` → nếu timeout → `cancel(true)` + ghi log.
- **`shutdown()` an toàn** trong `@PreDestroy` (giả lập bằng `Runtime.addShutdownHook`).

**Bắt buộc:**
- Đo & in: số task hoàn thành, số task timeout, số task bị reject, **thời gian chờ trung bình trong queue**.
- **Test back-pressure:** submit **1000 task** vào queue 200 → chứng minh `CallerRunsPolicy` **không làm mất task** (đếm đủ 1000).
- `RejectedExecutionHandler` tự viết: khi reject → ghi log + **đẩy vào hàng đợi dự phòng** (mô phỏng dead-letter queue).

**Câu hỏi:**
- Vì sao `CallerRunsPolicy` **an toàn** hơn `DiscardPolicy` cho web server? Nhưng có nhược điểm gì?
- Nếu `corePoolSize = 0` và `keepAlive = 30s` → `allowCoreThreadTimeOut` mặc định false → điều gì xảy ra?
- Task của bạn **CPU-bound hay I/O-bound**? Sizing pool ra sao?
- `CallerRunsPolicy` + `queue đầy` + `maximumPoolSize đã đạt` → thread gọi bị block → trong Spring MVC, thread request bị giữ → hệ quả gì? (timeout, thread exhaustion)

---

## M4 — LRU Cache thread-safe (độ khó: ★★★)

**Yêu cầu:** (mở rộng C4 từ Java Core) Implement `ConcurrentLruCache<K,V>`:
- Dùng `ConcurrentHashMap<K, Node<K,V>>` + `ReentrantReadWriteLock` (hoặc `StampedLock`).
- `get`/`put` O(1), eviction đúng LRU.
- **Thread-safe thật sự** (không race trên linked list).

**Bắt buộc:**
- Giải thích **vì sao `ConcurrentHashMap` một mình KHÔNG đủ** (cấu trúc doubly-linked list vẫn cần đồng bộ).
- Giải thích **vì sao `LinkedHashMap` accessOrder=true KHÔNG thread-safe**.
- **Test:** N thread đọc/ghi đồng thời → không exception, không mất entry, không `ConcurrentModificationException`.
- So sánh 3 phương án: (a) `synchronized` toàn bộ, (b) `ReentrantReadWriteLock`, (c) `StampedLock` optimistic read → **đo performance** và giải thích kết quả.

**Câu hỏi:**
- Với cache dùng cho **mọi request đọc nhiều, ghi ít**, phương án nào tốt nhất? Vì sao?
- Nếu thêm **TTL (time-to-live)** → cần thêm cấu trúc gì? (thay vì dùng `ScheduledExecutorService` xoá định kỳ → hãy so sánh 2 cách)

---

## M5 — Deadlock & cách phá (độ khó: ★★★)

**Yêu cầu:**
1. Viết chương trình **tạo deadlock** (2 thread, 2 lock) — **cố tình để treo**, nhưng có `timeout` để không treo máy. In `jstack`-style thông tin hoặc dùng `ThreadMXBean.findDeadlockedThreads()` để **phát hiện**.
2. Viết **3 cách phá deadlock**:
   - (a) **Thống nhất thứ tự khóa**.
   - (b) **`tryLock` + timeout**.
   - (c) **Loại bỏ nested lock** (dùng cấu trúc dữ liệu không cần 2 lock).
3. Với mỗi cách: giải thích **cơ chế phá vòng tròn chờ**.

**Bắt buộc:**
- Test mỗi cách chạy **10.000 lần** → không lần nào deadlock.
- Nêu rõ **tên thread** và dùng `Thread.setName` để dễ debug.

**Câu hỏi:**
- `synchronized` vs `ReentrantLock` — cái nào **dễ gây deadlock hơn** khi quên `unlock`? Giải thích.
- Trong production, bạn làm gì khi hệ thống bị deadlock? (jstack → phân tích → `kill -3 <pid>` để dump thread mà không kill process)
- `tryLock` + timeout có nhược điểm gì (so với `lock()`)?
- Deadlock vs **starvation** vs **livelock** — phân biệt.

---

## M6 — `CompletableFuture` + `ThreadLocal` (độ khó: ★★★)

**Yêu cầu:**
1. 3 API độc lập, mỗi API trả về user + orders (mỗi call giả lập 300ms).
   - Gọi **song song** bằng `CompletableFuture` → so sánh thời gian với gọi **tuần tự**.
   - In thời gian thực tế → chứng minh song song **nhanh hơn ~3x**.
2. **Đường ống:** `fetchUser` → `thenApply` map → `thenApplyAsync` enrich → `thenAccept` log.
   - **In `Thread.currentThread().getName()`** ở mỗi stage → chứng minh `thenApply` chạy **cùng thread** với stage trước, `thenApplyAsync` chạy **thread khác**.
3. **Xử lý lỗi:** 1 API **luôn fail** → dùng `exceptionally` / `handle` để fallback, không làm hỏng cả pipeline.
4. **`ThreadLocal` (MDC giả lập):** đặt `traceId` vào `ThreadLocal` ở thread chính → in ra ở mỗi stage.
   - **Chứng minh** `traceId` **bị mất** trong `thenApplyAsync` (vì khác thread).
   - **Sửa:** truyền context thủ công (viết `TaskDecorator`-style wrapper) → `traceId` xuất hiện đúng.
5. **Timeout:** `orTimeout` / `completeOnTimeout` cho API chậm.

**Câu hỏi bắt buộc:**
- `thenApply` vs `thenApplyAsync` — **chính xác** khác nhau thế nào? Thread nào chạy?
- `CompletableFuture.supplyAsync` không truyền `executor` → dùng pool nào? Có vấn đề gì khi app có nhiều task?
- `exceptionally` vs `handle` — khác nhau gì? `handle` xử lý cả `CancellationException` không?
- `allOf` trả về kiểu gì? Làm sao lấy được list kết quả?
- `CompletableFuture` có phải là "thread-safe" không? Có thể gọi `complete()` từ nhiều thread không?

---

## M7 — Bài tổng hợp: "Rate limiter + Circuit breaker" (độ khó: ★★★★)

> Bài này giống bài phỏng vấn Senior/Architect — thiết kế 1 class thật.

**Yêu cầu:**
1. **`RateLimiter`**: tối đa **N request/giây**, đa luồng, dùng `Semaphore` + refill theo thời gian (hoặc token bucket thuần).
2. **`CircuitBreaker`**: trạng thái `CLOSED → OPEN → HALF_OPEN`.
   - `CLOSED`: cho qua, đếm lỗi.
   - Quá ngưỡng lỗi → `OPEN`: **fail fast** (trả lỗi ngay, không gọi service).
   - Sau `cooldown` → `HALF_OPEN`: cho thử **giới hạn N request**; thành công → `CLOSED`, thất bại → `OPEN` lại.
3. **`bulkhead`**: tối đa K request đồng thời đi ra service (chống cạn connection pool) → `Semaphore`.

**Bắt buộc:**
- Tất cả state transition **thread-safe**.
- **Test bằng cách:**
  - Chạy 100 thread đồng thời → xác minh rate limiter **không vượt** N/giây.
  - Mô phỏng service fail → xác minh circuit **mở** đúng ngưỡng, rồi **đóng lại** sau khi service hồi phục.
  - Mô phỏng 200 request trong khi bulkhead chỉ cho 10 → phải có 190 request bị **đợi hoặc từ chối**, không phải 200 request cùng chạy.
- Vẽ **state diagram** (bằng ASCII) trong bài nộp.

**Câu hỏi:**
- Vì sao dùng `Semaphore` cho bulkhead thay vì chỉ dựa vào thread pool size?
- Circuit breaker khác **timeout** + **retry** thế nào? Khi nào dùng cái nào?
- Retry cần **exponential backoff + jitter** — vì sao cần jitter?
- Nếu không có bulkhead, điều gì xảy ra khi DB chậm? (cascade failure)

---

# PHẦN 4: Câu hỏi phỏng vấn Multithreading (đọc trước để trả lời tự nhiên)

1. *"Class của bạn thread-safe không? Chứng minh."*
2. *"Ở đâu bạn dùng `synchronized` trong dự án thật?"*
3. *"Khi nào bạn chọn `ConcurrentHashMap` thay vì `Hashtable`?"*
4. *"Giải thích deadlock và cách tránh trong dự án bạn."*
5. *"Bạn đã xử lý race condition nào trong dự án? Làm sao phát hiện?"*
6. *"Thread pool của bạn size bao nhiêu? Vì sao?"*
7. *"Sự khác biệt giữa `wait()` và `sleep()`?"* (`wait` release monitor; `sleep` không; `wait` phải trong synchronized)
8. *"Có 100 request đến cùng lúc, xử lý song song thế nào?"*
9. *"Parallel stream có an toàn không?"* (không nếu có side-effect; cẩn thận `forEach` không đảm bảo thứ tự)
10. *"Volatile và Atomic khác nhau gì?"*
11. *"Nếu một request mất 30 giây, bạn xử lý timeout thế nào? Thread bị block thì sao?"*
12. *"Bạn có dùng virtual thread chưa? Khi nào?"*
