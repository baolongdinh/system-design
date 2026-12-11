# Giải thích từng slide — Deck 1: Độ trễ trong game online

Tài liệu này để **hiểu sâu** từng slide: slide đang cho thấy gì, vì sao nó đứng ở vị trí đó, khái niệm
bên dưới, và câu hỏi khán giả hay hỏi. Lời nói nguyên văn nằm ở `kich-ban-trinh-bay.md`.

Giả định xuyên suốt deck: tick 64 Hz (15,6 ms), snapshot 20/s (50 ms), 60 FPS (16,7 ms), RTT 40 ms
(20 ms mỗi chiều). Mọi tổng ms là **ước tính minh họa** ("est."), không phải số đo.

Mạch của cả buổi: **một phát bắn → bốn mục tiêu → bốn kỹ thuật → thanh ngân sách ms → ba đòn bẩy cắt ms.**

---

## Slide 1 — Two players, one moment, three machines

**Trên slide:** An đang ngắm, Bình chạy qua khoảng trống, server ở Singapore, mỗi đường 20 ms. Vòng sáng quanh "this shot".

**Hiểu đúng:** Không có "một thế giới" duy nhất. Thông tin mất thời gian để đi, nên ở cùng một thời điểm,
máy An, máy Bình và server mỗi bên giữ một bản khác nhau của trận đấu. Netcode không xóa được độ trễ; nó
quyết định **ai thấy gì, lúc nào, và ai được tin**.

**Vì sao mở bằng cảnh này:** Mọi slide sau đều quay về đúng phát bắn này. Khán giả có một câu chuyện để bám, thay vì một danh sách kỹ thuật.

**Điểm phải nói được:** "Cuối buổi mình trả lời: phát bắn này tốn bao nhiêu ms, tốn ở đâu, cắt được đoạn nào."

---

## Slide 2 — Five words

**Trên slide:** Authoritative server, RTT, Tick, Snapshot, Frame — gắn thẳng lên cảnh slide 1.

**Hiểu đúng từng từ:**
- **Authoritative server**: server là trọng tài. Client chỉ đề nghị, server quyết.
- **RTT**: đi + về. 40 ms RTT = 20 ms mỗi chiều. Đây là giả định (tuyến tốt VN → SG), không phải số đo.
- **Tick**: server không xử lý liên tục, mà theo nhịp. 64 tick/s → mỗi 15,6 ms server tính lại thế giới một lần. Input đến giữa hai tick phải **chờ** tick kế tiếp.
- **Snapshot**: server gửi trạng thái về client theo nhịp riêng, có thể chậm hơn tick (20/s cổ điển của Source).
- **Frame**: client vẽ theo nhịp FPS. Thứ gì có sẵn giữa hai frame phải **chờ** frame kế tiếp mới lên màn hình.

**Ý ngầm quan trọng:** ba từ cuối đều là **nhịp** (tick, snapshot, frame). Mỗi nhịp sinh ra một khoản **chờ**,
trung bình bằng nửa chu kỳ. Đây là hạt giống của thanh ngân sách ở slide 14.

---

## Slide 3 — Four goals

**Trên slide:** Instant · Smooth · Fair · Cheat-proof, và một bảng scorecard nhỏ.

**Hiểu đúng:**
- **Instant**: bấm là nhân vật mình phản hồi ngay.
- **Smooth**: người khác trên màn hình mình chuyển động mượt.
- **Fair**: ngắm trúng thì trúng.
- **Cheat-proof**: client không tự khai được kết quả.

Mỗi mục tiêu được viết thành điều **người chơi thấy được**, để chấm điểm thiết kế mà không cãi định nghĩa.

**Xung đột cốt lõi:** Instant kéo về phía "tin client", Cheat-proof kéo về phía "server quyết hết". Phần 2
của deck là đi tìm cách thắng cả bốn.

---

## Slide 4 — Shooters are the least forgiving genre

**Trên slide:** Trục thể loại theo độ nhạy độ trễ; FPS ở đầu nhạy nhất (~100 ms).

**Hiểu đúng:** Claypool & Claypool phân loại theo hai thứ: hành động cần chính xác cỡ nào và deadline gắt
cỡ nào. Bắn súng góc nhìn thứ nhất vừa cần chính xác vừa deadline ngắn → nhạy nhất. RTS ra lệnh cho đơn vị,
chậm vài trăm ms vẫn chơi được.

**Vì sao chọn bắn súng làm ví dụ:** giải được thể loại khắt khe nhất thì các thể loại khác dễ hơn. Slide 23 quay lại trục này.

**Cẩn thận:** "~100 ms" là từ tổng hợp thứ cấp → nói "cỡ". Riot: 10–20 ms đã đổi kết quả đấu súng.

---

## Slide 5 — Dumb client

**Trên slide:** 5 bước: bấm W → gửi → chờ tick → server trả x=11 → vẽ.

**Hiểu đúng:** Đây là mô hình request/response kiểu web. Đúng tuyệt đối (server quyết), nhưng mỗi phím
phải đi hết vòng: chờ frame để gửi + 20 ms lên + chờ tick + 20 ms về + chờ frame để vẽ ≈ 40–72 ms (est.).

**Scorecard:** Cheat-proof xanh, Instant đỏ. Smooth/Fair để trống vì chưa có người chơi thứ hai.

**Hỏi hay gặp:** "40 ms thì có gì đâu?" → Mỗi phím, mọi lúc, cộng dồn với các khoản khác; và slide 4 nói 10–20 ms đã đổi kết quả.

---

## Slide 6 — Trust the client

**Trên slide:** Client tự quyết "trúng", server chỉ chuyển tiếp; client bị sửa gửi cùng một thông điệp.

**Hiểu đúng:** Khi client gửi **kết quả**, server không có cách kiểm chứng — gói tin từ client thật và client
bị sửa giống hệt nhau. Instant và Fair xanh, nhưng Cheat-proof đỏ.

**Bài học:** Slide 5 và 6 đỏ ở hai chỗ khác nhau → đó là ranh giới trade-off. Cần một thiết kế thứ ba.

---

## Slide 7 — Client-side prediction

**Trên slide:** An bấm W, client tự tính x=11 ngay; input #1 lên server; server tính ra x=11; khớp.

**Hiểu đúng:** Câu then chốt: **gửi input, không gửi kết quả.** Client chạy cùng luật di chuyển như server
để *đoán trước* kết quả cho chính mình → hiện ngay (0 ms chờ mạng). Server vẫn tự tính lại từ input → vẫn là trọng tài.

**Điều kiện:** code di chuyển ở client và server phải giống nhau (cùng hàm, cùng tham số).

**Vì sao không gian lận được:** client bịa input thì cũng chỉ là "bấm W" — server vẫn áp luật (tốc độ tối đa, va chạm).

---

## Slide 8 — Server reconciliation

**Trên slide:** An bấm 3 lần; server mới trả lời #1; client đặt lại về x=11 rồi chạy lại #2, #3 → vẫn x=13.

**Hiểu đúng:** Reply của server luôn **cũ** (nó mô tả quá khứ cách nửa RTT trở lên). Nếu client cứ áp
thẳng reply, nhân vật sẽ giật lùi. Cách đúng: giữ hàng đợi input chưa xác nhận, nhận reply → reset về
trạng thái server → replay các input mới hơn.

**Ẩn dụ backend:** log có sequence number; server commit tới offset #1; client replay từ offset #2.

**Edge case (phụ lục A2):** nếu server tính khác (bị đẩy, va chạm) → kết quả lệch → rubber-banding.

---

## Slide 9 — Bình nhảy cóc

**Trên slide:** Snapshot đến từng nấc 50 ms; Bình đứng yên rồi nhảy; jitter làm nấc dài hơn.

**Hiểu đúng:** Prediction chỉ dùng được cho **chính mình** (mình biết mình bấm gì). Với Bình, client chỉ có
dữ liệu khi snapshot tới. Vẽ thẳng = giật. Smooth đỏ.

**Nhấn:** đây là mặc định khi chưa làm gì, không phải bug.

---

## Slide 10 — Interpolation

**Trên slide:** Client vẽ Bình trễ 100 ms, nội suy giữa hai snapshot đã có.

**Hiểu đúng:** Thay vì đoán tương lai, ta **lùi lại quá khứ** đủ xa để luôn có hai điểm hai bên mà vẽ đường
nối mượt. Giống video streaming buffer vài giây để không khựng.

**Số:** Source mặc định 100 ms = 2 × 50 ms. Fiedler gợi ý ~3× chu kỳ gửi để chịu mất 2 gói liên tiếp.

**Cái giá (quan trọng cho slide sau):** Bình trên màn hình An là Bình của ~120 ms trước (100 đệm + 20 mạng).
Hình "bóng mờ" là ký hiệu cho điều này.

---

## Slide 11 — Same instant, three truths

**Trên slide:** An ngắm trúng bóng Bình cũ; server thấy Bình đã chạy tiếp; phát bắn trượt.

**Hiểu đúng:** Không ai gian lận. Interpolation khiến An bắn vào quá khứ; nếu server chấm theo hiện tại thì
lúc nào cũng trượt một khoảng ~120 ms. Fair đỏ.

**Đây là slide "aha"**: nó cho thấy mỗi kỹ thuật vá một mục tiêu lại có thể làm hỏng mục tiêu khác.

---

## Slide 12 — Lag compensation

**Trên slide:** Server lưu lịch sử mỗi tick; nhận lệnh bắn; tua về thời điểm An thấy; kiểm tra hitbox → trúng.

**Hiểu đúng:** Server giữ "băng ghi hình" vị trí người chơi (Source: tối đa 1 s). Khi nhận lệnh bắn, nó tính:
thời điểm bắn − độ trễ nội suy của An = khung An đã nhìn thấy. Dựng lại hitbox ở khung đó, bắn tia, chấm.
Chỉ tua người chơi, không tua cả thế giới.

**Ảnh Valve:** hitbox đỏ = client thấy, xanh = server dựng lại; khớp nhau là đúng.

**Hệ quả (phụ lục A1):** Bình có thể chết dù trên màn hình mình đã vào chỗ nấp.

---

## Slide 13 — Four techniques, four green goals

**Trên slide:** Scorecard đầy đủ: prediction+reconciliation → Instant, interpolation → Smooth, lag comp → Fair, server authority → Cheat-proof.

**Câu hỏi phải trả lời được:** "Tua lại theo thời điểm client khai thì client có gian lận thời gian được không?"
→ Client chỉ gửi input (thời điểm + hướng ngắm); server tự quyết dựa trên lịch sử của nó và **giới hạn cửa sổ
tua** (1 s). Khai quá xa → bị kẹp lại.

**Bước chuyển của deck:** từ "đúng chưa?" sang "tốn bao lâu?".

---

## Slide 14 — One shot costs ~190 ms

**Trên slide:** Thanh ngân sách 7 đoạn: frame An · mạng lên · chờ tick · chờ snapshot · mạng xuống · đệm nội suy (100 ms, dài nhất) · frame Bình.

**Hiểu đúng:** Mỗi "nhịp" ở slide 2 sinh một khoản chờ trung bình = nửa chu kỳ (frame 8, tick 8, snapshot 25).
Cộng mạng 20 + 20 và đệm 100 → ~190 ms (est.).

**Insight quan trọng nhất của deck:** chỉ ~40 ms là mạng. ~150 ms còn lại là **lựa chọn thiết kế** → mình kiểm soát được.

Bảng tính đầy đủ: phụ lục A8. Riot lập ngân sách theo cùng cách.

---

## Slide 15 — Faster snapshots shrink the buffer

**Trên slide:** 20/s → 64/s → 128/s; đệm co lại; kim chi phí tăng.

**Hiểu đúng:** Đệm nội suy tỉ lệ với chu kỳ gửi (2 chu kỳ). Gửi 64/s → đệm ~31 ms, chờ ~8 ms → thanh ~103 ms.
128 Hz cho cả tick và gửi → ~80 ms.

**Cái giá:** CPU và băng thông tăng gần tuyến tính theo tần suất. Respawn: 60 vs 20 Hz ≈ 3× chi phí. Riot phải ép
mỗi frame server còn 2,34 ms để 3 trận 128-tick chung một core.

**Chọn tick theo thể loại:** 20–30 (MOBA, survival) · 60 (action) · 64–128 (tactical shooter) — gợi ý, không phải chuẩn.

---

## Slide 16 — Riot: peeker's advantage 141 → ~101 ms

**Trên slide:** Ba cột Riot: nền 141 ms → netcode ~101 ms → thêm 144 FPS ~71 ms.

**Hiểu đúng:** *Peeker's advantage*: người lao ra góc thấy đối thủ trước, vì đối thủ nhìn thấy họ trễ một
khoảng độ trễ. Riot cắt ~40 ms (28%) bằng Riot Direct + 128-tick + giảm buffering; chỉ khi client 144 FPS mới xuống ~71 ms (−49%).

**Đừng nói sai:** "128-tick đưa 141 xuống 71" — sai. 101 là phép trừ của mình; Riot chỉ nêu mức giảm.
"35 ms cho 70% người chơi" là **mục tiêu** trước ra mắt, không phải số đo.

**Kết của Riot:** không thể về 0 → họ thêm đòn bẩy game design (map, phạt độ chính xác khi chạy).

---

## Slide 17 — Client frame rate is latency too

**Trên slide:** 60 FPS vs 144 FPS; An và Bình đều vẽ sớm hơn.

**Hiểu đúng:** Frame time = 1000/FPS. 144 FPS → 6,9 ms/frame → chờ trung bình ~3,5 ms thay vì ~8 ms, ở **cả hai
đầu** (An gửi, Bình vẽ). Thanh ~80 → ~71 ms. Trùng số 71 với Riot là ngẫu nhiên.

**Thông điệp cho backend:** mình không điều khiển FPS người chơi, nhưng phải biết khoản này để không đổ lỗi sai chỗ.

---

## Slide 18 — For Vietnam, in-country servers

**Trên slide:** Bản đồ cáp biển; ping SG theo tuyến tốt/xấu; đề xuất host trong nước; kim ngân sách ~45 ms.

**Hiểu đúng:** Hai đoạn "mạng" trên thanh chỉ co khi **server gần người chơi**. VN đi quốc tế qua 6 tuyến cáp,
~10 sự cố/năm; 8/2026 có 4 tuyến lỗi cùng lúc. Server trong nước (HCM, HN) né được rủi ro cáp, SG làm hub SEA.

**Chi tiết đáng nói:** đo theo **ISP** (Viettel, VNPT, FPT) — peering giữa nhà mạng quan trọng hơn khoảng cách địa lý.

**Phép tính:** mỗi chiều 20 → 7 ms → thanh ~71 → ~45 ms (3,5 + 7 + 4 + 4 + 7 + 16 + 3,5, est.).

**Cẩn thận:** ping VN → SG là số giai thoại ("theo báo cáo người chơi").

---

## Slide 19 — Ping every region, pick the fair one

**Trên slide:** Client ping UDP beacon → bảng RTT → matchmaker áp ngưỡng → nới dần → chọn region.

**Hiểu đúng:** Có nhiều region thì phải chọn đúng region cho **cả hai** người. Client đo RTT tới từng region bằng
UDP (ICMP hay bị hạ ưu tiên/chặn → sai), lấy median, gửi kèm vé tìm trận. Matchmaker lọc theo ngưỡng (vd 60 ms), chờ lâu thì nới (100 ms): đổi ping lấy thời gian xếp hàng.

**Mẫu thực tế:** AWS GameLift UDP ping beacons, PlayFab QoS beacons (cổng 3075).

---

## Slide 20 — Private backbone

**Trên slide:** Đường Internet công cộng nhiều hop vs lên PoP gần rồi chạy backbone riêng.

**Hiểu đúng:** Internet công cộng định tuyến theo chi phí của nhà mạng, không theo độ trễ. Đưa gói lên PoP của
mình sớm → phần còn lại chạy trên đường mình kiểm soát. Thêm lợi ích: ẩn IP server, hấp thụ DDoS (Riot Direct: 500 Gb/s).

**Lời khuyên thực tế:** studio vừa và nhỏ nên **mua** (AWS Global Accelerator, Cloudflare Spectrum, Steam SDR), không tự xây.

**Cẩn thận:** "31% → 80% dưới 80 ms" là số Quartz, chỉ Bắc Mỹ.

---

## Slide 21 — A late tick is latency you added

**Trên slide:** Tick so với ngân sách; GC spike; vòng lặp zero-alloc; đo % tick đạt hạn.

**Hiểu đúng:** Thanh ngân sách giả định server luôn xong tick đúng hạn. Ở 128 Hz chỉ có 7,8 ms/tick. Tick nào
trễ → mọi người chơi chờ thêm. Vì vậy **độ ổn định** của vòng lặp quan trọng hơn tốc độ trung bình.

**Cách đo nên copy (Riot):** "% frame đạt ngân sách 128 Hz" ≥ 99,3% — một con số theo phân phối.

**Go cụ thể:** GC là nguồn spike chính → cấp phát sẵn, tái dùng slice (`s = s[:0]`), `sync.Pool`, kiểm escape
(`-gcflags=-m`), `GOMEMLIMIT`, batch UDP (`ReadBatch`/`WriteBatch`). Đây là kỷ luật kỹ thuật, chưa có case study công khai.

---

## Slide 22 — Averages hide the players who lag

**Trên slide:** Phân phối RTT: p50 38 ms, p95 85, p99 140 (ví dụ); cắt theo ISP; tái hiện trong CI.

**Hiểu đúng:** Trung bình/median trông ổn trong khi 1–5% người chơi đang khổ — và họ là người bỏ game. Báo cáo
theo p50/p95/p99 + jitter + % mất gói, cắt theo region × ISP × nền tảng.

**Vận hành:** p95 của một ISP tăng vọt = tín hiệu sớm sự cố cáp → biến thành alert. Dùng `tc netem` trong CI để giả lập đứt cáp (delay, jitter, loss).

---

## Slide 23 — Fighting games roll back; strategy games lockstep

**Trên slide:** Hai đầu trục thể loại của slide 4: rollback (đối kháng) và lockstep (RTS).

**Hiểu đúng:**
- **Rollback (GGPO, SF6):** 2 người, nhạy từng frame. Chạy ngay input của mình, **đoán** input đối thủ (thường là "giống frame trước"). Đoán sai → nạp lại trạng thái đã lưu và mô phỏng lại tới hiện tại. Bắt buộc simulation **tất định**. SF6 thêm 0–2 frame input delay theo ping để giảm số lần rollback.
- **Lockstep (RTS):** hàng trăm unit → gửi trạng thái quá nặng → chỉ gửi **lệnh**, mọi máy chạy cùng lệnh ở cùng lượt (có playout buffer).

**Ý chính:** cùng bài toán, nhưng đặc điểm thể loại chọn ra công cụ khác.

---

## Slide 24 — Tổng kết

**Trên slide:** Scorecard đủ 4 ô xanh + thanh 190 → 80 → 71 → 45 ms (est.).

**Hai điều khán giả cần mang về:**
1. **Bốn kỹ thuật cho bốn mục tiêu:** prediction+reconciliation (Instant), interpolation (Smooth), lag compensation (Fair), server authority (Cheat-proof).
2. **Ba đòn bẩy cắt ms:** tần suất tick/gửi (→ ~80), FPS client (→ ~71), vị trí server và đường truyền (→ ~45). Không thể về 0.

**Kết:** hỏi lại câu slide 1 — phát bắn tốn bao lâu, ở đâu, đoạn nào mình kiểm soát.

---

## Phụ lục (mở khi có câu hỏi)

- **A1 — Chết sau tường:** cái giá của lag compensation. Công bằng cho người bắn = trông bất công với người bị bắn. Giảm bằng cách thu hẹp cửa sổ tua hoặc ưu tiên nạn nhân khi người bắn ping cao.
- **A2 — Mỗi lỗi có cơ chế:** rubber-banding (dự đoán sai bị kéo về), teleport (mất gói vượt đệm nội suy), desync (simulation không tất định → dùng fixed-point + checksum).
- **A3 — Sub-tick CS2:** đóng dấu thời gian input chính xác trong tick, nhưng thế giới vẫn 64 Hz. Không bằng 128-tick. Ẩn dụ: event time vs processing time.
- **A4 — Nén snapshot:** 17,4 Mbps → ~15 kbps lúc đứng yên (Fiedler): smallest-three quaternion, lượng tử hóa, delta so với snapshot đã ack.
- **A5 — Input delay vs rollback:** số frame cần che ≈ nửa RTT / 16,67 ms; che phần đầu bằng delay, sửa phần còn lại bằng rollback.
- **A6 — Replication Graph (Fortnite):** chia lưới, client chỉ nhận actor ở ô lân cận → bớt dữ liệu và bớt thời gian server.
- **A7 — UDP vs TCP:** TCP head-of-line blocking làm snapshot mới chờ gói cũ vô nghĩa → dùng UDP; trình duyệt dùng WebTransport datagram.
- **A8 — Bảng tính ngân sách:** từng đoạn qua các cột 20/s → 64/s → 128 Hz → 144 FPS.
