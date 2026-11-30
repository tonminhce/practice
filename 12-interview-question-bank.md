# 12 — Bank câu hỏi phỏng vấn 2 giờ (K8s · Docker · Kafka · System Design · Redis · Java Core · SQL · MT · Observability)

> **~190 câu hỏi + 15 bài system design + 3 kịch bản mock**, viết theo công thức **"là gì → tại sao thiết kế như vậy → đánh đổi gì / khi nào hỏng"**.
> Mỗi câu có **Đáp án** + **Bẫy** (chỗ dễ trả lời sai) + **Câu hỏi tiếp theo** (câu hỏi hóa sâu cho người đang trả lời tốt).

**Bố cục phần:**

| Phần | Chủ đề | Số câu |
|---|---|---|
| 0 | Khung phỏng vấn 2 giờ, time-box, cách triage câu hỏi | — |
| 1 | **Docker** | 25 |
| 2 | **Kubernetes** | 50 |
| 3 | **Kafka** (bản chất, đào sâu hơn file `11`) | 32 |
| 4 | **Redis** (bản chất, đào sâu hơn file `10`) | 22 |
| 5 | **System Design** (khung + 15 bài + 12 câu) | 27 |
| 6 | **Java Core / Concurrency / SQL / OOP** (rapid-fire) | 30 |
| 7 | **Observability, CI/CD, Security** | 18 |
| 8 | **3 kịch bản mock 2 giờ** | 3 |
| 9 | **Cheat sheet & tra cứu nhanh** | — |

**Cách dùng:** đọc `05`/`07`/`08`/`09`/`10`/`11` → đọc phần **PHẦN 1** để nắm đủ độn sâu → đánh **PHẦN 0** để biết đúng đường đi trong 2 giờ → làm bài trong `answers/` → mock 2 giờ.

> ⚠️ **File này không thay thế việc hiểu bản chất.** Học thuộc 190 câu mà không hiểu cơ chế bên trong, nhà tuyển dụng sẽ hỏi **một câu follow-up** và bạn sẽ sụp.

---


---

# PHẦN 0 — KHUNG PHỎNG VẤN 2 GIỜ

## 0.1 Thực tế: 2 giờ có bao nhiêu câu hỏi?

Không phải 200 câu. Trong 2 giờ thực tế:

| Loại | Số lượng | Ví dụ |
|---|---|---|
| **Câu hỏi chính** | 25–35 | "Kể lại Kafka ISR hoạt động thế nào" |
| **Follow-up trên cùng câu** | 40–60 | "Nếu replica lạc thì sao? Còn nếu cả ISR chết?" |
| **Câu hỏi đột xuất ("à, bạn có biết…")** | 5–10 | "Docker image layer là gì?" |
| **Câu hỏi kiểm tra code vừa viết** | 5–10 | "Nếu thread này crash thì sao?" |

→ Vậy file này có ~200 câu để bạn **biết hết**, nhưng điều bạn cần là **biết câu nào sẽ hỏi và câu nào bỏ qua**.

## 0.2 Time-box đề xuất cho một buổi 2 giờ

```text
00:00–00:05   Intro + chuyện dự án gần nhất        → 2–3 câu nhẹ
00:05–00:25   Vòng 1: lý thuyết theo kinh nghiệm   → 8–12 câu (chọn 1 topic sâu)
00:25–01:05   Vòng 2: code tay (editor thật)         → 1–2 bài, không autocomplete
01:05–01:50   Vòng 3: system design hoặc vận hành   → 1 bài design + 6–10 câu hóa sâu
01:50–02:00   Hỏi ngược + wrap up                   → 2 câu
```

**Nguyên tắc:** Vòng 1 là lướt. Hỏi 8–12 câu ngắn để **định vị** candidate rồi đào sâu 1 chỗ. Không hỏi 30 câu lý thuyết — sẽ không có ai trả lời nổi.

## 0.3 Nhịp trả lời 5 bước (dùng cho MỌI câu)

```text
1. ĐỊNH NGHĨA    "X là ..."                    → 10 giây, 1–2 câu
2. CƠ CHẾ       "Nó hoạt động bên trong ..."   → 30 giây, có số/điều kiện
3. ĐÁNH ĐỔI     "Đổi lại ta mất ..."          → 20 giây  ← BƯỚC BỊ BỎ NHIỀU NHẤT
4. KHI HỎNG     "Nó hỏng khi ..."              → 20 giây  ← CHỐT NGƯỜI PHỎNG VẤN
5. KIỂM CHỨNG   "Để biết đúng không thì ..."  → 10 giây  ← TÍN HIỆU SENIOR
```

> 💡 Bước 3 và 4 là nơi phân biệt Middle với Senior. Junior trả lời "X là Y"; Senior trả lời "X là Y, nhưng đổi lại ta mất Z, và nó hỏng khi W".

## 0.4 Bốn "tầng" câu hỏi và cách nhận ra

| Tầng | Dấu hiệu trong câu hỏi | Ví dụ | Thời lượng |
|---|---|---|---|
| **T1 — Định nghĩa** | "X là gì?", "Giải thích X" | "Kafka là gì?" | 1–2 phút |
| **T2 — Cơ chế** | "Bên trong hoạt động thế nào?", "Tại sao?" | "ISR hoạt động thế nào?" | 3–5 phút |
| **T3 — Tình huống** | "Nếu X thì sao?", "Bạn sẽ làm gì nếu…?" | "Consumer chậm hơn producer thì sao?" | 5–10 phút |
| **T4 — Thiết kế** | "Thiết kế hệ thống…", "So sánh A và B" | "Chọn Kafka hay RabbitMQ cho hệ thống X?" | 10–30 phút |

**Kỹ thuật điều hướng:** khi bạn trả lời T1 đủ, nhà tuyển dụng thường **leo lên** T2. Đừng tự nhảy lên T4 quá sớm — hãy để họ leo, vì bạn cần biết mình đứng ở đâu. Nhưng **luôn kết thúc bằng 1 câu "đánh đổi"** để mở đường leo.

## 0.5 Bảng triage: "câu nào hỏi khi nào"

| Nếu JD ghi… | Hãy hỏi nặng phần này | Bỏ qua / nhẹ |
|---|---|---|
| "Microservices, Docker, K8s" | K8s 15 câu + Docker 10 câu + troubleshooting 5 câu | Kafka sâu, system design nặng |
| "Kafka / event-driven" | Kafka 20 câu + System Design (outbox, ordering) + điều hướng 6 câu | Docker chi tiết |
| "Java core, concurrency, performance" | Java/SQL/MT 15 câu + code 2 bài | K8s, system design |
| "Senior / Tech lead" | System design 1 bài lớn + trade-off mọi câu + "bạn đã làm gì khi hệ thống fail" | Câu hỏi định nghĩa |
| "Data / high throughput" | Kafka + Redis + system design + scaling math | OOP patterns |

## 0.6 Tám câu hỏi bẫy "trông đơn giản nhưng rất sâu"

Đây là những câu nghe dễ nhưng trả lời sai là lộ ngay. Nếu bạn trả lời đúng cả 8 thì bạn đã ở mức Senior ở phần đó.

1. **"Phân biệt `acks=all` với `acks=1`"** → `acks=all` chỉ chờ **ISR**, không phải toàn bộ replica. Khác biệt thật là **fail-safe vs mất dữ liệu**.
2. **"Kubernetes có phải là Docker không?"** → Không. K8s là **orchestrator**; Docker chỉ là một runtime. K8s có thể chạy containerd/containerd + runc, CRI-O, hay thậm chí VM.
3. **"Redis single-thread thì sao làm được 100k ops/s?"** → Vì lệnh O(1) trong RAM. **Đổi lại một lệnh nặng chặn tất cả** — đó là đánh đổi có chủ đích.
4. **"Kafka đảm bảo message không trùng?"** → Chỉ ở tầng broker (idempotent producer). Phía consumer vẫn **at-least-once** trừ khi bạn tự làm idempotent.
5. **"Cache và DB làm sao luôn nhất quán?"** → **Không thể tuyệt đối** với cache-aside. Phải nói "cửa sổ stale" và TTL là lưới an toàn.
6. **"Thread-safe thì dùng `synchronized` là đủ chứ?"** → Đủ cho tính đúng, nhưng **reentrancy, timeout, interruptible, điều kiện phức tạp** → `ReentrantLock`.
7. **"Index giúp nhanh hơn, vậy thêm index càng tốt?"** → No. Index là **chi phí ghi** + **bộ nhớ** + phải duy trì. Chỉ thêm theo query thật.
8. **"System design: bao nhiêu server cần?"** → Không ai trả lời được con số chính xác. Điểm là **quy trình suy luận** và việc **gọi ra giả định**.

## 0.7 Kế hoạch tự luyện 2 tuần

| Ngày | Việc | Đầu ra |
|---|---|---|
| 1–2 | Đọc Docker + K8s §KA11 (troubleshooting) | Tự trả lời 25 câu Docker không cần xem |
| 3–4 | Đọc Kafka (file 11) + 32 câu Kafka ở đây | Viết được 1 bảng trắc "kafka-config" mà không tra |
| 5–6 | 2 bài system design tự vẽ trên giấy | 2 bản vẽ + điểm tự chấm |
| 7–8 | Code tay: 1 bài Java concurrency + 1 bài Kafka/Redis | 2 file trong `answers/` |
| 9–10 | Mock với người bạn, 2 giờ, có ghi âm | Danh sách câu trả lời vấp |
| 11–12 | Sửa các điểm vấp, đọc lại phần yếu | 1 bảng "tôi hay vấp ở đâu" |

---

---

# PHẦN 1 — DOCKER (25 câu)

> Đặt trong khuôn khung "bank câu hỏi 2 giờ". Ưu tiên câu nào hỏi khi nào → xem bảng ở cuối.
>
> **Mốc version tham chiếu (đã verify 11/2026):**
> - Docker Engine **29.10.1** (bản vá 24/11/2026) — bản 29.10.0 ra 16/11/2026. Nguồn: `docs.docker.com/engine/release-notes/29/`
> - BuildKit **v0.35.1** (đóng gói trong Engine 29.10.1), **v0.35.0** (trong 29.10.0)
> - **runc v1.5.3** (đóng gói trong Engine 29.10.0)
> - Docker Compose **v5.8.1** (27/11/2026). Dòng **v5** ra 12/2025, về mặt chức năng giống v2 (thêm Go SDK). Nguồn: `github.com/docker/compose/releases`, `docs.docker.com/compose/intro/history/`
> - **containerd image store là mặc định** cho cài đặt mới từ Engine **29.0** (blog Docker Engine v29, 11/11/2025). Nâng cấp từ bản cũ thì phải bật `features.containerd-snapshotter` trong `daemon.json`.
> - Compose v1 (Python, lệnh `docker-compose` có dấu gạch nối) **deprecated 07/2023**, đã bị gỡ khỏi GitHub-hosted runners từ 04/2024.
>
> Docker phát triển rất nhanh: **nếu team bạn dùng version khác, hãy kiểm tra `docker version`, `docker compose version`, `docker buildx version`** rồi điều chỉnh. Mọi khẳng định khác trong file này về hành vi là ổn định qua nhiều version; phần version-specific đã đánh dấu rõ ở trên.

---

## D1. Docker là gì & kiến trúc (D1–Q5)

**D1.** *Câu hỏi: Docker là gì? Khác Virtual Machine ở chỗ nào?*
→ **Đáp án:** Container là **một process** được cô lập bằng Linux **namespaces** (pid, net, mnt, uts, ipc, user) + **cgroups** (giới hạn/đo tài nguyên). Cả container và VM đều là "process có namespace riêng", nhưng **VM chạy một kernel riêng** (hypervisor + guest OS), còn container **dùng chung kernel của host** → khởi động ~ms, image ~tens-hundreds MB, overhead gần như bằng 0. Đánh đổi: cô lập yếu hơn (kernel của host là điểm chung, lỗi kernel ảnh hưởng mọi container; cần kernel khác → phải dùng VM).

> 🎯 **Bẫy:** "Container nhẹ hơn VM vì không có OS" — sai. Container **có** userspace đầy đủ (thường là Alpine/Ubuntu), chỉ **không có kernel riêng**.

> 🔍 **Câu hỏi tiếp theo:** Một Spring Boot app chạy trong container khác gì so với chạy thẳng trên host Linux — về process, thread, signal, filesystem, timezone?

---

**D2.** *Câu hỏi:* Phân biệt **Docker CLI**, **Docker Engine (daemon)**, **containerd**, **runc**, **moby**. Chúng nói chuyện với nhau như thế nào?
→ **Đáp án:**
- **Docker CLI** (`docker`): *client* gọi REST API của Engine qua Unix socket `/var/run/docker.sock` (hoặc TCP nếu `DOCKER_HOST`). Không đụng vào kernel.
- **dockerd** (Docker Engine daemon): quản lý image, container, network, volume; là entrypoint mà CLI gọi.
- **containerd**: quản lý **lifecycle của container** và **content store** (image blob, digest, snapshot). Engine là client của containerd.
- **runc**: **OCI runtime** — thực sự tạo namespace/cgroup và `exec` process theo OCI spec. Không biết image là gì.
- **moby**: tên gọi project open-source của Docker Engine (nhiều người gọi nhầm "Docker" = "Moby").

```
docker CLI ──HTTP/Unix socket──> dockerd (Engine) ──gRPC/socket──> containerd ──> runc
 (client)                         images/net/volumes                 lifecycle      tạo PID
                                                                     + content store  + namespaces
```

> 🎯 **Bẫy:** Nói "containerd là bản Docker mới" hoặc "runc chạy container như Docker" — sai; runc chỉ là runtime tạo process theo OCI spec, không có image/network/registry.

> 🔍 **Câu hỏi tiếp theo:** Nếu `dockerd` chết, các container đang chạy còn sống không? (Gợi ý: containerd vẫn giữ chúng, nhưng mất API quản lý.)

---

**D3.** *Câu hỏi:* Khi chạy `docker pull ubuntu:24.04` rồi `docker run`, chuyện gì xảy ra bên trong? Registry nằm ở đâu?
→ **Đáp án:** CLI → daemon → **registry** (Docker Hub / ghcr.io / ECR / GCR / Harbor). Registry trả về **manifest** (OCI image manifest hoặc **manifest list** cho multi-arch) → client/daemon tải từng **layer blob** theo **digest** → daemon giải nén, xếp chồng thành image → `docker run` tạo container từ image đó. Auth: `docker login` lưu credential vào `~/.docker/config.json` (credential store), **không** nằm trong image. Với containerd image store (mặc định ở Engine 29+), containerd giữ cả bản nén lẫn bản giải nén → **tốn disk hơn** store cũ.

> 🎯 **Bẫy:** Nói "pull xong mới chạy" là đúng, nhưng nói "mỗi image tải trọn về" là thiếu: các layer giống nhau **được chia sẻ** giữa các image, và registry hỗ trợ **lazy pulling** (snapshotter remote: stargz/nydus/soci) — container có thể start khi layer chưa tải hết.

> 🔍 **Câu hỏi tiếp theo:** `docker pull` một image đã có local nhưng tag bị đổi thì Docker xử lý thế nào — có tự update không?

---

**D4.** *Câu hỏi:* Image là "content-addressable" nghĩa là gì? Tag và digest khác nhau thế nào? Vì sao production nên pin theo digest?
→ **Đáp án:** Mỗi **layer** là một tarball có **digest sha256** (hash nội dung) → cùng nội dung = cùng địa chỉ, không cần server gán ID. **Tag** (`latest`, `v1.2.3`) chỉ là **con trỏ mutable** tới một digest. Cùng một tag ở hai thời điểm có thể trỏ hai digest khác nhau → build lại không tái lập được, rollback cũng không chính xác. Vì vậy production pin: `image@sha256:...`. Multi-arch: **manifest list / image index** trỏ tới manifest riêng cho từng platform.

> 🎯 **Bẫy:** Nói "tag là bất biến" (sai — tag mutable) hoặc nói "digest image = digest của file tar image" (sai — digest tính trên manifest/config, mỗi layer có digest riêng).

> 🔍 **Câu hỏi tiếp theo:** Tag `latest` trong Docker Hub được push lúc nào — mỗi lần push bất kỳ tag nào lên repo, hay chỉ khi push đúng tag `latest`?

---

**D5.** *Câu hỏi:* Image gồm các layer; **overlay filesystem** hoạt động thế nào? Image read-only thì container ghi file vào đâu? "Whiteout" là gì?
→ **Đáp án:** Image = chuỗi **layer read-only**, mỗi layer chỉ chứa phần *thay đổi* so với layer dưới. Khi `docker run`, daemon mount **overlayfs** với `lowerdir` = các layer của image (thứ tự), `upperdir` = **writable layer** riêng của container, `merged` = view hợp nhất.
- **Copy-on-write**: đọc → thấy ở lower; ghi file đã tồn tại ở lower → **copy-up** lên upper.
- **Whiteout**: xoá file ở upper → tạo entry `.wh.<tên>` (char device 0:0 trên overlayfs) để che file ở lower, không xoá thật.
- `docker commit` → đóng gói diff upper-vs-lower thành image mới.

```
        merged (container nhìn thấy)
              │
   ┌──────────┴──────────┐
upperdir (writable)      │  .wh.foo  → che foo ở lower
  app.jar (sửa)          │
lowerdir: [L3] [L2] [L1]  ← image layers, read-only
```

> 🎯 **Bẫy:** Nói "container dùng chung layer với image nên sửa file là sửa image" — sai, image **read-only**, container có COW layer riêng. Hoặc nói "overlayfs gộp layer thành 1 file phẳng rồi copy" — sai, phân tầng lazy.

> 🔍 **Câu hỏi tiếp theo:** `docker commit` một container đang chạy sẽ tạo image chứa những gì (kể cả dữ liệu tạm) — vì sao đây là anti-pattern trong CI?

---

## D2. Image & Layer (D6–Q10)

**D6.** *Câu hỏi:* Docker build cache hoạt động thế nào? `.dockerignore` ảnh hưởng thế nào? Làm sao cache không bị "phá" mỗi lần sửa code?
→ **Đáp án:** Cache key của mỗi lệnh = **nội dung lệnh + hash của các file input** (context). Không đổi lệnh và input → reuse layer; đổi → invalidate từ đó trở đi. Vì vậy thứ tự Dockerfile quan trọng: `COPY pom.xml` → `RUN mvn dependency:go-offline` → `COPY src` → `RUN mvn package` để đổi source không phải tải lại dependency. `.dockerignore` **loại file khỏi build context** → build nhanh hơn, context hash ổn định hơn, và quan trọng nhất: **không bake secret / file không cần thiết vào image**.

> 🎯 **Bẫy:** Nghĩ cache dựa trên timestamp của file (sai — là content hash), hoặc nói `.dockerignore` chỉ giúp build nhanh hơn (thiếu mối đe dọa secret lọt vào layer).

> 🔍 **Câu hỏi tiếp theo:** Vì sao `COPY . .` sẽ phá cache mỗi lần có file thay đổi, và cách nào tách "layer thay đổi thường xuyên" khỏi "layer hiếm khi đổi"?

---

**D7.** *Câu hỏi:* Multi-stage build là gì? Khi nào nên dùng?
→ **Đáp án:** Một Dockerfile có nhiều `FROM` tạo nhiều **stage**. Stage `builder` chứa JDK + Maven + source để build ra `.jar`; stage cuối (`FROM eclipse-temurin:21-jre-alpine`) chỉ `COPY --from=builder /app/target/app.jar /app.jar`. Image cuối **không chứa** Maven, source, cache → nhỏ hơn nhiều, ít CVE, ít bề mặt tấn công. Đánh đổi: thêm 1 chút độ phức tạp, build lâu hơn ~, và phải chọn base runtime phù hợp.

> 🎯 **Bẫy:** Mô tả multi-stage là "dùng image nhỏ hơn" — chưa nêu bản chất: **tách build-time dependency khỏi runtime artifact**, biến "công cụ build" thành thứ không tồn tại trong image cuối.

> 🔍 **Câu hỏi tiếp theo:** Chạy app bằng `eclipse-temurin:21-jre-alpine` (musl) — rủi ro gì so với bản glibc, khi nào bạn chọn `distroless`?

---

**D8.** *Câu hỏi:* `ENV` vs `ARG` — khác nhau gì? Vì sao secret không nên đặt trong image?
→ **Đáp án:** `ARG` chỉ tồn tại **lúc build**, **không** được ghi vào image config → **không** xuất hiện trong `docker image inspect`. Nhưng giá trị ARG dùng trong `RUN` vẫn có thể lộ qua `docker history` (nên BuildKit cảnh báo). `ENV` được ghi vào **image config** → hiện ra trong `docker inspect` và là env thật của container lúc runtime → **secret đặt ở ENV là secret nằm trong image**. Rule: `ENV` cho config runtime không nhạy cảm; `ARG` cho biến build; secret dùng **BuildKit secrets mount** (`--mount=type=secret`) hoặc secret runtime (Compose/Swarm/K8s Secret), **không bao giờ** ARG/ENV.

> 🎯 **Bẫy:** Nói "ARG cũng lộ trong `docker image inspect`" (sai — chỉ ENV mới lưu) hoặc nói "truyền secret bằng `-e SECRET=xxx` lúc `docker run` là an toàn" (sai — hiện rõ trong `docker inspect` và `docker ps`).

> 🔍 **Câu hỏi tiếp theo:** Làm sao truyền Maven settings có password vào build mà **không** để lại dấu vết trong image layer?

---

**D9.** *Câu hỏi:* `ENTRYPOINT` vs `CMD` — thứ tự override thế nào? Khi nào container nhận được SIGTERM đúng cách?
→ **Đáp án:** `ENTRYPOINT` = lệnh cố định; `CMD` = **default arguments** cho ENTRYPOINT. `docker run img a b` → override `CMD`. `docker run --entrypoint X img` → override `ENTRYPOINT`. Nếu chỉ có `CMD` mà không có `ENTRYPOINT` → `CMD` đóng vai entrypoint. Với `ENTRYPOINT` dạng **shell form** (`ENTRYPOINT java -jar app.jar`), container nhận SIGTERM nhưng **shell không forward** cho JVM → app bị SIGKILL, mất graceful shutdown. Dùng **exec form** `["java","-jar","app.jar"]` và thêm `--init` để PID 1 reap zombie process.

> 🎯 **Bẫy:** Nói "ENTRYPOINT không thể override" (sai — được, bằng `--entrypoint`) hoặc nói "container luôn nhận SIGTERM đúng" (sai nếu dùng shell form).

> 🔍 **Câu hỏi tiếp theo:** Spring Boot cần bao lâu để shutdown gracefully, làm sao set `stop_grace_period` và `STOPSIGNAL` để không giết đúng lúc đang xử lý request?

---

**D10.** *Câu hỏi:* `EXPOSE`, `VOLUME`, `WORKDIR` vs `RUN cd`, `COPY` vs `ADD` — nói rõ tác dụng thật.
→ **Đáp án:**
- `EXPOSE` **chỉ là metadata/documentation** trong image config — **không** publish port ra host, không mở gì cả. Muốn truy cập từ ngoài phải `-p`.
- `VOLUME` khai báo điểm mount và **tạo anonymous volume** nếu không mount gì → dữ liệu nằm ngoài image layer.
- `WORKDIR` tạo thư mục (nếu chưa có) **và** set cwd cho mọi lệnh sau; `RUN cd /x` chỉ đổi cwd của lệnh đó, và đường dẫn bắt đầu bằng `/` sẽ resolve từ **rootfs** chứ không phải cwd.
- `COPY` chỉ copy file local; `ADD` thêm 2 quyền: tự giải nén `.tar` và fetch URL. **Luôn chọn `COPY`** trừ khi thật sự cần giải nén.

> 🎯 **Bẫy:** "EXPOSE mở port cho bên ngoài" — sai, đây là hiểu lầm phổ biến nhất. Hoặc: "RUN cd giống WORKDIR" — sai.

> 🔍 **Câu hỏi tiếp theo:** Vì sao `ADD` với URL được khuyến cáo tránh — build lúc đó có còn reproducible không?

---

## D3. Dockerfile thực chiến (D11–Q15)

**D11.** *Câu hỏi:* Image multi-arch hoạt động thế nào? `docker pull --platform` và `docker build --platform` khác nhau chỗ nào?
→ **Đáp án:** Một **manifest list / image index** trỏ tới nhiều image manifest, mỗi cái một platform (`linux/amd64`, `linux/arm64/v8`). `docker pull --platform linux/arm64 img` → daemon chọn đúng manifest từ index. Nhưng `docker build --platform=...` chỉ build **một** platform mỗi lần — để tạo image multi-arch phải dùng **buildx** với `--platform linux/amd64,linux/arm64 --push` (DEMU emulation, chậm) hoặc build theo **matrix** trên runner native (nhanh hơn nhiều). Driver `docker` mặc định **không** push được multi-arch → cần builder `docker-container`.

> 🎯 **Bẫy:** Nghĩ `docker build --platform=linux/amd64,linux/arm64` tạo ra image multi-arch — không, `docker build` chỉ build một platform; phải qua buildx.

> 🔍 **Câu hỏi tiếp theo:** Trên máy ARM (Apple Silicon), build image `amd64` để chạy trên server x86 — QEMU emulation có ổn không, và dấu hiệu nào cho thấy bạn đang chạy dưới emulation?

---

**D12.** *Câu hỏi:* BuildKit là gì? **Cache mount** và **secrets mount** khác layer cache thế nào?
→ **Đáp án:** BuildKit là builder hiện đại (mặc định từ Engine 23; **legacy builder đã deprecated từ v23.0**, còn hỗ trợ nhưng không nên dùng). Ba loại "cache":
1. **Layer cache** — layer trong image, key = lệnh + hash input.
2. **Cache mount** — `RUN --mount=type=cache,target=/root/.m2 mvn ...`: thư mục cache **nằm ngoài image**, dùng lại giữa các build, **không** đóng gói vào layer → build nhanh mà image vẫn sạch.
3. **Registry cache** — `--cache-to type=registry,ref=img:buildcache,mode=max` + `--cache-from` để chia cache giữa các job/máy CI.

**Secrets mount** — `RUN --mount=type=secret,id=npmrc ...`: file được mount tạm trong lúc build, **không** nằm trong layer, không có trong history. Ngoài ra `COPY --link` cho phép build các phần độc lập song song.

> 🎯 **Bẫy:** Đồng nhất "cache mount" với "layer cache" — khác nhau: cache mount nằm ngoài image, layer cache là layer của image (và **có thể chứa secret** nếu bạn copy credential vào đó).

> 🔍 **Câu hỏi tiếp theo:** Trong CI, bạn chọn `--cache-to type=gha` hay `type=registry` — trade-off gì, và vì sao cache multi-arch thường cần cache ref riêng cho từng platform?

---

**D13.** *Câu hỏi:* Làm sao chạy container **non-root**? `HEALTHCHECK` dùng để làm gì, ai thực sự restart container khi unhealthy? `STOPSIGNAL`?
→ **Đáp án:**
- **Non-root**: `USER 10001:10001` trong Dockerfile (đặt **sau** bước copy artifact để build vẫn cần quyền), hoặc `docker run --user 10001:10001`. Nhiều image chính thức đã có user non-root sẵn.
- **`HEALTHCHECK`**: câu lệnh probe (curl/wget/exec) để **monitor** biết app còn sống. Trong **Docker thuần**, container unhealthy **không tự restart** (chỉ Swarm/K8s dùng nó để điều phối) → app phải tự exit khi hỏng, còn lại `--restart=on-failure` lo phần còn lại.
- **`STOPSIGNAL`**: mặc định `SIGTERM`. App bắt SIGTERM → dừng nhận request mới, xử lý nốt request đang chạy, đóng connection (Spring: `server.shutdown=graceful`). Daemon chờ `--stop-timeout` (mặc định 10 giây) rồi **SIGKILL**.

> 🎯 **Bẫy:** Nói "HEALTHCHECK unhealthy thì Docker tự restart container" — sai với Docker thuần (đây là hành vi của Swarm/K8s). Hoặc nói "non-root thì không làm được gì với file" — mất khả năng bind port <1024 và ghi vào path không thuộc user.

> 🔍 **Câu hỏi tiếp theo:** Nếu app dùng `server.port=8080` và chạy non-root, còn nếu app cần bind 80 thì bạn làm gì? (`--cap-add NET_BIND_SERVICE` vs đổi cổng vs reverse proxy.)

---

**D14.** *Câu hỏi:* Làm sao xử lý **secret** (DB password, API key) đúng cách trong Docker?
→ **Đáp án:** Tuyệt đối **không bake** secret vào image (không `ENV`, không `ARG`, không `COPY .env`) — layer history giữ lại, ai có image là đọc được (`docker history`, `docker save`). Đúng cách:
- **Build time**: BuildKit secrets — `RUN --mount=type=secret,id=mvnrc mvn ...` (file tạm, không vào layer).
- **Runtime**: Compose `secrets:` (mount file từ host), Swarm secrets (mã hóa at-rest, hiện qua `/run/secrets/`), Kubernetes Secret + volume, hoặc Vault/Vault Agent inject.
- Secret mount dạng **file** (mode 0400) chứ không phải env var — env var lộ qua `docker inspect`, `/proc/<pid>/environ`, và log của orchestrator.

> 🎯 **Bẫy:** Nghĩ "chỉ cần `docker run -e DB_PASSWORD=...` là ổn, image không chứa secret" — secret không nằm trong image nhưng **hiện rõ trong `docker inspect`/`docker ps`**, và dễ lọt vào log CI.

> 🔍 **Câu hỏi tiếp theo:** Vì sao `ARG` bị cảnh báo "leaked secret" khi dùng trong `RUN`? Cơ chế phát hiện dựa trên giá trị trông giống secret là gì?

---

**D15.** *Câu hỏi:* Tối ưu image Java cho production — bạn làm gì, và đánh đổi nào?
→ **Đáp án:** Chọn base nhỏ và đúng (`eclipse-temurin:21-jre-*` hoặc `distroless`), **không** copy source/test/tool build vào image cuối, chạy non-root, `.dockerignore` gọn (`target/`, `.git/`, `.m2/`), dùng **multi-stage**, `docker image history <img>` để soi layer nào to. Đánh đổi: `alpine` dùng musl → một số native agent/thư viện Java (Netty, image processing) cần glibc → khi đó dùng base glibc hoặc `distroless`. Nhiều layer nhỏ tốt hơn 1 layer to (cache hit tốt, đổi 1 file chỉ invalidate 1 layer) — nhưng **không** cắt layer bằng `RUN rm` trong cùng lệnh vì file đã nằm trong layer cũ, layer cũ vẫn được cache và push.

> 🎯 **Bẫy:** "Cắt layer bằng `RUN apt-get clean` trong cùng lệnh làm image nhỏ lại" — sai, file đã được ghi vào layer trước đó nên vẫn chiếm chỗ.

> 🔍 **Câu hỏi tiếp theo:** Image của bạn nặng 1.2 GB dù đã multi-stage — bạn dùng `docker history` và các lệnh nào để tìm layer thừa?

---

## D4. Networking & Storage (D16–Q18)

**D16.** *Câu hỏi:* Các network mode của Docker? DNS nội bộ hoạt động thế nào? `-p` vs `-P`?
→ **Đáp án:**
- **bridge** (default): container có IP riêng trong bridge `docker0`, ra ngoài qua NAT. An toàn, phổ biến nhất.
- **host**: dùng chung network namespace với host → **không NAT**, port không cần publish, cô lập gần như không có (chỉ dùng cho hiệu năng/đo lường).
- **none**: chỉ có loopback.
- **overlay**: nhiều host (Swarm).
Trên **user-defined bridge network**, Docker chạy **embedded DNS** (`127.0.0.11`) → resolve được tên container/service nhau (trên default bridge cũ thì **không** được). `EXPOSE` không publish gì; `-p 8080:80` map cổng host→container; `-P` publish **mọi** cổng `EXPOSE` ra **cổng ngẫu nhiên** của host. IP container là **động** → tuyệt đối không hardcode IP, dùng DNS/tên service.

> 🎯 **Bẫy:** Nói "EXPOSE mở port" (sai) hoặc nói "-P map cổng giống nhau ra host" (sai — random host port). Hoặc nói "mọi container trên host đều gọi được nhau bằng tên" (chỉ đúng trong cùng user-defined network).

> 🔍 **Câu hỏi tiếp theo:** App Spring của bạn cần gọi service khác — DNS nội bộ có phân giải được, và điều gì xảy ra nếu service đó chưa sẵn sàng (retry, circuit breaker)?

---

**D17.** *Câu hỏi:* Phân biệt **volume**, **bind mount**, **tmpfs**. Khi nào dùng cái nào?
→ **Đáp án:**
- **Named volume**: Docker quản lý trên host (`/var/lib/docker/volumes`), **portable**, tách khỏi vòng đời container (`docker volume rm` mới xoá). → **Dữ liệu DB, cache, upload**.
- **Bind mount**: map **đường dẫn trên host** → app tự quản lý data, dễ xem/sửa từ host, phù hợp dev (mount source code) và mount config/log. **Không portable**, quyền phụ thuộc host; trên SELinux cần `:z`/`:Z`.
- **tmpfs**: trong **RAM**, nhanh nhất, **mất khi container dừng** → `/tmp`, cache tạm, socket.
Volume **không** nằm trong image layer → xoá container không mất data (trừ anonymous volume không dùng `--rm`). `docker volume ls` / `docker volume inspect` để quản lý.

> 🎯 **Bẫy:** Nói "volume nằm trong image layer" (sai) hoặc "bind mount và volume là một" (sai — khác ở ai quản lý vị trí lưu).

> 🔍 **Câu hỏi tiếp theo:** Backup Postgres chạy trong named volume — bạn backup thế nào (dump, hay snapshot thư mục volume)? Vì sao `docker cp` ra ngoài không thay thế được `pg_dump`?

---

**D18.** *Câu hỏi:* Khi nào nên tách thành nhiều container? Chi phí vận hành là gì?
→ **Đáp án:** Nguyên tắc "một container = một process" (12-factor). Tách theo **vòng đời** và **tần lệc scale**: app, Postgres, Redis, reverse proxy, log shipper (sidecar). Nhiều container = hệ thống phân tán thu nhỏ → phải trả giá: network + DNS nội bộ, healthcheck + thứ tự khởi động, resource limit, restart policy, secret management, và việc debug phân tán. Dùng `docker compose` để gom lại: `docker compose up -d`, `docker compose ps`, `docker compose logs -f app`.

> 🎯 **Bẫy:** Nói "gom nhiều service vào 1 image để đỡ phải orchestrate" — sai, đánh đổi mất khả năng scale độc lập và cách ly lỗi.

> 🔍 **Câu hỏi tiếp theo:** Bạn có 3 service: app, db, mailhog. `docker compose up` thì app start trước khi db sẵn sàng — sửa thế nào mà không rơi vào vòng lặp retry vô hạn?

---

## D5. Vận hành: resource, security, debug (D19–Q22)

**D19.** *Câu hỏi:* Giới hạn tài nguyên cho container: `--memory`, `--cpus`, `--memory-swap`, `--oom-kill-disable` — khác nhau thế nào?
→ **Đáp án:**
- `-m/--memory`: **hard limit** (cgroup memory.max) → vượt là bị **OOM kill**.
- `--memory-reservation`: **soft limit** (memory.low) → gợi ý cho scheduler, không kill.
- `--cpus`: **quota** (CFS quota) — ví dụ `--cpus=0.5` = được dùng tối đa 50% 1 core.
- `--cpu-shares`: **relative weight** (mềm) — chỉ ảnh hưởng khi host đang tranh chấp; container không dùng hết CPU thì share dư không "mượn" được.
- `--memory-swap`: **tổng** memory+swap. Bằng đúng `--memory` → **không cho swap**; `-1` → swap không giới hạn.
- `--pids-limit`: chống fork bomb.
- `--oom-kill-disable`: **chỉ dùng để debug**, không dùng production (tránh OOM của chính host).
Theo dõi bằng `docker stats` (real-time) và `docker stats --no-stream`.

> 🎯 **Bẫy:** Đồng nhất `--cpus` với `--cpu-shares` (quota vs weight — hoàn toàn khác cơ chế), hoặc nói "set `--memory` rồi container không bao giờ bị OOM kill" (sai — đó chính là hậu quả của limit).

> 🔍 **Câu hỏi tiếp theo:** JVM container — heap có nên đặt cứng bằng `-Xmx` không, và điều gì xảy ra nếu để JVM tự tính % trong container?

---

**D20.** *Câu hỏi:* `docker stop` vs `docker kill`? Restart policy? Exit code của container nói được gì?
→ **Đáp án:**
- `docker stop` → gửi **SIGTERM**, chờ tối đa `--stop-timeout` (mặc định **10 giây**), rồi **SIGKILL**.
- `docker kill` → **SIGKILL** ngay lập tức, không grace period.
- **Restart policy**: `no` (mặc định), `on-failure[:N]`, `unless-stopped` (không restart nếu đã stop thủ công), `always` (restart cả khi daemon restart — lưu ý trừ khi đã stop thủ công).
- **Exit code**: `0` = thoát bình thường; **`137` = bị SIGKILL** (OOM **hoặc** bị kill thủ công); **`143` = SIGTERM**; `1` = app lỗi. Xem: `docker inspect -f '{{.State.ExitCode}}' <c>`, thêm `{{.State.OOMKilled}}`, `{{.State.Error}}`, `{{.State.FinishedAt}}`.

> 🎯 **Bẫy:** Nói "`docker stop` = kill container" (sai — stop có grace) hoặc "exit 137 chắc chắn là OOM" (sai — còn có thể do `docker kill` hoặc host OOM; phải xem `.State.OOMKilled`).

> 🔍 **Câu hỏi tiếp theo:** App của bạn bị `docker stop` nhưng dữ liệu ghi dở — bạn sẽ kiểm tra những gì (graceful shutdown, signal forward, exit code, log)?

---

**D21.** *Câu hỏi:* Container có an toàn hơn host không? Nói về **capabilities**, **no-new-privileges**, **seccomp**, **AppArmor/SELinux**, **user namespace**, **read-only rootfs**, và rủi ro khi mount `docker.sock`.
→ **Đáp án:** "Container = root trên host" là **nói quá nhưng không vô lý**: mặc định container chạy **UID 0** với một tập capability mặc định đã bị cắt bớt. Các lớp phòng thủ:
- `--cap-drop ALL` + `--cap-add NET_BIND_SERVICE` (chỉ thêm đúng cái cần).
- `--security-opt no-new-privileges` → chặn escalation qua setuid binary.
- **seccomp**: profile mặc định chặn ~40 syscall rủi ro (`ptrace`, `mount`, `kexec`...).
- **AppArmor** (`docker-default` trên Ubuntu) và **SELinux** label (RHEL) — cô lập ở tầng MAC.
- **User namespace remap** (`--userns-remap`): container thấy UID khác 0 → root trong container ≠ root trên host.
- `--read-only` rootfs + `--tmpfs /tmp`: container không ghi được vào filesystem của nó.
- **`docker.sock`**: mount socket vào container ≈ **root-equivalent trên host** (đặc quyền tuyệt đối). Chỉ dùng cho CI runner tự quản lý, hoặc thay bằng proxy API giới hạn. Engine 29.10+ có `--use-api-socket` (API 1.56+) để bind socket **kèm auth** — cần verify theo version bạn dùng.

> 🎯 **Bẫy:** Nói "container mặc định không có quyền gì" (sai — vẫn root + capability mặc định) hoặc "mount docker.sock chỉ để xem log là an toàn" (sai — socket = toàn quyền).

> 🔍 **Câu hỏi tiếp theo:** Ứng dụng Spring Boot của bạn cần ghi file tạm và đọc config — bạn set `--read-only` + `--tmpfs` + `--cap-drop ALL` như thế nào, và còn lỗi nào không giải quyết được?

---

**D22.** *Câu hỏi:* Debug một container: bạn dùng những lệnh nào? Nếu image **không có shell** thì làm sao vào trong?
→ **Đáp án:** Bộ lệnh "phải thuộc":
`docker logs -f --tail=100 <c>` (log stdout/stderr của container),
`docker exec -it <c> sh` (shell trong container đang chạy),
`docker inspect <c>` (+ `--format '{{.State.Status}}' '{{.State.ExitCode}}' '{{.State.Health.Status}}' '{{json .Config.Env}}'`),
`docker stats` (CPU/RAM/net), `docker system df` (chiếm bao nhiêu disk: images/containers/volumes/build cache),
`docker events` (stream sự kiện), `docker diff <c>` (file nào đã đổi trong writable layer), `docker top`, `docker port`, `docker cp`.
**Image không có shell** (distroless, scratch): `docker exec` sẽ fail → dùng `docker run --rm -it --entrypoint sh <image>` (dùng image có shell), hoặc `docker cp` file ra ngoài, hoặc debug từ **sidecar** dùng chung network namespace (`--pid=host --network=container:<c>`). Ngoài ra `docker run --rm -it <c> sh` bị override bởi `ENTRYPOINT` → phải dùng `--entrypoint`.

> 🎯 **Bẫy:** Nói "`docker logs` xem được log của container đã bị xoá" (sai — xoá là mất log, trừ khi driver đẩy ra ngoài) hoặc quên `--entrypoint` khi image có ENTRYPOINT cố định.

> 🔍 **Câu hỏi tiếp theo:** App log ra 2 triệu dòng/ngày — bạn cấu hình log driver gì để không đầy disk, và `--log-opt` nào liên quan?

---

## D6. Docker Compose (D23–Q24)

**D23.** *Câu hỏi:* Compose v1 vs v2/v5 khác nhau gì? `depends_on` có nghĩa là "chờ service kia sẵn sàng" không?
→ **Đáp án:**
- **v1** (`docker-compose`, gạch nối, Python) **deprecated 07/2023**, không còn bảo trì; đã bị gỡ khỏi GitHub-hosted runners từ 04/2024.
- Bản mới là **CLI plugin** gọi bằng `docker compose` (**có khoảng trắng**), viết bằng Go. Dòng **v5** (ra **12/2025**) về chức năng giống v2, bổ sung Go SDK; bản mới nhất 11/2026 là **v5.8.1**. (Bản v5 cũng có binary standalone `docker-compose` viết bằng Go → nhớ phân biệt bằng `docker compose version` vs `docker-compose version`.)
- Không cần khai báo `version:` trong file nữa (đã obsolete).
- **`depends_on` chỉ là thứ tự khởi động**, KHÔNG phải "đợi healthy". Muốn chờ thật thì dùng **healthcheck + condition**:
```yaml
services:
  db:
    image: postgres:18
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      timeout: 3s
      retries: 10
  app:
    build: .
    depends_on:
      db:
        condition: service_healthy   # hoặc: service_started / service_completed_successfully
```
- `docker compose up --wait` (kèm `--wait-timeout`) chờ tới khi các service **running|healthy** rồi mới trả về.

> 🎯 **Bẫy:** Nói "`depends_on` đảm bảo DB sẵn sàng trước khi app start" — sai, chỉ là thứ tự start; app sẽ crash nếu DB chưa sẵn sàng.

> 🔍 **Câu hỏi tiếp theo:** Nếu DB không có healthcheck (ví dụ service bên ngoài), bạn dùng gì thay cho `condition: service_healthy`?

---

**D24.** *Câu hỏi:* Các tính năng nâng cao của Compose: `profiles`, `secrets`, `configs`, named volume vs bind, `x-` extension, `env_file` vs `environment`, `develop.watch`.
→ **Đáp án:**
- **`profiles`**: gom service vào nhóm, chỉ chạy khi bật profile (`--profile debug`); rất hữu ích để có "bộ debug" mà không ảnh hưởng môi trường chính.
- **`secrets` / `configs`**: mount file từ host vào container (đọc ở `/run/secrets/<name>`). **Lưu ý**: secret của Compose ở local chỉ là file mount, **không mã hóa at-rest** (khác Swarm secrets).
- **Named volume vs bind**: volume cho dữ liệu bền, bind cho code/config khi dev.
- **`x-` extension**: khối YAML tái sử dụng + anchors (`x-common: &common` → `<<: *common`), giữ file gọn và tránh lặp.
- **`env_file` vs `environment`**: `env_file` đọc file `.env`/`.env.prod` (biến môi trường, **không** có interpolation); `environment` là map khai báo trong YAML (có interpolation `${VAR}`).
- **`develop.watch`**: watch source code → sync/restart container khi file đổi (dev loop), dùng `docker compose watch`.
- Kiểm tra file: `docker compose config` (resolve + validate).

> 🎯 **Bẫy:** Nói "Compose secrets được mã hóa at-rest như Swarm" (sai) hoặc nói "`env_file` hỗ trợ biến `${VAR}` bên trong" (sai — interpolation là của `environment`).

> 🔍 **Câu hỏi tiếp theo:** Cùng một `docker-compose.yml` dùng cho dev và prod — bạn tách bằng file override (`-f base.yml -f prod.yml`) hay bằng `profiles`/biến môi trường, và mỗi cách đánh đổi gì?

---

## D7. Anti-pattern & Docker trong CI/CD (D25)

**D25.** *Câu hỏi (tình huống):* Bạn được giao thiết kế pipeline build & deploy Docker image cho dự án Java Spring Boot (deploy lên K8s + 1 cụm Docker Compose). Bạn làm gì, và những anti-pattern nào bạn loại bỏ?
→ **Đáp án:**

```
  git push
     │
     ▼
  CI (buildx, multi-arch, cache)   ──► scan: Trivy / Grype  ──► SBOM: syft / --sbom=true
     │                                                              │
     │                                                              ▼
     │                                                      sign: cosign sign --key cosign.key
     ▼                                                              │
  push image: ghcr.io/org/app:<git-sha>  (+ tag :latest để đọc)   verify: cosign verify
     │
     ▼
  deploy theo DIGEST (app@sha256:...)  ──► rollout ──► verify (probe + log)
```

- **Build once, promote theo digest**: build **một lần**, đẩy lên registry, mọi môi trường (staging → prod) **deploy đúng image đó** theo `digest`, không build lại ở từng stage. Đây là điểm cốt lõi: "cùng artifact đã test" mới là thứ được promote.
- **Multi-arch**: `docker buildx build --platform linux/amd64,linux/arm64 --push` (native runner theo matrix nhanh hơn QEMU), cache `--cache-to type=gha` hoặc `type=registry,mode=max`.
- **Quét & ký**: Trivy/Grype quét image → fail pipeline nếu có CVE mức nghiêm trọng; `cosign sign` + `cosign verify` ở môi trường deploy để chỉ nhận image đã ký; sinh **SBOM** (`syft` / `--sbom=true`) để truy vết nhanh khi có sự cố.
- **Tag**: `latest` chỉ để người đọc dễ, **deploy luôn theo digest**; tag theo git SHA để truy vết.

**Anti-pattern phải loại bỏ (checklist):**
1. **Bake secret** vào image (`ENV`/`ARG`/`COPY .env`) → dùng BuildKit secrets + runtime secrets.
2. **Dùng tag `latest`** ở production → không tái lập được, không rollback chính xác.
3. **Chạy root** → thêm `USER`.
4. **Image to** (JDK + Maven + source) → multi-stage + JRE/distroless.
5. **Không có healthcheck** → thêm `HEALTHCHECK`, và app phải **tự exit** khi hỏng (Docker thuần không tự restart).
6. **Mount `docker.sock`** vào container → tương đương root trên host.
7. **Đặt state của DB trong image layer** → data phải nằm ở volume, và image phải **immutable**.
8. **Không có `.dockerignore`** → build chậm, `.git`/`.m2` lọt vào image.
9. **Dùng `docker-compose` v1** → EOL, khác hành vi với `docker compose` hiện đại.
10. **Chạy `--privileged`** để "cho dễ" → mất toàn bộ lớp cô lập.
11. **Cài dependency trong `RUN` không pin version** → build không tái lập.

> 🎯 **Bẫy:** Trả lời "build image rồi push lên Docker Hub, deploy bằng `latest`" — đúng ở mức sơ cấp nhưng thiếu **digest pinning**, **multi-arch**, **scan**, **sign** — đây là những gì phân biệt ứng viên mid với junior. Ngược lại, trả lời đầy đủ cả 5 bước pipeline nhưng không nói được **vì sao deploy theo digest** thì vẫn chưa đạt.

> 🔍 **Câu hỏi tiếp theo:** Nếu bạn phải rollback prod trong 5 phút vì image vừa deploy có bug, quy trình của bạn là gì — và điều gì cho phép bạn làm nhanh như vậy?

---

## D8. Bảng: "câu hỏi nào hỏi khi nào" (triage 2 phút)

> Dùng bảng này để cắt/ghép phỏng vấn 2 giờ. **P1 = bắt buộc**, **P2 = nếu còn thời gian hoặc ứng viên trả lời tốt**, **P3 = dành cho ứng viên mạnh / vòng 2**.

| # | Nội dung | Hỏi khi nào | Mức | Dấu hiệu ứng viên "biết" |
|---|---|---|---|---|
| D1 | Container vs VM, namespaces + cgroups | Mở đầu, luôn | P1 | Nói đúng cơ chế cô lập, không nói "không có OS" |
| D2 | CLI / daemon / containerd / runc / moby | Sau D1, hỏi sâu kiến trúc | P1 | Vẽ được chuỗi gọi, phân biệt được containerd vs runc |
| D3 | Registry & pull flow | Khi role có CI/CD / registry | P2 | Nói được manifest, layer, lazy pull |
| D4 | Content-addressable, tag vs digest | Khi role có production/registry | P1 | Nói tag mutable, pin digest, giải thích lý do |
| D5 | Layer, overlayfs, whiteout, COW | Khi role sâu về storage | P2 | Vẽ được upper/lower/merged, hiểu whiteout |
| D6 | Build cache + `.dockerignore` | Khi role có build/CI | P1 | Biết cache key theo content, biết tách pom.xml/src |
| D7 | Multi-stage build | Khi role có build/CI | P1 | Nêu đúng mục đích (tách build-time khỏi runtime) |
| D8 | ENV vs ARG, secret trong image | Khi role có production | P1 | Biết ENV lưu trong image config, ARG thì không |
| D9 | ENTRYPOINT vs CMD, signal | Khi role có Java app | P1 | Biết exec form + `--init`, biết override `--entrypoint` |
| D10 | EXPOSE/VOLUME/WORKDIR/COPY vs ADD | Khi role có Dockerfile | P1 | Nói EXPOSE không publish, RUN cd ≠ WORKDIR |
| D11 | Multi-arch, manifest list, `--platform` | Khi deploy ARM hoặc multi-arch | P2 | Phân biệt `docker build` vs `buildx`, biết driver `docker` không push multi-arch |
| D12 | BuildKit, cache mount, secrets mount | Khi role có CI/CD | P2 | Biết cache mount nằm ngoài image, secret mount không vào layer |
| D13 | Non-root, HEALTHCHECK, STOPSIGNAL | Khi role có production | P1 | Biết healthcheck không tự restart, biết SIGTERM → SIGKILL |
| D14 | Secret management | Khi role có production | P1 | Loại được ARG/ENV, biết Compose/Swarm/K8s secret |
| D15 | Tối ưu image Java | Khi role có build | P2 | Biết multi-stage + JRE + user + `.dockerignore`, hiểu đánh đổi musl |
| D16 | Network mode, DNS nội bộ, `-p` vs `-P` | Khi role có networking | P1 | Nói embedded DNS chỉ trong user-defined network, IP động |
| D17 | Volume vs bind vs tmpfs | Khi role có DB/state | P1 | Biết volume ngoài image layer, chọn đúng theo use case |
| D18 | Khi nào tách container, chi phí vận hành | Khi role có kiến trúc hệ thống | P2 | Nói "một container = một process", nêu chi phí phân tán |
| D19 | Resource limits, OOM, cpu quota vs shares | Khi role có production/scale | P1 | Phân biệt quota vs weight, biết `--memory-swap` = tổng |
| D20 | stop vs kill, restart policy, exit code | Khi role có production | P1 | Nói 137/143 và đọc `.State.OOMKilled` |
| D21 | Security: cap, seccomp, AppArmor, docker.sock | Khi role có security/production | P1 | Nói docker.sock = root-equivalent, biết `no-new-privileges` |
| D22 | Debug: logs/exec/inspect/stats/diff | Khi role có on-call | P1 | Biết `--entrypoint sh` cho image không shell, biết `docker diff` |
| D23 | Compose v1 vs v2/v5, `depends_on` vs health | Khi role dùng Compose | P1 | Nói `depends_on` **không** chờ healthy, biết `service_healthy` |
| D24 | Compose: profiles, secrets, x-, env_file | Khi role dùng Compose nâng cao | P2 | Biết secret local không mã hóa, phân biệt env_file/environment |
| D25 | Pipeline build→scan→sign→promote + anti-pattern | **Câu hỏi tổng kết** (10–15 phút cuối) | P1 | Nói được build-once-promote-theo-digest, scan, cosign, SBOM |

**Gợi ý chia thời gian cho vòng 2 giờ:**
- **0–10'** — D1, D2 (định hình mức hiểu cơ bản)
- **10–30'** — 3 câu bất kỳ trong {D4, D6, D7, D9, D16, D17, D19, D20, D22, D23} theo JD
- **30–55'** — 2 câu "bẫy" ở D9 (Docker) và 1 câu tình huống dài (D25 nếu role có CI/CD)
- **55–80'** — phần "system design" (đã nằm ở file khác) — chuyển từ Docker sang K8s/Kafka
- **80–100'** — 2 câu còn lại theo điểm yếu vừa phát hiện + câu hỏi ngược lại

---

## D9. 5 câu hỏi bẫy — trả lời sai sẽ lộ

### BẪY 1 — "Image là read-only thì container ghi file vào đâu? Nếu tôi sửa file trong container thì image có đổi không?"
- ❌ **Sai thường gặp:** "Container dùng chung layer với image nên sửa file là sửa image" / "Container copy toàn bộ image ra chỗ khác rồi sửa" (không — copy là lazy, chỉ copy-on-write).
- ✅ **Đúng:** Container có **writable layer riêng** ở trên các layer read-only của image (overlayfs: `upperdir` vs `lowerdir`). Ghi file → **copy-up** lên upper. Xoá file → tạo **whiteout** `.wh.<name>` để che file ở lower. **Image không đổi**; chỉ khi `docker commit` thì diff upper mới được đóng gói thành image mới.
- 🔎 **Dấu hiệu hiểu thật:** nhắc `docker commit` và nhớ rằng commit cũng **bakes** mọi thứ (kể cả secret tạm) vào image — nên commit trong CI là anti-pattern.

### BẪY 2 — "`depends_on` trong Docker Compose nghĩa là gì?"
- ❌ **Sai thường gặp:** "Nghĩa là Compose sẽ chờ service kia **sẵn sàng** rồi mới start service này" — **sai**. `depends_on` (dạng list hoặc short syntax) chỉ quy định **thứ tự khởi động**: service B được start *sau* khi service A đã start. A có healthy hay không, Compose **không quan tâm**.
- ✅ **Đúng:** Muốn chờ **sẵn sàng thật**, phải khai báo `healthcheck` cho service A rồi dùng long syntax `depends_on: {db: {condition: service_healthy}}` (hoặc `service_completed_successfully` cho job/migration). Ngoài ra `docker compose up --wait` chờ tới khi mọi service **running|healthy**.
- 🔎 **Dấu hiệu hiểu thập:** biết thêm rằng `restart: on-failure` + retry trong app vẫn cần, vì `service_healthy` chỉ giải quyết lúc **start**, không giải quyết việc DB chết giữa chừng.

### BẪY 3 — "`EXPOSE 8080` trong Dockerfile rồi `docker run -p 8080:8080` — hai cái này giống nhau đúng không?"
- ❌ **Sai thường gặp:** "Giống nhau, `EXPOSE` mở port" / "Bỏ `EXPOSE` thì `-p` không hoạt động".
- ✅ **Đúng:** `EXPOSE` **chỉ là metadata/documentation** ghi trong image config (xem được qua `docker inspect`) — **không** publish port ra host, không mở gì. `-p 8080:8080` mới thực sự tạo rule DNAT/nftables trên host. `-P` (viết hoa) publish **mọi** cổng `EXPOSE` ra **cổng host ngẫu nhiên** (xem bằng `docker port`). Bỏ `EXPOSE` không làm hỏng `-p` (vì `-p` tự chỉ định cổng), nhưng làm mất tài liệu hóa và ảnh hưởng `-P`.
- 🔎 **Dấu hiệu hiểu thập:** phân biệt được **`EXPOSE` (doc) vs `-p` (publish) vs `-P` (publish-all random)** và biết container trong user-defined network gọi nhau **không cần** publish port.

### BẪY 4 — "Ứng dụng của tôi cần đọc DB password. Tôi truyền bằng `docker run -e DB_PASSWORD=xxx` hoặc đặt `ENV` trong Dockerfile — có an toàn không?"
- ❌ **Sai thường gặp:** "Không sao, secret chỉ nằm ở runtime chứ không nằm trong image" (ENV thì **có** nằm trong image) / "đặt trong `.env` file rồi `COPY` vào image là ổn" (sai — layer history lưu lại).
- ✅ **Đúng:** `ENV` trong Dockerfile → ghi vào **image config** → ai có image là đọc được (`docker history`, `docker save`, `docker image inspect`). `docker run -e ...` không nằm trong image nhưng **hiện rõ trong `docker inspect`/`docker ps`** và dễ lọt vào log CI. Cách đúng: **BuildKit secrets mount** lúc build (`--mount=type=secret`), runtime dùng **file secret** (Compose `secrets`, Swarm/K8s Secret, Vault) — mount dạng file 0400 ở `/run/secrets/`, **không** phải env var.
- 🔎 **Dấu hiệu hiểu thập:** nhắc được `ARG` cũng có thể lộ giá trị qua `docker history` khi dùng trong `RUN`, và nhắc secret mount file bị xoá sau khi build xong.

### BẪY 5 — "Container của tôi bị OOM / bị kill. `docker stop` và `docker kill` khác nhau thế nào, exit code nghĩa là gì?"
- ❌ **Sai thường gặp:** "stop và kill giống nhau" / "exit 137 chắc chắn là OOM" / "dùng `--oom-kill-disable` để cho app không bị giết là cách sửa".
- ✅ **Đúng:** `docker stop` gửi **SIGTERM**, chờ tối đa `--stop-timeout` (mặc định **10 giây**), rồi mới **SIGKILL**. `docker kill` gửi **SIGKILL** ngay, không grace period → app không kịp flush, dễ mất dữ liệu. Exit code: **0** = bình thường, **137** = bị SIGKILL (OOM **hoặc** bị kill thủ công — phải kiểm tra `.State.OOMKilled`), **143** = SIGTERM. Xác nhận bằng `docker inspect -f '{{.State.OOMKilled}} {{.State.ExitCode}}' <c>`. `--oom-kill-disable` chỉ dùng để debug: nếu không giới hạn `--memory`, container sẽ kéo OOM của **cả host**.
- 🔎 **Dấu hiệu hiểu thập:** nói rõ nguyên nhân gốc nằm ở **giới hạn quá thấp so với nhu cầu thật** (JVM heap + native/metaspace + buffer), và biết app phải **bắt SIGTERM** (exec form + graceful shutdown) chứ không chỉ đợi SIGKILL.

---

## Phụ lục — Lệnh nhớ nhanh (không hỏi, dùng để tự ôn)

| Mục đích | Lệnh |
|---|---|
| Xem phiên bản | `docker version`, `docker compose version`, `docker buildx version` |
| Xem image/layer | `docker images`, `docker history <img>`, `docker image inspect <img>` |
| Xem container | `docker ps -a`, `docker inspect <c>`, `docker stats --no-stream` |
| Debug | `docker logs -f --tail=100 <c>`, `docker exec -it <c> sh`, `docker diff <c>` |
| Vào image không có shell | `docker run --rm -it --entrypoint sh <img>` |
| Disk | `docker system df`, `docker system prune`, `docker builder prune` |
| Sự kiện | `docker events` |
| Vào shell của container đang chạy | `docker exec -it <c> bash` |
| Build multi-arch | `docker buildx build --platform linux/amd64,linux/arm64 -t <reg>/<img>:<tag> --push .` |
| Build cache ra registry | `--cache-to type=registry,ref=<reg>/<img>:buildcache,mode=max --cache-from type=registry,ref=<reg>/<img>:buildcache` |
| Secret lúc build | `RUN --mount=type=secret,id=mvnrc ...` |
| Cache mount | `RUN --mount=type=cache,target=/root/.m2 mvn -B dependency:go-offline` |
| Quét image | `trivy image <img>` |
| Ký / kiểm tra | `cosign sign <img>@<digest>`, `cosign verify <img>@<digest>` |
| Sinh SBOM | `syft <img>` hoặc `docker buildx build --sbom=true` |

> **Lưu ý cuối:** mọi flag trong bảng trên đã được đối chiếu với docs chính thức (`docs.docker.com/reference/cli/...`). Nếu version của bạn khác, hãy chạy `docker <cmd> --help` để xác nhận — đặc biệt là các flag mới (`--use-api-socket`, `jobs` extension của Engine 29.10) và các option đang deprecated (`--time` của `docker stop`/`restart` đã deprecated từ v28.0; cgroup v1 support deprecated từ v29.0).

---

# PHẦN 2 — KUBERNETES (50 câu)

> **Ngữ cảnh:** phỏng vấn 2 giờ — Middle Java backend. Kubernetes chiếm phần lớn thời gian hỏi.
> **Bối cảnh phiên bản (đã verify 30/11/2026):** Kubernetes mới nhất là **v1.37.3** (đóng gói 25/11/2026); minor **1.37 "Garhwal"** phát hành 26/08/2026; 1.37.2 (28/10/2026), 1.36.7 và 1.35.11 (25/11/2026). Ba minor đang được hỗ trợ: **1.35 / 1.36 / 1.37**. Minor **1.38** dự kiến 16/12/2026 (đã có beta.0 từ 06/11/2026).
> **Nguyên tắc trả lời:** hiểu bản chất (control plane vs worker, desired vs actual, reconcile loop) → hiểu cơ chế → biết giá trị mặc định → biết cách debug. Không nói "Kubernetes magic".

---

## K1. Control plane & kiến trúc (K1–K6)

**K1.** *Kubernetes là gì? Control plane và worker node gồm những thành phần nào?*
→ **Đáp án:** Kubernetes là **orchestrator** — điều phối vòng đời (lifecycle) của workload dựa trên **desired state** khai báo. Tách làm 2 phần:

```
┌──────────────────────── CONTROL PLANE (cluster-level, quản lý "trạng thái") ───────────────────────┐
│                                                                                                  │
│  kubectl / client SDK                ← chỉ là CLIENT, gọi REST API qua HTTPS                    │
│        │                                                                                         │
│        ▼                                                                                         │
│  ┌──────────────────────┐                                                                       │
│  │  kube-apiserver      │  ← "front door" DUY NHẤT. Mọi read/write đi qua đây.                │
│  │  (REST + authn/authz │     Xử lý: xác thực (TLS/SAToken/OIDC) → RBAC → admission → validate  │
│  │   + admission +      │     → ghi vào etcd → watch/broadcast cho các thành phần khác          │
│  │   audit)             │                                                                       │
│  └──────────┬───────────┘                                                                       │
│             │ ghi/đọc                                                                             │
│             ▼                                                                                     │
│  ┌──────────────────────┐   ┌──────────────────────┐   ┌──────────────────────────┐             │
│  │  etcd                │   │  kube-scheduler      │   │  kube-controller-manager │             │
│  │  (nguồn sự thật)     │   │  (chọn NODE cho Pod) │   │  (Deployment→RS, PVC    │             │
│  │  Raft, port 2379     │   │  GHI BINDING vào Pod │   │   binding, HPA, PDB, …)  │             │
│  └──────────────────────┘   └──────────────────────┘   └──────────────────────────┘             │
│                                                                                                  │
│  Cloud-controller-manager (chạy ngoài/kếp KCM ở cloud) — điều khiển LoadBalancer, node, route     │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              │  watch Pod (chỉ đọc Pod qua API server)
                                              ▼
┌──────────────────────── WORKER NODE (chạy workload thật) ────────────────────────────────────────┐
│  ┌────────────┐  ┌───────────────┐  ┌────────────┐   ┌────────────────────────────────────────┐ │
│  │ kubelet    │  │ kube-proxy    │  │ container  │   │ Pod:  ┌──────────┐ ┌──────────┐         │ │
│  │ (agent)    │  │ (iptables/    │  │ runtime    │   │       │ app      │ │ sidecar  │         │ │
│  │ • tạo Pod │  │  IPVS/nftables│  │ (containerd)│  │       │ container│ │ container│         │ │
│  │ • theo dõi│  │  → NAT traffic │  │             │   │       └──────────┘ └──────────┘         │ │
│  │ • báo cáo │  │  Service→Pod   │  │             │   └────────────────────────────────────────┘ │
│  └─────┬──────┘  └───────────────┘  └────────────┘                                             │
│        └─► CRI ─► containerd / CRI-O / containerd + runc (runc = OCI runtime, tạo namespace)     │
│  CNI plugin (Calico/Cilium/Flannel) — cấu hình mạng cho Pod                                    │
│  CSI driver — gắn volume từ cloud (EBS, GCE PD, Azure Disk)                                    │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

> 🎯 **Bẫy:** Nhiều ứng viên nói "kube-scheduler tạo Pod" hoặc "controller tạo container" — sai. **Scheduler chỉ GHI BINDING `spec.nodeName` vào một Pod object đã tồn tại**; **kubelet mới tạo container**. Tương tự, **kube-apiserver không chạy workload**; nó chỉ là API server + điểm kiểm soát duy nhất.

> 🔍 **Câu hỏi tiếp theo:** Vì sao mọi thay đổi phải đi qua `kube-apiserver` thay vì các thành phần tự ghi vào etcd?

---

**K2.** *etcd là gì và tại sao được coi là "nguồn sự thật" duy nhất? Mất etcd thì sao?*
→ **Đáp án:** `etcd` là kho lưu trữ **distributed key-value** có tính nhất quán mạnh (Raft consensus), lưu **toàn bộ trạng thái cluster** dưới dạng object Kubernetes (JSON/protobuf) — mọi resource, không chỉ Pod. Đây là **desired/actual state duy nhất được persist**; các thành phần khác (scheduler, controller-manager, kubelet) đều **stateless**, chỉ **watch** etcd qua API server rồi **cache** trong bộ nhớ → có thể restart bất kỳ lúc nào mà không mất state. etcd **không** được expose ra ngoài cluster (chỉ trong control plane network), port mặc định `2379` (client) / `2380` (peer).
**Mất etcd:** workload đang chạy **không chết ngay** (kubelet vẫn giữ container), nhưng cluster **mất khả năng quản lý**: không tạo/scale/update/delete được gì; HPA/controller dừng; kubelet heartbeat đến API server fail → node chuyển `NotReady` sau ~40s (node-monitor-grace-period mặc định 40s); Pod bị `Evicted`/restart không được điều phối. **Khôi phục = restore etcd snapshot** (dùng `etcdctl snapshot restore`).
Quy mô: etcd chạy **3 node** (odd number) trên 3 failure domain khác nhau. etcd là **single point of failure nếu chạy 1 node** → dùng managed control plane (EKS/GKE/AKS) hoặc stacked etcd 3 node.

> 🎯 **Bẫy:** Nói "etcd chứa Pod" là thiếu — etcd chứa **mọi resource**, và nó chỉ chứa **spec + status**, **không chứa image hay dữ liệu runtime**. Nói "mất etcd thì mất hết Pod" là sai — Pod vẫn chạy, chỉ là cluster mất quyền điều phối.

> 🔍 **Câu hỏi tiếp theo:** Vì sao `kube-apiserver` không ghi trực tiếp vào etcd mà phải qua cơ chế riêng?

---

**K3.** *`kube-apiserver` là "front door duy nhất". Mọi thay đổi đi qua nó mang lại lợi ích gì?*
→ **Đáp án:** Mọi request (từ `kubectl`, controller, kubelet, webhook) đều đi qua API server → một chỗ duy nhất thực thi **pipeline bảo mật**:

```
kubectl POST /api/v1/namespaces/prod/deployments
        │
        ▼
┌──────────────── kube-apiserver ─────────────────────────────────────────────┐
│  1. Authentication  → xác thực: client cert / bearer token (SA) / OIDC       │
│  2. Authorization   → RBAC: user/group/subject này có verb nào trên        │
│                       resource nào trong namespace nào?                      │
│  3. Admission       → MutatingWebhook (sửa object) rồi ValidatingWebhook    │
│                       (chặn object). PSA, Gatekeeper, Kyverno ở đây.        │
│  4. Validation      → schema validation, defaulting, quota (ResourceQuota, │
│                       LimitRange)                                            │
│  5. Persist         → ghi vào etcd (với optimistic concurrency, rv)        │
│  6. Audit           → ghi AuditLog (ai, làm gì, khi nào)                    │
│  7. Watch/Broadcast → notify các controller đang watch loại resource đó     │
└─────────────────────────────────────────────────────────────────────────────┘
        │
        ▼
   etcd (source of truth)
```

Lợi ích: **một điểm kiểm soát duy nhất** → RBAC không thể bị bypass; **audit đầy đủ** (ai đổi gì, lúc nào); **admission/policy tập trung**; **consistency**: mọi client nhìn thấy cùng một state; **không thể ghi vào etcd trực tiếp** (etcd không authn phía client mặc định, chỉ tin API server).

> 🎯 **Bẫy:** Nói "RBAC ở kubelet" hoặc "NetworkPolicy ở scheduler" — sai. **RBAC nằm ở API server**; NetworkPolicy **không** được K8s core enforce, mà do **CNI plugin** thực thi (thường là Calico/Cilium).

> 🔍 **Câu hỏi tiếp theo:** `kubectl` có kết nối trực tiếp vào etcd được không?

---

**K4.** *Phân biệt rõ vai trò: `kubectl`, `kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, `kubelet`, `kube-proxy`.*
→ **Đáp án:** (bảng cốt lõi — dùng để trả lời nhanh)

| Thành phần | Chạy ở đâu | Nhiệm vụ | Ghi vào etcd? |
|---|---|---|---|
| `kubectl` | máy client | **Chỉ là client CLI**, gửi REST/HTTPS tới API server | Không (nó chỉ POST/PUT/PATCH) |
| `kube-apiserver` | control plane | **API front door**: authn → authz (RBAC) → admission → validate → persist → watch | Có (qua etcd client) |
| `etcd` | control plane | **Nguồn sự thật** — lưu mọi object | — (là nơi lưu) |
| `kube-scheduler` | control plane | **Chọn node** cho Pod chưa có `nodeName`; **ghi binding** (`spec.nodeName` + `nodeAffinity` vào Pod) | Có (binding) |
| `kube-controller-manager` | control plane | **Reconcile**: Deployment→ReplicaSet→Pod, ReplicaSet→Pod, PVC↔PV, endpoints/EndpointSlice, HPA (HPA controller), PDB, ServiceAccount token | Có (nhiều object) |
| `kubelet` | **mỗi worker node** | **Agent**: thực thi Pod do scheduler giao → tạo container qua CRI; **theo dõi** container (probe), **báo cáo status** lên API server; **mount volume** theo CSI; thực thi **preStop/postStart** | Có (status, node status) |
| `kube-proxy` | **mỗi worker node** | **L4 NAT**: điều hướng traffic Service (ClusterIP/NodePort) → Pod IP theo EndpointSlice | Không (chỉ rule cục bộ iptables/IPVS/nftables) |

Bổ sung: **container runtime** (containerd/CRI-O) + **runc** (OCI) tạo container; **CNI plugin** cấu hình mạng Pod; **CSI driver** gắn volume; **cloud-controller-manager** lo LoadBalancer/Node cho cloud.

> 🎯 **Bẫy:** "Scheduler tạo Pod" / "Controller tạo container" / "kubelet quản lý Service" — cả 3 đều sai. Scheduler **ghi binding**, kubelet **tạo container**, kube-proxy **chỉ L4 NAT**.

> 🔍 **Câu hỏi tiếp theo:** Nếu `kube-scheduler` chết, Pod mới có bị ảnh hưởng không?

---

**K5.** *Declarative vs imperative, desired state vs actual state, reconcile loop — giải thích bằng cách deploy 3 replica.*
→ **Đáp án:**
- **Imperative:** `kubectl scale deploy/x --replicas=3`, `kubectl delete pod/y` → bạn ra lệnh trực tiếp, một lần.
- **Declarative:** bạn khai báo **desired state** bằng YAML (`spec.replicas: 3`), K8s lo phần còn lại.

**Reconcile loop** (xương sống của toàn bộ K8s):
```
   desired state (spec trong etcd)        actual state (thực tế)
        │                                      │
        └────────► CONTROLLER so sánh ◄────────┘
                          │
              khác nhau? ──► HÀNH ĐỘNG (tạo/xoá/ghi binding/đổi status) ──► chờ
                          │                                    ▲
                          └────────────────────────────────────┘
                                 (lặp lại vô hạn, theo chu kỳ/watch)
```
Ví dụ `spec.replicas: 3`:
1. Deployment controller đọc ReplicaSet → thấy **2 Pod thực tế** < **3 desired** → tạo Pod thứ 3 → **ghi `spec.replicas` mới vào ReplicaSet** (đây mới là "desired state" của ReplicaSet).
2. ReplicaSet controller đọc `spec.replicas: 3` → thấy **2 Pod thực tế** → tạo Pod → **ghi `status.replicas`**.
3. Scheduler watch Pod mới (chưa có `nodeName`) → **ghi binding**.
4. Kubelet nhận Pod đã gán node → **tạo container** → báo `status` (Running/Ready).
5. Lặp lại. Nếu Pod chết (`CrashLoopBackOff` vẫn là Pod tồn tại → ReplicaSet **không** tạo bù, chỉ kubelet restart container).

**Tính chất:** **idempotent**, **self-healing**, **level-triggered** (so sánh trạng thái, không phải "sự kiện"). Đây là lý do HPA chỉ cần đọc metric hiện tại thay vì theo dõi event.

> 🎯 **Bẫy:** Nói "Deployment tự tạo lại Pod khi Pod crash" — sai: **ReplicaSet chỉ bù khi số Pod *đang tồn tại* < replicas**; Pod `CrashLoopBackOff` vẫn là 1 object Pod tồn tại nên **không** có Pod thay thế. Và "HPA bù cho Deployment" — HPA chỉ **đổi `spec.replicas`**, việc tạo Pod là của ReplicaSet.

> 🔍 **Câu hỏi tiếp theo:** Phân biệt "level-triggered" và "edge-triggered" cho reconcile loop — vì sao quan trọng khi scale?

---

**K6.** *RBAC, audit log, admission webhook — nằm ở đâu trong pipeline của API server? Tại sao phải qua API server?*
→ **Đáp án:** Cả 3 đều **ở `kube-apiserver`** (theo thứ tự: Authn → **Authz (RBAC)** → **Admission** → Validate → Persist → **Audit**).
- **RBAC**: bảng phân quyền dựa trên **subject** (User / Group / ServiceAccount) × **verb** (`get, list, watch, create, update, patch, delete, deletecollection`) × **apiGroup + resource** × **namespace** (Role) hoặc toàn cluster (ClusterRole). Mặc định: user `system:authenticated` chỉ có quyền đọc; service account `default` trong mỗi namespace có quyền rất hạn chế.
- **Admission webhook**: hook gọi ra **service ngoài** (HTTPS) trước khi persist → `Mutating` (sửa object: inject sidecar, inject env, chèn label) → `Validating` (từ chối nếu vi phạm policy). Dùng cho: PSA, OPA/Gatekeeper, Kyverno, Istio sidecar injection. Rủi ro: webhook chậm/treo → chặn toàn cluster → cần `failurePolicy`, `timeoutSeconds`.
- **Audit log**: `--audit-policy` ghi mọi request (metadata + request/response tùy `level`), gửi tới webhook sink hoặc file; dùng cho truy vết & compliance.

> 🎯 **Bẫy:** Nói "Audit ở etcd" — sai; etcd chỉ giữ trạng thái hiện tại, audit log là **luồng sự kiện riêng** (AuditLog API), và mặc định **không** được bật đầy đủ.

> 🔍 **Câu hỏi tiếp theo:** Nếu admission webhook quá chậm, ảnh hưởng gì và bạn xử lý sao?

---

## K2. Pod, Deployment, ReplicaSet, StatefulSet, DaemonSet, Job (K7–K13)

**K7.** *Pod là gì? Vì sao nói Pod là "ephemeral" và không thể restart in place?*
→ **Đáp án:** **Pod = đơn vị lịch trình nhỏ nhất K8s quản lý** = 1 hoặc nhiều container chia sẻ network namespace (cùng IP, cùng port space → gọi nhau bằng `localhost`) + shared volume + cùng lịch trình. Mỗi container có `image`, `command`/`args`, `resources`, `ports`, `env`, `volumeMounts`, `lifecycle`, `securityContext`, `readinessProbe`…
**Ephemeral:** Pod **không tự phục hồi sau khi bị xoá/die từ node**; nó không có "restart in place" ở cấp Pod — **spec của Pod gần như bất biến** (immutable) sau khi tạo (chỉ vài field được sửa: `spec.containers[*].image`, `spec.activeDeadlineSeconds`, `spec.tolerations` (thêm), `spec.terminationGracePeriodSeconds`).
Phân biệt 2 tầng:
- **Container restart:** kubelet **restart container trong cùng Pod** khi `restartPolicy: Always` (mặc định) và container exit — Pod vẫn giữ nguyên IP. Đây là "restart", không phải "Pod restart".
- **Pod replacement:** nếu Pod bị xoá, bị evict, hoặc node chết → **tạo Pod MỚI** (IP mới, UID mới). Workload controller (ReplicaSet) mới lo việc này.

> 🎯 **Bẫy:** "Pod restart được bằng `kubectl restart pod`" — `kubectl restart pod` **xoá Pod** rồi để controller tạo lại (Pod mới, IP mới), không restart tại chỗ. Và "Pod restart in place giữ nguyên IP" — chỉ *container* restart mới giữ IP.

> 🔍 **Câu hỏi tiếp theo:** Vì sao một ứng dụng có state nên dùng StatefulSet chứ không dùng Deployment?

---

**K8.** *Deployment → ReplicaSet → Pod. `spec.replicas` là gì? Ai tạo ReplicaSet?*
→ **Đáp án:** Quan hệ **1 Deployment : nhiều ReplicaSet : nhiều Pod**.
```
Deployment (apps/v1)              ← user khai báo desired state: spec.replicas, spec.template (pod template)
   │  spec.selector  (immutable sau khi tạo)
   │  spec.template  (hash → tạo hash mới mỗi lần đổi template)
   ▼
ReplicaSet (apps/v1)             ← Deployment controller TỰ TẠO (user không tạo tay)
   │  spec.replicas = Deployment.spec.replicas   (desired state CỦA REPLICASET)
   │  spec.template = Deployment.spec.template
   ▼
Pod (v1)                          ← ReplicaSet controller tạo, Scheduler gán node, Kubelet chạy container
```
- `spec.replicas` của Deployment = **desired state**; ReplicaSet controller copy nó xuống ReplicaSet tương ứng; ReplicaSet controller so `spec.replicas` (desired) với `status.replicas` (actual) → tạo/xoá Pod.
- **Mỗi lần đổi `spec.template` (image, env, command…)** → Deployment tạo **ReplicaSet MỚI** (hash khác) → rollout. ReplicaSet cũ được scale về 0 rồi giữ lại lịch sử (`revisionHistoryLimit` mặc định **10**).
- `spec.selector` của Deployment **immutable**; nếu muốn đổi → phải xoá & tạo lại.

> 🎯 **Bẫy:** "Deployment tạo Pod trực tiếp" — không; Deployment tạo **ReplicaSet**, ReplicaSet mới tạo Pod. Và "thay image → Pod cũ được sửa image" — không, Pod là immutable, phải tạo Pod mới.

> 🔍 **Câu hỏi tiếp theo:** Nếu xoá thủ công 1 Pod trong Deployment 3 replica thì chuyện gì xảy ra?

---

**K9.** *StatefulSet khác Deployment ở chỗ nào? Khi nào dùng?*
→ **Đáp án:** StatefulSet (`apps/v1`) bổ sung **3 đảm bảo** mà Deployment không có:
1. **Stable network ID:** mỗi Pod có hostname = `<sts-name>-<ordinal>` và DNS ổn định (`myapp-0.myapp-headless.default.svc.cluster.local`). Pod thứ N luôn luôn là "thứ N", không hoán đổi.
2. **Ordered rollout:** Pod được tạo theo thứ tự ordinal 0→N-1, mỗi Pod phải **Ready** trước khi tạo Pod kế tiếp; khi update → cập nhật theo thứ tự **ngược** (N-1 → 0).
3. **PVC bám theo ordinal:** dùng `volumeClaimTemplates` → mỗi Pod có **PVC riêng**, tên `<template>-<sts>-<ordinal>` (vd `data-myapp-0`), **giữ nguyên** khi Pod scale down/up.

Thêm: `spec.podManagementPolicy`:
- `OrderedReady` (mặc định): tuần tự, chờ Ready.
- `Parallel`: tạo/xoá tất cả song song (Cassandra, Elasticsearch).

`spec.updateStrategy`: `RollingUpdate` (mặc định) hoặc `OnDelete` (chỉ update khi bạn xoá Pod). `RollingUpdate.partition` cho phép **canary theo ordinal** (giữ partition=N → Pod ordinal ≥ N chạy bản mới).

**Dùng khi:** DB có state (Postgres, MySQL, Kafka broker, Zookeeper, Redis Sentinel), nơi cần **identity ổn định** + **storage riêng bền vững**.

> 🎯 **Bẫy:** "StatefulSet bảo đảm volume bền" — chỉ khi dùng `volumeClaimTemplates` với StorageClass có reclaim policy phù hợp; `emptyDir` trong StatefulSet vẫn mất khi Pod xoá. Và "StatefulSet luôn scale chậm hơn Deployment" — đúng, nhưng lý do là **ordered + Ready gate**, không phải vì nó "chậm".

> 🔍 **Câu hỏi tiếp theo:** `Recreate` vs `RollingUpdate` cho StatefulSet — khi nào dùng cái nào, rủi ro gì?

---

**K10.** *DaemonSet dùng khi nào? Nó đảm bảo điều gì?*
→ **Đáp án:** DaemonSet (`apps/v1`) chạy **đúng 1 Pod trên mỗi node** phù hợp (tính theo `nodeSelector`/affinity/taint) — không phải "1 Pod mỗi node" tuyệt đối. Dùng cho **agent theo node**: `kube-proxy`, `calico-node`, `cilium`, `node-exporter`, `fluent-bit/log-collector`, `aws-node` (EKS VPC CNI), `csi-node-driver-registrar`.
Đặc điểm: **không có `spec.replicas`**; rollout theo cơ chế `RollingUpdate` với `maxUnavailable` (mặc định 1) — vì không thể dừng hết agent trên cluster cùng lúc. Có `updateStrategy: OnDelete`.
**DaemonSet + taint:** node có taint `node-role.kubernetes.io/control-plane=true:NoSchedule` → DaemonSet **tự động** thêm toleration cho các taint "special" đó (control-plane, node.kubernetes.io/…) để vẫn chạy trên control-plane node.

> 🎯 **Bẫy:** "DaemonSet đảm bảo 1 Pod/node" — phải nói **"trên các node phù hợp theo selector/taint"**; DaemonSet thường bỏ qua node bị taint `NoSchedule` nếu không có toleration (trừ taint control-plane đặc biệt).

> 🔍 **Câu hỏi tiếp theo:** Vì sao cần `maxUnavailable` cho DaemonSet rollout?

---

**K11.** *Job vs CronJob — khác nhau gì? Các field quan trọng?*
→ **Đáp án:** **Job** (`batch/v1`) chạy **một hoặc nhiều Pod đến khi hoàn thành** rồi **kết thúc** (tạo Pod mới mỗi lần chạy, không restart khi fail).
- `spec.completions` (mặc định 1): số Pod cần **hoàn thành** thành công.
- `spec.parallelism` (mặc định 1): số Pod chạy **đồng thời**.
- `spec.backoffLimit` (mặc định 6): số lần **retry** trước khi Job fail.
- `spec.ttlSecondsAfterFinished` (mặc định **không có**): tự xoá Job sau N giây → giảm rác trong etcd. (Rất nên đặt.)
- `spec.completionMode`: `Indexed` (mỗi Pod có index `JOB_NAME-<idx>`) hoặc `NonIndexed` (mặc định).
- Pod có `restartPolicy: OnFailure` hoặc `Never` (không phải `Always`).
- `activeDeadlineSeconds`: deadline tổng → Job fail.

**CronJob** (`batch/v1`) tạo Job theo lịch cron:
- `spec.schedule`: "*/5 * * * *" (cron 5 trường, **UTC**).
- `spec.concurrencyPolicy`: `Allow` (mặc định) | `Forbid` (bỏ qua lần chạy mới nếu job cũ chưa xong) | `Replace`.
- `spec.suspend: true` → tạm dừng (không xoá lịch).
- `startingDeadlineSeconds`, `successfulJobsHistoryLimit` (mặc định 3), `failedJobsHistoryLimit` (mặc định 1).

> 🎯 **Bẫy:** "Job dùng `restartPolicy: Always`" — sai, phải `OnFailure`/`Never`. Và "CronJob chạy đúng mỗi 5 phút" — với `concurrencyPolicy: Allow` và job chạy lâu hơn 5 phút, các Job sẽ **chồng nhau**; dùng `Forbid`.

> 🔍 **Câu hỏi tiếp theo:** Job thất bại giữa chừng, làm sao resume? (backoffLimit + `kubectl describe job` xem `FailedCreate`/`BackoffLimitExceeded`)

---

**K12.** *init container, sidecar container, ephemeral container — khác nhau? Native sidecar đã GA chưa?*
→ **Đáp án:**

| Loại | Field | Vòng đời | Use case |
|---|---|---|---|
| **init container** | `spec.initContainers[]` | Chạy **tuần tự trước**, phải exit **0** thì container chính mới bắt đầu | migrate DB, chờ dependency, fetch config |
| **native sidecar** | `spec.initContainers[]` **có `restartPolicy: Always`** | Chạy **song song** với container chính, tự tắt khi container chính kết thúc | service mesh proxy, log shipper, secret agent |
| **ephemeral container** | `spec.ephemeralContainers[]` | **Không** thuộc mô hình desired state; **không restart**, không tính vào resource của Pod; dùng để debug | `kubectl debug` |

**Native sidecar (SidecarContainers):** feature gate `SidecarContainers` — alpha **1.28**, beta (bật mặc định) **1.29**, **GA 1.33**. Cú pháp: đặt vào `initContainers` kèm `restartPolicy: Always`.
```yaml
spec:
  initContainers:
    - name: log-shipper
      image: fluent-bit:2.2
      restartPolicy: Always        # ← native sidecar
  containers:
    - name: app
      image: myapp:1.0
```
**Lợi ích so với sidecar "giả" (container thường trong `containers[]`)**: native sidecar **được startup ordering đảm bảo** (khởi động xong mới start container chính), **tự dừng** khi container chính xong, và **readiness của sidecar được tính vào Pod Ready**.

> 🎯 **Bẫy:** "Sidecar là container thứ 2 trong `containers[]`" — là mô hình cũ, thiếu ordering và cleanup. Và "ephemeral container là của Pod mới" — sai; nó **được thêm vào Pod đang chạy** (`kubectl debug -it pod --image=nicolaka/netshoot`).

> 🔍 **Câu hỏi tiếp theo:** Istio inject sidecar vào `initContainers` đã gây break webhook nào? (webhook validate của bên thứ ba chấp nhận `restartPolicy` trong initContainer — K8s 1.28+ cho phép nhưng webhook cũ có thể reject → lỗi "cannot set restartPolicy for init container")

---

**K13.** *Pod termination: `terminationGracePeriodSeconds`, `preStop` hook, exit code nào là gì?*
→ **Đáp án:** Luồng terminate (mặc định `terminationGracePeriodSeconds: 30`):
```
kubectl delete pod / SIGTERM từ node drain
        │
        ▼
[1] kubelet chạy preStop hook (nếu có)   ← CHẠY TRƯỚC SIGTERM
        │   (thời gian preStop TÍNH VÀO grace period)
        ▼
[2] kubelet gửi SIGTERM cho container chính
        │   → app nên: dừng nhận traffic mới, drain request đang xử lý, đóng connection
        ▼
[3] chờ tối đa còn lại của grace period
        │   → hết grace mà container chưa exit → SIGKILL (exit code 137)
        ▼
[4] container thoát (exit 0) → kubelet xoá container, unmount volume, xoá Pod
```
**Exit codes hay hỏi:**
- `0` — thoát bình thường.
- `1` — lỗi ứng dụng.
- `137` = 128 + **9 (SIGKILL)** → bị OOMKill, hoặc liveness probe kill, hoặc hết grace period bị SIGKILL.
- `143` = 128 + **15 (SIGTERM)** → app nhận SIGTERM và tự thoát (graceful).

**Vì sao cần `preStop`:** K8s gỡ Pod khỏi EndpointSlice **mất thời gian** (async). Nếu app nhận SIGTERM rồi đóng listener ngay → traffic đang đến bị **connection refused**. Vì `preStop` chạy **trước** SIGTERM, dùng nó để "trì hoãn":
```yaml
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 10"]   # đợi endpoint lan tỏa rồi mới SIGTERM
```
Hoặc `sleep 5 && kill -TERM 1`.

> 🎯 **Bẫy:** Nghĩ `preStop` chạy **sau** SIGTERM (sai thứ tự) — sai, `preStop` chạy **trước** SIGTERM. Và "exit 137 luôn là OOM" — sai: 137 còn xảy ra khi liveness probe fail (kubelet kill) hoặc hết grace period.

> 🔍 **Câu hỏi tiếp theo:** Pod bị kẹt ở `Terminating` — bạn debug thế nào? (xem K50)

---

## K3. Scheduling, resources, taints & tolerations, affinity (K14–K18)

**K14.** *`requests` vs `limits`; QoS class xác định thế nào?*
→ **Đáp án:**
- **`requests`** = tài nguyên **được đảm bảo tối thiểu** → dùng để **scheduler tính toán xếp Pod** (sum requests của Pod trên node ≤ capacity) và là **mức đảm bảo** khi bị tranh chấp (CPU: shares theo request; memory: hard limit, không swap nếu vượt).
- **`limits`** = **trần cứng**. Vượt CPU limit → container bị **throttle** (CFS quota, vẫn chạy, chậm đi). Vượt memory limit → **OOMKilled** (kernel OOM killer giết container).

**QoS class (do kubelet/phản ứng eviction tính, không phải field bạn khai):**

| QoS | Điều kiện | Hành vi khi node thiếu tài nguyên | Khi nào dùng |
|---|---|---|---|
| **Guaranteed** | mọi container có `requests == limits` cho **CPU và memory** | **ưu tiên cao nhất**, bị evict sau cùng | DB, service quan trọng |
| **Burstable** | có requests nhưng **không** requests==limits (ít nhất 1 container không set) | evict sau Guaranteed | **mặc định cho hầu hết app** |
| **BestEffort** | **không set** requests và limits | **bị evict đầu tiên** | không nên dùng cho prod |

Quy tắc: **Luôn set `requests`** (đặc biệt CPU) — không set requests = Pod = BestEffort = bị evict trước, và scheduler xem như **0 tài nguyên** → dồn quá nhiều Pod vào 1 node.

> 🎯 **Bẫy:** Nghĩ `limits` giúp scheduler tính toán — sai, **scheduler chỉ dùng `requests`**. Và nghĩ "set `limits` = CPU được đảm bảo" — sai, CPU limit chỉ **giới hạn trần**, vượt thì bị throttle.

> 🔍 **Câu hỏi tiếp theo:** JVM trong container nên set `-Xmx` thế nào so với memory limit? (heap ≤ limit − overhead cho metaspace/thread stack/direct buffer; container limit tính cả RSS + page cache → đừng để heap = limit)

---

**K15.** *Vì sao nói "scheduler là tài nguyên lạ"? Hành vi của scheduler khi cluster đông?*
→ **Đáp án:** "Lạ" vì **scheduler chỉ **ghi binding**, không giữ tài nguyên đặc biệt, và **tài nguyên của Pod không được "reserve" theo thời gian** — nó chỉ là **con số so sánh** tại thời điểm schedule. Hệ quả:
- **Pod scheduling là atomic**: kubelet có thể **không khởi động được** container dù scheduler đã gán node (ví dụ: image pull lỗi, volume attach fail, node bị cordon sau khi schedule) → Pod đó **Pending/Running nhưng không serve traffic** → thường phải **re-schedule** (taint controller evict pod từ node lỗi).
- **Không có "guaranteed placement"**: Pod được schedule vào node trống, 5 giây sau node bị workload khác chiếm CPU → Pod bị starve dù đã "được bảo đảm".
- **Overcommit cho phép**: nếu set requests = 1/10 thực tế → scheduler cho xếp 10 Pod/node; đến runtime sẽ tranh chấp (throttling) dù CPU trống. **Luôn set requests = giá trị dùng thật** (p95).
- **Scheduler là single-threaded theo profile** (mỗi profile 1 goroutine, `profiles: [{schedulerName: default-scheduler}]`) → **profile mặc định có throughput giới hạn**; nhiều Pod đồng loạt (deploy lớn, node reboot) → **scheduling latency tăng**. Với cụm lớn: nhiều scheduler profile, `KubeSchedulerConfiguration` (`--config`), `percentageOfNodesToScore` (mặc định: `low` = 50 node, `high` = 100%).

> 🎯 **Bẫy:** Nghĩ "scheduler giữ tài nguyên cho Pod" — không, Pod chỉ "được gán" node; **runtime mới quyết định có đủ tài nguyên thật không**.

> 🔍 **Câu hỏi tiếp theo:** `kubectl get pods -o wide` cho thấy Pod `Pending` ở `NODE <none>` nghĩa là gì? (chưa có binding → scheduler chưa gán, hoặc scheduling đang retry)

---

**K16.** *`nodeSelector` vs `nodeAffinity` vs `podAffinity`/`podAntiAffinity` — khác nhau gì?*
→ **Đáp án:**
| Cơ chế | Phạm vi | Ghi đè được không? | Ví dụ |
|---|---|---|---|
| `nodeSelector` | Pod → node, theo **label** node | **Không** (AND cứng) | `nodeSelector: {disktype: ssd}` |
| `nodeAffinity` | Pod → node, theo label node | **Có** (`requiredDuringScheduling` + `preferredDuringScheduling`) | ưu tiên node có label `zone=cn-hanoi` |
| `podAffinity`/`podAntiAffinity` | Pod → **Pod** khác (cùng/ khác node) | **Có** | **đồng dữ liệu**: ưu tiên node đang chạy Pod `app=cache` (podAffinity) |

- `nodeAffinity`: `requiredDuringSchedulingIgnoredDuringExecution` (bắt buộc, dạng **AND** giữa các term) + `preferredDuringSchedulingIgnoredDuringExecution` (mềm, có **weight 1–100**, cộng điểm chọn node tốt nhất).
- `podAffinity`: gom Pod cùng "họ" vào 1 node/vùng (cache locality, giảm latency, giảm cross-AZ traffic). `podAntiAffinity` (dạng `requiredDuringScheduling...`) → **spread**: mỗi node/vùng tối đa N Pod → tránh single point of failure.
- **Cả hai loại affinity đều `IgnoredDuringExecution`** → **đổi label node giữa chừng KHÔNG kích hoạt lại Pod** (khác `nodeSelector` cũng vậy). Muốn Pod chạy lại → phải rollout.

> 🎯 **Bẫy:** "Đổi label node sẽ Pod tự dời" — sai, cả `nodeSelector` lẫn affinity đều chỉ áp dụng **lúc scheduling**. Và "nodeAffinity required là OR" — sai, **AND**.

> 🔍 **Câu hỏi tiếp theo:** `podAntiAffinity` với `topologyKey: kubernetes.io/hostname` và 3 replica, cluster chỉ có 2 node → chuyện gì xảy ra?

---

**K17.** *taints & tolerations, preemption, PriorityClass — cơ chế nào?*
→ **Đáp án:**
- **taint** (trên **Node**): `key=value:effect` — đánh dấu node "không muốn" workload thường. Effect: `NoSchedule` (không schedule mới), `PreferNoSchedule` (ưu tiên tránh, vẫn được nếu không còn chỗ), `NoExecute` (đuổi cả Pod đang chạy không có toleration + **ghi thêm taint `node.kubernetes.io/not-ready`/`unreachable`** cho Pod mới).
- **toleration** (trên **Pod**): cho phép Pod "chịu" taint đó. Không có effect → tolerate mọi effect; có effect → chỉ match effect đó; `operator: Exists` + `value` bỏ trống → tolerate **mọi giá trị** của key.
  → Taint **không ngăn Pod chạy**; nó chỉ **khuyến khích/không cho schedule**. **Không có toleration = không được schedule vào node đó** (với `NoSchedule`).
  → **`NoExecute` tự động bị kubelet thêm khi node NotReady/unreachable** → Pod bị evict → workload dịch sang node khác (nếu controller tạo lại được).
- **Preemption:** Pod ưu tiên cao **đẩy** Pod ưu tiên thấp hơn (chỉ với taint `NoExecute`) để chiếm chỗ. **Bật/không** bằng `preemptionPolicy: PreemptLowerPriority | Never` trên PriorityClass.
- **PriorityClass** (`scheduling.k8s.io/v1`): `value` (số, **cao = ưu tiên cao**), `globalDefault: true`, `preemptionPolicy`, `description`. `system-cluster-critical` (giá trị **2.000.000.000**) và `system-node-critical` (2.000.000.001) dành cho **component hệ thống** (CoreDNS, kube-proxy…) — user workload không nên dùng vùng này.
  - `value` phải ≤ 1.000.000.000 cho workload thường.

> 🎯 **Bẫy:** "Taint đánh dấu node là của riêng team ta" → thực tế taint chỉ là **cơ chế dẫn đường**, quyền quyết định là **toleration của Pod**; ai cũng tạo Pod với toleration → chạy được. Và "pod có toleration thì luôn được schedule" — chỉ khi còn **đủ tài nguyên**.

> 🔍 **Câu hỏi tiếp theo:** Pod ưu tiên cao preemption Pod ưu tiên thấp → Pod bị preempt có chết ngay không? (không, bị evict theo graceful eviction, cần PDB, `terminationGracePeriodSeconds` áp dụng)

---

**K18.** *`topologySpreadConstraints` và `PodDisruptionBudget` — giải quyết vấn đề gì? PDB khác HPA như thế nào?*
→ **Đáp án:**
- **`topologySpreadConstraints`** (ở Pod spec): rải Pod **đều theo topology domain**. Field: `maxSkew` (lệch tối đa cho phép), `topologyKey` (vd `kubernetes.io/hostname`, `topology.kubernetes.io/zone`, `topology.kubernetes.io/region`), `whenUnsatisfiable: DoNotSchedule | ScheduleAnyway`, `labelSelector` (nhóm Pod tính vào), `minDomains` (số domain tối thiểu), `nodeAffinityPolicy` / `nodeTaintsPolicy` / `matchLabelKeys`.
  - `DoNotSchedule` (strict) — Pod **Pending** nếu vi phạm; `ScheduleAnyway` (soft) — scheduler **ưu tiên** domain ít Pod nhưng vẫn schedule.
  - `matchLabelKeys` + `nodeAffinityPolicy`/`nodeTaintsPolicy` (feature gate `NodeInclusionPolicyInPodTopologySpread`): **beta 1.27**, **GA 1.33** → cho phép tính spread trên tập Pod **động** theo label của chính Pod (thay vì `labelSelector` cố định).
- **`PodDisruptionBudget`** (`policy/v1`, GA từ 1.21): giới hạn số Pod **bị chủ động gián đoạn** (voluntary disruption: `kubectl drain`, node upgrade, autoscaler scale-down). `minAvailable` hoặc `maxUnavailable`. **Áp dụng cho eviction, KHÔNG áp dụng cho Pod bị xoá trực tiếp** (không qua eviction API → PDB không cản) — đây là điểm hay bị hỏi.
  - PDB **không** áp dụng cho: node crash, Pod OOMKill, liveness restart, HPA scale-down, hay `kubectl delete pod` thuần.

**PDB vs HPA — khác biệt cốt lõi:**

| | HPA | PDB |
|---|---|---|
| Hướng | **tăng/giảm** số replica | **giữ số replica tối thiểu** khi gián đoạn |
| Trigger | metric (CPU/mem/custom) | voluntary disruption (drain/evict) |
| Dùng cho | đáp ứng tải | an toàn khi bảo trì |
| Nếu thiếu | under-provision | mất HA khi upgrade node |

> 🎯 **Bẫy:** "PDB chặn được việc xoá Pod" — **không**, PDB chỉ áp dụng cho **eviction** (drain). "PDB bảo vệ cả khi node chết" — **không**, node crash là involuntary. Và "HPA scale-down sẽ bị PDB chặn" — **không**, PDB không áp dụng cho scale-down của HPA.

> 🔍 **Câu hỏi tiếp theo:** `minAvailable: 80%` với 3 replica nghĩa là gì? (80% của 3 = 2.4 → làm tròn lên = 3 → **không cho evict Pod nào**; đó là lý do hay dùng `maxUnavailable: 1` thay vì phần trăm)

---

## K4. Networking: Service, DNS, Ingress, NetworkPolicy, CNI (K19–K25)

**K19.** *Service là gì? Các type, và phân biệt `port` / `targetPort` / `nodePort`?*
→ **Đáp án:** Service (`v1`) = **địa chỉ ổn định (virtual IP) + label selector** để trỏ tới nhóm Pod. Nó **không** tạo Pod, không cân bằng tải ở tầng ứng dụng mà ở tầng **L4 NAT**.

| Type | Mô tả |
|---|---|
| `ClusterIP` (mặc định) | IP nội bộ cluster (`10.96.0.0/16` mặc định), chỉ trong cluster truy cập được |
| `NodePort` | Mở 1 port trên **mỗi node** (dải mặc định **30000–32767**, cấu hình `--service-node-port-range`), trỏ về Service ClusterIP |
| `LoadBalancer` | Cấp **IP/hostname public từ cloud** (cloud-controller-manager), `status.loadBalancer.ingress[]`; trên cloud không có LB native → dùng `MetalLB` hoặc controller (nginx) bên ngoài |
| `ExternalName` | **Chỉ là DNS alias** (CNAME) tới hostname ngoài cluster — **không có IP, không proxy** |

**3 cổng quan trọng:**
- `port` — cổng mà **Service** expose (trên ClusterIP). Client gọi `svc:port`.
- `targetPort` — cổng **trong container Pod** mà traffic được chuyển tới. Có thể là **số** (8080) hoặc **tên** (`http` → tra theo `containerPort` name, nếu Pod có nhiều container).
- `nodePort` — cổng mở trên node (chỉ với type NodePort/LoadBalancer).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-svc
spec:
  type: ClusterIP
  selector:            # match label của POD (không phải của Deployment)
    app: order         # template: spec.template.metadata.labels.app: order
  ports:
    - name: http
      port: 80         # Service port
      targetPort: 8080 # container port của Pod
      protocol: TCP
```
Nếu `selector` **không khớp** label Pod → Service **không có endpoint** → traffic bị **REJECT** (connection refused), **không** phải timeout.

> 🎯 **Bẫy:** Nghĩ Service "load balancing ở tầng 7" — **không**, Service là **L4**; nó không đọc HTTP, không hiểu header/path. Và nghĩ Service tự hiểu `targetPort` bằng tên là "magic của K8s" — đúng, nhưng cần `containerPort` có **đúng `name`** trong Pod.

> 🔍 **Câu hỏi tiếp theo:** Headless Service (`clusterIP: None`) khác ClusterIP thường như thế nào?

---

**K20.** *Service là L4, Ingress là L7 — giải thích và vẽ luồng request từ client tới Pod.*
→ **Đáp án:** **Service = L4** (TCP/UDP, dựa trên IP/port, `kube-proxy`/`Cilium` thực hiện DNAT). **Ingress = L7** (HTTP/HTTPS, path/host routing) và **Ingress chỉ là một resource khai báo — cần Ingress Controller** (nginx-ingress, Traefik, cloud ALB controller) mới thực sự nhận traffic. Ingress **không** đứng giữa mọi service; nó chỉ nhận traffic **đi vào cluster**.

```
  Client (browser/mobile)
        │  HTTPS :443
        ▼
┌───────────────────────────────────────────────────────────────┐
│  Cloud LB (NLB/ALB) hoặc Ingress Controller (nginx-pod)      │
│  Ingress rule:  host: shop.vn  path: /api  →  Service: order │
└───────────────┬───────────────────────────────────────────────┘
                │  HTTP (plaintext trong cluster) hoặc mTLS (mesh)
                ▼
┌───────────────────────────┐
│  Service: order-svc       │  ClusterIP 10.96.x.y:80
│  selector: app=order      │  L4 DNAT (kube-proxy iptables/IPVS/nftables, hoặc Cilium eBPF)
│  port 80 → targetPort 8080│
└───────────────┬───────────┘
                │  EndpointSlice: {podIP-1:8080, podIP-2:8080, podIP-3:8080}
                ▼
        ┌───────┴───────┐
        ▼               ▼
   Pod order-1      Pod order-2      (mỗi pod có IP riêng, container port 8080)
   (Ready=true)
```
**Điểm cần nói:** traffic đi vào Ingress **không** đi qua Service ClusterIP nếu Ingress Controller dùng **hostNetwork** hoặc dùng **EndpointSlice trực tiếp** (nginx-ingress mặc định dùng service với `externalTrafficPolicy: Local`/nodeport). Ingress **không** làm TLS termination bắt buộc — thường TLS terminate ở LB.

> 🎯 **Bẫy:** "Ingress làm load balancing" — Ingress **không** balance lưu lượng giữa các Pod; nó chỉ **định tuyến** (route) tới một Service. Và "Service có thể route theo path" — **không**, phải qua Ingress/Gateway API.

> 🔍 **Câu hỏi tiếp theo:** Ingress Controller fail thì traffic đi đâu? (chỉ controller chết; Pods vẫn serve nếu Service được expose khác. Nếu controller chết mà không có controller khác, request ra ngoài bị 502/503)

---

**K21.** *EndpointSlice — vì sao thay Endpoint? Headless Service?*
→ **Đáp án:** `EndpointSlice` (`discovery.k8s.io/v1`, **GA từ 1.21**; `v1beta1` bị gỡ ở 1.25) là API chia nhỏ danh sách endpoint của Service thành **nhiều object nhỏ** (mặc định tối đa **100 endpoint/slice**, mỗi slice có **nhãn `kubernetes.io/service-name`**).
- **Vấn đề Endpoint cũ (giới hạn 1000 endpoint → "truncate" annotation `endpoints.kubernetes.io/over-capacity`)**: 1 object khổng lồ → update chậm, mỗi thay đổi endpoint = update toàn bộ object → **API server nghẽn**. EndpointSlice chia nhỏ → update cục bộ, **nhân mạch** tốt hơn.
- Slice có `addressType` (`IPv4`/`IPv6`/`FQDN`), `ports[]`, `endpoints[]` với `conditions.ready`, `conditions.serving`, `conditions.terminating`.
- **Terminating endpoints**: `ready=false` + `serving=true` → kube-proxy **không gửi traffic mới** nhưng vẫn giữ kết nối đang tồn tại (Connection Termination) → tránh reset connection khi rollout.

**Headless Service** (`spec.clusterIP: None`): **không có ClusterIP**, không có proxy/load-balancer; DNS trả về **danh sách IP Pod** (A record cho từng Pod). Dùng cho: StatefulSet (cần network ID ổn định), client-side load balancing, service mesh, Kafka/Kafka client dùng DNS.
```yaml
spec:
  clusterIP: None
  ports: [{port: 9092, targetPort: 9092}]
```
→ DNS: `myapp-0.myapp-hl.default.svc.cluster.local` trỏ đúng 1 Pod IP.

> 🎯 **Bẫy:** "EndpointSlice chỉ là Endpoint mới tên" — sai, khác biệt cốt lõi là **sharding** + **điều kiện ready/serving/terminating** để xử lý graceful termination. Và "headless service trả về 1 IP" — sai, trả **nhiều A record**.

> 🔍 **Câu hỏi tiếp theo:** Tại sao `kubectl get endpoints` (lệnh cũ) vẫn chạy được sau khi Endpoint bị thay? (endpoint controller vẫn tạo Endpoints cho tương thích, nhưng kube-proxy từ 1.33 dùng EndpointSlice)

---

**K22.** *DNS trong cluster: CoreDNS, cách phân giải tên, `dnsPolicy`?*
→ **Đáp án:** **CoreDNS** chạy như Deployment trong `kube-system`, là **cluster DNS** mặc định (thay cho SkyDNS cũ). `kube-dns` Service (ClusterIP, cổng 53 UDP/TCP) trỏ tới CoreDNS; Pod dùng nó qua `/etc/resolv.conf` do kubelet mount.

**Định dạng FQDN:** `<service>.<namespace>.svc.cluster.local`
- Ngắn: `order-svc` → tìm trong namespace hiện tại
- Đủ namespace: `order-svc.prod`
- Đầy đủ: `order-svc.prod.svc.cluster.local`
- **Headless StatefulSet**: `web-0.web-headless.default.svc.cluster.local` → 1 Pod IP cụ thể
- Domain cluster có thể đổi (nguồn: file ConfigMap `coredns` trong `kube-system` → Corefile, `cluster.local` là mặc định).

**`dnsPolicy`** (Pod spec):
- `ClusterFirst` (mặc định): dùng cluster DNS; **search domain** = `<ns>.svc.cluster.local svc.cluster.local cluster.local`.
- `ClusterFirstWithHostNet`: cho Pod `hostNetwork: true` — vì hostNetwork không nhận DNS của cluster.
- `Default`: dùng DNS của **node** (`/etc/resolv.conf` host) → mất khả năng resolve `*.svc`.
- `None`: tự chỉ định `dnsConfig`.

**`ndots:5`** (mặc định trong search domain): tên có **< 5 dấu chấm** sẽ được **thử lần lượt** với mỗi search domain trước → nhiều query thừa → **CoreDNS bị nghẽn**. Giảm `ndots` (vd `ndots:2`) để tên có dấu chấm được hỏi thẳng (absolute) → giảm tải DNS.

> 🎯 **Bẫy:** "DNS chậm là do network" — thường **không**, mà do **CoreDNS bị nghẽn** (quá nhiều Service + nhiều `ndots` search) hoặc **CoreDNS chưa đủ replica** (mặc định **2**). Và "Pod không resolve được service thì network hỏng" — sai, chỉ là DNS.

> 🔍 **Câu hỏi tiếp theo:** Cluster có 3000 Service, DNS chậm — bạn làm gì? (tăng replica CoreDNS, bật **NodeLocal DNSCache**, giảm ndots, cache plugin, `hostAliases` cho vài tên hot)

---

**K23.** *NetworkPolicy — mặc định của cluster là gì? Nó được enforce bởi ai?*
→ **Đáp án:**
- **Mặc định: cho phép TẤT CẢ** (allow-all). **Không có NetworkPolicy nào** → mọi Pod giao tiếp với mọi Pod, mọi namespace. NetworkPolicy **không phải firewall mặc định được bật**; nó là **allow-list**: chỉ khi có Policy mới bắt đầu chặn.
- **Được enforce bởi CNI plugin** (Calico, Cilium, Antrea…), **KHÔNG phải bởi kube-apiserver/kubelet**. Nếu CNI không hỗ trợ → NetworkPolicy là **no-op** (chỉ là object YAML, không ai thực thi). Với **Cilium** còn có **policy enforcement ở L3/L4/L7** với `CiliumNetworkPolicy`.
- **Hai chiều, độc lập:** `ingress` (vào Pod) và `egress` (ra từ Pod). Cần **cả hai** để khóa hoàn toàn — chỉ khai `ingress` thì egress vẫn mở.
- **Selector:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: prod
spec:
  podSelector:               # áp dụng cho Pod nào (trong namespace này)
    matchLabels: {app: backend}
  policyTypes: [Ingress, Egress]
  ingress:
    - from:                 # cho phép ai
        - podSelector: {matchLabels: {app: frontend}}   # cùng namespace
        - namespaceSelector: {matchLabels: {team: a}}    # mọi Pod trong ns khớp label
        - ipBlock: {cidr: 10.0.0.0/8, except: [10.1.0.0/16]}  # theo IP (chỉ Ingress)
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector: {matchLabels: {app: db}}
      ports: [{protocol: TCP, port: 5432}]
```
- **Quan trọng:** một Policy chọn Pod A (podSelector) và cho phép nguồn B = **`B` cũng phải được chọn**; nếu B bị chặn bởi policy khác thì **B vẫn bị chặn** (policy là **allow-list, điều kiện cần**, không phải "deny").
- **`namespaceSelector` rỗng `{}`** = tất cả namespace.

> 🎯 **Bẫy:** "Có NetworkPolicy là đã chặn" — sai, phải có **allow rule khớp** thì mới được qua; và **chỉ áp dụng cho traffic pod-to-pod**, **không** chặn traffic từ bên ngoài vào Pod (đó là việc của firewall/Node/Security Group), cũng không chặn traffic Pod → external IP (trừ khi có egress rule).
Và "NetworkPolicy do K8s core enforce" — **không**, do CNI.

> 🔍 **Câu hỏi tiếp theo:** Vì sao nhiều đội ngỡ NetworkPolicy đã hoạt động, nhưng traffic vẫn lọt? (CNI không hỗ trợ/enforce; thiếu egress rule; `namespaceSelector` sai label)

---

**K24.** *CNI là gì? Các lựa chọn phổ biến? `kube-proxy` (iptables) vs Cilium (eBPF) khác gì?*
→ **Đáp án:** **CNI** (Container Network Interface) = **spec/plugin** quy chuẩn để network runtime gắn Pod vào network. Chuỗi khởi động: kubelet → gọi CNI plugin (`crictl` → `CNI ADD`) → plugin tạo **veth pair** (một đầu trong Pod namespace, một đầu trên host) → gán IP từ **IPAM** (IPAM Controller + pool của cluster) → ghi route/NAT.

| CNI | Ghi chú |
|---|---|
| **Calico** | Mature, NetworkPolicy đầy đủ, BGP/IPIP, phổ biến ở on-prem/enterprise |
| **Cilium** | eBPF-based, **nhanh**, scale tốt, có L7 policy, thay thế được kube-proxy, Cilium Hubble để quan sát |
| **Flannel** | Đơn giản, nhẹ, **không** enforce NetworkPolicy → cần plugin khác (Calico policy) |
| **Antrea** | eBPF-ish, mạnh về network policy/multi-cluster |

**kube-proxy vs Cilium eBPF — khác biệt cốt lõi:**
- **kube-proxy (iptables)** — mặc định của K8s. Mỗi Service tạo hàng **iptables rule** trong chain `KUBE-SERVICES`/`KUBE-SVC-*`/`KUBE-SEP-*`. Quy mô rule **O(số Service × số Endpoint)** → cluster lớn (hàng nghìn Service) → **iptables rule bị phình to**, mỗi lần sync phải duyệt toàn bộ → **CPU spike + latency tăng**, "conntrack table full".
- **kube-proxy (IPVS)** — dùng IPVS thay iptables; nhanh hơn với nhiều Service, nhưng **deprecated từ 1.35**, dự kiến gỡ ở **1.40**.
- **kube-proxy (nftables)** — feature gate `NFTablesProxyMode`: alpha **1.29**, beta (bật mặc định) **1.31**, **GA 1.33**; cần kernel ≥ 5.13, nftables ≥ 1.0.1. Hiệu quả hơn iptables với rule lớn.
- **Cilium eBPF** — **không** dùng iptables/IPVS cho service routing; dùng eBPF ở kernel, **thay thế được kube-proxy hoàn toàn** (`kubeProxyReplacement: true`). Rất nhanh, O(1) lookup, hỗ trợ L7 policy, host-firewall, service mesh không cần sidecar.

> 🎯 **Bẫy:** Nói "kube-proxy và Cilium là hai tầng khác nhau" — sai khi Cilium chạy `kubeProxyReplacement`; chúng **thay thế nhau** ở tầng service routing. Và "Flannel có NetworkPolicy" — **không**, phải cài thêm plugin.

> 🔍 **Câu hỏi tiếp theo:** Cluster 2000 Service, `iptables -t nat -L` có 40k rule và latency tăng — bạn làm gì? (chuyển nftables mode, hoặc Cilium eBPF; thêm `excludeServices`/`excludeEndpoints` cho service không cần)

---

**K25.** *`hostNetwork`, `hostPort` là gì? Service mesh nằm ở đâu?*
→ **Đáp án:**
- **`hostNetwork: true`** → Pod **dùng chung network namespace với node**: dùng **IP của node**, mọi port node đang listen cũng "visible" từ Pod. Dùng cho: **CNI agent, kube-proxy, node-exporter, monitoring agent**. Hệ quả: **tránh xung đột port** với app trên node; cần `dnsPolicy: ClusterFirstWithHostNet`; `hostPort` bị bỏ qua khi `hostNetwork` bật.
- **`hostPort: 8080`** → Pod đưa port 8080 ra **trực tiếp trên node** (không qua Service). Dùng khi cần truy cập 1 Pod cụ thể (debug, NodePort tự động). Hệ quả: **mỗi Pod trên node chiếm 1 port node** → chỉ schedule được 1 Pod/port/node → giảm khả năng scheduling.

**Service mesh** (mở rộng): Istio/Linkerd inject **sidecar proxy** vào mọi Pod (qua MutatingAdmissionWebhook) → traffic đi qua proxy → L7 features: mTLS, retry/timeout circuit breaker, traffic split (canary), telemetry. Đánh đổi: **thêm latency** (~1–3 ms/pair), **tăng memory mỗi Pod**, **2 thêm port mỗi sidecar** (15006 inbound, 15001 outbound), độ phức tạp vận hành. Ngoài ra: **ambient mode** (Istio) dùng **eBPF/ztunnel** thay sidecar → nhẹ hơn.

> 🎯 **Bẫy:** "Service mesh thay thế Ingress" — không, mesh xử lý **service-to-service (L7 east-west)**, Ingress xử lý **north-south (entry)**.

> 🔍 **Câu hỏi tiếp theo:** Istio bị lỗi ở một sidecar làm hỏng cả service — vì sao? (sidecar là điểm lỗi đơn; dùng `holdApplicationUntilProxyStarts`, `outlierDetection`, retry)

---

## K5. Config & Secret (K26–K28)

**K26.** *ConfigMap vs Secret. Secret có được mã hoá không?*
→ **Đáp án:**
- **ConfigMap**: dữ liệu cấu hình **không nhạy cảm** (key-value, `data` = base64, `binaryData` = nhị phân). Không giới hạn 1 MiB như Secret.
- **Secret**: dữ liệu **nhạy cảm**. `type` thường gặp: `Opaque` (mặc định), `kubernetes.io/tls` (cert+key), `kubernetes.io/dockerconfigjson` (`.dockerconfigjson` — dùng cho image pull), `kubernetes.io/service-account-token`.
- **MÃ HOÁ?** → **KHÔNG.** Secret chỉ **base64-encode** (không phải encryption). Bất kỳ ai có `get secret` đều decode được. Base64 chỉ để **truyền an toàn trong YAML/JSON** (ký tự không an toàn), **không phải** bảo mật.
- **Bảo vệ thật sự:**
  1. **RBAC** trên Secret (không cho `get`/`list` toàn cluster).
  2. **Encryption at rest**: bật **EncryptionConfiguration** (`apiserver.config.k8s.io/v1`, trường `EncryptionConfiguration` có `resources` + `providers`) với KMS (aws-encryption-provider, gcp-kms, azure-kms) → dữ liệu trong etcd được mã hoá; **mặc định KHÔNG bật**.
  3. **External Secrets Operator (ESO)**: Sync Secret từ **Vault / AWS Secrets Manager / GCP Secret Manager / Azure Key Vault** → Secret trong cluster là **bản copy ngắn hạn**, rotate được.
  4. **Sealed Secrets** (Bitnami): mã hoá Secret bằng RSA của cluster → commit vào Git an toàn, controller giải mã khi apply.
  5. **Pod không nhận Secret trực tiếp** mà nhận qua **CSI secret store driver** (Secrets Store CSI Driver) → kubelet mount trực tiếp từ KMS, không lưu plaintext trong etcd.

> 🎯 **Bẫy:** "Secret trong K8s được mã hoá" — **sai**, chỉ base64. Đây là câu hỏi hỏi nhiều nhất; trả lời "Secret là base64, RBAC + encryption at rest + ESO mới là bảo mật thật".
Và "base64 là encryption" — sai hoàn toàn.

> 🔍 **Câu hỏi tiếp theo:** Secret đổi trong cluster, Pod có tự nhận giá trị mới không? (mount dạng file → có, trừ `subPath`; env var → không, phải restart)

---

**K27.** *Mount Secret/ConfigMap: file vs env var. `subPath` là gì và hạn chế?*
→ **Đáp án:**
**A. Dạng env var** (`valueFrom.secretKeyRef` / `configMapKeyRef`):
- Giá trị nằm trong **process environment** → **đọc 1 lần lúc container khởi động**.
- **Secret/ConfigMap thay đổi → Pod KHÔNG tự cập nhật**, phải **restart** (rollout).
- Ưu điểm: đơn giản, log ra không lộ (nếu chỉ log key).
- Nhược: dễ lộ qua `/proc/<pid>/environ`, `kubectl exec env`, crash dump; phải rollout mỗi lần đổi.

**B. Dạng mount file** (`volumes[].secret` / `configMap` → `volumeMounts`):
- File trong container **được kubelet cập nhật tự động** (thực tế: kubelet đồng bộ theo chu kỳ ~60–120 s, dùng **atomic writer** → symlink swap, không ghi partial).
- Nhưng: **ứng dụng phải **tự đọc lại file** (reload)** — nhiều framework đọc 1 lần lúc start → vẫn cần restart. Đây là lý do **Spring Boot** cần actuator `/refresh` + `spring-cloud-starter` hoặc `@RefreshScope`.
- Ưu điểm: file được rotate an toàn, không nằm trong env.

**C. `subPath`** (`volumeMounts[].subPath`): mount **một file/thư mục con** của volume vào 1 đường dẫn cụ thể.
- **Hạn chế quan trọng: mount bằng `subPath` KHÔNG BAO GIỜ được cập nhật** khi Secret/ConfigMap đổi (vì bind-mount vào 1 inode cố định, không theo symlink swap của atomic writer) → **phải restart Pod**.
- Ngoài ra `subPath` **không hỗ trợ secret/configmap có `defaultMode`** tốt, và không dùng được với volume ephemeral.
- Best practice: **tránh `subPath`** khi cần cập nhật; nếu buộc dùng → dùng initContainer copy ra `emptyDir`.

**D. `envFrom`**: nạp **toàn bộ** key của ConfigMap/Secret thành env var (mỗi key 1 biến). Tiện nhưng dễ **đè biến** đã có (prefix `envFrom.prefix`).

> 🎯 **Bẫy:** "Mount file thì Secret đổi → app tự lấy giá trị mới ngay" — **sai**: file được kubelet cập nhật, nhưng **app phải tự reload**; và `subPath` thì **cả file cũng không đổi**.

> 🔍 **Câu hỏi tiếp theo:** Với Spring Boot, bạn làm gì để đổi config không cần restart? (ConfigMap mount + `spring.config.import=optional:configmap:/`, `management.endpoints.web.exposure.include=refresh` + Spring Cloud `@RefreshScope`, hoặc sidecar reloader như `stakater/Reloader`)

---

**K28.** *RBAC trong namespace, ServiceAccount token tự động mount, `imagePullSecret`, External Secrets Operator — nói về security thực tế?*
→ **Đáp án:**
- **ServiceAccount**: định danh "người dùng" cho Pod. Mỗi namespace có SA `default`. Pod gắn `serviceAccountName: my-sa`.
- **Token tự động mount:** mặc định K8s **mount** SA token (projected volume, dạng `kube-api-access-xxx`) vào `/var/run/secrets/kubernetes.io/serviceaccount/` (gồm `token`, `ca.crt`, `namespace`) → **mọi Pod mặc định có quyền gọi API server**. Đây là **rủi ro leo thang đặc quyền** (nếu attacker đọc được token, chạy được lệnh `kubectl` từ trong Pod).
  - **Tắt**: `automountServiceAccountToken: false` ở **Pod spec** hoặc ở **ServiceAccount** (tắt ở SA áp dụng cho mọi Pod dùng SA đó).
  - Kể từ **1.24**, token SA **không còn được auto-create dạng Secret** → dùng **TokenRequest API** (token **ngắn hạn**, mặc định ~1 giờ, xoay vòng). **1.33** thêm `jti` vào bound token để chống replay. **1.34**: dùng SA token cho **image pull** lên **beta** (bỏ được secret registry credential dài hạn).
- **`imagePullSecret`**: Secret type `kubernetes.io/dockerconfigjson` (chứa `.dockerconfigjson`) để kubelet pull image từ registry private (Docker Hub rate limit, ECR/GCR/ACR). Gắn ở **Pod** (`imagePullSecrets[]`) hoặc ở **ServiceAccount** (mặc định cho mọi Pod dùng SA).
- **RBAC theo namespace:** tạo `Role` (namespaced) + `RoleBinding` → chỉ trong 1 namespace; `ClusterRole` + `ClusterRoleBinding` → toàn cluster. `RoleBinding` **có thể bind `ClusterRole`** nhưng phạm vi **vẫn chỉ namespace đó** → đây là cách cấp quyền hạn chế mà vẫn dùng ClusterRole có sẵn (ví dụ `view`, `edit`, `admin`).
- **External Secrets Operator (ESO)**: CRD `SecretStore`/`ClusterSecretStore` + `ExternalSecret` → đồng bộ từ Vault/AWS/GCP/Azure → tạo Secret chuẩn trong cluster. Có thể **auto-refresh** (poll interval, `refreshInterval`).
- **Lệnh kiểm tra**: `kubectl auth can-i --list --as=system:serviceaccount:prod:my-sa`; `kubectl auth can-i get secrets -n prod`.

> 🎯 **Bẫy:** "Pod không cần token API server thì cứ để mặc định" — **không**: workload không cần gọi API server (VD app Java chỉ gọi DB) nên nên tắt `automountServiceAccountToken`, giảm bề mặt tấn công.

> 🔍 **Câu hỏi tiếp theo:** ServiceAccount token bị lộ trong Pod thì attacker có thể làm gì, và giới hạn hậu quả ra sao?

---

## K6. Storage: PV/PVC/StorageClass/StatefulSet volume (K29–K32)

**K29.** *PV / PVC / StorageClass — hoạt động thế nào? `WaitForFirstConsumer` tại sao quan trọng?*
→ **Đáp án:**
```
StorageClass (storage.k8s.io/v1)         ← lớp "hạ tầng" (StorageClass): provisioner, parameters, reclaimPolicy, volumeBindingMode
      │  (không tạo volume cụ thể)
      ▼
PersistentVolume (PV)                  ← đơn vị lưu trữ thật (được provisioner tạo hoặc admin tạo tay)
      ▲
      │  binding
PersistentVolumeClaim (PVC)            ← "yêu cầu" của workload: size, accessModes, storageClassName
      │
      ▼
   Pod (mount vào container)
```
- **PVC là "đơn ưỡng mua"**; **PV là "hàng hóa"**. Pod mount PVC → kubelet/CSI **bind** PVC với PV khớp (cùng `storageClassName`, `accessModes`, đủ size, `volumeName` còn trống) → **binding** ghi vào `spec.volumeName` của PVC và `spec.claimRef` của PV.
- **Dynamic provisioning** (phổ biến): tạo PVC (không cần PV) → controller (PV controller) gọi **provisioner** theo `StorageClass` → CSI driver tạo volume thật trên cloud (EBS, GCE PD, Azure Disk) → tạo PV → bind.
- **`volumeBindingMode`** trong StorageClass:
  - `Immediate` (mặc định): PV được tạo + bind **ngay** khi tạo PVC, **không biết Pod sẽ chạy ở đâu** → volume có thể **nằm ở zone A** trong khi Pod chạy ở **zone B** → **multi-attach / attach timeout** (`MultiAttachError`).
  - **`WaitForFirstConsumer`**: PV/PVC **chỉ được bind khi có Pod thực sự dùng** → scheduler biết **zone của Pod** → provisioner tạo volume **đúng zone** → **topology-aware, tránh cross-zone traffic**. **Đây là lựa chọn đúng cho production**, đặc biệt với `topologySpreadConstraints` theo zone.

> 🎯 **Bẫy:** "Đặt PVC trước rồi tạo Deployment sau là an toàn" — với `Immediate` thì **nguy hiểm** về zone; với `WaitForFirstConsumer` thì **được** (binding đợi Pod).
Và "PV là do user tạo tay" — chỉ đúng với **static provisioning**; phổ biến là **dynamic**.

> 🔍 **Câu hỏi tiếp theo:** StorageClass khác nhau thế nào giữa các cloud, và `parameters` (ví dụ `type: gp3`, `iops`) dùng thế nào?

---

**K30.** *Access modes: `ReadWriteOnce`, `ReadOnlyMany`, `ReadWriteMany`. EBS có hỗ trợ gì?*
→ **Đáp án:**
| Access mode | Ý nghĩa | Ghi chú |
|---|---|---|
| `ReadWriteOnce` (RWO) | **một node** gắn đọc/ghi được | **RWO ≠ chỉ 1 Pod** — RWO theo **node**; nhiều Pod **cùng node** đều mount được |
| `ReadOnlyMany` (ROX) | nhiều node mount read-only | snapshot/restore, static |
| `ReadWriteMany` (RWX) | nhiều node mount đọc/ghi cùng lúc | **cần driver hỗ trợ** (NFS, CephFS, Azure Files, EFS) |
| `ReadWriteOncePod` (RWOP) | **chỉ 1 Pod** duy nhất (GA 1.29) | workload không thể chạy 2 replica cùng lúc (DB) |

- **Amazon EBS: chỉ hỗ trợ RWO** (và ROX). **KHÔNG có RWX** → không dùng cho shared volume nhiều Pod/nhiều node. Muốn RWX trên AWS → **EFS** (NFS) hoặc **FSx for Lustre**; trên GCP → **Filestore**; Azure → **Azure Files (SMB)**.
- **RWO + multi-attach**: nếu 2 Pod ở **2 node khác nhau** cùng mount 1 volume RWO → CSI driver báo **`MultiAttachError`** (EBS) / attach timeout.
- **Same-node multi-Pod**: cho phép, nhưng **nếu Pod A bị xoá, volume detach theo Pod đó** → đây là lý do StatefulSet dùng `volumeClaimTemplates` (mỗi Pod 1 PVC riêng) thay vì share 1 PVC.

> 🎯 **Bẫy:** "RWO nghĩa là chỉ 1 Pod được mount" — **sai**, RWO = **1 node**. Và "EBS hỗ trợ RWX" — **không**, EBS chỉ RWO/ROX.

> 🔍 **Câu hỏi tiếp theo:** StatefulSet với `volumeClaimTemplates` scale từ 3 lên 5 — 2 PVC mới có đủ dung lượng không? (mỗi PVC đã có `volumeBindingMode`/reclaim policy riêng; PVC **không** tự resize — cần StorageClass `allowVolumeExpansion: true`)

---

**K31.** *StatefulSet `volumeClaimTemplates`, `emptyDir`, ephemeral volume — khác nhau?*
→ **Đáp án:**
- **`volumeClaimTemplates`** (StatefulSet spec): mỗi Pod có **PVC riêng bám theo ordinal**, tên `<templateName>-<stsName>-<ordinal>` (vd `data-myapp-0`, `data-myapp-1`). **Giữ nguyên** khi Pod bị xoá và tạo lại (với cùng ordinal) → **dữ liệu bền**. Khi scale **xuống**, PVC **KHÔNG** bị xoá (theo `persistentVolumeClaimRetentionPolicy` mặc định = `Retain` cho cả `whenDeleted` và `whenScaled`).
- **`emptyDir`**: volume **tạm**, **vòng đời = vòng đời Pod** → Pod xoá là **mất data**, gắn vào **node disk** của Pod. Field: `sizeLimit`, `medium: ""` (node disk, mặc định) | `"Memory"` (**tmpfs — tính vào memory limit của container!** → set quá sẽ gây OOM) | `"HugePages"`. Dùng cho: cache tạm, scratch build, file chia sẻ giữa container trong cùng Pod.
- **Generic ephemeral volume** (`volume.ephemeral`): volume có **vòng đời = Pod** nhưng được **provision bởi CSI driver** (khác `emptyDir`: đi qua storage thật) → dùng cho cache có tính bền vừa phải, không cần PVC. Đã GA (đừng dựa vào version cụ thể nếu chưa verify).
- **`emptyDir` + `subPath`**: mount 1 thư mục con của `emptyDir` → dùng làm writable dir khi `readOnlyRootFilesystem: true`.

> 🎯 **Bẫy:** "StatefulSet tự xoá PVC khi scale down" — **không**, mặc định PVC được **giữ lại** (`whenScaled: Retain`); chỉ bị xoá khi bạn đặt `persistentVolumeClaimRetentionPolicy.whenScaled: Delete`. Và "đặt `emptyDir` với `medium: Memory` cho cache lớn là OK" — **nguy hiểm**, tmpfs **tính vào memory limit** → OOMKill.

> 🔍 **Câu hỏi tiếp theo:** Khi StatefulSet Pod bị xoá và tạo lại, nó có mount lại đúng PVC cũ không? (có, cùng ordinal → cùng tên PVC; nhưng nếu đổi `volumeClaimTemplates` thì **không** — template là immutable)

---

**K32.** *CSI driver là gì? `VolumeSnapshot`, `reclaimPolicy`?*
→ **Đáp án:**
- **CSI** (Container Storage Interface) = **chuẩn** giữa K8s và storage backend (do CNCF quản lý, tách khỏi in-tree plugin cũ của K8s). Kiến trúc: **CSI driver** (chạy **ngoài** control plane, thường là DaemonSet trên node + controller Deployment) + **external-provisioner** (tạo/xoá volume) + **external-resizer** (resize) + **external-snapshotter** (snapshot). K8s gọi qua `csi.storage.k8s.io` API.
- **`persistentVolumeReclaimPolicy`** (trên PV, khi StorageClass đặt): `Retain` (giữ PV + data, chỉ xoá object PV → phải dọn tay), `Delete` (mặc định — xoá volume thật trên cloud), `Recycle` (**deprecated**, xoá dữ liệu).
- **`VolumeSnapshot`** (`snapshot.storage.k8s.io/v1`, GA từ 1.20): snapshot **điểm thời gian** của volume, gắn với `VolumeSnapshotClass` (định nghĩa driver + `deletionPolicy`). Dùng cho: backup, clone volume, test trên data thật, `spec.source.volumeSnapshotName` để **khôi phục** từ snapshot.
  - Lưu ý: **snapshot không phải backup** — nếu xoá cả volume lẫn snapshot cùng lúc → mất data. Snapshot thường nằm **cùng region/zone** với volume (tính phí).

> 🎯 **Bẫy:** "Snapshot = backup" — **không**, snapshot cùng vòng đời với volume/region; cần copy ra nơi khác. Và "in-tree plugin còn dùng được" — các plugin in-tree (aws-ebs, gce-pd…) **đã bị gỡ dần** (GCE PD & AWS EBS in-tree **bị gỡ ở 1.31**), phải dùng CSI driver.

> 🔍 **Câu hỏi tiếp theo:** Pod bị kẹt ở `ContainerCreating` với event `FailedAttachVolume` — bạn kiểm tra gì? (quota của region/zone, đúng AZ, csi driver pod có chạy không, `kubectl describe pvc` xem `FailedBinding`)

---

## K7. Health probes & lifecycle (K33–K35)

**K33.** *liveness vs readiness vs startup — khác nhau ở đâu, dùng khi nào?*
→ **Đáp án:** Ba probe có **mục đích khác nhau**, hậu quả khác nhau:

| Probe | Câu hỏi | Kubelet phản ứng khi fail | Ảnh hưởng traffic |
|---|---|---|---|
| **startup** | App **đã khởi động xong** chưa? | **kill & restart container**, nhưng **chặn cả liveness lằn readiness** cho tới khi pass | không |
| **liveness** | App **còn sống** không? | **kill & restart container** (SIGTERM → SIGKILL) | gián đoạn |
| **readiness** | App **sẵn sàng nhận traffic** chưa? | **KHÔNG restart**; **gỡ Pod khỏi EndpointSlice** → Service không gửi traffic tới | chỉ traffic |

**Luồng chuẩn (Spring Boot):**
```
Pod start → [startupProbe: GET /actuator/health/readiness? hoặc /startup]
              ↓ pass
         [livenessProbe: GET /actuator/health/liveness]   ← chỉ sau khi startup pass
         [readinessProbe: GET /actuator/health/readiness] ← song song, cập nhật liên tục
```
**Vì sao cần startupProbe:** app Java + Spring có thể mất **30–90 s** (JIT, connect DB, warm cache). Nếu chưa có startupProbe mà đặt `liveness.initialDelaySeconds: 30` → app còn đang warm-up bị liveness kill → **vòng lặp restart vĩnh cửu**. `startupProbe` với `failureThreshold` lớn (vd 30 × `periodSeconds: 10` = 300 s) **thay thế** việc chờ lâu của liveness, và **tắt được** liveness+readiness cho tới khi startup pass.

> 🎯 **Bẫy:** Đặt **liveness = readiness** (cùng path `/health`) là **lỗi phổ biến nhất**:
- Liveness dùng chung path với readiness → khi DB chậm mà app vẫn sống → liveness fail → **restart pod** → mất cả traffic lẫn in-flight requests, và restart **không giúp** (DB vẫn chậm) → **thêm tải**.
- Ngược lại, liveness **không** kiểm tra dependency → app treo (thread deadlock, event loop kẹt) mà vẫn "sống" → **không ai restart** → pod treo vĩnh viễn.
→ **Quy tắc:** liveness = **tiến trình còn sống & không deadlock** (KHÔNG phụ thuộc ngoài); readiness = **phụ thuộc ngoài sẵn sàng chưa** (DB/cache).

> 🔍 **Câu hỏi tiếp theo:** Nếu readiness probe có DB check, và DB chậm 2 phút, chuyện gì xảy ra với cluster?

---

**K34.** *Các giá trị mặc định của probe là gì? `initialDelaySeconds`, `timeoutSeconds`?*
→ **Đáp án:** Mặc định giống nhau cho cả 3 loại probe (đã verify từ API reference `Pod` v1):

| Field | Mặc định | Ý nghĩa |
|---|---|---|
| `initialDelaySeconds` | **0** | Chờ bao lâu sau khi container start mới bắt đầu probe |
| `periodSeconds` | **10** | Giá khoảng giữa 2 lần probe |
| `timeoutSeconds` | **1** | Timeout cho **mỗi** lần probe |
| `successThreshold` | **1** | Số lần liên tiếp thành công để coi là OK (readiness có thể >1; liveness/startup **phải = 1**) |
| `failureThreshold` | **3** | Số lần liên tiếp thất bại để coi là fail |

**Suy ra:**
- Thời gian tối đa để phát hiện fail = `periodSeconds × failureThreshold` ≈ **30 s** (không tính `initialDelaySeconds`).
- **`timeoutSeconds: 1` là rất chặt** → app có độ trễ >1 s (GC pause, load cao, DB chậm) sẽ **bị coi là fail** dù app vẫn sống. → **nên đặt `timeoutSeconds: 3–5`** cho app Java, và `periodSeconds: 10`, `failureThreshold: 3`.
- `initialDelaySeconds: 0` mặc định là **quá ngắn** cho app Java → nếu không dùng startupProbe thì đặt `initialDelaySeconds: 30–60`.

> 🎯 **Bẫy:** Trả lời "mặc định `timeoutSeconds` là 30 giây" (sai — của `initialDelaySeconds` ở Deployment) hoặc "mặc định probe là 5 giây" (sai). **Mặc định `timeoutSeconds` = 1 giây** — đây là con số hay bị trả lời sai và rất thực tế (probe chậm → restart loop).

> 🔍 **Câu hỏi tiếp theo:** `failureThreshold: 3` × `periodSeconds: 10` → mất bao lâu để restart? Tại sao có Pod restart rất nhanh (vài giây)?

---

**K35.** *Probe fail thì chuyện gì xảy ra — restart hay bỏ khỏi endpoint? Làm sao xử lý app khởi động chậm (sidecar)?*
→ **Đáp án:**
```
readiness fail ──► Pod Ready = false
                   └─► EndpointSlice: endpoints[].conditions.ready = false
                       └─► kube-proxy / Cilium NGỪNG gửi traffic tới Pod này
                           (traffic ĐANG ĐẾN vẫn còn, nếu connection đã mở)
                           (nếu endpoint terminating: ready=false, serving=true
                            → không nhận conn mới, nhưng giữ conn cũ)

liveness fail ──► kubelet gửi SIGTERM → chờ grace period (30s) → SIGKILL
                   └─► container restart (cùng Pod, cùng IP)
                       └─► Restarts++ ; nếu vượt backoffLimit (Job) / liên tục fail
                           → CrashLoopBackOff

startup fail ──► giống liveness (restart), nhưng liveness & readiness bị TẮT cho tới khi pass
```
**Cơ chế backoff của kubelet (container restart):** delay tăng dần **10 s → 20 s → 40 s → 80 s…**, **tối đa 5 phút**. Pod lại vào trạng thái `CrashLoopBackOff` (hiển thị), còn `state` của container là `Waiting` với `reason: CrashLoopBackOff`. `lastState` giữ thông tin lần chạy trước (exit code, reason, finishedAt).

**Slow start / sidecar:** dùng **native sidecar** (`initContainers[].restartPolicy: Always`) cho phần hậu chuẩn bị (config fetch, secret agent) → nó **hoàn tất khởi động trước** khi container chính chạy, không cần `sleep` thủ côc. Hoặc `initContainer` thuần để làm "warm-up" (migrate schema).

> 🎯 **Bẫy:** Nghĩ liveness fail → "Pod bị xoá và tạo lại" — **sai**, **cùng Pod, cùng IP**, chỉ container được restart. Và nghĩ readiness fail → restart — **sai**, readiness chỉ gỡ khỏi endpoint.

> 🔍 **Câu hỏi tiếp theo:** Vì sao sau khi restart liveness, `Restarts` tăng nhưng `kubectl get pod` vẫn hiện `Running`? (vì Running = container đang chạy, chưa cần Ready; xem `RESTARTS` column và `lastState`)

---

## K8. Autoscaling: HPA/VPA/Cluster Autoscaler/KEDA (K36–K38)

**K36.** *HPA hoạt động thế nào? Metric nào được hỗ trợ? `behavior`?*
→ **Đáp án:** HPA (`autoscaling/v2` — `v2beta2` đã bị **gỡ ở 1.26**, `v2beta1` ở 1.25) theo dõi metric và **ghi `spec.replicas` mới vào target** (`scaleTargetRef` → Deployment/StatefulSet/ReplicaSet). **HPA không tạo Pod** — ReplicaSet mới tạo.
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-hpa
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: order}
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: {type: Utilization, averageUtilization: 70}
    - type: Resource
      resource:
        name: memory
        target: {type: Utilization, averageUtilization: 80}
    - type: Pods                                    # per-pod metric
      pods:
        metric: {name: requests_per_second}
        target: {type: AverageValue, averageValue: "100"}
    - type: Object / External                        # external metric (prometheus-adapter)
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - {type: Percent, value: 100, periodSeconds: 15}
        - {type: Pods, value: 4, periodSeconds: 15}
      selectPolicy: Max
    scaleDown:
      stabilizationWindowSeconds: 300
      policies: [{type: Percent, value: 50, periodSeconds: 60}]
```
- **Công thức:** `desiredReplicas = ceil(currentReplicas × currentMetric / targetMetric)`. Với `Utilization` của CPU: `currentMetric = (tổng CPU dùng của pod) / (tổng CPU request của pod)`.
- **Metric nguồn:** CPU/memory cần **metrics-server** (`metrics.k8s.io`) — thường có sẵn ở managed cluster (EKS có sẵn). Custom metric & external metric cần **prometheus-adapter** hoặc KEDA.
- **`behavior`**: `scaleUp`/`scaleDown` có `stabilizationWindowSeconds` (lấy **max/min** trong cửa sổ để tránh dao động), `policies` (`Percent` hoặc `Pods`, `periodSeconds` 15 mặc định), `selectPolicy: Max|Min|Disabled`. **Mặc định khi không set `behavior`**: scale-up cho phép **tăng gấp đôi mỗi 15 s**; scale-down giữ **ổn định trong 300 s** rồi giảm tối đa 50% mỗi 60 s.
- **Sync period:** controller HPA đồng bộ mặc định **15 s**. `minReplicas` mặc định **1** → **HPA không scale về 0**.
- **Ràng buộc:** HPA **không scale được** khi metric lỗi (`FailedGetResourceMetric`); nếu metric không có (thiếu `resources.requests`) → HPA báo lỗi và **không scale**.
- **Vấn đề kinh điển:** HPA theo CPU + **không** có `requests` → không scale được; và HPA theo CPU phản ứng **trễ** (scale-up theo CPU thì đã quá tải), nên **thường scale theo queue depth** (KEDA) hoặc **predictive scaling**.

> 🎯 **Bẫy:** "HPA tạo Pod mới" — **không**, HPA chỉ sửa `spec.replicas`; ReplicaSet mới tạo Pod. Và "HPA scale về 0 được" — **không**, `minReplicas` ≥ 1 (muốn scale-to-zero → KEDA).

> 🔍 **Câu hỏi tiếp theo:** HPA lặp đi lặp lại (scale up → down → up), bạn làm gì? (`behavior` + `stabilizationWindowSeconds`, kiểm tra metric có "sawtooth" không, thêm `minReplicas`)

---

**K37.** *HPA vs VPA vs Cluster Autoscaler vs Karpenter — khác nhau gì?*
→ **Đáp án:** 4 tầng scale, mỗi tầng scale một thứ khác nhau:

```
┌──────────────────────────────────────────────────────────────┐
│ KEDA / HPA         → scale SỐ REPLICA của Pod (ngang)        │
├──────────────────────────────────────────────────────────────┤
│ VPA                → scale TÀI NGUYÊN của Pod (dọc)           │
├──────────────────────────────────────────────────────────────┤
│ Cluster Autoscaler → thêm/bớt NODE (mở rộng hạ tầng)        │
│ Karpenter          → tạo node "đúng kích thước" từ cloud API │
└──────────────────────────────────────────────────────────────┘
```

| | HPA | VPA | Cluster Autoscaler | Karpenter |
|---|---|---|---|---|
| Scale gì | **số replica** (ngang) | **CPU/memory request** (dọc) | **số node** | **số node** (tối ưu) |
| API | `autoscaling/v2` (core) | `autoscaling.k8s.io/v1` (**CRD**, cài từ repo `kubernetes/autoscaler`, không có sẵn) | **không phải component K8s**, repo `kubernetes/autoscaler/cluster-autoscaler` | **không phải component K8s** (AWS) |
| Cơ chế | metric (CPU/mem/custom/external) | **Recommender** đoánh request; **Admission Controller** sửa Pod | watch Pod `Pending` không schedulable → thêm node từ **node group**; scale-down node không cần thiết | gọi **cloud API** trực tiếp, chọn **instance type** tối ưu, **provision trong ~30–60 s** |
| Hạn chế | chỉ metric; **không scale 0** | **cần restart Pod** khi đổi request (trừ chế độ in-place); chưa phổ biến | chậm (phải chờ node group scale-up); node size cố định theo node group | chỉ AWS (có bản port cho GCP/Azure) |
| Khi dùng | traffic HTTP không đồng đều | pod có request sai lệch lớn | node chạy đủ capacity | node group cố định quá tốn kém |

**Lưu ý quan trọng:** HPA và VPA **xung đột** nếu cùng scale CPU — nếu dùng VPA (để đổi requests) **không** nên dùng HPA theo `Utilization` của CPU (vì utilization = dùng/requests, requests đổi liên tục → metric nhảy). Với VPA, dùng HPA theo **custom metric** hoặc theo **số request** thay vì utilization.

> 🎯 **Bẫy:** "VPA là của Kubernetes core" — **không**, nó là **CRD** phải cài riêng (`vpa-release.yaml`); cluster mới không có sẵn. Và "Cluster Autoscaler là component trong control plane" — **không**, nó chạy như Deployment riêng (thường trong `kube-system`).

> 🔍 **Câu hỏi tiếp theo:** Vì sao K8s không tự scale workload theo **consumer lag** của Kafka?

---

**K38.** *KEDA là gì? Scale-to-zero? Vì sao K8s không tự scale theo lag?*
→ **Đáp án:**
**K8s không có khái niệm "lag" hay "queue depth"** — nó chỉ có **metric**. `metrics-server` chỉ cung cấp **resource metric** (CPU/memory) của node/Pod. **Consumer lag của Kafka** là **custom/external metric** → phải:
1. Expose lag thành metric (Prometheus exporter đọc consumer group offset) → dùng **prometheus-adapter** để HPA đọc; hoặc
2. Dùng **KEDA** — nó là **metrics adapter + scaler** đọc trực tiếp nhiều nguồn.

**KEDA** (CNCF **Graduated** — 22/08/2023; hiện ở nhánh **v2.x**, các bản 2.17–2.21 trong 2026) gồm 2 phần:
- **KEDA metrics adapter**: cung cấp **external metrics** (`metrics.k8s.io`) cho HPA, và chạy **ScaledObject** controller.
- **ScaledObject** (`keda.sh/v1alpha1`): khai báo trigger.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: order-consumer-scaler
spec:
  scaleTargetRef: {name: order-consumer}
  minReplicaCount: 0            # ← scale-to-zero: HPA không làm được
  maxReplicaCount: 50
  pollingInterval: 30           # giây, mặc định 30
  cooldownPeriod: 300           # giây, mặc định 300 — giữ scale-to-zero
  idleReplicaCount: 1           # giữ 1 pod idle để khởi động nhanh (scale-from-zero)
  fallback:                     # dùng khi không lấy được metric
    failureThreshold: 3
    replicas: 10
  triggers:
    - type: kafka
      metadata:
        topic: orders
        consumerGroup: order-workers
        lagThreshold: "100"     # scale khi lag > 100
    - type: prometheus
      metadata:
        query: sum(kafka_consumergroup_lag{topic="orders"})
        threshold: "100"
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:                  # scale-down chậm
        scaleDown:
          stabilizationWindowSeconds: 300
```
**Cơ chế scale-to-zero:** KEDA scale về 0 → **Deployment scale về 0** (pod bị xoá) → **ScaledObject cũng bị xoá** → mất cấu hình trigger → khi có message mới, cần **thứ gì đó phát hiện** để scale lên → KEDA dùng cơ chế **`idleReplicaCount`** (giữ 1 Pod "ping" để poll trigger) hoặc **trigger `cron`/`prometheus` có sẵn**, hoặc **HPA `minReplicas: 1` + scale-to-zero riêng**.
→ Thực tế: **scale-to-zero không "miễn phí"**: vẫn phải có 1 Pod để theo dõi queue, và khi scale lên lại có **độ trễ cold start** (JVM start + connect Kafka + consumer rebalance).
**ScaledObject vs ScaledJob**: `ScaledObject` scale **Deployment**; `ScaledJob` scale **Job** (batch, xử lý hàng loạt rồi kết thúc).

> 🎯 **Bẫy:** "KEDA thay HPA" — **không**, KEDA **dùng HPA bên dưới** (KEDA tạo một HPA ẩn) và bổ sung thêm trigger + scale-to-zero. Và "scale-to-zero là miễn phí" — **không**, cần `idleReplicaCount` và chấp nhận cold start.

> 🔍 **Câu hỏi tiếp theo:** So sánh độ trễ scale-up của HPA (CPU) vs KEDA (queue) — cái nào nhanh hơn và tại sao?

---

## K9. Rolling update, rollback, canary (K39–K41)

**K39.** *Rolling update: `maxSurge`, `maxUnavailable`, `minReadySeconds` — hoạt động thế nào?*
→ **Đáp án:**
```
Deployment 5 replicas, maxSurge=25% (→2), maxUnavailable=25% (→1)
────────────────────────────────────────────────────────────────────────
t=0   [●●●●●]                                    5/5 available
t=1   [●●●●●●]  ← tạo 2 pod MỚI (surge)        5/5 available, 7 total
t=2   [●●●●●●]  ← 2 pod mới chưa Ready → KHÔNG terminate pod cũ
t=3   [●●●●●●][●●●]  ← 1 pod mới Ready → terminate 1 pod cŗ
t=4   [●●●●●●][●●●●] ← 1 pod mới Ready → terminate 1 pod cũ
...
kết  [●●●●●][●●]  ← 2 pod mới dư (surge dư)      5/5 available
```
- **`maxSurge`** (mặc định **25%**, làm tròn **lên**) = số Pod **vượt quá** desired tối đa trong lúc rollout.
- **`maxUnavailable`** (mặc định **25%**, làm tròn **xuống**) = số Pod **không sẵn sàng** tối đa trong lúc rollout.
- **Tổng có thể = 100%**: với 4 replica, `maxSurge: 25%` → 1, `maxUnavailable: 25%` → 1 → **tổng 2/4 = 50%**. Nhưng cấu hình `maxSurge: 100%` + `maxUnavailable: 100%` → tổng **200%** → trong lúc rollout có thể có **gấp đôi** Pod → **tăng tải hạ tầng** (CPU spike, DB connection tăng đột biến). Đây là lý do rollout thường làm **DB/Redis pool ngập** → cần **connection pool** phù hợp.
- **Điều kiện để terminate Pod cũ:** Pod mới phải **Ready** (pass readiness probe) **và** đã sống được **`minReadySeconds`** (mặc định **0** — tức là chỉ cần Ready 1 lần). `minReadySeconds: 30` → phải Ready liên tục 30 s mới được tính là available → **chống rollout nhanh quá**.
- **`progressDeadlineSeconds`** (mặc định **600 s**): nếu trong 600 s **không có tiến triển** (không Pod nào Ready, không Pod nào bị terminate) → rollout bị đánh dấu **Failed** với `ProgressDeadlineExceeded`. **Đây KHÔNG phải timeout tổng** — rollout vẫn có thể kéo dài hơn 600 s nếu vẫn tiến triển.
- **Kiểm tra:** `kubectl rollout status deploy/x`, `kubectl rollout history deploy/x` (xem `REVISION`), `kubectl rollout undo deploy/x` / `--to-revision=3`, `kubectl rollout restart deploy/x` (thêm annotation `kubectl.kubernetes.io/restartedAt` vào template → rollout).

> 🎯 **Bẫy:** "Rollout là xoá Pod cũ rồi tạo Pod mới" — **sai**, tạo **trước** (surge) rồi mới terminate Pod cũ → **zero downtime** nếu readiness đúng. Và "maxSurge + maxUnavailable = 100%" — **không cố định**, có thể > 100%.

> 🔍 **Câu hỏi tiếp theo:** Vì sao `maxSurge` cao lại làm DB connection pool vỡ? Bạn xử lý thế nào?

---

**K40.** *Rollback: `kubectl rollout undo` hoạt động thế nào? Khi nào KHÔNG rollback được?*
→ **Đáp án:** Mỗi lần đổi `spec.template` → **revision mới** (`deployment.kubernetes.io/revision` annotation), lưu trong ReplicaSet cũ. `kubectl rollout undo deployment/x` → **copy `spec.template` của revision trước về template hiện tại** → tạo revision mới (revision **tăng**, không giảm) → rollout ngược.
- `kubectl rollout history deployment/x` → danh sách revision + `CHANGE-CAUSE`.
- `kubectl rollout undo deployment/x --to-revision=3` → về đúng revision 3.
- **`revisionHistoryLimit`** (mặc định **10**) giữ bao nhiêu revision cũ → đặt `0` là mất khả năng undo.
**Khi nào KHÔNG rollback được (rất hay hỏi):**
1. **Schema/DB đã migrate không tương thích ngược** → code cũ không đọc được schema mới. → Canary + **expand/contract migration** (thêm cột → dual-write → migrate → xoá cột ở release sau).
2. **Bug nằm ở tầng hạ tầng** (infra bug, config sai ở chart) → rollback image không giúp.
3. **Revision đã bị xoá** (`revisionHistoryLimit` quá thấp, hoặc ReplicaSet cũ đã bị dọn).
4. **Dữ liệu đã bị ghi theo format mới** → rollback làm mất/sai dữ liệu.
5. **Secret/ConfigMap đã đổi** → rollback image vẫn dùng secret mới (nếu secret tách khỏi template).
→ **Nguyên tắc:** rollback là **giảm thiểu sự cố**, không phải giải pháp lâu dài; cần **feature flag** để tắt tính năng lỗi mà không cần deploy lại.

> 🎯 **Bẫy:** Nghĩ "rollback luôn an toàn" — **sai**, nguy hiểm nhất là **DB migration không tương thích ngược**. Và "undo về revision cũ hơn sẽ giảm revision number" — **không**, revision tăng liên tục.

> 🔍 **Câu hỏi tiếp theo:** Bạn làm gì để rollback an toàn với ứng dụng có DB migration?

---

**K41.** *Canary: khác gì rolling update? Làm sao implement? Cần điều kiện gì?*
→ **Đáp án:**
- **Rolling update**: thay **dần** từng Pod, **không phân tách traffic** → user thấy **phiên bản mới và cũ trộn lẽn** ngẫu nhiên. Hợp khi ứng dụng **tương thích ngược** và lỗi không nghiêm trọng.
- **Canary**: **phân tách traffic** theo tỉ lệ → 5% user mới, 95% user cũ → **so sánh metric** (error rate, latency) → tăng dần 10% → 25% → 50% → 100%. Dùng khi **rủi ro cao** (thay đổi business logic, migration) hoặc cần **kiểm chứng bằng metric thật**.

**Công cụ:** **Argo Rollouts** (phổ biến, kết hợp Istio/NGINX/SMI), **Flagger** (kết hợp Istio, tự động analysis), **Istio traffic splitting** (`VirtualService` + `DestinationRule` + `subset`), **service mesh traffic mirroring**.

**Điều kiện tiên quyết (rất quan trọng):**
1. **Ứng dụng phải chạy được 2 phiên bản song song** → **schema tương thích ngược**: cột mới phải **nullable** hoặc có default; không **drop/rename/change type** cột trong cùng release; **expand/contract**.
2. **Service định tuyến được** → cần **Service selector tách 2 nhóm Pod** (theo label version) hoặc mesh can định tuyến theo weight.
3. **Có metric so sánh** (Prometheus) + **định nghĩa tiêu chí pass/fail** (SLO) — nếu không có metric thì canary chỉ là hình thức.
4. **Feature flag** để tắt nhanh.

```yaml
# Argo Rollouts (rút gọn)
spec:
  strategy:
    canary:
      canaryService: order-canary
      stableService: order-stable
      trafficRouting:
        istio:
          virtualService: {name: order-route, routes: [primary]}
      steps:
        - setWeight: 5
        - pause: {duration: 10m}
        - analysis:
            templates: [{templateName: error-rate}]
        - setWeight: 25
        - pause: {duration: 30m}
        - setWeight: 100
```
**Anti-pattern kinh điển:** canary 5% nhưng **session affinity** bằng cookie → user bị "dính" vào 1 phiên bản → không thấy lỗi ở 5% → tưởng an toàn. Và canary **không thay thế** việc test: 5% của user là **người thật**.

> 🎯 **Bẫy:** "Canary chỉ cần scale 1 Pod bản mới" — **không**, cần **phân tách traffic có kiểm soát** (weight), nếu không chỉ là "smoke test". Và "canary = blue/green" — blue/green **cắt toàn bộ traffic một lần** (switch nhanh), canary **chia nhỏ tỉ lệ**.

> 🔍 **Câu hỏi tiếp theo:** Ứng dụng dùng Hibernate/ORM, bạn migrate schema thế nào để canary an toàn?

---

## K10. RBAC, security, supply chain (K42–K44)

**K42.** *RBAC: Role vs ClusterRole, ServiceAccount, và các khuyến nghị security?*
→ **Đáp án:** RBAC (`rbac.authorization.k8s.io/v1`) gồm **3 loại object**:
- **Role / ClusterRole**: định nghĩa **quyền** (`rules[]`: `apiGroups` + `resources` + `resourceNames` + `verbs`).
- **RoleBinding / ClusterRoleBinding**: gắn **subject** (User / Group / ServiceAccount) với Role/ClusterRole.
- **ServiceAccount**: danh tính cho Pod.

**Phạm vi:**
- `Role` + `RoleBinding` → **trong 1 namespace**.
- `ClusterRole` + `ClusterRoleBinding` → **toàn cluster**.
- **`RoleBinding` + `ClusterRole** → chỉ cấp quyền ClusterRole **trong namespace của RoleBinding** (đây là mẹo hay: dùng lại `admin`/`view` built-in mà vẫn giới hạn namespace).

**Khuyến nghị thực tế:**
1. **Không dùng `cluster-admin`** trong app. Tạo Role tối thiểu theo **nguyên tắc đặc quyền**.
2. **`automountServiceAccountToken: false`** cho workload không cần gọi API server (phần lớn app Java). Đặt ở **ServiceAccount** để áp dụng chung.
3. Tách **ServiceAccount theo workload** (không dùng `default`), để audit log chỉ ra "ai" gọi API server.
4. **Tách quyền `list`/`watch`** — `list` trên Secret là rủi ro lớn (đọc hết Secret của namespace). Dùng `resourceNames` để giới hạn.
5. **Không bind trực tiếp cho `User` con người** trong CI/CD → dùng **OIDC** (Workload Identity / IRSA) → tự xoay token.
6. **Kiểm tra:** `kubectl auth can-i --list --as=system:serviceaccount:prod:my-sa -n prod`.
7. **SelfSubjectAccessReview / SelfSubjectRulesReview** — app tự kiểm tra quyền.

> 🎯 **Bẫy:** "RoleBinding với ClusterRole = cấp quyền toàn cluster" — **sai**, chỉ trong namespace của binding. Và "ServiceAccount `default` không có quyền gì" — sai, nó có quyền hạn chế mặc định (đọc một số thông tin, tạo TokenRequest).

> 🔍 **Câu hỏi tiếp theo:** Nếu phải cho CI/CD deploy Helm chart, bạn thiết kế RBAC thế nào để không dùng cluster-admin?

---

**K43.** *Pod Security Admission, `readOnlyRootFilesystem`, `runAsNonRoot`, seccomp/AppArmor — hardening thế nào?*
→ **Đáp án:**
**Pod Security Admission (PSA)** — **GA từ 1.25** (đồng thời **PodSecurityPolicy bị gỡ hoàn toàn ở 1.25**; PSP đã deprecated từ 1.21). PSA **có sẵn trong cluster**, enforce bằng **label trên namespace**:
```bash
kubectl label namespace prod pod-security.kubernetes.io/enforce=restricted
kubectl label namespace prod pod-security.kubernetes.io/enforce-version=v1.37
```
3 mức: `privileged` (không hạn chế) | `baseline` (cấm hostPath/hostNetwork/hostPID/privileged, cấm `runAsUser: 0`? — không, baseline cấm **privileged container**, host namespaces, hostPath, và một số capabilities) | `restricted` (**nâng cao nhất**).
**Yêu cầu của `restricted`:**
- `securityContext.runAsNonRoot: true` (và `runAsUser` khác 0)
- `allowPrivilegeEscalation: false`
- `capabilities.drop: ["ALL"]`
- `seccompProfile.type: RuntimeDefault` hoặc `Localhost`
- **không** dùng `privileged`, `hostNetwork`, `hostPID`, `hostIPC`, `hostPath`
- `runAsUser` ≠ 0
- Có thể yêu cầu `seLinux`, `procMount`, `sysctls` mặc định.

**Field-based (không dùng annotation nữa):**
- **`securityContext.appArmorProfile`**: `{type: RuntimeDefault | Localhost | Unconfined}` — **field chính thức từ 1.30** (thay cho annotation `container.apparmor.security.beta.kubernetes.io/<name>` đã deprecated).
- **`securityContext.seccompProfile`**: `{type: RuntimeDefault | Localhost | Unconfined}` — thay cho annotation `seccomp.security.alpha.kubernetes.io/<pod>`.
- `RuntimeDefault` (seccomp) chặn ~50 syscall nguy hiểm/obsolete.

**`readOnlyRootFilesystem: true`**: filesystem gốc của container **read-only** → app không ghi được file (log, tmp) → **phải mount `emptyDir` cho `/tmp`** và ghi log ra stdout. Đây là biện pháp chống tampering hữu hiệu.

**Ngoài PSA** (cần thêm engine): **OPA/Kyverno** để policy tùy biến ( ví dụ: bắt buộc label `team`, chặn image `:latest`, chỉ cho phép registry nội bộ, yêu cầu resource limits, chặn `hostPath`).

**Lưu ý vận hành:** PSA `restricted` **rất dễ** làm app fail (chạy user root, không set seccomp, dùng hostPath) → nên rollout **theo namespace, từ `privileged` → `baseline` → `restricted`**, dùng label `audit`/`warn` trước để đo mức vi phạm:
```bash
kubectl label namespace prod pod-security.kubernetes.io/audit=restricted
kubectl label namespace prod pod-security.kubernetes.io/warn=restricted
```
→ `warn` chỉ **log cảnh báo** (qua `kubectl get events`), `audit` **ghi audit log** — dùng 2 cái này để tìm vi phạm **trước** khi bật `enforce`.

> 🎯 **Bẫy:** Nói "PSA thay PSP" rồi dừng ở đó — thiếu phần quan trọng: PSA chỉ có **3 mức cố định**, **không tùy biến được**; muốn policy tùy biến phải dùng **OPA/Gatekeeper hoặc Kyverno**. Và "PSA chặn được mọi thứ" — **không**, PSA chỉ kiểm tra **Pod spec** lúc admission, không kiểm tra hành vi runtime (không chặn app gọi API server bằng token đã mount).

> 🔍 **Câu hỏi tiếp theo:** App Java của bạn chạy user nào, ghi file ra đâu — làm sao bật `restricted` mà app không chết?

---

**K44.** *Supply chain security: image provenance, digest, cosign, SBOM, SLSA?*
→ **Đáp án:**
**Bài toán:** image trong registry là **code của bạn chạy với quyền cao trong cluster** — nếu registry bị xâm nhập hoặc ai đó push tag `:latest` giả, bạn đang chạy code lạ trên prod.

**Các lớp phòng thủ (thực tế, theo thứ tự ưu tiên):**

1. **Pin theo digest, KHÔNG theo tag:**
```yaml
image: registry.example.com/orders@sha256:3f786850e387550fdab836ed7e6dc881de23001b...   # ← đúng
image: registry.example.com/orders:v1.4.2      # ← tag có thể bị move
```
→ Bảo đảm đúng **image đã kiểm thử** được deploy. `imagePullPolicy: IfNotPresent` (mặc định khi tag cụ thể) hoặc `Always` (mặc định khi tag `:latest`).

2. **Ký & xác thực image (Sigstore/cosign):**
```bash
# ký (CI, dùng keyless OIDC hoặc KMS key)
cosign sign --yes registry.example.com/orders@sha256:...

# xác thực (policy engine: Kyverno/Gatekeeper/ValidatingAdmissionPolicy)
cosign verify --certificate-identity=... --certificate-oidc-issuer=... \
  registry.example.com/orders@sha256:...
```
→ K8s mới có **ValidatingAdmissionPolicy** (`validation.admissionpolicy.k8s.io/v1`, **GA ở 1.30**) — cho phép enforce policy **ngay trong API server**, **không cần** chạy webhook bên ngoài (giảm rủi ro + độ trễ). Đây là cách enforce "chỉ cho phép image đã ký" **không cần Kyverno**.

3. **SBOM** (Software Bill of Materials): sinh bằng `syft`, `trivy`, `cyclonedx-gomod` → **scan lỗ hổng** (Trivy/Grype) theo SBOM → đưa vào CI gate. Và có thể **lưu SBOM cạnh image** (OCI referrer) để truy vết.

4. **Admit policy chặn registry/tag không tin cậy:** Kyverno/Gatekeeper/ValidatingAdmissionPolicy → chỉ cho phép `registry.example.com/*`, cấm `:latest`, cấm `:dev`, cấm image không có digest.

5. **Runtime security:** `readOnlyRootFilesystem`, `runAsNonRoot`, drop capabilities, seccomp/AppArmor (K43) → giảm blast radius khi image đã lọt.

6. **Quản lý quyền image pull:** `imagePullPolicy`, `imagePullSecrets` xoay vòng, registry mirror, quyền push = quyền deploy (nên tách repo `prod` chỉ cho pipeline deploy).

**SLSA** (Supply-chain Levels for Software Artifacts) — framework của Google/OpenSSF về provenance:
- **SLSA L1–L2**: có provenance (build record) nhưng chưa chống tampering.
- **SLSA L3**: provenance **được ký** (attestation) → bảo đảm artifact đến từ pipeline đã xác định.
- **SLSA L4**: build chạy trong **isolated, hermetic** environment → mục tiêu "tamper-resistant".
→ Áp dụng: dùng **GitHub Actions OIDC + Sigstore keyless signing** → artifact có provenance đã ký → policy verify trước khi cho vào cluster.

**Quy trình chuẩn (trả lời ngắn gọn khi bị hỏi):** build trong CI → sinh SBOM → scan → **push kèm digest** → **ký bằng cosign (keyless OIDC)** → deploy manifest **dùng digest** → **ValidatingAdmissionPolicy/Kyverno verify chữ ký** khi admit → audit.

> 🎯 **Bẫy:** "Tag `v1.4.2` là bất biến nên pin tag là đủ" — **không**, tag có thể bị **move/overwrite** (kể cả vô tình). Và "Secret trong registry đã mã hoá là đủ an toàn" — không, credential bị lộ vẫn deploy được code độc hại.

> 🔍 **Câu hỏi tiếp theo:** Bạn làm sao đảm bảo Pod đang chạy đúng image đã ký, khi attacker có thể sửa Deployment?

---

## K11. TROUBLESHOOTING — phần giá trị nhất (K45–K50)

**K45.** *Pod ở trạng thái `Pending` — bạn debug thế nào, các nguyên nhân phổ biến?*
→ **Đáp án:** **Bước 1 (bắt buộc): `kubectl describe pod <name>` → đọc phần `Events:` ở cuối.** Events là nơi **nói thật** lý do; `kubectl get pods` chỉ cho trạng thái.
```
$ kubectl describe pod order-7d9f-abc | tail -20
Status:          Pending
Events:
  Type     Reason              Message
  ----     ------              -------
  Warning  FailedScheduling     0/5 nodes are available: 3 Insufficient cpu,
                                2 node(s) had untolerated taint {node-role.kubernetes.io/gpu=true:NoSchedule}.
```
**Bảng nguyên nhân → cách xử lý:**

| Reason trong Events | Nguyên nhân | Xử lý |
|---|---|---|
| `FailedScheduling` + `Insufficient cpu/memory` | Node hết tài nguyên theo **requests** | Giảm requests, thêm node, thêm `topologySpreadConstraints`, dùng HPA |
| `FailedScheduling` + `untolerated taint` | Node có taint, Pod không có toleration | Thêm `tolerations`, hoặc `nodeSelector` chọn node khác |
| `FailedScheduling` + `didn't match Pod's node affinity/selector` | Label/selector không khớp node nào | Kiểm tra `kubectl get nodes --show-labels` |
| `FailedScheduling` + `pod has unbound immediate PersistentVolumeClaims` | PVC chưa bind (thường do `Immediate` + sai zone, hoặc chưa có PV) | Dùng `volumeBindingMode: WaitForFirstConsumer`; xem `kubectl describe pvc` |
| `FailedScheduling` + `node(s) didn't match pod topology spread constraints` | Vi phạm `topologySpreadConstraints` (`DoNotSchedule`) | Nới `maxSkew`, thêm node, đổi `whenUnsatisfiable: ScheduleAnyway` |
| `FailedScheduling` + `preemption: 0/5 nodes are available: preemption would violate pod's disruption budget` | Pod ưu tiên cao bị **PDB chặn** | Nới PDB hoặc giảm priority |
| `FailedAttachVolume` / `MultiAttachError` | Volume RWO bị mount ở 2 node khác nhau; quota vùng hết | Kiểm tra zone, `kubectl describe pvc` |
| `FailedMount` | Secret/ConfigMap **không tồn tại** hoặc sai tên | `kubectl get secret <name>` |

**Nếu Pod `Pending` nhưng `NODE` đã được gán** → không còn là scheduling issue → sang K46/K47 (container không chạy được).

**Thứ tự kiểm tra nhanh:**
```bash
kubectl get pod -o wide                     # NODE, STATUS, RESTARTS
kubectl describe pod <name> | grep -A20 Events
kubectl get nodes -o wide                    # STATUS Ready, phân bố zone
kubectl get pvc                             # Bound?
kubectl get events --sort-by=.lastTimestamp | tail -20
```
> 🎯 **Bẫy:** Bỏ qua Events và đoán ("chắc thiếu RAM") — Events nói chính xác. Và nghĩ `Pending` luôn là "chờ schedule" — **không**, `Pending` còn xảy ra khi volume chưa attach được, image chưa pull được (`ContainerCreating` là khi đã schedule nhưng chưa start).

> 🔍 **Câu hỏi tiếp theo:** Pod `Pending` với `0/5 nodes are available: 3 Insufficient cpu` — bạn xử lý thế nào mà không tăng chi phí?

---

**K46.** *Pod ở `CrashLoopBackOff` — nguyên nhân và cách debug? Phân biệt với `OOMKilled`?*
→ **Đáp án:** `CrashLoopBackOff` = container **thoát liên tục**, kubelet **giãn cách** restart: **10s → 20s → 40s → 80s → … tối đa 5 phút**.

**Thứ tự debug (đúng, nhanh):**
```bash
kubectl describe pod <name>                      # → Last State: Terminated + Reason + Exit Code
kubectl logs <name> --previous                  # ← LOG CỦA LẦN CHẠY TRƯỚC (then chết)
kubectl logs <name> -c <container> --previous   # nếu pod nhiều container
kubectl get pod <name> -o jsonpath='{.status.containerStatuses[*].lastState}' | jq
```
**`kubectl logs --previous` là bước then chốt**: `kubectl logs` thường cho log của container **đang chạy hiện tại** (trống, vì nó vừa restart) → phải có `--previous` mới thấy log **trước khi crash** (stack trace, exception, OOM).

**Đọc `lastState`:**
```
Last State:  Terminated
  Reason:    Error          ← lỗi app (exit code khác 0 do app tự thoát)
  Exit Code: 1
  Signal:    0
```
```
Last State:  Terminated
  Reason:    OOMKilled     ← vượt memory limit → kernel OOM killer
  Exit Code: 137           ← 128 + 9 (SIGKILL)
```
```
Last State:  Terminated
  Reason:    Error
  Exit Code: 137           ← cũng là SIGKILL nhưng KHÔNG phải OOM
                             → thường do liveness probe fail → kubelet SIGKILL
                             → hoặc hết terminationGracePeriodSeconds khi thoát chậm
```

**Ma trận exit code hay hỏi:**
| Exit code | Nghĩa | Nguyên nhân thường gặp |
|---|---|---|
| `0` | OK | container chạy xong bình thường (Job) |
| `1` | App error | exception, config sai, DB không kết nối được |
| `2` | App error | lỗi app khác / dùng cho shell misuse |
| `126` | Không execute được | file không có quyền thực thi, sai `command` |
| `127` | Không tìm thấy command | **sai `command`/`args`**, image không có binary đó |
| `137` | SIGKILL | **OOMKilled**, liveness kill, hoặc hết grace period |
| `139` | SIGSEGV | segfault native (JVM crash, native lib) |
| `143` | SIGTERM | thoát graceful do SIGTERM |

**OOMKilled — xử lý:**
1. Tăng `resources.limits.memory` (và `requests.memory`).
2. **Giảm heap của JVM**: `-Xmx` **phải nhỏ hơn** memory limit. Container limit tính **cả RSS của tất cả thread + direct buffer + metaspace + page cache**. Quy tắc: `-Xmx ≈ 60–70%` của limit (VD limit 2Gi → `-Xmx1400m`).
3. Tìm **memory leak** (heap dump: `-XX:+HeapDumpOnOutOfMemoryError`, JFR, Micrometer/Metrix).
4. Kiểm tra **cache không giới hạn** ( Caffeine/Guava cache, connection pool).
5. Sử dụng **container-aware** cho JVM: `-XX:MaxRAMPercentage=70` (JVM 10+) hoặc `-XX:MaxRAM=` cho Java 8.

**Liveness fail gây CrashLoopBackOff (case hay bị nhầm):** app **không chết** nhưng liveness probe fail (vd `/health` check DB chậm > `timeoutSeconds: 1`) → kubelet kill → app restart → lại fail → **CrashLoopBackOff**. Dấu hiệu: `lastState.Exit Code = 137` **và** `Reason: Error` (không phải OOMKilled) + logs không có exception. → **Sửa probe**, không phải sửa app.

> 🎯 **Bẫy:** Chạy `kubectl logs <pod>` rồi thấy **rỗng** và kết luận "app không log gì" — phải thêm **`--previous`**. Và coi mọi exit 137 là OOM — **sai**, 137 còn là liveness kill. Và nói "OOMKilled thì tăng memory limit" mà không kiểm tra heap JVM có set chưa — limit tăng mà heap vẫn cũ thì vẫn OOM.

> 🔍 **Câu hỏi tiếp theo:** App Spring Boot bị OOMKilled dù `-Xmx512m` với limit 1Gi — bạn kiểm tra gì thêm? (direct memory/`-XX:MaxDirectMemorySize`, metaspace, thread stack `-Xss`, số thread, page cache, `cgroup v1 vs v2`)

---

**K47.** *`ImagePullBackOff` / `ErrImagePull` / `CreateContainerConfigError` — nguyên nhân và cách xử lý?*
→ **Đáp án:**

**A. `ImagePullBackOff` / `ErrImagePull`** — kubelet không pull được image, retry **với backoff** (10s → 20s → …).
```bash
kubectl describe pod <name> | grep -A5 Events
# Failed to pull image "registry/x:1.0": failed to resolve reference ...
# ErrImagePull / ImagePullBackOff
```
| Nguyên nhân | Cách kiểm tra / xử lý |
|---|---|
| **Sai tag / image không tồn tại** | `docker manifest inspect <image>` / `crane ls <repo>`; kiểm tra registry |
| **Image private, thiếu credential** | `kubectl get secret <pull-secret>` (type phải là `kubernetes.io/dockerconfigjson`); kiểm tra `imagePullSecrets` ở **Pod** và ở **ServiceAccount** |
| **Sai tên secret** | Secret phải tồn tại **trong cùng namespace** của Pod |
| **Registry rate limit** (Docker Hub pull limit) | `toomanyrequests` → dùng mirror/EKS/ECR, tăng quota |
| **NetworkPolicy chặn** egress tới registry | Xem NetworkPolicy egress rule; thêm `ipBlock` cho registry |
| **DNS không resolve registry** | Kiểm tra CoreDNS; `nslookup <registry>` trong Pod |
| **Registry trong mạng nội bộ / VPN hỏng** | Kiểm tra route, `NO_PROXY`/`HTTP_PROXY` |

**B. `CreateContainerConfigError`** — **không pull image**, mà là **không tạo được container config**:
```
Error: CreateContainerConfigError
failed to create container config: secret "db-credentials" not found
```
→ **Secret/ConfigMap được tham chiếu không tồn tại** (sai tên, sai namespace, hoặc bị xoá sau khi Pod tạo). Kiểm tra: `kubectl get secret,configmap -n <ns> | grep <name>`. Cũng có thể do **key không tồn tại** trong Secret (thiếu key) → `CreateContainerConfigError` với message khác.

**C. `CreateContainerError`** — lỗi khi khởi tạo container (ví dụ mount volume fail, `command` không hợp lệ).

**D. `RunContainerError`** — container start fail (thường do `command`/`args` sai, image không có binary).

> 🎯 **Bẫy:** Nghĩ `ImagePullBackOff` luôn là "sai tag" — có thể do **thiếu `imagePullSecret`** (rất phổ biến với private registry/EKS), hoặc **NetworkPolicy egress chặn**, hoặc **rate limit**. Và nghĩ `CreateContainerConfigError` liên quan tới image — **không**, nó là **Secret/ConfigMap không tồn tại**.

> 🔍 **Câu hỏi tiếp theo:** Pod dùng private registry ECR và `ImagePullBackOff` — bạn kiểm tra IAM/IRSA thế nào? (IRSA: ServiceAccount annotation `eks.amazonaws.com/role-arn`; node role cần `ecr:GetAuthorizationToken`)

---

**K48.** *Service không route / `Connection refused` bên trong cluster — debug thế nào?*
→ **Đáp án:**
**Quy trình 4 bước:**
```bash
# 1. Service có selector đúng không?
kubectl get svc order-svc -o yaml | grep -A5 selector
kubectl get pods --show-labels | grep order        # label của POD có khớp?

# 2. EndpointSlice có endpoint không? (thay cho Endpoints cũ)
kubectl get endpointslice -l kubernetes.io/service-name=order-svc
kubectl get endpointslice order-svc-abc -o yaml    # xem ports, conditions.ready

# 3. targetPort có khớp port thật của container không?
kubectl get svc order-svc -o jsonpath='{.spec.ports[*]}'
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].ports}'

# 4. Test trực tiếp tới Pod (bypass Service)
kubectl exec -it <pod> -- curl -v http://<podIP>:<targetPort>/health
kubectl port-forward svc/order-svc 8080:80     # test qua Service từ máy dev
```

**Ma trận triệu chứng → nguyên nhân:**

| Triệu chứng | Nguyên nhân | Cách xử lý |
|---|---|---|
| **`Connection refused`** (nhanh) | Service **có** Service IP nhưng **không có endpoint** → kube-proxy cài rule **REJECT** | Kiểm tra selector vs label Pod; Pod có `Ready` không |
| **`Connection refused`** (tới Pod IP) | Container **đang listen sai port** hoặc **đã chết** | So `targetPort` với `containerPort`; check logs |
| **Timeout (chậm) | `externalTrafficPolicy: Local` + Pod ở node khác → bị DROP | Dùng `Cluster` hoặc đảm bảo Pod có mặt trên node |
| **Timeout** | **NetworkPolicy** chặn | Kiểm tra NetworkPolicy ingress |
| **Timeout** | **DNS** không resolve được tên service | `nslookup order-svc` trong Pod |
| **`no route to host`** | Node không có route tới Pod network | Lỗi CNI / kube-proxy |
| **503 từ Ingress** | Ingress không tìm thấy Service/endpoint | Kiểm tra `Ingress` spec + `Service` + endpoint |

**Bẫy rất phổ biến — `targetPort` là TÊN:**
```yaml
ports:
  - name: http
    port: 80
    targetPort: http      # ← tên, KHÔNG phải số
```
→ tên được tra trong `containerPort[].name` của **từng container trong Pod**. Nếu Pod có 2 container và chỉ 1 container khai báo `name: http` → được. Nếu **không container nào** có `name: http` → **Service không có endpoint** (không phải lỗi port!). Ngoài ra: nếu `targetPort` là tên, **mỗi Pod phải khai báo đúng tên**; Service có thể trỏ tới **nhiều port khác nhau** trong cùng 1 Service.

**`publishNotReadyAddresses: true`** trên Service → đưa cả Pod **chưa Ready** vào EndpointSlice (dùng cho StatefulSet có cần DNS ổn định từ đầu).

> 🎯 **Bẫy:** Khi Service không có endpoint, kube-proxy cài rule **REJECT** → client thấy **connection refused ngay lập tức**, **không phải timeout** → suy ra được "không có backend" chứ không phải "mạng chậm". Ngược lại, timeout thường là **NetworkPolicy/DNS/externalTrafficPolicy**, không phải thiếu endpoint.

> 🔍 **Câu hỏi tiếp theo:** `externalTrafficPolicy: Local` khác `Cluster` như thế nào, khi nào nên dùng?

---

**K49.** *Request chậm / latency tăng trong cluster — các nguyên nhân ở tầng hạ tầng?*
→ **Đáp án:** 4 nhóm nguyên nhân, check theo thứ tự:

**1. DNS là bottleneck (rất phổ biến):**
- CoreDNS là **Deployment mặc định 2 replica** → quá tải khi cluster có **hàng nghìn Service** hoặc app resolve quá nhiều (mỗi `ndots` search = 1–5 query).
- Triệu chứng: latency **tăng đột ngột theo "bậc thang"**, không phải tăng đều; `kubectl top pod -n kube-system` thấy CoreDNS CPU cao.
- Xử lý: **tăng replica CoreDNS**, bật **NodeLocal DNSCache** (`nodelocaldns`), giảm `ndots` xuống 2, dùng `hostAliases` cho tên hot, cache plugin của CoreDNS (`cache` + `prefetch`).

**2. `conntrack` exhausted:**
- Triệu chứng: `dmesg | grep conntrack` → **"nf_conntrack: table full, dropping packet"** → **packet bị drop im lặng** → request **timeout** (không phải refused).
```bash
sysctl net.netfilter.nf_conntrack_max          # mặc định thường 65536 (hoặc 262144)
sysctl net.netfilter.nf_conntrack_count
cat /proc/sys/net/netfilter/nf_conntrack_max
```
- Xử lý: tăng `nf_conntrack_max` (và `nf_conntrack_tcp_timeout_established`, mặc định **432000 s**), giảm số kết nối ngắn hạn, dùng **connection pooling** phía app (HikariCP — `maximumPoolSize` không vượt `maxUnavailable` + `surge`), **HTTP keep-alive** bắt buộc.

**3. `iptables` rules phình to (kube-proxy iptables mode):**
```bash
iptables -t nat -L KUBE-SERVICES -n | wc -l      # số rule
```
- Quy mô **O(số Service × số Endpoint)** → cluster lớn → **CPU spike mỗi lần sync** + latency tăng.
- Xử lý: chuyển **kube-proxy nftables mode** (GA 1.33) hoặc **Cilium eBPF** (`kubeProxyReplacement: true`) → lookup O(1), không phải duyệt rule.

**4. Bão connection / không có connection pool:**
- App Java mở connection mới cho mỗi request → hết **ephemeral port** (`net.ipv4.ip_local_port_range` mặc định 32768–60999 → ~28k port) → `TIME_WAIT` chồng → lỗi `cannot assign requested address`.
- Xử lý: **HikariCP** (`maximum-pool-size`, `minimum-idle`, `connection-timeout`), `keep-alive`, HTTP client có connection pool (Java 11+ `HttpClient` mặc định đã pool).

**Công cụ chẩn đoán:**
```bash
kubectl top pods -A --sort-by=cpu                   # ai đang ăn CPU
kubectl top nodes
kubectl get --raw "/apis/metrics.k8s.io/v1beta1/nodes" | jq
ss -s                                            # số socket, TIME_WAIT
```
→ Với **Cilium**: `cilium status`, `cilium bpf lb list`, `hubble observe` ( quan sát flow L7) — rất mạnh để tìm bottleneck mạng.

> 🎯 **Bẫy:** Mọi "request chậm" đều quy về app → **sai**. Trước khi micro-optimize app, hãy loại trừ **DNS / conntrack / iptables rule** (tầng cluster). Và "conntrack đầy thì báo lỗi rõ ràng" — **không**, kernel **drop packet im lặng** → triệu chứng là **timeout**, dễ bị quy nhầm cho lỗi app.

> 🔍 **Câu hỏi tiếp theo:** `nf_conntrack_max` nên đặt bao nhiêu? Công thức tính dựa trên gì?

---

**K50.** *Pod kẹt `Terminating` lâu, Node `NotReady`, `Evicted`, `kubectl exec` lỗi — chẩn đoán?*
→ **Đáp án:**

**A. Pod kẹt `Terminating`:**
```bash
kubectl get pod <name> -o jsonpath='{.metadata.deletionTimestamp} {.metadata.finalizers}'
kubectl describe pod <name> | grep -A10 Events
```
Nguyên nhân:
1. **`preStop` hook đang chạy lâu** (VD `sleep 600`) → kubelet chờ hết `terminationGracePeriodSeconds`.
2. **Finalizer chưa được xoá** (VD `kubernetes.io/pvc-protection`, `foregroundDeletion`) → API server chờ controller xử lý.
3. **Volume chưa unmount được** (NFS mount treo, CSI node-driver-registrar chết) → kubelet bị block.
4. **Node NotReady** → kubelet không nhận lệnh delete → Pod treo (cần `kubectl delete pod --force --grace-period=0` — **mất dữ liệu chưa flush**, chỉ dùng khi node đã chết).
→ `kubectl delete pod <name> --grace-period=0 --force` (cẩn trọng: bỏ qua `preStop` và SIGTERM → mất request đang xử lý).

**B. Node `NotReady`:**
```bash
kubectl describe node <node>
kubectl get nodes
```
→ Events thường thấy: **"Kubelet stopped posting node status"** (heartbeat mất > `node-monitor-grace-period` mặc định **40 s**).
Nguyên nhân: kubelet chết (OOM của kubelet), **disk pressure** (`DiskPressure=True` → kubelet bị chặn evict), CNI lỗi, kernel/network issue, VM bị suspend.
→ Khi node `NotReady`: kubelet tự thêm taint **`node.kubernetes.io/not-ready:NoExecute`** → Pod bị **evict** (sau `pod-eviction-timeout` mặc định **300 s**) → workload dịch node khác.
→ **Debug**: SSH/console vào node → `journalctl -u kubelet`, `df -h` (disk), `df -i` (inode), `free -h`, `dmesg | grep -i oom`.

**C. Pod `Evicted`:**
```
Status:  Evicted
Reason:  The node was low on resource: ephemeral-storage.
```
→ **ephemeral-storage** (disk) hoặc memory. `kubectl describe pod` cho biết chính xác.
→ Xử lý: `kubectl get node <n> -o jsonpath='{.status.conditions}'`, dọn disk (`/var/lib/kubelet`, image cũ), đặt `ephemeral-storage` requests/limits, dùng `emptyDir.sizeLimit` để chặn Pod ghi quá nhiều vào disk.

**D. `kubectl exec` lỗi:**
| Lỗi | Nguyên nhân |
|---|---|
| `container not found` | Pod nhiều container → phải chỉ định `-c <name>` |
| `unable to upgrade connection: container not found` / `OCI runtime exec failed: exec failed: unable to start container process: exec: "sh": executable file not found` | **Image không có shell** (distroless, `scratch`) → dùng `kubectl debug` với image có shell (nicolaka/netshoot, busybox) |
| `error executing command in container: ... "sh": not found` | Tương tự — image không có `sh` |
| `command terminated with exit code 126/127` | Sai `command`/`args` bị override khi tạo Pod |
| `error: unable to upgrade connection: container ... is not running` | Container **đang dừng** (đã exit) → dùng `kubectl logs --previous` thay vì exec |
| `container "x" is waiting to start: ContainerCreating` | Pod chưa start → đợi hoặc debug ở K45/K47 |

**`kubectl debug` (ephemeral container) — cách đúng để debug container không có shell:**
```bash
kubectl debug -it <pod> -c <container> --image=nicolaka/netshoot --target=<container>
```
→ tạo **ephemeral container** trong Pod đang chạy, **dùng chung network namespace** với container target → `nsenter` vào đúng process, `tcpdump`, `curl`, `ss` đều dùng được. (Ephemeral container **không** restart và **không** tính vào resource của Pod.)

> 🎯 **Bẫy:** Nghĩ Pod `Evicted` là do memory → thường là **disk (ephemeral-storage)**. Và "force delete Pod là an toàn" — **không**, bỏ qua `preStop`/SIGTERM → mất dữ liệu chưa flush và mất graceful shutdown.

> 🔍 **Câu hỏi tiếp theo:** Node `NotReady` giữa lúc deploy — bạn xử lý incident này như thế nào (thứ tự hành động)?

---

## K12. Bảng: "câu hỏi nào hỏi khi nào" (triage 2 phút)

**Nguyên tắc dẫn:** dùng bảng này để **chẩn đoán trước khi trả lời** — triệu chứng → nguyên nhân → câu hỏi K tương ứng → lệnh xác nhận. Trong phỏng vấn, người phỏng vấn thường **cho triệu chứng** và hỏi "bạn debug thế nào?" — bảng này là câu trả lời chuẩn.

| # | Triệu chứng bạn thấy | Nguyên nhân có xác suất cao nhất | **Câu hỏi** | Lệnh xác nhận (chạy đầu tiên) | Lệnh xử lý |
|---|---|---|---|---|---|
| 1 | Pod `Pending` | Không đủ tài nguyên / taint / PVC chưa bind | **K45** | `kubectl describe pod \| grep -A20 Events` | Tăng node / giảm requests / thêm toleration / `WaitForFirstConsumer` |
| 2 | Pod `CrashLoopBackOff` | App lỗi, config sai, OOM, liveness sai | **K46** | `kubectl logs <pod> --previous` | Sửa app/probe/memory (xem exit code) |
| 3 | `OOMKilled` | Heap JVM > limit, memory leak | **K46** | `kubectl get pod -o jsonpath='{..lastState}'` | `-Xmx` ≤ 70% limit, `MaxRAMPercentage`, tăng limit |
| 4 | `ImagePullBackOff` / `ErrImagePull` | Sai tag, thiếu `imagePullSecret`, rate limit, NetworkPolicy | **K47** | `kubectl describe pod \| grep -i pull` | Sửa tag / tạo pull secret / mở egress |
| 5 | `CreateContainerConfigError` | Secret/ConfigMap không tồn tại | **K47** | `kubectl get secret,cm -n <ns>` | Tạo/tái tạo Secret, đúng tên & namespace |
| 6 | `Connection refused` khi gọi Service | Service **không có endpoint** (selector lệch, Pod chưa Ready) | **K48** | `kubectl get endpointslice -l kubernetes.io/service-name=<svc>` | Sửa selector / label / targetPort |
| 7 | Timeout khi gọi Service | NetworkPolicy, `externalTrafficPolicy: Local`, DNS | **K48** | `kubectl get networkpolicy -n <ns>` | Mở ingress/egress, đổi `externalTrafficPolicy: Cluster` |
| 8 | DNS chậm | CoreDNS quá tải, `ndots` nhiều | **K49** | `kubectl top pod -n kube-system` | Tăng replica CoreDNS, NodeLocal DNSCache, giảm `ndots` |
| 9 | Timeout mà không có lỗi rõ | **conntrack full** (drop im lặng) | **K49** | `dmesg \| grep conntrack`, `sysctl nf_conntrack_max` | Tăng `nf_conntrack_max`, connection pool |
| 10 | Latency tăng khi Service tăng | iptables rules phình (kube-proxy iptables mode) | **K49** | `iptables -t nat -L KUBE-SERVICES -n \| wc -l` | nftables mode (GA 1.33) hoặc Cilium eBPF |
| 11 | Pod kẹt `Terminating` | `preStop` dài, finalizer, volume treo, node chết | **K50** | `kubectl get pod -o jsonpath='{.metadata.finalizers}'` | Rút ngắn `preStop`, xoá finalizer, `--force` khi node chết |
| 12 | Node `NotReady` | kubelet chết, disk pressure, CNI lỗi | **K50** | `kubectl describe node \| grep -A10 Events` | `journalctl -u kubelet`, giải phóng disk, `kubectl cordon` |
| 13 | Pod `Evicted` | Hết **ephemeral-storage** | **K50** | `kubectl describe pod \| grep Reason` | Dọn disk, set `ephemeral-storage` limits |
| 14 | `kubectl exec` lỗi | Image không có shell, container đã dừng, sai `-c` | **K50** | `kubectl get pod -o jsonpath='{.spec.containers[*].name}'` | `kubectl debug --image=netshoot --target=<c>` |
| 15 | Traffic vào pod chưa sẵn sàng | **readiness** probe sai / quá chặt | **K33** | `kubectl describe pod \| grep Readiness` | Tách readiness vs liveness, nới `timeoutSeconds` |
| 16 | Pod restart liên tục | **Liveness** probe fail (timeout 1s) | **K33/K34** | `kubectl describe pod` → `Last State` exit 137 | `timeoutSeconds: 3-5`, dùng `startupProbe` |
| 17 | 5xx tăng sau deploy | Rollout chưa ổn, version không tương thích | **K39/K40** | `kubectl rollout status deploy/x` | `rollout undo`, sửa `maxSurge`, feature flag |
| 18 | Service không đủ pod, "không đủ traffic" | HPA chưa scale (thiếu metrics-server, thiếu requests) | **K36** | `kubectl describe hpa` | Cài metrics-server, set `requests`, `behavior` |
| 19 | Pod không scale dù queue đầy | K8s **không biết** lag | **K38** | `kubectl describe hpa` | KEDA (ScaledObject) hoặc external metric |
| 20 | Volume mount lỗi / `MultiAttachError` | RWO bị mount 2 node, sai zone, quota hết | **K29/K32** | `kubectl describe pvc` | `WaitForFirstConsumer`, `volumeBindingMode`, kiểm tra zone |
| 21 | Pod mới không ổn định sau scale | `requests` sai → QoS thấp, bị evict | **K14** | `kubectl get pod -o jsonpath='{.status.qosClass}'` | Set `requests` (Guaranteed/Burstable) |
| 22 | Deploy bị chặn bởi policy | PSA / Kyverno / ValidatingAdmissionPolicy | **K43** | `kubectl get ns <ns> --show-labels` | Fix spec hoặc nới level PSA (audit trước) |

**Mẹo trả lời trong phỏng vấn (2 phút):**
> "Trước tiên tôi **không đoán** — tôi xem **Events** (`kubectl describe pod`) vì đó là nơi kubelet/scheduler ghi lý do thật. Sau đó tôi **phân loại** theo 4 trạng thái: *chưa được schedule* (Pending) / *đã schedule nhưng container chưa chạy* (ContainerCreating, ImagePullBackOff) / *container chạy rồi chết* (CrashLoopBackOff → đọc `--previous` + exit code) / *chạy nhưng không nhận traffic* (readiness fail → xem EndpointSlice)."

---

## K13. 6 câu hỏi bẫy

> Mỗi câu bẫy ở đây đều là câu **rất dễ trả lời sai** vì nghe hợp lý — hoặc vì ứng viên nhớ **một nửa**. Câu hỏi kiểm tra **chiều sâu**, không phải trí nhớ.

### Bẫy 1 — "Secret trong Kubernetes có được mã hoá không?"
**Cách hỏi:** *"App của bạn cần DB password. Bạn lưu nó trong K8s thế nào? Người khác có đọc được không?"*

| Trả lời SAI | Trả lời ĐÚNG |
|---|---|
| "Secret được mã hoá bằng AES, chỉ service account được đọc" | **Secret chỉ base64-encode, KHÔNG mã hoá.** Bảo vệ thật: **RBAC** hạn chế `get/list` + **EncryptionConfiguration** (KMS) at rest + **External Secrets Operator**/Vault để rotate + không bật `automountServiceAccountToken` nếu app không cần API server. |

**Điểm cộng:** nói rõ "base64 là **encoding**, không phải **encryption**" và nêu 3 lớp bảo vệ thật.
*(Xem K26, K28.)*

### Bẫy 2 — "Service và Ingress khác nhau thế nào?"
**Cách hỏi:** *"User gọi `https://shop.vn/orders` — request đi qua những thành phần nào? Service load balance thế nào?"*

| Trả lời SAI | Trả lời ĐÚNG |
|---|---|
| "Ingress load balance traffic giữa các Pod, Service thì map DNS" | **Service = L4** (DNAT theo label selector, qua EndpointSlice); **Ingress = L7** (path/host routing) và **cần Ingress Controller**; **Ingress không load balance giữa các Pod** — nó chỉ route tới 1 Service. Và **Service không phải DNS** (trừ headless). |

**Điểm cộng:** vẽ được chuỗi Client → LB/Ingress Controller → Service → EndpointSlice → Pod.
*(Xem K19, K20.)*

### Bẫy 3 — "Liveness và readiness khác nhau thế nào?"
**Cách hỏi:** *"App của bạn cần 40 giây để warm up. Bạn cấu hình probe thế nào?"*

| Trả lời SAI | Trả lời ĐÚNG |
|---|---|
| "Dùng chung 1 endpoint `/health` cho cả liveness và readiness, set `initialDelaySeconds: 60`" | **Sai về bản chất**: liveness = "còn sống" (restart khi fail), readiness = "sẵn sàng nhận traffic" (gỡ khỏi endpoint, **không** restart). Dùng **chung** path là lỗi phổ biến nhất. Đúng: `startupProbe` (dung sai lỗi 300 s) + liveness chỉ kiểm tra tiến trình sống + readiness kiểm tra dependency. |

**Điểm cộng:** nêu **hậu quả khác nhau** (restart vs bỏ khỏi endpoint) chứ không chỉ khác định nghĩa.
*(Xem K33, K34.)*

### Bẫy 4 — "Pod không thể restart in place — vậy làm sao deploy không gián đoạn?"
**Cách hỏi:** *"Rollout version mới, traffic có bị gián đoạn không?"*

| Trả lời SAI | Trả lời ĐÚNG |
|---|---|
| "Không, vì K8s restart Pod in place" | **Pod không restart in place** — Pod bị xoá thì tạo **Pod mới** (IP mới). Không gián đoạn là nhờ **rolling update tạo Pod mới TRƯỚC** (`maxSurge`), chỉ terminate Pod cũ khi Pod mới **Ready** — tức là **readiness probe đúng** mới là thứ bảo đảm zero-downtime, chứ không phải cơ chế restart. |

**Điểm cộng:** phân biệt rõ **container restart** (cùng Pod, cùng IP) vs **Pod replacement** (Pod mới, IP mới).
*(Xem K7, K13, K39.)*

### Bẫy 5 — "HPA scale được xuống 0 Pod không? K8s có tự scale theo độ trễ consumer Kafka không?"
**Cách hỏi:** *"Consumer Kafka của bạn bị tụt hàng lúc 10h sáng. Bạn xử lý thế nào?"*

| Trả lời SAI | Trả lời ĐÚNG |
|---|---|
| "Bật HPA theo CPU, K8s sẽ tự scale" | **HPA không scale về 0** (`minReplicas` ≥ 1) và **K8s không có khái niệm "lag"** — lag là **custom/external metric**. Cần: expose lag → **prometheus-adapter** (HPA theo external metric) hoặc **KEDA** (ScaledObject, `minReplicaCount: 0` = scale-to-zero, `lagThreshold`, `cooldownPeriod`). |

**Điểm cộng:** phân biệt 3 tầng scale: **HPA** (ngang, Pod) / **VPA** (dọc, resource của Pod) / **Cluster Autoscaler + Karpenter** (ngang, Node). Và nói rõ **K8s không tự biết** cái gì là "queue depth".
*(Xem K36, K37, K38.)*

### Bẫy 6 — "NetworkPolicy mặc định của cluster bạn là gì?"
**Cách hỏi:** *"Team bảo mật nói đã bật NetworkPolicy để chặn service A gọi service B. Bạn xác nhận?"*

| Trả lời SAI | Trả lời ĐÚNG |
|---|---|
| "NetworkPolicy mặc định chặn mọi thứ, chỉ cho phép khi có rule cho phép" | **Mặc định là ALLOW-ALL** — không có Policy nào = mọi Pod giao tiếp tự do. NetworkPolicy là **allow-list**, chỉ bắt đầu chặn khi có Policy; và nó **chỉ được enforce nếu CNI hỗ trợ** (Calico/Cilium — Flannel không). Ngoài ra cần **cả ingress lẫn egress** để khóa hoàn toàn. |

**Điểm cộng:** nói thêm **không** áp dụng cho traffic từ ngoài vào Pod và cho Pod → external IP (trừ khi có egress rule), và rủi ro khi chuyển từ "không policy" sang "có policy" — traffic bị cắt đột ngột nếu thiếu rule.
*(Xem K23, K24.)*

---

## Phụ lục: các claim về phiên bản đã verify (30/11/2026)

| Claim | Giá trị | Nguồn |
|---|---|---|
| Kubernetes mới nhất | **v1.37.3** (25/11/2026); **v1.37.2** (28/10/2026) | github.com/kubernetes/kubernetes/releases |
| Minor đang hỗ trợ | **1.37** (EOL 28/10/2027), **1.36** (EOL 28/06/2027), **1.35** (EOL 28/02/2027) | kubernetes.io/releases |
| Minor 1.37 "Garhwal" | phát hành **26/08/2026**; 1.38 dự kiến **16/12/2026** (beta.0 từ 06/11/2026) | kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release |
| cgroup v1 | `failCgroupV1` **true mặc định từ 1.35**; 1.37 **không thay đổi**; gỡ code **không sớm hơn 1.38** (KEP-5573) | kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release + sig-release discussion #3051 |
| DRA (Dynamic Resource Allocation) | core **GA ở 1.34**; docs ghi "stable since v1.35"; 1.37 có thêm DRA update (PCIe root alpha ở 1.35) | kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/ + docs/concepts/resource-management/dynamic-resource-allocation |
| Native sidecar (`initContainers[].restartPolicy: Always`) | alpha **1.28** → beta **1.29** → **GA 1.33** | kubernetes.io/blog/2025/04/23/kubernetes-v1-33-release/ + cloudnativenow.com |
| `securityContext.appArmorProfile` / `seccompProfile` | **field chính thức từ 1.30**, thay annotation cũ | kubernetes.io/docs/tasks/configure-pod-container/security-context/ |
| ServiceAccount token | không auto-create Secret từ **1.24**; **1.33** thêm `jti` vào bound token; **1.34** SA-token cho image pull → **beta** | kubernetes.io/blog/2025/09/03/kubernetes-v1-34-sa-tokens-image-pulls-beta/ + KEP-2799 |
| Pod Security Admission | **GA 1.25**; **PodSecurityPolicy bị gỡ ở 1.25** (deprecated từ 1.21) | kubernetes.io/blog/2022/08/25/pod-security-admission-stable/ |
| Gateway API | v1.0 **GA** 11/2023; hiện spec **v1.7**; v1.5 (27/02/2026) chuyển nhiều feature sang Stable | gateway-api.sigs.k8s.io + thenewstack.io |
| API bị gỡ | **1.25**: `batch/v1beta1` CronJob, `discovery.k8s.io/v1beta1` EndpointSlice, `policy/v1beta1` PDB, `autoscaling/v2beta1` HPA, `policy/v1beta1` PSP, `node.k8s.io/v1beta1` RuntimeClass, `events.k8s.io/v1beta1` · **1.26**: `autoscaling/v2beta2` HPA, `flowcontrol…/v1beta1` · **1.27**: `storage.k8s.io/v1beta1` CSIStorageCapacity · **1.32**: `flowcontrol…/v1beta3` | kubernetes.io/docs/reference/using-api/deprecation-guide/ |
| `PodSchedulingReadiness` (`spec.schedulingGates`) | alpha **1.26** → beta **1.27** → **GA 1.30** (gate `PodSchedulingReadiness`) | kubernetes.io/docs/concepts/scheduling-eviction/pod-scheduling-readiness/ + blog/2024/04/17/kubernetes-v1-30-release |
| `matchLabelKeys` + `nodeAffinityPolicy`/`nodeTaintsPolicy` | beta **1.27** → **GA 1.33** (gate `NodeInclusionPolicyInPodTopologySpread`) | blog/2023/04/17/fine-grained-pod-topology-spread-features-beta/ + feature-gates reference 1.33 |
| Service `trafficDistribution` | `PreferClose` deprecated từ **1.33**; `PreferSameZone`/`PreferSameNode`: alpha **1.33** → beta **1.34** → **stable 1.35** | KUBI blog (KEP-3015) + kubernetes.io/blog/2025/02/28/nftables-kube-proxy |
| kube-proxy nftables mode | alpha **1.29** → beta **1.31** (bật mặc định) → **GA 1.33** (KEP-3751, kernel ≥ 5.13) | kubernetes.io/blog/2025/02/28/nftables-kube-proxy/ + blog/2024/08/13/kubernetes-v1-31-release |
| kube-proxy IPVS mode | **deprecated từ 1.35**, dự kiến gỡ ở **1.40** | techprovidence.com (theo release notes) |
| EndpointSlice | `discovery.k8s.io/v1` **từ 1.21**; `v1beta1` gỡ ở 1.25 | deprecation-guide + docs |
| HPA | `autoscaling/v2` **từ 1.23**; `v2beta1` gỡ 1.25, `v2beta2` gỡ 1.26 | deprecation-guide |
| CronJob | `batch/v1` **từ 1.21**; `v1beta1` gỡ 1.25 | deprecation-guide |
| PodDisruptionBudget | `policy/v1` **từ 1.21**; `v1beta1` gỡ 1.25 | deprecation-guide |
| VPA | API ổn định **`autoscaling.k8s.io/v1`** (CRD, cài từ repo `kubernetes/autoscaler`, không có sẵn trong cluster) | kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/ |
| KEDA | **CNCF Graduated 22/08/2023**; nhánh **v2.x** (2.17–2.21 trong 2026) | cncf.io/announcements/2023/08/22/… + keda.sh |
| **Giá trị mặc định** probe | `initialDelaySeconds=0`, `timeoutSeconds=1`, `periodSeconds=10`, `successThreshold=1`, `failureThreshold=3` (cả 3 loại) | kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/ |
| **Giá trị mặc định** lifecycle | `terminationGracePeriodSeconds=30`; Deployment `maxUnavailable=25%`, `maxSurge=25%`, `progressDeadlineSeconds=600`, `minReadySeconds=0`, `revisionHistoryLimit=10`; StatefulSet `maxUnavailable=1` (không hỗ trợ surge) | kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/ |

> ⚠️ **Lưu ý cho người chấm:** nếu ứng viên nói một version **khác** các bảng trên (ví dụ "HPA v2beta2 còn dùng được", "PSP còn tồn tại", "nftables GA ở 1.31", "Secret được mã hoá"), đó là dấu hiệu **kiến thức đã lỗi thời** — nhưng **không** phạt nếu ứng viên nói "theo tôi nhớ" và biết cách **verify** (`kubectl api-resources`, release notes). Điểm cần chấm là **bản chất** + **cách xác minh**.

### Nguồn chính
- https://kubernetes.io/releases/ — phiên bản & EOL
- https://github.com/kubernetes/kubernetes/releases — patch mới nhất
- https://kubernetes.io/docs/reference/using-api/deprecation-guide/ — API đã gỡ
- https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/ — giá trị mặc định
- https://kubernetes.io/blog/2026/08/26/kubernetes-v1-37-release/ — release 1.37 "Garhwal"
- https://kubernetes.io/blog/2025/08/27/kubernetes-v1-34-release/ — release 1.34 (DRA GA)
- https://kubernetes.io/blog/2025/04/23/kubernetes-v1-33-release/ — release 1.33 (sidecar GA)
- https://kubernetes.io/blog/2024/04/17/kubernetes-v1-30-release/ — release 1.30 (PSA field, schedulingGates GA)
- https://kubernetes.io/blog/2025/02/28/nftables-kube-proxy/ — nftables mode
- https://kubernetes.io/docs/concepts/scheduling-eviction/pod-scheduling-readiness/ — schedulingGates
- https://kubernetes.io/docs/tasks/configure-pod-container/security-context/ — appArmorProfile/seccompProfile
- https://kubernetes.io/blog/2022/08/25/pod-security-admission-stable/ — PSA GA
- https://kubernetes.io/blog/2025/09/03/kubernetes-v1-34-sa-tokens-image-pulls-beta/ — SA token
- https://kubernetes.io/docs/concepts/workloads/autoscaling/vertical-pod-autoscale/ — VPA
- https://www.cncf.io/announcements/2023/08/22/cloud-native-computing-foundation-announces-graduation-of-kubernetes-autoscaler-keda/ — KEDA graduated

---

# PHẦN 3 — KAFKA (32 câu, đào sâu hơn file 11)

> File `11-kafka-deep-dive.md` giải thích *bản chất*. Phần này là **bank câu hỏi phỏng vấn** theo cùng kiểu bản chất, thiên về góc "nhà tuyển dụng hỏi gì".

## KA1. Producer & accumulator

**KA1.** `KafkaProducer.send()` trả về `Future<RecordMetadata>`. Khi nào callback được gọi, và `RecordMetadata` nói lên điều gì?
→ **Đáp án:** `send()` chỉ **đẩy vào bộ đệm RAM** (`RecordAccumulator`) rồi trả về ngay — không blocking. Sender thread gom theo partition thành batch, nén, gửi tới broker, chờ ack, rồi mới gọi callback. `RecordMetadata` cho biết **partition, offset, timestamp, serialization error nếu có**. `offset` = vị trí trong partition đó, **không phải id toàn cục**.

> 🎯 **Bẫy:** Nhiều người nghĩ `send()` là đã gửi đi. `Future.get()` mới là chờ ack — và `get()` là **blocking**, gọi nó trên hot path là tự tạo bottleneck.

> 🔍 **Câu hỏi tiếp theo:** "Producer bị `BufferExhaustedException` thì do đâu, xử lý sao?"

**KA2.** `buffer.memory` hết thì sao? Producer có mất message không?
→ **Đáp án:** `send()` sẽ **block** tối đa `max.block.ms` (mặc định 60s) chờ bộ nhớ trống. Hết thời gian → `TimeoutException` và `send()` **trả về lỗi** (message chưa vào buffer, nên **không mất** — nhưng bạn phải xử lý lỗi, không được nuốt). Nguyên nhân thường gặp: broker chậm → batch tích tụ trong RAM không drain được, `linger.ms` quá lớn, hoặc `max.request.size` quá nhỏ.

> 🔍 **Câu hỏi tiếp theo:** "Tăng `buffer.memory` có phải lúc nào cũng tốt?"

**KA3.** `linger.ms` và `batch.size` tương tác thế nào?
→ **Đáp án:** Sender gom record vào batch cho tới khi **đạt `batch.size`** hoặc **hết `linger.ms`** kể từ lần gom đầu — cái nào đến trước. `linger.ms` lớn → batch to → throughput ↑, latency ↑. `batch.size` nhỏ → nhiều request hơn → overhead network ↑. (Lưu ý: Kafka 4.0 đổi mặc định `linger.ms` từ `0` → `5` theo KIP-1030.)

> 🎯 **Bẫy:** Nghĩ `batch.size` là "giới hạn cứng" → hiểu sai. Batch **có thể vượt** `batch.size` nếu một record đơn lẻ lớn hơn (giới hạn đó là `max.request.size`).

**KA4.** `delivery.timeout.ms` = 120s nhưng `request.timeout.ms` = 30s. Cả hai cùng có ý nghĩa gì?
→ **Đáp án:** `request.timeout.ms` = timeout cho **một lần request** (sau khi đã gửi). `delivery.timeout.ms` = **tổng thời gian chờ một record được ack**, tính từ lúc `send()` trả về. Khi tổng vượt `delivery.timeout.ms` → record bị **fail** (và nếu `enable.idempotence=true` thì lần retry sau bị coi là vi phạm sequence → có thể lỗi). Kafka **validate** rằng `delivery.timeout.ms >= linger.ms + request.timeout.ms`.

> 🔍 **Câu hỏi tiếp theo:** "Vì sao `delivery.timeout.ms` phải lớn hơn `request.timeout.ms`?"

**KA5.** Producer `close()` khác `flush()` thế nào?
→ **Đáp án:** `flush()` = chặn cho tới khi **mọi record đã gửi xong** (ack đủ), dùng khi bạn cần chắc chắn dữ liệu đã vào Kafka trước khi làm việc khác. `close()` = đóng producer + gọi flush bên trong (chờ tối đa `close.timeout.ms` mặc định 30s). Cả hai đều **dừng nhận record mới**.

> 🎯 **Bẫy:** `close()` với `close.timeout.ms` hết hạn → record chưa gửi được **bị mất**. Nếu dữ liệu quan trọng → **outbox pattern** (bài KF2), đừng trông chờ `flush()`.

## KA2. Ordering, partition, hot key

**KA6.** Key → partition ánh xạ thế nào, và hệ quả với ordering?
→ **Đáp án:** `murmur2(key) % numPartitions` (client tự tính, broker không can thiệp). Số partition là **cố định theo topic** (giảm số partition → phải reassign). Vì vậy **ordering chỉ đảm bảo trong 1 partition** → muốn giữ thứ tự của một thực thể thì **key = id thực thể** (ví dụ `orderId`).

> 🎯 **Bẫy:** Dùng `key = null` (mọi record vào partition ngẫu nhiên) rồi hy vọng Kafka tự sắp thứ tự → **không có ordering toàn cục**. Hoặc tăng partition để tăng parallelism → **phá vỡ ordering của các key cũ**.

**KA7.** Key "nóng" (một khách hàng 100k event/ngày) xử lý sao?
→ **Đáp án:** Mọi record của key đó rơi vào **1 partition** → partition đó nóng, partition khác rảnh. Cách xử lý: (1) **thêm partition** (tăng parallelism, nhưng key vẫn 1 partition — chỉ giúp khi nhiều key khác nhau), (2) **salt key** (`key + "-" + (seq % N)`) → phá vỡ ordering nhưng tăng tải đều, (3) **tách topic** riêng cho key lớn, (4) **pre-partitioned** topic với nhiều partition và điều phối ở tầng app.

> 🔍 **Câu hỏi tiếp theo:** "Nếu buộc phải giữ ordering cho key nóng thì sao?"

**KA8.** `null` key dùng partitioner nào từ Kafka 2.4?
→ **Đáp án:** **Sticky Partitioner** (KIP-480) — thay vì round-robin từng record, nó gom **một lô record** vào **cùng một partition** cho tới khi batch đầy rồi mới đổi partition. → Batch to hơn, throughput ↑, nhưng **record cùng lô sẽ không có ordering theo thời gian** (đây là đánh đổi có chủ đích).

## KA3. ISR, replication, durability

**KA9.** ISR co lại như thế nào, mở rộng ra sao, và ảnh hưởng gì?
→ **Đáp án:** Replica "lạc" (chậm hơn leader quá ngưỡng `replica.lag.time.max.ms`, mặc định 30s) bị **loại khỏi ISR**. Khi bắt kịp → **vào lại ISR**. `acks=all` chỉ chờ ISR. **Đánh đổi:** ISR nhỏ → `acks=all` nhanh hơn nhưng **vùng mất dữ liệu rộng hơn**. Khi broker lại chết, ISR vào lại → latency **tăng vọt** ngay lúc đó (hiện tượng "in-flight request quay lại").

**KA10.** `min.insync.replicas` khác `replication.factor` thế nào — hay nhầm nhất ở đâu?
→ **Đáp án:** `replication.factor` = **số bản sao** (RF=3 → 1 leader + 2 follower). `min.insync.replicas` = **ngưỡng ISR tối thiểu để được phép ghi** khi `acks=all`. RF=3 + min.isr=2 → chịu được 1 broker chết; chết 2 → **từ chối ghi** (fail-safe). Đặt RF=3 mà quên min.isr=2 → `acks=all` **≡** `acks=1` khi ISR co về 1.

> 🎯 **Bẫy:** "Đặt `min.insync.replicas=3` với RF=3 cho chắc" → **sai**: chết 1 broker là **mất toàn bộ khả năng ghi**, availability chết theo. Chọn RF=5, min.isr=3 là cân bằng hơn.

> 🔍 **Câu hỏi tiếp theo:** "Nếu min.isr bị vượt khi topic đang chạy thì sao?"

**KA11.** Unclean leader election — mặc định và hậu quả?
→ **Đáp án:** Mặc định `unclean.leader.election.enable=false` → broker ưu tiên chờ ISR đồng bộ; nếu không còn replica nào trong ISR thì **không có leader** → topic **ghi không được** (availability mất, an toàn giữ). Bật `true` → chọn replica lạc làm leader → **tiếp tục ghi được nhưng có thể mất record**. Đây là lựa chọn **"mất dữ liệu hay mất dịch vụ"**.

**KA12.** `replica.lag.time.max.ms` vs `replica.fetch.max.bytes` — cái nào quyết định replica vào ISR?
→ **Đáp án:** `replica.lag.time.max.ms` (mặc định 30s) là ngưỡng **thời gian**; leader đánh dấu follower "out of sync" khi nó lag quá ngưỡng. `replica.fetch.max.bytes` chỉ giới hạn **kích thước fetch** từ leader. → Để follower bị loại khỏi ISR, tham số thời gian mới quan trọng.

## KA4. Idempotence & transaction

**KA13.** Idempotent producer chống trùng bằng cơ chế nào? Vì sao cần `max.in.flight ≤ 5`?
→ **Đáp án:** Producer giữ **PID** (producer id) + **epoch** (chống zombie) và gán **sequence number tăng dần trong mỗi partition**. Broker giữ **5-tuple** `(producerId, epoch, topic-partition, sequence)` → trùng thì **loại bỏ**, trả về offset cũ. `max.in.flight > 5` là vì khi cần **retry**, thứ tự các batch có thể bị đảo → sequence không còn đơn điệu → broker coi là vi phạm → producer bị lỗi. (Đây là lý do Kafka 3.0 bật idempotence mặc định và **yêu cầu** `acks=all`, `retries > 0`, `max.in.flight ≤ 5`.)

**KA14.** Transaction của Kafka bảo vệ được phía consumer không?
→ **Đáp án:** **Chỉ khi consumer đặt `isolation.level=read_committed`** — mặc định là `read_uncommitted` → consumer đọc được cả record của transaction **đang mở** và **bị abort**. Với `read_committed`, consumer chỉ đọc tới **LSO (Last Stable Offset)** — offset trước record đầu tiên của transaction chưa commit.

> 🎯 **Bẫy:** Nghĩ "producer dùng transaction thì consumer tự động sạch" → sai. Phải **tự** set.

**KA15.** Kafka transaction rollback được thứ đã ghi ra ngoài Kafka không?
→ **Đáp án:** **Không.** Kafka transaction chỉ quản lý **offset** và **record trong Kafka**. Nếu bạn `send()` vào Kafka rồi ghi DB trong cùng "transaction" → không có gì rollback DB được. Đây là lý do cần **outbox pattern** (bài KF2).

**KA16.** `transactional.id` khác `enable.idempotence` ở chỗ nào? Vì sao phải có fencing?
→ **Đáp án:** `enable.idempotence` chỉ chống trùng do **retry trong cùng phiên**. `transactional.id` tạo **transactional producer bền vững qua restart** → broker ghi `__transaction_state` để biết producer nào đang giữ "producer epoch" nào. Nếu app restart với **cùng** `transactional.id`, broker **fence** producer cũ (epoch cũ bị từ chối) → tránh 2 instance cùng id chống lẫn. `transaction.timeout.ms` (mặc định 60s) là thời gian tối đa transaction được phép mở; quá hạn → broker **abort** transaction.

## KA5. Consumer

**KA17.** `enable.auto.commit=true` commit cái gì, và lỗi kinh điển là gì?
→ **Đáp án:** Auto-commit commit **offset của record ĐÃ `poll()` về**, theo chu kỳ `auto.commit.interval.ms` (mặc định 5000ms) — chạy ở **background thread**. Lỗi kinh điển: **commit trước khi xử lý xong** → nếu app crash giữa `poll()` và xử lý xong → offset đã commit → **mất message**. Ngược lại nếu xử lý xong rồi mới commit → **at-least-once** + duplicate.

> 🎯 **Bẫy:** Nhiều team bật auto-commit "cho nhanh" rồi mất dữ liệu. Trả lời đúng phải nói: **manual commit sau khi xử lý xong**, và `enable.auto.commit=false`.

**KA18.** `auto.offset.reset` = `earliest` | `latest` | `none` — khi nào nào?
→ **Đáp án:** Dùng khi consumer group **chưa có offset** (mới, hoặc offset đã bị xóa/hết retention). `earliest` = đọc từ đầu log (dùng cho replay, backfill); `latest` = đọc từ cuối (chỉ xử lý dữ liệu mới — mặc định); `none` = **throw exception** nếu không có offset (an toàn cho pipeline không được bỏ sót). → **`latest` mặc định là cực kỳ dễ gây mất dữ liệu khi deploy lần đầu.**

**KA19.** Consumer chậm hơn producer → Kafka làm gì? Có tự cảnh báo không?
→ **Đáp án:** **Không.** Kafka **không** báo lỗi cho consumer chậm. Nó chỉ (a) tích tụ **lag**, (b) giữ message theo **retention** → quá tuổi thì **xoá** → mất dữ liệu. → Vì vậy phải **tự giám sát lag** (`kafka-consumer-groups.sh --describe`), và có **alert theo consumer lag** (đây cũng là lý do KEDA dùng lag làm metric để scale).

> 🔍 **Câu hỏi tiếp theo:** "Bạn sẽ cấu hình alert lag thế nào để không bị bão/thưa?"

**KA20.** `max.poll.records` đặt lớn quá thì sao?
→ **Đáp án:** Mỗi lần `poll()` trả về nhiều record → bạn xử lý lâu → tổng thời gian xử lý vượt `max.poll.interval.ms` (300s) → coordinator coi consumer là **chết** → **kick khỏi group** → rebalance → consumer mới lại poll → vượt → **vòng lặp kick/rebalance** → hỏng. Fix: giảm `max.poll.records`, tách việc nặng sang thread pool, tăng `max.poll.interval.ms`, hoặc dùng **static membership** (`group.instance.id`).

**KA21.** 3 tham số dễ nhầm: `session.timeout.ms` vs `max.poll.interval.ms` vs `heartbeat.interval.ms`?
→ **Đáp án:** `heartbeat.interval.ms` (3s) = nhịp gửi heartbeat. `session.timeout.ms` (45s) = broker coi member **chết** nếu **không nhận được heartbeat** (lỗi mạng tạm thời, GC pause ngắn). `max.poll.interval.ms` (300s) = broker coi member chết nếu **không gọi `poll()`** (app bị kẹt trong xử lý, deadlock, hay quá chậm). → Nếu không gọi `poll()`, heartbeat vẫn được gửi bởi background thread → **chỉ `max.poll.interval.ms` mới bắt được** lỗi "xử lý quá chậm".

## KA6. Consumer group & rebalance

**KA22.** Eager vs Cooperative rebalance — khác nhau gì, khi nào nào?
→ **Đáp án:** **Eager** (Range/RoundRobin): khi có thay đổi → **dừng toàn bộ consumer** (stop-the-world), revoke hết partition, tính lại assignment, rồi mới poll lại. Đơn giản nhưng **mọi consumer đều dừng** mỗi lần rebalance. **Cooperative** (`CooperativeStickyAssignor`): chỉ **revoke partition của chính nó** rồi **incremental assign**, giữ nguyên partition của thành viên không đổi → **giảm "stop the world"**. Đánh đổi: eager dễ hiểu, cooperative phức tạp hơn (nhiều vòng rebalance hơn) nhưng **phù hợp cluster lớn**.

**KA23.** Consumer group coordinator hoạt động thế nào? `__consumer_offsets` lưu gì?
→ **Đáp án:** Coordinator = **một broker** được chọn bằng `hash(groupId) % numPartitions(__consumer_offsets)` → mọi member của group nhắn tin qua broker đó (heartbeat, sync/heartbeat request). Topic `__consumer_offsets` là **compacted** topic, key = `(groupId, topic, partition)`, value = offset đã commit → giữ **offset mới nhất** của mỗi partition, xóa bản cũ. RF mặc định 50, `offsets.topic.replication.factor` mặc định 3.

> 🎯 **Bẫy:** Nói "50 replication factor" → sai; 50 là **số partition**.

**KA24.** Static membership (`group.instance.id`) giải quyết vấn đề gì?
→ **Đáp án:** Khi 1 pod restart, mặc định nó được coi là **member mới** → rebalance toàn group (với group lớn = đau). `group.instance.id` (unique theo instance) cho phép broker **nhận diện lại member cũ** → chỉ **fencing** member cũ (tránh 2 instance cùng id chạy song song) mà **không** rebalance. Đánh đổi: phải bảo đảm `group.instance.id` **duy nhất** — nếu 2 pod dùng chung id → **fence nhầm**.

## KA7. Storage, retention, compaction

**KA25.** Compaction hoạt động thế nào, tombstone là gì?
→ **Đáp án:** Compaction giữ lại **record mới nhất cho mỗi key** trong segment (dùng "cleaner" chạy nền). Tombstone = record có **value = null** → là lệnh "**xoá hẳn key**" (giữ lại tombstone trong `delete.retention.ms` để mọi replica đều thấy). Điểm cốt lõi: **compaction KHÔNG xoá tombstone ngay** → nếu consumer dùng `read_committed` và bị trễ, nó có thể đọc **tombstone cũ** và xoá nhầm state. Vì vậy `cleanup.policy=compact` **không** giảm disk ngay.

**KA26.** `log.retention.hours` vs `log.retention.bytes` vs `retention.ms` — khác nhau?
→ **Đáp án:** Retention xoá theo **cả thời gian và dung lượng** (xoá cái nào đến trước), nhưng xoá **theo segment** → file segment bị xoá **cả** khi **toàn bộ** record trong nó đã hết hạn → không thể xoá chính xác từng giây. `log.retention.hours` (broker default) vs `retention.ms` (topic override). Bản chất: **Kafka không xoá theo record, nó xoá theo segment**.

**KA27.** Tại sao Kafka không dùng `mmap`?
→ **Đáp án:** Vì Kafka dựa vào **OS page cache** để điều khiển cache và flush, và cần **cấp phát liên tục** (sequential write) + **zero-copy** (`sendfile` khi follower fetch từ leader) — `mmap` làm khó kiểm soát flush và gây tranh chấp page cache với process khác. Trade-off: đọc file phải copy từ page cache → tốn CPU hơn mmap nhưng **an toàn hơn về consistency**.

## KA8. Kafka Streams & Connect

**KA28.** `processing.guarantee=exactly_once` trong Kafka Streams hoạt động thế nào?
→ **Đáp án:** Dựa trên **transaction của Kafka**: input topic → state store local (RocksDB) → **changelog topic** (để phục hồi state) → output topic, tất cả trong **một transaction**; offset commit cũng nằm trong transaction đó. Khi restart → đọc changelog để khôi phục state → **không** xử lý lại. Phạm vi: **chỉ trong Kafka**, và **không** bao phủ side-effect ra ngoài (gọi HTTP, ghi DB ngoài).

**KA29.** Kafka Connect khác Kafka Streams ở chỗ nào?
→ **Đáp án:** **Connect = di chuyển dữ liệu** (source → sink: DB → Kafka, Kafka → ES, Kafka → S3). **Streams = xử lý logic** (aggregate, join, window, transform) trong stream. Connect dùng **connector plugin**, chạy **distributed worker** theo consumer group, offset lưu trong topic `connect-offsets` (→ **exactly-once cho connector** theo KIP-618 với Kafka 4.x). Streams là **thư viện nhúng vào app** của bạn.

## KA9. Vận hành & đào sâu

**KA30.** Kafka chậm — quy trình chẩn đoán?
→ **Đáp án:** (1) **Lag theo partition** — nếu 1 partition nóng → hot key; nếu đều → thiếu consumer / consumer chậm. (2) Consumer có đang rebalance liên tục không → xem log broker (`Member ... has left the group`), đo thời gian xử lý 1 batch so với `max.poll.interval.ms`. (3) **Phía nhận** có chậm không (DB, API ngoài) → đó là downstream, không phải Kafka. (4) Producer có burst không → `RecordAccumulator` đầy → `buffer.memory`. (5) Disk broker: `log.flush.interval.ms`, disk I/O wait. (6) GC pause ở consumer.

**KA31.** Kafka cluster nhỏ (1 broker) — điều gì khác với production?
→ **Đáp án:** Mất **dư thừa** → không chịu được broker chết, RF phải = 1 → `min.insync.replicas=1` → `acks=all` mất tác dụng (chỉ còn 1 chỗ để ghi). **Bẫy vận hành:** `offsets.topic.replication.factor` mặc định **3** → broker duy nhất **không tạo được** topic offsets → consumer báo **`GROUP_COORDINATOR_NOT_AVAILABLE`**. Phải hạ xuống 1. Tương tự `transaction.state.log.replication.factor` (3) và `min.isr` (2) cho transaction.

> 🔍 **Câu hỏi tiếp theo:** "Khi nào bạn sẽ nâng từ 1 broker lên 3, và làm gì với topic đã có?"

**KA32.** Broker chết, topic RF=3 còn 2 replica — có mất message đã ack không?
→ **Đáp án:** **Không** mất message đã được ack, **với điều kiện** `acks=all` và `min.insync.replicas=2` và replica còn lại **vẫn trong ISR**. Nhưng: leader chết → **leader election** → vài giây gián đoạn ghi (`unclean.leader.election.enable=false` → chỉ chọn leader trong ISR). Nếu `acks=1` → message chỉ nằm ở leader → **có thể mất**.

---

---

# PHẦN 4 — REDIS (22 câu)

## RD1. Encoding & bộ nhớ

**RD1.** `embstr` khác `raw` ở chỗ nào, ngưỡng 44 byte đến từ đâu?
→ **Đáp án:** `embstr` = SDS header + nội dung trong **một allocation** (dùng cho chuỗi ≤ 44 byte); `raw` = 2 allocation (header riêng + buffer). Ngưỡng **44 byte** không phải "đẹp" — nó đến từ **jemalloc size class 64 byte**: header 16 byte + 44 byte payload = 60 ≤ 64 → gói trong 1 chunk. Vượt 44 → dùng 2 chunk.

> 🎯 **Bẫy:** Nói "44 byte là do Redis tự chọn" → thiếu lý do. Người phỏng vấn muốn nghe "size class của allocator".

**RD2.** Khi nào hash chuyển từ `listpack` sang `hashtable`?
→ **Đáp án:** Khi **số field > `hash-max-listpack-entries`** (mặc định **128**) **HOẶC** **bất kỳ value nào dài > `hash-max-listpack-value`** (mặc định **64 byte**). Tương tự: zset → `skiplist` khi > `zset-max-listpack-entries` (128); set chỉ chứa số nguyên → `intset` khi ≤ `set-max-intset-entries` (512).

> 🔍 **Câu hỏi tiếp theo:** "Chuyển encoding có tốn kém không?"

**RD3.** `OBJECT FREQ` dùng để làm gì?
→ **Đáp án:** Trả về **tần suất truy cập** của key (counter của LFU, hoặc 1 cho key chưa được đặt TTL). Dùng để **so sánh hot key** giữa các phiên bản cache (LRU vs LFU), và để kiểm tra **key không bao giờ được đọc** (freq = 1) → ứng viên để loại.

## RD2. Expiration & eviction

**RD4.** TTL hết hạn thì key bị xoá **lúc nào**?
→ **Đáp án:** **Hai cơ chế:** (1) **Lazy expiration** — xoá khi đọc key đó (GET thấy đã hết hạn → trả nil, đồng thời xoá). (2) **Active expiration cycle** — cron chạy mỗi **100ms**, lấy **ngẫu nhiên 20 key** có TTL rồi kiểm tra. Vì lấy mẫu ngẫu nhiên → **không bao giờ đảm bảo xoá đúng thời điểm** → phải có lazy expiration để không trả dữ liệu hết hạn. Độ chính xác **millisecond**.

> 🎯 **Bẫy:** Nghĩ "Redis xoá đúng lúc hết hạn" → sai, nó xoá **trễ**.

**RD5.** `expire` và `maxmemory-policy` khác nhau thế nào?
→ **Đáp án:** Khác **cơ chế**: `expire` = key hết hạn theo TTL **chủ động tự xoá**. **Eviction** = khi RAM đầy, Redis **chủ động loại bỏ** key theo policy (`noeviction` → trả lỗi `OOM command not allowed`; `allkeys-lru/lfu/random`; `volatile-lru/lfu/random/ttl` — chỉ loại key **có TTL**). Với `volatile-*`, nếu **không có key nào có TTL** → Redis **từ chối ghi** (giống `noeviction`).

**RD6.** Vì sao `INCR` rồi `EXPIRE` là anti-pattern?
→ **Đáp án:** **Không atomic** — process chết giữa 2 lệnh → key có giá trị nhưng **không TTL** → block vĩnh viễn. Fix: `SET key 0 EX 60 NX` rồi `INCR` (lệnh đầu đặt TTL an toàn), hoặc bọc trong **Lua** (script là atomic).

## RD3. Scripting

**RD7.** Lua script của Redis có atomic không? Có giới hạn gì?
→ **Đáp án:** **Có** — Redis chạy script **trên main thread** như một **đơn vị lệnh**, không lệnh nào chen vào. Giới hạn: **`lua-time-limit`** mặc định **5000ms** → script chạy quá → **`BUSY` error** và Redis **không** bị treo (nhưng script vẫn chạy tiếp). → Vì vậy script **không được** chứa vòng lặp nặng. `EVALSHA` gửi **hash** của script → server cache; gặp `NOSCRIPT` thì gửi lại bằng `EVAL`.

> 🔍 **Câu hỏi tiếp theo:** "Viết Lua script pop phần tử khỏi ZSet đồng thời xoá nó — tại sao phải là Lua chứ không phải 2 lệnh thường?"

**RD8.** `FUNCTION` khác `EVAL` ở chỗ nào?
→ **Đáp án:** `FUNCTION` (từ Redis 7.0) = **thư viện** script được **đăng ký tên** trên server (`FUNCTION LOAD`), gọi bằng tên → không phải gửi code mỗi lần, và có **cache phía client**. `EVAL` gửi **code** mỗi lần (nên dùng `EVALSHA`). `FUNCTION` cũng hỗ trợ **function libraries** để nhúng thư viện chuẩn.

## RD4. Persistence

**RD9.** RDB và AOF khác nhau thế nào — về tốc độ, kích thước, rủi ro mất dữ liệu?
→ **Đáp án:** **RDB** = **snapshot** định kỳ (fork + COW), file **nhỏ**, nạp **nhanh**, nhưng mất dữ liệu từ lần snapshot cuối. **AOF** = ghi **mọi lệnh** (ghi theo batch), `appendfsync everysec` → mất ≤ 1s, `always` → không mất nhưng chậm nhiều, `no` → mất theo OS. AOF **rewrite** để không phình vô hạn (rewrite cũng dùng fork+COW).

> 🎯 **Bẫy:** Nghĩ "AOF = không mất gì" → sai nếu `appendfsync` không phải `always`; và **cả hai** đều có thể mất dữ liệu khi máy chết.

**RD10.** `BGSAVE` fork nhưng dữ liệu thay đổi thì sao?
→ **Đáp án:** **Copy-on-write**: fork tạo snapshot **shared** với parent; khi parent ghi vào trang đã copy → **copy trang đó** sang con. Fork **trì hoãn copy** → nếu ghi nhiều ngay sau fork → COW copy nhiều → **tốn RAM** (tạm thời) → có thể bị OOM killer giết. Vì vậy cần `vm.overcommit_memory=1` và **tắt transparent huge page**.

**RD11.** `aof-use-rdb-preamble` là gì?
→ **Đáp án:** Trong AOF rewrite, ghi phần **đầu** theo **format RDB** (snapshot binary) rồi phần sau là **AOF command** → nạp nhanh hơn AOF thuần nhiều (vì RDB compact hơn). Mặc định đã **bật** từ Redis 7.

## RD5. Cluster & replication

**RD12.** `MOVED` vs `ASK` — khác nhau?
→ **Đáp án:** **`MOVED`** = key thuộc slot thuộc **node khác** (vĩnh viễn) → client phải **cập nhật topology** và gửi lại. **`ASK`** = slot đang **đang migrate** → client gửi request tới node đích với header `ASKING`, chỉ dùng cho **request đó**, **không** cập nhật topology.

**RD13.** `hash tag` giải quyết gì, và đánh đổi ra sao?
→ **Đáp án:** Cho phép **nhiều key cùng slot** bằng `{...}`: `order:{123}:items` và `order:{123}:total` → cùng slot → `MGET`/`MULTI` chạy được (multi-key operation chỉ cho phép key cùng slot). **Đánh đổi:** gom quá nhiều key vào 1 tag → **hot slot**, một slot phải gánh toàn bộ → giảm tính ngẫu nhiên.

**RD14.** `WAIT` dùng khi nào?
→ **Đáp án:** Sau lệnh ghi quan trọng → chờ **N replica** xác nhận đã nhận → biến "đã ghi vào RAM của master" thành **"đã đảm bảo qua failover"**. Trade-off: tăng latency theo độ trễ replica; **vẫn không bảo đảm đã xuống đĩa** (trừ khi replica bật `appendfsync always`).

## RD5. Lock & bảo mật

**RD15.** Vì sao release distributed lock **phải** dùng Lua so sánh token?
→ **Đáp án:** Vì `GET` + `DEL` là **2 lệnh không atomic**: giữa chúng lock có thể **hết TTL** và **người khác đã chiếm** → `DEL` của bạn **xoá nhầm lock người khác**. Lua = 1 atomic unit: so sánh token → chỉ xoá nếu khớp.

**RD16.** Redlock có an toàn không — tranh luận nổi tiếng?
→ **Đáp án:** **Còn tranh luận.** Kleppmann chỉ ra: (1) phụ thuộc **đồng hồ** (client chậm > TTL → 2 client cùng giữ lock), (2) **GC pause / process đứng** giữa "kiểm tra lock" và "ghi DB" → **stale write**. Giải pháp chuẩn: **fencing token** — mỗi lần acquire nhận **token tăng dần** (etcd/consul `ModifyIndex`, hoặc cột `version` trong DB); tầng dưới **từ chối** thao tác có token cũ. → **Đây là câu hỏi "Senior" điển hình.**

> 🔍 **Câu hỏi tiếp theo:** "Nếu hệ thống không có tầng dưới để kiểm tra fencing token thì sao?"

**RD17.** Vì sao `JdkSerializationRedisSerializer` là rủi ro?
→ **Đáp án:** Vì nó **deserialize object tuỳ ý** → nếu classpath có gadget chain (commons-collections, Spring gadget…) → **RCE**. Đặc biệt nguy hiểm khi bật `activateDefaultTyping` (để lưu đúng type) → mở cửa cho gadget chain. Fix: dùng **JSON serializer** (`GenericJackson2JsonRedisSerializer`) hoặc tự implement serializer an toàn; **không** bật `activateDefaultTyping` với class không tin cậy.

## RD6. Vận hành

**RD18.** `SCAN` vs `KEYS` — và `SCAN` có chắc không?
→ **Đáp án:** `KEYS` = O(N) trên **main thread** → chặn server → **không bao giờ** dùng ở production. `SCAN` = incremental, mỗi lần O(count), **không chặn**. **Không đảm bảo:** key thêm trong lúc scan có thể **bị trả về 0 hoặc nhiều lần** → phải chịu trùng, và **key bị xoá trong lúc scan thì có thể bị bỏ sót**. → Dùng cho duyệt, không dùng để xoá hàng loạt (dùng `UNLINK` theo batch).

**RD19.** `DEL` chậm, `UNLINK` nhanh — vì sao?
→ **Đáp án:** `DEL` **giải phóng bộ nhớ đồng bộ** ngay trên main thread → key lớn chặn server. `UNLINK` đưa key vào **lazy free queue**, background thread mới giải phóng từng object → main thread chỉ trả về nhanh. → Đây là ví dụ điển hình của **"main thread chỉ làm việc rẻ"**.

**RD20.** Chẩn đoán "Redis chậm" theo trình tự?
→ **Đáp án:** (1) `INFO commandstats` → xem `usec_per_call` để tìm **command chậm**. (2) `SLOWLOG GET` (microsecond, ngưỡng `slowlog-log-slower-than` mặc định 10000µs) → lệnh + stack trace. (3) `LATENCY MONITOR` / `LATENCY DOCTOR` → phân loại (fork, AOF rewrite, expired key). (4) `INFO memory` → `mem_fragmentation_ratio` > 1.5 = rò rỉ/fragmentation. (5) `INFO persistence` → `rdb_bgsave_in_progress` / `aof_rewrite_in_progress`. (6) `redis-cli --bigkeys` / `--memkeys`. (7) `CLIENT LIST` → xem client đang làm gì.

**RD21.** Key nằm ở slot nào, node nào?
→ **Đáp án:** `CLUSTER KEYSLOT <key>` → slot; `CLUSTER NODES` → node nào giữ slot đó; `CLUSTER SHARDS` (Redis 7.2+) → bản shard-oriented của `CLUSTER SLOTS`. Trong cluster, `KEYS`/`SCAN` **phải** chạy **trên từng node** (`redis-cli --cluster call`).

**RD22.** Redis chết thì app nên làm gì — fail-open hay fail-closed?
→ **Đáp án:** **Tùy nghiệp vụ**: (1) **Cache** → thường **fail-open** (bypass cache, đọc DB) — chấp nhận chậm hơn để không mất dịch vụ. (2) **Rate limit / chống abuse** → thường **fail-closed** (chặn) — chấp nhận giảm dịch vụ để không mất kiểm soát. (3) **Lock chống ghi trùng** → **fail-closed** (không ghi) để tránh dữ liệu sai. → Đây là câu hỏi **điểm "trade-off"** rất hay: **không có đáp án chung, phải chọn và nêu lý do**.

---

---

# PHẦN 5 — SYSTEM DESIGN (khung + 15 bài + 12 câu)

> **Mục tiêu:** chuẩn bị cho vòng phỏng vấn **Middle Java backend** ở Việt Nam, nơi system design chiếm **~35–40 phút** trong buổi phỏng vấn 2 giờ.
>
> **Cách dùng file này:** đọc S0 một lần (khung trả lời + công thức). Sau đó học 15 bài theo thứ tự độ khó tăng dần, mỗi bài **10–15 phút**. Khi luyện cùng người hướng dẫn: đọc đề → tự trả lời có ghi chú → mới mở phần "Khung trả lời gợi ý" để đối chiếu.
>
> **Nguyên tắc của file:** mọi con số trong đây là **giả định do người viết tự đặt ra trong bài**, không phải số liệu thị trường hay thông số từ hệ thống thật. Khi bạn trả lời phỏng vấn, hãy luôn nói rõ: *"con số này là em tự đặt ra, anh/chị xác nhận giúp em"*. File này **cố tình không nêu version của sản phẩm nào** (Kafka, Redis, Postgres, Elasticsearch, Cassandra, object storage...) — khi tra cứu hãy tự kiểm tra tài liệu chính thức, đừng tin vào trí nhớ version.

---

## Mục lục nhanh

| Nhóm | Nội dung | Dùng khi |
|---|---|---|
| **S0** | Khung trả lời 5 bước, 12 câu hỏi cần hỏi lại, cách vẽ, công thức tính số, 6 câu hỏi "gài", cách trả lời khi không biết | Luôn — đọc trước mọi bài |
| **S1–S5** | URL shortener · Chat · News feed · Đặt vé flash sale · Rate limiter | Vòng phỏng vấn 40–60 phút, JD không nặng về infra |
| **S6–S10** | Notification · Video streaming · Search · Ride-hailing · Payment | Vòng 60–90 phút, JD có Kafka/Redis/streaming |
| **S11–S15** | Job scheduler · Analytics pipeline · Multi-tenant SaaS · File upload · Recommendation | Vòng 90–120 phút, JD có data/microservice |
| **S16** | 12 câu hỏi ngắn về giả định & trade-off | Câu hỏi bất ngờ giữa buổi phỏng vấn |
| **S17** | Bảng "bài nào hỏi khi nào" + checklist chấm | Trước buổi phỏng vấn |

---

## S0. Khung trả lời System Design (10–15 phút đầu)

### S0.1 Framework 5 bước

Phần 35–40 phút system design được chia thành **5 bước theo thứ tự**. Bước nào sai thì các bước sau cũng sai — ví dụ đặt sai giả định về read/write ratio thì cả kiến trúc phía sau là vô nghĩa.

| Bước | Tên | Thời gian | Sản phẩm cần có |
|---|---|---|---|
| **1** | Functional requirements + non-functional requirements | 3–4' | Danh sách "hệ thống làm được gì" và "chạy tốt như thế nào" |
| **2** | Scale & constraints (số liệu ước lượng) | 4–5' | QPS đọc/ghi, storage, bandwidth, số connection đồng thời — **đều là giả định** |
| **3** | API + data model | 4–5' | 3–5 endpoint chính, 3–5 bảng/quan hệ chính, điểm vào đọc vs ghi |
| **4** | High-level architecture (3 tầng) | 8–10' | Sơ đồ ASCII, luồng đồng bộ/bất đồng bộ, đánh dấu bottleneck |
| **5** | Deep dive 1–2 bottleneck + trade-off + failure mode | 10–12' | 1–2 điểm nóng được đào sâu, kèm đánh đổi |

**Chi tiết từng bước (bổ sung cho người mới nói "framework" mà không biết nói gì):**

**Bước 1 — Requirements.**
- *Functional:* liệt kê 5–8 hành vi đúng/sai. Phân loại: **đọc nhiều** (feed, search, profile) vs **ghi nhiều** (chat, upload, transaction) vs **giai dịch** (matching, dispatch) — mỗi loại có hình dạng kiến trúc khác nhau.
- *Non-functional:* độ trễ chấp nhận (p95/p99), availability, consistency, durability, ngân sách, tuân thủ.
- Bỏ qua được: "nice to have" (like, comment, share) — nói "em để sau, nếu còn thời gian".
- **Bẫy:** liệt kê 30 tính năng rồi không vẽ được gì. Giữ **tối đa 8**.

**Bước 2 — Scale & constraints.**
- Dùng công thức ở **S0.4**. Mỗi con số phải kèm giả định.
- Nói rõ **read/write ratio**, **burst factor** (peak = avg × 2–3 là giả định phổ biến), **dữ liệu vĩnh viễn hay TTL**.
- Nếu không rõ → hỏi lại khách hàng, đừng đoán mù.

**Bước 3 — API + data model.**
- API: chỉ endpoint chính, có request/response sơ lược. Đủ để chứng minh bạn nghĩ về **contract**.
- Data model: bảng nào, khóa chính, khóa ngoại, index nào, dữ liệu này thuộc **read path** hay **write path**.
- Phân biệt rõ: **nguồn sự thật (source of truth)** vs **dữ liệu dẫn xuất (derived/cached)**. Đây là câu hỏi số 1 mà interviewer hỏi sau khi bạn vẽ xong.

**Bước 4 — High-level architecture.**
- Vẽ 3 tầng: **edge → service → data** (chi tiết ở **S0.3**).
- Vẽ **một request đi trọn đường** (một user action cụ thể), không vẽ mọi endpoint.
- Đánh dấu: đồng bộ (mũi tên đặc) vs bất đồng bộ (mũi tên nét đứt), điểm nào có **cache**, điểm nào là **bottleneck khả nghi**.

**Bước 5 — Deep dive.**
- Chọn **1–2 điểm nóng** thật: hot key, điều kiện tranh chấp, điểm ghi chậm, điểm sẽ vỡ khi scale.
- Với mỗi điểm: **vấn đề → phương án → đánh đổi → điều gì có thể hỏng**.
- Luôn nói thêm phần **failure mode**: nếu thành phần này chết thì sao, dữ liệu mất không, mất bao lâu, ai bị ảnh hưởng.
- Kết bằng **"nếu traffic tăng 10× thì em sẽ làm gì tiếp"** — đây là câu mà interviewer dùng để phân biệt Middle và Senior.

**Vì sao KHÔNG nên vẽ hết ngay từ đầu?**

1. **Bạn chưa biết yêu cầu.** Vẽ kiến trúc trước khi hỏi → bạn sẽ vẽ theo bản năng rồi phải xé ra. Mỗi lần xé là mất thời gian và mất điểm "suy luận có cơ sở".
2. **Interviewer muốn xem bạn LẬP LUẬN, không phải xem bạn VẼ.** 30 phút để nghe bạn suy nghĩ đáng giá hơn 30 phút để nghe bạn trình bày một sơ đồ bạn đã nghĩ sẵn.
3. **Vẽ sớm khóa bạn vào một thiết kế.** Bạn sẽ cố bảo vệ nó đến cuối buổi thay vì điều chỉnh khi nghe thêm yêu cầu.
4. **Vẽ quá chi tiết là lãng phí.** Vẽ 20 bảng + 5 service + 3 queue tiêu 20 phút và che mất phần trade-off — phần duy nhất được chấm điểm cao.
5. **Bạn cần cập nhật bản vẽ theo thời gian.** Khi khách hàng đổi yêu cầu, bạn sửa bản vẽ → interviewer thấy bạn *đáp ứng* thay vì *trình diễn*.

> **Kỹ thuật "design driven by 1 requirement":** thay vì vẽ tổng thể, hãy chọn **một yêu cầu cụ thể nhất** (ví dụ: "người dùng bấm nút Đặt vé") và đi trọn luồng đó từ client → edge → service → DB → phản hồi, rồi **tổng quát hoá** ra thành kiến trúc. Cách này tạo cảm giác "họ hiểu bài" mạnh hơn hẳn việc đổ 15 ô vào giấy.

---

### S0.2 12 câu hỏi phải hỏi lại khách hàng (requirements)

Hỏi **3–5 câu** trong 3 phút đầu, chọn theo bài. Hỏi nhiều quá = mất thời gian; hỏi không = mất điểm lớn nhất.

| # | Câu hỏi | Tại sao quan trọng | Ảnh hưởng tới thiết kế |
|---|---|---|---|
| 1 | **Quy mô:** bao nhiêu DAU/MAU, bao nhiêu người dùng đồng thời (concurrent)? | Quyết định toàn bộ số liệu | Quyết định có cần sharding, có cần multi-region |
| 2 | **Read/write ratio** và hành động chính của user là gì? | Quyết định cache hay database, fan-out hay pull | Quyết định kiến trúc read-heavy hay write-heavy |
| 3 | **Độ trễ chấp nhận** cho đọc và ghi? (p50/p95/p99) | Ràng buộc mạnh nhất, quyết định có dùng cache/async không | Quyết định synchronous hay queue |
| 4 | **Consistency:** chỗ nào cần strong consistency (tiền, tồn kho, chống trùng), chỗ nào eventual OK? | Tốn kém nhất nếu hỏi sai | Quyết định DB, transaction, idempotency |
| 5 | **Multi-region?** Có yêu cầu RTO/RPO (thời gian/điểm mất dữ liệu chấp nhận được) không? | Chi phí tăng rất nhanh | Quyết định có cần multi-region hay chỉ multi-AZ |
| 6 | **Auth & phân quyền:** user/admin, service-to-service, tenant-based? Có role nào đặc biệt? | Ảnh hưởng mọi endpoint | Quyết định token, RBAC, tenant isolation |
| 7 | **Dữ liệu giữ bao lâu?** Có yêu cầu xóa/ẩn/xuất dữ liệu theo quy định không? | Quyết định partition, archive, cold storage | Quyết định storage tier, GDPR/PII |
| 8 | **Ngân sách & quy mô đội ngũ:** 2 dev hay 20 dev? Hạ tầng đã có sẵn gì? | Quyết định managed service vs tự vận hành | Quyết định có nên dùng hàng đợi/CDC hay polling |
| 9 | **Tuân thủ:** có PII không? GDPR/VNPD? Yêu cầu mask trong log, audit trail? | Ảnh hưởng data model & observability | Quyết định encrypt, audit log, quyền truy cập dữ liệu |
| 10 | **Mobile-first?** App có chạy offline và cần sync không? | Ảnh hưởng consistency model | Quyết định có cần local-first / conflict resolution |
| 11 | **Peak event:** có flash sale, livestream, mùa Tết không? Traffic spike gấp mấy lần? | Quyết định có cần queue, auto-scale, circuit breaker | Quyết định hạ tầng chịu tải |
| 12 | **Hệ thống này thay thế hay tích hợp hệ thống đang chạy?** Có ràng buộc legacy nào không? | Quyết định có thể chọn stack tự do không | Quyết định có phải giữ API cũ, migrate dữ liệu |

> **Mẹo trả lời:** khách hàng thường không có câu trả lời chính xác. Khi đó **đề xuất một giả định**: *"Em đề xuất giả định 1 triệu DAU, read/write = 10:1, độ trễ chấp nhận p95 dưới 200ms — anh/chị thấy hợp lý không?"* Cách này (đề xuất thay vì hỏi trống) được đánh giá cao hơn nhiều.

---

### S0.3 Vẽ kiến trúc: 3 tầng (edge → service → data) + cách trình bày

**Ba tầng chuẩn:**

```text
                    ┌──────────────────── TẦNG 1: EDGE ────────────────────┐
                    │  Client (Web/Mobile)                                   │
                    │    → CDN (static, cache)                                │
                    │    → WAF / DDoS protection                              │
                    │    → L7 Load Balancer / API Gateway                     │
                    │         (TLS, auth token, rate limit, WAF rule)         │
                    └──────────────────────────┬──────────────────────────────┘
                                               │
                    ┌──────────────────── TẦNG 2: SERVICE ────────────────┐
                    │  Stateless API instances (behind LB, autoscale)       │
                    │      → Business logic / domain service                 │
                    │      → Cache layer (read-through, write-behind)        │
                    │      → Async workers (consume queue, xử lý việc nặng)  │
                    │      → Circuit breaker / retry / timeout               │
                    └──────────────────────────┬──────────────────────────────┘
                                               │
                    ┌──────────────────── TẦNG 3: DATA ───────────────────┐
                    │  Primary OLTP DB (+ replicas)   │  KV/Cache (Redis)     │
                    │  Object storage (file/media)    │  Search index         │
                    │  Data warehouse / lake           │  Message broker       │
                    └────────────────────────────────────────────────────────┘
```

**Cách trình bày (5 nguyên tắc):**

1. **Vẽ theo luồng một request**, trái → phải. Đánh số thành phần (1, 2, 3...) để khi nói "em sẽ đào sâu phần 3" thì interviewer nhìn đúng chỗ.
2. **Phân biệt đường đồng bộ và bất đồng bộ bằng nét mũi tên.** `───▶` = đồng bộ, `- - ▶` = qua hàng đợi. Đây là thông tin quan trọng nhất của sơ đồ mà nhiều người bỏ sót.
3. **Chỉ chú thích 3–4 điểm**, đúng chỗ đáng nói (hot key, bottleneck, điểm cần strong consistency). Không chú thích mọi ô.
4. **Nói rõ phần bạn sẽ bỏ qua:** *"Em vẽ phần lõi trước, phần CDN edge và observability em sẽ bổ sung nếu còn thời gian."* — đây là câu nói tự tin, không phải câu nói thiếu.
5. **Chừa chỗ trống có chủ đích.** Một sơ đồ đầy ô trông giống sơ đồ tự động, không phải sơ đồ do người nghĩ.

**Phân biệt 5 khái niệm hay bị nhầm** (đây là phần interviewer hay đào thêm sau khi bạn vẽ xong):

| Khái niệm | Là gì | Trả lời câu hỏi nào | Ví dụ | Đánh đổi / giới hạn |
|---|---|---|---|---|
| **Load balancing** | Phân phối request giữa nhiều instance **cùng vai trò** (stateless, giống hệt nhau) | "Nhiều instance thì chia tải thế nào?" | LB đưa request tới 8 API instance không lưu state | Chỉ tăng **throughput** và **availability**; không tăng dung lượng lưu trữ |
| **Replication** | Nhiều bản sao của **cùng một dữ liệu**, đọc từ replica, ghi vào primary | "Đọc nhiều mà ghi ít thì làm sao?" | 1 primary + 2 replica đọc | Tăng **dung lượng đọc** và **HA**; nhưng **dữ liệu trễ** (replication lag) → không dùng cho đọc cần read-your-writes |
| **Partitioning** | Chia **một tập dữ liệu** thành các phần nhỏ theo một quy tắc (theo thời gian, theo key, hash) — **vẫn có thể nằm trong cùng 1 node** | "Bảng này 2 tỷ dòng thì index có nhỏ không?" | Partition bảng `orders` theo tháng; Kafka partition theo `user_id` | Giảm kích thước index, **phân tán I/O**; nhưng **phân bố không cân bằng** → hotspot nếu key không đều |
| **Sharding** | Phân tán dữ liệu **qua nhiều node/machine** (mỗi node giữ một phần), quy tắc quyết định request rơi vào shard nào | "1 máy không đủ chịu nổi thì sao?" | 8 shard Postgres, key = `user_id % 8` | Tăng **vô hạn theo chiều ngang**; nhưng **phân mảnh logic** (cross-shard query, join, transaction phân tán), **rebalancing** khi thêm shard |
| **Caching** | Giữ **bản sao tạm** của dữ liệu ở nơi đọc nhanh hơn, có **TTL** và **invalidation** | "Đọc nhanh hơn thế nào?" | Redis cache `product:123` TTL 5 phút | Giảm latency và tải DB tới hạn trễ; đánh đổi **consistency** (stale), **thêm 1 nguồn sự thật** (cache miss → DB) |

> **Mối liên hệ (nhớ theo chuỗi):** *Sharding* chia dữ liệu để **mở rộng**; *partitioning* là **công cụ** để thực hiện sharding (và cũng dùng để chia dữ liệu trong 1 node); *replication* **nhân bản** dữ liệu để **đọc nhanh + dự phòng**; *load balancing* **chia tải request**; *caching* **sao chép tạm** để đọc nhanh. Ba cái đầu (sharding/partitioning/replication) liên quan đến **nơi chứa dữ liệu**; hai cái sau (load balancing/caching) liên quan đến **cách phục vụ request**.

---

### S0.4 Tính số: QPS, storage, bandwidth — công thức đủ dùng

> **Cảnh báo quan trọng:** tất cả công thức dưới đây cho ra **ước lượng**, không phải số thật. Cách nói chuẩn khi trả lời: *"Em ước lượng theo giả định X, Y, Z — nếu anh/chị cho em con số thực tế thì em sẽ điều chỉnh."*

**1) QPS (throughput)**

```text
QPS_avg  = (DAU × actions_per_user_per_day) ÷ 86400
QPS_peak = QPS_avg × burst_factor        (giả định burst_factor = 2–3 cho giờ cao điểm)
```

*Ví dụ (giả định):* DAU = 1.000.000, mỗi user 10 hành động/ngày → `1e7 ÷ 86400 ≈ 116 QPS` trung bình; peak giả định `×3` → **~350 QPS**.
Tách riêng read và write: ví dụ read:write = 10:1 → ghi ~32 QPS, đọc ~320 QPS.

**2) Storage**

```text
storage_bytes = records_per_day × bytes_per_record × retention_days × (1 + extra_copies)
```

Trong đó `extra_copies` = số bản sao thêm (replica) + index overhead (thường thêm ~20–50%).

*Ví dụ (giả định):* 2.000.000 bản ghi/ngày × 500 byte × 365 ngày × 3 bản sao ≈ **1.1 TB**, cộng index ~1.3× → **~1.4 TB**.

**3) Bandwidth**

```text
bandwidth_bytes_per_sec = QPS × avg_payload_bytes
egress_per_day           = writes_per_day × bytes_per_record
```

*Ví dụ (giả định):* 350 QPS × 20 KB (feed 20 item) ≈ **7 MB/s ≈ 56 Mbps**.
Với media: bandwidth = số giờ xem × bitrate.

**4) Số connection đồng thời (Little's Law)**

```text
concurrent_in_flight = throughput_per_sec × avg_latency_sec
```

*Ví dụ (giả định):* 500 QPS × 0.2s = **100 request đang bay**; chia cho 20 instance → ~5 request đồng thời/instance (nếu không cache).
Với WebSocket: số user online đồng thời = concurrent connection, và **mỗi connection giữ 1 file descriptor + bộ nhớ**.

**5) Bảng công thức tra nhanh**

| Cần tính | Công thức | Con số mẫu (giả định) |
|---|---|---|
| QPS trung bình | DAU × actions/ngày ÷ 86400 | 1M × 10 ÷ 86400 ≈ 116 |
| QPS peak | QPS avg × 2–3 | ~350 |
| Storage/năm | records/ngày × bytes × 365 × (bản sao) | 2M × 500B × 365 × 3 ≈ 1.1 TB |
| Bandwidth | QPS × payload | 350 × 20KB ≈ 7 MB/s |
| Connection đồng thời | QPS × latency (Little's Law) | 500 × 0.2s = 100 |
| Số shard | ceil(target_QPS / per_shard_capacity) | ceil(2000/300) = 7 → 8 shard |
| Số partition hàng đợi | ceil(throughput / per_partition_throughput) | ceil(5000/100) = 50 partition |

> **Bí kíp:** interviewer không chấm đúng con số của bạn. Họ chấm **bạn có lập luận ra con số hay không**. Việc nói "em ước lượng 116 QPS từ 1 triệu DAU × 10 hành động, giả định burst 3×" là đủ điểm. Việc nói "hệ thống khoảng 2000 QPS" mà không giải thích là **bịa số** — mất điểm.

---

### S0.5 6 câu hỏi "gài" mà candidate giỏi phải tự hỏi

Đây là những câu bạn **tự đặt cho mình** trong lúc thiết kế (không cần nói ra hết, nhưng nếu nói ra 1–2 thì interviewer rất ấn tượng).

1. **"Nếu 1 trong 3 lần ghi thất bại, hệ thống tôi trông sẽ như thế nào?"** — Nghĩ về **partial failure**: đã trừ tiền nhưng chưa tạo đơn, đã gửi email nhưng chưa cập nhật DB. Đây là chỗ phân biệt Middle và Senior.
2. **"Read path và write path có khác nhau không? Cái nào là source of truth?"** — Nếu bạn trả lời không rõ, bạn chưa hiểu hệ thống mình vừa thiết kế.
3. **"Cache miss 100% (Redis chết / cold start) thì hệ thống chịu được không?"** — Luôn dự tính kịch bản cache không có. Đây là câu hỏi về **graceful degradation**.
4. **"Traffic tăng gấp 10×, cái nào vỡ trước?"** — Câu này phải trả lời được bằng một câu, không phải "em sẽ scale".
5. **"Kill một service thì mất chức năng nào, mất bao lâu, mất dữ liệu nào?"** — Bản chất của **reliability**: phân biệt lỗi nhất thời với mất dữ liệu vĩnh viễn.
6. **"Thêm một field vào response có cần deploy API và server cùng lúc không?"** — Câu hỏi về **backward compatibility** và **versioning**, thường bị bỏ qua trong phỏng vấn system design của người mới.

> **Bổ sung (hay bị bỏ):** "Dữ liệu này có cần sửa/xóa được không? Nếu cần xóa (GDPR), xóa ở đâu, bao lâu để xong?" — thiết kế mà không có **đường xóa dữ liệu** là thiết kế chưa nghĩ tới.

---

### S0.6 Khi nào bạn KHÔNG biết — cách trả lời trung thực

Interviewer **cố tình** hỏi phần bạn không biết để đo phản ứng. Cách trả lời tốt gồm 3 phần: **thừa nhận → suy luận → cam kết kiểm chứng**.

**Mẫu câu nên dùng (nhớ câu này):**

> *"Em chưa làm đúng phần này trong dự án thật. Nhưng em sẽ suy luận thế này: với constraint X, em sẽ chọn Y, vì Z, và đánh đổi là W. Nếu có thêm thông tin về hệ thống thật, em sẽ kiểm chứng lại phần này."*

**Ví dụ cụ thể:**

| Câu hỏi khó | Trả lời tệ (bịa) | Trả lời tốt |
|---|---|---|
| "Bạn dùng Kafka hay RabbitMQ? Tại sao?" | "Kafka." (hết) | "Với lưu lượng event bất đồng bộ cần replay và nhiều consumer group, em chọn Kafka vì nó là log, giữ lịch sử để replay được; đánh đổi là offset management và rebalance phức tạp hơn hàng đợi thuần. Nếu hệ thống chỉ cần fanout đơn giản và độ trễ thấp, RabbitMQ hợp hơn." |
| "Kích thước partition Kafka nên chọn bao nhiêu?" | "Không biết." | "Em chọn theo throughput: em ước lượng 5000 event/s, mỗi partition chịu được khoảng 100 event/s trong setup của em, nên ~50 partition. Con số 100 event/s/partition là giả định của em — partition nhiều quá thì overhead metadata và rebalance tăng, ít quá thì không scale được." |
| "Bạn đã scale hệ thống lên 1 triệu user chưa?" | "Dự án em scale 10 triệu user." (bịa) | "Chưa, quy mô em làm là nhỏ hơn. Nhưng phần em đã làm là: đọc số liệu, chọn kiến trúc theo giả định scale lớn hơn hiện tại, và em hiểu rõ đánh đổi của từng quyết định." |

**5 điều KHÔNG được làm:**

1. **Không im lặng.** Im 10 giây làm mất cả điểm trả lời các câu sau. Hãy nói: *"Em chưa biết chắc, cho em 1 phút để suy luận."*
2. **Không bịa số liệu từ dự án.** Đây là nguyên tắc số 1. Nói "ở dự án X của em, hệ thống xử lý N QPS" khi bạn không chắu số đó — rủi ro bị đào trong câu hỏi tiếp theo là rất cao.
3. **Không đổi đề bài.** Nếu không làm được phần hard, hãy nói rõ: *"Phần này em sẽ làm đơn giản hơn, mục tiêu là chứng minh luồng chính; phần tối ưu em sẽ nói ở phần trade-off."*
4. **Không nói "cái này không quan trọng"** khi bạn không biết — hãy nói *"em chưa nắm rõ phần này, em sẽ hỏi lại anh/chị về constraint để suy luận chính xác hơn"*.
5. **Không liệt kê công nghệ cho có.** Mỗi tên sản phẩm phải kèm lý do chọn + đánh đổi (xem các bảng trade-off trong S1–S15).

> **Nguyên tắc vàng:** *"Em không biết" + "em sẽ suy luận thế này" điểm cao hơn nhiều so với một câu trả lời bịa nghe trôi chảy. Nhà tuyển dụng không kỳ vọng bạn biết hết; họ kỳ vọng bạn không bịa.*

---

## S1. URL shortener (như bit.ly)

**Đề:** Thiết kế dịch vụ rút gọn URL: người dùng nhập URL dài, nhận về URL ngắn, ai click URL ngắn thì được chuyển hướng tới URL gốc. Có thống kê số lượt click.

**Yêu cầu tối thiểu:**
- Tạo short URL, có thể đặt alias tùy chỉnh (vd. `bit.ly/abc`)
- Redirect nhanh (p95 dưới 100ms nếu cache hit)
- Thống kê click theo thời gian, theo link, theo referrer/country
- Link có tuổi thọ (TTL) và có thể bị vô hiệu hóa
- Chặn URL độc hại (malware/phishing), chống spam tạo link

**Giả định do bạn đặt:**
- DAU = 1.000.000 user; mỗi user tạo **2 link/ngày** → 2M link mới/ngày (~23 ghi/s trung bình, giả định peak ×3 → ~70 ghi/s)
- Mỗi link được click trung bình **10 lần** → 20M click/ngày → **~232 đọc/s trung bình, peak ~700 QPS**
- Mỗi record link ~200 byte; mỗi record click ~100 byte
- Giữ mapping link **vĩnh viễn**, giữ log click **90 ngày** rồi tổng hợp
- Yêu cầu cứng: redirect p95 < 100ms; analytics có thể chậm vài phút (không real-time)

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** tạo/redirect/thống kê/TTL/chống spam. Đọc nhiều (redirect) hơn ghi nhiều rất nhiều → đây là hệ thống **read-heavy kinh điển**.
2. **Scale:** ~700 QPS đọc peak, ~70 QPS ghi peak, storage ~365 GB/năm cho mapping (giả định) và ~1.8 TB/90 ngày cho click log thô (giả định).
3. **API + data model:** `POST /links` (long_url → short_code), `GET /{code}` (302/301), `GET /links/{code}/stats`. Bảng: `links(code PK, long_url, owner_id, created_at, expires_at, status)` và `clicks(id, code, ts, country, ua, referrer)` partition theo ngày.
4. **Architecture:** 3 tầng; read path là **cache hit → DB fallback**; write path ghi DB rồi publish event để xử lý analytics **bất đồng bộ**.
5. **Deep dive:** (a) **sinh short code an toàn**; (b) **analytics không được chặn redirect path**; (c) **hot key** khi 1 link viral.
6. **Trade-off & failure mode:** 301 vs 302; cache TTL và nguồn sự thật; nếu Redis chết thì redirect vẫn phải chạy (fallback về DB + tự cache lại).

**Kiến trúc (ASCII):**

```text
Client ──▶ CDN / WAF ──▶ Load Balancer ──▶ API instances (stateless)
                                                │
                                    ┌───────────┴────────────┐
                                    │                        │
                              READ path                WRITE path
                                    │                        │
                          ┌─────────▼─────────┐      ┌───────▼────────┐
                          │ Cache (Redis)     │      │ Postgres       │
                          │ code → long_url   │      │ links + clicks │
                          │ TTL 30–60 phút    │      └───────┬────────┘
                          └─────────┬─────────┘              │ outbox/event
                                    │ miss                    ▼
                                    └──▶ DB          ┌────────────────────┐
                                                   │ Kafka topic       │
                                                   │ "link-clicks"     │
                                                   └─────────┬──────────┘
                                                             ▼
                                                   ┌────────────────────┐
                                                   │ Analytics worker   │
                                                   │ → tổng hợp theo    │
                                                   │   giờ/ngày/link    │
                                                   └────────────────────┘
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Base62 của một ID tăng dần (mã hóa số)** | Sinh nhanh, không cần check trùng, độ dài ngắn, không lộ pattern URL nào quan trọng | ID tăng dần → **lộ số lượng link đã tạo** (đối thủ đoán ra link của người khác); cần che bằng bước "random offset/shuffle" hoặc dùng ID không tuần tự |
| **Base62 của 48–56 bit ngẫu nhiên** | Không lộ volume, không cần counter, độ dài ~7–8 ký tự | Phải **check collision** (unique constraint + retry); dễ bị đoán nếu dùng quá ít bit → dùng thêm entropy (UUID v4 cắt bớt) |
| **Hash (MD5/SHA) của long_url** | Deterministic, không cần lưu cột short_code nếu lưu hash → cắt được 1 cột | Không tùy ý đặt alias; cùng URL luôn cho cùng mã (có thể là điểm tốt hoặc xấu); vẫn cần cột ngắn hơn hash để hiển thị |
| **Cache Redis cho mapping** | Read path chiếm ~97% traffic; Redis trả trong ~1ms, DB ~5–20ms | Cache miss → tăng tải DB; phải có **fallback an toàn**; dữ liệu trong cache có thể stale với TTL |
| **301 (permanent)** | Trình duyệt cache lại → giảm tải server rất mạnh, có lợi cho SEO | **Mất thống kê click** (trình duyệt không gọi server nữa) và khó đổi đích sau này → chỉ dùng khi URL đích là bất biến |
| **302 (temporary)** | Mọi lần click đều qua server → thống kê đầy đủ, đổi đích được | Tăng tải server; có thể bị lạm dụng để "đu đường" (cloaking) |
| **Analytics bất đồng bộ qua hàng đợi** | Redirect là đường đọc, không được phép chờ ghi log | Dữ liệu trễ vài giây–phút; có thể mất event nếu hàng đợi đầy → cần **retry + DLQ** + cảnh báo |
| **Partition click log theo ngày** | Xóa dữ liệu cũ = `DROP PARTITION` (rất nhanh); truy vấn báo cáo chỉ quét 1–2 partition | Cross-partition query chậm hơn bảng đơn; cần **partition key** cố định theo ngày, không theo hash (hash sẽ rải rác và khó xóa) |
| **Không dùng DB làm nguồn analytics** | Số lượt click lớn hơn nhiều lần số link; ghi vào OLTP làm nghẽn DB chính | Phải có đường pipeline riêng; độ trễ dữ liệu báo cáo (chấp nhận được nếu báo cáo theo giờ/ngày) |
| **Cấm redirect tới URL nội bộ / private IP** | Chống SSRF (server bị lợi dụng để quét mạng nội bộ) | Cần danh sách cập nhật; có thể chặn nhầm link hợp lệ |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Một link đang viral, 100k người click/giây. Hệ thống của bạn chịu được không?"** → Đây là **hot key**. Cách xử lý: cache ở **nhiều tầng** (CDN cache chính response redirect, cache cục bộ trong process, Redis), nhận diện hot key (đếm access frequency) và **tách riêng key hot ra khỏi hash thường** (hash tag / key riêng), pre-warm cache, hoặc đẩy redirect lên CDN.
2. **"Sinh short code thế nào để không bị trùng khi chạy nhiều instance?"** → Đừng dùng `counter` trong memory của process. Dùng (a) ID do **DB sinh** (sequence/identity) rồi mã hóa Base62 — nhưng ID tăng dần lộ volume; (b) **UUID/random 48–56 bit** + unique constraint, retry khi trùng; (c) **Snowflake-like ID** (timestamp + worker id + counter) — cần cấu hình worker id không trùng.
3. **"Nếu hết hạn TTL, hoặc chủ link xóa link, cache đã nạp thì sao?"** → Cache entry phải mang **version/expiry ngắn hơn hoặc bằng** TTL của link; hoặc khi xóa link, **invalidate cache** (publish event để xóa key) và dùng **cache TTL ngắn (30–60 phút)** làm lưới an toàn. Trả lời thẳng: "em chấp nhận rằng trong tối đa TTL, một link đã xóa vẫn redirect — nếu yêu cầu xóa tức thời thì em cần kiểm tra trạng thái ở DB mỗi lần click, đánh đổi latency."

---

## S2. Hệ thống chat (real-time, read receipt, presence)

**Đề:** Thiết kế hệ thống nhắn tin: chat 1-1 và nhóm, gửi/nhận **real-time**, hiển thị **đã đọc**, hiển thị **đang online**.

**Yêu cầu tối thiểu:**
- Gửi/nhận tin nhắn real-time (WebSocket), có fallback khi offline
- Danh sách hội thoại, đếm tin chưa đọc
- Read receipt (đã đọc đến tin nào)
- Presence (online/offline/last seen)
- Push notification khi người nhận offline
- Tính năng: trả lời tin nhắn, gửi ảnh, tìm kiếm tin nhắn

**Giả định do bạn đặt:**
- DAU = 1.000.000; mỗi user gửi **20 tin/ngày** → 20M tin/ngày → **~232 tin/s ghi** (peak giả định ×3 → ~700)
- Mỗi user đọc feed chat **20 lần/ngày** → 20M lần đọc → **~232 đọc/s** (peak ~700)
- Số user online đồng thời giờ peak: **10% DAU = 100.000 connection WebSocket** (giả định)
- Mỗi tin nhắn ~500 byte; giữ lịch sử **2 năm**
- Yêu cầu: tin nhắn đến tay người nhận trong **< 1 giây**; read receipt trong < 2 giây

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** như trên. Điểm mấu chốt: **hệ thống có 2 vòng đời dữ liệu** — tin nhắn (bền vững, cần truy vấn lịch sử) và presence (tạm, không cần bền vững). Thiết kế 2 phần khác nhau.
2. **Scale:** ~700 QPS ghi/đọc; ~100k connection đồng thời; storage ~10 GB/ngày raw (giả định) → ~7 TB/2 năm.
3. **API + data model:** `POST /messages` (conversation_id, body, client_msg_id), `GET /conversations`, `POST /read-receipt`, `WS` channel. Bảng: `messages(conversation_id, seq, sender_id, body, created_at)` (partition theo `conversation_id`, sort theo `seq`), `conversation_members`, `user_conversation(user_id, last_read_seq, unread_count)`.
4. **Architecture:** WebSocket gateway (stateless) → ghi vào **hàng đợi partitioned theo conversation_id** → consumer đẩy tới các instance đang giữ connection của người nhận. Presence và unread count ở KV.
5. **Deep dive:** (a) **ordering + idempotent delivery**; (b) **presence** (TTL heartbeat, không ghi DB); (c) **read receipt** chỉ ghi khi *chuyển trạng thái*, không ghi mỗi tin.
6. **Trade-off & failure mode:** nếu hàng đợi lag → tin đến chậm (chấp nhận được); nếu gateway chết → client phải reconnect (cần resume token); nếu KV chết → unread count sai nhưng **không mất tin nhắn** (vì tin nằm ở DB).

**Kiến trúc (ASCII):**

```text
                    ┌───────────────┐        ┌──────────────────────┐
Mobile/Web ──WS──▶ │ WS Gateway xN │        │ REST API xN          │
                    │ (stateless)   │        │ (history, receipt)   │
                    └───────┬───────┘        └──────────┬───────────┘
                            │ write msg                 │ read/update
                            ▼                           ▼
                    ┌───────────────────────────────────────────┐
                    │  Message broker — topic theo conversation_id│
                    │  (ordering trong 1 partition = 1 hội thoại) │
                    └───────────────┬───────────────────────────┘
                                    │ consume
                    ┌───────────────▼───────────────────────────┐
                    │ Delivery workers: match msg → user online  │
                    │ → đẩy qua WS tới instance đang giữ conn   │
                    └───────────────────────────────────────────┘

Presence:   Client --heartbeat mỗi 10s--> KV (TTL 30s)  --offline--> push provider
Unread:     Redis: user:{id}:unread  (đếm nhanh)   +   DB: last_read_seq (nguồn sự thật)
History:    DB partitioned theo conversation_id, sort theo seq
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **WebSocket gateway riêng, stateless** | Giữ connection mà không giữ state → ngang hàng, scale ngang; tách bạch traffic real-time với REST | Cần quản lý connection (file descriptor, heartbeat, reconnect); thêm 1 loại hạ tầng |
| **Hàng đợi partition theo `conversation_id`** | Giữ **ordering** trong từng hội thoại (tin gửi sau không đến trước tin gửi trước) | Partition theo conversation có thể **không cân bằng** (1 nhóm hot) → cần partition count đủ lớn + cân bằng theo hash key |
| **At-least-once + client dedup theo `client_msg_id`** | Broker không đảm bảo exactly-once tới client; client sinh UUID nên dễ dedup | Client phải giữ `client_msg_id` để dedup; phức tạp hơn "chỉ cần at-least-once" |
| **Presence lưu KV với TTL, không lưu DB** | Presence là dữ liệu **tạm**; ghi DB tốn tài nguyên vô ích | Độ chính xác phụ thuộc heartbeat; mất mạng → hiện offline dù user đang online; "last seen" chỉ xấp xỉ |
| **Unread count lưu KV, nguồn sự thật ở DB (`last_read_seq`)** | Đếm unread cần đọc **rất nhanh** ở mỗi lần mở app | KV có thể lệch → cần **reconcile định kỳ** hoặc chấp nhận sai số ở mức vài tin |
| **Read receipt chỉ ghi khi chuyển trạng thái** | Ghi mỗi tin tạo 20M write/ngày vô nghĩa; chỉ cần biết "đã đọc đến tin nào" | Mất thông tin "A đã đọc lúc 10:05" chi tiết; cần thêm bảng receipt nếu muốn vẽ dấu tick từng tin |
| **Lưu tin nhắn ở DB partitioned theo `conversation_id`, sort theo `seq`** | Truy vấn lịch sử luôn theo 1 hội thoại → partition key khớp truy vấn; seq cho phép **đọc từ tin N trở đi** (incremental sync) | Một hội thoại rất nhiều tin → partition nóng; cần cơ chế "split partition" hoặc giới hạn quy mô nhóm |
| **Push notification cho thiết bị offline** | Bắt buộc với mobile | Phụ thuộc bên thứ ba (APNs/FCM) → cần retry, thứ tự không chắc, token có thể hết hạn |
| **Ảnh/attachment: upload thẳng lên object storage qua presigned URL** | Tin nhắn chỉ mang URL/metadata; không đẩy binary qua WebSocket | Cần 2 bước (upload xong mới gửi được link); cần dọn file rác |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Làm sao đảm bảo tin nhắn không bị mất nếu hàng đợi lỗi giữa lúc gửi?"** → Trả lời theo hướng: **write vào DB trước (nguồn sự thật), sau đó publish event**; dùng **outbox pattern** (ghi outbox row trong cùng transaction, một worker đọc outbox rồi publish) để tránh mất event khi DB commit xong nhưng broker chưa nhận. Nếu broker down → tin vẫn nằm trong DB và client có thể **poll/retry bằng seq** để đồng bộ.
2. **"Tin nhắn có tới đúng thứ tự không khi người dùng đổi thiết bị (2 máy đang online)?"** → Ordering đảm bảo ở mức **partition** (cùng 1 conversation), không đảm bảo giữa các thiết bị của cùng 1 user một cách tuyệt đối → cần `seq` hiển thị trên client và client tự sắp lại theo seq, không theo thời gian nhận.
3. **"10 triệu người online cùng lúc thì hệ thống chịu được không, và memory thế nào?"** → Tính bằng Little's Law và số file descriptor; nếu mỗi connection tốn ~10–20 KB bộ nhớ trong gateway → 100k connection ≈ vài GB, cần **nhiều instance gateway** chia tải; mỗi instance chỉ giữ connection của client nó.

---

## S3. News feed (fan-out on write vs fan-out on read)

**Đề:** Thiết kế feed tin tức: người dùng đăng bài, feed hiển thị bài từ những người họ theo dõi, feed được **xếp hạng** và **phân trang**.

**Yêu cầu tối thiểu:**
- Đăng bài (text, ảnh)
- Feed cá nhân hoá theo người theo dõi, có phân trang (cuộn liên tục)
- Xếp hạng: mới + tương tác + quan hệ
- Xóa bài → phải biến mất khỏi feed
- Bình luận, like, chia sẻ (tương tác tạo thêm tín hiệu cho ranking)

**Giả định do bạn đặt:**
- DAU = 1.000.000; mỗi user đăng **5 bài/ngày** → 5M bài/ngày → **~58 ghi/s** (peak ~175)
- Mỗi user mở feed **10 lần/ngày** → 10M lần đọc → **~116 đọc/s** (peak ~350)
- Mỗi user theo dõi trung bình **50 người**; 1% là "celebrity" với 1M+ follower (giả định)
- Feed trả về **20 bài**, mỗi bài ~1KB → payload ~20KB
- Bandwidth: 350 × 20KB ≈ **7 MB/s** (giả định)
- Storage bài viết: 5M × 2KB × 365 ≈ 3.6 TB/năm + index

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** feed = "bài từ người tôi theo dõi", xếp hạng, phân trang, xóa được. Tính năng phụ (khuyến nghị người lạ) để sau.
2. **Scale:** ~350 QPS đọc, ~175 QPS ghi (giả định). Nhận ra đây là bài **về write amplification vs read latency**.
3. **API + data model:** `POST /posts`, `GET /feed?cursor=...`, `POST /follow`. Bảng: `posts(id, author_id, content, created_at)`, `follows(follower_id, followee_id)`, `feed_items(user_id, post_id, score, created_at)` (bảng feed riêng nếu fan-out on write).
4. **Architecture:** so sánh 2 chiến lược, chọn **hybrid**.
5. **Deep dive:** (a) **write amplification** khi có celebrity; (b) **phân trang không ổn định** (offset vs cursor); (c) **xóa bài** phải xóa ở nhiều nơi.
6. **Trade-off & failure mode:** fan-out trễ (bài mới chưa hiện ngay) chấp nhận được; nếu bảng feed phình to → cần TTL và cắt bỏ bản ghi cũ.

**Kiến trúc (ASCII) — mô hình hybrid (fan-out trên cả write lẫn read):**

```text
  POST /posts
      │
      ▼
  ┌──────────┐   ghi bài         ┌───────────────┐
  │ Post svc │──────────────────▶│  Post store   │ (Postgres / KV)
  └────┬─────┘                   └───────────────┘
       │ publish event
       ▼
  ┌──────────────────────────────────────────────────┐
  │  Fan-out worker                                  │
  │   - follower thường (≤ N người): fan-out on WRITE│
  │     → ghi "feed_items" cho từng follower         │
  │   - celebrity (> N người): KHÔNG ghi             │
  │     → đánh dấu, để lúc đọc mới pull             │
  └───────────────┬──────────────────────────────────┘
                  ▼
          ┌──────────────────┐
          │ Feed store (KV)  │  user_id → list(post_id, score)
          │ TTL 7 ngày       │
          └──────────────────┘

  GET /feed
      │
      ├─▶ lấy N bài từ Feed store (fan-out part)      ── phần chính
      └─▶ pull bài từ celebrity list, merge + rank      ── phần bổ sung
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Fan-out on write** (ghi sẵn vào feed từng follower) | Đọc feed rất nhanh (1 lần đọc KV); độ trễ đọc thấp, không phụ thuộc lúc ghi | **Write amplification**: 1 bài × 50 follower = 50 ghi; celebrity có thể 1M ghi/bài → không chịu nổi |
| **Fan-out on read** (đọc lúc mở feed mới gom từ nguồn) | Không nhân bản khi ghi → ghi rẻ; linh hoạt cho thuật toán xếp hạng thay đổi | **Đọc nặng**: 1 request feed = 50 lần đọc ở nguồn → tăng tải và độ trễ; khó cache |
| **Hybrid: fan-out cho người thường, pull cho celebrity** | Cân bằng: 99% follower là người thường (write rẻ, đọc nhanh); chỉ vài celebrity mới cần pull | Phức tạp hơn, phải biết ngưỡng N; feed của người theo dõi celebrity có **độ trễ** (phải chờ pull) |
| **Lưu feed dạng list trong KV** với TTL 7 ngày | Đọc tuần tự bằng cursor, không cần query phức tạp; tự xóa bằng TTL | Tốn memory/bộ nhớ đĩa; xóa 1 bài giữa list khó (thường đánh dấu "ẩn" rồi lọc khi đọc) |
| **Cursor (keyset pagination) thay vì OFFSET** | OFFSET lấy 1000 bài rồi bỏ 990 → tốn; và **dữ liệu thay đổi giữa chừng** → trùng/mất bài | Cursor phức tạp hơn (encode key + score), không "nhảy tới trang 10" được |
| **Xếp hạng khi ghi (score cố định) thay vì khi đọc** | Feed store lưu sẵn score → đọc chỉ cần sort theo score đã lưu | Không phản ánh tương tác **sau** khi bài đã đăng (score cũ); phải có cơ chế cập nhật score định kỳ (re-rank job) |
| **Lưu `score` cố định + re-rank định kỳ** | Cân bằng giữa tốc độ đọc và chất lượng ranking | Tốn job; vẫn không real-time |
| **Xóa bài → ghi "tombstone" và lọc khi đọc** | Xóa hàng loạt bản ghi feed rất tốn và không atomic | Đọc phải lọc → lệch nhẹ giữa các instance; cần dọn tombstone định kỳ |
| **Tách "nguồn sự thật" (post store) khỏi "feed store"** | Feed là dữ liệu dẫn xuất, có thể xóa dựng lại | Feed có thể lệch → cần job rebuild khi phát hiện lệch |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"1 người có 1 triệu follower đăng bài — hệ thống của bạn làm gì?"** → Đây là câu hỏi quyết định. Trả lời: đó là lý do phải có **hybrid**. Với ngưỡng (giả định 10.000 follower), người vượt ngưỡng được đưa vào **celebrity list**; lúc đọc feed, hệ thống **pull** bài mới của họ (theo `last_fetched_seq` để không đọc lại) rồi merge vào kết quả. Đánh đổi: feed của người theo dõi celebrity có **độ trễ vài giây** — chấp nhận được, và chính là lý do feed bình thường phải đi fan-out on write.
2. **"Người dùng cuộn feed thấy bài trùng lặp ở trang 2 — tại sao?"** → Vì **offset pagination** trên dữ liệu động. Giải pháp: **cursor** = `(score, post_id)` của bài cuối đã trả, truy vấn `WHERE (score, post_id) < (last_score, last_id) ORDER BY score DESC, post_id DESC`. Cũng nên nói thêm: nếu có nhiều bài cùng score thì cần **tiebreaker** (post_id) để thứ tự ổn định — không thì cursor bị "rơi" bài.
3. **"Bạn có thể loại bỏ fan-out on write hoàn toàn không?"** → Có thể, nếu chấp nhận đọc nặng hơn — dùng **pull-based kèm cache tầng** (cache trang feed đầu theo user trong KV với TTL ngắn). Nhưng đổi lại độ trễ và tải lên nguồn tăng; và thuật toán ranking linh hoạt hơn. Đây là câu hỏi hay để xem candidate có nhìn thấy **đánh đổi** hay không.

---

## S4. Hệ thống đặt vé sự kiện (flash sale, chống oversell, giữ chỗ có timeout)

**Đề:** Thiết kế hệ thống bán vé sự kiện. Khi mở bán **flash sale**, lượng người truy cập vượt xa số vé.

**Yêu cầu tối thiểu:**
- Quản lý sự kiện, hạng vé (VIP/A/B), sơ đồ ghế
- **Giữ chỗ (hold) có thời gian** (ví dụ 10 phút) rồi tự hết hạn nếu không thanh toán
- **Chống oversell tuyệt đối**: không bao giờ bán vượt số vé
- Thanh toán, hoàn tiền, hủy đơn
- Chống bot: mỗi tài khoản giới hạn số vé, hàng chờ ảo (waiting room), captcha
- Trả về **vị trí trong hàng chờ** cho người dùng

**Giả định do bạn đặt:**
- 1 sự kiện lớn: **100.000 vé**; mở bán flash sale, **500.000 người** truy cập trong 60 giây đầu
- Giữ chỗ tối đa 10 phút; tỷ lệ chuyển hold → thanh toán giả định 50%
- Peak **~8.000 request/s** vào API giữ chỗ (giả định)
- Yêu cầu cứng: **0 oversell**; xác nhận giữ chỗ trong < 200ms

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** chống oversell là ràng buộc cứng số 1; giữ chỗ có timeout; chống bot.
2. **Scale:** peak ~8.000 req/s (giả định) — đây là hệ thống **spiky**, đỉnh rất hẹp.
3. **API + data model:** `POST /holds` (event_id, tier_id, qty, user_id) → trả `hold_id` + `expires_at`; `POST /orders` (hold_id, payment_id) → mua; `DELETE /holds/{id}` → hủy. Bảng: `tickets(event_id, tier_id, total, held, sold)`; `holds(hold_id, user_id, qty, expires_at, status)`; `orders(order_id, hold_id, user_id, status)`.
4. **Architecture:** tầng edge có **hàng chờ ảo (waiting room)** để giới hạn tốc độ vào phía sau; tầng service xử lý hold **nguyên tử**; tầng data có KV (Redis) làm **cổng kiểm soát tồn kho** + DB làm nguồn sự thật tài chính.
5. **Deep dive:** (a) **cơ chế chống oversell nguyên tử**; (b) **timeout của hold và race với thanh toán**; (c) **chống bot & hàng chờ**.
6. **Trade-off & failure mode:** Redis là cổng nhanh nhưng **volatile** → phải có DB làm chốt chặn cuối; nếu Redis mất dữ liệu → kiểm tra lại tồn kho trong DB.

**Kiến trúc (ASCII):**

```text
Client ──▶ CDN ──▶ Waiting Room (token queue)
                      │ cấp token khi tới lượt (giả định: ~2.000 lượt/s)
                      ▼
                ┌──────────────────────────────────┐
                │ Ticket service (nhiều instance)  │
                │  POST /holds                     │
                │  1) kiểm tra user quota          │
                │  2) giữ chỗ NGUYÊN TỬ (Lua)      │
                │  3) ghi hold row (async/queue)    │
                │  4) trả hold_id + expires_at     │
                └───────────────┬──────────────────┘
                                │ script Lua atomic
                                ▼
                     ┌──────────────────────┐
                     │ Redis: tồn kho + hold│  ← cổng kiểm soát nhanh
                     │ (TTL cho hold)       │
                     └──────────┬───────────┘
                                │ event
                                ▼
                     ┌──────────────────────┐
                     │ Postgres: tickets,   │  ← nguồn sự thật
                     │ holds, orders        │
                     └──────────────────────┘

Timeout: key hold có TTL 10 phút (Redis tự xóa) + worker quét định kỳ các hold hết hạn để trả vé về kho.
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Hold được tạo bằng thao tác nguyên tử (Lua script trên Redis)** | Kiểm tra tồn kho + trừ + tạo hold là **một bước nguyên tử** → không có cửa sổ race | Redis là nguồn tồn kho "nóng" → nếu mất dữ liệu sẽ mất thông tin tồn kho → phải đồng bộ về DB và có **cơ chế đối soát** |
| **DB là nguồn sự thật, Redis là cổng kiểm soát** | Redis nhanh cho peak, DB bền cho tài chính; khi thanh toán, **chốt lại trong DB bằng transaction** (update có điều kiện) | 2 nguồn số → phải thiết kế đồng bộ & đối soát, không được để lệch |
| **Update có điều kiện trong DB: `UPDATE tickets SET held=held+N WHERE event_id=? AND held+sold+N <= total`** | Chốt chặn cuối cùng ở tầng DB — **oversell = 0** bằng điều kiện, không phải bằng khóa | Có thể phải retry khi update ảnh hưởng 0 dòng (hết vé) → trả lỗi "hết vé" |
| **Giữ chỗ có TTL (timeout)** | Trả vé về kho khi user không thanh toán → tăng tỷ lệ bán; mô hình quen thuộc với user | Người dùng có thể mất vé đang trả tiền nếu hết 10 phút → cần **cảnh báo và gia hạn** (extend hold) |
| **Race giữa hết hạn hold và thanh toán** | Xử lý bằng cách khi thanh toán, **verify hold còn hợp lệ (chưa expired, đúng user)** trong cùng thao tác nguyên tử; nếu đã hết hạn → trả lỗi và hoàn tiền | Cần xử lý trường hợp "tiền đã trừ nhưng hold hết hạn" → saga + hoàn tiền tự động |
| **Chống oversell bằng hàng đợi ảo (waiting room)** | Chặn ngay từ edge, giảm tải xuống DB, trả "vị trí hàng" cho user → UX tốt thay vì để user refresh trang lỗi | Nhiều người chờ sẽ bỏ đi → có thể giảm tỷ lệ bán; cần ước lượng tốc độ cấp token |
| **Giới hạn số vé theo user/tài khoản/thiết bị** | Chống bot đơn giản, hiệu quả hơn nhiều so với CAPTCHA | Dễ bị lách bằng nhiều tài khoản → cần thêm tín hiệu hành vi |
| **Idempotency-Key cho POST /orders** | Bấm nút 2 lần / retry mạng không được tạo 2 đơn | Cần lưu key → response để trả lại kết quả cũ; tốn 1 bảng tra cứu |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Bạn bảo đảm không oversell bằng cách nào, nếu Redis chết giữa lúc flash sale?"** → Trả lời có 2 lớp: (1) **Redis không phải nguồn duy nhất** — mỗi lần hold, hệ thống ghi 1 dòng `holds` ở DB (hoặc vào queue bền vững) và **đối soát** với tồn kho DB; (2) **chốt chặn cuối cùng ở DB** bằng update có điều kiện `held+sold+qty <= total` — điều kiện này đảm bảo **0 oversell bất kể Redis có còn hay không**. Nếu Redis mất và có nhiều hold "bay", hệ thống chấp nhận **bán thiếu** (under-sell) chứ không bán vượt (over-sell) — đó là đánh đổi đúng.
2. **"Người dùng đang thanh toán thì hold hết hạn, xử lý thế nào?"** → Đây là race kinh điển. Cách an toàn: **đóng băng hold trước khi thanh toán** — khi bắt đầu thanh toán, đánh dấu hold là `PAYING` và **gia hạn TTL thêm vài phút** (hoặc gỡ TTL, để worker quét theo `expires_at` thay vì theo key TTL). Nếu thanh toán thất bại → chuyển hold về `EXPIRED` và trả vé về kho. Nếu thanh toán thành công sau khi hold đã trả về kho → phải **bán lại cho người khác** → hoàn tiền ngay, và báo cáo sự cố.
3. **"8.000 req/s vào DB thì làm sao?"** → Đây là lý do có **waiting room** + **Redis cổng kiểm soát**: phần lớn request bị chặn ở tầng edge, chỉ phần đi qua được tới phía sau. Nếu phải đẩy 8.000 write/s xuống Postgres thì cần **partition theo `event_id`** để ghi song song, và dùng **write path không đồng bộ** (ghi queue → worker ghi DB theo batch).

---

## S5. Rate limiter / anti-abuse ở tầng API

**Đề:** Thiết kế rate limiter phân tán cho hệ thống API, chống lạm dụng và bảo vệ hệ thống.

**Yêu cầu tối thiểu:**
- Giới hạn theo: user, IP, API key, tenant, endpoint (mỗi endpoint một "giá" khác nhau)
- Cho phép **burst** nhưng không vượt tổng quota theo chu kỳ
- Trả header thông tin còn lại quota + `429` khi vượt
- Hoạt động khi có nhiều instance; chịu được việc Redis chậm/chết
- Có whitelist/bypass cho service nội bộ và admin

**Giả định do bạn đặt:**
- Tổng traffic API ~2.000 QPS (giả định), 100 instance
- Quota ví dụ: user thường 100 req/phút; endpoint tìm kiếm 10 req/phút; endpoint đăng ký 3 req/giờ
- Chống bot: đăng ký tài khoản giới hạn theo IP/thiết bị

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** định nghĩa "giới hạn" là quota theo chu kỳ + burst; định nghĩa hành vi khi vượt (429 hay chặn im lặng); định nghĩa key nào dùng để tính.
2. **Scale:** 2.000 QPS trên 100 instance → mỗi instance 20 QPS; nếu không có L1 cache, mỗi request đều gọi Redis (2.000 ops/s — Redis chịu được nhưng thêm latency).
3. **API + data model:** middleware trước handler; key = `(subject, rule_id, window)`; value = token count / last refill.
4. **Architecture:** 2 tầng: **L1 cục bộ trong process** (đọc nhanh, không mạng) + **L2 tập trung (Redis)** là nguồn chuẩn.
5. **Deep dive:** (a) chọn thuật toán; (b) **tính đúng khi có N instance**; (c) **fail-open vs fail-closed**.
6. **Trade-off & failure mode:** Redis chết thì cho qua (fail-open) hay chặn (fail-closed); công cụ admin override.

**Kiến trúc (ASCII):**

```text
Client ──▶ WAF / LB ──▶ API Instance
                          │
                   ┌──────▼───────┐
                   │ Rate limiter  │  1) L1: cache cục bộ (in-process)
                   │  middleware   │  2) L2: Redis (Lua atomic) khi cần chính xác
                   └──────┬───────┘
                          │ hit → cho qua
                          │ vượt → 429 + Retry-After + header quota
                          ▼
                     Handler

  Redis keys:  rl:{rule}:{subject}:{window}   (token bucket / sliding counter)
  Script Lua:  kiểm tra + trừ + ghi trong MỘT thao tác nguyên tử
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Token bucket** | Cho phép burst (người dùng thật đôi lúc gọi liên tục vẫn OK) nhưng giữ tốc độ trung bình; dễ hiểu, dễ giải thích | Cần theo dõi thời gian → cần đồng hồ đồng bộ giữa các instance (dùng timestamp từ server, chấp nhận sai số nhỏ) |
| **Fixed window** | Rẻ nhất, 1 key đếm, O(1) | **Biên giờ**: có thể gọi 2× quota ở ranh giới 2 chu kỳ liên tiếp |
| **Sliding window log** | Chính xác nhất | Tốn memory bằng số request trong cửa sổ; O(log N) mỗi lần → không scale cho traffic cao |
| **Sliding window counter (ước lượng)** | Cân bằng: dùng counter của chu kỳ hiện tại + ước lượng phần của chu kỳ trước | Sai số xấp xỉ ở ranh giới (chấp nhận được) |
| **Lua script trên Redis cho phép chặn nhiều thao tác** | "Kiểm tra rồi mới trừ" phải là **nguyên tử**, nếu không nhiều request cùng lúc sẽ vượt quota | Mỗi request = 1 round-trip Redis (thêm latency ~0.5–1ms); phải cân nhắc timeout |
| **L1 cache cục bộ (in-process) + L2 Redis** | Giảm 90%+ số round-trip Redis ở traffic cao; L1 phản hồi trong microsecond | L1 **không đồng bộ** giữa các instance → quota thực tế = quota × số instance (nếu mỗi instance có L1 riêng) → phải **chia quota** cho từng instance hoặc dùng cơ chế chia theo hash nhất quán |
| **Đặt rate limit ở CẢ gateway lẫn application** | Gateway chặn flood tổng quát rẻ (edge); app áp quota nghiệp vụ (user VIP, tenant có hợp đồng riêng) | 2 nơi cấu hình quota → dễ lệch, phải quy ước rõ quota nào là "cuối cùng" |
| **Fail-open khi Redis chết** | Tính sẵn làm hỏng hệ thống còn tệ hơn là mất rate limit; phục vụ ưu tiên độ ổn định | Kẻ xấu có thể **cố ý làm Redis chết** để bỏ rate limit → cần kèm giới hạn cứng ở tầng gateway (không phụ thuộc Redis) |
| **Fail-closed ở endpoint nhạy cảm (đăng nhập, đăng ký, thanh toán)** | Endpoint này bị spam tốn hơn nhiều so với thiệt hại của việc chặn nhầm | Chặn nhầm người dùng thật khi Redis chết → cần nới dần và báo người dùng |
| **Quota theo "chi phí" (weight) chứ không phải số request** | Endpoint nặng (export, search, tạo báo cáo) tốn hơn nhiều → tính theo weight | Phức tạp hơn; cần công cụ quản trị quota theo rule |
| **Header `X-RateLimit-*` + `Retry-After` + 429** | Client biết còn bao nhiêu quota và khi nào thử lại → tránh retry dồn dập | Lộ thông tin hành vi, không phải vấn đề lớn |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Bạn có 100 instance, mỗi instance một cache cục bộ. Vậy user thật sự bị giới hạn bao nhiêu request?"** → Đây là câu hỏi bắt lỗi phổ biến nhất. Trả lời: nếu mỗi instance giữ L1 riêng với cùng quota, thì **hiệu lực = quota × số instance**. Cách xử lý: (a) **chia quota theo instance** (mỗi instance giữ 1/N quota, dùng hash nhất quán để request của 1 user luôn rơi về cùng instance → quota đúng tuyệt đối, nhưng mất tính linh hoạt khi scale); (b) **L1 chỉ là cache âm** — L2 Redis là quyết định, L1 chỉ phục vụ "chắc chắn dưới ngưỡng" và TTL ngắn; (c) chỉ dùng L2 với batching (gộp nhiều request). Phải nói rõ cách mình chọn và **đánh đổi**.
2. **"Rate limit theo IP có ổn không khi nhiều người dùng chung NAT (mạng viễn thông, Wi-Fi công ty)?"** → Không ổn nếu đó là tín hiệu duy nhất. Kết hợp nhiềi tín hiệu: user id (đã đăng nhập) > API key > IP + device fingerprint; và dùng **quota theo tài khoản** cho endpoint quan trọng.
3. **"Anti-abuse thì khác rate limit như thế nào?"** → Rate limit **giảm tần suất**; anti-abuse **phát hiện hành vi xấu**: tài khoản vừa tạo đăng 50 bài, cùng IP đăng ký 100 tài khoản, nội dung trùng lặp. Cần lớp phát hiện (rule + theo dõi hành vi + mô hình) và lớp xử lý (cảnh báo, yêu cầu CAPTCHA, khoá tạm, khoá vĩnh viễn) — tách khỏi đường ghi cứng.

---

## S6. Hệ thống thông báo (push + email + SMS, fanout, retry, template)

**Đề:** Thiết kế hệ thống gửi thông báo đa kênh cho người dùng: push notification, email, SMS, và in-app.

**Yêu cầu tối thiểu:**
- Template thông báo (nhiều ngôn ngữ, có biến)
- Bốn kênh, mỗi kênh có provider khác nhau
- Tôn trọng **preference của user** (tắt kênh, quiet hours)
- Retry khi gửi lỗi, lưu trạng thái gửi (delivered / failed / opened)
- Không gửi trùng khi event được xử lý lại (idempotent)
- Gửi hàng loạt (mass notification) — ví dụ thông báo khuyến mãi

**Giả định do bạn đặt:**
- 5.000.000 user; **20 triệu thông báo/ngày** → **~232 thông báo/s** trung bình, peak giả định ×5 (giờ cao điểm) → **~1.200/s**
- Chi phí giả định: SMS đắt hơn nhiều so với push/email; tỷ lệ mở email ~20%, push ~8% (con số minh họa, không phải số thật)
- Yêu cầu: gửi trong < 30 giây sau event; trạng thái gửi cập nhật trong < 1 phút

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** kênh, template, preference, retry, trạng thái, dedup, mass-send.
2. **Scale:** ~1.200/s peak; 20M/ngày → cần tách **luồng giao dịch (1 thông báo)** và **luồng mass (1 event → N thông báo)** vì bản chất khác nhau.
3. **API + data model:** `POST /notifications` (template_id, user_id, vars), `POST /campaigns` (mass). Bảng: `notifications(id, user_id, channel, template_id, vars, status, provider_ref, created_at)`; `notification_preferences(user_id, channel, enabled, quiet_hours)`; `templates(id, channel, locale, version, body)`.
4. **Architecture:** event → hàng đợi (partition theo `user_id` để giữ thứ tự) → notification service (đọc pref, render template) → hàng đợi riêng **cho từng kênh** → provider adapter → webhook cập nhật trạng thái.
5. **Deep dive:** (a) **fanout lớn** (thông báo tới 1M người); (b) **retry & dedup**; (c) **template version**.
6. **Trade-off & failure mode:** provider down → retry với backoff rồi DLQ; nếu kênh SMS hết tiền → ưu tiên kênh khác theo preference.

**Kiến trúc (ASCII):**

```text
Domain event (đặt vé, chat, khuyến mãi)
        │
        ▼
  ┌──────────────────┐   partition theo user_id
  │ Kafka topic      │   (giữ thứ tự thông báo của 1 user)
  │ "notifications"  │
  └────────┬─────────┘
           ▼
  ┌─────────────────────────────────────┐
  │ Notification service                │
  │  1) đọc preference (user tắt kênh?) │
  │  2) quiet hours?                     │
  │  3) render template theo locale      │
  │  4) dedup key = hash(event,user,ch)  │
  └────┬───────────┬───────────┬────────┘
       ▼           ▼           ▼
  topic:push   topic:email   topic:sms     (mỗi kênh 1 queue riêng)
       │           │           │
       ▼           ▼           ▼
  ┌─────────┐ ┌────────┐ ┌─────────┐
  │Push wkr │ │Email   │ │SMS wkr  │  ← retry + backoff + DLQ riêng
  └────┬────┘ └────┬───┘ └────┬────┘
       └────────────┴──────────┘
                    ▼
            Provider (APNs/FCM, SMTP, SMS gateway)
                    │  webhook/callback
                    ▼
            ┌──────────────────────┐
            │ Callback service     │ → cập nhật status (delivered/failed)
            │ idempotent           │
            └──────────────────────┘
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Queue riêng cho từng kênh** | Provider push chậm/chết **không được chặn** email/SMS; mỗi kênh có retry policy, quota, giá khác nhau | Nhiều topic → nhiều cấu hình consumer; tổng message tăng |
| **Partition theo `user_id`** | Giữ **thứ tự thông báo** của 1 user (quan trọng cho OTP, cảnh báo tài chính) | User "nóng" tạo partition nóng; nhiều user/partition → phân bố lệch |
| **Dedup key = hash(event_id, user_id, channel)** | Đảm bảo xử lý lại event không gửi trùng; unique constraint trong DB | Cần lưu key; nếu cùng nội dung nhưng khác event_id thì vẫn gửi lại (đúng — 2 sự kiện khác nhau) |
| **Template có version trong DB** | Đổi nội dung template mà không phá thông báo đang gửi; audit được | Bảng template phình; cần quy trình publish version |
| **Pre-check preference trước khi render** | Không render/gửi thừa; tiết kiệm chi phí SMS | Preference đọc từ cache → có thể trễ vài giây so với lúc user vừa tắt kênh |
| **Retry theo exponential backoff + jitter, DLQ sau N lần** | Không dồn retry ngay lập tức lúc provider vừa lỗi (làm nó chết hẳn) | Số lần retry × số message = chi phí; cần DLQ có người trực để xử lý |
| **Phân biệt lỗi tạm vs lỗi vĩnh viễn** | Token push hết hạn / email bounce → không retry vô ích, đánh dấu failed | Cần mapping mã lỗi của provider; mapping sai sẽ retry mù |
| **Mass-send tách khỏi luồng giao dịch** | 1 campaign tới 1M người tạo 1M message; nếu đi chung queue sẽ làm nghẽn thông báo giao dịch | 2 hệ thống (2 template, 2 logic preference, 2 cách đo) |
| **Callback/webhook xử lý idempotent** | Provider gửi lại callback (retry phía họ) không được đếm 2 lần | Cần lưu `provider_ref` + unique |
| **Không gửi trong quiet hours (giờ ngủ)** | Tôn trọng người dùng, giảm kích hoạt push bị tắt | Tin khẩn (OTP, giao dịch) phải **ngoại lệ** → cần phân loại template theo mức ưu tiên |
| **Dùng dịch vụ email/sms bên thứ ba thay vì tự gửi** | Độ tin cậy deliverability (SPF/DKIM, bounce, blacklist) là công việc rất lớn | Phụ thuộc vendor, có chi phí theo lượng, rủi ro vendor lock-in |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Có 1 triệu người cần nhận thông báo cùng lúc. Bạn làm gì?"** → Đây là **fan-out lớn**. Cách xử lý: (1) **không tạo 1M message cùng lúc** — tạo một **campaign job** và để worker sinh message theo lô, giới hạn tốc độ (ví dụ 5.000/s) để không làm sập provider; (2) chia nhỏ theo **shard** để chạy song song; (3) **preference check trước khi tạo message** để không tạo 1M rồi mới lọc còn 300k; (4) ghi nhận **tiến độ campaign** để chạy lại được (idempotent theo `campaign_id + user_id`).
2. **"User tắt push nhưng bật email — làm sao bạn biết khi render?"** → Đọc preference từ store (cache với TTL ngắn, ví dụ 1–5 phút). Nếu lo lắng về tính tức thời, dùng **sự kiện thay đổi preference** để **invalidate cache**. Đánh đổi: đọc preference trực tiếp từ DB mỗi lần gửi → tốn 1 read/notification (20M/ngày → 230 read/s, chấp nhận được nếu cache tốt, nhưng vẫn nên cache).
3. **"Provider SMS trả về 'đã nhận' nhưng người dùng nói không nhận. Bạn giải quyết thế nào?"** → Phân biệt rõ **delivery status vs. actual receipt**: có trạng thái "gửi thành công tới provider", "provider đã gửi tới carrier", "carrier đã gửi tới máy" — mỗi bước là một trạng thái riêng. Cần cơ chế **báo cáo người dùng** (nút "không nhận được") để đưa vào hàng đợi điều tra, và dùng số liệu delivery rate theo provider để tự động đổi nhà cung cấp.

---

## S7. Video streaming / lưu trữ media (upload, transcode, CDN)

**Đề:** Thiết kế hệ thống lưu trữ và phát trực tiếp video (như YouTube/TikTok).

**Yêu cầu tối thiểu:**
- Upload video lớn (hàng GB), có tiến trình, phải bền vững
- Transcode thành nhiều chất lượng (360p/720p/1080p) + tạo thumbnail, phụ đề
- Phát trực tiếp với **adaptive bitrate** (chất lượng tự đổi theo băng thông)
- CDN phục vụ, có kiểm soát truy cập (signed URL) nếu video riêng tư
- Xem lại, tìm kiếm trong video, kiểm duyệt nội dung

**Giả định do bạn đặt:**
- **10.000 video tải lên/ngày**; trung bình 300MB/video (giả định)
- Xem: **100.000 giờ xem/ngày**, bitrate trung bình giả định 2 Mbps
- Lưu trữ thô: 10.000 × 300MB = **3 TB/ngày** → **~1.1 TB/năm** (giả định)
- Băng thông phát: 100.000 giờ × 3600s × 2 Mbps ÷ 8 ≈ **90 TB/ngày** egress (giả định)
- Yêu cầu: thời gian từ lúc upload xong đến lúc xem được ~1–3 giờ (transcode); start playback < 2 giây

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** upload bền, transcode, phát, kiểm duyệt, bảo vệ nội dung riêng tư.
2. **Scale:** 90 TB/ngày egress → **chi phí băng thông là hạng mục lớn nhất** → CDN là bắt buộc, không phải tùy chọn.
3. **API + data model:** `POST /videos` (tạo upload session), `POST /videos/{id}/complete`, `GET /videos/{id}/playback` (trả manifest). Bảng: `videos(id, owner_id, status, duration, source_key, visibility)`; `video_assets(video_id, codec, resolution, bitrate, storage_key)`; `playback_sessions`.
4. **Architecture:** client upload thẳng lên object storage qua **presigned URL** → event → **transcode worker** (hàng đợi, autoscale) → tạo ladder + HLS/DASH segments → lưu object storage → **CDN** phục vụ.
5. **Deep dive:** (a) upload đường lớn không đi qua app server; (b) **chi phí egress** và CDN; (c) **bảo mật video riêng tư** (signed URL có thời hạn).
6. **Trade-off & failure mode:** transcode chậm → video chưa sẵn sàng (trạng thái `PROCESSING` + thông báo); CDN cache miss (video mới) → origin chịu tải; object storage không bao giờ mất nhưng cần kiểm tra định kỳ.

**Kiến trúc (ASCII):**

```text
Creator app
   │ 1. POST /videos → tạo session
   ▼
┌──────────────────┐  trả presigned URL (multipart)  ┌──────────────────┐
│ Video API        │ ──────────────────────────────▶ │ Object storage   │
└──────────────────┘                                  │ (nguồn gốc)      │
   ▲                                                  └────────┬─────────┘
   │ 3. webhook "complete"                                    │ event
   │                                                           ▼
   │                                              ┌────────────────────┐
   │                                              │ Queue (transcode)  │
   │                                              └─────────┬──────────┘
   │                                                        ▼
   │                                     ┌──────────────────────────────┐
   │                                     │ Transcode worker (autoscale) │
   │                                     │ 360p/720p/1080p + HLS/DASH   │
   │                                     │ + thumbnail + phụ đề (ASR)   │
   │                                     └──────────────┬───────────────┘
   │                                                    ▼
   │                                     ┌──────────────────────────────┐
   │                                     │ Object storage (biến thể)   │
   │                                     └──────────────┬───────────────┘
   │ 2. GET /playback → trả manifest URL                  │
   ▼                                                    ▼
┌──────────────────┐   signed URL    ┌──────────────────────────────┐
│ CDN (edge)       │ ◀────────────── │ Origin (object storage)      │
└──────────────────┘                 └──────────────────────────────┘
      ▲
      │ video segments (immutable → cache TTL dài)
  Viewer app (chọn chất lượng theo băng thông đo được)
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đời |
|---|---|---|
| **Client upload thẳng lên object storage (presigned URL)** | Video 300MB đi qua app server sẽ giết hệ thống; upload trực tiếp = app server chỉ ký URL | Cần multipart upload để resume; app không kiểm soát được nội dung → phải kiểm tra sau khi upload (virus scan, moderation) |
| **Presigned URL có thời hạn ngắn (vài phút)** | Giảm rủi ro URL bị lộ và bị dùng lại để upload | Client upload video lớn mất > thời hạn → phải cho gia hạn hoặc cấp URL dài hơn |
| **Hàng đợi transcode + worker autoscale** | Transcode là việc nặng, chạy song song, không được chặn upload; **ngang hàng → ngang hàng** | Độ trời xem được video sau upload (giả định 1–3 giờ); cần ưu tiên cho video nổi bật |
| **Transcode idempotent theo hash nội dung** | Upload lại cùng file không làm lại công việc | Cần tính hash (tốn CPU ở client hoặc worker) |
| **Ladder nhiều chất lượng + HLS/DASH segment (2–6 giây)** | Người xem đổi chất lượng mượt; segment nhỏ → seek nhanh; phát trên nhiều thiết bị | Nhiều biến thể → nhiều dung lượng lưu trữ; segment nhỏ → nhiều request HTTP (CDN xử lý) |
| **CDN cho mọi video** | 90 TB/ngày egress từ origin sẽ không khả thi về chi phí và băng thông | Chi phí CDN; cần chiến lược cache (TTL dài vì nội dung bất biến) |
| **Tên file có hash nội dung → nội dung bất biến → cache TTL dài (vd 1 năm)** | Video không bao giờ đổi → cache vô hạn về mặt lý thuyết | Xóa video không xóa ngay ở CDN → dùng purge/invalidate |
| **Signed URL cho video riêng tư** | Chống tải video trái phép | Signed URL hết hạn giữa lúc xem video dài → cần ký ở mức **manifest/playlist** với TTL dài, và ký từng segment nếu cần kiểm soát chặt hơn |
| **Tách video công khai (CDN cache rộng) và riêng tư (signed, cache hạn chế)** | Hai chính sách khác nhau về rủi ro | 2 pipeline phân phối → phức tạp vận hành |
| **Lưu trữ phân tầng (hot → cold) sau N ngày** | Video cũ ít xem → đưa xuống lưu trữ rẻ để giảm chi phí | Truy xuất từ cold chậm hơn → cần "restore" trước khi phát → thêm độ trễ cho video rất cũ |
| **Kiểm duyệt nội dung trước khi công khai** | Yêu cầu pháp lý (Porn, bản quyền) | Tăng thời gian chờ; cần queue riêng cho video "nghi ngờ" |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Chi phí băng thông 90 TB/ngày (giả định) — bạn làm gì để giảm?"** → Nêu theo thứ tự: (1) **CDN** là bắt buộc (đây là 90% tác động); (2) **chọn bitrate ladder hợp lý** — nhiều người xem trên mobile VN nên ưu tiên 360p/720p, giảm bitrate trung bình; (3) **codec hiệu quả hơn** (H.265/AV1 cho mức chất lượng tương đương) — giảm ~30–50% bitrate so với codec cũ; (4) **prefetch/thumbnail/preview**; (5) **giảm số lượng biến thể** — 8 bản thay vì 12. Nói rõ đây là hướng **giảm chất lượng** nên cần cân nhắc trải nghiệm.
2. **"Video mới upload, CDN chưa có bản cache — người xem đầu tiên thấy gì?"** → **Cold start**: request đầu tiên phải đi tới origin → chậm. Cách xử lý: **pre-warm** (chủ động fetch từ origin sau khi transcode xong), chấp nhận chậm lần đầu, hoặc chuyển bản phát đầu tiên sang độ phân giải thấp để nhanh hơn.
3. **"Nếu bạn tự xây video player và CDN, thì làm thế nào với phần **seeking** ( tua) trong video dài 2 tiếng?"** → Segment nhỏ (2–6 giây) + manifest ghi chỉ mục segment → seek = 1 request manifest + 1 request segment. Nếu không có segment mà dùng 1 file MP4, seek sẽ tải cả file hoặc cần byte-range phức tạp.

---

## S8. Search engine (inverted index, autosuggest, ranking)

**Đề:** Thiết kế chức năng tìm kiếm nội dung (sản phẩm, bài viết) với gợi ý từ khoá và xếp hạng.

**Yêu cầu tối thiểu:**
- Full-text search + lọc theo thuộc tính (giá, danh mục, thành phố)
- Gợi ý ("autosuggest") khi người dùng đang gõ
- Chịu sai chính tả ("giam moi" → "giấm mơi")
- Xếp hạng hợp lý, highlight từ khóa
- Phân trang sâu (tới trang 100+)

**Giả định do bạn đặt:**
- **100 triệu tài liệu** trong index; **5 triệu truy vấn/ngày** → ~58 QPS trung bình, peak giả định ×10 (giờ cao điểm) → **~600 QPS**
- Yêu cầu: p95 < 200ms cho full-text; autosuggest p95 < 100ms
- Index chiếm ~20–40% kích thước dữ liệu gốc (ước lượng minh họa)

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** search + filter + ranking + autosuggest + typo + highlight + phân trang sâu.
2. **Scale:** ~600 QPS peak (giả định); index 100M docs.
3. **API + data model:** `GET /search?q=&filters=&cursor=`, `GET /suggest?q=`. Bảng: `documents(id, source, updated_at)` (nguồn sự thật); index phụ (inverted index).
4. **Architecture:** **indexing pipeline** (CDC từ DB → hàng đợi → indexer → search index) tách khỏi **query path** (query service → search cluster → trả kết quả).
5. **Deep dive:** (a) **inverted index** hoạt động thế nào; (b) **reindex** không downtime; (c) **autosuggest** bản chất khác full-text.
6. **Trade-off & failure mode:** index **lag** → người dùng không thấy bài vừa đăng (giải pháp: đè bản mới từ DB vào kết quả, hoặc chấp nhận độ trễ và nói rõ SLA).

**Kiến trúc (ASCII):**

```text
Nguồn dữ liệu (Postgres)                QUERY PATH
        │                                    ▲
        │ CDC / outbox event                │ top-k + filter
        ▼                                    │
  ┌──────────────┐   ┌──────────────┐  ┌────┴─────────┐
  │ Kafka topic  │──▶│ Indexer      │─▶│ Search index │
  │ "doc-changes"│   │ (full+increm)│  │ (inverted)   │
  └──────────────┘   └──────┬───────┘  └────┬─────────┘
                            │                │
                            │ reindex       │ alias swap khi
                            ▼                ▼ kích thướt đổi
                     ┌──────────────┐  ┌──────────────────┐
                     │ Versioned    │  │ Search service   │
                     │ index (v1,v2)│  │ + filter + rank  │
                     └──────────────┘  └──────────────────┘

Autosuggest: dữ liệu riêng (n-gram / completion) → service riêng → cache → trả < 100ms
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Tách indexing pipeline khỏi query path** | Indexing nặng (parse, phân tích token) không được làm chậm truy vấn; độc lập scale và retry | Độ trễ dữ liệu (index lag) — phải định nghĩa SLA (vd "bài mới hiện trong 1 phút") |
| **Index tăng dần (incremental) + full reindex định kỳ** | Reindex toàn bộ 100M doc mỗi lần thay đổi schema là không khả thi | Song song 2 index (cũ + mới) → tốn 2× tài nguyên trong thời gian reindex |
| **Đổi index bằng alias (atomic swap)** | Không có downtime, không cần dừng hệ thống | Phải hỗ trợ alias ở tầng client; query đang chạy trên index cũ vẫn trả kết quả (chấp nhận được) |
| **Search index (Elasticsearch / cụm search) làm nơi lưu kết quả tìm kiếm** | Có sẵn inverted index, filter, ranking (BM25), highlight, aggregation, độ trùng cao | Vận hành nặng (JVM, shard, reindex); không phải nguồn sự thật; chi phí cluster |
| **Postgres full-text search** cho quy mô nhỏ | Ít hạ tầng, cùng transaction với dữ liệu gốc, ranking ổn ở mức cơ bản | Hiệu năng và độ linh hoạt (typo tolerance, faceting, relevance tuning) kém hơn hệ thống chuyên dụng; scale yếu |
| **Tự viết inverted index** | Kiểm soát hoàn toàn, tối ưu đúng nhu cầu | Chi phí phát triển rất lớn; không nên với team nhỏ |
| **Filter bằng `filter` không tính điểm (post-filter) thay vì lọc trong query chính** | Giữ truy vấn chính gọn; filter là điều kiện chính xác không ảnh hưởng relevance | Phải lấy nhiều tài liệu hơn rồi lọc sau → tốn CPU hơn; phải cân bằng `size` |
| **Autosuggest dùng cấu trúc riêng (n-gram / completion), không dùng inverted index chính** | Autosuggest là **prefix match** + xếp hạng theo **độ phổ biến**, khác bản chất với full-text; cần **gần real-time** | Hạ tầng riêng, cần cập nhật thường xuyên (giả định cập nhật mỗi vài phút) |
| **Chịu sai chính tả bằng n-gram / fuzzy** | Người dùng tiếng Việt gõ sai dấu rất nhiều (bỏ dấu, viết tắt) | Index to hơn, query nặng hơn; cần **chuẩn hoá Unicode/bỏ dấu** trước khi index để tăng hit rate (nhưng mất khả năng phân biệt "ba" và "bà") |
| **Ranking 2 tầng: relevance (BM25) + tín hiệu nghiệp vụ** | Tìm kiếm cần "đúng" (relevance) nhưng kinh doanh cần "bán được" | Phải cân bằng trọng số; dễ bị lạm dụng (SEO spam) |
| **Phân trang sâu bằng `search_after` (cursor), không dùng `from/size`** | `from=10000` tốn hơn nhiều và bị giới hạn cứng | Không nhảy tới trang N được; client phải giữ cursor |
| **Cache kết quả cho query phổ biến** | Giảm tải cụm search rất nhiều (giả định 40–60% query lặp lại) | Cache dễ stale; cần TTL ngắn và khoá cache-invalidation khi nội dung đổi |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Người dùng vừa đăng bài mới, tìm theo tên bài không ra. Bạn xử lý?"** → **Index lag** — vấn đề kinh điển. Cách xử lý: (a) nói rõ SLA ("nội dung hiện trong tìm kiến sau tối đa X giây") và **hiển thị chú thích** trong UI; (b) **overlay**: với tài liệu có `updated_at` mới hơn thời điểm index, đọc thẳng từ DB và hợp nhất vào kết quả; (c) giảm lag bằng cách tăng tần suất index + **ưu tiên theo độ hot** (doc vừa được cập nhật → index trước). Nói rõ đây là đánh đổi giữa **tính nhất quán** và **chi phí/tốc độ index**.
2. **"Bạn thay đổi cách phân tích token (thêm synonym, đổi analyzer) thì làm gì với index 100M doc?"** → Phải **reindex toàn bộ** vì analyzer nằm trong index. Kế hoạch: tạo index mới (v2) với analyzer mới, **index song song**, dùng **alias** trỏ sang để switch atomic, rồi xoá index cũ. Với 100M doc, đây là việc mất **hàng giờ đến hàng ngày** và tốn tài nguyên gấp đôi → cần chạy vào giờ thấp điểm và có kế hoạch rollback.
3. **"Tại sao không lưu luôn nội dung trong search index mà phải query DB?"** → Vì search index là **dữ liệu dẫn xuất**: có thể mất và dựng lại từ nguồn sự thật. Nếu lưu bản sao ở cả hai nơi mà không có quy trình đồng bộ, bạn sẽ có **hai nguồn sự thật** → không bao giờ biết nào đúng. Nếu index là nguồn duy nhất, bạn mất khả năng khôi phục. Vậy nên: **luôn giữ DB là nguồn sự thật**.

---

## S9. Ride-hailing (dispatch, matching, ETA, surge pricing)

**Đề:** Thiết kế hệ thống đặt xe giống phương tiện giao thông: khách tìm xe, hệ thống ghép tài xế, tính ETA và giá (kể cả giá tăng khi cung ít).

**Yêu cầu tối thiểu:**
- Khách đặt xe, hệ thống **ghép tài xế** phù hợp
- ETA (thời gian đến nơi) và **giá trước khi đặt** (bao gồm surge)
- Theo dõi hành trình realtime
- Tài xế nhận / từ chối đơn
- Hủy chuyến, tính phí hủy
- Tính thu nhập tài xế

**Giả định do bạn đặt:**
- **100.000 chuyến/ngày**; giờ peak giả định **20 chuyến/s**
- **10.000 tài xế online đồng thời** giờ peak; vị trí cập nhật mỗi **20 giây** → ~500 cập nhật vị trí/s
- Thành phố chia theo **vùng địa lý (geo-cell)**; mỗi vùng ~5km
- ETA dựa trên ma trận thời gian đi của mạng lưới đường (route matrix) — giả định có sẵn dịch vụ bản đồ bên ngoài
- Yêu cầu: ghép tài xế trong < 10 giây; cập nhật giá surge theo phút

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** matching, ETA, giá, realtime, hủy, thu nhập.
2. **Scale:** ~20 chuyến/s ghép; ~500 cập nhật vị trí/s; 10k tài xế online → **hàng nghìn WebSocket connection** (giả định).
3. **API + data model:** `POST /rides` (vị trí đón, điểm đến) → trả giá + token ghép; `POST /rides/{id}/assign`; `GET /rides/{id}/status`. Bảng: `drivers(driver_id, status, cell_id, lat, lng, updated_at)`; `rides(ride_id, customer_id, driver_id, status, fare, surge_multiplier)`; `driver_earnings`.
4. **Architecture:** tầng edge nhận request đặt xe → **queue ảo theo vùng** (để tránh dồn cầu vào một khu vực) → **dispatch service** tra tài xế trong vùng → **matching service** chấm điểm → **trip service** theo dõi realtime → **pricing service** tính giá.
5. **Deep dive:** (a) **ghép tài xế** (candidate + chấm điểm + khóa chống trùng); (b) **ETA** (cache ma trận thời gian); (c) **surge pricing** (cung–cầu theo vùng, cửa sổ trượt).
6. **Trade-off & failure mode:** tài xế offline giữa lúc ghép → phải xử lý (re-assign); GPS mất → dùng vị trí cuối cùng, đánh dấu "không chắc chắn".

**Kiến trúc (ASCII):**

```text
Customer app ─┐
              ├─▶ API Gateway ─▶ Ride API ──▶ Pricing service (giá + surge)
Driver app  ──┘        │                          │
  (WebSocket vị trí)   │                          ▼
              ┌────────▼─────────┐        ┌────────────────┐
              │ Location service │        │ Surge service  │
              │ → cập nhật vị trí│        │ (cung–cầu/vùng)│
              │ → Geo index (KV) │        └────────────────┘
              └────────┬─────────┘
                       ▼
              ┌─────────────────┐      ┌──────────────────┐
              │ Dispatch/matching│─────▶│ Trip service     │
              │ (theo vùng)      │      │ (realtime, WebS) │
              └────────┬─────────┘      └──────────────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ DB chuyến đi      │
              │ + ledger thu nhập│
              └─────────────────┘
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Geo index (cấu trúc không gian trong KV)** | Tra "tài xế trong bán kính R km" phải nhanh; cây không gian (geohash/grid) cho phép lọc theo ô | Vị trí tĩnh sẽ sai khi tài xế di chuyển → phải cập nhật định kỳ; độ chính xác phụ thuộc kích thước ô (ô nhỏ → nhiều ô phải quét, ô lớn → nhiều ứng viên dư) |
| **Vị trí "last known" trong KV + lịch sử vị trí ở DB** | Tra cứu nhanh (KV), còn lịch sử để phân tích và dựng lại | KV là tạm (TTL vài phút) → nếu tài xế offline lâu, vị trí cũ vẫn còn → phải lọc theo `updated_at` và `status` |
| **Dispatch theo vùng (queue riêng cho mỗi geo-cell)** | Tránh dồn request vào một khu vực; có thể **giới hạn số chuyến đang chờ** trên mỗi vùng để giữ chất lượng ghép xe | Nhiều queue → phức tạp vận hành; một vùng quá tải thì phải "spill" sang vùng lân cận |
| **Chấm điểm ứng viên: ETA + fairness (round-robin)** | Ghép theo ETA tối ưu cho khách nhưng tài xế "quen" bị bỏ qua mãi → mất tài xế giỏi | Cần công thức chấm điểm cân bằng; fairness làm tăng ETA trung bình một chút |
| **ETA từ cache ma trận thời gian đi (OD pair)** | Gọi API bản đồ ngoài cho mỗi lần ghép là chậm và tốn tiền | Ma trận thay đổi theo giờ (giờ cao điểm kẹt hơn) → cần cache theo bucket thời gian, ví dụ cập nhật mỗi 5–15 phút |
| **Fallback ETA = khoảng cách đường thẳng × hệ số đường** | Không phụ thuộc dịch vụ ngoài, không tốn tiền | Độ chính xác thấp hơn nhiều, sai lệch lớn ở giờ cao điểm → dùng như dự phòng khi API ngoài lỗi |
| **Surge tính theo tỷ lệ cung–cầu trong cửa sổ trượt theo vùng** | Giá phản ánh thực tế cung cầu; giảm ùn tắc vùng khan hiếm xe | Dễ gây giật sốc người dùng → cần **giới hạn trần** (ví dụ tối đa 3×) và **thông báo rõ lý do** trước khi đặt |
| **Tính giá ở server, trả báo giá trước khi xác nhận** | Khách phải biết giá trước khi đặt (quyền được biết trước) | Nếu surge tăng giữa lúc hiển thị và lúc đặt → phải khóa giá trong 1 TTL ngắn (ví dụ 30 giây) |
| **Khóa tài xế khi ghép bằng thao tác nguyên tử** | Không được gán 2 chuyến cho 1 tài xế (race khi 2 khách đặt cùng lúc) | Cần thao tác nguyên tử trên KV (Lua) hoặc DB; nếu lock bị treo thì cơ chế timeout |
| **Tài xế có nút Từ chối → đưa vào hàng chờ chờ khách khác** | Thực tế tài xế hay từ chối (đi sai hướng, bận) | Tăng độ trễ ghép; phải chống thảm họa khi 1 tài xế từ chối liên tục → giới hạn số lần từ chối |
| **Realtime trip tracking qua WebSocket** | Tài xế và khách đều cần cập nhật vị trí | Số kết nối mở = số chuyến đang chạy; cần theo dõi bộ nhớ; phải xử lý mất mạng |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Có 1 tài xế đứng yên ở sân bay 2 tiếng, liên tục bị ghép đơn rồi hủy. Bạn xử lý thế nào?"** → Đây là câu hỏi về **chất lượng match và lạm dụng**. Cách xử lý: (1) tính **điểm tin cậy** cho tài xế (tỷ lệ hủy, tỷ lệ hoàn thành, phản hồi) và **giảm điểm** khi tỷ lệ hủy tăng → ưu tiên tài xế khác trước; (2) **cooldown** sau khi hủy nhiều lần trong thời gian ngắn; (3) đưa bài học vào mô hình chấm điểm; (4) theo dõi chỉ số "tỷ lệ ghép thất bại theo tài xế" để phát hiện.
2. **"Bạn tính ETA bằng gì, và làm sao nếu dịch vụ bản đồ bên ngoài chậm (500ms)?"** → Đây là câu hỏi về **dependency chậm trên đường nóng**. Cách xử lý: (1) **cache ma trận OD theo bucket thời gian** (giả định 10–15 phút) → phần lớn truy vấn trúng cache, chỉ cặp OD mới mới gọi ngoài; (2) **timeout ngắn + fallback** (khoảng cách thẳng × hệ số) — chấp nhận ETA kém hơn thay vì chậm; (3) **circuit breaker** để khi provider lỗi thì không gọi nữa, quy về fallback; (4) dự trữ cache "last known good" cho các cặp hot. Nói rõ: **ETA sai 1 phút còn hơn không ghép được xe**.
3. **"Surge pricing dựa trên dữ liệu nào, và làm sao tránh việc nó bị thao túng?"** → Tính trên **cung (số tài xế rảnh trong vùng) và cầu (số lượt tìm xe chưa được ghép)** trong cửa sổ trượt 5–15 phút. Về thao túng: dùng **nhiều tín hiệu** (tỷ lệ hủy, thời gian chờ), **giới hạn trần** và **đường thay đổi mượt** (không nhảy 1× → 3× trong 1 phút), và **công khai giá trước khi đặt**. Nói thêm: surge chính là lý do hệ thống cần **cân bằng cung** — nếu chỉ tăng giá mà không hướng tài xế sang vùng khan, thì sẽ vừa đắt vừa không có xe.

---

## S10. Payment / ví điện tử (ledger, idempotency, reconciliation, chống trùng)

**Đề:** Thiết kế hệ thống thanh toán / ví điện tử: nạp tiền, rút tiền, chuyển tiền giữa người dùng, liên kết ngân hàng, hoàn tiền.

**Yêu cầu tối thiểu:**
- **Không mất tiền, không tạo tiền, không trùng giao dịch** — ràng buộc cứng tuyệt đối
- Sổ sổ cái (ledger) ghi nhận mọi biến động, tra cứu được
- Idempotent: bấm nút 2 lần hoặc retry mạng không tạo 2 giao dịch
- Tích hợp cổng thanh toán / ngân hàng: webhook, đối soát (reconciliation)
- Hoàn tiền, đảo chiều, tranh chấp (chargeback)
- Báo cáo, thuế, audit

**Giả định do bạn đặt:**
- **500.000 giao dịch/ngày** → ~6 giao dịch/s trung bình, peak giả định ×10 (giờ lương/đầu tháng) → **~60 TPS**
- Mỗi bản ghi ledger ~300 byte; giữ **7 năm** (giả định theo yêu cầu kế toán) → ~380 GB trước replica
- Yêu cầu cứng: **mọi giao dịch phải cân bằng** (tổng debit = tổng credit); **số dư không được âm** trừ khi cho phép tín dụng
- Độ trễ xác nhận: nội bộ < 1 giây; liên ngân hàng (ngoài hệ thống) — bất đồng bộ, có thể vài phút

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** ưu tiên số 1 là **tính đúng của số dư**; mọi thứ khác (UX, tốc độ báo cáo) đều thuộc.
2. **Scale:** ~60 TPS (giả định) — thấp, nhưng **độ khó nằm ở tính đúng, không ở scale**. Đây là bài hay nhất để hỏi "bạn nghĩ về failure thế nào".
3. **API + data model:** `POST /transfers` (Idempotency-Key bắt buộc), `POST /topups`, `GET /balance`. Bảng: `accounts(user_id, currency, available_balance, reserved_balance)`; `ledger_entries(tx_id, account_id, direction, amount, currency, created_at, seq)` — **append-only, không UPDATE/DELETE**; `idempotency_keys(key, endpoint, request_hash, response_body, status)`; `outbox(tx_id, payload, published_at)`.
4. **Architecture:** tầng API → tầng nghiệp vụ (ledger service) → **DB transaction duy nhất** ghi ledger + cập nhật số dư → outbox event → các hệ thống khác (thông báo, báo cáo, đối soát) đọc event.
5. **Deep dive:** (a) **double-entry ledger**; (b) **idempotency** 2 tầng (API và cổng thanh toán); (c) **đối soát** với bên ngoài.
6. **Trade-off & failure mode:** giao dịch nội bộ vs liên ngân hàng dùng 2 mô hình khác nhau (synchronous vs saga); DB chết → mất khả năng ghi → phải **dừng nhận giao dịch** (fail-closed) thay vì ghi mất.

**Kiến trúc (ASCII):**

```text
Client ──▶ Payment API
              │  bắt buộc Idempotency-Key
              ▼
      ┌──────────────────────┐
      │ Transaction service  │  1 transaction DB:
      │                      │     - insert idempotency key (unique)
      │                      │     - insert ledger entries (cân bằng)
      │                      │     - update balance (điều kiện không âm)
      │                      │     - insert outbox row
      └──────────┬───────────┘
                 │ commit
                 ▼
      ┌──────────────────────┐   worker đọc outbox → publish
      │ Outbox publisher     │──────────▶ Hàng đợi (events)
      └──────────────────────┘                │
                                                ├─▶ Notification
                                                ├─▶ Reconciliation
                                                └─▶ Analytics / Báo cáo

Cổng thanh toán/Ngân hàng ──webhook──▶ Webhook endpoint (verify chữ ký, idempotent)
                                     │
                                     ▼
                              Transaction service (ghi nợ/có tương ứng)
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Double-entry ledger: mọi giao dịch tạo 2 dòng (một nợ, một có)** | Tổng luôn bằng 0 → **tự kiểm tra được tính đúng**; truy vết đầy đủ ai đã nhận tiền từ ai; đối soát dễ | Gấp đôi số dòng; cần hiểu "tài khoản nào là hệ thống" (ví hệ thống) để cân bằng |
| **Ledger append-only (chỉ INSERT, không UPDATE/DELETE)** | Audit được, không thể sửa lịch sử; số dư là **materialized view** dựng lại được bằng cách replay ledger | Sửa nhầm phải ghi **bản ghi điều chỉnh ngược (reversal)**, không xóa dòng cũ → lịch sử phải đọc cả dòng gốc và dòng đảo |
| **Số dư cập nhật trong cùng transaction với ledger** | Không thể có trạng thái "ledger có nhưng số dư chưa cập nhật" | Tranh chấp khi cùng tài khoản → cần **khóa theo tài khoản** (cơ chế `SELECT ... FOR UPDATE` hoặc khóa ứng dụng) hoặc sharding theo account để giảm tranh chấp |
| **Update balance có điều kiện `WHERE balance >= amount`** | Chặn âm số dư ngay ở tầng DB, không phụ thuộc logic ứng dụng có đúng hay không | Tranh chấp retry → cần xử lý deadlock + retry với backoff |
| **Idempotency-Key bắt buộc ở API, lưu kèm response** | Retry an toàn: cùng key → trả lại **cùng kết quả**; ngăn tạo trùng khi client double-click | Bảng idempotency phải được dọn sau TTL (giả định 24–72 giờ) nhưng phải đủ lâu để mọi retry đều rơi vào |
| **Lưu `request_hash` cùng key** | Phát hiện **cùng key nhưng payload khác** → trả lỗi 409 thay vì trả kết quả sai | Thêm 1 cột; cần quyết định trả 409 hay 422 |
| **Tiền số dùng đơn vị nhỏ nhất (số nguyên) hoặc decimal cố định, không dùng float** | Float mất chính xác → sai số tiền | Không dùng được phép toán/fuốt tiện; phải làm tròn có quy tắc rõ ràng |
| **Tiền tệ lưu kèm mã (VND, USD)** | Không tự quy đổi tỷ giá trong hệ thống; mỗi tài khoản một tệ | Cần bảng tỷ giá + snapshot tỷ giá vào giao dịch để audit |

**Quyết định then chốt & trade-off (tiếp — giao dịch với bên ngoài):**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Outbox pattern: ghi event trong cùng transaction với ledger, worker publish sau** | Tránh "dual write" (ghi DB xong nhưng publish fail → mất event); đây là lỗi kinh điển trong hệ thống tiền | Độ trễ tới event vài giây; cần worker + bảng outbox dọn dẹp; có thể publish trùng → consumer phải idempotent |
| **Webhook từ cổng thanh toán: verify chữ ký + xử lý idempotent + lưu payload gốc** | Bên ngoài sẽ **gửi lại** webhook nếu chưa nhận ACK → không được ghi 2 lần; payload gốc cần cho đối soát | Cần bảng lưu payload + cơ chế trả lỗi đúng để bên ngoài không retry vô ích |
| **Đối soát (reconciliation) định kỳ: so sánh ledger nội bộ với bảng kê bên ngoài** | Bên ngoài có thể có giao dịch mà hệ thống không nhận webhook (mất), hoặc nhận 2 lần → chỉ đối soát mới bắt được | Cần bảng đối soát + quy trình xử lý chênh lệch; không tự động sửa được → phải có người xử lý |
| **Tách 2 loại giao dịch: nội bộ (đồng bộ) và liên tổ chức (bất đồng bộ qua saga)** | Giao dịch nội bộ giữa 2 user của hệ thống: đồng bộ, có thể fail toàn bộ. Giao dịch liên ngân hàng: không thể rollback → dùng saga với bước bù (hoàn tiền) | Saga phức tạp, cần trạng thái trung gian và timeout; nếu bước bù cũng fail thì cần hàng đợi đối soát thủ công |
| **Không dùng distributed transaction 2PC với bên ngoài** | 2PC cần cả hai bên hỗ trợ và khóa tài nguyên; bên ngoài thường không hỗ trợ | Phải chấp nhận trạng thái trung gian và bù trừ |
| **Có "reserved balance" khi chuyển khoản đang chờ xử lý** | Số dư sẵn có vs số dư khả dụng khác nhau → chặn tiêu 2 lần | Thêm 1 trường số dư → logic số dư phức tạp hơn; phải quy định rõ khi nào giải phóng |
| **Fail-closed khi DB lỗi: từ chối giao dịch mới** | Tiền là thứ không được đánh đổi; ghi nhầm còn tệ hơn không ghi | Giảm khả năng phục vụ trong sự cố; cần thông báo rõ cho người dùng |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Cổng thanh toán báo 'thành công' nhưng hệ thống của bạn crash trước khi ghi ledger. Bạn xử lý thế nào?"** → Kịch bản kinh điển. Cách xử lý: (1) **webhook được gửi lại** → xử lý idempotent, khớp `provider_ref` với giao dịch đã tạo; (2) nhưng nếu webhook **không bao giờ đến** (do crash trước khi tạo lời gọi) → chỉ **đối soát định kỳ** mới bắt được: quét bảng kê bên ngoài, tìm giao dịch chưa có trong ledger → ghi bù (posting) và đánh dấu cần review; (3) nguyên tắc: **đối soát là lưới an toàn cuối cùng**, không phải webhook. Nói thêm: vì vậy ledger phải là **append-only** và có thể **replay** để dựng lại số dư — nếu bạn xóa/sửa số dư trực tiếp thì không còn cách nào kiểm chứng.
2. **"Hai người chuyển tiền cho nhau cùng lúc, cùng tài khoản nhận. Xử lý thế nào?"** → **Tranh chấp ghi**. Cách xử lý: (1) khóa theo tài khoản (`SELECT ... FOR UPDATE` theo thứ tự khóa cố định để tránh deadlock, hoặc dùng khóa ứng dụng theo `user_id` với thứ tự xác định); (2) **serialize trên cùng partition** nếu đã sharding theo account → mọi giao dịch của 1 account nằm cùng hàng đợi/partition nên xử lý tuần tự; (3) **optimistic concurrency** (version column + compare-and-swap) → phù hợp khi tranh chấp thấp, nhưng phải retry; (4) **cập nhật số dư bằng `UPDATE ... WHERE balance >= amount`** (điều kiện ở DB) để không bao giờ âm dù có race. Và nói rõ: **deadlock là chấp nhận được**, phải có retry với backoff + giới hạn số lần retry.
3. **"Tại sao không dùng một bảng `transactions` đơn giản với cột `from_user`, `to_user`, `amount`?"** → Vì nó **không truy vết được**: khi ví hệ thống (ví trung gian, ví hoàn trả, ví phí) tham gia, số dòng tăng lên; khi cần hoàn tiền, cần biết chính xác giao dịch gốc đã ở bước nào; khi cần kiểm toán, cần biết **mọi bước** đã đi qua. Double-entry biến mỗi bước thành dòng có số dư → **số dư bất kỳ lúc nào = tổng các dòng** → kiểm toán được bằng cách cộng lại. Đây là câu hỏi để xem candidate có hiểu **mô hình kế toán** hay không.

---

## S11. Job scheduler / cron phân tán (leader election, exactly-once-ish, misfire)

**Đề:** Thiết kế hệ thống chạy job theo lịch (cron) trên nhiều server, không được chạy trùng, phải chịu được server chết giữa chừng.

**Yêu cầu tối thiểu:**
- Job chạy theo lịch (cron, interval), có thể đăng ký job mới lúc chạy
- **Mỗi lần chạy chỉ có một instance thực thi**
- Job dài hơn chu kỳ → không được chạy chồng
- Retry khi lỗi, backoff, DLQ, cảnh báo
- Xử lý **misfire**: job bị lỡ lịch (server chết, downtime) thì làm gì
- Theo dõi: job chạy bao lâu, thất bại bao nhiêu, lần chạy gần nhất

**Giả định do bạn đặt:**
- **5.000 job đăng ký**, chạy mỗi phút ~500 lần; job nặng chạy vài giây đến vài phút
- Yêu cầu: **không chạy trùng**; failover (một instance chết → job được chạy lại bởi instance khác) trong < 1 phút (giả định)
- Misfire policy: "chạy 1 lần ngay" là mặc định; một số job chọn "bỏ qua"

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** không trùng (at-least-once + idempotent), failover, misfire, quan sát được.
2. **Scale:** 500 lần chạy/phút (giả định) — tần suất thấp; thách thức ở **tính đúng lịch và failover**, không ở throughput.
3. **API + data model:** `POST /jobs` (name, cron, handler, misfire_policy, timeout), `POST /jobs/{id}/run` (trigger tay). Bảng: `jobs(id, name, cron_expr, handler, next_run_at, state, last_run_at, lease_owner, lease_expires_at, run_count)`, `job_runs(job_id, attempt, started_at, finished_at, status, output)`.
4. **Architecture:** **leader election** → leader quét job đến hạn → phân phối cho worker → worker thực thi job → ghi kết quả → cập nhật `next_run_at`.
5. **Deep dive:** (a) **leader election** (lease + fencing token); (b) **at-least-once + idempotent handler**; (c) **misfire policy**.
6. **Trade-off & failure mode:** job chạy lâu hơn lease → phải **heartbeat gia hạn lease**; instance chết → job bị kẹt → cần **reaper** quét lease hết hạn và giải phóng.

**Kiến trúc (ASCII):**

```text
        ┌──────────────┐
        │  Scheduler   │  (leader hiện tại)
        │  instances   │
        └──────┬───────┘
               │ 1. lease (độc quyền, có thời hạn + fencing token)
               │ 2. quét job đến hạn: SELECT ... WHERE next_run_at <= now()
               │    FOR UPDATE SKIP LOCKED
               ▼
        ┌──────────────┐
        │  Hàng đợi    │  (job run đã được claim)
        └──────┬───────┘
               ▼
        ┌──────────────────────────────┐
        │  Worker pool                 │
        │  - claim job với lease riêng │
        │  - heartbeat gia hạn lease   │
        │  - timeout → kill + đánh dấu │
        │  - retry backoff → DLQ       │
        └──────────────┬───────────────┘
                       ▼
        ┌──────────────────────────────┐
        │  DB: jobs + job_runs         │
        │  + leader lease (bảng riêng) │
        └──────────────────────────────┘

Reaper: quét lease hết hạn → giải phóng job (đặt lại next_run_at hoặc đánh dấu FAILED)
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đời |
|---|---|---|
| **At-least-once + handler idempotent**, thay vì cố đạt exactly-once | Exactly-once thật gần như không thể với hệ thống phân tán; đảm bảo "chạy ít nhất 1 lần" + "chạy lại thì không hại" là thực tế và dễ kiểm chứng | Cần mỗi handler tự viết idempotent (dùng khoá ghi idempotency, hoặc `INSERT ... ON CONFLICT`) → công việc lặp lại cho từng job |
| **Leader election bằng lease trong DB (và có fencing token)** | Không cần hạ tầng consensus riêng; DB đã có sẵn; lease có thời hạn → tự phục hồi khi leader chết | Leader cần liên tục **gia hạn lease** → nếu mất mạng tạm thời có thể mất quyền → **fencing token** để ngăn leader "zombie" ghi dữ liệu sau khi mất quyền |
| **Fencing token (số version tăng dần)** | Đảm bảo mọi ghi từ leader cũ bị **từ chối** ở tầng DB (`WHERE token < current_token`) | Mọi bảng phải lưu token → thêm cột; tăng độ phức tạp |
| **`SELECT ... FOR UPDATE SKIP LOCKED`** để claim job | Cho phép nhiều scheduler claim **song song** mà không đụng nhau; an toàn kể cả khi không có leader | Cần index đúng trên `next_run_at`; job dài giữ lock → phải claim nhanh rồi chuyển việc ra ngoài transaction |
| **Job chạy ở worker riêng, không chạy trong transaction của scheduler** | Transaction dài làm giữ lock, chặn những việc khác | Cần lease riêng cho job + heartbeat |
| **Misfire policy cấu hình theo từng job** | Job báo cáo hằng ngày và job dọn rác có hành vi khác nhau khi lỡ lịch | Phải định nghĩa rõ 4 lựa chọn: bỏ qua / chạy 1 lần ngay / chạy bù tất cả / chạy bù có giới hạn (giả định dùng "chạy 1 lần ngay") |
| **Chống chạy chồng: so sánh `next_run_at` với `last_started_at` (hoặc khoá theo job)** | Job chạy 20 phút, chu kỳ 5 phút → không được chạy song song | Chọn chính sách: **bỏ qua lần chạy bị chồng** (phổ biến) hoặc **chạy song song có kiểm soát** |
| **Timeout + kill + đánh dấu FAILED + retry có backoff + DLQ** | Job treo (deadlock, chờ I/O) không được chiếm vô hạn | Kill job có thể để lại trạng thái dở dang → handler phải có **cleanup/idempotent** |
| **Lịch theo UTC lưu trong DB, hiển thị theo múi giờ người dùng** | Server đổi múi giờ không được làm job chạy sai giờ; mùa giờ (giờ chênh lệch / DST) gây lỗi "job chạy 2 lần hoặc không chạy" | Người dùng đặt lịch theo giờ địa phương cần xử lý giờ chênh lệch → phức tạp; nên chuẩn hoá sang UTC ngay từ đầu |
| **Job run history lưu vào DB để quan sát và audit** | Cần biết job chạy lúc nào, mất bao lâu, lỗi gì | Bảng `job_runs` phình nhanh → cần phân vùng theo thời gian và dọn dẹp |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Scheduler của bạn đang chạy job, rồi instance đó bị kill (OOM). Job đó sẽ thế nào?"** → Kịch bản "zombie job". Trả lời: (1) lease của job có **thời hạn** và worker **heartbeat gia hạn** → khi instance chết, heartbeat dừng, lease hết hạn; (2) **reaper** (hoặc chính scheduler) quét job có lease hết hạn → **giải phóng** và đặt lại `next_run_at` để job được gán lại; (3) nếu job đã **ghi dữ liệu một phần** trước khi chết → job đó chạy lại → **handler phải idempotent**, ví dụ ghi kết quả bằng `INSERT ... ON CONFLICT DO NOTHING` với khoá `job_id + run_date`; (4) nếu job không idempotent được thì phải bù (compensation) bằng cách ghi trạng thái `PARTIAL` và có quy trình xử lý thủ công.
2. **"Bạn nói 'không chạy trùng'. Nhưng nếu worker chết sau khi bắt đầu ghi dữ liệu, rồi job được gán lại và chạy lại — vậy có phải chạy trùng không?"** → Câu hỏi hay, đòi hỏi trung thực. Trả lời: **"không chạy trùng" ở đây là ở mức *dispatch*, không phải mức *side effect*.** Ta không thể đảm bảo side effect đúng một lần nếu không có transaction chung với hệ thống bên ngoài. Cách xử lý đúng là **at-least-once + idempotent side effect**: mỗi lần thực thi ghi 1 bản ghi với khoá duy nhất; nếu lần chạy thứ 2 gặp khoá đã tồn tại → bỏ qua. Nói rõ giới hạn: nếu side effect là **gọi API bên ngoài không hỗ trợ idempotency key**, thì phải thêm bảng "đã gửi" hoặc chấp nhận khả năng gọi trùng.
3. **"Job chạy lúc 2 giờ sáng theo giờ VN, nhưng server chạy UTC. Bạn xử lý thế nào, và nếu sau này mở rộng sang nhiều quốc gia?"** → Lưu lịch theo **UTC + timezone của job**; tính `next_run_at` bằng timezone-aware library; khi DST chuyển múa giờ, một số giờ sẽ **tồn tại 2 lần** hoặc **không tồn tại** → cần chính sách rõ (chạy một lần, hoặc chạy cả hai lần, hoặc bỏ qua). Và phải **test** với các mốc chuyển múa giờ.

---

## S12. Analytics pipeline (event ingestion, warehouse, near-real-time aggregation)

**Đề:** Thiết kế hệ thống thu thập và phân tích hành vi người dùng: event từ app/web, dashboard gần real-time, báo cáo lịch sử.

**Yêu cầu tối thiểu:**
- Thu thập event từ nhiều nguồn (app, web, server) — **đánh dấu phiên, người dùng**
- Dashboard gần real-time (giờ trở lại) và báo cáo lịch sử (tháng/năm)
- Tính chỉ số: DAU, retention, funnel, doanh thu theo chiều
- Dữ liệu thô lưu lâu để phân tích sâu (data lake) và **tính lại** (backfill)
- Quản lý **schema** khi event thay đổi

**Giả định do bạn đặt:**
- **50 triệu event/ngày** → ~580 event/s trung bình, peak giả định ×5 → **~3.000 event/s**
- Mỗi event ~1 KB (giả định) → **50 GB/ngày** thô → ~18 TB/năm
- Yêu cầu: dashboard "5 phút trước" cập nhật trong < 2 phút; báo cáo lịch sử chậm hơn (giờ) là chấp nhận được
- Giữ dữ liệu thô 2 năm (giả định)

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** ingestion đáng tin cậy (không mất event), dashboard gần real-time, warehouse cho lịch sử, schema linh hoạt.
2. **Scale:** ~3.000 event/s peak; 50 GB/ngày.
3. **API + data model:** SDK gửi event lên **collector** (batch + retry + queue phía client). Warehouse: **star schema** — bảng sự kiện (fact) + bảng chiều (dim: user, time, product, campaign).
4. **Architecture:** **collector → hàng đợi → xử lý stream (phân tích + tổng hợp) → nhiều sink**: warehouse (tổng hợp), data lake (thô, định dạng cột), KV (số đếm real-time).
5. **Deep dive:** (a) **event đến trễ** và **tính lại**; (b) **schema evolution**; (c) **tránh đếm trùng**.
6. **Trade-off & failure mode:** dữ liệu thô vs tổng hợp; nếu stream xử lý lag → dashboard chậm; backfill chạy lại → không được làm sai số liệu đã hiển thị.

**Kiến trúc (ASCII):**

```text
App / Web SDK
   │ batch (10–50 event), retry, queue cục bộ khi offline
   ▼
┌──────────────────┐
│ Collector (HTTP) │  validate, gán event_id, enrich (user_id, session, geo)
└────────┬─────────┘
         ▼
┌──────────────────────────────────┐
│ Hàng đợi event (partition theo    │
│ event_type hoặc user_id)         │
└────────┬─────────────────────────┘
         ├──────────────► Stream processor (windowing, aggregation)
         │                      ├─▶ Sink: Warehouse (bảng tổng hợp theo giờ/ngày)
         │                      ├─▶ Sink: Data lake (dữ liệu thô, định dạng cột)
         │                      └─▶ Sink: KV (số đếm real-time cho dashboard nhanh)
         │
         └──────────────► Schema registry (kiểm tra & phiên bản schema)

Đọc:
  Dashboard nhanh  ─▶ KV (số đếm) + Warehouse (bảng tổng hợp gần nhất)
  Báo cáo lịch sử  ─▶ Warehouse (truy vấn nặng, cache kết quả)
  Phân tích sâu    ─▶ Data lake (truy vấn trực tiếp, chậm hơn nhưng linh hoạt)
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Collector riêng thay vì app gọi thẳng warehouse** | App không được phụ thuộc hạ tầng analytics; collector gán `event_id`, chuẩn hoá, chống gian lận cơ bản, batch | 1 tầng nữa → độ trễ thêm; collector phải chịu tải lớn |
| **SDK tự queue event khi offline** | App di động hay mất mạng; mất event = mất số liệu | Bộ nhớ giới hạn → khi đầy phải **drop theo ưu tiên** (giữ event quan trọng, bỏ event rác); cần nói rõ chính sách drop |
| **`event_id` duy nhất cho mọi event** | Chống đếm trùng khi client retry hoặc stream xử lý lại | Cần sinh ở client (UUID) hoặc collector; nếu client sinh → phải tin client (có thể gian lận) |
| **Dữ liệu thô (lake) + dữ liệu tổng hợp (warehouse)** | Tổng hợp phục vụ dashboard nhanh; thô phục vụ **tính lại** khi đổi định nghĩa chỉ số | Tốn 2× storage + 2 pipeline; phải quản lý cả 2 nơi không lệch |
| **Schema registry + kiểm tra schema khi ingest** | Event đổi cấu trúc không được làm hỏng pipeline cũ | Khi event vỡ schema → phải có **dead letter** để không mất im lặng; version schema tăng → cần chính sách tương thích |
| **Tính tổng hợp theo cửa sổ (windowing) trong stream** | Dashboard gần real-time mà không cần quét toàn bộ dữ liệu thô | Xử lý **event đến trễ**: cần **watermark** + cửa sổ trễ cho phép; dữ liệu trễ hơn cửa sổ sẽ bị bỏ hoặc cần tính lại |
| **Backfill = chạy lại stream từ dữ liệu thô** | Đổi định nghĩa chỉ số → tính lại toàn bộ lịch sử | Backfill chậm và tốn kém; **nguy cơ đè lên số liệu đang hiển thị** → cần ghi vào bảng/version mới rồi chuyển sang (atomic swap) |
| **Số đếm real-time trong KV cho dashboard "nhanh"** | Đọc KV nhanh hơn truy vấn warehouse hàng trăm triệu dòng | Số liệu gần real-time khác số liệu cuối ngày → **phải ghi rõ trên UI** (ví dụ "số liệu tạm thời"), nếu không sẽ gây tranh cãi khi số liệu khác |
| **Bảng warehouse phân vùng theo ngày + phân cụm theo cột hay dùng** | Xoá dữ liệu cũ = 1 lệnh; truy vấn theo khoảng thời gian quét ít | Truy vấn không theo thời gian (ví dụ "theo user_id cả năm") sẽ quét toàn bộ → cần index phụ hoặc bảng tổng hợp riêng |
| **Dữ liệu thô ở định dạng cột (Parquet/ORC)** | Nén tốt, đọc theo cột chỉ đọc cột cần → rẻ cho truy vấn phân tích | Không phải loại ghi ngẫu nhiên → không thay thế được database giao dịch |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Số DAU hôm nay trên dashboard khác số DAU trong báo cáo cuối ngày. Bạn giải thích thế nào?"** → Câu hỏi kinh điển về **tính nhất quán trong analytics**. Các nguyên nhân phổ biến: (1) **event đến trễ** (mobile gửi lại khi có mạng, server đẩy event trễ) → đến sau khi đã chốt số → giải pháp: **cửa sổ trễ (allowed lateness) + tính lại**; (2) **dedup** khác nhau giữa 2 pipeline; (3) **timezone**: dashboard theo UTC, báo cáo theo giờ VN → lệch 7 giờ ở ranh giới ngày; (4) **event vỡ schema** bị đẩy vào DLQ ở 1 pipeline nhưng không ở pipeline kia. Cách xử lý hệ thống: **định nghĩa rõ "số chốt"** (ví dụ chốt sau 24 giờ), hiển thị trạng thái "đang cập nhật" và **luôn có cơ chế tính lại** từ dữ liệu thô.
2. **"Bạn đổi định nghĩa 'DAU' (ví dụ từ 'user có 1 event' thành 'user hoạt động ≥ 5 phút'), dữ liệu lịch sử có còn dùng được không?"** → Đây là lý do phải giữ **dữ liệu thô** và coi warehouse là **dữ liệu dẫn xuất có version**. Trả lời: bảng tổng hợp cũ không dùng được nữa, nhưng từ dữ liệu thô trong lake + định nghĩa mới, em **backfill lại** toàn bộ lịch sử → ghi vào bảng mới (`metrics_v2`) rồi **chuyển đổi** dashboard sang bảng mới khi xong. Thời gian backfill phụ thuộc khối lượng (giả định 50M event/ngày × 730 ngày → vài chục triệu GB xử lý → hàng giờ đến hàng ngày trên cụm).
3. **"App gửi event lên mạng chậm, hoặc user offline 3 ngày rồi mở app — lúc đó event dồn về hàng loạt. Hệ thống chịu được không?"** → Đây là câu hỏi về **bursty load** trong pipeline. Cách xử lý: (1) SDK giới hạn số event gửi mỗi lần + **gia hạn backoff** để không dồn; (2) collector **đọc từ hàng đợi** (consumer) thay vì nhận trực tiếp HTTP → có buffer tự động; (3) consumer **tự giảm tốc độ** (consumer pause) khi lag vượt ngưỡng → client sẽ retry sau; (4) **drop theo ưu tiên** cho event rác (ví dụ "app mở màn hình") khi buffer đầy.

---

## S13. Multi-tenant SaaS (isolation, noisy neighbor, per-tenant scaling)

**Đề:** Thiết kế nền tảng SaaS phục vụ nhiều khách hàng doanh nghiệp trên cùng hệ thống.

**Yêu cầu tối thiểu:**
- Mỗi khách hàng = 1 tenant, dữ liệu tách biệt hoàn toàn (không tenant nào thấy dữ liệu tenant khác)
- Cấu hình, tính năng, giá khác nhau theo tenant (feature flag, plan, quota)
- **Không để 1 tenant ngốn tài nguyên của tenant khác** (noisy neighbor)
- Tính cướng theo mức dùng (per-tenant billing)
- Cho tenant lớn có yêu cầu riêng (dedicated, on-premise, vùng riêng)
- Đăng ký tenant mới tự động (onboarding)

**Giả định do bạn đặt:**
- **500 tenant**, 100 trong đó lớn (chiếm ~80% lưu lượng — giả định mô hình "vài khách hàng chiếm đa số")
- Tổng ~5.000 QPS (giả định); tenant lớn nhất ~500 QPS
- Yêu cầu: **cách ly dữ liệu tuyệt đối**; không cho tenant nào làm sập tenant khác
- Kế hoạch: một số tenant enterprise cần **DB riêng**

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** cách ly dữ liệu, cách ly tài nguyên, cấu hình theo tenant, billing theo dùng, linh hoạt triển khai.
2. **Scale:** 500 tenant, không đồng đều → phải theo dõi **per-tenant**, không chỉ tổng.
3. **API + data model:** mọi bảng có `tenant_id`; middleware xác thực token → suy ra `tenant_id` (**không tin client gửi lên**). Bảng: `tenants`, `tenant_settings`, `tenant_usage` (đếm bằng sự kiện), `tenant_quotas`.
4. **Architecture:** edge xác thực → context đính kèm `tenant_id` → service → tầng data có `tenant_id` trong mọi truy vấn.
5. **Deep dive:** (a) **4 mức cách ly** và khi nào chọn; (b) **noisy neighbor**; (c) **sharding theo tenant** và xử lý tenant vỡ.
6. **Trade-off & failure mode:** đổi mức cách ly của 1 tenant (từ shared sang dedicated) là **migration**, không phải đổi config.

**Kiến trúc (ASCII):**

```text
Tenant A ─┐
Tenant B ─┼─▶ CDN/WAF ─▶ API Gateway ─▶ Auth (token → tenant_id)
Tenant C ─┘                                  │
                                             ▼
                              ┌──────────────────────────────┐
                              │ Service layer                 │
                              │ (tenant_id trong context)     │
                              │ + quota theo tenant           │
                              │ + circuit breaker riêng tenant│
                              └───────────┬──────────────────┘
                                          ▼
        ┌───────────────────┬─────────────────────────────┐
        │ Shared DB          │ Dedicated DB (tenant lớn)   │
        │ + tenant_id        │ + shard riêng (nếu vỡ)      │
        │ + row-level sec.   │                             │
        └───────────────────┴─────────────────────────────┘
        ┌───────────────────────────────────────────────────┐
        │ Usage tracking → billing (đếm theo tenant)       │
        └───────────────────────────────────────────────────┘
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Mức 1: Shared DB + shared schema, phân biệt bằng `tenant_id`** | Rẻ nhất, dễ vận hành, dễ chia tải, dễ cross-tenant query (báo cáo tổng) | Rủi ro lọt dữ liệu nếu có 1 câu query quên điều kiện `tenant_id` → cần **row-level security** ở tầng DB + test + review |
| **Mức 2: Shared DB + schema riêng mỗi tenant** | Cách ly tốt hơn ở tầng SQL, vẫn dùng chung 1 instance | Nhân bản schema cho hàng nghìn tenant → khó nâng cấp/migrate; giới hạn số tenant/instance |
| **Mức 3: DB riêng mỗi tenant** | Cách ly gần như tuyệt đối, tenant vỡ không ảnh hưởng ai, có thể scale riêng | Chi phí vận hành cao (500 instance); migration schema phải lặp lại; cross-tenant report khó |
| **Mức 4: Cluster/instance riêng** | Cho khách enterprise (yêu cầu compliance, địa lý, on-prem) | Tốn kém nhất, phân mảnh vận hành |
| **Cách ly bằng `tenant_id` trong mọi truy vấn + row-level security ở DB** | RLS là **lưới an toàn ở tầng DB**: query quên điều kiện `tenant_id` vẫn không trả dữ liệu của tenant khác | Có overhead; cần session variable được set đúng; phải test kỹ |
| **`tenant_id` lấy từ token đã xác thực, không tin request body** | Client có thể tự sửa `tenant_id` để đọc dữ liệu người khác | Không có cách nào "tin client" → đây là ranh giới bảo mật cứng |
| **Quota + rate limit + hàng đợi riêng theo tenant** | Chặn noisy neighbor ở tầng ứng dụng | Tenant trả tiền lớn vẫn bị giới hạn như tenant nhỏ → cần **quota theo plan** (có thể nâng cấp) |
| **Tách hàng đợi/bulkhead theo phân khúc tenant** | Để tenant lớn không làm đầy hàng đợi của tenant nhỏ | Nhiều hàng đợi → phức tạp |
| **Sharding theo `tenant_id`** | Dữ liệu 1 tenant nằm trong 1 shard → truy vấn đơn giản, không cần join phân tán; scale tuyến tính | **Tenant vỡ** (1 tenant quá lớn) → phải tách riêng (difficulty shard đó); **phân bố lệch** (vài tenant chiếm phần lớn) |
| **Dùng hash phân tán cân bằng + cơ chế "split shard"** | Cân bằng tải tốt hơn hash theo tenant | Phải xử lý **resharding** (di chuyển dữ liệu giữa shard) → phức tạp, cần dual-read/dual-write khi chuyển |
| **Đếm usage theo tenant để tính cướng** | Cướng theo mức dùng cần số liệu chính xác theo tenant | Số đếm phải **bất biến** (không sửa/xóa) và khớp với dữ liệu nghiệp vụ; nếu đếm sai → mất tiền hoặc mất khách |
| **Cấu hình/feature flag theo tenant lưu riêng, cache với key có `tenant_id`** | Đổi cấu hình 1 tenant không ảnh hưởng tenant khác | Cache phải phân biệt tenant (dễ quên → lỗi leak cấu hình, không phải leak dữ liệu) |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Bạn dùng shared DB + `tenant_id`. Làm sao bảo đảm không bao giờ lọt dữ liệu?"** → Trả lời nhiều lớp: (1) **lấy `tenant_id` từ token đã xác thực**, không bao giờ từ request body; (2) **đưa `tenant_id` vào context/request scope** và bắt buộc mọi repository **lấy từ context** (không truyền tay) → giảm khả năng quên; (3) **row-level security ở tầng DB** — lớp lưới an toàn cuối, query quên điều kiện vẫn không lọt; (4) **test tự động**: có 1 test "tenant A không bao giờ thấy dữ liệu tenant B" chạy trên toàn bộ API; (5) **audit log** truy cập dữ liệu chéo tenant. Nói rõ: ở mức shared-schema, bạn **không thể** chứng minh tuyệt đối bằng quy trình review — đó là lý do enterprise tenant phải lên mức DB riêng.
2. **"Một tenant chiếm 70% lưu lượng. Bạn xử lý gì?"** → Đây là **noisy neighbor** + **phân bố lệch**. Cách xử lý: (1) đưa tenant lớn ra **dedicated shard/instance** sớm — đây là lý do phải chuẩn bị mức cách ly mức 3 từ đầu; (2) nếu vẫn dùng shared: **quota riêng** (giới hạn QPS, worker, connection pool, băng thông) → tenant vẫn chạy nhưng không làm sập người khác; (3) **không để quota = "công bằng"** mà để quota = **plan thương mại** → tenant trả tiền lớn được quota lớn, nhưng vẫn có **trần cứng** để bảo vệ hệ thống; (4) theo dõi **per-tenant** (p95 latency, error rate, hàng đợi) chứ không chỉ tổng — vì hệ thống có thể "ổn" tổng thể nhưng tệ cho 1 tenant.
3. **"Bạn muốn đưa 1 tenant từ shared DB sang dedicated DB mà không downtime. Làm sao?"** → Đây là câu hỏi về **migration an toàn**. Cách xử lý: (1) **dual-write**: ghi vào cả 2 nguồn trong giai đoạn chuyển tiếp; (2) **backfill** dữ liệu lịch sử sang DB mới; (3) **verify** bằng đối soát (so sánh checksum/số dòng); (4) **chuyển đọc** sang DB mới; (5) **dừng dual-write** sau khi ổn định; (6) **rollback** được nếu có vấn đề. Nói thêm: phải xử lý **các bảng tham chiếu chéo tenant** và **job nền** đang đọc DB cũ.

---

## S14. File/image upload & xử lý (presigned URL, async pipeline, virus scan)

**Đề:** Thiết kế dịch vụ upload file/ảnh với xử lý sau upload (virus scan, resize, thumbnail, trích xuất metadata).

**Yêu cầu tối thiểu:**
- Upload file lớn (tới vài GB), có **tiến trình** và **resume**
- **Kiểm tra virus/malware** trước khi cho người dùng truy cập
- Tạo thumbnail / resize nhiều kích thước
- Truy cập qua CDN, có thể giới hạn quyền (private file)
- Dọn file rác (upload không hoàn tất)

**Giả định do bạn đặt:**
- **2 triệu file/ngày**, trung bình 2MB (giả định) → ~4 TB/ngày
- Peak ~500 upload/s (giả định)
- Yêu cầu: file **không được truy cập trước khi scan xong**; thumbnail có trong < 60 giây (giả định)
- Giữ file gốc 2 năm (giả định)

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** upload bền vững, bảo mật (scan trước), xử lý bất đồng bộ, phục vụ qua CDN.
2. **Scale:** ~500 upload/s; 4 TB/ngày → cần **không đi qua app server**.
3. **API + data model:** `POST /uploads` (filename, size, content_type) → trả `upload_id` + `presigned_url`; `POST /uploads/{id}/complete`; `GET /files/{id}` (URL có ký). Bảng: `files(id, owner_id, size, content_hash, status, original_key, derived_keys, created_at)`.
4. **Architecture:** **3 bước**: (1) client upload thẳng lên **quarantine bucket**; (2) event → worker scan; (3) nếu sạch → chuyển sang bucket chính + sinh thumbnail → cập nhật trạng thái `READY` → phục vụ qua CDN.
5. **Deep dive:** (a) **state machine** của file; (b) **quarantine → clean** (không bao giờ phục vụ file chưa scan); (c) **dedup theo content hash**; (d) an toàn: content-type, path traversal, decompression bomb.
6. **Trade-off & failure mode:** nếu worker scan chết giữa chừng → file phải ở trạng thái `SCANNING` và có timeout để đánh dấu lại; nếu dùng hash dedup → phải xử lý **quyền truy cập** (2 người upload cùng 1 file nhưng khác quyền).

**Kiến trúc (ASCII):**

```text
Client
  │ 1. POST /uploads {filename, size, content_type, hash?}
  ▼
┌────────────────────┐
│ Upload API         │ tạo file row (status=PENDING)
└─────────┬──────────┘
          │ 2. trả presigned URL (multipart, hạn 15–30 phút)
          ▼
┌────────────────────────────────────┐
│ Object storage — QUARANTINE bucket │  ← client đẩy thẳng vào đây
└─────────┬──────────────────────────┘
          │ 3. client báo "complete" (hoặc storage event)
          ▼
┌────────────────────┐
│ Event (hàng đợi)  │
└─────────┬──────────┘
          ▼
┌──────────────────────────────────────────────┐
│ Worker: SCAN (virus)                          │
│   status = SCANNING → CLEAN | INFECTED       │
└─────────┬─────────────────────────────────────┘
          │ (nếu CLEAN)
          ▼
┌──────────────────────────────────────────────┐
│ Worker: DERIVE (thumbnail, resize, metadata) │
│   status = PROCESSING → READY                │
└─────────┬─────────────────────────────────────┘
          ▼
┌────────────────────────────────────┐
│ Object storage — MAIN bucket     │ ──▶ CDN ──▶ Client đọc
└────────────────────────────────────┘

Dọn rác: job quét các file status=PENDING/UPLOADING quá hạn → xoá object + đánh dấu EXPIRED
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Client upload thẳng lên object storage qua presigned URL** | App server không bị bịt bởi băng thông upload; scale theo storage chứ không theo app | Không kiểm soát nội dung lúc upload → phải kiểm tra **sau** (scan) |
| **Multipart upload + `uploadId` lưu lại** | Cho phép resume khi mạng lỗi; tải song song nhiều phần → nhanh hơn | Client phải quản lý phần đã tải → logic phức tạp; cần dọn các multipart dở dang (phí storage) |
| **Presigned URL có ràng buộc (kích thước, content-type) và hạn ngắn** | Giảm rủi ro lạm dụng (upload thật nhiều, upload sai loại) | Presigned **PUT** đơn giản khó ép ràng buộc kích thước → dùng **presigned POST policy** để ép `content-length-range` và `Content-Type`; phải kiểm tra lại phía server sau khi upload |
| **Bucket QUARANTINE riêng, không public** | File chưa scan **không được** phục vụ cho bất kỳ ai → chặn malware/bất hợp pháp | Thêm 1 bước copy/move giữa 2 bucket (chi phí + thời gian); phải đảm bảo bucket chính **không** ở chế độ public |
| **Trạng thái file là state machine: PENDING → UPLOADING → QUARANTINED → SCANNING → CLEAN/INFECTED → PROCESSING → READY/FAILED** | Truy vết được file đang ở đâu; client polling biết chờ gì; timeout cho từng trạng thái | Phải xử lý trạng thái "kẹt" (worker chết) → cần job quét trạng thái quá hạn |
| **Dedup theo content hash (SHA-256) — 1 object cho nhiều lần upload** | Tiết kiệm storage và băng thông; cùng 1 ảnh upload nhiều lần | Phải tính hash ở client hoặc worker (tốn CPU); **vấn đề quyền**: file đã tồn tại thuộc user khác → phải quyết định dùng chung vật lý hay copy riêng; không được rò rỉ sự tồn tại của file người khác |
| **Kiểm tra virus bằng worker riêng + cập nhật trạng thái (không chặn upload)** | Upload nhanh, không cần chờ scan | Có **khoảng thời gian** file tồn tại chưa scan → file đó **không được phục vụ** (đó là điểm mấu chốt: "chưa scan" ≠ "được phép") |
| **Sinh thumbnail/resize bằng worker, không làm trong request** | Request phải nhanh; xử lý ảnh tốn CPU hàng trăm ms đến vài giây | File có thể vài phút mới có thumbnail → UI cần trạng thái "đang xử lý" |
| **Phục vụ qua CDN với URL có ký cho file private** | Không lộ link gốc; có thể thu hồi (đổi khoá) | Phải ký ở mức từng URL → thêm 1 round-trip khi client xem ảnh; hoặc dùng **cookie/ signed cookie** cho cả session |
| **Dọn rác: job quét file PENDING/UPLOADING quá hạn** | Upload bỏ dở chiếm storage vô ích (rất tệ với ảnh lớn) | Cần định nghĩa thời hạn hợp lý (quá ngắn → xoá nhầm file đang upload) |
| **Kiểm tra `Content-Type` thật (sniff magic bytes) chứ không tin đuôi file** | Đuôi file và mime do client khai có thể giả → rủi ro lỗ hổng XSS khi serve file | Tốn I/O đọc header file; file nhỏ (vài KB) cần đọc toàn bộ |
| **Chống path traversal: sinh tên key từ id/hash, không dùng tên file người dùng** | Tên file như `../../etc/passwd` hoặc `a/b.jpg` có thể ghi đè object khác | Mất thông tin tên file gốc → lưu tên gốc trong DB (metadata) thay vì trong key |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Client tự khai `Content-Type: image/png` nhưng thực ra là file HTML chứa script. Bạn làm gì?"** → Đây là câu hỏi về **content sniffing**: (1) **đừng tin `Content-Type` do client khai** — sniff magic bytes ở worker sau khi upload; (2) nếu là HTML/SVG → **từ chối hoặc chuyển sang serving dạng tải về (`Content-Disposition: attachment`)** và đặt `Content-Type: application/octet-stream`; (3) quan trọng nhất: **đặt header `Content-Security-Policy` và `X-Content-Type-Options: nosniff`** khi serve từ domain chính, để tránh trình duyệt tự diễn giải; tốt hơn nữa là **serve file từ domain khác** (không cùng origin với app) để script không chạy được trong ngữ cảnh app; (4) validate theo **whitelist** các loại file cho phép (image/video/pdf) thay vì blacklist.
2. **"Cùng 1 ảnh, 3 user upload. Bạn có tạo 3 object hay 1?"** → Câu hỏi về **dedup vs quyền**. Trả lời: về kỹ thuật, **1 object** (dedup theo hash) là hợp lý; nhưng phải xử lý **3 vấn đề**: (1) **quyền**: object dùng chung có thể bị xoá khi 1 owner xoá → cần **refcount** hoặc xoá logic chỉ xoá khi không còn ai tham chiếu; (2) **rò rỉ thông tin**: nếu user B upload đúng hash của file user A đã có → hệ thống trả lời "file đã tồn tại" là **rò rỉ sự tồn tại**; phải trả lời như nhau (luôn 200) và tự tạo bản ghi riêng; (3) **chi phí scan**: 1 lần scan cho cả 3 lần upload là tốt, nhưng file đã scan phải được đánh dấu "đã scan an toàn" theo hash (có thể bị đánh đổi bởi hash collision → dùng SHA-256 để giảm rủi ro).
3. **"File upload 5 GB bị gián đoạn ở 80%. Bạn làm gì?"** → **Multipart upload**: client chia file thành phần, upload từng phần (có thể song song), lưu `uploadId` + danh sách phần đã hoàn thành; khi mạng lỗi chỉ upload lại phần chưa xong; khi xong hết thì `CompleteMultipartUpload`. Phía server: job quét các multipart chưa hoàn tất quá hạn → `AbortMultipartUpload` để **giải phóng storage** (bắt buộc, nếu không sẽ bị tính phí vô ích). Nói rõ điều kiện: cần số phần, kích thước phần tối thiểu (vài MB) để không bị tính phí theo số part.

---

## S15. Recommendation / feed ranking cá nhân hoá

**Đề:** Thiết kế hệ thống gợi ý / xếp hạng feed cá nhân hoá: từ hành vi người dùng (xem, like, bấm, bỏ qua) sinh ra danh sách nội dung được xếp hạng.

**Yêu cầu tối thiểu:**
- **Sinh ứng viên** (candidate generation): lấy ra hàng trăm nội dung có thể hiển thị
- **Tính đặc trưng** (features): hành vi gần đây + hành vi dài hạn + đặc trưng nội dung + đặc trưng ngữ cảnh
- **Xếp hạng** (ranking): chấm điểm ứng viên
- **Đa dạng hoá** (re-ranking): tránh feed toàn một chủ đề
- **Khám phá** (exploration): giới thiệu nội dung mới
- **Đo lường**: A/B test, chống chọn lọc, theo dõi chất lượng

**Giả định do bạn đặt:**
- **1.000.000 DAU**; mỗi user mở feed **20 lần/ngày** → 20M lần/ngày → ~230 QPS, peak ~700 (giả định)
- Mỗi lần mở feed sinh **~200 ứng viên**, chấm điểm trong **< 50ms** (giả định)
- Chỉ 5% người dùng có lịch sử đủ dài → **cold start** là vấn đề lớn
- Mục tiêu chính (giả định): tăng thời gian xem và tỷ lệ tương tác

**Khung trả lời gợi ý — 6 bước:**
1. **Requirements:** ứng viên, đặc trưng, xếp hạng, đa dạng, khám phá, đo lường.
2. **Scale:** ~700 QPS peak; ~140.000 ứng viên/s được chấm điểm (giả định) → cần **chấm điểm theo lô (batch)** chứ không gọi model từng ứng viên.
3. **API + data model:** `GET /feed/recommendations` → trả danh sách item đã xếp hạng + lý do. Bảng: `impressions`, `interactions(user_id, item_id, type, ts)` (nguồn dữ liệu hành vi), `model_versions`, `experiment_assignments(user_id, experiment_id, arm)`.
4. **Architecture:** **offline** (tính đặc trưng hàng loạt, huấn luyện mô hình) → **feature store** (online + offline) → **online**: sinh ứng viên → chấm điểm → re-rank → phục vụ.
5. **Deep dive:** (a) **train-serving skew**; (b) **cold start**; (c) **exploration vs exploitation**; (d) **vòng lặp phản hồi**.
6. **Trade-off & failure mode:** nếu mô hình lỗi → **fallback** về xếp hạng heuristic (mới nhất + theo người theo dõi); nếu feature store chậm → dùng giá trị cache cũ, có TTL.

**Kiến trúc (ASCII):**

```text
OFFLINE (hàng giờ/ngày)                      ONLINE (mỗi request)
────────────────────────                     ───────────────────
Interactions ──► Feature computation          Request
      │                │                        │
      ▼                ▼                        ▼
  Feature store (offline)                 ┌───────────────┐
      │                                   │ Candidate gen │
      │                                   │ (collaborative│
      │                                   │  + content + │
      │                                   │  trending +  │
      │                                   │  follow)     │
      ▼                                   └───────┬───────┘
  Train / update model                            │ 200 ứng viên
      │                                          ▼
      ▼                                   ┌───────────────┐
  Model registry ────────────────────────▶│ Scoring (batch)│
                                          └───────┬───────┘
  Experiment config                        Re-rank (đa dạng,
                                          quảng cáo, luật)
                                                  │
                                                  ▼
                                          Trả về feed + log impression
```

**Quyết định then chốt & trade-off:**

| Chọn gì | Vì sao | Đánh đổi |
|---|---|---|
| **Tách offline (tính đặc trưng + huấn luyện) và online (phục vụ)** | Huấn luyện mất phút–giờ, không thể làm trong request; batch hiệu quả hơn nhiều | Đặc trưng **stale** (giờ hoặc ngày) → cần đặc trưng online cho hành vi rất gần |
| **Feature store với định nghĩa đặc trưng dùng chung offline/online** | Chống **train-serving skew** — cùng cách tính ở cả 2 nơi | Tốn công xây feature store; đặc trưng "trực tuyến" (như số lần xem trong 5 phút) vẫn phải tính ở cả 2 nơi → vẫn có nguy cơ lệch |
| **Ứng viên từ nhiều nguồn (không chỉ 1 mô hình)** | Mô hình chỉ đề xuất được thứ nó biết; cần nguồn đa dạng + nguồn mới cho cold start | Nhiều nguồn → nhiều chỗ sai (recall thấp) → cần **đánh giá recall** từng nguồn |
| **Chấm điểm theo lô (1 lần gọi model cho 200 ứng viên)** | Gọi model từng ứng viên (200 lần) quá chậm; batch inference giảm overhead | Cần gom ứng viên trước → tăng độ trễ một chút; mô hình phải hỗ trợ batch |
| **Re-rank sau scoring** (đa dạng, chèn quảng cáo, luật nghiệp vụ) | Mô hình chỉ tối ưu 1 mục tiêu; cần cân bằng nhiều mục tiêu và đảm bảo vị trí quảng cáo | Re-rank là heuristic → có thể làm giảm chất lượng mô hình; cần cân bằng |
| **Fallback về heuristic khi mô hình lỗi** | Feed hỏng mô hình = mất toàn bộ engagement | Heuristic kém hơn → giảm chất lượng tạm thời |
| **Khám phá bằng phân bổ ngẫu nhiên có kiểm soát (ví dụ 1–5% lưu lượng)** | Nếu chỉ khai thác (exploitation), nội dung mới không bao giờ được thử → hệ thống không học được | Mất một phần nhỏ engagement ngắn hạn để có lợi ích dài hạn; cần đo được cả 2 |
| **A/B test với phân nhóm ổn định theo `user_id`** | So sánh 2 mô hình trên nhóm người dùng tương đương | Cần đủ thời gian/thu mẫu để kết luận; nhiều thử nghiệm song song → cần tính đủ ý thống kê |
| **Ghi log `impressions`** (đã hiển thị) | Không ghi thì không biết mô hình đề xuất gì → **vòng lặp phản hồi sai**: chỉ dữ liệu về item đã hiển thị mới quyết định hiển thị lại | Tốn storage (20M impression/ngày giả định) → cần phân vùng + dọn dẹp |
| **Ghi cả tín hiệu tiêu cực (bỏ qua, cuộn nhanh, ẩn)** | Chỉ dựa vào like sẽ cho mô hình học lệch; hành vi phủ định rất có giá trị | Không phải hành vi nào cũng là phủ định (người dùng cuộn nhanh vì mạng chậm) → cần diễn giải cẩn thận |
| **Cache kết quả theo (user, page) trong thời gian ngắn** | Giảm tải tính toán, giữ được p99 ổn định | Feed bị "đứng" (không có nội dung mới) → cần TTL ngắn (vài phút) và cơ chế làm mới |

**Câu hỏi hóa sâu mà nhà tuyển dụng sẽ hỏi tiếp:**
1. **"Bạn dùng mô hình X để huấn luyện, chấm điểm online lại bằng logic khác. Làm sao tránh việc đó?"** → Đây là **train-serving skew**, câu hỏi kinh điển của người làm ML. Trả lời: (1) **tách định nghĩa đặc trưng vào một nơi** (feature store / feature registry) và dùng chung cho cả huấn luyện lẫng phục vụ; (2) **kiểm thử tính nhất quán**: chạy cùng một mẫu qua pipeline offline và online, so sánh giá trị đặc trưng → báo động khi lệch; (3) **version** đặc trưng + mô hình + code lại với nhau để khi có sự cố biết chính xác cấu hình nào đang chạy; (4) **theo dõi phân bố đặc trưng online** và cảnh báo khi lệch so với lúc huấn luyện (drift detection).
2. **"Người dùng mới, chưa có lịch sử. Bạn đề xuất gì?"** → **Cold start**, 3 tầng: (1) **phân khúc/khởi đầu dựa trên thuộc tính ban đầu** (khu vực, thiết bị, ngôn ngữ, nguồn đăng ký) → lấy nhóm nội dung phổ biến của phân khúc đó; (2) **nội dung phổ biến toàn cục** (trending) — đơn giản, hiệu quả tạm thời; (3) **chủ động hỏi sở thích** (onboarding chọn vài chủ đề) — rẻ, cải thiện nhanh; (4) **exploration có kiểm soát** để nội dung mới có cơ hội. Nói rõ đánh đổi: độ cá nhân hoá thấp ở giai đoạn đầu → chấp nhận giảm engagement ban đầu để đổi lấy dữ liệu hành vi.
3. **"Feed của tôi toàn nội dung về mèo. Tôi muốn thấy nội dung khác. Bạn làm gì?"** → Câu hỏi về **đa dạng hoá và quyền kiểm soát của người dùng**. Cách xử lý: (1) re-rank với ràng buộc **độ đa dạng** (giới hạn tỷ lệ item cùng chủ đề/nhóm tác giả trong 20 item đầu); (2) **điều khiển mức độ cá nhân hoá** — cung cấp "chủ đề quan tâm" và nút "giảm nội dung này" → phản hồi đó là tín hiệu mạnh nhất, phải đưa vào đặc trưng; (3) thỉnh thoảng chèn nội dung "đề xuất khám phá" (exploration slot); (4) đo lường bằng **diversity metric** chứ không chỉ CTR — vì tối ưu CTR thuần sẽ dẫn tới hẹp dần (filter bubble).

---

## S16. 12 câu hỏi ngắn (giả định & trade-off)

Các câu này thường được hỏi **chen giữa** buổi phỏng vấn, không cần vẽ. Trả lời ngắn, có lập luận, không đọc từ đề.

**SD1. "1 triệu user, hệ thống chịu được bao nhiêu QPS?"**
> *Không có con số nào đúng không có định nghĩa.* Cần biết: mỗi user làm gì trong 1 ngày, bao nhiêu % online cùng lúc, và giờ cao điểm. Ví dụ giả định: 1M DAU × 10 hành động/ngày ÷ 86400 ≈ **116 QPS trung bình**, × 3 giờ cao điểm ≈ **350 QPS**. Nếu con số thật khác, kiến trúc đổi theo. **Điểm cần chứng minh: bạn tính được chứ không đoán mò.**

**SD2. "Phân biệt giúp: load balancing, sharding, partitioning, replication, caching."**
> *Một câu cho mỗi khái niệm:* **Load balancing** = chia request giữa các instance giống hệt nhau (tăng throughput, không tăng dung lượng). **Replication** = nhân bản dữ liệu (tăng khả năng đọc + dự phòng; dữ liệu trễ). **Partitioning** = chia một tập dữ liệu thành phần nhỏ theo quy tắc (giảm kích thước index, có thể vẫn trong 1 node). **Sharding** = phân tán dữ liệu qua nhiều node (tăng dung lượng theo chiều ngang; phân mảnh logic). **Caching** = giữ bản sao tạm để đọc nhanh (giảm latency và tải DB; đánh đổi consistency). Xem bảng đầy đủ ở S0.3.

**SD3. "Đồng bộ hay bất đồng bộ? Khi nào chọn cái nào?"**
> *Bất đồng bộ* khi: người dùng không cần kết quả ngay (gửi email, cập nhật thống kê, gửi thông báo) hoặc hệ thống phía sau chậm/chậm thay đổi. *Đồng bộ* khi: người dùng cần kết quả ngay **và** tính đúng quan trọng hơn độ trễ (thanh toán, đặt vé, xác nhận đơn). Sai lầm phổ biến: **bất đồng bộ quá sớm** → user báo lỗi nhưng hệ thống vẫn xử lý (đặc biệt nguy hiểm với **thanh toán**: cần saga + bù, không được đẩy cảu ra).

**SD4. "SQL hay NoSQL? Quyết định dựa trên gì?"**
> *Dựa trên **mô hình truy vấn**, không dựa trên "phong cách". Cần: join phức tạp + transaction + consistency mạnh → SQL. Khó mô hình quan hệ, cần ghi/scale tuyến tính theo partition key, chấp nhận eventual consistency → NoSQL. Nhưng trên thực tế phổ biến nhất: **Postgres cho dữ liệu chuẩn hoá/transaction + KV store cho dữ liệu truy cập theo key + search index cho tìm kiếm** — mỗi thứ một việc. Đừng chọn 1 loại cho mọi việc.

**SD5. "Cache đặt ở đâu, TTL bao lâu, invalidate thế nào?"**
> *Cache càng gần người dùng càng nhanh nhưng càng khó quản lý:* L1 trong process (microsecond, mỗi instance 1 bản) → L2 KV tập trung (ms, dùng chung) → CDN (không phải của bạn, cho file tĩnh). **TTL phải suy ra từ độ trễ chấp nhận của hệ thống nguồn** (giả định: dữ liệu đổi chậm → TTL dài; dữ liệu đổi nhanh → TTL ngắn hoặc invalidate theo event). **Cache không bao giờ được coi là nguồn sự thật**; luôn có đường fallback về nguồn thật. Invalidate theo event (CDC từ log) tốt hơn TTL thuần khi cần độ chính xác cao.

**SD6. "Strong consistency hay eventual consistency? Đánh đổi gì?"**
> *Strong* = mọi lần đọc đều thấy bản mới nhất → đắt (đọc phải chờ bản sao, tăng độ trễ, giảm khả năng phục vụ khi node chết). *Eventual* = lệch tạm thời, hội tụ sau → nhanh, rẻ, sẵn sàng cao. Chọn theo **hậu quả của việc đọc sai**: tiền/tồn kho → strong; like, view counter, feed ranking → eventual OK. Nói rõ trong thiết kế: **chỗ nào strong, chỗ nào eventual, và độ trễ lệch tối đa chấp nhận được là bao lâu**.

**SD7. "Idempotency làm thế nào? Cần cho những giao dịch nào?"**
> *Bắt buộc cho:* thanh toán, tạo đơn, đặt vé, gọi API bên ngoài có thể retry, webhook, mọi job chạy lại. Cách: client gửi **Idempotency-Key** (UUID) → server lưu key + hash request + response vào bảng có unique constraint → request lặp trả lại **cùng response** cũ, không tạo hiệu ứng mới. Với consumer: dùng **message id** đã xử lý + side effect idempotent. Cần chống **key trùng nhưng payload khác** (trả 409).

**SD8. "Rate limit đặt ở gateway hay trong application?"**
> *Cả hai, vai trò khác nhau:* **Gateway** = lớp phòng thủ rẻ, chặn flood tổng thể trước khi tốn tài nguyên (theo IP, theo endpoint, theo hạ tầng) — phải hoạt động **không phụ thuộc Redis** để không bị vô hiệu hoá khi Redis chết. **Application** = quota nghiệp vụ (user, tenant, plan VIP, theo trọng số endpoint) — nơi hiểu ý nghĩa nghiệp vụ. Gateway không biết "ai là VIP"; application không biết "IP này đang flood".

**SD9. "Khi nào cần message queue / event bus?"**
> *Khi có ít nhất 1 trong 3:* (1) **cần tách rời** — người gửi không cần chờ người nhận (gửi email không được chặn bởi mail server chậm); (2) **cần chịu tải đột biến** — đệm giữa lúc burst và lúc xử lý; (3) **cần nhiều consumer khác nhau** đọc cùng 1 dữ liệu (tính toán + gửi thông báo + cập nhật chỉ số). Đánh đổi: thêm 1 hạ tầng phải vận hành, thêm độ trễ, và **bạn phải tự giải quyết các bài toán mà broker không lo**: idempotency consumer, thứ tự, retry/DLQ, schema evolution. Nếu hệ thống đơn giản, gọi trực tiếp kèm timeout thường tốt hơn.

**SD10. "Multi-region thì cần những gì? RTO/RPO là gì?"**
> *RPO* = chấp nhận mất dữ liệu tối đa bao lâu (vd: 5 phút = có thể mất 5 phút dữ liệu); *RTO* = chấp nhận hệ thống gián đoạn bao lâu (vd: 1 giờ = phải phục hồi trong 1 giờ). Multi-region thật sự cần: **replication đa vùng** (đọc ở vùng gần user, ghi vào vùng chính hoặc multi-leader với xử lý xung đột), **định tuyến theo vùng** (DNS hoặc CDN), **xử lý xung đột khi ghi đồng thời ở 2 vùng** (vector clock / last-write-wins theo nghiệp vụ), và **chuyển vùng (failover) tự động**. Nhưng: multi-region **rất tốn kém và phức tạp** — nhiều đội chọn đa vùng chỉ cho **kho dữ liệu** và **phục vụ đọc**, còn ghi vẫn ở một vùng.

**SD11. "Monolith hay microservices? Khi nào tách?"**
> *Bắt đầu bằng **monolith có module** (đúng ranh giới nghiệp vụ, đúng cấu trúc code) — tách sớm là tốn kém và không cần thiết. Tách khi có **áp lực cụ thể**: 1 module cần scale/triển khai độc lập, 1 module có yêu cầu bảo mật/tương thích khác (AI service có thể dùng ngôn ngữ khác), 1 team cần deploy độc lập. Cách tách an toàn: **strangler pattern** — dựng service mới bên cạnh, chuyển traffic dần, xoá code cũ. Nhớ: microservices **đổi bài toán từ code sang vận hành** (network, timeout, retry, tracing, deploy) — đó là cái giá, đừng nói "chúng tôi chuyển sang microservices vì nó xịn".

**SD12. "Làm sao biết hệ thống đang hoạt động tốt? Bạn theo dõi gì?"**
> *Bốn nhóm chỉ số:* (1) **Golden signals**: độ trễ (p50/p95/p99), lưu lượng, lỗi, độ bão hòa — theo từng **service** và từng **endpoint**; (2) **SLO + cảnh báo theo lỗi ngân sách** (vd: "99% request dưới 300ms, cảnh báo khi dùng hết 50% ngân sách lỗi") thay vì cảnh báo theo từng máy; (3) **business metrics** (tỷ lệ chuyển đổi, tỷ lệ oversell, độ trễ thanh toán) — số liệu vận hành mà chỉ product hiểu; (4) **tracing phân tán** để thấy chuỗi gọi xuyên service và tìm chỗ nghẽn. Trong system design, điều này thể hiện ở câu: **"mỗi service có health check, metric và log có cấu trúc; khi service chết, traffic đổi hướng và không mất dữ liệu"**.

---

## S17. Bảng "bài nào hỏi khi nào" + checklist chấm

### S17.1 Bảng "bài nào hỏi khi nào"

| Bài | Hệ thống | Độ khó | Kiến thức trọng tâm được kiểm tra | Thường hỏi khi |
|---|---|---|---|---|
| **S1** | URL shortener | ★☆☆ | Cache read-heavy, sinh ID không lộ volume, analytics bất đồng bộ | Vòng 30–45 phút, JD backend cơ bản; bài "khởi động" dễ nhất |
| **S2** | Chat | ★★☆ | WebSocket, ordering theo partition, presence TTL, delivery semantics | JD có realtime/messaging; ưu tiên khi có nói tới WebSocket/push |
| **S3** | News feed | ★★☆ | Fan-out write vs read, hybrid, cursor pagination | Công ty nội dung/mạng xã hội; kiểm tra khả năng so sánh trade-off |
| **S4** | Đặt vé flash sale | ★★★ | Chống oversell nguyên tử, hold timeout, hàng chờ, idempotency | E-commerce, sự kiện, vé máy bay; bài hay để hỏi **race condition** |
| **S5** | Rate limiter | ★★☆ | Thuật toán, chính xác khi nhiều instance, fail-open/closed | Hầu hết các JD đều có thể hỏi dạng "thiết kế rate limiter" |
| **S6** | Notification | ★★☆ | Fanout, retry/backoff/DLQ, template version, preference | JD có push/email/SMS; kiểm tra kinh nghiệm vận hành hàng đợi |
| **S7** | Video streaming | ★★★ | Upload trực tiếp, transcode ladder, CDN, chi phí egress | Media/streaming/giáo dục trực tuyến; kiểm tra hiểu biết về CDN & chi phí |
| **S8** | Search engine | ★★★ | Inverted index, CDC→index, reindex, autosuggest | Có tính năng tìm kiếm trong sản phẩm; kiểm tra dữ liệu dẫn xuất |
| **S9** | Ride-hailing | ★★★ | Geo index, matching + fairness, ETA cache, surge pricing | Logistics, giao thông, marketplace |
| **S10** | Payment / ví | ★★★ | Double-entry ledger, idempotency, outbox, đối soát | Fintech, thương mại điện tử — **bài quan trọng nhất về tính đúng** |
| **S11** | Job scheduler | ★★☆ | Leader election, lease + fencing token, at-least-once + idempotent, misfire | Hệ thống có cron nhiều; kiểm tra hiểu biết về lỗi phân tán |
| **S12** | Analytics pipeline | ★★★ | Ingestion bền, windowing, event trễ, backfill, schema evolution | Data-driven product; kiểm tra tư duy về dữ liệu dẫn xuất |
| **S13** | Multi-tenant SaaS | ★★★ | Mức cách ly, noisy neighbor, sharding theo tenant, per-tenant billing | B2B SaaS; kiểm tra khả năng thiết kế cho khách hàng doanh nghiệp |
| **S14** | File upload | ★★☆ | Presigned URL, quarantine→scan, state machine, dedup | Bất kỳ sản phẩm nào có upload; hay bị hỏi về bảo mật |
| **S15** | Recommendation | ★★★ | Candidate generation, feature store, re-rank, exploration, A/B | Có cá nhân hoá / AI; khó nhất — nhiều bạn sẽ bị "chỉ cần dùng mô hình" |

> **Gợi ý luyện tập theo thời gian:** 60 phút → chọn **S3 + S5**. 90 phút → chọn **S4 + S10**. 120 phút → **S4 (20') + S10 (25') + S12 (25') + vòng hỏi ngược (10')**.
> **Chuẩn bị 5 bài bắt buộc nếu bạn chỉ có thời gian hạn chế:** S1, S4, S10, S5, S14 — vì đây là 5 bài phổ biến nhất và cũng là 5 bài dễ bị hỏi "và nếu thêm người dùng thì sao?".

### S17.2 Checklist chấm (rubric tự chấm, tổng 16 điểm)

Chấm theo checklist này **sau mỗi lần luyện**. Ngưỡng chuẩn bị phỏng vấn Middle: **≥ 11/16** và không thiếu bắt buộc ở mục 2 và 3.

| # | Tiêu chí | Điểm | Cụ thể: bạn cần đạt |
|---|---|---|---|
| 1 | **Yêu cầu & giả định** | 2 | Hỏi lại ≥ 3 câu; nêu ≥ 3 giả định rõ ràng (DAU, ratio, độ trễ, retention) và **gọi tên chúng là giả định**; phân biệt được chức năng và phi chức năng |
| 2 | **Tính số** | 2 | Có ít nhất 2 con số **tính ra** (QPS, storage, bandwidth, connection) bằng công thức nêu được; nói rõ giả định đứng sau mỗi con số |
| 3 | **Kiến trúc & luồng dữ liệu** | 3 | Vẽ được 3 tầng edge → service → data; đi trọn **một** luồng request từ đầu đến cuối; phân biệt đường đồng bộ/bất đồng bộ; **chỉ rõ nguồn sự thật** của dữ liệu chính |
| 4 | **Data model** | 2 | 3–5 bảng/quan hệ chính với khóa; biết dữ liệu nào thuộc read path, dữ liệu nào write path; có index/partition cần thiết |
| 5 | **Bottleneck & trade-off** | 3 | Chọn đúng 1–2 điểm nóng; nêu **phương án + lý do + đánh đổi**; nói được **khi nào cách khác sẽ tốt hơn**; tránh kiểu "dùng X vì X phổ biến" |
| 6 | **Failure mode** | 2 | Trả lời được "component này chết thì sao" cho ít nhất 2 thành phần; biết phân biệt lỗi tạm với mất dữ liệu; có câu chuyện về dữ liệu trùng/mất |
| 7 | **Mở rộng tương lai** | 1 | Trả lời "traffic ×10 thì cái nào vỡ trước, làm gì" — bằng một lập luận cụ thể, không phải "em sẽ scale" |
| 8 | **Trả lời khi không biết** | 1 | Có ít nhất 1 chỗ bạn thừa nhận giới hạn nhưng **vẫn lập luận được**; không bịa số liệu hay công nghệ |

**Bảng điểm nhanh theo mức:**

| Mức | Điểm | Mô tả |
|---|---|---|
| Dưới kỳ vọng | < 9 | Vẽ kiến trúc rồi im; không có giả định, không có trade-off, không nói về lỗi |
| Đạt | 9–11 | Có khung đầy đủ; trade-off nói chưa sâu; deep dive hơi chung chung |
| **Khá** | **12–14** | Giả định rõ, số liệu có công thức, phân biệt được read/write path, có failure mode, trade-off sâu |
| Tốt | 15–16 | Như trên + phân biệt được dữ liệu dẫn xuất, biết đánh đổi của chính lựa chọn mình đưa ra, chủ động dẫn dắt |

### S17.3 Checklist trước buổi phỏng vấn (5 phút)

- [ ] **Chọn trước 3 bài** mà mình muốn được hỏi → chuẩn bị sẵn (mỗi bài 15 phút tự trình bày không nhìn giấy)
- [ ] **Thuộc 4 công thức** ở S0.4 và **5 khái niệm** ở S0.3 — đây là phần bị hỏi bất ngờ nhiều nhất
- [ ] Chuẩn bị **1 câu chuyện về sự cố** thật đã xử lý (có số liệu trước/sau) — dùng để minh hoạ "em đã gặp lỗi này ở dự án X"
- [ ] Luyện nói **"con số này là em tự đặt ra"** — thành phản xạ, không phải lưỡng lự
- [ ] Luyện nói **"em chưa làm phần này, nhưng em sẽ suy luận thế này..."** — trả lời trung thực
- [ ] Chuẩn bị 3 câu hỏi ngược lại cho nhà tuyển dụng
- [ ] **Không** cố vẽ hết trước khi hỏi yêu cầu. Trước khi vẽ: hỏi 3 câu, nói 3 giả định, rồi mới bắt đầu.

---

## GHI CHÚ CUỐI — 5 CÂU NÊN THUỘC LÒNG

1. **"Mọi con số trong buổi phỏng vấn là giả định của tôi."** — Nói ra điều này trước khi đưa ra con số đầu tiên. Đó là thứ tách Middle khỏi ứng viên nói dối.
2. **"Tôi chọn X vì A, đánh đổi là B; nếu điều kiện C đổi thì tôi sẽ chọn Y."** — Mọi câu trả lời về công nghệ phải có cả ba vế. Không có đánh đổi = chưa hiểu vấn đề.
3. **"Chỗ này là nguồn sự thật; chỗ kia là dữ liệu dẫn xuất và có thể dựng lại."** — Câu hỏi đầu tiên và cơ bản nhất sau khi vẽ xong.
4. **"Nếu thành phần này chết, hệ thống mất gì, mất bao lâu, và mất dữ liệu nào?"** — Chuyển từ "vẽ đẹp" sang "chạy được" là điểm phân biệt Middle và Senior.
5. **"Tôi chưa làm đúng phần này, nhưng tôi sẽ suy luận thế này..."** — Trung thực + có lập luận luôn thắng im lặng hoặc bịa.

> **Lộ trình gợi ý:** đọc S0 → học S1, S5, S14 (nền tảng, dễ) → S3, S4 (race & oversell) → S10 (ledger — bài khó nhất nhưng giá trị cao nhất) → S12, S13, S15 (bài "cao cấp") → ôn S16 → tự chấm theo S17.2.
</content>

---

# PHẦN 6 — JAVA CORE / CONCURRENCY / SQL / OOP (30 câu rapid-fire)

> Kiểu câu này: hỏi nhanh, trả lời nhanh, nhưng **điểm ở chỗ nào cái gì phải nói ra**. Nếu trả lời sai 1 ý cốt lõi là mất điểm.

## J1. Java Core

**J1.** `equals` và `hashCode` phải tuân theo quy tắc nào? Vi phạm thì sao?
→ **Đáp án:** **Contract**: `a.equals(b) == true` ⟹ `a.hashCode() == b.hashCode()` (và ngược lại **không** bắt buộc — nhưng **phải** consistent: cùng object → cùng hash code). Vi phạm → đưa vào `HashMap`/`HashSet` sẽ **tìm không ra** (rơi vào bucket khác) → trùng lặp logic.

**J2.** `HashMap` vỡ cây (treeify) khi nào?
→ **Đáp án:** Khi một bucket có **≥ 8** node **và** table length **≥ 64** → chuyển bucket đó thành **cây đỏ-đen** (O(log n) thay vì O(n)). Điều kiện ≥ 64 nhằm tránh treeify oan khi table nhỏ (lúc đó resize sẽ xử lý tốt hơn).

**J3.** `HashMap` cho phép `null` không? `ConcurrentHashMap` thì?
→ **Đáp án:** `HashMap` **cho phép 1 null key** (null được hash = 0). `ConcurrentHashMap` **cấm null** (vì `get()` trả null để báo "không có" → mơ hồ với "giá trị là null"; và điều kiện "key không null" giúp tránh NPE khi compute).

**J4.** `String` là final, `StringBuilder` khác `StringBuffer` thế nào?
→ **Đáp án:** `String` **immutable** → an toàn chia sẻ giữa thread. `StringBuilder` **mutable, không đồng bộ** → nhanh hơn, dùng 1 thread. `StringBuffer` **mutable + synchronized** → chậm hơn, cho thread nhiều. Ngoài ra: `String + "x"` trong vòng lặp → tạo N string tạm; dùng `StringBuilder`.

**J5.** `new String("abc") == "abc"`?
→ **Đáp án:** **Không** (khác tham chiếu) vì `new` luôn tạo object mới. `equals()` mới so **giá trị**. (String literal được **intern** trong string pool; `intern()` đưa về pool.) Lưu ý: `+` với biến **compile-time constant** được gộp lúc compile → có thể ra cùng tham chiếu.

**J6.** `Arrays.asList(...)` khác `List.of(...)` thế nào?
→ **Đáp án:** `Arrays.asList` → **fixed-size** (không thêm/xoá) nhưng **set được**, và **cho phép null**. `List.of(...)` → **immutable** (không set, **không cho null** → NPE), và **không** cho `null` element.

**J7.** `record` và `sealed` giải quyết vấn đề gì?
→ **Đáp án:** `record` = **data carrier** tự sinh `equals/hashCode/toString/accessor`, fields **final**, không thừa kế được (final class). `sealed` = **đóng** tập kế thừa → cho phép **pattern matching switch** exhaustive → compiler kiểm tra đủ case → không cần `default`. → Giảm lỗi "thêm case mới mà quên xử lý".

**J8.** `Optional` — khi nào dùng, khi nào không?
→ **Đáp án:** Dùng làm **kiểu trả về** để nói "có thể không có giá trị" (tránh trả null). **Không** dùng làm **field** hay **tham số** (Optional được thiết kế cho return). **Không** dùng `Optional.get()` mà không `isPresent()` → dùng `orElse`/`orElseGet`/`map`.

**J9.** `try-with-resources` xử lý gì?
→ **Đáp án:** **Tự đóng** resource theo **thứ tự ngược** khi thoát khối (kể cả khi **throw**), và **hỗ trợ suppressed exception** (giữ lại exception gốc + các exception khi close). `AutoCloseable` (nới rộng `Closeable`).

**J10.** `finally` và `return` trong `try` — cái nào thắng?
→ **Đáp án:** `return` trong `try` → `finally` **vẫn chạy**, và nếu `finally` có `return` thì **nó ghi đè** giá trị return của `try` (và nuốt mất exception đang ném). → **Không bao giờ `return` trong `finally`** (trừ khi cố ý).

**J11.** `BigDecimal` so sánh thế nào cho đúng? Vì sao `equals` của nó khác `==`?
→ **Đáp án:** `equals()` so sánh **cả scale** → `1.0` khác `1.00` (dùng `compareTo` cho so sánh giá trị). `double` **không** biểu diễn chính xác 0.1 → **tiền phải dùng `BigDecimal`** (dùng `BigDecimal.valueOf(double)` hoặc `new BigDecimal(String)`, **không** `new BigDecimal(double)`).

**J12.** `String.split` có điểm gì dễ sai?
→ **Đáp án:** (1) Với regex → `"a,b".split(",")` OK nhưng `"a.b".split(".")` → sai (`.` là regex khớp mọi thứ → mảng rỗng). (2) `split` bỏ **trailing empty strings** → `"a,b,,".split(",")` → `["a","b"]` → dùng `split(",", -1)` để giữ. (3) `split` có **overload giới hạn số phần tử**.

## J2. Concurrency

**J13.** `volatile` đảm bảo điều gì, không đảm bảo điều gì?
→ **Đáp án:** Đảm bảo **visibility** (giá trị mới nhất luôn thấy được) + **ordering** (chặn reorder). **Không** đảm bảo **atomicity** → `count++` vẫn race. → Dùng `AtomicInteger` cho atomicity.

**J14.** `synchronized` và `ReentrantLock` khác nhau?
→ **Đáp án:** `synchronized` = **cú pháp gọn**, tự release, **reentrant**, không timeout, không interrupt. `ReentrantLock` = **linh hoạt hơn**: `tryLock(timeout)`, `lockInterruptibly()`, nhiều điều kiện (`new Condition()` → mỗi condition một `waitSet` riêng thay vì `wait()` chung), `tryLock()` không chặn. **Đánh đổi:** `synchronized` **tốt hơn** khi không cần tính năng thêm (JVM có thể **lock coarsening / bias**).

**J15.** ABA vấn đề là gì?
→ **Đáp án:** Biến thay đổi A→B→A; CAS so sánh giá trị hiện tại với A → thấy khớp → swap, **nhưng** giữa 2 lần đọc đã có thay đổi → mất tính đúng. Fix: `AtomicStampedReference` (thêm version stamp), hoặc dùng `LongAdder`/`StampedLock`.

**J16.** `ThreadLocal` gây rò rỉ bộ nhớ ở đâu?
→ **Đáp án:** Giá trị gắn vào **ThreadLocalMap của Thread** → nếu Thread sống lâu (thread pool!) → entry **không bao giờ được GC** → rò rỉ. Fix: `remove()` trong `finally` (bắt buộc với thread pool), hoặc dùng khi `transmittableThreadLocal` nếu cần truyền context qua thread pool.

**J17.** `ThreadLocal` truyền context (traceId) qua thread pool được không?
→ **Đáp án:** **Không** — thread pool tái sử dụng thread → `ThreadLocal` của task trước có thể **rò** sang task sau, và task mới **không** thấy context của task cha. Fix: `InheritableThreadLocal` (chỉ kế thừa khi **tạo** thread mới — thread pool tạo sẵn nên không có tác dụng), hoặc `TransmittableThreadLocal` (Alibaba), hoặc **truyền tường minh**.

**J18.** Vì sao `Executors.newFixedThreadPool` bị cảnh báo?
→ **Đáp án:** Vì dùng **unbounded queue** → khi task đến nhanh hơn xử lý → **queue phình vô hạn** → **OOM** thay vì áp lực ngược (backpressure). Fix: `new ThreadPoolExecutor` với `bounded queue` + `CallerRunsPolicy`/`AbortPolicy`, hoặc dùng `newFixedThreadPool` **chỉ** khi chắc chắn không bao giờ vượt.

**J19.** Công thức sizing thread pool?
→ **Đáp án:** cho **CPU-bound**: `N + 1` (N = số core). cho **IO-bound**: `N * (1 + W/C)` (W = thời gian chờ, C = thời gian CPU) — nhưng **đo thực tế** bằng metrics (p95 latency, queue depth, CPU utilization) là cách duy nhất đáng tin. → Đừng "magic number".

**J20.** `CompletableFuture` khác `Future` ở chỗ nào?
→ **Đáp án:** `Future.get()` **block**; `CompletableFuture` có `thenApply`/`thenCompose`/`thenCombine`/`allOf`/`anyOf` → **composition không block**. `thenCompose` = **map** (1→1), `thenApply` = map giá trị, `thenCombine` = join 2 future độc lập. Nhớ: `exceptionally` (chỉ exception), `handle` (cả success lẫn exception), `whenComplete` (quan sát).

**J21.** `ThreadPoolExecutor` cần xử lý shutdown thế nào cho đúng?
→ **Đáp án:** `shutdown()` (không nhận task mới, **đợi** task đang chạy xong) rồi `awaitTermination(timeout)`; nếu hết time → `shutdownNow()` (interrupt) → task chạy dài **phải** xử lý `InterruptedException` và **dọn dẹp** (đây là lý do `stop()` bị deprecated — nó **drop** task đang chạy và **không** chờ → mất dữ liệu).

**J22.** Virtual thread (Java 21) khác platform thread ở chỗ nào?
→ **Đáp án:** Virtual thread là **user-mode thread** nhẹ, được **scheduler mount** lên carrier thread (FIFO) → tạo hàng triệu thread rẻ. **Không** tối ưu **CPU-bound** (vẫn giới hạn bởi số core). Với **IO-bound** → tăng throughput lớn. **Không** dùng `synchronized` xuyên suốt (có pinning issue với `Thread.sleep`/`synchronized` trong Java 21 → đã cải thiện ở 24 với JEP 491) → ưu tiên `ReentrantLock` cho đường nóng.

## J3. SQL / DB

**J23.** `EXPLAIN` — đọc plan như thế nào, dấu hiệu plan xấu?
→ **Đáp án:** (PostgreSQL) `EXPLAIN (ANALYZE, BUFFERS)`. Dấu hiệu xấu: **`Seq Scan` trên bảng lớn** có filter, **`Rows Removed by Filter` lớn**, **nested loop** với estimated rows lệch xa actual rows (sai estimate → index không dùng được), sort `external merge Disk` (tràn bộ nhớ).

**J24.** Composite index: thứ tự cột quyết định điều gì?
→ **Đáp án:** **Leftmost prefix**: index `(a, b, c)` phục vụ được query lọc `a`, `a+b`, `a+b+c`, và `ORDER BY a, b`. **Không** phục vụ được `b` hay `c` đứng độc lập. → Đặt cột **lọc thường xuyên + độ chọn lọc cao** trước; cột chỉ dùng để `ORDER BY`/`SELECT` đặt sau (trừ khi hỗ trợ covering index).

**J25.** Khi nào index không được dùng dù có?
→ **Đáp án:** (1) cột đang bị **hàm bao quanh**: `WHERE DATE(created_at) = ...` → dùng **functional index** hoặc viết lại thành range. (2) **implicit type conversion**: cột `VARCHAR` so với số → index không dùng (ép kiểu cột). (3) **`LIKE '%abc'`** (wildcard đầu). (4) **OR** giữa cột có index và cột không → thường thành full scan. (5) **Thống kê lệch** (estimate sai) → planner chọn sai → `ANALYZE` / tăng độ chính xác statistics. (6) Dữ liệu phân bố **lệch** (skew).

**J26.** `READ COMMITTED` vs `REPEATABLE READ` vs `SERIALIZABLE` — khác nhau gì?
→ **Đáp án:** (PostgreSQL) `READ COMMITTED`: mỗi **statement** thấy snapshot mới → trong 1 transaction có thể thấy dữ liệu đã bị commit giữa chừng → **non-repeatable read**. `REPEATABLE READ`: cả transaction thấy **1 snapshot** → chống non-repeatable, **nhưng vẫn cho phép write skew** (2 tx đọc cùng dữ liệu rồi ghi theo hướng ngược nhau → cả 2 commit → vi phạm constraint). `SERIALIZABLE`: dùng SSI → phát hiện write skew → **abort** 1 tx → phải **retry**.

**J27.** Deadlock trong DB — phát hiện và xử lý?
→ **Đáp án:** PostgreSQL có `deadlock_timeout` (mặc định 1s) → phát hiện cycle trong wait-for graph → **abort** 1 transaction với lỗi `40P01 deadlock_detected`. Ứng dụng phải **retry** (backoff + jitter) — đây là **hành vi bình thường**, không phải bug. → Giảm deadlock: giữ transaction **ngắn**, **thống nhất thứ tự khoá** theo id, index đúng để tránh lock nhiều dòng.

## J4. OOP / Design

**J28.** Strategy vs State — khi nào dùng cái nào?
→ **Đáp án:** **Strategy**: thay đổi **hành vi theo yêu cầu/tham số** (cổng thanh toán, thuế theo loại) → thuật toán **độc lập** với object, chuyển ở runtime. **State**: object **đổi trạng thái nội tại** → hành vi **phụ thuộc trạng thái hiện tại** (đơn hàng: PENDING → PAID → SHIPPED); các state khác nhau **lồng nhau** → tránh `switch` lớn và vi phạm OCP.

**J29.** "Code tự vi phạm OCP khi thêm loại mới" — ví dụ và cách sửa?
→ **Đáp án:** `if (type.equals("MOMO")) … else if (type.equals("ZALOPAY"))` → mỗi loại mới thêm 1 nhánh → sửa code cũ. Cách sửa: **Strategy + Factory** (đúng bài OB1 của bạn) → `PaymentGateway` interface, `MomoGateway`/`ZaloPayGateway` implement, `PaymentGatewayFactory` tạo theo type → thêm `VNPayGateway` **không sửa** code cũ.

**J30.** Khi nào **không** nên dùng design pattern?
→ **Đáp án:** Khi **chưa biết** biến thể thật sự sẽ có (YAGNI), khi pattern **làm code khó đọc hơn** (over-engineering), khi vấn đề đơn giản đến mức abstraction thêm chỉ tăng chi phí. → Pattern có giá: mỗi lớp/interface là **một tầng gián tiếp** → khó debug, khó trace, tăng thời gian boot. Quy tắc: **thêm abstraction khi đã có thực tế đòi hỏi**, không phải khi "có thể sẽ cần".

---

---

# PHẦN 7 — OBSERVABILITY, CI/CD, SECURITY (18 câu)

## OB1. Metrics & monitoring

**OB1.** 4 loại metric Prometheus và khi nào dùng?
→ **Đáp án:** **Counter** (đếm, chỉ tăng: số request, số lỗi) · **Gauge** (giá trị tức thời: số connection, queue depth, RAM) · **Histogram** (phân phối, có bucket: latency — dùng để tính **percentile** chính xác) · **Summary** (phân phối, có quantile client-side, **không merge được** giữa các instance → ít dùng hơn). → Với latency, **Histogram** là lựa chọn mặc định.

**OB2.** "Cardinality" là gì và tại sao chết người?
→ **Đáp án:** Số **tổ hợp giá trị của label**. Metric `http_requests_total{url="/user/123"}` với id động → cardinality **vô hạn** → Prometheus **phình bộ nhớ** → chết. → Quy tắc: **không đưa giá trị không giới hạn vào label** (user_id, order_id, path động). Dùng `histogram` + label tĩnh.

**OB3.** Phương pháp RED và USE dùng khi nào?
→ **Đáp án:** **RED** (Rate, Errors, Duration) cho **service** — đo 3 thứ của 1 dịch vụ. **USE** (Utilization, Saturation, Errors) cho **tài nguyên** (CPU, RAM, disk, connection pool). → Khi service chậm: dùng RED để xác định "chậm ở đâu", rồi USE để xác định "tài nguyên nào bị bão".

**OB4.** Alert nên dựa trên lỗi hay trên nguyên nhân?
→ **Đáp án:** **Symptom-based** ("tỉ lệ lỗi 5xx > 1% trong 5 phút") — bám sát trải nghiệm người dùng, ít báo động giả. **Cause-based** ("CPU > 90%") — thường **báo động giả** và không phản ánh tác động. → Ngoại lệ: capacity planning ("disk còn < 20%") thì alert theo nguyên nhân/ngưỡng là hợp lý.

**OB5.** Alert fatigue và burn rate là gì?
→ **Đáp án:** Quá nhiều alert → team bỏ qua → mất cảnh giác. **Burn rate** = tốc độ **tiêu thụ** error budget. Alert theo **burn rate** (multi-window, multi-burn-rate) → **cảnh báo sớm khi sắp hết budget** (page) + **cảnh báo chậm** khi đã lệch (ticket). Mục tiêu: **giảm 90% alert** mà vẫn bắt được sự cố thật.

## OB2. Tracing & logging

**OB6.** Trace, span, trace-id là gì?
→ **Đáp án:** **Trace** = 1 thao tác logic xuyên nhiều service. **Span** = 1 đơn vị công việc trong trace (có start/end, attributes, parent). `trace-id` = định danh trace, `span-id` = định danh span, **propagate** qua HTTP header (`traceparent` W3C) và qua message header của Kafka. → Cho phép **truy vết** một request đi qua 5 service.

**OB7.** Metrics, log, trace — khác nhau và khi nào dùng?
→ **Đáp án:** **Metrics** = số tổng hợp, rẻ, giữ lâu → *có gì đang xảy ra*. **Logs** = chi tiết sự kiện, đắt, giữ ngắn → *chi tiết cụ thể*. **Trace** = quan hệ cha-con giữa các lời gọi → *đi qua đâu, ở đâu chậm*. → Dùng **cả 3**, gắn bằng `trace-id` để **correlate**.

**OB8.** Log nên ghi gì?
→ **Đáp án:** **Cấu trúc** (JSON) để query được; **luôn** kèm `traceId`, `userId`/`requestId`, timestamp, level. **Không** ghi PII/secret/token. **Không** dùng `System.out.println` trong prod → dùng SLF4J. → Với high throughput: **async appender** để không block request.

**OB9.** `MDC` (Mapped Diagnostic Context) dùng để làm gì?
→ **Đáp án:** Gắn key-value context (`traceId`, `requestId`) vào **ThreadLocal** → mọi log của request đó tự động có context. **Nhớ `MDC.clear()`** trong `finally` — nếu không, với thread pool → **rò rỉ sang request sau**.

## OB3. CI/CD

**OB10.** Pipeline CI chuẩn gồm những stage nào, cái nào chậm nhất?
→ **Đáp án:** Build → **Unit test** → **Integration test** → **Static analysis** (SonarQube/SpotBugs) → **SAST** (CodeQL/Semgrep) → **Dependency scan** (Trivy/Snyk) → **Build image** → push registry → **deploy**. → Tối ưu: chạy **song song** các bước độc lập, cache dependency, **fail fast** (fail sớm ở bước rẻ).

**OB11.** Cache dependency trong CI thế nào, rủi ro gì?
→ **Đáp án:** Cache `~/.m2`, `~/.gradle`, `node_modules` theo **hash của file lock** (`pom.xml`, `package-lock.json`). Rủi ro: **cache bị đầu độc** (poisoned cache) → luôn **fallback về download** khi cache miss/corrupt; và cache **giữa branch** → có thể dùng nhầm artifact.

**OB12.** Canary vs blue/green vs rolling?
→ **Đáp án:** **Blue/green**: 2 môi trường, chuyển traffic bằng **switch** → rollback cực nhanh nhưng **gấp đôi** tài nguyên + không giảm rủi ro DB migration. **Canary**: một phần traffic (1%, 10%…) cho bản mới → phát hiện lỗi sớm, cần **metric so sánh** và **phân tích log**. **Rolling**: thay dần từng instance → tiết kiệm tài nguyên nhưng **trộn 2 phiên bản** → app phải **tương thích ngược** (schema migration phải **expand-contract**).

## OB4. Security

**OB13.** Secret trong CI/CD lưu thế nào?
→ **Đáp án:** **Không** hardcode trong repo, **không** trong image layer, **không** trong log. Dùng **secret manager** (GitHub Actions Secrets, Vault, AWS Secrets Manager) → **mount dạng file** (K8s Secret volume) thay vì **env var** (env var thấy được trong `/proc`, và đọc bằng `printenv` của process khác). → **rotate** định kỳ.

**OB14.** Secret trong K8s có an toàn không?
→ **Đáp án:** Secret mặc định chỉ **base64** — **KHÔNG phải mã hoá**. Bảo vệ bằng **RBAC** (chỉ service account cần đọc), **encryption at rest** (`EncryptionConfiguration` với KMS), và **external secret operator** để lấy từ Vault. → `kubectl get secret` vẫn hiện base64 cho người có quyền.

**OB15.** SQL Injection — phòng chống bằng gì?
→ **Đáp án:** **Parameterized query / PreparedStatement** (giá trị bind, không nối chuỗi). Tuyệt đối không nối chuỗi SQL. Ngoài ra: **escape đúng cách** chỉ là biện pháp tạm; dùng **ORM** không tự động an toàn nếu dùng raw query/HQL nối chuỗi. → Đây là lỗ hổng số 1 trong OWASP.

**OB16.** IDOR là gì và phòng chống thế nào?
→ **Đáp án:** **Insecure Direct Object Reference** — đổi id trong URL (`/order/123` → `/order/124`) và thấy dữ liệu người khác. Phòng chống: **luôn authorize theo chủ sở hữu trong truy vấn** (`WHERE id = ? AND owner_id = ?`) — **không** kiểm tra quyền *sau khi* đã lấy dữ liệu. → OWASP #1 năm 2021.

**OB17.** SSRF là gì?
→ **Đáp án:** Server bị lừa gọi tới URL nội bộ (metadata endpoint `169.254.169.254`, service nội bộ) qua input của user. Phòng chống: **allowlist** host, chặn private IP range, **không** theo redirect tùy ý, egress policy ở network layer.

**OB18.** DORA metrics — 4 chỉ số, ý nghĩa?
→ **Đáp án:** **Deployment Frequency** (tần suất deploy) · **Lead Time for Changes** (code → production) · **Change Failure Rate** (% deploy gây sự cố) · **Time to Restore** (bao lâu khôi phục). → Đây là thước đo **sức khỏe delivery**, không phải của code.

---

---

# PHẦN 8 — 3 KỊCH BẢN MOCK 2 GIỜ

> Dùng để luyện cùng người hoặc tự quay. Mỗi kịch bản có mốc thời gian và gợi ý đáp án (không phải lời giải duy nhất).

## M1. "Hệ thống đặt vé sự kiện" — 2 giờ

```text
00:00–00:05   Chào hỏi, "bạn đã làm gì ở project gần nhất?"
00:05–00:20   Vòng 1 — Java core & concurrency (6 câu)
00:20–00:45   Vòng 2 — CODE TAY: cache + counter an toàn (1 bài, có starter code)
00:45–01:10   Vòng 3 — SQL & index (5 câu + 1 câu về slow query)
01:10–01:35   Vòng 4 — Kafka & Redis trong bài toán flash sale (6 câu)
01:35–02:00   Vòng 5 — System design: thiết kế hệ thống chống oversell + hỏi ngược
```

**Câu hỏi vòng 1 (Java core & concurrency):** J1, J13, J16, J21, J6, J11.
**Câu hỏi vòng 3 (SQL):** J23, J24, J25, J26, J27.
**Câu hỏi vòng 4:** KA19, KA10, KA17, KA22, RD15, RD16.

**Bài code tay (Vòng 2):** Cho 1 `InventoryService` với `reserve(productId, qty)` chạy đồng thời 10 thread × 100 lần trên tồn kho 50. Ứng viên phải phát hiện **race condition** và sửa bằng `synchronized`/`AtomicInteger`/`CAS`. **Tiêu chí:** phát hiện đúng → sửa đúng → **giải thích vì sao `volatile` không đủ** → nói được hậu quả nếu dùng sai.

**Gợi ý đáp án vòng 5 (system design):** điểm là **quy trình** chứ không phải bản vẽ đẹp. Đáp án tốt phải nêu: giới hạn tồn kho ở DB (không ở Redis) là nguồn sự thật; Redis chỉ để **chặn sớm**; giữ chỗ có **timeout**; thanh toán là bước **không thể rollback** → dùng **outbox + saga**; hàng đợi Kafka để **giảm tải burst**; idempotency key để chống double-submit.

## M2. "Senior — sự cố production" — 2 giờ

```text
00:00–00:05   Intro
00:05–00:25   Vòng 1 — K8s & Docker (8 câu, trọng tâm troubleshooting)
00:25–01:05   Vòng 2 — CODE TAY: xử lý lỗi trong luồng đặt hàng (bài KF/RED)
01:05–01:30   Vòng 3 — Observability & sự cố (5 câu)
01:30–01:55   Vòng 4 — System design: hệ thống notification (1 bài)
01:55–02:00   Hỏi ngược
```

**Câu hỏi vòng 1:** K45–K50 (troubleshooting), D7 (Docker debug), KA13, KA18.
**Câu hỏi vòng 3:** OB1, OB2, OB3, OB4, OB8, RD20.

**Bài code tay (Vòng 2):** Một consumer Kafka xử lý đơn hàng, giờ **consumer bị lag tăng vọt lúc 12h**. Ứng viên phải: (a) liệt kê các nguyên nhân theo thứ tự kiểm tra, (b) viết câu lệnh kiểm tra cụ thể, (c) đề xuất cách **giảm thiểu lâu dài**. **Tiêu chí:** có **thứ tự** (không phải mớ câu trả lời), phân biệt được "phía nhận chậm" với "Kafka chậm", và nhắc tới **lag theo partition** để phân biệt hot key.

## M3. "Full-stack round" — 2 giờ

```text
00:00–00:05   Intro
00:05–00:20   Vòng 1 — OOP & design (5 câu)
00:20–01:00   Vòng 2 — CODE TAY: refactor code smell + viết test (bài OB12)
01:00–01:20   Vòng 3 — SQL & DB (5 câu)
01:20–01:50   Vòng 4 — System design: multi-tenant SaaS (1 bài + 4 câu hóa)
01:50–02:00   Hỏi ngược
```

**Câu hỏi vòng 1:** J29, J28, J30, OB1, OB2 (bài OOP của file 05).
**Câu hỏi vòng 3:** J23–J27.
**Câu hỏi vòng 4:** KA21, KA28, KA30, RD13.

**Điểm cần chấm ở M3:** ứng viên giỏi **nói thành tiếng trong lúc code** ("mình sẽ đặt interface ở đây vì…", "mình sẽ test trường hợp này trước…"). Đây là tín hiệu quan trọng hơn việc code hoàn hảo.

---

---

# PHẦN 9 — CHEAT SHEET & TRA CỨU NHANH

## 9.1 Bảng "triệu chứng → nguyên nhân → kiểm tra → sửa" (hạ tầng)

| Triệu chứng | Nguyên nhân thường gặp | Kiểm tra | Sửa |
|---|---|---|---|
| Pod `Pending` | Không đủ tài nguyên node / taint / PVC chưa bind / imagePullSecret | `kubectl describe pod` → **Events** | Tăng quota, thêm toleration, kiểm tra StorageClass |
| `CrashLoopBackOff` | Lỗi trong app, liveness fail, OOM | `kubectl logs --previous` | Sửa lỗi app; tăng `memory` limit; sửa liveness |
| `OOMKilled` | Vượt memory limit | `describe` → `lastState.terminated.reason` | Tăng limit / sửa rò rỉ bộ nhớ / giảm `-Xmx` cho heap |
| `ImagePullBackOff` | Sai tag / private image / thiếu pull secret | `describe` → message | Sửa tag, thêm `imagePullSecrets` |
| `CreateContainerConfigError` | Secret/ConfigMap không tồn tại | `describe` | Tạo secret hoặc sửa tên |
| Service không route | Selector không khớp label / pod chưa ready / sai `targetPort` | `kubectl get endpointslice` | Sửa selector / `targetPort`; kiểm tra readiness |
| Request chậm nhưng CPU thấp | DNS chậm / conntrack đầy / lock contention | `conntrack -S`, đo DNS | Tăng `nf_conntrack_max`; dùng eBPF/Cilium; cache DNS |
| Kafka lag tăng | Consumer chậm / hot partition / rebalance lặp / downstream chậm | `kafka-consumer-groups.sh --describe` | Tăng consumer (≤ số partition); tách partition nóng; giảm `max.poll.records` |
| Redis latency spike | Lệnh nặng (`KEYS`, `HGETALL` big) / fork / AOF rewrite / swap | `SLOWLOG GET`, `LATENCY DOCTOR`, `INFO memory` | `UNLINK`, `SCAN`, `lazyfree-*`, `maxmemory` |
| Redis OOM | Dữ liệu vượt `maxmemory`, policy `noeviction` | `INFO memory` | Tăng `maxmemory`, đặt eviction policy, `OBJECT ENCODING` |
| Response tăng sau deploy | Phiên bản mới có N+1 / memory leak / connection pool cạn | So sánh metric 2 phiên bản | Rollback; thêm APM |

## 9.2 Mười lệnh phải thuộc lòng

```bash
# --- K8s ---
kubectl describe pod <pod>          # Events là nơi chứa lý do thật
kubectl logs <pod> --previous        # log của container BỊ CRASH (mấu chốt)
kubectl get endpointslice            # Service có thực sự có endpoint không
kubectl top pod                     # tài nguyên thực tế
kubectl rollout undo deployment/<d>  # rollback

# --- Kafka ---
kafka-consumer-groups.sh --bootstrap-server $B --describe --group <g>   # lag từng partition
kafka-topics.sh --bootstrap-server $B --describe --topic <t> --under-replicated-partitions
kafka-configs.sh --bootstrap-server $B --describe --entity-type topics --entity-name <t>

# --- Redis ---
redis-cli --bigkeys                 # tìm key lớn
redis-cli INFO commandstats         # tìm command chậm (usec_per_call)
redis-cli SLOWLOG GET               # lệnh chậm + stack trace
redis-cli CLUSTER KEYSLOT <key>     # key thuộc slot nào
```

## 9.3 Sáu câu hỏi bẫy — đáp án một dòng

| Câu hỏi | Đáp án một dòng |
|---|---|
| `acks=all` khác `acks=1` thế nào? | `all` = chờ **ISR**; `1` = chỉ leader → mất data khi leader chết |
| K8s = Docker? | Không, K8s là orchestrator; Docker chỉ là một runtime |
| Redis single-thread sao nhanh? | Lệnh O(1) trong RAM — đổi lại 1 lệnh nặng chặn tất cả |
| Kafka có trùng message? | Chỉ ở tầng broker; consumer vẫn at-least-once |
| Cache lúc nào nhất quán tuyệt đối với DB? | Không bao giờ với cache-aside — chỉ có "cửa sổ stale" |
| Thêm index có luôn tốt? | Không — index là chi phí ghi + bộ nhớ; chỉ thêm theo query thật |

## 9.4 Bốn câu nên chuẩn bị trước khi vào phòng

1. **"Kể lại một sự cố production bạn đã xử lý"** — dùng cấu trúc: triệu chứng → cách phát hiện → nguyên nhân gốc → cách sửa → **cách phòng tái diễn**. Câu này thường quyết định kết quả cuối.
2. **"Bạn tự học gì gần đây?"** — nêu 1 thứ cụ thể, nói rõ bạn **hiểu** gì và **chưa hiểu** gì.
3. **"Mức lương mong muốn?"** — chuẩn bị sẵn, không phải lúc bị hỏi.
4. **"Bạn có câu hỏi gì cho chúng tôi?"** — luôn chuẩn bị **2 câu cụ thể** về hệ thống/đội ngũ (không hỏi lương ở đây).

## 9.5 Ghi chú cuối

> Bank câu hỏi này **không thay thế** việc hiểu bản chất. Nếu bạn chỉ học thuộc 200 câu này mà không hiểu cơ chế bên trong, nhà tuyển dụng sẽ hỏi **1 câu follow-up** và bạn sẽ sụp.
>
> Trình tự đúng là: **đọc `10-redis-deep-dive.md` + `11-kafka-deep-dive.md` + 3 file Docker/K8s/System Design → dùng bank này để tự kiểm tra → code tay trong `answers/` → mock 2 giờ.**
