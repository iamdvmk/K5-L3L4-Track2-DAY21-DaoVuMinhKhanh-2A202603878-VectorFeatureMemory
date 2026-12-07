# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đào Vũ Minh Khánh · MSSV: 2A202603878 · Mã học viên (`hv2A202603878`): 

Máy đo: CPU Intel(R) Core(TM) i5-14400F, số lõi 16, RAM 16GB, hệ điều hành Windows 11, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): compose.yaml

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng vào + API gateway (TLS, auth, parse request) | 10 | Một lượt mạng trong cùng region kèm bắt tay TLS (kết nối được giữ sẵn), và kiểm tra token |
| Lấy feature online (Redis/feature store: lịch sử tài khoản, số dư, velocity) | 15 | 1–2 lần đọc key-value. p99 của cache thường vài ms, nhưng có thể phải gọi nhiều key |
| Tạo vector giao dịch (chuẩn hoá feature / embedding) | 10 | Chạy trên CPU trong process, không đi qua mạng. Để rộng tay phòng khi dùng model embedding nhỏ |
| Tra vector | ≤ 25 (p99) | Đây là bước nặng nhất: gọi DB qua mạng rồi duyệt HNSW. Số đo: p99 = 7.7 ms ở conc=1 và 17.7 ms ở conc=16, nên mốc 25 ms còn biên. Đường gạch 25 ms trong `ramp.png` chỉ bị vượt từ conc=32 |
| Chấm điểm model + rule engine | 15 | Model cây/GBM trên vài trăm feature cộng các rule cứng (hạn mức, blacklist) |
| Ra quyết định + trả kết quả (mạng ra) | 10 | Ghép kết quả và một lượt mạng về. Ghi audit log chạy bất đồng bộ nên không tính vào đường găng |
| Dự phòng (GC pause, retry 1 lần, jitter) | 15 | Cộng p99 của từng bước vốn đã bi quan, nhưng vẫn cần chừa chỗ cho sự kiện hiếm và cho lúc dữ liệu tăng |
| **Tổng** | **100** | |

Vì sao SLO đặt trên p99 chứ không phải trung bình: mỗi request là một giao dịch thật của một khách hàng. Nếu quá 100 ms, hệ thống chỉ còn hai lối, đều tốn kém: hoặc duyệt "mù" không qua kiểm tra (lọt gian lận), hoặc từ chối hay timeout (mất doanh thu, khách khó chịu). Ở 2 000 TPS, 1 % đuôi tương đương 20 giao dịch mỗi giây, khoảng 72 000 giao dịch mỗi giờ. Giá trị trung bình lại che mất đuôi. Ngay trong `ramp.csv`, ở conc=32 có mean = 14.3 ms, đạt mức 25 ms, nhưng p99 = 38.2 ms, vi phạm. Ở conc=1, p99/mean ≈ 3.4×. Một luồng gọi nhiều bước nối tiếp thì càng dễ dính đuôi của ít nhất một bước, nên phải khống chế p99 của từng bước.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): **p50 = 9.66 ms, p99 = 18.34 ms**, `uses_index=False` (quét tuần tự). Đổi lại, chất lượng là trần tuyệt đối: recall = 1.0, ROC-AUC = 0.9796, bắt được 89.15 % gian lận ở mức ở FPR = 1 % (catch_at_fpr).

Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc:

- **Xét độ trễ một request:** chưa bắt buộc. Với bộ nhớ PaySim 70 119 dòng × 10 chiều (dòng memory= khi chạy fraud), p99 18.3 ms vẫn dưới 25 ms. Chi phí quét tuần tự tăng tuyến tính theo N, nên p99 chạm 25 ms khi N ≈ 70 119 × 25 / 18,34 ≈ 95 600 dòng. Nghĩa là chỉ cần dữ liệu tăng thêm khoảng 36 % là vỡ SLO, kể cả khi không có tải. Phép ngoại suy chỉ đúng với vector 10 chiều. Thời gian tìm kiếm tỉ lệ với N × d, nên vector nhiều chiều hơn sẽ có N* nhỏ hơn
- **Xét thông lượng:** **bắt buộc ngay từ bây giờ.** Mỗi truy vấn exact tốn khoảng 10 ms CPU (giả định), nên một core chỉ phục vụ được khoảng 100 QPS. 2 000 TPS sẽ cần khoảng 20 core bận liên tục. Trong khi đó HNSW (p50 1.89 ms ở conc=1) đạt 2 260 QPS chỉ với khoảng 3.9 core (`server_cores`).
- **Kết luận:** với 70k vector, exact chỉ hợp làm baseline và thước đo recall. Production phải dùng ANN, và ngưỡng N ≈ 95,6k là ngưỡng ước lượng ngay cả khi tải thấp.
- Lưu ý: `fraud.csv` mới có dòng exact. Cần thêm dòng HNSW với `ef_search=40` để xác nhận catch_at_fpr và ROC-AUC không tụt so với trần này, trước khi chốt cấu hình.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`:

| conc | QPS | Mức tăng QPS | p99 (ms) | server_cores |
|---:|---:|---:|---:|---:|
| 4 | 1 727 | | 5.2 | 2.65 |
| **8** | **2 079** | +20 % | **9.9** | 3.69 |
| 16 | 2 260 (đỉnh) | +9 % | 17.7 | 3.92 |
| 32 | 2 239 | −1 % | **38.2 ✗** | 3.93 |
| 64 | 2 151 | −4 % | 72.1 ✗ | 3.83 |

- **Đầu gối ở conc ≈ 8** (khoảng 2 080 QPS, p99 9.9 ms). Từ 8 lên 16 client, QPS chỉ tăng 9 % nhưng p99 tăng 79 %. Từ 16 trở đi QPS đi ngang rồi giảm, trong khi `server_cores` bão hoà quanh 3.9. Như vậy hệ thống bị giới hạn bởi CPU, khả năng cao là 4 core, và không bị throttle (`throttled_pct = 0`).
- **Điểm vận hành tối đa còn đạt SLO là conc=16**: 2 260 QPS, p99 17.7 ms < 25. Đến conc=32 thì vi phạm.
- Ghi chú: ở conc=1, p99 (7.7 ms) cao hơn ở conc=2. Đây nhiều khả năng là hiệu ứng khởi động (cache nguội, kết nối mới), không phải hành vi thật.

Kiểm `L=X*R` so với `conc` (X = QPS, R = mean_ms):

| conc | X (QPS) | R (mean, s) | X × R |
|---:|---:|---:|---:|
| 1 | 436.0 | 0.00229 | 1.00 |
| 2 | 1 082.7 | 0.00185 | 2.00 |
| 4 | 1 727.2 | 0.00232 | 4.01 |
| 8 | 2 078.7 | 0.00385 | 8.00 |
| 16 | 2 260.3 | 0.00708 | 16.00 |
| 32 | 2 238.9 | 0.01431 | 32.04 |
| 64 | 2 150.9 | 0.02984 | 64.18 |

Tất cả khớp với `conc` trong phạm vi 0.3 %. Điều đó cho thấy đây là tải vòng kín, không có think time, không có request rơi hay lỗi (`errors = 0`), và phép đo nhất quán. Lưu ý phải dùng **mean**: dùng p50 sẽ không khớp. Sau đầu gối, phần R tăng thêm hoàn toàn là thời gian xếp hàng. Thời gian phục vụ thực chỉ khoảng 3.92 core / 2 260 QPS ≈ 1.7 ms CPU mỗi truy vấn, nhưng ở conc=64 thì R = 64 / 2 151 ≈ 29.8 ms.

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính (giả định mỗi giao dịch cần 1 lần tra vector):

1. **Cận dưới lý thuyết:** ⌈2 000 / 2 260⌉ = 1 replica, nhưng khi đó utilization khoảng 88 %. Traffic thật là vòng mở (Poisson, có burst trong từng giây), không phải vòng kín như bài ramp. Ở mức ρ ≈ 0.9, hàng đợi và p99 sẽ tăng vọt, nên không dùng được.
2. **Giữ utilization ≤ 70 %:** công suất an toàn mỗi replica ≈ 0.7 × 2 260 ≈ 1 580 QPS, tức hơi dưới đầu gối 2 080. Cần ⌈2 000 / 1 580⌉ = **2 replica**.
3. **Cộng N+1 để chịu được mất một node** (deploy, lỗi phần cứng): **3 replica**.
   - Bình thường, mỗi replica nhận khoảng 667 QPS (ρ ≈ 30 %, vùng conc 1–2, p99 < 8 ms).
   - Mất một node, mỗi replica còn lại nhận 1 000 QPS (ρ ≈ 44 %, vẫn dưới đầu gối, p99 khoảng 5–10 ms).
   - Nếu chỉ có 2 replica mà mất một, replica còn lại phải gánh 2 000 QPS ở ρ ≈ 88 %, tức đúng tình huống ở bước 1.
4. **Kết quả: 3 replica.** Mỗi replica giữ trọn index trong RAM (`mem_mb` ≈ 839 MB), không vấn đề. Theo Little, mỗi replica chỉ có L ≈ 667 × 0.002 ≈ 1.3 truy vấn đồng thời. Nên đặt connection pool tối đa khoảng 8 kết nối mỗi replica (đúng đầu gối), để khi có burst thì request xếp hàng ở pool thay vì làm DB quá tải.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

Quy ước: recall là recall@10. QPS đo ở c=8. "Dung lượng" ghi kích thước index, trong ngoặc là tổng bảng + index (Postgres) hoặc `disk_mb` (Qdrant, vốn đã gồm cả vector lẫn index), để so được với nhau. Tất cả đều chạy trên 95 000 vector.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | mặc định (`build: {}`) | 60.9 | 371.1 (751.9) | 838.7 | `ef_search=20` | 0.9102 | 3 372.0 |
| `pg-vchordrq` | `lists=300,build_threads=4` | 9.4 | 394.4 (775.2) | 877.4 | `probes=10` | 0.9117 | 2 079.0 |
| `qd-int8` | mặc định | 8.1 (+7.9 nạp) | — (755.0) | 893.2 | `ef=32` | 0.9070 | 3 305.8 |

So sánh thêm ở mức recall ≈ 0.95–0.96, sát hơn với mức cần cho bài toán fraud:

| engine | `--set` | recall | QPS (c=8) | p99 (c=8, ms) |
|---|---|---:|---:|---:|
| `pg-hnsw` | `ef_search=40` | 0.9554 | 2 284.6 | 7.90 |
| `pg-vchordrq` | `probes=20` | 0.9591 | 1 403.6 | 15.08 |
| `qd-int8` | `ef=64` | 0.9501 | 2 922.2 | 4.73 |

Nhận xét:

- **Ở ngưỡng 0.90:** `pg-hnsw` (3 372) và `qd-int8` (3 306) chênh khoảng 2 %, nằm trong mức nhiễu đo được ở B2, nên coi là **ngang nhau**. `pg-vchordrq` chậm hơn rõ, khoảng −38 %.
- **Ở recall ≈ 0.95:** `qd-int8` dẫn đầu, QPS hơn HNSW khoảng 28 % (vượt xa mức nhiễu) và p99 khi có tải thấp nhất (4.7 ms).
- **Độ dốc khi tăng recall:** đường p99 của Qdrant gần như phẳng, từ 4.6 ms (ef=16) lên 7.5 ms (ef=256). Trong khi đó `pg-hnsw` lên 31.6 ms ở `ef_search=320`, còn `pg-vchordrq` vượt SLO 25 ms ngay từ `probes=40`.
- **RAM của `qd-int8` không giảm** (893 MB, ngang Postgres) dù vector đã nén int8. Lý do có thể là Qdrant vẫn giữ vector float32 gốc để rescore. Vì vậy lợi ích của nén ở đây nằm ở **tốc độ** (tính khoảng cách trên int8), không nằm ở bộ nhớ. Muốn tiết kiệm RAM thật thì phải đẩy vector gốc ra đĩa (`on_disk`) và đo lại.

VectorChord so với HNSW (thời gian build và cái giá phải trả):

- **Build nhanh hơn khoảng 6.5 lần:** 9.4 s so với 60.9 s. IVF chỉ cần phân cụm k-means (300 cụm) rồi gán vector vào cụm, còn HNSW phải chèn từng điểm vào đồ thị nhiều tầng. Lưu ý: VectorChord chạy với `build_threads=4`, còn chưa rõ HNSW có được build song song không. Nếu HNSW build một luồng thì so sánh này chưa hoàn toàn công bằng.
- **Cái giá phải trả:**
  - QPS thấp hơn khoảng 38–39 % ở cùng mức recall (2 079 so với 3 372 ở ≈ 0.91; 1 404 so với 2 285 ở ≈ 0.96).
  - p99 khi có tải cao gần gấp đôi (15.1 so với 7.9 ms ở ≈ 0.96). Với `probes ≥ 40` thì vượt SLO 25 ms.
  - Index lớn hơn một chút (394 so với 371 MB).
  - Chất lượng phụ thuộc vào tâm cụm học lúc build. Khi dữ liệu mới lệch phân phối (mẫu gian lận mới), recall có thể giảm dần, nên phải chọn lại `lists` hoặc build lại định kỳ. Việc build lại rẻ (khoảng 9 s) phần nào bù cho nhược điểm này.
- **Kết luận:** VectorChord hợp khi cần build hoặc rebuild thường xuyên, hay khi dữ liệu lớn đến mức thời gian build HNSW không chấp nhận được. Với 95k vector và yêu cầu p99 chặt, HNSW (hoặc Qdrant) vẫn tốt hơn.

`halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng:

- **Chưa có số đo.** Các lần chạy ở trên chưa có cấu hình `halfvec`. Cần build thêm một cấu hình pgvector HNSW trên `halfvec` rồi sweep, sau đó điền số thật vào đây.
- **Dự kiến theo lý thuyết:** mỗi chiều giảm từ 4 byte (float32) xuống 2 byte (float16), nên phần vector trong index **giảm khoảng 50 %**: từ khoảng 371 MB còn khoảng 185–200 MB. Không giảm đúng một nửa vì phần danh sách láng giềng của đồ thị và header trang không thay đổi. Nếu cột trong bảng cũng chuyển sang `halfvec` thì bảng (380.8 MB) cũng giảm gần một nửa.
- **Vì sao QPS có thể tăng:**
  - Duyệt HNSW bị giới hạn bởi bộ nhớ chứ không phải tính toán: mỗi bước nhảy là một lần đọc vector nằm ngẫu nhiên trong bộ nhớ. Vector nhỏ đi một nửa thì số byte phải đọc mỗi lần tính khoảng cách giảm một nửa.
  - Nhiều trang index vừa `shared_buffers` và CPU cache hơn, nên ít cache miss và ít đọc đĩa.
  - Recall gần như không đổi vì float16 đủ chính xác để xếp hạng láng giềng gần. Phải kiểm chứng điều này bằng sweep, cũng như kiểm lại chỉ số catch_at_fpr của fraud.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, index mặc định, `--set ef_search=20`, c=8):

| lần | recall@10 | QPS (c=8) | p99 1c (ms) | p99 c=8 (ms) |
|---|---:|---:|---:|---:|
| 1 | 0.9102 | 3 072.4 | 4.24 | 6.34 |
| 2 | 0.9102 | 3 124.1 | 4.27 | 6.26 |
| 3 | 0.9102 | 3 265.2 | 9.49 | 5.70 |
| (sweep đầy đủ) | 0.9102 | 3 372.0 | 2.56 | 5.31 |

- **QPS:** trung bình 3 lần là **3 154**, độ lệch chuẩn khoảng **100** (CV ≈ 3.2 %), khoảng dao động 3 072–3 265 (chênh 6.3 %). Nếu tính cả lần trong sweep đầy đủ (3 372) thì dao động lên tới **9.8 %**. Lần đó chạy liền sau `ef_search=10`, nên bộ nhớ đệm và trạng thái máy khác với các lần chạy lẻ.
- **Recall:** **0.9102 cả 3 lần**, tức là tất định. Cùng đồ thị, cùng bộ truy vấn, cùng `ef_search` thì cho cùng kết quả. Biến động chỉ nằm ở phần hiệu năng.
- **p99 1 client rất nhiễu:** từ 4.24 lên 9.49 ms, gấp khoảng 2.2 lần, vì một vài truy vấn chậm bất thường (GC, lịch CPU của Windows, tác vụ nền) là đủ làm lệch p99. p99 ở c=8 ổn định hơn (5.7–6.3 ms) vì có nhiều mẫu hơn.

Khác biệt tối thiểu đáng tin giữa hai cấu hình:

- **QPS: khoảng 10 %.** Mức ±2σ của các lần chạy lặp là khoảng ±6 %, và khi gộp cả lần sweep thì dao động thực tế đã chạm 9.8 %. Chênh dưới 10 % thì coi là hoà, trừ khi chạy lặp nhiều lần hơn và so trung bình. Áp vào B1:
  - `qd-int8 ef=32` (3 306) và `pg-hnsw ef_search=20` (3 154–3 372) là **hoà**.
  - `qd-int8 ef=64` so với `pg-hnsw ef_search=40` (+28 %) và `pg-vchordrq` so với `pg-hnsw` (−38 %) là **khác biệt thật**.
- **Recall:** trên cùng bộ truy vấn, kết quả tất định nên mọi chênh lệch đều do cấu hình gây ra. Tuy vậy, khi suy ra cho truy vấn ngoài bộ test, chênh dưới khoảng 0.01 không nên coi là khác biệt có ý nghĩa.
- **p99 1 client:** không nên kết luận nếu chênh dưới khoảng 2 lần. Để so độ trễ đuôi, nên dùng p99 ở c=8 (nhiễu khoảng ±10 %) và lấy trung vị của ít nhất 3 lần chạy.

**B3.** Bảng PaySim (`results/fraud.csv`):

Thiết lập: bộ nhớ gồm 70 119 giao dịch (`step ≤ 327`), 9 526 truy vấn, trong đó 4 526 là gian lận, k = 10. Các cấu hình HNSW được build hai lần với cùng tham số. Ô có dạng `a / b` nghĩa là lần 1 / lần 2. Index HNSW của pgvector không cho cùng một đồ thị sau mỗi lần build, vì tầng của mỗi điểm được chọn ngẫu nhiên.

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none (exact) | — | 1.0000 | 1.00 | 0.8915 | 0.9796 | 18.34 |
| hnsw (m=16, ef_c=64; build 6.9–7.1 s, 22.9 MB) | `ef_search=5` | 0.4846 / 0.4823 | **0.50** | 0.8619 / 0.8730 | 0.9625 / 0.9660 | 1.20 / 1.79 |
| | `ef_search=10` | 0.9672 / 0.9496 | 1.00 | 0.8663 / 0.8829 | 0.9754 / 0.9768 | 1.54 / 2.13 |
| | `ef_search=20` | 0.9709 / 0.9564 | 1.00 | 0.8703 / 0.8836 | 0.9756 / 0.9775 | 2.25 / 1.90 |
| | `ef_search=40` | 0.9774 / 0.9640 | 1.00 | 0.8763 / 0.8858 | 0.9762 / 0.9783 | 2.19 / 2.10 |
| | `ef_search=100` | 0.9839 / 0.9709 | 1.00 | 0.8871 / 0.8904 | 0.9788 / 0.9792 | 3.24 / 2.04 |
| hnsw (m=4, ef_c=16; build 0.9–1.0 s, 13.0 MB) | `ef_search=5` | 0.4636 / 0.4316 | **0.50** | 0.8760 / 0.8509 | 0.9671 / 0.9601 | 1.10 / 3.40 |
| | `ef_search=10` | 0.8556 / 0.7932 | 1.00 | 0.8796 / 0.8608 | 0.9786 / 0.9718 | 1.43 / 1.78 |
| | `ef_search=20` | 0.8708 / 0.8063 | 1.00 | 0.8820 / 0.8663 | 0.9789 / 0.9727 | 1.21 / 1.57 |
| | `ef_search=40` | 0.8868 / 0.8254 | 1.00 | 0.8875 / 0.8710 | 0.9793 / 0.9735 | 1.21 / 2.27 |
| ivfflat (lists=265; build 0.39 s, 5.1 MB) | `probes=1` | 0.8780 | 1.00 | 0.8897 | 0.9782 | 1.58 |
| | `probes=2` | 0.9784 | 1.00 | 0.8933 | 0.9794 | 1.46 |
| | `probes=4` | 0.9986 | 1.00 | 0.8913 | 0.9796 | 2.28 |
| | `probes=8` | 0.9999 | 1.00 | 0.8915 | 0.9796 | 2.75 |
| | `probes=32` | 1.0000 | 1.00 | 0.8915 | 0.9796 | 8.58 |

Kiểm tra chéo: ivfflat với `probes=32` cho recall = 1.0000, catch = 0.8915 và AUC = 0.9796, trùng khít dòng exact. Như vậy các dòng trong bảng đều dùng cùng bộ nhớ và cùng bộ truy vấn.

Độ nhiễu thống kê của catch@1%: với 4 526 truy vấn gian lận và catch ≈ 0.89, sai số chuẩn là √(0.89 × 0.11 / 4 526) ≈ **0.005**, nên khoảng tin cậy 95 % là ±0.009. Chênh lệch catch dưới khoảng 0.01 không đủ để kết luận.

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện:
  - **Cấu hình:** mọi dòng có `ef_search=5` (cả m=16 lẫn m=4) đều có `fill = 0.50`. Truy vấn xin k = 10 láng giềng nhưng chỉ nhận về 5.
  - **Vì sao:** HNSW của pgvector giữ một danh sách ứng viên dài đúng `ef_search` và chỉ trả về các ứng viên trong danh sách đó. Khi `ef_search` (5) nhỏ hơn `LIMIT k` (10), quét index kết thúc sau 5 dòng. Recall vì thế bị chặn ở mức tối đa 0.5, và số đo (≈ 0.48) nằm sát mức này. Hiện tượng tương tự xảy ra khi truy vấn có thêm điều kiện `WHERE` (lọc theo thời gian, merchant, …): bộ lọc chạy sau khi đã lấy `ef_search` ứng viên, nên có thể còn rất ít dòng. Từ pgvector 0.8 có thể bật `hnsw.iterative_scan` để quét tiếp cho đủ k dòng.
  - **Không có exception.** Postgres trả về 5 dòng như một kết quả hợp lệ, và log không ghi lỗi gì. Điểm gian lận vẫn được tính, chỉ là tính trên 5 láng giềng thay vì 10, nên chỉ có 6 mức điểm khả dĩ thay vì 11. Thang điểm thô hơn làm xuất hiện nhiều điểm hoà ở ngưỡng FPR 1 %. Đây là lý do AUC ở dòng `ef_search=5` giảm mạnh nhất bảng (0.960–0.967). Nếu code chia cho k thay vì chia cho số dòng thực nhận, điểm còn bị co lại một cách âm thầm.
  - **Metric production để phát hiện:**
    - **Tỉ lệ fill** = số dòng trả về / k, ghi cho từng truy vấn. Cảnh báo khi trung bình hoặc p1 của fill nhỏ hơn 1. Đây là metric trực tiếp và rẻ nhất.
    - Phân bố điểm fraud và tỉ lệ bị chặn hoặc bị đẩy sang review. Hai số này lệch đột ngột ngay sau khi đổi cấu hình index là dấu hiệu gián tiếp.
    - Ràng buộc trong code: `assert len(neighbors) == k`, hoặc đếm vào một counter `ann_underfilled_total`.

- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế:
  - **(i) m=16, `ef_search=5`:**
    - Recall giảm từ 1.0 xuống 0.48, mất khoảng **52 %**.
    - catch@1% giảm từ 0.8915 xuống 0.862 / 0.873, tức chỉ mất **0.019–0.030** (2.1–3.3 % tương đối).
    - Ngay cả ở `ef_search=10`, mức nhỏ nhất có fill = 1, recall mất 3–5 % mà catch mất 1–3 %.
  - **(ii) m=4:**
    - Ở `ef_search=10`, recall giảm còn 0.856 / 0.793 (mất 14–21 %), còn catch là 0.880 / 0.861 (mất 1.3–3.4 % tương đối).
    - Ở `ef_search=40`, recall mất 11–18 % nhưng catch chỉ mất 0.4–2.3 %.
    - Lần build 1 (0.8875) nằm trong khoảng nhiễu ±0.009 so với exact.
  - **Kết luận:** recall rơi nhanh hơn catch từ 5 đến hơn 20 lần. Ngoài ra, catch không đi theo recall một cách đơn điệu:
    - m=4 lần 1 (recall 0.856) có catch 0.8796, cao hơn m=16 lần 1 (recall 0.967, catch 0.8663).
    - ivfflat `probes=2` (recall 0.978) có catch 0.8933, cao hơn cả exact.
    - Hai lần build của cùng một cấu hình chênh catch tới 0.01–0.025, tức cỡ chênh lệch giữa các cấu hình khác nhau.
  - **Cơ chế:**
    1. Recall đo việc lấy **đúng ID** của top-10. Bộ phân loại lại chỉ dùng **nhãn** của các láng giềng (tỉ lệ gian lận trong k láng giềng).
    2. Khi ANN bỏ sót một láng giềng thật, chỗ trống được lấp bằng điểm thứ 11–15, vốn gần gần như ngang bằng. Lỗi của ANN là "trượt sát", không phải chọn ngẫu nhiên.
    3. Giao dịch gian lận trong PaySim tạo thành cụm khá thuần: cùng kiểu `TRANSFER`/`CASH_OUT`, cùng mẫu rút cạn số dư. Láng giềng thay thế vì vậy gần như luôn mang cùng nhãn, nên tỉ lệ nhãn và thứ hạng điểm ít thay đổi.
    4. catch@1% chỉ phụ thuộc vào **thứ tự** điểm quanh ngưỡng FPR 1 %, không phụ thuộc vào việc lấy đúng từng ID.
  - **Hệ quả:** recall@k là chỉ số đại diện bi quan cho chất lượng phát hiện gian lận. Khi chọn cấu hình nên đo trực tiếp catch@FPR, và chỉ dùng recall làm chỉ báo sớm. Ngoại lệ là khi fill < 1: lúc đó điểm bị thô đi và AUC giảm rõ (xem B3a).

- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch:
  - **Ở quy mô 70k:**
    - Exact đạt chất lượng trần nhưng p99 = 18.3 ms, chiếm gần hết ngân sách 25 ms.
    - ivfflat `probes=4` đạt recall 0.9986, catch 0.8913 (trùng exact) và AUC 0.9796, với p99 = 2.28 ms. Nhanh hơn khoảng **8 lần** mà không mất chất lượng.
    - HNSW m=16 với `ef_search=40–100` có p99 khoảng 2–3 ms, catch 0.876–0.890.
    - Vậy ngay ở 70k, ANN đã thắng: chi phí chất lượng nằm trong mức nhiễu, còn độ trễ đuôi giảm khoảng 8 lần.
  - **Ở 100 triệu giao dịch** (khoảng 1 426 lần bộ nhớ hiện tại):
    - Exact quét tuyến tính, nên p50 ≈ 9.66 ms × 1 426 ≈ **13.8 s** và p99 ≈ 18.3 ms × 1 426 ≈ **26 s** mỗi truy vấn. Như vậy vượt ngân sách 100 ms tới hơn 250 lần.
    - Dù chia song song trên 64 core, mỗi truy vấn vẫn mất khoảng 0.2–0.4 s và chiếm trọn máy. Thông lượng tiến về 0, trong khi yêu cầu là 2 000 TPS. Exact **không khả thi**.
    - **HNSW:** số bước duyệt tăng gần như theo log N, nên p99 chỉ tăng vài lần chứ không tăng hàng nghìn lần. Đổi lại cần nhiều RAM: khoảng 342 B/dòng × 1e8 ≈ **34 GB** index, phải shard hoặc dùng máy RAM lớn. Thời gian build tăng nhanh hơn tuyến tính, cỡ nhiều giờ.
    - **IVFFlat:** index gọn hơn (khoảng 73 B/dòng, tức khoảng 7 GB) và build nhanh, nhưng `lists` phải tăng lên cỡ √N ≈ 10 000. Mỗi probe khi đó quét khoảng 10k dòng. Tâm cụm cũng phải được huấn luyện lại khi phân phối dữ liệu trôi (xem B3d).
  - **Đề xuất:** dùng ANN cho đường găng phê duyệt. Exact chỉ giữ lại offline trên một mẫu truy vấn để tính ground truth, theo dõi recall và kiểm toán.

- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi:
  - **Chưa có số đo.** Các lần chạy ở trên đều dùng cố định bộ nhớ `step ≤ 327` và một bộ truy vấn. Cần chạy phép đo theo từng tuần truy vấn của lab để có catch@1% và AUC theo tuần, rồi điền vào chỗ này.
  - **Khung để điền khi có số:**
    - Trong PaySim, mỗi `step` là 1 giờ. Bộ nhớ `step ≤ 327` vì vậy bao khoảng 13.6 ngày, gần **2 tuần**.
    - Truy vấn ở tuần càng xa cửa sổ bộ nhớ thì các láng giềng tìm được càng "cũ". Mẫu gian lận mới (số tiền, loại giao dịch, nhịp thời gian) chưa có trong bộ nhớ, nên catch@1% dự kiến giảm dần theo tuần.
    - Cần ghi lại: catch@1% của tuần 1 và tuần cuối, mức giảm mỗi tuần, và tuần đầu tiên catch rơi khỏi khoảng nhiễu ±0.009.
  - **Liên hệ với luật độ tươi:**
    - Tuần mà catch bắt đầu giảm vượt mức nhiễu quy định **tuổi tối đa** cho phép của bộ nhớ vector. Ví dụ, nếu sau 1 tuần catch giảm hơn 0.01, thì giao dịch đã gán nhãn phải được đưa vào bộ nhớ trong vòng dưới 1 tuần, và nên có cửa sổ trượt.
    - Cách cập nhật khác nhau theo loại index:
      - HNSW cho phép chèn tăng dần mà không cần build lại.
      - Với IVFFlat, tâm cụm học lúc build sẽ cũ dần. Dữ liệu mới bị dồn vào các cụm không còn đại diện, recall và catch giảm, nên phải `REINDEX` định kỳ. Việc này rẻ (0.39 s ở 70k), nhưng ở quy mô 100M thì không rẻ.
    - Một giới hạn cứng không đổi: nhãn gian lận chỉ xác nhận được sau khi có chargeback hoặc điều tra. Vì vậy độ tươi thực tế không thể tốt hơn độ trễ gán nhãn, dù index có được cập nhật nhanh đến đâu.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

Thiết lập: 180 000 dòng, 300 truy vấn, k = 10, `ef_search = 40`. Index HNSW build mất 6.05 s, nặng 58.8 MB. Nạp dữ liệu vào Qdrant mất 13.8 s. Số dòng của mỗi chi nhánh lấy theo số điểm khớp mà Qdrant báo: chi nhánh 1 có 17 605 dòng, chi nhánh 18 có 1 864 dòng, chi nhánh 95 có 358 dòng.

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9.781 %) | post-filter | **0.39** | 0.3730 | 1.35 | 0 | HNSW index scan |
| 1 (9.781 %) | iterative-strict | 1.00 | 0.9367 | 2.92 | 0 | HNSW index scan |
| 1 (9.781 %) | iterative-relaxed | 1.00 | 0.9447 | 3.01 | 0 | HNSW index scan |
| 1 (9.781 %) | exact-btree | 1.00 | 1.0000 | **21.62** | 0 | btree bitmap + sort |
| 1 (9.781 %) | rls | **0.39** | 0.3730 | 11.65 | 0 | HNSW index scan |
| 1 (9.781 %) | rls-iterative | 1.00 | 0.9367 | 8.42 | 0 | HNSW index scan |
| 1 (9.781 %) | qdrant | 1.00 | 0.9967 | 9.69 | 0 | qdrant filtered HNSW (17 605 điểm khớp) |
| 18 (1.036 %) | post-filter | **0.04** | 0.0437 | 15.27 | 0 | HNSW index scan |
| 18 (1.036 %) | iterative-strict | 1.00 | 0.9200 | 6.41 | 0 | HNSW index scan |
| 18 (1.036 %) | iterative-relaxed | 1.00 | 0.9533 | 8.31 | 0 | HNSW index scan |
| 18 (1.036 %) | exact-btree | 1.00 | 1.0000 | 2.59 | 0 | btree bitmap + sort |
| 18 (1.036 %) | rls | **0.04** | 0.0437 | 10.20 | 0 | HNSW index scan |
| 18 (1.036 %) | rls-iterative | 1.00 | 0.9200 | **31.17** | 0 | HNSW index scan |
| 18 (1.036 %) | qdrant | 1.00 | 1.0000 | 3.30 | 0 | qdrant payload-index scan (exact, 1 864 điểm) |
| 95 (0.199 %) | post-filter | 1.00 | 1.0000 | 1.79 | 0 | btree bitmap + sort |
| 95 (0.199 %) | iterative-strict | 1.00 | 1.0000 | 1.19 | 0 | btree bitmap + sort |
| 95 (0.199 %) | iterative-relaxed | 1.00 | 1.0000 | 1.66 | 0 | btree bitmap + sort |
| 95 (0.199 %) | exact-btree | 1.00 | 1.0000 | 1.31 | 0 | btree bitmap + sort |
| 95 (0.199 %) | rls | 1.00 | 1.0000 | 8.06 | 0 | btree bitmap + sort |
| 95 (0.199 %) | rls-iterative | 1.00 | 1.0000 | 8.25 | 0 | btree bitmap + sort |
| 95 (0.199 %) | qdrant | 1.00 | 1.0000 | 2.51 | 0 | qdrant payload-index scan (exact, 358 điểm) |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ:

  Ở chế độ post-filter, HNSW lấy đúng `ef_search = 40` ứng viên gần nhất trên toàn ngân hàng, rồi mới lọc theo `branch_id`. Số dòng còn lại kỳ vọng là 40 × tỉ lệ chi nhánh, nên fill kỳ vọng là min(1, 40 × tỉ lệ / k):

  | chi nhánh | 40 × tỉ lệ | fill kỳ vọng | fill đo (post-filter / rls) |
  |---|---:|---:|---:|
  | 1 (9.781 %) | 3.91 dòng | 0.39 | **0.39** ✓ |
  | 18 (1.036 %) | 0.41 dòng | 0.04 | **0.04** ✓ |
  | 95 (0.199 %) | 0.08 dòng | 0.008 | 1.00 ✗ |

  - **Chi nhánh 1 và 18:** số đo khớp gần tuyệt đối với kỳ vọng. Recall (0.373 và 0.044) gần bằng fill, vì những dòng còn lại đúng là láng giềng thật, chỉ là quá ít. Ở chi nhánh 18, phần lớn truy vấn nhận về **0 dòng**.
  - **Chi nhánh 95:** fill đo khác hẳn kỳ vọng vì planner không dùng HNSW. Với chi nhánh rất nhỏ, planner ước lượng quét btree theo `branch_id` rẻ hơn, nên chuyển sang `btree bitmap + sort`, tức tìm exact. Công thức trên chỉ áp dụng khi plan là HNSW index scan.
  - **Vì sao "0 dòng lạ" chưa đủ:** mọi dòng trong bảng đều có `foreign_rows = 0`, kể cả các cấu hình chỉ trả về 0–4 dòng trên 10. Kiểm thử "0 dòng lạ" chỉ chứng minh **an toàn** (không lộ dữ liệu chi nhánh khác). Nó không chứng minh **đúng** (đủ k láng giềng, đúng láng giềng). Một truy vấn luôn trả về 0 dòng vẫn qua kiểm thử này, trong khi mô hình fraud lúc đó không có láng giềng nào để chấm điểm, và lỗi đó im lặng. Bộ kiểm thử phải có thêm ba điều kiện:
    1. `fill == 1` (số dòng trả về bằng k).
    2. Recall so với exact không thấp hơn một ngưỡng, ví dụ ≥ 0.9.
    3. Đầu ra `EXPLAIN` khớp với plan mong đợi, vì plan thay đổi theo kích thước chi nhánh (xem C2).

- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh:
  - **Chi nhánh nhỏ nhất (95, 358 dòng):** planner chọn `btree bitmap + sort` cho **mọi** chế độ, bỏ qua HNSW. Lý do là quét 358 dòng rồi sắp xếp theo khoảng cách rẻ hơn duyệt đồ thị. Kết quả: recall = 1.0 và p99 chỉ 1.2–1.8 ms (không tính RLS). Đây là lựa chọn đúng.
  - **Exact-btree ở chi nhánh 1 (9.78 %, 17 605 dòng):** p50 = 7.46 ms, **p99 = 21.62 ms**. Mức này gần chạm ngân sách 25 ms cho bước tra vector (Phần A), và chậm hơn iterative-strict (p99 2.92 ms) khoảng **7.4 lần**. Chi phí tăng tuyến tính theo số dòng của chi nhánh, khoảng 1.2 µs p99 cho mỗi dòng. Chi nhánh lớn hơn sẽ vượt SLO.
  - **Chi nhánh 18 (1 864 dòng) là vùng giao:** exact-btree cho p99 2.59 ms với recall 1.0. Như vậy vừa nhanh hơn vừa đúng hơn iterative-strict (6.41 ms, recall 0.92).
  - **Luật chọn đường:** gọi N_b là số dòng của chi nhánh.
    - **N_b ≤ khoảng 3–5 nghìn dòng** (tương ứng tỉ lệ ≲ 2–3 % ở 180k dòng): dùng **exact-btree**. Recall bằng 1, và p99 ≲ 5 ms theo ước tính 1.2 µs × N_b.
    - **N_b lớn hơn ngưỡng đó:** dùng **HNSW với `iterative_scan`**, không bao giờ dùng post-filter trần.
    - Ngưỡng này cùng cỡ với `full_scan_threshold` của Qdrant (khoảng 2 560 vector). Qdrant tự áp dụng đúng luật này: chi nhánh 18 và 95 đi đường quét exact qua payload index, chi nhánh 1 đi filtered HNSW.
    - Không nên phó mặc cho planner, vì planner ước lượng dựa trên thống kê và có thể chọn HNSW post-filter cho một chi nhánh vừa (fill = 0.04). Nên định tuyến trong ứng dụng theo bảng đếm số dòng từng chi nhánh, rồi kiểm lại plan trong CI.
  - **Ghi chú về RLS:** RLS cộng thêm khoảng 1.5–2 ms vào p50 và đẩy p99 lên 8–12 ms ở mọi chi nhánh. Nguyên nhân là trong branch_search, mỗi truy vấn RLS được đo cả transaction: BEGIN, SET LOCAL ROLE analyst, set_config(...), truy vấn, rồi COMMIT. Tổng cộng khoảng 5 lượt đi về với server, so với 1 lượt của post-filter. Phần lớn của khoảng 1,5–2 ms tăng thêm nhiều khả năng đến từ các lượt đi về này, không phải từ việc "đánh giá policy"

- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài:

  | chi nhánh | recall strict / relaxed | p99 strict / relaxed (ms) |
  |---|---:|---:|
  | 1 (9.78 %) | 0.9367 / 0.9447 | 2.92 / 3.01 |
  | 18 (1.04 %) | 0.9200 / 0.9533 | 6.41 / 8.31 |

  - Cả hai chế độ đều sửa được lỗi fill (fill = 1.00): khi lọc xong mà chưa đủ k dòng, HNSW quét tiếp đồ thị thay vì dừng ở `ef_search` ứng viên.
  - **`strict_order`** bảo đảm kết quả trả ra đúng thứ tự khoảng cách. Để giữ được thứ tự, nó phải bỏ những ứng viên tìm thấy muộn nhưng gần hơn các dòng đã trả, nên recall thấp hơn.
  - **`relaxed_order`** cho phép trả kết quả hơi lệch thứ tự và giữ lại các ứng viên tìm muộn, nên recall cao hơn: +0.008 ở chi nhánh 1 và +0.033 ở chi nhánh 18. Chi nhánh càng nhỏ, đồ thị càng phải duyệt xa, nên khác biệt càng lớn. Đổi lại p99 cao hơn một chút.
  - **Vì sao phải sắp xếp lại bên ngoài:** với relaxed, luồng dòng trả về không bảo đảm tăng dần theo khoảng cách. Nếu áp `LIMIT k` trực tiếp, có thể cắt mất một láng giềng gần hơn nằm ở cuối luồng. Phần chấm điểm phía sau cũng có thể sai nếu nó coi phần tử đầu là gần nhất hoặc gán trọng số theo thứ hạng. Cách làm: bọc truy vấn trong CTE `MATERIALIZED`, rồi `ORDER BY distance` ở truy vấn ngoài, ví dụ `WITH c AS MATERIALIZED (SELECT id, branch_id, emb <-> q AS d FROM ... ORDER BY emb <-> q LIMIT k) SELECT id, branch_id, d FROM c ORDER BY d + 0`. Bước sắp xếp này chỉ chạy trên vài chục dòng nên gần như miễn phí.
  - **Khuyến nghị:** dùng relaxed kèm sắp xếp lại bên ngoài cho chi nhánh lớn.

- **C4.** Kết quả `leak` (`results/leak-20261207-221124.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| analyst + `SET LOCAL` branch | 1 864 | 0 | Đường an toàn: chỉ thấy đúng 1 864 dòng của chi nhánh 18 |
| analyst, quên đặt branch | 0 | 0 | Fail-closed: không có ngữ cảnh chi nhánh thì `current_setting` trả NULL, policy cho false, kết quả 0 dòng |
| pool: request trước `SET` (session), request sau quên | 17 605 | **17 605** | **Rò chéo chi nhánh:** `SET` ở mức session còn bám trên connection, nên request sau thấy toàn bộ chi nhánh 1 |
| view của superuser (`security_invoker=false`) | 180 000 | **178 136** | **Rò toàn ngân hàng:** view chạy bằng quyền owner nên bỏ qua RLS |
| view `security_invoker=true` | 1 864 | 0 | Đã sửa: view chạy bằng quyền người gọi |
| hàm `SECURITY DEFINER` (top-k) | 10 | **9** | **Rò:** hàm chạy bằng quyền owner nên top-k lấy trên toàn ngân hàng, 9/10 láng giềng thuộc chi nhánh khác |
| hàm `SECURITY INVOKER` (top-k) | 1 | 0 | Đã sửa về mặt an toàn, nhưng chỉ trả **1/10** dòng: RLS lọc sau HNSW nên lại gặp lỗi fill của C1 |
| role `BYPASSRLS` (`etl_job`) | 180 000 | 178 136 | Đúng thiết kế cho ETL, nhưng role này phải nằm trong danh sách audit |

  Phép thử `SECURITY INVOKER` minh hoạ đúng ý ở C1. Bản sửa đã an toàn (0 dòng lạ) nhưng hàm vẫn hỏng về chức năng (fill 0.1). Hàm top-k phải dùng `iterative_scan`, hoặc đi đường btree với chi nhánh nhỏ.

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4.

  | đường lách | cách sửa | kiểm thử CI |
  |---|---|---|
  | **1. Connection pool giữ ngữ cảnh** | Chỉ đặt ngữ cảnh bằng `SET LOCAL app.branch_id` hoặc `set_config('app.branch_id', $1, true)` **bên trong giao dịch**. Không bao giờ dùng `SET` mức session. Pool reset connection khi trả về (`DISCARD ALL` / `RESET ALL`), hoặc dùng PgBouncer ở chế độ transaction. Middleware bắt buộc mở giao dịch và đặt branch từ token. | Test hành vi: pool có 1 connection; request A đặt branch 1, request B không đặt gì. Assert B thấy **0 dòng**. Thêm bước lint/grep để fail khi code có `SET app.` mà không có `LOCAL`. |
  | **2. View chạy bằng quyền owner** | `ALTER VIEW ... SET (security_invoker = true)` (Postgres ≥ 15) cho mọi view đọc bảng có RLS. Owner của view không được là superuser hay owner của bảng. | Truy vấn catalog: liệt kê mọi view phụ thuộc bảng có `relrowsecurity` mà `reloptions` thiếu `security_invoker=true`; kết quả phải rỗng. Thêm test hành vi: analyst đặt branch 18 đọc từng view và assert foreign = 0. |
  | **3. Hàm `SECURITY DEFINER`** | Mặc định dùng `SECURITY INVOKER`. Nếu buộc phải dùng DEFINER, hàm phải nhận branch từ `current_setting`, không nhận từ tham số, phải có `WHERE branch_id = ...` tường minh, và đặt `SET search_path` cố định. Đồng thời `REVOKE EXECUTE` khỏi `PUBLIC`. | Truy vấn `pg_proc WHERE prosecdef` để liệt kê hàm DEFINER; danh sách phải nằm trong allowlist đã review. Test hành vi: gọi từng hàm top-k với branch 18 và assert foreign = 0 **và** fill = 1. |
  | **4. Role `BYPASSRLS` / superuser / owner bảng** | Chỉ cấp `BYPASSRLS` cho role ETL không có quyền đăng nhập từ ứng dụng; role ứng dụng không bao giờ là owner của bảng. Bật `ALTER TABLE ... FORCE ROW LEVEL SECURITY` để cả owner cũng bị áp policy. Ghi log mọi phiên của `etl_job`. | Assert `SELECT rolname FROM pg_roles WHERE rolbypassrls OR rolsuper` **bằng đúng** allowlist (ví dụ `{postgres, etl_job}`). Assert mọi bảng có RLS đều có `relforcerowsecurity = true`. Assert role ứng dụng không sở hữu bảng nào. |

  Ngoài bốn mục trên, CI nên chạy lại toàn bộ `python lab.py leak` và fail nếu bất kỳ dòng nào lệch khỏi "đúng kỳ vọng".

- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó:
  - **Cơ chế:** Qdrant không có cơ chế tương đương RLS ở mức dòng. Việc bắt buộc lọc phải nằm ở **lớp truy cập**:
    1. Ứng dụng không gọi Qdrant trực tiếp. Mọi lệnh search đi qua một service hoặc wrapper duy nhất. Wrapper lấy `branch_id` từ token đã xác thực, không lấy từ tham số request, rồi **luôn chèn** điều kiện `must: [{key: "branch_id", match: {value: ...}}]` vào filter. Request nào không có ngữ cảnh chi nhánh thì bị từ chối (fail-closed, giống Postgres).
    2. Qdrant chỉ mở trong mạng nội bộ, có API key hoặc JWT, và chỉ wrapper giữ khoá.
    3. Tạo payload index kiểu `keyword` trên `branch_id` (có thể đánh dấu tenant). Index này giúp Qdrant chọn đúng đường như số đo cho thấy: chi nhánh nhỏ (1 864 và 358 điểm, dưới `full_scan_threshold` khoảng 2 560) đi đường quét exact với recall 1.0; chi nhánh lớn (17 605 điểm) đi filtered HNSW với recall 0.9967. Qdrant không bị lỗi fill như post-filter của Postgres.
    4. Phương án cách ly mạnh hơn: tách collection hoặc shard key riêng cho từng chi nhánh.
    5. Kiểm thử CI giống C4: gọi qua wrapper không kèm branch phải bị lỗi hoặc trả 0 dòng; gọi với branch X phải cho foreign = 0 và fill = 1.
  - **Cái giá:**
    - **An ninh chỉ có một lớp:** toàn bộ phụ thuộc vào code của wrapper. Ai giữ API key, hoặc một bug quên chèn filter, sẽ đọc được toàn ngân hàng. Không có lớp phòng thủ thứ hai như RLS trong database. Vì vậy cần review chặt, bắt buộc mọi truy cập qua wrapper, và ghi audit log mọi request.
    - **Hiệu năng:** ở chi nhánh 1, p99 của Qdrant là 9.69 ms, so với 2.92 ms của Postgres iterative-strict. Đổi lại recall cao hơn (0.997 so với 0.937). Duy trì payload index tốn thêm RAM, và việc dựng thêm cạnh trong đồ thị HNSW cho filter làm tăng thời gian build (nạp Qdrant 13.8 s so với Postgres 0.6 s).
    - **Vận hành:** nếu tách collection theo chi nhánh, mỗi chi nhánh có một đồ thị riêng. Với hàng trăm chi nhánh, chi phí RAM, số segment và công vận hành tăng đáng kể, và truy vấn xuyên chi nhánh hợp lệ (ví dụ ETL, kiểm toán) trở nên khó hơn.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: `results/leaderboard.csv` mới có **một** dòng, ứng với lượt race duy nhất (`results/race-attempts.csv`, 1/3 lượt): `2026-12-07 23:38:14, hv2A202603878, qd-int8, build mặc định, ef=64`. Kết quả: **QPS 1 286.6, p99 33.09 ms, recall 0.956, ghosts 0, write_ratio 0.996, mem 446.1 MB, size 402.0 MB, `slo_met = False`, `failed = "p99,no_errors"`, score 0.0**. Tệp chi tiết: `results/race-hv2A202603878-qd-int8-20261207-233814.json`. Lượt này **trượt 2/6 điều kiện**:

- p99 33.09 ms > 25 ms;
- có 1 lỗi gRPC `StatusCode.INTERNAL "Exception deserializing response!"`.

Bốn điều kiện còn lại đạt: recall, 0 ghost, độ tươi, ghi kịp. `submission/race-config.json` (`qd-int8`, `opt=""`, `set="ef=64"`) khớp đúng dòng này.

`insert_lag_p99_s`: **0.123 s** (p50 0.063, max 0.269; ngưỡng 2 s) · `erasure_lag_p99_s`: **0.126 s** (p50 0.073, max 0.308) · `write_ratio`: **0.996** (2 995/3 000 insert, 239/240 khách bị xoá, 656 dòng)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:

1. **Chọn Qdrant int8 thay vì `pg-hnsw` vì số đo của Phần B.** Ở recall ≈ 0.95:
   - `qd-int8 ef=64` đạt 2 922 QPS với p99 4.73 ms.
   - `pg-hnsw ef_search=40` đạt 2 285 QPS với p99 7.90 ms (`results/sweep.csv`).
   - Chênh +28 %, lớn hơn mức nhiễu khoảng 10 % đo ở B2.

   Khi có ghi, tập dượt `pg-hnsw ef_search=40` giữ được p99 22.46 ms và recall 0.953, nhưng `insert_lag_p99_s` = **9.09 s**, vượt xa ngưỡng 2 s (`results/churn-pg-hnsw-20261207-222251.json`). Lý do là server đã bão hoà CPU (`server_cores` 3.98/4, giống mức bão hoà khoảng 3.9 core ở A3), nên các lệnh chèn vào đồ thị HNSW phải xếp hàng sau 16 client đọc. Qdrant giữ lag khoảng 0.12 s.
2. **Chọn `ef=64` chứ không phải `ef=32` (rẻ nhất đạt ≥ 0.90 ở B1) vì cần biên an toàn cho recall.** `ef=32` chỉ đạt recall 0.9070, sát ngưỡng 0.90. B2 cho thấy mức nhiễu khi chạy lại không nhỏ, và recall ở lượt đua đo trên tập sống sau khi đã chèn và xoá. Với `ef=64`, recall ở lượt đua là **0.956**, dư 0.056. Không chọn `rescore=0` vì tập dượt cho thấy int8 không chấm lại bằng vector gốc thì recall chạm trần dưới 0.90:
   - `ef=64, rescore=0`: recall 0.8852 (`churn-qd-int8-20261207-230622.json`);
   - `ef=128, rescore=0`: recall 0.8987 (`churn-qd-int8-20261207-230759.json`).

   Cấu hình `ef=64, rescore=0` là lần duy nhất có p99 đạt (21.65 ms), nhưng lại trượt recall.
3. **p99 vượt ngưỡng vì 16 client đã nằm sau đầu gối.** Ở A3, đầu gối nằm ở conc ≈ 8. Ở conc = 16, `pg-hnsw` chỉ đọc đã có p99 17.7 ms, tức 70 % ngân sách. Cộng thêm 50 insert/s và 4 khách xoá/s thì không còn biên. Dòng thời gian trong json cho thấy tải xấu dần theo thời gian chứ không đứng yên:
   - p99 theo cửa sổ 5 s tăng từ 25.1 ms (t = 0) lên 31.6 ms (t = 40) rồi 86.1 ms (t = 55);
   - QPS giảm từ 1 705 xuống 685.

   Cơ chế: `stats_after` có `live_rows` = 97 339 nhưng `indexed` = 95 000. Khoảng 2 339 điểm mới nằm trong segment chưa có HNSW, nên mỗi truy vấn phải quét vét cạn phần này, và phần đó lớn dần suốt lượt đua. Theo Little (16 = X × R), R tăng thì QPS phải giảm. Đây là cùng một dạng lỗi "rẽ sang quét exact khi tập nhỏ" mà Qdrant tự áp dụng ở C2 và C5 (`full_scan_threshold` khoảng 2 560): rẻ với một chi nhánh 358 điểm, nhưng tốn kém khi bị gọi ở mọi truy vấn.
4. **Phần ghi đạt hết là đúng như kỳ vọng từ cơ chế của từng engine.** Qdrant ghi bằng `upsert(wait=True)` vào segment ghi và xoá theo danh sách id. Một khách được xoá trọn trong một lệnh, nên không có trạng thái xoá dở. Kết quả: 0 ghost, erasure lag p99 0.126 s, write_ratio 0.996.

   Để so sánh, `pg-vchordrq` cũng ghi rẻ (insert lag 0.11–0.18 s) nhưng p99 lên 52–67 ms (`churn-pg-vchordrq-*.json`). Điều này khớp với mức QPS thấp hơn HNSW khoảng 38 % ở B1. Còn `pg-halfvec`, dù index nhỏ hơn một nửa (185.6 MB so với 371.1 MB trong `results/state.json`), vẫn có p99 39.18 ms và insert lag 37.2 s. Vector nhẹ hơn không cứu được khi CPU đã bão hoà.
5. **Hai lỗi còn lại không chỉ đến từ index, và có hệ quả cho việc chấm lại.**
   - Lỗi `no_errors` là lỗi giải mã phản hồi gRPC phía client.
   - `server_cores` của Qdrant chỉ là 3.35 trên 4 core được ghim, trong khi Postgres ở A3 đạt khoảng 3.9. Như vậy một phần độ trễ có thể nằm ở client Python/gRPC trên Windows chứ không ở server.
   - Một tập dượt khác cùng cấu hình `ef=64` cũng ra p99 58.46 ms kèm 16 lỗi (`churn-qd-int8-20261207-222805.json`), còn lần dượt tốt nhất là 28.69 ms. Cấu hình này dao động khoảng 2 lần giữa các lần chạy, đúng mức nhiễu p99 đã thấy ở B2.

   Kết luận: với máy này, chưa cấu hình nào đã thử đạt cả 6 điều kiện. Cấu hình gần nhất trượt p99 khoảng 15 % (`ef=64`) hoặc trượt recall khoảng 0.015 (`rescore=0`). Lượt race tiếp theo chỉ nên chạy sau khi một lần `churn` đạt đủ 6 điều kiện có biên.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): **pgvector (HNSW) trong Postgres sẵn có**, với ba điều kiện kèm theo:

- tách đọc ra các replica để không node nào chạy quá khoảng 70 % CPU (A3: 3 replica);
- định tuyến chi nhánh nhỏ sang exact-btree;
- chưa lên production khi chưa đo lại độ tươi ở tải đó.

Không chọn Qdrant: Qdrant nhanh hơn ở B1 nhưng trượt p99 ở Phần D, và là một hệ thống thứ hai phải tự dựng phân quyền, backup và log để đạt cùng cấp độ an toàn.

1. **Số đo:**
   - **QPS tại recall ≥ 0.90** (`pg-hnsw ef_search=20`, `results/sweep.csv`): recall 0.9102, 3 372 QPS ở c = 8.
   - **Cấu hình chọn** (`ef_search=40`): recall 0.9554, 2 285 QPS, p99 7.90 ms ở c = 8 và 17.7 ms ở c = 16 (`ramp.csv`).
   - **catch@1%** với HNSW m=16, ef_search=40: 0.876 / 0.886 qua hai lần build, so với exact 0.8915 (`fraud.csv`).
   - **Fill ở chi nhánh 1 %** (chi nhánh 18): `rls` chỉ đạt **0.04**. `rls-iterative` đạt 1.00 nhưng p99 31.17 ms; exact-btree đạt 1.00 với p99 2.59 ms (`branch.csv`).
   - **Khi có ghi đồng thời:** p99 22.46 ms, 0 ghost, nhưng insert lag p99 **9.09 s > 2 s** (`churn-pg-hnsw-20261207-222251.json`). Đây là rủi ro mở.
2. **Cô lập chi nhánh:**
   - **Cơ chế:** RLS với `FORCE`, ứng dụng chạy bằng role `analyst` (NOBYPASSRLS), ngữ cảnh đặt bằng `SET LOCAL`/`set_config(..., true)` trong từng giao dịch. Thiếu ngữ cảnh thì trả 0 dòng (fail-closed).
   - **Đã kiểm thử:** 8/8 phép thử của `leak-20261207-221124.json` cho kết quả đúng kỳ vọng. Bốn đường lách (pool, view, `SECURITY DEFINER`, `BYPASSRLS`) đều rò được (17 605 / 178 136 / 9 / 178 136 dòng lạ) và đã có cách sửa cùng kiểm thử CI (C4).
   - **Rủi ro còn lại:**
     - superuser và `etl_job` vẫn đọc được toàn ngân hàng;
     - các view hoặc hàm thêm sau này có thể mở lại đường rò nếu CI không chặn;
     - RLS lọc sau index nên có thể hỏng fill một cách im lặng (C1);
     - RLS cộng thêm độ trễ (p99 8–12 ms).
3. **Dữ liệu nhạy cảm và quyền xoá:**
   - **Phân loại:** lịch sử giao dịch là dữ liệu nhạy cảm theo NĐ 356/2025 Đ4 k1 điểm k. Vì vậy bắt buộc phân quyền hạn chế và có biện pháp bảo mật (Đ4 k2). Embedding được coi là **dữ liệu cá nhân**: nó tính từ giao dịch của một khách, và qua bảng lineage vẫn giúp xác định được khách đó. Dữ liệu này chưa được khử nhận dạng (Luật 91/2025 Đ2 k1), và dữ liệu đã mã hoá vẫn là dữ liệu cá nhân (Đ12 k1).
   - **Quyền xoá:** Luật 91 Đ4 k1 điểm d và Đ14 k1.
   - **Cơ chế xoá:** tra bảng lineage `customer_id` → danh sách id, rồi chạy **một** lệnh `DELETE ... WHERE id = ANY(...)`, nên khách được xoá trọn hoặc không bị xoá gì. Kết quả 0 ghost.
   - **Thời hạn:** `erasure_lag_p99_s` đo được là 8.92 s (pg) và 0.126 s (Qdrant). Thời hạn luật định là phản hồi trong 2 ngày làm việc và thực hiện trong 20 ngày (NĐ 356 Đ5 k4). Nút thắt vì vậy nằm ở **quy trình** (xác minh yêu cầu, xét ngoại lệ, xử lý bản sao lưu), không nằm ở kỹ thuật.
   - **Xoá trên đĩa:** `DELETE` chỉ làm bản ghi không còn được trả về. Tuple, nút trong đồ thị HNSW, WAL và bản sao lưu vẫn còn dữ liệu cho đến khi `VACUUM`. Ở Qdrant, optimizer gộp segment cũng có độ trễ tương tự. Để đạt yêu cầu "biện pháp an toàn, chặn khôi phục trái phép" (Đ14 k3) cần:
     - chạy `VACUUM` sau mỗi lô xoá;
     - giới hạn thời gian giữ WAL;
     - mã hoá bản sao lưu và đặt thời hạn giữ có giới hạn.
   - **Ngoại lệ được giữ lại:** khi dữ liệu thuộc diện phòng, chống tội phạm (Đ14 k2, dẫn Đ19 k1 điểm b) hoặc luật chuyên ngành buộc lưu giữ, ngân hàng được giữ lại hồ sơ. Khi đó vector được **chuyển khỏi bảng phục vụ** sang một bảng lưu trữ có quyền truy cập hạn chế và có log, và ngân hàng phải thông báo lý do cho chủ thể (Đ14 k5).
4. **Vận hành theo TT 09/2020** (chưa kiểm tra các văn bản sửa đổi):
   - **Cấp độ:** bước tra cứu nằm trong luồng phê duyệt thẻ chạy 24/7, nên là **cấp độ 3** (Đ5 k4 điểm c). Nếu ngân hàng có từ 10 triệu khách trở lên thì là cấp độ 4 (Đ5 k5 điểm b), và cả hệ thống lấy theo cấp cao nhất (Đ5 k7).
   - **Loại thông tin:** vector là "thông tin cá nhân" về giao dịch (Đ4 k3). Do NĐ 356 xếp loại này là nhạy cảm, ngân hàng đồng thời xếp nó là thông tin hạn chế tiếp cận (Đ4 k4), nên phải **mã hoá khi lưu** (Đ8 k3) và có phương án chống thất thoát dữ liệu (Đ8 k4).
   - **Sao lưu:** pgvector dùng lại backup sẵn có: tự động trong 24 giờ, đưa bản sao ra nơi khác trong ngày làm việc kế tiếp, thử khôi phục mỗi năm (Đ22). Index có thể build lại từ bảng (60.9 s ở 95k dòng, `state.json`).
   - **Log:** ghi đăng nhập, thay đổi cấu hình, truy cập dữ liệu, lỗi và hiệu năng; giữ 3 tháng trực tuyến tập trung và 1 năm sao lưu (Đ26).
   - **Tài khoản:** `analyst` và `etl_job` mỗi tài khoản gắn với một người chịu trách nhiệm và chỉ dùng đúng mục đích. Tài khoản quản trị đi qua máy trung gian và có giới hạn thời gian (Đ28). Phân quyền tối thiểu (Đ30 k3).
   - **Thêm Qdrant thì phải làm thêm:** phân cấp độ riêng, mã hoá khi lưu, snapshot và thử khôi phục, log tập trung, xác thực và phân quyền riêng, wrapper bắt buộc filter (C5), kiểm tra an toàn trước khi lên production (Đ37, Đ42), và hệ thống dự phòng thay thế được trong 4 giờ (Đ49–52).
5. **Rollback:**
   - Index mới được tạo bằng `CREATE INDEX CONCURRENTLY` song song với index cũ; tham số chọn index nằm sau một feature flag. Đây là phương án khôi phục theo Đ41.
   - Thời gian quay lại:
     - đổi `ef_search` hoặc tắt flag: vài giây;
     - xoá index mới khi index cũ vẫn còn: vài phút;
     - nếu index cũ đã bị xoá thì phải build lại (60.9 s ở 95k, và nhiều giờ ở quy mô 100 triệu).
   - Nút thắt thật là **thời gian phát hiện**: nhãn gian lận về chậm nhiều ngày. Vì vậy trước khi chuyển hẳn, chạy song song (shadow) và so điểm với exact trên một mẫu truy vấn, đồng thời cảnh báo theo fill và phân bố điểm.
6. **Giới hạn của bằng chứng:**
   - PaySim là dữ liệu mô phỏng, và catch dao động khoảng ±0.009 cùng với mỗi lần build.
   - Cohere 768 chiều chỉ là proxy độ khó, metadata ngân hàng là gán giả lập.
   - Tải closed loop đánh giá thấp đuôi độ trễ.
   - 100K vector nằm gọn trong RAM, khác quy mô thật.
   - Chỉ đo trên một máy (4 core ghim, Windows) và mỗi điểm chạy ít lần; độ tươi mới đo ở mức CPU bão hoà.
   - Lượt race Phần D đã trượt, tức là chưa có cấu hình nào được chứng minh đạt đủ SLO.
   - Phần pháp lý dựa trên tóm tắt của người soạn lab, không phải tư vấn pháp lý.

## Ghi chú dùng AI

**Công cụ:** Claude (Anthropic, model Claude Opus 5.5), dùng qua giao diện chat claude.ai.

**Dùng vào việc gì:**
- **Soạn văn bản:** AI soạn bản nháp câu trả lời cho các Phần A–E từ đó: bảng số liệu, lập luận cơ chế, memo.
- **Tính toán phụ:** kiểm định luật Little (X × R), ngoại suy tuyến tính ngưỡng cần ANN, số replica, độ lệch chuẩn/CV của 3 lần chạy B2, sai số chuẩn của catch@1%, fill kỳ vọng `ef_search × tỉ lệ` ở C1.
- **Gợi ý cơ chế:** giải thích vì sao fill < 1, vì sao recall giảm nhiều hơn catch, các đường lách RLS, và vì sao p99 tăng dần trong lượt race (điểm mới chèn chưa vào HNSW).

**Phần tôi tự kiểm lại bằng số đo:**
- Đối chiếu từng con số trong bảng A–D với tệp gốc trong `results/` (dòng và tham số tương ứng).
- Chạy lại các phép tính Little, CV, fill kỳ vọng và ngoại suy.
- Sửa lại A2 theo đúng bộ nhớ PaySim 70 119 dòng × 10 chiều. Bản nháp AI ban đầu dùng nhầm 95 000 dòng của Cohere.
- Sửa ghi chú overhead RLS ở C2 theo mã đo thực tế trong `branch_search`. Overhead đến từ các lượt đi về BEGIN/SET LOCAL/set_config/COMMIT, không phải từ việc đánh giá policy như bản nháp nói.
- Xác nhận lượt race trượt SLO (p99 33.09 ms, 1 lỗi) bằng `results/race-hv2A202603878-qd-int8-20261207-233814.json`.
- Đối chiếu các điều, khoản pháp lý trong memo với `docs/LEGAL_NOTES.md`. Chưa đối chiếu với bản chính thức, và chưa kiểm tra các văn bản sửa đổi TT 09/2020.

**Phần chưa kiểm chứng bằng số đo của tôi:** giải thích lỗi gRPC phía client, giả thuyết insert lag giảm khi tách replica (Phần E), và phần lý thuyết về `halfvec`. Các ý này ghi rõ là giả thuyết hoặc rủi ro mở.
