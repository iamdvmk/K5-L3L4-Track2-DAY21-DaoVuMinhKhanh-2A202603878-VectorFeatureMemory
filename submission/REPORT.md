# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đào Vũ Minh Khánh · MSSV: 2A202603878 · Mã học viên (`--team`): 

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

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
