# 07 — Java Core theo kịch bản nghiệp vụ

> Bổ sung cho `01-java-core.md` (phần lý thuyết + bài abstract).
> Ở đây mọi kiến thức Java Core được ôn lại **qua bài toán có thật trong e-commerce / fintech / logistics**.
> Mỗi bài 45–90 phút, chấm theo rubric 10 điểm, sau đó tôi (giảng viên) giao biến thể khó hơn.

---

# PHẦN 0: CÁCH DÙNG

1. Đọc **Yêu cầu** → tự thiết kế.
2. Viết code vào `answers/JCx.java` → `javac` + `java` để chạy.
3. Trả lời **Câu hỏi phỏng vấn** bằng lời (đây mới là phần bị chấm nhiều nhất).
4. Gửi tôi: code + câu trả lời + điểm tự chấm.

**Rubric:** đúng logic 4 · cấu trúc dữ liệu/hiệu năng 2 · clean code 2 · complexity 1 · giải thích 1.

---

## JC1 — Mã đơn hàng & mã giảm giá ★★☆
`Chủ đề: String · Regex · StringBuilder`

**Bối cảnh:** Sàn TMĐT sinh mã đơn hàng theo format `DH{yyyyMMdd}{seq:5}` (VD: `DH2026113000001`) và mã giảm giá dạng `SALE-{CATEGORY}-{PERCENT}` (VD: `SALE-ELEC-20`). Đầu vào từ app/CSV có thể chứa khoảng trắng thừa, ký tự lạ, chữ thường/hoa lẫn lộn.

**Yêu cầu kỹ thuật:**
1. Viết `OrderCodeGenerator`: sinh mã đơn tăng dần **an toàn khi nhiều thread gọi đồng thời** (nối sang JC3/phần concurrency).
2. Viết `parseOrderCode(String raw)` → trả `Optional<OrderCode>` (record gồm `date` kiểu `LocalDate`, `seq` kiểu `int`).
   - Chuẩn hoá input: `strip()`, `toUpperCase(Locale.ROOT)`, bỏ khoảng trắng trong.
   - **Từ chối** input sai format → `Optional.empty()` (không ném exception).
   - Validate ngày hợp lệ (`LocalDate.of` ném `DateTimeException` → bắt → `empty`).
3. Viết `parseCouponCode(String raw)` → `Optional<CouponCode>` (record: `category`, `percent`).
   - `percent` phải trong `0 < p <= 100` → sai thì `empty`.
   - Chấp nhận `SALE-ELEC-20` và `sale_elec_20` (phải biết quy ước, hãy tự định nghĩa và ghi rõ).
4. Viết `formatOrderCodes(List<String> raws)` → trả về chuỗi tổng hợp, **dùng `StringBuilder`**, chỉ gộp các mã **parse được**.
5. Viết `maskOrderCode(String code)` → hiển thị cho CS: `DH2026********001` (che số thứ tự, giữ prefix + 4 số cuối).

**Code mẫu / khung khởi tạo:**
```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.List;
import java.util.Locale;
import java.util.Optional;
import java.util.regex.Pattern;
import java.util.stream.Collectors;

public class OrderCodeSkeleton {

    record OrderCode(LocalDate date, int seq) {}
    record CouponCode(String category, int percent) {}

    private static final DateTimeFormatter DATE_FMT = DateTimeFormatter.ofPattern("yyyyMMdd");
    private static final Pattern ORDER_PATTERN = Pattern.compile("^DH(\\d{8})(\\d{5})$");

    static final class OrderCodeGenerator {
        private int seq = 0;
        // TODO: next() -> String, thread-safe
    }

    static Optional<OrderCode> parseOrderCode(String raw) {
        // TODO
        return Optional.empty();
    }

    static Optional<CouponCode> parseCouponCode(String raw) {
        // TODO
        return Optional.empty();
    }

    static String formatOrderCodes(List<String> raws) {
        // TODO: dùng StringBuilder
        return "";
    }

    static String maskOrderCode(String code) {
        // TODO
        return "";
    }

    public static void main(String[] args) {
        List<String> inputs = List.of(
            "  dh2026113000001 ",
            "DH2026113000002",
            "DH2026130100003",   // ngày 13 tháng -> sai
            "DH202611300000",    // thiếu số
            "DH202611300000X"    // ký tự lạ
        );
        inputs.forEach(raw ->
            System.out.println(raw + " -> " + parseOrderCode(raw)
                .map(c -> c.date() + "/" + c.seq()).orElse("INVALID")));
    }
}
```

**Gợi ý tiếp cận:**
- `Pattern` compile 1 lần thành `static final` (không compile trong loop).
- `Matcher.matches()` vs `find()` — `matches()` yêu cầu **khớp toàn bộ**.
- Với `LocalDate`, dùng `DateTimeFormatter` + `try/catch DateTimeParseException` — **không** tự parse tay.

**Câu hỏi phỏng vấn kèm theo:**
1. `String` immutable thì tại sao code ghép chuỗi trong vòng lặp vẫn chạy? Vì sao dùng `StringBuilder` nhanh hơn? (Mỗi `+` tạo object mới → O(n²) bộ nhớ).
2. `String.split(",")` dùng regex — hậu quả là gì? Khi nào dùng `substring`/`indexOf` thay thế? (`"a,b,,".split(",")` → `["a","b"]`, mất trailing empty; regex còn tốn CPU.)
3. Vì sao dùng `toUpperCase(Locale.ROOT)` thay vì `toUpperCase()`? (Locale mặc định có thể là Turkish → `"i".toUpperCase()` → `"İ"`.)
4. `strip()` vs `trim()` khác nhau gì? (`trim` bỏ char <= U+0020; `strip` dùng `Character.isWhitespace` → xử lý Unicode.)
5. Vì sao `parseOrderCode` trả `Optional` mà **không** ném exception? Khi nào nên ném exception thay vì `empty`?

**Tiêu chí chấm:**
- Regex đúng, không nuốt input hợp lệ lẫn input sai.
- Ngày sai → `empty`, **không** ném `DateTimeException` ra ngoài.
- `StringBuilder` dùng đúng chỗ, không `+=` trong loop.
- Có xử lý `null` raw (không NPE).
- Nói được vì sao `Optional` thay vì exception ở đây.

---

## JC2 — Value Object `Money` & `ProductId` ★★★
`Chủ đề: BigDecimal · equals/hashCode · Immutable`

**Bối cảnh:** Trong hệ thống thanh toán, tiền **không được** dùng `double` (lỗi làm tròn). Bạn cần một kiểu `Money` đảm bảo: cùng tiền + cùng tiền tệ = bằng nhau; cộng/trừ chỉ hợp lệ khi **cùng currency**.

**Yêu cầu kỹ thuật:**
1. `record Money(BigDecimal amount, Currency currency)` — **immutable**, có:
   - `plus(Money)`, `minus(Money)`, `multiply(int qty)` → ném `IllegalArgumentException` nếu **khác currency**.
   - `isGreaterThan`, `isZero`.
2. **`equals`/`hashCode`**: `record` tự sinh → nhưng `BigDecimal.equals` so sánh **scale** (`100.0` ≠ `100.00`) → bạn phải **override** `equals`/`hashCode` dùng `compareTo` và **chuẩn hoá scale** (VD luôn `setScale(2, RoundingMode.HALF_UP)`).
3. `ProductId(String value)` — validate **không rỗng**, **không null**, độ dài ≤ 32, chỉ chứa `[A-Z0-9-]`. Sai → `IllegalArgumentException` với message nêu rõ lỗi.
4. `Order` (record) chứa `ProductId`, `int qty`, `Money unitPrice` → `lineTotal()` = `unitPrice.multiply(qty)`.
5. `equals` của `Order` phải dùng `Money.equals` đúng (kiểm chứng bằng test).

**Code mẫu / khung khởi tạo:**
```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Currency;
import java.util.Objects;

public class MoneySkeleton {

    record Money(BigDecimal amount, Currency currency) {
        Money {
            Objects.requireNonNull(amount, "amount");
            Objects.requireNonNull(currency, "currency");
            // TODO: chuẩn hoá scale
        }
        Money plus(Money other) { /* TODO */ throw new UnsupportedOperationException(); }
        Money minus(Money other) { /* TODO */ throw new UnsupportedOperationException(); }
        Money multiply(int qty) { /* TODO */ throw new UnsupportedOperationException(); }
        boolean isGreaterThan(Money other) { /* TODO */ return false; }
        boolean isZero() { /* TODO */ return false; }
        @Override public boolean equals(Object o) { /* TODO */ return super.equals(o); }
        @Override public int hashCode() { /* TODO */ return super.hashCode(); }
    }

    record ProductId(String value) {
        ProductId {
            // TODO: validate
        }
    }

    record OrderLine(ProductId productId, int qty, Money unitPrice) {
        Money lineTotal() { /* TODO */ throw new UnsupportedOperationException(); }
    }

    public static void main(String[] args) {
        Money a = new Money(new BigDecimal("100.0"), Currency.getInstance("VND"));
        Money b = new Money(new BigDecimal("100.00"), Currency.getInstance("VND"));
        System.out.println("equals? " + a.equals(b));   // mong đợi: true
        System.out.println("hashCode? " + (a.hashCode() == b.hashCode()));
    }
}
```

**Gợi ý tiếp cận:**
- `BigDecimal.equals` so sánh cả `scale` → `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` = **false**, nhưng `compareTo` = **0**. Đây là bẫy kinh điển nhất về `BigDecimal`.
- `HashMap`/`HashSet` dùng `hashCode` → nếu `equals` dùng `compareTo` mà `hashCode` dùng `BigDecimal.hashCode` (theo scale) → **vi phạm contract** → phải hash theo **giá trị đã chuẩn hoá**.
- `record` compact constructor: `Money { ... }` dùng để validate + chuẩn hoá.

**Câu hỏi phỏng vấn kèm theo:**
1. Vì sao không dùng `double` cho tiền? Cho ví dụ `0.1 + 0.2`.
2. `BigDecimal.equals` vs `compareTo` — khác nhau gì, khi nào dùng cái nào?
3. Override `equals` nhưng để nguyên `hashCode` (của `record`) → chuyện gì xảy ra với `HashMap`? (Contract bị phá → tìm không ra.)
4. Vì sao `Money` là `record` mà vẫn cần override `equals`? (`record` sinh `equals` theo thành phần, mà `BigDecimal` so sánh theo scale.)
5. `Currency` khác `String` ở chỗ nào? (`Currency.getInstance("VND")` validate mã, có `getDefaultFractionDigits()` — VND là 0, USD là 2 → ảnh hưởng scale!)

**Tiêu chí chấm:**
- `equals`/`hashCode` **nhất quán** và xử lý đúng chuyện scale.
- `plus`/`minus` ném lỗi khi khác currency, message rõ.
- `Money` **immutable thật** (không lộ `BigDecimal` mutable — lưu ý `BigDecimal` là immutable, nhưng nếu dùng `double[]` thì không).
- `ProductId` validate đầy đủ, message nêu lỗi cụ thể.
- Test chứng minh `Money(100.0) == Money(100.00)` và hashCode bằng nhau.

---

## JC3 — Quản lý tồn kho đa kho ★★★
`Chủ đề: Collection · Map · Set · EnumMap · computeIfAbsent`

**Bối cảnh:** Chuỗi cà phê có 3 kho (HN, HCM, DN), mỗi kho trữ nhiều SKU. Cần: cộng/trừ tồn, tra cứu tồn 1 SKU ở 1 kho, tìm SKU sắp hết hàng ở **mọi** kho, và báo cáo tổng tồn theo kho.

**Yêu cầu kỹ thuật:**
1. Chọn cấu trúc dữ liệu: **`Map<Warehouse, Map<String, Integer>>`** — hãy **giải thích lựa chọn** (và nêu lựa chọn thay thế).
2. `addStock(warehouse, sku, qty)`, `removeStock(...)` → ném `IllegalStateException` nếu **không đủ tồn** (không cho âm).
3. `stockOf(warehouse, sku)` → `int` (0 nếu không có).
4. `lowStockSkus(int threshold)` → trả về **mọi** SKU ở **mọi** kho có tồn ≤ threshold, **không trùng lặp**, và **kèm theo** kho nào (trả `Map<String, Set<Warehouse>>` hoặc list record) — đừng trả về tên SKU trùng.
5. `totalByWarehouse()` → `Map<Warehouse, Integer>`.
6. Dùng `EnumMap` cho `Warehouse` (enum) — **giải thích vì sao nhanh hơn `HashMap`** (mảng theo ordinal, không hash).
7. Xử lý `sku` null/rỗng → `IllegalArgumentException`.

**Code mẫu / khung khởi tạo:**
```java
import java.util.*;

public class InventorySkeleton {

    enum Warehouse { HANOI, HCM, DANANG }

    static final class Inventory {
        private final Map<Warehouse, Map<String, Integer>> stock = new EnumMap<>(Warehouse.class);
        // TODO: 6 method ở trên
    }

    public static void main(String[] args) {
        Inventory inv = new Inventory();
        inv.addStock(Warehouse.HANOI, "CF-001", 10);
        inv.addStock(Warehouse.HANOI, "CF-002", 3);
        inv.addStock(Warehouse.HCM,  "CF-001", 50);
        System.out.println(inv.lowStockSkus(5));       // CF-002 ở HANOI
        System.out.println(inv.totalByWarehouse());   // HANOI=13, HCM=50
    }
}
```

**Gợi ý tiếp cận:**
- `computeIfAbsent(warehouse, w -> new HashMap<>())` để tạo map con lazily.
- `Set` để loại trùng SKU; `EnumSet` nếu `Warehouse` là enum → cực nhanh + nhỏ.
- Cân nhắc `Map<String, Integer>` vs `Map<String, StockRecord>` (record: qty, updatedAt, version).

**Câu hỏi phỏng vấn kèm theo:**
1. Vì sao không dùng `List<Product>` rồi `for` tìm? (O(n) mỗi lần tra → O(n·m). `Map` → O(1).)
2. `EnumMap` vs `HashMap` vs `LinkedHashMap` — khi nào dùng cái nào? (`EnumMap` nhanh nhất, dựa trên ordinal; `LinkedHashMap` giữ thứ tự chèn.)
3. `computeIfAbsent` vs `get` + `put` — khác nhau gì? (`computeIfAbsent` **atomic** trên `ConcurrentHashMap`; nhưng **cảnh báo**: không dùng `computeIfAbsent` với lambda có side-effect/gọi lại chính map → có thí đụng `IllegalStateException`.)
4. `HashMap` cho phép 1 `null` key — `EnumMap` thì sao? (key null → `NullPointerException`.)
5. Nếu cần **đồng bộ** tồn kho từ nhiều kho (mỗi kho 1 server) thì giải pháp là gì? (Không dùng shared memory → dùng DB + optimistic locking, hoặc phân vùng dữ liệu theo kho.)

**Tiêu chí chấm:**
- Cấu trúc dữ liệu phù hợp, giải thích được **vì sao** (không chỉ "dùng Map").
- `lowStockSkus` **không trả trùng SKU** và **giữ được thông tin kho**.
- Không cho tồn âm, lỗi rõ ràng.
- Dùng `EnumMap`/`EnumSet` và giải thích lợi ích.
- Nêu complexity của từng method.

---

## JC4 — Luồng đơn hàng null-safe ★★☆
`Chủ đề: Optional · null · defensive copy`

**Bối cảnh:** Đơn hàng có thể thiếu địa chỉ giao hàng, thiếu mã giảm giá, hoặc khách chưa có hồ sơ. Bạn không muốn `NullPointerException` ở giữa chừng lúc xử lý.

**Yêu cầu kỹ thuật:**
1. Model `Customer(String id, String name, Address address, String tier)` — `address` có thể null → dùng `Optional<Address>` **trong record** (được phép vì là field của record, không phải parameter).
2. `Order` (record): `id`, `Optional<Customer> customer`, `List<OrderLine> lines`, `Optional<String> couponCode`.
3. `ShippingQuote quote(Order order)` → trả `Optional<BigDecimal>` (phí ship) hoặc `Optional.empty()` nếu **không đủ thông tin** (thiếu địa chỉ).
4. **Không dùng `Optional` làm tham số** của method — hãy giải thích vì sao.
5. `orElse` vs `orElseGet` — viết 1 ví dụ mà `orElse` **tốn kém** (giả lập gọi API trong default).
6. `List.copyOf(...)` / `Collections.unmodifiableList` — dùng để **bảo vệ** khỏi người gọi sửa list sau khi đã vào record.
7. `Objects.requireNonNull` ở đầu constructor.

**Code mẫu / khung khởi tạo:**
```java
import java.math.BigDecimal;
import java.util.*;

public class OptionalSkeleton {

    record Address(String street, String ward, String city, String province) {}
    record Customer(String id, String name, Optional<Address> address, String tier) {}
    record OrderLine(String sku, int qty, BigDecimal unitPrice) {}
    record Order(String id, Optional<Customer> customer, List<OrderLine> lines, Optional<String> couponCode) {}

    static final class ShippingService {
        BigDecimal baseFee() { return new BigDecimal("30000"); }
        // TODO: quote(Order) -> Optional<BigDecimal>
    }

    public static void main(String[] args) {
        Order noAddr = new Order("O1", Optional.of(
                new Customer("C1", "Nam", Optional.empty(), "VIP")), List.of(), Optional.empty());
        Order ok = new Order("O2", Optional.of(
                new Customer("C2", "An", Optional.of(
                    new Address("1 Lê Lợi", "P1", "HN", "HN")), "VIP")), List.of(), Optional.of("FREESHIP"));

        System.out.println(new ShippingService().quote(noAddr));  // Optional.empty
        System.out.println(new ShippingService().quote(ok));     // Optional[30000]
    }
}
```

**Gợi ý tiếp cận:**
- `Optional` **không** dùng làm **tham số** method → hãy nghĩ xem thiết kế thay thế là gì (VD: `Optional<Address> getAddress()` accessor, hoặc 2 method riêng).
- `Optional` **không** dùng làm **field** của class bình thường → chỉ dùng trong `record`/DTO là chấp nhận được.

**Câu hỏi phỏng vấn kèm theo:**
1. `Optional` dùng ở đâu là **đúng**, ở đâu là **anti-pattern**? (đúng: giá trị trả về có thể vắng; anti-pattern: field, parameter, collection element.)
2. `orElse` vs `orElseGet` vs `orElseThrow` — khác nhau gì, cái nào lazy?
3. `Optional.map` vs `flatMap` — khác nhau gì? (`map` trả `Optional<U>`; `flatMap` trả `Optional<U>` từ lambda đã trả `Optional` → tránh `Optional<Optional<U>>`.)
4. `Optional.isPresent()` + `get()` vs `ifPresent` vs `map` — cách nào **không khuyến nghị** và vì sao? (`isPresent()+get()` → giống `!= null` nhưng xấu hơn.)
5. Vì sao `Optional` **không** implement `Serializable`? → vì `Optional` chứa `Optional` không serializable được... (thực tế: không có `serialVersionUID` ổn định + lý do thiết kế).
6. `List.of(...)` vs `new ArrayList<>(...)` vs `Arrays.asList(...)` — khác nhau gì về khả năng sửa và null?

**Tiêu chí chấm:**
- Không `NullPointerException` ở bất kỳ case nào.
- `Optional` dùng đúng chỗ, **không** nhồi vào parameter/field thừa.
- `orElseGet` dùng đúng chỗ cần lazy.
- Có defensive copy cho `List` trong record.
- Nói được anti-pattern của `Optional`.

---

## JC5 — Báo cáo bán hàng bằng Stream ★★★
`Chủ đề: Stream · Collectors · Comparator · Top-K`

**Bối cảnh:** Đầu vào là list `Sale` (hàng nghìn bản ghi từ POS). Cần: doanh thu theo khu vực, top 5 sản phẩm, khách hàng có mua ≥ 2 danh mục, và so sánh doanh thu 2 kỳ.

**Yêu cầu kỹ thuật:**
1. `revenueByRegion(List<Sale>)` → `Map<String, BigDecimal>` dùng `groupingBy` + `summingBigDecimal`.
2. `topProducts(List<Sale>, int k)` → list `ProductRevenue` (theo doanh thu giảm dần) — **cân nhắc dùng `PriorityQueue` size k thay vì `sort` toàn bộ** nếu `k` nhỏ và dữ liệu lớn → giải thích trade-off.
3. `customersBuyingMultipleCategories(List<Sale>)` → `Set<String>` khách mua ≥ 2 danh mục khác nhau — dùng `groupingBy` + `filter` + `map`.
4. `revenueByMonth(List<Sale>)` → `Map<YearMonth, BigDecimal>` (parse `soldAt` kiểu `LocalDate`).
5. `growthRate(Map<YearMonth, BigDecimal>)` → so với kỳ trước, làm tròn 2 chữ số, kỳ đầu = 0%.
6. Xử lý `Sale` có `amount` null hoặc âm → **bỏ qua và đếm số bản ghi lỗi**.
7. **Bắt buộc**: nêu complexity của `topProducts` với cách `PriorityQueue` (O(n log k)) vs `sort` (O(n log n)).

**Code mẫu / khung khởi tạo:**
```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.LocalDate;
import java.time.YearMonth;
import java.util.*;
import java.util.stream.*;

public class SalesReportSkeleton {

    record Sale(String id, String customerId, String product, String category,
                String region, BigDecimal amount, LocalDate soldAt) {}

    record ProductRevenue(String product, BigDecimal revenue) {}

    static Map<String, BigDecimal> revenueByRegion(List<Sale> sales) {
        // TODO
        return Map.of();
    }

    static List<ProductRevenue> topProducts(List<Sale> sales, int k) {
        // TODO
        return List.of();
    }

    static Set<String> customersBuyingMultipleCategories(List<Sale> sales) {
        // TODO
        return Set.of();
    }

    static Map<YearMonth, BigDecimal> revenueByMonth(List<Sale> sales) {
        // TODO
        return Map.of();
    }

    public static void main(String[] args) {
        List<Sale> sales = List.of(
            new Sale("S1", "C1", "Cà phê", "Đồ uống", "HN", new BigDecimal("25000"), LocalDate.of(2026,1,10)),
            new Sale("S2", "C1", "Bánh mì", "Đồ ăn",   "HN", new BigDecimal("35000"), LocalDate.of(2026,1,20)),
            new Sale("S3", "C2", "Cà phê", "Đồ uống", "HCM", new BigDecimal("25000"), LocalDate.of(2026,2,5))
        );
        System.out.println(revenueByRegion(sales));   // HN=60000, HCM=25000
        System.out.println(topProducts(sales, 2));    // Cà phê=50000, Bánh mì=35000
        System.out.println(customersBuyingMultipleCategories(sales)); // [C1]
    }
}
```

**Gợi ý tiếp cận:**
- `Collectors.groupingBy(Sale::region, Collectors.summingBigDecimal(Sale::amount))` — nhớ `summingBigDecimal` chứ không `summingDouble`.
- `Collectors.toMap` khi trùng key → **phải có merge function** (`(a,b)->a` hoặc `BigDecimal::add`) nếu không sẽ ném `IllegalStateException`.
- `Map<YearMonth, BigDecimal>` cần sort theo key → dùng `TreeMap` (`groupingBy` với `TreeMap::new`).

**Câu hỏi phỏng vấn kèm theo:**
1. Stream **lazy** nghĩa là gì? `limit(10)` trên 1 triệu phần tử có chạy hết không?
2. `forEach` vs `forEachOrdered` vs `collect` — khác nhau gì khi dùng `parallelStream`?
3. `map` vs `flatMap` — ví dụ cụ thể với dữ liệu lồng.
4. `Collectors.joining()` vs `String.join` — khác nhau gì?
5. `parallelStream` dùng pool nào? Khi nào **không** nên dùng? (I/O-blocking, side-effect, dữ liệu nhỏ → overhead > lợi ích.)
6. Vì sao `Collectors.groupingBy` **không** đảm bảo thứ tự key? Dùng gì để có thứ tự? (`TreeMap::new`.)
7. `toList()` (Java 16+) vs `Collectors.toList()` — khác nhau gì? (`toList()` trả **immutable** và cho phép null; `Collectors.toList()` trả list có thể sửa.)

**Tiêu chí chấm:**
- Tất cả phép tính tiền dùng `BigDecimal`, **không** `double`.
- Xử lý `null`/số âm **không làm hỏng** cả báo cáo.
- `topProducts` đúng thứ tự, và **giải thích** trade-off `PriorityQueue` vs `sort`.
- Dùng đúng collector, không dùng `toMap` thiếu merge function.
- Nêu complexity của từng method.

---

## JC6 — Quy tắc xếp hạng & ưu tiên khách hàng ★★★
`Chủ đề: Comparator · Comparable · TreeMap · null`

**Bối cảnh:** Hệ thống chăm sóc khách hàng cần xếp danh sách cần gọi: ưu tiên **VIP**, trong nhóm VIP ưu tiên **đơn đang chờ xử lý lâu nhất**, sau đó ưu tiên **giá trị đơn lớn nhất**. Nếu trường nào đó null thì xếp cuối cùng (không được ném NPE).

**Yêu cầu kỹ thuật:**
1. `record CustomerRequest(String id, boolean vip, Instant requestedAt, BigDecimal orderValue, Integer priorityScore)`.
2. Viết `Comparator<CustomerRequest> byPriority()` — **nhiều tiêu chí**:
   - VIP trước non-VIP.
   - Cùng nhóm: `requestedAt` **cũ hơn** trước.
   - Cùng nhóm: `orderValue` **lớn hơn** trước.
   - `priorityScore` null → xếp cuối.
   - `orderValue` null → xếp cuối.
3. Dùng `Comparator.comparing(...).thenComparing(...)` + `Comparator.nullsLast(...)` + `Comparator.reverseOrder()` — **hiểu rõ** cách ghép.
4. Viết `partitionRequests(List<CustomerRequest>)` → `Map<Boolean, List<CustomerRequest>>` (VIP / thường) dùng `Collectors.partitioningBy`.
5. Viết `topCustomersByValue(List<CustomerRequest>, int k)` → `Map<String, BigDecimal>` tổng theo khách, lấy top k — dùng `TreeMap` (reverse order) để lấy k phần tử đầu mà **không cần sort toàn bộ**.
6. Giải thích: `Comparator` **ổn định** (stable) khi so sánh bằng 0 → thứ tự giữ nguyên từ list gốc.
7. Giải thích khi nào dùng `Comparable` (thuộc về **bản thân class**) vs `Comparator` (thuộc về **cách so sánh**, có thể nhiều cách).

**Code mẫu / khung khởi tạo:**
```java
import java.math.BigDecimal;
import java.time.Instant;
import java.util.*;
import java.util.function.Function;
import java.util.stream.Collectors;

public class PrioritySkeleton {

    record CustomerRequest(String id, boolean vip, Instant requestedAt,
                           BigDecimal orderValue, Integer priorityScore) {}

    static Comparator<CustomerRequest> byPriority() {
        // TODO
        return Comparator.comparing(CustomerRequest::id);
    }

    static Map<Boolean, List<CustomerRequest>> partitionRequests(List<CustomerRequest> requests) {
        // TODO
        return Map.of();
    }

    static Map<String, BigDecimal> topCustomersByValue(List<CustomerRequest> requests, int k) {
        // TODO
        return Map.of();
    }

    public static void main(String[] args) {
        List<CustomerRequest> reqs = List.of(
            new CustomerRequest("A", true,  Instant.parse("2026-01-01T10:00:00Z"), new BigDecimal("500000"), 9),
            new CustomerRequest("B", false, Instant.parse("2026-01-01T09:00:00Z"), new BigDecimal("900000"), null),
            new CustomerRequest("C", true,  Instant.parse("2026-01-02T08:00:00Z"), new BigDecimal("100000"), 3)
        );
        reqs.stream().sorted(byPriority()).forEach(r -> System.out.println(r.id()));
        // Mong đợi: C, A, B   (C VIP + cũ nhất; A VIP nhưng muộn hơn; B thường)
    }
}
```

**Gợi ý tiếp cận:**
- `Comparator.comparing(CustomerRequest::vip, Comparator.reverseOrder())` → VIP (`true`) lên trước.
- `Comparator.comparing(CustomerRequest::requestedAt)` → tăng dần = cũ trước.
- `Comparator.nullsLast(Comparator.naturalOrder())` cho field nullable.
- `BigDecimal` compare bằng `Comparator.comparing(CustomerRequest::orderValue, Comparator.nullsLast(Comparator.reverseOrder()))` — `reverseOrder` trên `BigDecimal` dùng `compareTo` → **đúng** (không bị lỗi `equals` vs `compareTo`).

**Câu hỏi phỏng vấn kèm theo:**
1. `Comparator.comparing(f)` với `f` trả `BigDecimal` — `BigDecimal` có `equals` khác `compareTo` → `Comparator.comparing` dùng cái nào? (`compareTo` → **đúng**.) Nhưng nếu bạn dùng `Comparator.comparing(s -> s.amount())` với `BigDecimal` thì OK; với `Double` thì `Double.compare` xử lý NaN.
2. `thenComparing` khác `thenComparing` với key extractor thứ 2 như thế nào?
3. Vì sao `Comparator.nullsLast` **bắt buộc** khi field nullable? (Nếu không, `compare` ném NPE.)
4. Sort của `List.sort` có **ổn định** không? (Có — `List.sort` dùng merge sort ổn định.)
5. `TreeMap` với `Comparator` khác `TreeMap` không có comparator ở chỗ nào? (Không có comparator → **không cho `null` key**.)
6. `partitioningBy` vs `groupingBy` — khác nhau thế nào? (`partitioningBy` luôn tạo **2 nhóm** (true/false), `groupingBy` chỉ tạo nhóm có thật.)

**Tiêu chí chấm:**
- Comparator xử lý **đúng** null (không NPE) và đúng thứ tự ưu tiên.
- Dùng đúng API `comparing/thenComparing/nullsLast/reverseOrder`, không tự so sánh thủ công nếu không cần.
- `partitioningBy` / `TreeMap` dùng đúng mục đích.
- Giải thích được `Comparable` vs `Comparator` và **stability**.
- Nêu complexity.

---

## JC7 — Event domain với `record` & `sealed` (Java 17) ★★★
`Chủ đề: record · sealed · pattern matching · generics`

**Bối cảnh:** Hệ thống xử lý đơn hàng cần biểu diễn các **sự kiện** với **tập sự kiện đóng** (đã biết trước, không mở rộng ngoài): `OrderPlaced`, `OrderPaid`, `OrderShipped`, `OrderCancelled`. Bạn cần viết hàm xử lý **theo loại sự kiện** một cách **an toàn compile-time** (thêm sự kiện mới → compiler bắt bạn cập nhật).

**Yêu cầu kỹ thuật:**
1. `sealed interface OrderEvent permits OrderPlaced, OrderPaid, OrderShipped, OrderCancelled` — mỗi event là `record` (immutable, có `orderId`).
2. Viết `String describe(OrderEvent e)` dùng **pattern matching for instanceof** (Java 17):
   ```java
   if (e instanceof OrderPlaced placed) { ... }
   ```
   → và giải thích **pattern matching for switch** là gì (Java 17 preview, chính thức ở 21).
3. Dùng `sealed` + `switch` (Java 21 syntax) → viết 1 phiên bản **có đánh dấu** là cần Java 21.
4. Viết `List<String> allOrderIds(List<? extends OrderEvent> events)` — dùng **wildcard** để nhận cả `List<OrderEvent>` lẫn `List<OrderPlaced>` → giải thích **PECS**.
5. Viết generic `EventBus<T>` đơn giản: `register(Class<T> type, Consumer<T> handler)` + `publish(OrderEvent e)` → dispatch đúng handler theo **runtime class**. Nói rõ giới hạn (không an toàn với subclass).
6. Giải thích vì sao `record` phù hợp cho event: **immutable**, `equals`/`hashCode` tự sinh, có thể dùng làm key của `HashMap`, có `toString` đọc được khi log.
7. Giải thích **type erasure** ảnh hưởng thế nào tới `EventBus<T>` (không thể `instanceof T` → phải dùng `Class<T>` token).

**Code mẫu / khung khởi tạo:**
```java
import java.util.*;
import java.util.function.Consumer;

public class EventSkeleton {

    sealed interface OrderEvent permits OrderPlaced, OrderPaid, OrderShipped, OrderCancelled {
        String orderId();
    }
    record OrderPlaced(String orderId, String customerId, int totalItems) implements OrderEvent {}
    record OrderPaid(String orderId, String transactionId, long amount) implements OrderEvent {}
    record OrderShipped(String orderId, String carrier, String trackingCode) implements OrderEvent {}
    record OrderCancelled(String orderId, String reason) implements OrderEvent {}

    static String describe(OrderEvent e) {
        // TODO: pattern matching for instanceof
        return "unknown";
    }

    static List<String> allOrderIds(List<? extends OrderEvent> events) {
        // TODO
        return List.of();
    }

    static final class EventBus<T> {
        private final Map<Class<?>, Consumer<T>> handlers = new HashMap<>();
        // TODO: register + publish
    }

    public static void main(String[] args) {
        List<OrderEvent> events = List.of(
            new OrderPlaced("O1", "C1", 3),
            new OrderPaid("O1", "T1", 250000L),
            new OrderCancelled("O2", "out of stock")
        );
        events.forEach(EventSkeleton::describe);
        System.out.println(allOrderIds(events));
    }
}
```

**Gợi ý tiếp cận:**
- `record` tự có `equals`/`hashCode` → dùng `Set<OrderEvent>` để loại trùng.
- `switch` trên `sealed` → **compiler bắt buộc** phải xử lý hết nhánh (exhaustiveness) → đây là lợi ích lớn nhất của `sealed`.
- `Class<T>` token giải quyết type erasure.

**Câu hỏi phỏng vấn kèm theo:**
1. `sealed` khác `final` khác `non-sealed` như thế nào? (Thêm nhánh mới mà **không** muốn ai implement → `sealed`.)
2. Pattern matching for `instanceof` (Java 16) cải thiện gì so với `instanceof` + cast cũ? (Bỏ được cast thủ công, không có "không thể xảy ra" branch.)
3. Type erasure ảnh hưởng thế nào tới generic? Cho ví dụ **không compile được**.
4. PECS: `List<? extends OrderEvent>` vs `List<? super OrderEvent>` — dùng để làm gì?
5. `record` có thể `extends` class khác không? Implement interface? Có `final` không? (Record **luôn final**, không extends class (chỉ extends `Record`), implement được interface.)
6. `record` có dùng được trong `Map` làm key không? (Được — `equals`/`hashCode` tự sinh.)

**Tiêu chí chấm:**
- `sealed` + `record` dùng đúng, **thêm 1 event mới → compiler bắt lỗi** chỗ chưa xử lý.
- `describe` dùng pattern matching, **không** dùng `instanceof` + cast thủ công.
- Wildcard đúng hướng và giải thích được PECS.
- `EventBus` xử lý đúng type erasure (dùng `Class<T>`), nêu được giới hạn.
- Giải thích được vì sao `record` hợp với event.

---

## JC8 — Validation & xử lý lỗi nghiệp vụ ★★★
`Chủ đề: Exception · Result pattern · Custom exception`

**Bối cảnh:** Checkout API nhận đơn hàng. Có nhiều lý do có thể fail: **thiếu dữ liệu** (lỗi input → client sai, trả 400), **hết hàng** (lỗi nghiệp vụ → trả 409), **hệ thống lỗi** (lỗi kỹ thuật → trả 500). Bạn không muốn dùng exception cho lỗi dự kiến (dễ quên catch).

**Yêu cầu kỹ thuật:**
1. Tạo 2 exception **có thông tin nghiệp vụ**:
   - `OutOfStockException` (checked hoặc unchecked? — **bạn chọn, giải thích**): fields `sku`, `requested`, `available`.
   - `InvalidOrderException`: fields `field`, `reason` → message dạng `"shippingAddress: không được để trống"`.
2. `CheckoutResult` — **`Result pattern`**: `sealed interface`/`record` gồm `Success(orderId, total)` và `Failure(code, message)`. Không ném exception cho lỗi dự kiến.
3. `CheckoutService.checkout(CheckoutRequest)`:
   - Validate → trả `Failure("VALIDATION_ERROR", ...)` **chi tiết từng field lỗi** (thu thập hết lỗi, không dừng ở lỗi đầu).
   - Kiểm tra tồn kho → `Failure("OUT_OF_STOCK", ...)`.
   - Thành công → `Success`.
4. **Exception** chỉ dùng cho **lỗi kỹ thuật** (DB chết) → cho phép ném.
5. Giải thích: khi nào `Result` **tốt hơn** exception, khi nào exception **tốt hơn** `Result`. Nêu **chi phí** của `Result` (chuỗi `.map/.orElse` dài dòng).
6. `try-with-resources` trong 1 method có tài nguyên (VD: `BufferedReader` đọc file giảm giá) → giải thích **suppressed exception**.
7. **Không** `catch (Exception e)` rồi nuốt — nêu cách xử lý đúng (log + phân loại + rethrow).

**Code mẫu / khung khởi tạo:**
```java
import java.math.BigDecimal;
import java.util.*;

public class CheckoutSkeleton {

    record CheckoutRequest(String customerId, String sku, int qty,
                           String shippingAddress, BigDecimal amount) {}

    sealed interface CheckoutResult permits Success, Failure {
        record Success(String orderId, BigDecimal total) implements CheckoutResult {}
        record Failure(String code, String message, Map<String,String> fieldErrors) implements CheckoutResult {}
    }

    static class OutOfStockException extends RuntimeException {
        private final String sku; private final int requested, available;
        OutOfStockException(String sku, int requested, int available) {
            // TODO
            super("Thiếu hàng");
            this.sku = sku; this.requested = requested; this.available = available;
        }
        // TODO: getter + message đầy đủ
    }

    static class InvalidOrderException extends RuntimeException {
        private final String field; private final String reason;
        InvalidOrderException(String field, String reason) {
            // TODO
            super(field + ": " + reason);
            this.field = field; this.reason = reason;
        }
    }

    interface InventoryPort { int available(String sku); }

    static final class CheckoutService {
        private final InventoryPort inventory;
        CheckoutService(InventoryPort inventory) { this.inventory = inventory; }

        CheckoutResult checkout(CheckoutRequest req) {
            // TODO: validate (gom hết lỗi) → kiểm tra tồn kho → trả Success
            return new CheckoutResult.Failure("TODO", "", Map.of());
        }
    }

    public static void main(String[] args) {
        InventoryPort inv = sku -> sku.equals("CF-001") ? 5 : 0;
        CheckoutService svc = new CheckoutService(inv);
        System.out.println(svc.checkout(new CheckoutRequest("C1", "CF-001", 3, "HN", new BigDecimal("75000"))));
        System.out.println(svc.checkout(new CheckoutRequest("C1", "CF-001", 99, "", null)));
    }
}
```

**Gợi ý tiếp cận:**
- Gom lỗi: `Map<String,String> errors = new LinkedHashMap<>();` → `errors.put("shippingAddress", "không được để trống")`.
- **Không** dùng `record` có `BigDecimal` null mà không validate → `Objects.requireNonNull`.
- Với `Result` pattern, dùng `switch` trên `sealed` để xử lý 2 nhánh **không cần `if/else` lồng**.

**Câu hỏi phỏng vấn kèm theo:**
1. Checked vs unchecked exception — khi nào dùng cái nào? Ví dụ cụ thể cho checkout.
2. `Result` pattern so với exception: **trade-off** của mỗi cách?
3. Vì sao **không** ném exception cho lỗi validation? (Bắt buộc try/catch ở mọi tầng, dễ sót, stack trace đắt.)
4. `try-with-resources` xử lý **suppressed exception** thế nào? (Exception đóng resource bị đè bởi exception chính → attach làm suppressed.)
5. `finally` và `return` — tại sao **không** nên `return` trong `finally`? (Nuốt mất exception, che mất lỗi.)
6. `custom exception` nên có thêm field gì để **debug dễ**? (mã lỗi, id liên quan, timestamp.)
7. `catch (Exception e)` rồi `e.printStackTrace()` — tại sao tệ? (Không có log framework, không có ngữ cảnh, chậm, stdout bị nuốt trong container.)

**Tiêu chí chấm:**
- `Result` trả đủ **thông tin lỗi chi tiết** (field + lý do), không dừng ở lỗi đầu.
- Exception có **thông tin nghiệp vụ** và message dùng được.
- Phân biệt rõ **lỗi dự kiến** (→ Result) và **lỗi kỹ thuật** (→ exception).
- Giải thích trade-off của `Result` vs exception.
- Nói được khi nào `Result` là **quá nặng** (business logic đơn giản, 1 call site).

---

# PHẦN 2: CHECKLIST TỰ ĐÁNH GIÁ (15 câu)

1. `String` immutable → 2 lợi ích cụ thể trong code của bạn?
2. `split` vs `substring` — khi nào dùng cách nào?
3. Vì sao `BigDecimal.equals` khác `BigDecimal.compareTo`? Hậu quả với `HashMap`?
4. `HashMap` vs `TreeMap` vs `LinkedHashMap` — chọn theo yêu cầu nào?
5. `Optional` dùng đúng ở đâu, anti-pattern ở đâu?
6. `orElse` vs `orElseGet` — 1 ví dụ cho thấy khác biệt chi phí.
7. `Stream` lazy nghĩa là gì? `limit` có dừng sớm không?
8. `Collectors.toMap` cần merge function khi nào? Vì sao?
9. `Comparator` ghép nhiều tiêu chí bằng API nào? Xử lý null thế nào?
10. `record` khác `class` thông thường ở đâu? Khi nào dùng?
11. `sealed` giải quyết vấn đề gì so với `if/else` trên enum?
12. Type erasure là gì? Hệ quả với `instanceof T`?
13. Exception checked vs unchecked — quy tắc chọn của bạn?
14. `try-with-resources` giải quyết vấn đề gì ngoài việc đóng resource?
15. Với 1 triệu `Sale`, báo cáo top-5 sản phẩm — bạn dùng `sort` hay `PriorityQueue`? Vì sao?
