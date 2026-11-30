# 05 — OOP & Design Patterns (bài tập theo kịch bản nghiệp vụ)

> **Tại sao file này tách riêng:** OOP là chỗ phân biệt **Middle** với **Senior** nhanh nhất.
> Ở vòng phỏng vấn, câu hỏi không phải "kể pattern nào?" mà là:
> *"Thêm 1 cách thanh toán mới (MoMo) mà **không sửa code cũ** — bạn làm thế nào?"*
> Người trả lời được câu đó bằng **code** thì đã ở trình độ Senior dù đang ứng tuyển Middle.

---

# PHẦN 0: CÁCH TRẢ LỜI CÂU HỎI OOP TRONG PHỎNG VẤN

## 0.1. Công thức trả lời chuẩn (dùng cho mọi câu design)

```
1. NHẬN DIỆN vấn đề  : "Có N cách làm khác nhau, thay đổi theo loại / theo runtime"
2. CHỈ ra đau điểm : "Nếu viết if/else → thêm cách mới phải SỬA code cũ → vi phạm OCP,
                      và mỗi if lại tăng độ phức tạp vòng (cyclomatic complexity)"
3. CHỌN pattern     : "Strategy tách phần thay đổi thành interface + implementation"
4. NÓI TRADE-OFF   : "Đổi lại thêm 1 interface + 1 class, code tăng nhưng test được độc lập"
5. NÓI VÍ DỤ THẬT  : "Ở dự án X em đã làm tương tự với ..."
```

> ⚠️ **Điểm bị trừ nặng nhất ở vòng OOP:** nói tên pattern mà **không chỉ ra được pattern giải quyết vấn đề gì cụ thể trong code của bạn**.
> Luôn quay về **code thật của bạn**.

## 0.2. Bảng tra nhanh 16 pattern (học thuộc để nhìn code là nhận ra)

| Pattern | Vấn đề giải quyết | Dấu hiệu nhận biết trong code | Dùng trong |
|---|---|---|---|
| **Strategy** | Nhiều cách làm **thay thế nhau** cho 1 hành vi | interface có 1 method, nhiều `implements`, client giữ **interface** | Thanh toán, giảm giá, thuật toán sort, notification channel |
| **Factory** | Tạo object mà **giấu** class cụ thể | `switch (type) return new X()` đặt trong 1 class factory | Repository, HttpClient, Parser theo format |
| **Abstract Factory** | Tạo **họ** object liên quan nhau, đổi họ cùng lúc | factory trả về `ProductA` + `ProductB` cùng họ | Multi-tenant, theme, test double (Mock/Real) |
| **Builder** | Object có **nhiều tham số optional** | constructor nhiều tham số / `Builder` + `build()` | Request object, query, HTTP client |
| **Singleton** | Chỉ 1 instance toàn cục | `private static final INSTANCE` + `getInstance()` | Config, Connection pool (thực tế: Spring Bean) |
| **Observer** | 1 sự kiện → **nhiều** listener | `addListener` / `publish` / `subscribe` | Spring events, event bus, UI listener |
| **State** | Hành vi **đổi theo trạng thái** | enum + switch, mỗi state là 1 class | Order lifecycle, FSM |
| **Template Method** | Quy trình cố định, **bước con** thay đổi | abstract class + `final` method gọi abstract method | Job pipeline, import/export |
| **Adapter** | Chuyển interface cũ → interface mới | class bọc class khác, implement interface khác | Tích hợp legacy API, SDK bên thứ 3 |
| **Decorator** | Bọc thêm hành vi, **giữ nguyên loại** | implements cùng interface, giữ field delegate | Tính giá (VAT + ship + discount), ghi log |
| **Facade** | Gom **nhiều** API thành 1 | 1 class gọi nhiều service | `PaymentService`, `OrderFacade` |
| **Proxy** | Thay thế object để thêm kiểm soát | class giống hệt, delegate tới target | Lazy loading, AOP, remote proxy |
| **Repository** | Truy cận data, **domain không biết SQL** | interface CRUD + implementation JPA/JDBC | Spring Data, MyBatis mapper |
| **Null Object** | Xử lý null bằng object mặc định | `NoOpX implements X` | Handler mặc định, fallback |
| **Iterator** | Duyệt collection mà không biết cấu trúc | `hasNext()/next()` | foreach |
| **Command** | Bọc request thành object | interface `execute()` | Undo/redo, job queue |

## 0.3. 4 nguyên tắc SOLID — mỗi nguyên tắc = 1 câu hỏi phỏng vấn

| Nguyên tắc | Câu hỏi interviewer hỏi | Trả lời ngắn |
|---|---|---|
| **S**RP | "Class này có bao nhiêu lý do để đổi?" | 1 class = 1 trách nhiệm (tính tiền ≠ lưu DB ≠ gửi email ≠ validate) |
| **O**CP | "Thêm 1 payment method mới có sửa code cũ không?" | **KHÔNG** → tách interface + `implements` mới |
| **L**SP | "Class con có thay thế được class cha không?" | `equals` dùng `getClass()` chứ không `instanceof` (bài O12) |
| **ISP** | "Client có bị ép implement method không dùng không?" | Interface nhỏ, tách interface to |
| **DIP** | "Module trên có phụ thuộc module cụ thể không?" | Phụ thuộc abstraction (`PaymentGateway`), không phụ thuộc `MoMoGateway` |

---

# PHẦN 1: BÀI TẬP

> **Mỗi bài 60–120 phút.** Viết code tay vào `answers/Ox.java` (đặt tên file đúng số bài để tôi chấm cho khỏi lẫn).
> **Rubric chấm (10 điểm)** — dùng chung với `README.md`, nhưng nhấn mạnh phần *thiết kế*:
> - 4 điểm — **đúng yêu cầu nghiệp vụ** (tính tiền đúng, không ảnh hưởng lẫn nhau, ...)
> - 3 điểm — **thiết kế OOP** (đúng pattern, đúng nguyên tắc SOLID, không if/else sụp đổ)
> - 2 điểm — **clean code** (đặt tên, tách class, interface rõ ràng, test được)
> - 1 điểm — **giải thích** (nói rõ trade-off, khi nào không nên dùng pattern đó)

---

## O1 — Cổng thanh toán: MoMo / ZaloPay / COD / Thẻ quốc tế ★★★
`Pattern: Strategy + Factory + Dependency Inversion`

### Bối cảnh
Bạn làm cho một sàn TMĐT VN. Hệ thống phải hỗ trợ nhiều cổng thanh toán: **MoMo**, **ZaloPay**, **COD** (thu tiền khi giao), **Visa/MasterCard**. Mỗi cổng có API, luồng redirect, phí, và trạng thái riêng.

Sếp nói: *"Quý 3 thêm **VNPay**. Nhớ là **không được làm hỏng mấy cái cũ**."*

### Yêu cầu
1. Viết `PaymentRequest` (immutable, có `orderId`, `amount` kiểu `BigDecimal`, `currency`, `customerId`).
2. Viết `PaymentResult` (success/failure, `transactionId`, `message`).
3. Viết interface `PaymentGateway` với **đúng 2 method**: `PaymentResult charge(PaymentRequest)` và `PaymentResult refund(String transactionId, BigDecimal amount)`.
4. Implement 4 gateway: `MoMoGateway`, `ZaloPayGateway`, `CodGateway`, `CardGateway`.
   - Mỗi gateway có **luồng riêng** — ví dụ `CodGateway` **không** có `transactionId` ngay (giao xong mới có) → `refund` của COD phải xử lý khác (hoặc trả về `NOT_SUPPORTED`).
   - `CodGateway` **không** gọi ra ngoài (nhanh), 3 gateway còn lại giả lập gọi API (delay ~100ms).
5. Viết `PaymentService` — **đây là phần quan trọng**:
   - Nhận `String paymentMethod` + `PaymentRequest` → trả `PaymentResult`.
   - **Không được** có `if (method.equals("momo"))` hay `switch` trong service.
   - Thêm gateway mới (VNPay) mà **không sửa `PaymentService`** (thêm file mới là được).
6. Viết `PaymentGatewayFactory` — tạo gateway theo tên, và **trả lỗi rõ ràng** khi method không hỗ trợ (không ném `NullPointerException`).
7. Viết `PaymentProcessor` (ứng dụng) chạy thử: thanh toán bằng cả 4 cách, refund mỗi cách, và 1 case method không tồn tại.

### Code mẫu / khung khởi tạo — **ĐÂY LÀ BẢN "TRƯỚC KHI THIẾT KẾ"**, bạn phải refactor

```java
import java.math.BigDecimal;
import java.util.concurrent.ThreadLocalRandom;

public class BadPaymentProcessor {

    enum Method { MOMO, ZALOPAY, COD, CARD }

    static class Request {
        String orderId; BigDecimal amount; String currency; String customerId;
    }

    static class Result {
        boolean success; String transactionId; String message;
    }

    // ⚠️ Đây là vấn đề: thêm VNPay => phải sửa class này, sửa cả method refund()
    static Result pay(Method method, Request req) {
        switch (method) {
            case MOMO:  return callMomo(req);
            case ZALOPAY: return callZalopay(req);
            case COD:   return handleCod(req);
            case CARD:  return callCard(req);
            default: throw new IllegalArgumentException("Unknown");
        }
    }

    static Result refund(Method method, String txnId, BigDecimal amount) {
        switch (method) {
            case MOMO:  return momoRefund(txnId, amount);
            case ZALOPAY: return zalopayRefund(txnId, amount);
            case COD:   throw new UnsupportedOperationException("COD không refund được");
            case CARD:  return cardRefund(txnId, amount);
            default: throw new IllegalArgumentException("Unknown");
        }
    }

    static Result callMomo(Request r) {
        sleep();
        boolean ok = ThreadLocalRandom.current().nextBoolean();
        return new Result(ok, ok ? "MOMO-" + r.orderId : null, ok ? "OK" : "MoMo từ chối");
    }
    // ... callZalopay, callCard, handleCod, momoRefund, ... cho đủ để chạy được
    static void sleep() { try { Thread.sleep(100); } catch (InterruptedException e) { Thread.currentThread().interrupt(); } }
}
```

### Gợi ý tiếp cận
- Nghĩ: **phần nào thay đổi theo cổng thanh toán?** → đó chính là phần cần tách ra thành `interface`.
- `PaymentService` nên phụ thuộc vào **interface** `PaymentGateway` hay vào class `MoMoGateway`? Tại sao?
- Factory nên trả về `PaymentGateway` — nhưng ai quyết định **dùng** gateway nào khi chạy? (Gợi mở: đọc từ `config`/`enum`/`request`.)

### Câu hỏi phỏng vấn kèm theo
1. *"Nếu không dùng pattern nào, bạn viết lại bằng gì? Vấn đề cụ thể của cách đó là gì?"* → **cyclomatic complexity tăng theo số cổng**, vi phạm OCP, test khó (mock từng `if`).
2. *"Strategy và Factory khác nhau thế nào? Cần cả hai không?"* → Strategy = **cách làm**; Factory = **cách tạo ra cách làm**. Có thể chỉ cần Strategy + DI qua Spring (`@Qualifier`) mà không cần Factory.
3. *"Trong Spring, bạn implement Strategy + Factory bằng gì?"* → `@Service` + `@Component` + inject theo `Map<String, PaymentGateway>` (Spring tự gom các bean vào map theo tên bean) → **thêm gateway mới = thêm 1 class, không sửa file cũ**.
4. *"COD không refund được — bạn xử lý trong design nào?"* → (a) `UnsupportedOperationException`; (b) **Null Object**: `NoRefundGateway`; (c) interface tách `PaymentGateway` và `RefundableGateway` (ISP!) → phương án (c) là câu trả lời mạnh nhất.
5. *"Gateway gọi ra ngoài nên chạy song song không?"* → `CompletableFuture`/thread pool + timeout + retry → nối sang phần Concurrency.

### Tiêu chí chấm
- `PaymentService` **không** chứa `switch`/`if` trên tên cổng thanh toán → **bắt buộc**, sai là trừ nhiều điểm.
- Có **interface** `PaymentGateway` + ≥ 4 class implement, mỗi class **độc lập**, thêm class mới không sửa class cũ.
- Xử lý **method không hỗ trợ** trả về lỗi có message rõ (không NPE, không `ClassCastException`).
- `BigDecimal` cho tiền; có so sánh đúng (`compareTo`).
- Tự giải thích: **trade-off** của việc tách nhiều class (nhiều file hơn, phải hiểu cấu trúc) — và khi nào `if/else` vẫn **đúng** (2-3 nhánh, logic đơn giản, sẽ không phát triển).

---

## O2 — Gửi thông báo: Email / SMS / Push / In-App ★★☆
`Pattern: Observer + Strategy`

### Bối cảnh
Sau khi đơn hàng đổi trạng thái, hệ thống cần gửi thông báo cho khách: **Email** (đơn hàng đã giao), **SMS** (OTP), **Push** (khuyến mãi), **In-App** (chat). Khách có thể **tắt** từng kênh riêng.

### Yêu cầu
1. `NotificationChannel` interface: `void send(Notification n)`.
2. 4 implementation, mỗi cái **giả lập** (email ghi log, SMS ghi log có delay).
3. `NotificationService`:
   - Gửi 1 sự kiện (`OrderShipped`, `OtpRequest`, `Promotion`) đến **nhiều** kênh **theo cấu hình của khách**.
   - Khách tắt SMS → SMS **không** được gửi.
   - Một kênh lỗi (SMS gateway timeout) → **không** được làm hỏng các kênh khác (bắt buộc try/catch + log).
4. `NotificationManager` (Observer): cho phép đăng ký "listener" (VD: analytics, audit log) vào từng loại sự kiện.
   - Khi `OrderShipped` xảy ra → các listener được gọi.

### Code mẫu / khung khởi tạo
```java
public class NotificationSkeleton {
    record Notification(String userId, String type, String title, String body) {}

    interface NotificationChannel {
        void send(Notification n);
    }

    // TODO: NotificationService, NotificationManager, 4 channel, listener registry
    public static void main(String[] args) {
        // Kỳ vọng: gửi 1 event tới các kênh được bật, 1 kênh lỗi không chặn kênh khác
    }
}
```

### Gợi ý tiếp cận
- "Kênh SMS lỗi" → cơ chế **fire-and-forget với bắt lỗi riêng**.
- Listener đăng ký theo **loại sự kiện** → dùng `Map<String, List<Listener>>` hay `Map<Class<?>, ...>`?

### Câu hỏi phỏng vấn kèm theo
1. *"Observer và Strategy khác nhau gì? Khi nào dùng cái nào?"* → Strategy = **chọn 1** cách; Observer = **phát** cho **nhiều** người nghe.
2. *"Nếu 1 người nghe (listener) ném exception thì các listener khác có chạy không?"* → phải bọc try/catch **cho từng listener** — nếu không, 1 listener hỏng làm hỏng cả chuỗi.
3. *"Gửi email/SMS chậm 500ms, đang ở request thread — làm gì?"* → đưa sang **async** (`@Async`, event bus, MQ) + **outbox pattern** để không mất event.
4. *"Dùng Spring `ApplicationEventPublisher` được không?"* → được, nhưng **synchronous** mặc định → cần `@Async` + `@TransactionalEventListener(phase = AFTER_COMMIT)`.

### Tiêu chí chấm
- Tách interface + ≥ 4 implementation, thêm kênh mới không sửa code cũ.
- Lỗi 1 kênh **không** làm hỏng kênh khác — có test/demo điều này.
- Có phân biệt rõ **Strategy** và **Observer** khi giải thích.
- Nói được cách **async** hoá và vì sao cần **outbox**.

---

## O3 — Vòng đời đơn hàng: State pattern ★★★
`Pattern: State`

### Bối cảnh
Đơn hàng đi qua các trạng thái: `CREATED → PENDING_PAYMENT → PAID → PACKING → SHIPPED → DELIVERED`, và có thể `CANCELLED` (từ mọi trạng thái trước `SHIPPED`) hoặc `RETURNED` (sau `DELIVERED`).

Mỗi trạng thái cho phép **khác nhau** một tập hành động. Ví dụ: `PAID` cho phép `ship()`, nhưng `PENDING_PAYMENT` thì không.

### Yêu cầu
1. `OrderStatus` enum + interface `OrderState` với các hành động.
2. Mỗi trạng thái là **1 class** (`CreatedState`, `PaidState`, `ShippedState`, `CancelledState`, ...).
3. `Order` **giữ state hiện tại**, chuyển state khi hành động thành công.
4. Hành động **không hợp lệ** → ném `InvalidOrderStateException` (custom, có message nói rõ state hiện tại + hành động).
5. Thêm trạng thái mới (`EXPIRED` — đơn hàng quá 30 phút chưa thanh toán) mà **không sửa** logic check của các state khác.

### Code mẫu / khung khởi tạo
```java
public class OrderStateSkeleton {
    enum Action { PAY, CANCEL, PACK, SHIP, DELIVER, RETURN_ }

    record Transition(boolean allowed, String message) {}

    interface OrderState {
        String name();
        Transition canDo(Action a);
        OrderState next(Action a);          // trả state kế tiếp
    }

    static class Order {
        private OrderState state;
        private final String orderId;
        // TODO: transition(Action) dùng state.next / state.canDo
    }

    public static void main(String[] args) {
        // Kỳ vọng: pay() trên CREATED -> ok; ship() trên CREATED -> lỗi rõ ràng
    }
}
```

### Gợi ý tiếp cận
- `switch` trên enum là cách **đơn giản** và **chấp nhận được** khi state ít và ổn định. Câu hỏi phỏng vấn là "**khi nào** bạn chuyển từ switch sang State pattern".
- Với `CREATED`, `next(PAY)` → state mới; các action khác → giữ nguyên hoặc ném lỗi ở tầng trên.

### Câu hỏi phỏng vấn kèm theo
1. *"State pattern khác gì so với `switch` trên enum? Khi nào đáng dùng?"* → switch: ≤ 5-6 state, logic ổn định, 1 file; State: state nhiều, mỗi state hành vi riêng, cần mở rộng thường xuyên.
2. *"Lưu state ở database thì làm sao map với class state?"* → cột `status VARCHAR` lưu tên state → **State pattern ở tầng domain, DB vẫn lưu string**. State pattern **không** thay thế cho state machine trong DB.
3. *"Ai gọi `transition`? Ai biết trạng thái tiếp theo hợp lệ?"* → **caller** biết hành động, **state** biết hợp lệ.
4. *"Vì sao `CancelledState` có thể thực hiện transition từ mọi state?"* → nếu thực sự vậy, `cancel` có thể thuộc **mọi** state → đó là lý do `cancel` **không** nên là transition của state mà là hành động riêng ở `Order` → dẫn tới câu hỏi thiết kế hay.

### Tiêu chí chấm
- Mỗi state 1 class, interface rõ ràng, `Order` **không** chứa switch trạng thái.
- Thêm state mới **không phải sửa** các state cũ (thêm 1 file + 1 dòng enum).
- Exception custom có **thông tin nghiệp vụ** (state hiện tại, action, hợp lệ là gì).
- Nói được điểm **over-engineering** của State pattern (nhiều file cho 3 state).

---

## O4 — Engine khuyến mãi: nhiều luật cùng chạy ★★★
`Pattern: Strategy + Chain of Responsibility + Decorator`

### Bối cảnh
Sàn TMĐT chạy chương trình khuyến mãi: **flash sale -20%**, **mua 2 tặng 1**, **free ship**, **voucher giảm 50k**, **giảm thêm cho VIP**. Các luật có thể **cộng dồn** hoặc **loại trừ nhau** tùy chiến dịch.

### Yêu cầu
1. Mô hình hóa mỗi luật thành **1 class** implement interface `PromotionRule`.
2. Mỗi luật: `isApplicable(Order o)` + `BigDecimal calculateDiscount(Order o)` (hoặc trả `PromotionResult`).
3. Áp dụng **nhiều luật** theo 1 quy tắc rõ ràng (ví dụ: tuần tự, "rule tốt nhất thắng", "chỉ dùng 1 voucher").
4. Thêm luật mới (VD: "giảm 10% cho đơn hàng có sản phẩm > 5 triệu") mà **không sửa** engine.
5. Xử lý: 2 luật **không được cùng áp dụng** theo cùng nhóm (VD: 2 voucher không cộng dồn) → cần **nhóm/quy tắc ưu tiên**.

### Code mẫu / khung khởi tạo
```java
import java.math.BigDecimal;
import java.util.List;

public class PromotionSkeleton {
    record OrderItem(String sku, String name, int qty, BigDecimal unitPrice) {}
    record Order(List<OrderItem> items, BigDecimal shippingFee, String customerTier) {
        BigDecimal subtotal() { return items.stream()
            .map(i -> i.unitPrice().multiply(BigDecimal.valueOf(i.qty())))
            .reduce(BigDecimal.ZERO, BigDecimal::add); }
    }
    record PromotionResult(String code, String name, BigDecimal discount, boolean applied) {}

    interface PromotionRule {
        String code();
        boolean isApplicable(Order o);
        PromotionResult apply(Order o);
    }

    // TODO: PromotionEngine, PromotionContext (nhóm, giới hạn số voucher),
    //       + các rule: FlashSaleRule, Buy2Get1Rule, FreeShippingRule, VoucherRule, VipRule

    public static void main(String[] args) {
        // Kỳ vọng: 2 voucher không được cộng dồn, free ship + % discount vẫn cộng được
    }
}
```

### Gợi ý tiếp cận
- "Quy tắc ưu tiên" → **metadata** trên rule (`group`, `priority`, `exclusive`) + engine quyết định, **không** để rule tự quyết định lung tung.
- "Cộng dồn hay không" → **2 chiến lược áp dụng** (`ApplyMode.BEST_ONLY` / `ApplyMode.STACKABLE`) → đây là **Strategy lồng Strategy**.

### Câu hỏi phỏng vấn kèm theo
1. *"Một chiến dịch có 50 luật khác nhau, viết bằng switch có được không?"* → không; và 50 rule cần **cấu hình được từ DB/config**, không hardcode.
2. *"Làm sao test được từng luật?"* → mỗi rule 1 class → unit test độc lập; test engine với fake rule.
3. *"Khuyến mãi và giá: nên tính ở tầng nào?"* → domain service; và **giá đã discount phải lưu lại** (snapshot) chứ không tính lại sau này (chính sách đổi giữa chừng).
4. *"Bạn có dùng Chain of Responsibility không? Khi nào?"* → khi "rule đầu match thì dừng" (VD: kiểm tra quyền theo thứ tự ưu tiên), **không** dùng khi cần cộng dồn nhiều rule.

### Tiêu chí chấm
- Mỗi luật 1 class, engine **không** biết chi tiết từng luật.
- Xử lý đúng quy tắc cộng dồn/loại trừ, có test cho case 2 voucher.
- `BigDecimal` đúng cách (`setScale`, `RoundingMode`, so sánh bằng `compareTo`).
- Nói được khi nào **không** nên dùng pattern này (quá nhiều luật đơn giản → over-engineering).

---

## O5 — Tách lớp Repository & Service ★★☆
`Pattern: Repository + Dependency Inversion + DI`

### Bối cảnh
Team bạn đang migrate dự án legacy (JDBC + `Connection`) sang Spring Boot (JPA). Ban đầu `OrderService` gọi thẳng `Connection`/`PreparedStatement`. Giờ phải hỗ trợ **cả 2** để chuyển dần, và để test `OrderService` không cần DB.

### Yêu cầu
1. `OrderRepository` interface: `Optional<Order> findById(String id)`, `List<Order> findByCustomer(String customerId)`, `void save(Order o)`, `boolean exists(String id)`.
2. 2 implementation: `JdbcOrderRepository` (dùng `Connection` + `PreparedStatement`, **đóng resource đúng cách** → `try-with-resources`) và `InMemoryOrderRepository` (HashMap, cho test).
3. `OrderService` **chỉ** phụ thuộc `OrderRepository` (interface) — **không** import JDBC/JPA.
4. `OrderService` có **business rule**: khi tạo order → validate (tồn tại khách hàng? tổng tiền > 0? không trùng `id`), và **tính phí vận chuyển** theo `ShippingPolicy` (interface riêng — tách SRP).
5. Viết test bằng `InMemoryOrderRepository` — **không cần DB**.

### Code mẫu / khung khởi tạo
```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.List;
import java.util.Optional;

public class RepositorySkeleton {
    record Order(String id, String customerId, java.math.BigDecimal total) {}

    interface OrderRepository {
        Optional<Order> findById(String id);
        List<Order> findByCustomer(String customerId);
        void save(Order o);
        boolean exists(String id);
    }

    interface ShippingPolicy {
        java.math.BigDecimal shippingFee(Order o);
    }

    class JdbcOrderRepository implements OrderRepository {
        private final ConnectionFactory connectionFactory;   // TODO: bạn tự định nghĩa interface này
        // TODO: implement 4 method, dùng try-with-resources
    }

    class InMemoryOrderRepository implements OrderRepository {
        private final java.util.Map<String, Order> store = new java.util.concurrent.ConcurrentHashMap<>();
        // TODO: implement 4 method
    }

    class OrderService {
        private final OrderRepository repository;
        private final ShippingPolicy shippingPolicy;
        // TODO: constructor injection, business rules
    }

    public static void main(String[] args) {
        // Kỳ vọng: OrderService test được với InMemory, không đụng JDBC
    }
}
```

### Gợi ý tiếp cận
- **Constructor injection** (không setter) → object bắt buộc có dependency ngay từ đầu, test dễ.
- `ConnectionFactory` là **interface** → vì sao? (test được, đổi được pool).

### Câu hỏi phỏng vấn kèm theo
1. *"Vì sao `OrderService` không nên biết SQL?"* → đổi nguồn dữ liệu không phải sửa business logic; test nhanh; tách **domain** khỏi **infrastructure**.
2. *"Field injection (`@Autowired`) có vấn đề gì?"* → ẩn dependency (không biết class cần gì từ constructor), **không `final`** → khó test, khó mock, circular dependency khó phát hiện.
3. *"Repository có phải là DAL/DAO không?"* → về mặt vị trí là tầng data access, nhưng khác ở chỗ nó trả về **domain object / Optional** thay vì `ResultSet`, và cô lập SQL khỏi domain.
4. *"Khi nào `Optional<Order>` hợp lý, khi nào không?"* → hợp lý khi "không tìm thấy" là **bình thường**; không hợp lý khi "không tìm thấy" là **lỗi** → ném exception.
5. *"Chuyển dần từ JDBC sang JPA mà không downtime?"* → strangler fig pattern, viết repo mới cùng interface, chuyển từng use case.

### Tiêu chí chấm
- `OrderService` **không** import bất kỳ thứ gì liên quan DB.
- `JdbcOrderRepository` dùng `try-with-resources`, **không** rò rỉ `Connection`/`Statement`/`ResultSet`.
- `InMemoryOrderRepository` đủ để test `OrderService` **không cần DB**.
- Business rule (validate, shipping fee) nằm đúng chỗ, không lẫn vào tầng data.

---

## O6 — Builder: dựng request phức tạp ★★☆
`Pattern: Builder`

### Bối cảnh
Bạn cần gọi 1 API bên ngoài (`ShippingProvider`) với hàng chục tham số tuỳ chọn: `from`, `to`, `weight`, `dimension`, `codAmount`, `insurance`, `priority`, `note`, `pickupTime`... Constructor 10 tham số là không chấp nhận được.

### Yêu cầu
1. `ShipmentRequest` **immutable** (final fields, getter, không setter) + `ShipmentRequest.Builder` với **fluent API** (`return this`).
2. **Validation tập trung**: `build()` phải validate (bắt buộc: `from`, `to`, `weight > 0`; nghiệp vụ: `codAmount >= 0`; quy tắc: nếu `insurance = true` thì `weight <= 30`).
3. `weight` nhận `BigDecimal`; **option/default** rõ ràng (null = dùng mặc định của provider).
4. Thêm 1 option mới (VD: `declaredValue`) mà **không** làm hỏng code cũ đang dùng builder.

### Code mẫu / khung khởi tạo
```java
import java.math.BigDecimal;

public class BuilderSkeleton {
    static final class ShipmentRequest {
        private final String from, to, note;
        private final BigDecimal weight, codAmount;
        private final boolean insurance, priority;
        private final String pickupTime;

        private ShipmentRequest(Builder b) { /* copy từ builder */ }

        static final class Builder {
            private String from, to, note, pickupTime;
            private BigDecimal weight, codAmount;
            private boolean insurance, priority;
            // TODO: fluent methods + build() + validate()
        }
    }
    public static void main(String[] args) {
        // Kỳ vọng: ShipmentRequest.newBuilder().from("HN").to("SG").weight(...).build()
        //           thiếu from/to hoặc weight <= 0 -> lỗi rõ ràng
    }
}
```

### Gợi ý tiếp cận
- Validation **ở `build()`**, không ở từng setter → gom 1 chỗ, trả lỗi đầy đủ.
- Cân nhắc: nhiều tham số `null` có nhất thiết không? → dùng `Optional` **cho parameter** là **anti-pattern** → dùng `Optional` cho **giá trị trả về**, còn parameter thì dùng **overload** hoặc giá trị mặc định.

### Câu hỏi phỏng vấn kèm theo
1. *"Builder khác gì `record`?"* → `record` cho DTO dữ liệu đơn giản, tự sinh equals/hashCode; Builder cho object có **nhiều option + validation + fluent**.
2. *"Khi nào KHÔNG nên dùng Builder?"* → object có 2-3 field đơn giản → dùng constructor thường, Builder là **ceremonial code**.
3. *"Dùng Lombok `@Builder` thì sao?"* → nhanh hơn nhưng ẩn API → đọc code người khác phải biết Lombok; và **default value trong builder** đôi khi gây bất ngờ.
4. *"Vì sao `Optional` làm parameter là anti-pattern?"* → tăng rắc rối, người gọi vẫn phải `Optional.ofNullable(...)`; vì `Optional` không được serialize dễ dàng.

### Tiêu chí chấm
- Object **immutable** thật (final fields, không có setter lộ ra).
- Fluent API đúng (`return this`), validation gom 1 chỗ, lỗi **nêu rõ field nào sai**.
- `BigDecimal` cho weight/cod.
- Nói được khi nào **không** dùng Builder.

---

## O7 — Tích hợp legacy: Adapter ★★★
`Pattern: Adapter + Facade`

### Bối cảnh
Bạn đang thay thế cổng thanh toán cũ (`LegacyBankGateway` — SOAP, trả `Map<String,Object>` kỳ lạ, có `BigDecimal` ở dạng `String`) bằng SDK mới (`NewBankClient` — REST, trả DTO đẹp). Nhưng **còn 2 module cũ** vẫn phải dùng gateway cũ.

### Yêu cầu
1. `LegacyBankGateway` (giả lập): `Map<String,Object> charge(String accountNo, String amountStr, String ref)`.
   - Trả `Map` với key `"status"`, `"txnId"`, `"errorCode"`, và **`amount` là String**.
   - Có thể trả `status = "ERR_TIMEOUT"` khi timeout.
2. `NewBankClient` (giả lập): trả DTO `NewBankResponse(boolean ok, String txnId, BigDecimal amount, String errorCode)`.
3. `PaymentGateway` interface (giống O1): `PaymentResult charge(PaymentRequest)`.
4. Viết **`LegacyPaymentAdapter`** implements `PaymentGateway`, bọc `LegacyBankGateway`:
   - Chuyển `BigDecimal` → `String` (cẩn thận **scale** và dấu phẩy thập phân!).
   - Chuyển `Map` → `PaymentResult`, map `status`/`errorCode` sang message **tiếng Việt** dễ hiểu.
5. Viết **`NewBankPaymentAdapter`** implements `PaymentGateway`, bọc `NewBankClient`.
6. Chứng minh: **module cũ và module mới dùng chung 1 interface** → thay cả 2 adapter mà **không sửa** `PaymentService`.
7. Xử lý `ERR_TIMEOUT` → `PaymentResult` **failed** với message rõ, **không** ném exception ra ngoài (vì đây là lỗi nghiệp vụ có thể xảy ra).

### Code mẫu / khung khởi tạo
```java
import java.math.BigDecimal;
import java.util.Map;

public class AdapterSkeleton {
    record PaymentRequest(String orderId, BigDecimal amount, String currency, String customerId) {}
    record PaymentResult(boolean success, String transactionId, String message, String errorCode) {}

    interface PaymentGateway {
        PaymentResult charge(PaymentRequest r);
        PaymentResult refund(String transactionId, BigDecimal amount);
    }

    @SuppressWarnings("unchecked")
    static class LegacyBankGateway {
        Map<String, Object> charge(String accountNo, String amountStr, String ref) {
            // TODO: giả lập: trả Map với status/txnId/amount(String)
            return Map.of("status", "OK", "txnId", "LEG-" + ref, "amount", amountStr);
        }
    }

    static class NewBankClient {
        record Resp(boolean ok, String txnId, BigDecimal amount, String errorCode) {}
        Resp charge(String accountNo, BigDecimal amount, String ref) {
            return new Resp(true, "NEW-" + ref, amount, null);
        }
    }

    // TODO: LegacyPaymentAdapter, NewBankPaymentAdapter

    public static void main(String[] args) {
        // Kỳ vọng: cùng 1 PaymentService gọi được cả 2 adapter, ra cùng kiểu PaymentResult
    }
}
```

### Gợi ý tiếp cận
- Adapter **bọc** (composition), **không** kế thừa (inheritance) → "object trong object".
- Bản chất của Adapter: **đổi interface** để client không phải đổi. Ở đây client đã có interface sẵn → Adapter **giữ nguyên interface, chỉ dịch dữ liệu**.

### Câu hỏi phỏng vấn kèm theo
1. *"Adapter khác Facade thế nào?"* → Adapter **đổi interface** (1 → 1); Facade **gom nhiều API** thành 1 API đơn giản hơn.
2. *"Chuyển `BigDecimal` → String an toàn thế nào?"* → `toPlainString()` (không dùng `toString()` — `1E+3`!), cân nhắc `setScale(2, RoundingMode.HALF_UP)`, và **parse lại phía nhận** có thể mất trailing zero → phải chốt quy ước.
3. *"Legacy trả `Map<String,Object>` — vì sao là code smell? Làm gì để dễ đọc?"* → thiếu type safety, typo key không bắt được lúc compile → dùng DTO/record, và đây chính là lý do cần Adapter.
4. *"Khi nào nên **thay** legacy bằng cách mới (thay vì bọc Adapter)?"* → khi có thể chuyển hết cùng lúc, không còn module cũ → xem đây là **công nợ kỹ thuật** (technical debt) có chủ đích.

### Tiêu chí chấm
- 2 adapter cùng implement 1 interface → **`PaymentService` không đổi 1 dòng** khi đổi adapter.
- Xử lý đúng: null trong `Map`, `amount` dạng String, `status = ERR_TIMEOUT`, key thiếu.
- Message lỗi **tiếng Việt, dễ hiểu**, có `errorCode` để tra cứu.
- Giải thích được vì sao `BigDecimal.toPlainString()` chứ không phải `toString()`.

---

## O8 — Tính giá: Decorator ★★★
`Pattern: Decorator + Strategy`

### Bối cảnh
Tổng tiền 1 đơn = giá sản phẩm + phí ship + thuế VAT − chiết khấu + phí dịch vụ. Các thành phần này **có thể thêm/bớt** theo từng đơn, và một số có thể **áp dụng nhiều lần** (nhiều voucher).

### Yêu cầu
1. `PriceComponent` interface: `BigDecimal calculate(Cart cart)`.
2. `BasePriceComponent` (giá sản phẩm).
3. `ShippingFeeComponent`, `VatComponent(8%)`, `DiscountComponent(voucher)`, `ServiceFeeComponent` — mỗi cái 1 class.
4. **Decorator** để cộng dồn: `PricingService` build chuỗi decorator theo cấu hình.
5. **Bắt buộc — khó nhất:** decorator phải giữ **đúng thứ tự** áp dụng và `BigDecimal` **đúng scale/rounding** (mỗi bước làm tròn 2 chữ số, `RoundingMode.HALF_UP`; đừng tròn mỗi bước rồi cộng → sai).
6. Nếu 2 voucher cùng áp dụng → giảm theo **thứ tự** (một số chương trình yêu cầu giảm dần dần).

### Code mẫu / khung khởi tạo
```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class DecoratorSkeleton {
    record CartItem(String sku, int qty, BigDecimal unitPrice) {}
    record Cart(List<CartItem> items, String region, String customerTier) {
        BigDecimal subtotal() { return items.stream()
            .map(i -> i.unitPrice().multiply(BigDecimal.valueOf(i.qty())))
            .reduce(BigDecimal.ZERO, BigDecimal::add); }
    }

    interface PriceComponent {
        BigDecimal calculate(Cart cart);
    }

    static class BasePriceComponent implements PriceComponent {
        public BigDecimal calculate(Cart c) { return c.subtotal(); }
    }

    // TODO: ShippingFeeComponent, VatComponent, DiscountComponent, ServiceFeeComponent
    // TODO: PricingService.build(Cart, List<Rule>) -> PriceComponent (chuỗi decorator)

    public static void main(String[] args) {
        // Kỳ vọng: base + ship + vat - discount, scale 2, rounding đúng
    }
}
```

### Gợi ý tiếp cận
- Decorator: class implement **cùng interface** với component bên trong → `new VatComponent(new ShippingFeeComponent(new BasePriceComponent()))`.
- **Quan trọng:** `subtotal()` + `ship` phải được VAT tính trên base → **thứ tự decorator** quyết định kết quả → cần quy định rõ "VAT tính trên (giá + ship)". Đây là điểm phỏng vấn hay: *thiết kế này dùng Decorator có đủ chính xác không?*

### Câu hỏi phỏng vấn kèm theo
1. *"Decorator khác Composite thế nào?"* → Composite: **cây đồng nhất** (mọi node cùng kiểu, leaf và composite giống nhau); Decorator: **1 đối tượng, bọc 1 đối tượng**, giữ cùng interface.
2. *"Vì sao `BigDecimal` cần `setScale`?"* → `1.5 * 3 = 4.5` vs `1.50 * 3 = 4.50` → so sánh bằng `equals` cho **khác**! Phải `setScale(2)` + so sánh `compareTo == 0`.
3. *"Có nên tính VAT theo từng dòng rồi cộng, hay cộng rồi tính?"* → khác nhau về làm tròn → quy định nghiệp vụ, và **tài liệu hóa** (rounding theo quy định).
4. *"Khi nào Decorator quá nặng?"* → khi component > 5-6 và logic không thực sự là "bọc" → chuyển sang **rule engine** (O4) hoặc tính trực tiếp.

### Tiêu chí chấm
- Chuỗi decorator dựng đúng, **thứ tự áp dụng** rõ ràng và giải thích được.
- `BigDecimal` đúng: `setScale(2, HALF_UP)`, so sánh bằng `compareTo`, **không** dùng `double`.
- Mỗi thành phần 1 class, dễ thêm component mới.
- **Tự phát hiện 1 giới hạn của design** (VD: "decorator không biết được tổng tiền trước VAT để tính phí ship theo %") — đây là điểm ăn điểm của ứng viên Senior.

---

## O9 — Pipeline xử lý file: Template Method ★★★
`Pattern: Template Method + Strategy + Command`

### Bối cảnh
Hệ thống import dữ liệu hàng đối tác: mỗi đối tác gửi file CSV theo format khác nhau (header khác, cột khác, encoding khác). Pipeline chung: **đọc → parse → validate → transform → ghi DB → báo cáo**. Format chỉ khác ở bước **parse/transform**.

### Yêu cầu
1. `ImportJob` — abstract class, template method `execute()` gọi các bước cố định theo thứ tự. **Không** cho subclass đổi thứ tự.
2. Các bước cố định: `read()`, `parse()`, `validate()`, `transform()`, `persist()`, `report()`.
3. Bước thay đổi: `parse()` và `transform()` → abstract, mỗi đối tác 1 subclass (`PartnerACsvJob`, `PartnerBCsvJob`).
4. **Bắt buộc — quy tắc bất biến:** sau khi `parse()`, **luôn** phải chạy `validate()` rồi mới `persist()` → subclass **không thể bỏ qua** validate (đây là lý do dùng template method thay vì composition thuần).
5. Nhiều job chạy **song song** → `ExecutorService`, mỗi job 1 task, lỗi 1 job **không** được chặn job khác.
6. Báo cáo cuối: tổng số record, số lỗi, số thành công → trả về `ImportSummary`.

### Code mẫu / khung khởi tạo
```java
import java.util.List;

public class TemplateSkeleton {
    record RawRow(String[] cells) {}
    record Item(String sku, String name, int qty, double price) {}
    record ImportSummary(String jobName, int total, int success, int failed, List<String> errors) {}

    abstract static class ImportJob {
        protected final String jobName;
        ImportJob(String jobName) { this.jobName = jobName; }

        final ImportSummary execute() {
            // TODO: template method — gọi read/parse/validate/transform/persist/report đúng thứ tự
            return null;
        }
        protected abstract List<RawRow> read();
        protected abstract List<Item> parse(List<RawRow> rows);
        protected void validate(List<Item> items, List<String> errors) { /* TODO: validate mặc định */ }
        protected abstract List<Item> transform(List<Item> items);
        protected void persist(List<Item> items) { /* TODO: ghi DB, mặc định in log */ }
        protected ImportSummary report(int total, int success, List<String> errors) { /* TODO */ }
    }

    public static void main(String[] args) {
        // Kỳ vọng: chạy 2 job song song, job lỗi không chặn job kia
    }
}
```

### Gợi ý tiếp cận
- Template method = **quy trình cố định ở lớp cha**, các bước thay đổi ở lớp con.
- Nếu muốn **thay đổi cả thứ tự** → đó không còn là template method → chuyển sang **Strategy** cho từng bước (composition). Nêu rõ ranh giới này.

### Câu hỏi phỏng vấn kèm theo
1. *"Template Method và Strategy khác nhau thế nào?"* → Template: **kế thừa**, quy trình cố định; Strategy: **composition**, thay thế linh hoạt cả bước lẫn thứ tự.
2. *"Vì sao `execute()` phải là `final`?"* → để subclass **không** ghi đè thứ tự → bảo vệ invariant.
3. *"Làm sao bảo đảm validate luôn chạy?"* → trong `final execute()`; và dùng **try/finally** để `report()` luôn chạy kể cả khi `persist()` ném exception.
4. *"Nếu 1 dòng CSV sai thì xử lý thế nào: fail toàn bộ hay bỏ dòng đó?"* → quy định nghiệp vụ (thường: bỏ dòng + ghi vào lỗi + báo cáo cuối). **Phải nói rõ chính sách.**
5. *"Import 1 triệu dòng → memory?"* → stream + `persist()` theo lô (batch 1000) + `batch` insert.

### Tiêu chí chấm
- `execute()` là `final`, thứ tự bước **cố định và đúng**.
- Subclass **không thể** bỏ qua validate (thiết kế bảo vệ invariant — nêu rõ cơ chế).
- Nhiều job chạy song song, lỗi **được cô lập**.
- Nói được khi nào chuyển từ Template sang Strategy.

---

## O10 — Multi-tenant: Abstract Factory ★★★
`Pattern: Abstract Factory + Factory Method`

### Bối cảnh
Bạn làm SaaS cho nhiều khách hàng (multi-tenant). Mỗi tenant có **bộ cấu hình riêng**: VN dùng VNPay + tiếng Việt + VND, US dùng Stripe + English + USD, và mỗi tenant có thể dùng **DB khác nhau** (v1: chung 1 DB; v2: mỗi tenant 1 schema/DB riêng).

### Yêu cầu
1. `TenantContext` — truyền tenant hiện tại (qua `ThreadLocal` — nối sang bài concurrency).
2. `TenantConfig` interface: `String code()`, `String currency()`, `PaymentGateway paymentGateway()`, `TenantRepository repository()`.
3. 2 tenant config: `VnTenantConfig`, `UsTenantConfig`.
4. **Abstract Factory**: `TenantConfigFactory.create(String tenantCode)` trả về **bộ** object của tenant đó.
5. `OrderService` chỉ dùng `TenantConfig` lấy từ factory → **không** có `if (tenant.equals("VN"))` ở đâu cả.
6. Thêm tenant mới (JP) → **thêm 1 class**, không sửa file cũ.

### Code mẫu / khung khởi tạo
```java
import java.math.BigDecimal;

public class MultiTenantSkeleton {
    interface PaymentGateway {
        String pay(BigDecimal amount);
    }
    interface TenantRepository {
        void save(String id, BigDecimal amount);
    }
    interface TenantConfig {
        String code(); String currency(); String locale();
        PaymentGateway paymentGateway();
        TenantRepository repository();
    }

    static abstract class AbstractTenantConfig implements TenantConfig {
        protected final String code, currency, locale;
        AbstractTenantConfig(String code, String currency, String locale) { /* TODO */ }
    }

    // TODO: VnTenantConfig, UsTenantConfig, TenantConfigFactory, TenantContext, OrderService

    public static void main(String[] args) {
        // Kỳ vọng: OrderService chạy cho 2 tenant, ra kết quả khác nhau, không có if/else tenant
    }
}
```

### Gợi ý tiếp cận
- "Bộ" object của 1 tenant = **họ sản phẩm** → đúng bản chất Abstract Factory.
- Tenant hiện tại → `ThreadLocal` + filter ở tầng web; nhớ **phải `remove()` trong `finally`** (rò rỉ trong thread pool).

### Câu hỏi phỏng vấn kèm theo
1. *"Multi-tenant: shared schema vs schema-per-tenant vs database-per-tenant — trade-off?"* → (chung: rẻ, dễ vận hành, rủi ro lẫn; per-schema: tách biệt vừa phải, migration phức tạp; per-DB: tách biệt mạnh, chi phí vận hành cao).
2. *"Làm sao đảm bảo không lẫn dữ liệu tenant?"* → luôn lấy tenant từ `TenantContext` (không nhận từ client), lọc **mọi** query theo `tenant_id`, và có index `(tenant_id, ...)`.
3. *"ThreadLocal để lưu tenant có rủi ro gì?"* → rò rỉ bộ nhớ trong thread pool (phải `remove()`), và **không truyền được** qua `CompletableFuture`/async → cần truyền tay hoặc `TaskDecorator`.
4. *"Abstract Factory khác Factory Method thế nào?"* → FM: **1** product; AF: **họ** product liên quan, đảm bảo chúng **đồng nhất với nhau**.

### Tiêu chí chấm
- `OrderService` **không** có if/else theo tenant.
- Thêm tenant mới = thêm 1 class, không sửa code cũ.
- `TenantContext` dùng `ThreadLocal` + **`remove()` trong `finally`** + giải thích rủi ro async.
- Nêu trade-off của 3 mô hình multi-tenant.

---

## O11 — Singleton & Configuration ★★☆
`Pattern: Singleton + Observer (config reload)`

### Bối cảnh
App cần đọc 1 cấu hình (`app.properties`) **một lần** và dùng xuyên suốt. Ngoài ra admin có thể **sửa config lúc runtime** (đổi feature flag, rate limit) và các module khác phải **nhận biết** ngay.

### Yêu cầu
1. `AppConfig` — singleton, load từ file, có **lazy init** + **thread-safe**.
2. Thêm `getInt/getString/getDuration` với **default value**.
3. **Feature toggle** động: `FeatureFlagService.isEnabled("new-checkout")` — đọc từ config hiện tại.
4. Khi admin đổi config → các module đang dùng **tự động** nhận giá trị mới (Observer) — không cần restart.
5. `ThreadLocal` hay `volatile`? → nếu config **thay cả object** (immutable) thì `volatile` là đủ (visibility), **không** cần `ThreadLocal`.

### Code mẫu / khung khởi tạo
```java
import java.time.Duration;
import java.util.Map;
import java.util.Properties;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;
import java.util.function.Consumer;

public class ConfigSkeleton {
    record AppConfig(Map<String, String> values) {
        String getString(String key, String def) { /* TODO */ }
        int getInt(String key, int def) { /* TODO */ }
        Duration getDuration(String key, Duration def) { /* TODO */ }
    }

    interface ConfigListener { void onConfigChanged(AppConfig newConfig); }

    static class ConfigService {
        private volatile AppConfig current;                 // TODO: volatile
        private final CopyOnWriteArrayList<ConfigListener> listeners = new CopyOnWriteArrayList<>();
        // TODO: get(), reload(Map), subscribe(...)
    }

    public static void main(String[] args) {
        // Kỳ vọng: đổi config → listener được gọi, đọc giá trị mới ngay
    }
}
```

### Gợi ý tiếp cận
- `volatile` + **object config immutable** → đổi = tạo object mới + gán (atomic reference swap) → an toàn, không cần lock.
- `CopyOnWriteArrayList` cho listener list: đọc nhiều, ghi ít → đúng dùng.

### Câu hỏi phỏng vấn kèm theo
1. *"Singleton có phải anti-pattern không?"* → **có thể**, khi: khó test, phụ thuộc ẩn, không kiểm soát vòng đời. Ở Spring thì **Bean singleton** là mặc định và quen thuộc; static singleton thuần là **global state** → khó test. Nói được cách thay bằng **DI** là câu trả lời mạnh.
2. *"Double-Checked Locking cần `volatile` không? Vì sao?"* → **cần** — nếu không, JMM có thể reorder `new` (cấp phát) trước khi gán reference → thread khác thấy object **chưa khởi tạo xong**.
3. *"Enum singleton vs static holder vs DCL — chọn cái nào?"* → enum: chống reflection + serialization; static holder (class init): đơn giản, lazy, **không** cần volatile; DCL: khi cần **lifecycle phức tạp** hơn.
4. *"Nếu config bị đổi giữa lúc đang xử lý request, có vấn đề không?"* → không nếu bạn **đọc 1 lần** vào local variable và dùng xuyên suốt request (đọc 2 lần có thể ra 2 giá trị khác nhau).

### Tiêu chí chấm
- Thread-safe **thật** (không double-init khi nhiều thread gọi đồng thời).
- Config **immutable** + `volatile` swap → giải thích đúng cơ chế visibility.
- Listener báo cáo lỗi 1 listener không chặn listener khác.
- Nói được **khi nào Singleton là anti-pattern** + cách thay bằng DI.

---

## O12 — Refactoring: từ code smell đến SOLID ★★★
`Pattern: tổng hợp — quy trình refactor`

### Bối cảnh
Bạn nhận được đoạn code cũ từ team khác. Nhiệm vụ **không phải** viết lại từ đầu, mà là **refactor có kiểm soát** mà không làm hỏng chức năng.

### Code mẫu — **đây là code BẠN PHẢI REFACTOR** (copy nguyên văn vào bài nộp)

```java
import java.util.ArrayList;
import java.util.List;
import java.util.HashMap;
import java.util.Map;

public class UglyOrderProcessor {

    static class Order {
        String id; String customerId; String status; double total;
        List<String> items = new ArrayList<>();
        String shippingAddress; String couponCode; boolean isVip;
        String paymentMethod; String note;
    }

    static class Customer {
        String id; String name; String email; String phone;
        boolean isVip; double balance;
    }

    // Một class làm mọi thứ: validate + tính tiền + gọi API + ghi DB + gửi mail + log
    public String process(Order order, Map<String, Customer> customers, String env) {
        // 1. validate
        if (order == null || order.id == null || order.id.isEmpty()) {
            throw new IllegalArgumentException("Order id required");
        }
        Customer c = customers.get(order.customerId);
        if (c == null) {
            throw new IllegalArgumentException("Customer not found: " + order.customerId);
        }
        if (order.items.isEmpty()) {
            throw new IllegalArgumentException("Order has no items");
        }
        double subtotal = 0;
        for (String item : order.items) {
            if (item == null || item.trim().isEmpty()) {
                throw new IllegalArgumentException("Invalid item");
            }
            subtotal += 100; // giá hardcode
        }

        // 2. tính tiền
        double shipping = 30000;
        if (subtotal > 500000) shipping = 0;
        double discount = 0;
        if (c.isVip) discount = subtotal * 0.05;
        if (order.couponCode != null) {
            if (order.couponCode.equals("FREESHIP")) shipping = 0;
            else if (order.couponCode.equals("10K")) discount += 10000;
            else if (order.couponCode.equals("20PCT")) discount = subtotal * 0.2;
        }
        double total = subtotal + shipping - discount;

        // 3. gọi "API" thanh toán
        String txnId = null;
        if (order.paymentMethod.equals("MOMO") || order.paymentMethod.equals("ZALOPAY")) {
            txnId = "EPAY-" + System.currentTimeMillis();
        } else if (order.paymentMethod.equals("COD")) {
            txnId = "COD-" + order.id;
        } else {
            throw new IllegalArgumentException("Unsupported payment: " + order.paymentMethod);
        }

        // 4. ghi DB
        Map<String, String> db = new HashMap<>();
        db.put(order.id, String.valueOf(total));

        // 5. gửi mail + log
        System.out.println("MAIL to " + c.email + " order " + order.id);
        System.out.println("LOG: " + env + " order=" + order.id + " total=" + total + " txn=" + txnId);
        return txnId;
    }
}
```

### Yêu cầu
1. **Lập bảng "code smell → pattern"**: điền bảng dưới vào bài nộp, mỗi dòng trích dẫn **dòng code** cụ thể.
2. **Refactor thành** các class riêng biệt, áp dụng **ít nhất 5** pattern: Strategy (payment, coupon), Factory (payment gateway), Repository (DB), Service/Manager (orchestration), Value Object (money), Template Method hoặc Chain (validate nhiều bước), DTO (tách input/output).
3. **Không đổi hành vi**: viết **bảng test** liệt kê các case và kết quả mong đợi của code cũ, rồi làm code mới **vượt qua** cùng bảng test đó (đây là cách chứng minh "không hỏng chức năng").
4. Xử lý các vấn đề nghiệp vụ phát hiện được trong code cũ và **ghi rõ quyết định** của bạn (VD: `double` cho tiền → `BigDecimal`; `FREESHIP` + `10K` cùng lúc → chồng lấn?).

### Bảng cần điền
| # | Dòng code | Vấn đề (code smell) | Áp dụng pattern/nguyên tắc | Sau khi refactor ở đâu |
|---|---|---|---|---|
| 1 | `if (order.paymentMethod.equals("MOMO") ...)` | | | |
| 2 | `double subtotal = 0; ... subtotal += 100;` | | | |
| 3 | `if (c.isVip) ... else if (order.couponCode.equals(...))` | | | |
| 4 | `Map<String,String> db = new HashMap<>()` ngay trong method | | | |
| 5 | `System.out.println("MAIL ...")` | | | |
| 6 | `order.id.equals(...)` khi `order.id` có thể null | | | |
| 7 | method `process` dài ~50 dòng, 6 trách nhiệm | | | |

### Câu hỏi phỏng vấn kèm theo
1. *"Refactor an toàn thế nào? Làm sao biết không hỏng?"* → **test trước** (characterization test), refactor từng bước nhỏ, commit từng bước, chạy test sau mỗi bước.
2. *"Bạn có sửa cả `double` → `BigDecimal` trong cùng lần refactor không?"* → **KHÔNG** — tách thành 2 commit/bước riêng: (1) refactor cấu trúc, giữ nguyên hành vi; (2) đổi kiểu dữ liệu + sửa test. Trộn lại → không biết lỗi do đâu.
3. *"Class này vi phạm những nguyên tắc SOLID nào?"* → SRP (6 lý do để đổi), OCP (thêm payment/coupon → sửa class), DIP (gọi `System.out`, `HashMap` trực tiếp).
4. *"Bạn sẽ refactor thế nào nếu deadline còn 1 tuần và không ai test?"* → ưu tiên **tách phần có rủi ro cao nhất** (tiền, thanh toán), bỏ phần cosmetic.

### Tiêu chí chấm
- Bảng smell → pattern **đầy đủ, có trích dẫn dòng**.
- Refactor **tách đúng trách nhiệm**, áp dụng ≥ 5 pattern thật (không phải gọi tên suông).
- **Bảng test hành vi** của code cũ → code mới phải vượt qua (đây là phần bị trừ nặng nhất nếu thiếu).
- Nêu rõ **kết luận phát hiện bug/nghiệp vụ sai** trong code cũ.
- Nói được chiến lược refactor **từng bước nhỏ**.

---

# PHẦN 2: CÂU HỎI OOP TỰ ĐÁNH GIÁ (18 câu)

1. Nêu 5 nguyên tắc SOLID và 1 ví dụ vi phạm mỗi nguyên tắc trong code bạn đã viết.
2. Strategy vs Factory vs Abstract Factory — khác nhau thế nào, dùng khi nào?
3. "Thêm 1 cổng thanh toán mới mà không sửa code cũ" — thiết kế ra sao? (đây là câu hỏi **chắc chắn** xuất hiện)
4. `equals`/`hashCode` và quan hệ với inheritance — vi phạm LSP thế nào?
5. Interface segregation: khi nào tách 1 interface thành 2?
6. Dependency injection: constructor vs setter vs field — khác nhau gì?
7. State pattern khác switch/enum ở chỗ nào? Khi nào dùng cái nào?
8. Observer: làm sao để 1 listener lỗi không chặn listener khác?
9. Template Method khác Strategy về mặt "linh hoạt"? Khi nào phải đổi từ inheritance sang composition?
10. Adapter: khác Facade, khác Proxy?
11. Decorator: khi nào dùng, và giới hạn của nó?
12. Builder: khi nào dùng, khi nào `record` đủ?
13. Singleton: khi nào là anti-pattern? `volatile` + DCL giải thích thế nào?
14. SOLID: `Open/Closed` — viết code nào khiến bạn "sửa" file cũ mỗi lần thêm feature?
15. Value Object (record) khác Entity (class có id) khác nhau thế nào? Vì sao phân biệt quan trọng?
16. Domain Model vs Transaction Script (anemic model) — ưu nhược điểm?
17. Chữ "D" trong SOLID: viết 1 ví dụ bạn **vi phạm** và cách sửa.
18. Nếu được 1 giờ refactor 1 codebase 200 file, bạn làm gì?

---

# PHẦN 3: "BỘ TÚI CẦN THIẾT" KHI PHỎNG VẤN

> Trước phỏng vấn, đọc lại **3 bài O1, O4, O12** — đây là 3 bài có xác suất xuất hiện cao nhất (thanh toán / khuyến mãi / refactor code cũ).

**Khi nào phỏng vấn hỏi OOP, hãy luôn trả lời theo mẫu:**

> "Trong hệ thống tôi làm ở [dự án], có [nghiệp vụ]. Ban đầu tôi viết [cách đầu], nhưng khi [tình huống: thêm cổng thanh toán mới / thêm loại khuyến mãi] thì tôi phải sửa [file] và [lý do: vi phạm OCP / nhân bản code]. Sau đó tôi refactor thành [pattern], tách [các interface/class]. Đánh đổi là [nhiều file hơn, đọc flow khó hơn 1 chút], nhưng đổi lại thêm feature mới không còn sửa code cũ và test được độc lập từng phần."
