# 01 — Java Core

---

# PHẦN 1: LÝ THUYẾT (checklist bắt buộc)

> Đọc kỹ, đánh dấu ✅/❌ mỗi mục. Mục nào ❌ thì ghi vào "phiếu học" và ôn lại vào ngày 9.

## 1.1. `==` vs `equals()` vs `hashCode()`

| Toán tử/Method | So sánh gì | Với object |
|---|---|---|
| `==` | **tham chiếu** (địa chỉ vùng nhớ) | 2 object khác instance dù có cùng field → `false` |
| `equals()` | **giá trị logic** (do bạn định nghĩa) | `true` nếu 2 object "cùng nội dung" |
| `hashCode()` | mã băm của nội dung | phải **nhất quán** với `equals` |

**Contract bắt buộc (sẽ hỏi 100% ở vòng lý thuyết):**
1. Nếu `a.equals(b) == true` thì `a.hashCode() == b.hashCode()`.
2. Nếu `a.hashCode() == b.hashCode()` thì **chưa chắc** `a.equals(b) == true` (hash có thể trùng).
3. `equals` phải **đối xứng** (`a.equals(b) == b.equals(a)`), **bắc cầu** (`a.equals(b) && b.equals(c) → a.equals(c)`), **nhất quán** (gọi nhiều lần cho cùng kết quả).
4. Vi phạm → `HashMap`/`HashSet` tìm kiếm sai, có thể mất phần tử.

**Đã override `equals` thì phải override `hashCode`** (dùng `Objects.hash(...)`).

**Câu hỏi hay:** *"Vì sao `hashCode` không override bằng `new Random().nextInt()`?"* → vì contract phải ổn định trong 1 vòng đời (đặt vào `HashMap` rồi tìm phải ra).

**Câu hỏi hay 2:** *"Override `equals` mà không override `hashCode` thì chuyện gì xảy ra?"* → hash lấy theo identity → 2 object "bằng nhau" nằm ở 2 bucket khác nhau → `HashSet` coi như 2 phần tử, `map.get()` không tìm thấy.

---

## 1.2. String & Immutability

- `String` **immutable** (final class, final fields). Mọi thao tác "sửa" đều tạo object mới → an toàn thread, dùng chung làm key của `HashMap` an toàn, có thể intern.
- **String Pool**: literal `s1 = "abc"` → vào pool. `s2 = new String("abc")` → **không** vào pool (Java 7+ `new String` không tự intern). `s1 == s2` → `false`.
  ```java
  String a = "hello";
  String b = "hello";           // a == b → true  (cùng pool)
  String c = new String("hello"); // a == c → false
  String d = c.intern();          // a == d → true
  ```
- **`final` khác `immutable`**: `final class` = không subclass (không đảm bảo immutable với field mutable); `immutable` = state không đổi sau khi tạo.
- `StringBuilder` (không đồng bộ, nhanh) vs `StringBuffer` (synchronized, an toàn khi chia sẻ nhiều thread). Trong thực tế StringBuilder là lựa chọn mặc định.
- `String.split(",")` dùng **regex** → overhead; chuỗi đơn giản nên dùng `indexOf`/`substring`. Ngoài ra `"a,b,,".split(",")` → `["a","b"]` (bỏ trailing empty).
- `substring` từ Java 7+ **không copy** (offset + length vào `byte[]` chung) → giữ reference toàn bộ chuỗi gốc trong bộ nhớ (memory leak kinh điển khi substring từ chuỗi rất lớn).
- `equalsIgnoreCase` dùng `toUpperCase(Locale.ROOT)` + `toLowerCase` — dùng `Locale.ROOT` để tránh lỗi Turkish locale ("I" vs "ı").
- `intern()` — đưa vào pool.

---

## 1.3. Collections — bảng so sánh phải nhớ

| Collection | Cấu trúc | Truy cập | Ghi chú |
|---|---|---|---|
| `ArrayList` | mảng động | O(1) index, O(n) insert giữa | `Arrays.copyOf` khi grow (1.5x) |
| `LinkedList` | linked list | O(n) index, O(1) đầu/cuối | Không dùng trong thực tế (cache kém) |
| `HashMap` | bảng băm + bucket linked list → **tree** | O(1) avg | treeify khi bucket ≥ 8 & table ≥ 64; load factor 0.75 |
| `TreeMap` | Red-Black Tree | O(log n) | sorted, hỗ trợ range query |
| `LinkedHashMap` | HashMap + linked list doubly | O(1) | giữ thứ tự chèn → **LRU cache** |
| `ArrayDeque` | deque mảng vòng | O(1) đầu/cuối | thay `Stack`, thay `Queue` |
| `PriorityQueue` | binary heap | O(log n) | không sorted toàn bộ, chỉ head là min |
| `HashSet` | dùng HashMap | O(1) | |
| `TreeSet` | Red-Black Tree | O(log n) | sorted |

**`HashMap` chi tiết (rất hay hỏi):**
- Node: `hash`, `key`, `value`, `next`.
- `hash(key) = h ^ (h >>> 16)` — trộn high bit xuống để tránh nhiều key có hash giống nhau → giảm va chạm bucket.
- **Treeify**: bucket có ≥ 8 node → chuyển thành Red-Black Tree (log n thay vì n). Điều kiện phụ: capacity ≥ 64, nếu không thì resize trước.
- **Resize** khi `size > capacity * loadFactor` → nhân đôi capacity, giữ nửa list vào bucket mới.
- **Chống DoS**: `HashMap` trong Java 7 từng dính hash collision O(n²); Java 8 xử lý bằng treeify.
- **Không thread-safe** → dùng `ConcurrentHashMap`.
- `HashMap` cho phép `null` key 1 lần; `Hashtable` không cho phép null key/value.

**Fail-fast iterator:**
- `ArrayList`, `HashMap` có `modCount`; iterator giữ `expectedModCount`. Nếu cấu trúc bị sửa giữa lúc iterate → ném `ConcurrentModificationException`.
- Dùng `Iterator.remove()` hoặc `removeIf()` để sửa an toàn.
- `ConcurrentHashMap` iterator là **weakly consistent** → không ném CME.

**Arrays vs List:**
- `Arrays.asList(...)` → **fixed-size view**, `add()` ném `UnsupportedOperationException`; `set()` được.
- `List.of(...)` (Java 9+) → immutable, **null bị chặn**, `set/add` ném `UnsupportedOperationException`.
- `new ArrayList<>(List.of(...))` → mutable copy.

**Collections vs Stream:** stream là lazy + 1 lần, không reusable. `parallelStream()` dùng `ForkJoinPool.commonPool()`, **không** dùng cho I/O-bound (blocking) → phải tránh, hoặc dùng `ThreadPoolExecutor` riêng.

---

## 1.4. Exception hierarchy

```
Throwable
├── Error            (lỗi hệ thống, không nên catch: OutOfMemoryError, StackOverflowError)
└── Exception
    ├── RuntimeException   (UNCHECKED — không bắt buộc khai báo/catch)
    │   ├── NullPointerException, ArithmeticException, IndexOutOfBoundsException
    │   ├── ClassCastException, IllegalArgumentException, IllegalStateException
    │   └── ConcurrentModificationException
    └── Exception          (CHECKED — bắt buộc khai báo `throws` hoặc catch)
        ├── IOException, SQLException, ClassNotFoundException
        └── InterruptedException
```

- **Checked exception** = lỗi người lập trình **buộc phải xử lý** (đọc file, gọi DB, gọi service ngoài).
- **Unchecked** = lỗi logic, thường do bug.
- `try-with-resources` (Java 7+): tự đóng `AutoCloseable`, hỗ trợ **suppressed exception**.
- `finally` luôn chạy (trừ khi `System.exit`/JVM crash) — tránh `return` trong `finally` (nuốt mất exception).
- Multi-catch: `catch (IOException | SQLException e)` — không được có quan hệ cha-con (không catch `Exception` cùng `IOException`).
- `final` vs `finally`: `final` = modifier; `finally` = block luôn chạy; `finalize()` = đã deprecated (Java 9+), không dùng.
- **Không bao giờ** `catch (Exception e) {}` rồi bỏ qua — nuốt lỗi.
- Custom exception: extend `RuntimeException` nếu unchecked, thêm `serialVersionUID`, ctor `(message)` và `(message, cause)`.

---

## 1.5. Generics & Type Erasure

- **Type erasure**: generic bị xoá ở bytecode → `List<String>` và `List<Integer>` cùng runtime type là `List` → **không** overload được theo generic, phải dùng `List<String>` vs `List<? extends Number>`.
- **Wildcards:**
  - `List<? extends Number>` → chỉ **đọc** (Producer) → dùng `List<? super Integer>` khi **ghi** (Consumer).
  - Nguyên tắc **PECS**: Producer Extends, Consumer Super.
- **Generic method** vs **generic class**.
- Không dùng primitive (`int`) làm type argument → dùng `Integer`.
- `Comparable<T>` & `Comparator<T>`: `Comparator` cho phép nhiều cách sắp xếp; `Comparator.comparing(...).thenComparing(...)`.
- `Collections.unmodifiableList` = view, không copy.

---

## 1.6. OOP & Design Patterns (phỏng vấn Middle hay hỏi)

**4 tính chất:** Encapsulation · Abstraction · Inheritance · Polymorphism.

**SOLID:**
- **S**ingle Responsibility — 1 class 1 lý do để đổi.
- **O**pen/Closed — mở để mở rộng, đóng để sửa đổi.
- **L**iskov Substitution — class con thay thế được class cha mà không vi phạm hợp đồng.
- **I**nterface Segregation — interface nhỏ, client không bị ép implement method không dùng.
- **D**ependency Inversion — phụ thuộc abstraction, không phụ thuộc implementation cụ thể.

**Patterns hay gặp:**
| Pattern | Dùng khi nào | Ví dụ thực tế |
|---|---|---|
| Singleton | 1 instance toàn cục | Spring Bean mặc định |
| Factory | tạo object mà giấu implementation | `ObjectMapper`, `HttpClient` provider |
| Builder | nhiều tham số optional | `HttpRequest`, `CriteriaBuilder` |
| Strategy | đổi thuật toán runtime | payment gateway, sort strategy |
| Observer | 1 sự kiện → nhiều listener | Spring `ApplicationEvent` |
| Template Method | quy trình cố định, bước con thay đổi | `AbstractController` |
| Adapter | chuyển interface | `InputStream` → `Reader` |
| Decorator | bọc thêm hành vi | `BufferedInputStream` |
| Repository | truy cận data | Spring Data JPA |
| Facade | gom nhiều API | `PaymentService` |

**Composition over Inheritance** — ưu tiên `has-a` hơn `is-a`.

**Interface vs Abstract class:** interface cho hành vi đa kế thừa, không có state; abstract class khi cần **template method** / shared state.

---

## 1.7. JVM — Memory & GC (rất hay hỏi)

**Memory:**
- **Heap** (shared giữa các thread): chứa object, instance variable.
  - *Eden* (vùng cấp phát mới) → *Survivor* (S0/S1) → *Old Gen*.
- **Stack** (mỗi thread riêng): biến local, lời gọi hàm, `this`. Mỗi lời gọi = 1 *stack frame*.
- **Metaspace** (Java 8+): metadata của class, nằm trong native memory.
- *Method Area* (Java 7 trở về trước = PermGen).

**Câu hỏi kinh điển:** *"Tạo 1 triệu String trong loop thì OutOfMemoryError ở đâu?"* → Heap ( Eden đầy → GC → nếu vẫn không đủ thì Old Gen → OOM). *"StackOverflowError khi nào?"* → đệ quy vô hạn / stack quá sâu.

**GC:**
- **GC phân thế học** (Generational): Young (Minor GC, rẻ, frequent) vs Old (Major GC/Full GC, đắt).
- **GC algorithm**: Mark-and-Sweep, Copying, Mark-Compact.
- **Collectors (HotSpot)**:
  - Serial (1 luồng, app nhỏ)
  - Parallel (đa luồng, throughput cao)
  - G1 (default từ Java 9) — chia heap thành region, giữ GC pause ngắn.
  - ZGC / Shenandoah — pause cực ngắn, yêu cầu heap lớn (Java 11+).
  - Epsilon — không GC, chỉ debug.
- **Strong / Soft / Weak / Phantom reference** (không hỏi sâu, nhưng "SoftReference cho cache" là câu hỏi hay).
- **GC root**: local variable trên stack, static field, JNI reference... → object không reachable = bị thu.

**Class loading:** Parent-Delegation Model → `Bootstrap` → `Platform` → `Application` loader. Load → Link (verify, prepare, resolve) → Initialize.
- **Double-Checked Locking** cần `volatile` (chống reorder).
- `static final` compile-time constant được inline vào bytecode → **không** nên dùng cho object mutable (`public static final List X = new ArrayList<>()` → vẫn là 1 instance duy nhất, mọi thread share → dùng `Collections.unmodifiableList`).

**JIT:** interpreter → C1 (client, compile nhanh) → C2 (server, compile sâu, tối ưu). Tiered compilation mặc định từ Java 8.

---

## 1.8. Java version features (hỏi "bạn dùng version nào?")

| Version | Feature đáng nhớ |
|---|---|
| 8 | Lambda, Stream API, `Optional`, default/static method trong interface, `CompletableFuture`, `LocalDate` |
| 9 | module system, `List.of`, `var` (preview) |
| 10 | `var` chính thức, records (preview) |
| 11 | `var` cho lambda param, `String.isBlank`, `HttpClient`, `Files.readString` |
| 12–13 | text blocks (preview), switch expressions (preview) |
| 14 | records, switch expressions chính thức, pattern matching `instanceof` |
| 15 | text blocks, sealed classes (preview) |
| 16 | records, `Stream.toList()` |
| 17 | **LTS**, sealed classes, pattern matching `switch` (preview) |
| 19–20 | virtual threads (preview), record patterns, `switch` pattern matching chính thức |
| 21 | **LTS** — virtual threads chính thức, pattern matching `switch`, sequenced collections |
| 25 | **LTS** (09/2025) — compact object headers, structured concurrency (preview), `SequencedCollection` mở rộng |

> Bạn đang dùng **Java 17** (LTS) trên máy → trả lời phỏng vấn là "production dùng 17, mới nhất là 21/25".

---

## 1.9. Stream API (rất hay hỏi)

- **Lazy** + **short-circuit**: `filter`, `limit`, `findFirst` → dừng sớm.
- **Intermediate** (`map`, `filter`, `sorted`, `distinct`, `peek`) vs **Terminal** (`collect`, `forEach`, `count`, `reduce`).
- Stream **chỉ dùng 1 lần** → `IllegalStateException` nếu tái sử dụng.
- `Collectors.groupingBy(..., counting(), mapping(...))`, `partitioningBy`, `toMap` (cần `mergeFunction` khi trùng key → `IllegalStateException`).
- `flatMap` = flatten 1 cấp.
- **Parallel stream**: dùng cho CPU-bound, tách theo `Spliterator`. **Không dùng** khi có side-effect, khi xử lý có thứ tự (dùng `forEachOrdered`), khi block I/O.
- `Stream` không thread-safe; `.parallel()` dùng `ForkJoinPool.commonPool()` (số thread = `cpu-1`).
- Vòng lặp `for` thường **nhanh hơn** stream cho tác vụ đơn giản (overhead).

---

## 1.10. Optional (chỉ dùng đúng chỗ)

- Dùng làm **giá trị trả về** để biểu thị "có thể không có", KHÔNG dùng làm field hay parameter.
- `Optional.of` (nonnull), `ofNullable`, `empty`, `orElse`, `orElseGet`, `orElseThrow`, `ifPresent`, `map`, `flatMap`, `filter`.
- `orElse` luôn **evaluate** → `orElseGet` lazy (quan trọng khi default tốn kém).
- `Optional` là `final class`, không `Serializable`.

---

## 1.11. Java Core – các câu hỏi bài phỏng vấn kinh điển (tự trả lời)

1. `HashMap` có thread-safe không? Vì sao `ConcurrentHashMap` an toàn hơn `synchronized`? (Java 8 dùng CAS + bucket-level lock; `synchronized` sẽ lock toàn bảng)
2. `ArrayList` và `LinkedArrayList` khác nhau gì? Khi nào dùng?
3. `Iterator` vs `forEach` — khác nhau gì?
4. Tại sao không dùng `Hashtable`/`Vector`? (đồng bộ toàn bộ method → hiệu năng kém)
5. `String` pool nằm ở đâu (heap)? Từ Java 7 chuyển từ PermGen sang heap.
6. `final`, `finally`, `finalize()` khác nhau thế nào?
7. `==` với String — khi nào `true`?
8. Truyền `Integer` vào method nhận `int` → mất autoboxing? Ảnh hưởng performance.
9. `i++` trong multi-thread → sai. Giải pháp? (`AtomicInteger`, `LongAdder`)
10. `HashMap` resize giữ nguyên order không? (Java 8 giữ, chuyển sang list + treeify)
11. Vì sao `TreeMap` không cho phép null key? (`compare()` với null → NPE)
12. `Object.clone()` là shallow copy — deep copy bằng gì? (`copy constructor`, `clone()`, serialization)
13. `Serializable` cần `serialVersionUID` không? Không bắt buộc nhưng nên có để tránh `InvalidClassException` khi class đổi.
14. `volatile` khác `synchronized` như thế nào? (`volatile` = visibility + ordering, KHÔNG atomicity)
15. Static initializer block vs instance initializer block — thứ tự chạy?

---

# PHẦN 2: TEST NHANH (15 câu — trả lời không tra cứu)

Gửi cho tôi câu trả lời, tôi chấm & chỉ ra lỗ hổng.

1. `HashMap` với `loadFactor` mặc định là bao nhiêu? Khi nào nó resize? Treeify xảy ra khi nào?
2. `equals` và `hashCode` — mối quan hệ contract là gì? Vi phạm thì `HashMap` hỏng chỗ nào?
3. `List.of("a","b")` và `Arrays.asList("a","b")` khác nhau gì? `add()` của cái nào ném exception?
4. `String s = new String("abc"); String t = "abc"; s == t` → ? `s.equals(t)` → ?
5. Vì sao `HashMap` cho phép 1 `null` key còn `Hashtable` thì không?
6. `Throwable`, `Exception`, `RuntimeException` — cái nào checked, cái nào unchecked? `Error` có nên catch không?
7. `try-with-resources` giải quyết vấn đề gì ngoài việc đóng resource?
8. PECS là gì? `List<? extends Number>` cho phép làm gì và không cho phép làm gì?
9. Type erasure ảnh hưởng gì? Cho một ví dụ cụ thể không compile được nếu không có erasure.
10. `volatile` cho đảm bảo điều gì? Nó KHÔNG đảm bảo điều gì? Cho một ví dụ counter bị sai.
11. `ExecutorService` tạo bằng `Executors.newFixedThreadPool(10)` — vì sao không nên dùng `newCachedThreadPool()` trong production?
12. `CompletableFuture` khác `Future` ở chỗ nào? `thenApply` vs `thenApplyAsync` khác nhau gì?
13. `ConcurrentHashMap` khác `Hashtable` ở điểm nào về mức độ khóa?
14. Deadlock là gì? 4 điều kiện cần có? Cách phá deadlock?
15. `G1` vs `Parallel GC` — chọn khi nào? Chạy `jstat`/`jmap` để xem gì?

---

# PHẦN 3: BÀI TẬP CODE TAY

> Viết vào `answers/Cx.java` (text thuần, không autocomplete). Chạy bằng `javac`/`java`.
> Mỗi bài trả lời gồm: **code + giải thích 5 dòng + độ phức tạp + 1 câu hỏi tự đặt cho mình**.

---

## C1 — `equals` / `hashCode` (độ khó: ★★☆)

**Yêu cầu:**
1. Tạo class `Point` gồm `int x, int y`, có `equals`, `hashCode`, `toString`.
2. `equals` đúng theo ngữ nghĩa: 2 point bằng nhau khi cùng tọa độ. Handle `null` và **khác kiểu** (không ép `instanceof` một cách mơ hồ — dùng `getClass()` để tránh vi phạm LSP với subclass).
3. `hashCode` nhất quán, dùng `Objects.hash(x, y)`.
4. Viết `main` chứng minh:
   - 2 `Point` khác instance nhưng cùng tọa độ → `equals == true`, `hashCode` bằng nhau.
   - Thêm vào `HashSet` → chỉ 1 phần tử.
   - Thêm vào `HashMap` với value → `get` trả về đúng.
   - `equals` với `null` và với object khác kiểu → `false`, **không ném NPE**.
5. **Câu hỏi phỏng vấn đi kèm:** Nếu `Point` có subclass `Point3D extends Point` với `z`, thiết kế `equals` như thế nào để không vi phạm LSP?

**Tiêu chí chấm:** đặc biệt soi `equals` với `null` / khác kiểu; `hashCode` có dùng `Objects.hash` không; có giải thích được vì sao `getClass()` chứ không phải `instanceof`.

---

## C2 — Chuỗi: phân tích log (độ khó: ★★☆)

**Yêu cầu:** Đọc file `access.log` (mỗi dòng: `timestamp method path status durationMs`), trả về:
1. Top 5 path được gọi nhiều nhất.
2. Với mỗi path: số lần gọi, tổng thời gian, **thời gian trung vị (median)** và p95.
3. Tìm path có tỉ lệ lỗi (status ≥ 500) cao nhất, chỉ xét path có ≥ 10 lần gọi.
4. Tổng thời gian của các request lỗi (status ≥ 400).

**Yêu cầu kỹ thuật bắt buộc:**
- Dùng **Stream API** cho phần map/filter/sort, nhưng phần **median/p95 dùng cấu trúc dữ liệu phù hợp** — giải thích vì sao chọn.
- Không dùng `String.split(",")` cho log (có dấu cách nhiều chỗ) — dùng `split("\\s+")` hoặc `Scanner`.
- Xử lý dòng hỏng (thiếu field) mà **không crash toàn bộ file** — log và bỏ qua, đếm số dòng bỏ qua.
- Nếu file rỗng → trả về kết quả rỗng, không ném exception.

**Gợi ý mở rộng (bắt buộc):** nếu file 5 triệu dòng, làm sao để không OOM? (đọc theo dòng `BufferedReader`, giữ map đếm, dùng `HashMap<Long, ...>` thay vì giữ list lớn; hoặc dùng `LongAdder`/`primitive` map).

---

## C3 — Cài đặt `HashMap` tối giản (độ khó: ★★★)

**Yêu cầu:** Viết `MyHashMap<K,V>` hỗ trợ `put`, `get`, `remove`, `size`, không dùng `java.util.HashMap` bên trong.

1. Mảng bucket (`Node<K,V>[]`), `resize` khi `size > capacity * 0.75`, **double capacity**.
2. Tính index: `(hash & (capacity - 1))` với `hash = h ^ (h >>> 16)`.
3. Xử lý **collision bằng linked list**.
4. Tính `hashCode` của key dùng chính `key.hashCode()` (giả định key không null).

**Câu hỏi bắt buộc trong bài nộp:**
- Vì sao dùng `& (capacity - 1)` thay vì `%`? (capacity là lũy 2 → nhanh hơn, `hash & (n-1)` ≡ `hash % n` cho n lũy 2)
- Nếu resize xong, node nằm ở bucket cũ sẽ đi đâu? Vì sao (Java 8 giữ **thứ tự tương đối** vì `loHead`/`hiHead` tách theo bit)?
- Khi nào cần treeify?

---

## C4 — LRU Cache (độ khó: ★★★)

**Yêu cầu:** Implement `LRUCache` (capacity cố định) **không dùng thư viện sẵn có** (`LinkedHashMap` access-order cũng không dùng — tự implement).

- `get(key)`: trả về value, đồng thời đánh dấu là **vừa dùng nhất**.
- `put(key, value)`: thêm mới, nếu vượt capacity → **xóa** entry ít dùng nhất.
- `get` key không tồn tại → `-1`.
- **O(1) cho cả get và put.**

**Gợi ý cấu trúc:** `HashMap<K, Node>` (O(1) tìm) + `Doubly Linked List` (O(1) remove/moveToTail). Viết riêng `Node` với `prev`/`next`.

**Câu hỏi bắt buộc:**
- Vì sao cần **cả hai** HashMap và LinkedList? Dùng mỗi cái một mình thì độ phức tạp ra sao?
- Vì sao dùng **doubly** linked list chứ không phải singly? (xóa node giữa cần prev → O(1); singly phải duyệt O(n))
- **Biến thể khó hơn (chấp nhận điểm trừ nếu làm sai):** implement **LFU cache** (đếm tần suất, khi đầy và tần suất bằng nhau thì xóa entry cũ nhất). Nêu rõ cách so sánh tần suất.

---

## C5 — Xử lý lỗi & Custom Exception (độ khó: ★★☆)

**Yêu cầu:**
1. Viết `class InsufficientBalanceException extends RuntimeException` với field `short accountId`, `BigDecimal required`, `BigDecimal available`, và ctor đầy đủ.
2. Viết `class BankAccount` có `deposit`, `withdraw`:
   - `withdraw` ném `InsufficientBalanceException` nếu số dư không đủ.
   - `withdraw` **không được** để lọt `NullPointerException` khi amount null → ném `IllegalArgumentException` với message rõ ràng.
   - Dùng `BigDecimal` (không dùng `double` cho tiền) — giải thích vì sao.
   - `equals`/`hashCode` của `BigDecimal` **rất dễ sai** (`1.0` vs `1.00` không bằng nhau theo `equals` nhưng bằng nhau theo `compareTo`) — nêu cách xử lý trong `equals` của bạn.
3. Viết `main` demo: catch đúng loại, in ra thông báo **tiếng Việt/Anh rõ ràng**, không in stack trace trong luồng nghiệp vụ (in ra log).

**Câu hỏi:** "Vì sao `InsufficientBalanceException` nên là unchecked?" / "Khi nào một exception nên là checked?"

---

## C6 — Stream API: phân tích log kinh doanh (độ khó: ★★★)

**Yêu cầu:** Đọc file `orders.csv` (header: `orderId,customerId,product,category,amount,status,orderDate`).

1. Doanh thu theo `category` (chỉ tính status = `PAID`).
2. Top 3 `customerId` theo tổng chi tiêu.
3. **Số khách hàng có đơn hàng ở ≥ 2 category khác nhau** (dùng `groupingBy` + `filter` + `count`).
4. Doanh thu theo **tháng** (parse `orderDate` → `YearMonth`) và tính **% tăng trưởng so với tháng trước** (làm tròn 2 chữ số, xử lý tháng đầu tiên có 0 tháng trước).
5. Tìm `category` có **biến động lớn nhất** giữa 2 tháng gần nhất (chênh lệch tuyệt đối lớn nhất).

**Bắt buộc:**
- Dùng `BigDecimal` cho tiền, `Collectors.groupingBy` + `Collectors.summingBigDecimal`.
- Xử lý dòng CSV hỏng, amount không parse được, ngày sai định dạng → bỏ qua và đếm.
- File có thể **không có header** hoặc header sai thứ tự cột → đừng hardcode index cứng; đọc header và map tên cột → index.

**Câu hỏi:** "Nếu file 50 triệu dòng và memory 512MB?" → trả lời: streaming + `Map<K, BigDecimal>` tích luỹ (O(số nhóm) thay vì O(số dòng)) + cân nhắc external merge sort / database.

---

# PHẦN 4: Câu hỏi phỏng vấn dạng "mở" (bạn phải trả lời được)

Những câu này **không có đáp án đúng duy nhất**, nhà tuyển dụng xem cách bạn suy luận:

1. *"Bạn đã dùng `synchronized` ở đâu trong dự án? Vì sao chọn nó thay vì `ReentrantLock`?"*
2. *"Nếu một API của bạn chậm, làm sao bạn debug?"* → (đo trước: APM/log/metrics → tìm bottleneck → p95/p99 → đọc flame graph)
3. *"Giải thích cách `HashMap` hoạt động bên trong."*
4. *"Khi nào bạn chọn `List` thay vì `Map`?"*
5. *"Bạn đã tối ưu hiệu năng Java ở đâu? Đo được bao nhiêu?"*
6. *"JVM memory leak thường xảy ra ở đâu?"*
7. *"So sánh `parallelStream` với `ExecutorService`."*
8. *"Bạn dùng Git thế nào trong team?"*

Chuẩn bị câu trả lời dạng **STAR** (Situation – Task – Action – Result) cho 3 tình huống bạn đã làm thật.
