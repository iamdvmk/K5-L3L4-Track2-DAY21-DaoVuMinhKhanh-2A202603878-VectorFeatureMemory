# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Đào Vũ Minh Khánh · MSSV: 2A202603878 · Mã học viên (`--team`): hv2A202603878

Máy đo: CPU Intel Core i5-14400F, 16 lõi, RAM 16 GB, Windows 11 (Docker Desktop/WSL2), `compose.yaml`, Python 3.13

Quy ước: mọi con số lấy từ `results/` (tên tệp ghi sau số). Số thời gian build và RAM lúc build lấy từ đầu ra lệnh `build`, vì `results/state.json` chỉ giữ lần build cuối của mỗi họ engine.

## Phần A: ngân sách SLO

**A1.** Ngân sách 100 ms (ước lượng):

| Bước | ms | Lý do |
|---|---:|---|
| Mạng vào + API gateway | 10 | Một lượt mạng cùng region, TLS giữ kết nối, kiểm token |
| Lấy feature online | 15 | 1–2 lần đọc key-value, có thể nhiều key |
| Tạo vector giao dịch | 10 | Tính trong process, không qua mạng |
| **Tra vector** | **≤ 25 (p99)** | Bước nặng nhất (DB + duyệt index). Đo được p99 7.7 ms ở conc=1 và 17.7 ms ở conc=16 (`ramp.csv`), nên 25 ms khả thi |
| Model + rule engine | 15 | GBM vài trăm feature cộng rule cứng |
| Quyết định + mạng ra | 10 | Audit log ghi bất đồng bộ |
| Dự phòng (GC, retry, jitter) | 15 | Chỗ cho sự kiện hiếm và dữ liệu tăng |

**Vì sao đặt SLO trên p99:** mỗi request là một giao dịch thật. Quá hạn thì chỉ còn duyệt "mù" (lọt gian lận) hoặc từ chối (mất doanh thu). Ở 2 000 TPS, 1 % đuôi là 20 giao dịch/giây. Trung bình che mất đuôi: ở conc=32, mean 14.3 ms nhưng p99 38.2 ms (`ramp.csv`). Luồng nhiều bước nối tiếp còn dễ dính đuôi của ít nhất một bước.

**A2.** Exact search trên PaySim (`fraud.csv`, `index=none`): **p50 9.66 ms, p99 18.34 ms**; recall 1.0, AUC 0.9796, catch@1% 0.8915.
- **Độ trễ:** ở 70 119 dòng × 10 chiều chưa bắt buộc ANN. Quét tuần tự tăng tuyến tính theo N, nên p99 chạm 25 ms khi N ≈ 70 119 × 25 / 18.34 ≈ **95 600 dòng**, chỉ cần tăng khoảng 36 %. Ngoại suy chỉ đúng với 10 chiều; chi phí tỉ lệ N × d nên vector nhiều chiều hơn có ngưỡng thấp hơn.
- **Thông lượng:** nếu mỗi truy vấn exact tốn khoảng 10 ms CPU (giả định, p50 còn gồm mạng và client), một core chỉ phục vụ khoảng 100 QPS, tức khoảng 20 core cho 2 000 TPS. ANN là bắt buộc cho production; so trên cùng dữ liệu PaySim xem B3c.

**A3.** Đầu gối (`ramp.csv`, `ramp.png`, pg-hnsw `ef_search=40`):

| conc | QPS | Mức tăng | p99 (ms) | server_cores | L = X·R |
|---:|---:|---:|---:|---:|---:|
| 4 | 1 727 | | 5.2 | 2.65 | 4.01 |
| **8** | **2 079** | +20 % | **9.9** | 3.69 | 8.00 |
| 16 | 2 260 | +9 % | 17.7 | 3.92 | 16.00 |
| 32 | 2 239 | −1 % | 38.2 ✗ | 3.93 | 32.04 |

- **Đầu gối ở conc ≈ 8:** từ 8 lên 16, QPS chỉ +9 % nhưng p99 +79 %; `server_cores` bão hoà quanh 3.9/4 lõi ghim, không bị throttle. Điểm vận hành tối đa còn đạt SLO là conc=16.
- **Little:** X·R khớp `conc` trong 0.3 % ở mọi mức (phải dùng mean, không dùng p50). Điều đó xác nhận tải vòng kín không lỗi và phép đo nhất quán. Sau đầu gối, phần R tăng thêm là thời gian xếp hàng: thời gian phục vụ chỉ khoảng 3.92 / 2 260 ≈ 1.7 ms CPU mỗi truy vấn.
- **Replica cho 2 000 TPS:** một replica sẽ chạy ở ρ ≈ 2 000 / 2 260 ≈ 0.88; traffic thật là vòng mở nên hàng đợi sẽ bùng. Giữ ρ ≤ 70 % thì mỗi replica nhận khoảng 1 580 QPS, cần 2; cộng N+1 thành **3 replica** (bình thường ρ ≈ 30 %, mất một node thì ρ ≈ 44 %). Giả định: đo trên Cohere 768 chiều, vòng kín, Postgres 4 lõi.

## Phần B: index và đánh đổi

**B1.** QPS ở c=8 (`sweep.csv`), kèm `results/pareto.png`:

| engine | `--opt` | build (s) | index (MB) | RAM (MB) | `--set` rẻ nhất ≥ 0.90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 60.9 | 371.1 | 838.7 | `ef_search=20` | 0.9102 | 3 154 (TB 3 lần, B2) |
| pg-vchordrq | `lists=300,build_threads=4` | 9.4 | 394.4 | 877.4 | `probes=10` | 0.9117 | 2 079 |
| qd-int8 | mặc định | 8.1 (+7.9 nạp) | disk 755 (cả collection) | 893.2 | `ef=32` | 0.9070 | 3 306 |

- Ở ngưỡng 0.90, pg-hnsw và qd-int8 chênh khoảng 5 %, dưới ngưỡng nhiễu 10 % (B2), nên coi là hoà. Ở recall ≈ 0.95, qd-int8 `ef=64` đạt 2 922 QPS (p99 4.73 ms), hơn pg-hnsw `ef_search=40` (2 285 QPS, p99 7.90 ms) khoảng 28 %. Recall hai bên chưa bằng nhau (0.9501 so với 0.9554) và mỗi điểm đo một lần, nhưng mức chênh vẫn vượt nhiễu.
- **VectorChord so với HNSW:** build nhanh hơn khoảng 6.5 lần (9.4 s so với 60.9 s). So sánh công bằng vì HNSW cũng build song song (`max_parallel_maintenance_workers=3` trong `compose.yaml`). Cái giá: QPS thấp hơn khoảng 34–39 % ở cùng recall, p99 c=8 gần gấp đôi ở recall ≈ 0.96 (15.1 so với 7.9 ms), index lớn hơn một chút, và tâm cụm cũ dần khi dữ liệu trôi.
- **halfvec** (đo thật, `state.json`): index **185.6 MB so với 371.1 MB, giảm 50 %**. Bảng không giảm, vì index chỉ dựng trên biểu thức `emb::halfvec(768)` và cột vẫn là `vector` float32. Build lại **chậm hơn**: 100.4 s so với 59.4 s. Dưới tải churn, QPS 1 098 và p99 39.18 ms (`churn-pg-halfvec-*.json`). Lý thuyết "nửa số byte thì nhanh hơn" không đứng được trên máy này.

**B2.** pg-hnsw `ef_search=20`, c=8, 3 lần chạy (`sweep.csv`): QPS 3 072 / 3 124 / 3 265, trung bình 3 154, σ ≈ 100 (CV 3.2 %). Tính cả lần trong sweep (3 372) thì dao động 9.8 %. Recall 0.9102 cả 3 lần (cùng đồ thị, cùng truy vấn thì tất định). p99 1 client dao động 2.2 lần (4.24–9.49 ms).
- **Ngưỡng tin được:** QPS chênh ≥ khoảng 10 %; p99 1 client chênh ≥ khoảng 2 lần. Áp vào B1: qd-int8 `ef=32` và pg-hnsw `ef_search=20` là hoà; +28 % và −38 % là khác biệt thật.

**B3.** PaySim (`fraud.csv`): bộ nhớ 70 119 dòng (step ≤ 327), 9 526 truy vấn (4 526 gian lận), k=10. HNSW build 2 lần với cùng tham số, ô `a / b` là lần 1 / lần 2.

| index | tham số | recall | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| exact | — | 1.0000 | 1.00 | 0.8915 | 0.9796 | 18.34 |
| hnsw m=16, ef_c=64 | `ef_search=5` | 0.485 / 0.482 | **0.50** | 0.862 / 0.873 | 0.963 / 0.966 | 1.20 / 1.79 |
| | `ef_search=10` | 0.967 / 0.950 | 1.00 | 0.866 / 0.883 | 0.975 / 0.977 | 1.54 / 2.13 |
| | `ef_search=40` | 0.977 / 0.964 | 1.00 | 0.876 / 0.886 | 0.976 / 0.978 | 2.19 / 2.10 |
| hnsw m=4, ef_c=16 | `ef_search=10` | 0.856 / 0.793 | 1.00 | 0.880 / 0.861 | 0.979 / 0.972 | 1.43 / 1.78 |
| | `ef_search=40` | 0.887 / 0.825 | 1.00 | 0.888 / 0.871 | 0.979 / 0.974 | 1.21 / 2.27 |
| ivfflat lists=265 | `probes=2` | 0.978 | 1.00 | 0.893 | 0.979 | 1.46 |
| | `probes=4` | 0.999 | 1.00 | 0.891 | 0.980 | 2.28 |

Nhiễu của catch: sai số chuẩn do lấy mẫu là √(0.89·0.11/4 526) ≈ 0.005. Chênh giữa hai lần build cùng cấu hình lớn hơn, 0.01–0.025, nên đó mới là ngưỡng tin được.

- **B3a.** `ef_search=5` cho fill = 0.50 ở mọi cấu hình. Nguyên nhân: HNSW của pgvector chỉ giữ `ef_search` ứng viên, nên khi `ef_search` (5) < k (10) thì quét dừng sau 5 dòng; recall bị chặn ở 0.5. **Không có exception**: Postgres trả 5 dòng như một kết quả hợp lệ. Phát hiện trong production bằng **fill = số dòng trả về / k** ghi cho từng truy vấn, cảnh báo khi p1 < 1, kèm counter `ann_underfilled_total`.
- **B3b.** Từ exact xuống `ef_search=5`, recall mất khoảng 52 % nhưng catch chỉ mất 2.1–3.3 % tương đối. Với m=4 `ef_search=10`, recall mất 14–21 %, catch mất 1.3–3.4 %. Catch không đi theo recall một cách đơn điệu: ivfflat `probes=2` có catch 0.893, cao hơn exact; chênh catch giữa các cấu hình cỡ chênh giữa hai lần build. Điểm gian lận là **trung bình nhãn có trọng số 1/(khoảng cách + 0.001)** (`vlab/bank.py`), còn recall tính 10 láng giềng ngang nhau. Cơ chế: gian lận tập trung ở TRANSFER/CASH_OUT. **Kết luận cho hội đồng:** recall là chỉ báo sớm, đo được mà không cần nhãn; còn SLO chất lượng nên đặt trên catch@FPR, kèm điều kiện fill = 1.
- **B3c.** Ở 70k dòng, ivfflat `probes=4` cho catch 0.891, trùng exact, với p99 2.28 ms so với 18.34 ms, nhanh hơn khoảng 8 lần. Ở 100 triệu giao dịch (gấp khoảng 1 426 lần), exact cần khoảng 26 s cho p99, không khả thi. HNSW cần khoảng 342 B/dòng, tức khoảng 34 GB index, phải shard. IVF cần khoảng 7 GB nhưng `lists` phải cỡ √N.
- **B3d.** Tỉ lệ gian lận theo tuần (`data/paysim/paysim-stats.json`, in bởi `bank-prepare`): 0.0023 / 0.0015 / 0.0034 / 0.0188 / 0.0282. Bộ nhớ dừng ở step 327 (khoảng 2 tuần), nên truy vấn rơi vào các tuần 2–4, đúng lúc tỉ lệ gian lận tăng 8–19 lần. Mẫu gian lận mới chưa có trong bộ nhớ nên catch dự kiến giảm. Vì vậy cần luật độ tươi: ca vừa xác nhận phải vào bộ nhớ nhanh (Phần D, ≤ 2 s). Giới hạn cứng là độ trễ gán nhãn (chargeback, điều tra).

## Phần C: lọc theo chi nhánh và RLS

`branch.csv`: 180 000 dòng, 300 truy vấn, k=10, `ef_search=40`. Chi nhánh 1 (9.78 %, 17 605 dòng), 18 (1.04 %, 1 864 dòng), 95 (0.20 %, 358 dòng). Mỗi ô ghi fill / recall / p99 ms. Mọi dòng có `foreign_rows = 0`.

| chế độ | chi nhánh 1 | chi nhánh 18 | chi nhánh 95 |
|---|---|---|---|
| post-filter | **0.39** / 0.373 / 1.35 | **0.04** / 0.044 / 15.27 | 1.00 / 1.000 / 1.79 (btree) |
| iterative-strict | 1.00 / 0.937 / 2.92 | 1.00 / 0.920 / 6.41 | 1.00 / 1.000 / 1.19 (btree) |
| iterative-relaxed | 1.00 / 0.945 / 3.01 | 1.00 / 0.953 / 8.31 | 1.00 / 1.000 / 1.66 (btree) |
| exact-btree | 1.00 / 1.000 / **21.62** | 1.00 / 1.000 / 2.59 | 1.00 / 1.000 / 1.31 |
| rls | **0.39** / 0.373 / 11.65 | **0.04** / 0.044 / 10.20 | 1.00 / 1.000 / 8.06 (btree) |
| rls-iterative | 1.00 / 0.937 / 8.42 | 1.00 / 0.920 / 31.17 | 1.00 / 1.000 / 8.25 (btree) |
| qdrant | 1.00 / 0.997 / 9.69 (filtered HNSW) | 1.00 / 1.000 / 3.30 (exact) | 1.00 / 1.000 / 2.51 (exact) |

- **C1.** Post-filter lấy 40 ứng viên trên toàn ngân hàng rồi mới lọc, nên fill kỳ vọng = min(1, 40 × tỉ lệ / 10): 0.39, 0.04, 0.008. Số đo khớp ở chi nhánh 1 và 18. Chi nhánh 95 lệch vì planner bỏ HNSW, chuyển sang btree (exact). Ở chi nhánh 18, giao dịch viên gần như không thấy láng giềng nào (trung bình 0.4 dòng/truy vấn). **"0 dòng lạ" chưa đủ:** kiểm thử đó chứng minh *an toàn* chứ không chứng minh *đúng*; một truy vấn trả 0 dòng vẫn qua. CI phải kiểm thêm fill = 1, recall so với exact ≥ 0.9, và plan `EXPLAIN` đúng như kỳ vọng.
- **C2.** Ở chi nhánh 95, mọi chế độ Postgres đều đi `btree bitmap + sort`: quét 358 dòng rẻ hơn duyệt đồ thị, nên recall 1.0. Exact-btree ở chi nhánh 1 tốn p99 21.62 ms, sát 25 ms (khoảng 1.2 µs × số dòng). **Luật chọn đường:** N_b ≤ khoảng 3–5 nghìn dòng thì dùng exact-btree; lớn hơn thì dùng HNSW với `iterative_scan`, không bao giờ post-filter trần. Định tuyến trong ứng dụng theo bảng đếm dòng, không phó mặc planner. RLS cộng khoảng 1.5–2 ms vào p50, phần lớn do mỗi truy vấn đo cả transaction (BEGIN, SET LOCAL ROLE, set_config, truy vấn, COMMIT: khoảng 5 lượt đi về). Riêng p99 31.17 ms của rls-iterative ở chi nhánh 18 mới đo một lần.
- **C3.** Strict giữ đúng thứ tự khoảng cách nhưng recall thấp hơn; relaxed cao hơn (+0.008 ở chi nhánh 1, +0.033 ở chi nhánh 18), còn p99 hai bên trong mức nhiễu. Relaxed có thể trả dòng lệch thứ tự, nên phải sắp lại: `WITH c AS MATERIALIZED (... ORDER BY emb <-> q LIMIT k) SELECT ... FROM c ORDER BY d + 0`. Thiếu `+ 0` thì PG 17 trở lên có thể dùng lại thứ tự bên trong và **bỏ qua bước sort**, nên kết quả vẫn lệch thứ tự mà không báo lỗi (`vlab/txstore.py`).
- **C4.** `leak-20261207-221124.json`, 8/8 phép thử đúng kỳ vọng:

| phép thử | thấy | lạ | cách sửa | kiểm thử CI |
|---|---:|---:|---|---|
| analyst + `SET LOCAL` | 1 864 | 0 | đường an toàn | — |
| quên đặt branch | 0 | 0 | fail-closed | — |
| **pool giữ `SET` session** | 17 605 | **17 605** | chỉ dùng `SET LOCAL`/`set_config(...,true)` trong transaction; `DISCARD ALL` khi trả connection | pool 1 connection: A đặt branch, B không đặt, assert B thấy 0 dòng; lint chặn `SET app.` thiếu `LOCAL` |
| **view của superuser** | 180 000 | **178 136** | `security_invoker = true` | catalog: view trên bảng có RLS thiếu `security_invoker` phải rỗng |
| view invoker | 1 864 | 0 | — | — |
| **hàm SECURITY DEFINER** | 10 | **9** | mặc định INVOKER; DEFINER thì lấy branch từ `current_setting`, `WHERE` tường minh, `search_path` cố định | `pg_proc WHERE prosecdef` phải nằm trong allowlist; gọi hàm assert lạ = 0 và fill = 1 |
| hàm INVOKER | 1 | 0 | an toàn nhưng fill chỉ 0.1, cần `iterative_scan` | — |
| **role BYPASSRLS** | 180 000 | 178 136 | chỉ cấp cho ETL, `FORCE ROW LEVEL SECURITY` | `pg_roles` có `rolbypassrls` hoặc `rolsuper` phải đúng bằng allowlist |

- **C5.** Qdrant dùng filtered HNSW ở chi nhánh 1 (17 605 điểm > `full_scan_threshold` khoảng 2 560, recall 0.997) và quét exact qua payload index (kiểu `INTEGER`) ở chi nhánh 18 và 95 (recall 1.0). Đây cũng chính là luật chọn đường ở C2. Qdrant không có RLS, nên filter phải được **bắt buộc ở lớp truy cập**: một wrapper duy nhất lấy `branch_id` từ token đã xác thực, luôn chèn `must: branch_id`, fail-closed khi thiếu ngữ cảnh; Qdrant chỉ mở trong mạng nội bộ, API key chỉ wrapper giữ; CI kiểm như C4. Cái giá: an ninh chỉ còn một lớp (bug wrapper hoặc lộ key là lộ toàn ngân hàng). Tách collection theo chi nhánh thì an toàn hơn nhưng tốn RAM và công vận hành.

## Phần D: cuộc đua giờ cao điểm

Lượt race duy nhất (1/3, `race-attempts.csv`), `results/leaderboard.csv` và `results/race-hv2A202603878-qd-int8-20261207-233814.json`: qd-int8, build mặc định, `ef=64`. QPS 1 286.6, p99 **33.09 ms**, recall 0.956, 0 ghost, `slo_met = False`, `failed = p99,no_errors`. Lỗi duy nhất là gRPC `StatusCode.INTERNAL "Exception deserializing response!"`. `race-config.json` khớp dòng này.

`insert_lag_p99_s`: **0.123** · `erasure_lag_p99_s`: **0.126** · `write_ratio`: **0.996** (2 995/3 000 insert, 239/240 khách, 656 dòng)

1. **Chọn Qdrant thay vì pg-hnsw:** ở recall ≈ 0.95, Qdrant nhanh hơn 28 % (B1, vượt nhiễu B2). Với pg-hnsw `ef_search=40` dưới tải churn, p99 22.46 ms nhưng **insert lag 9.09 s** với `server_cores` 3.98/4 (`churn-pg-hnsw-20261207-222251.json`): chèn HNSW phải xếp hàng sau 16 client đọc trên cùng 4 lõi. Làm phía ghi rẻ đi (m=8) thì lag còn 0.35 s nhưng p99 lên 32.7 ms và recall 0.867 (`-231807`); hạ `ef_search` xuống 20 lại làm lag tệ hơn (17.6 s, `-222637`).
2. **Chọn `ef=64` chứ không phải `ef=32`:** `ef=32` chỉ có recall 0.907 trên dữ liệu tĩnh, sát ngưỡng. Lượt đua có recall 0.956, dư 0.056. Không chọn `rescore=0` vì int8 không chấm lại thì recall bị chặn dưới 0.90: 0.885 (`ef=64`) và 0.899 (`ef=128`) (`churn-qd-int8-20261207-230622/-230759`), dù p99 đạt 21.65 ms.
3. **p99 vượt vì đuôi xấu dần trong lượt:** p99 theo cửa sổ 5 s tăng từ 25.1 (t=0) lên 31.6 (t=40) rồi 86.1 ms (t=55); QPS giảm từ 1 705 xuống 685. Cuối lượt `live_rows` là 97 339 nhưng `indexed` vẫn 95 000: khoảng 2 339 điểm mới nằm ngoài HNSW và phải quét vét cạn, phần này lớn dần (giả thuyết). Ở B1 chỉ đọc với c=8, cùng cấu hình chỉ có p99 4.73 ms; Qdrant chưa được đo ramp nên chưa có đầu gối riêng.
4. **Phía ghi đạt đúng như cơ chế:** Qdrant ghi bằng `upsert(wait=True)` và xoá trọn một khách trong một lệnh, nên 0 ghost và lag khoảng 0.12 s. pg-vchordrq cũng ghi rẻ (lag 0.11–0.18 s) nhưng p99 52–67 ms; pg-halfvec có lag 37.2 s và p99 39.18 ms (`churn-pg-vchordrq-*`, `churn-pg-halfvec-*`).
5. **Giới hạn môi trường:** `server_cores` của Qdrant chỉ 3.35/4, nên một phần độ trễ có thể nằm ở client Python/gRPC trên Windows. Cùng cấu hình `ef=64`, một lượt dượt cho p99 58.46 ms kèm 16 lỗi khởi động client (`churn-qd-int8-20261207-222805`), lượt tốt nhất 28.69 ms. `mem_mb` giảm từ 882 xuống 435 giữa lúc build và lúc chạy (page cache của WSL2, giả thuyết). Chưa cấu hình nào trong 13 lượt dượt đạt đủ 6 điều kiện.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Lựa chọn: pgvector (HNSW) trong Postgres sẵn có**, kèm ba điều kiện: tách đọc ra replica ở ρ ≤ 70 % (A3: 3 replica); định tuyến chi nhánh nhỏ sang exact-btree (C2); chưa lên production khi chưa đo lại độ tươi ở tải đó. Vì sao memo khác cấu hình đua (qd-int8): Vì Qdrant thắng trong các bản chạy thử, kiểm tra trong results.

1. **Số đo.** `ef_search=20`: recall 0.910, 3 154 QPS (c=8, `sweep.csv`). Cấu hình chọn `ef_search=40`: recall 0.955, p99 7.9 ms (c=8) / 17.7 ms (c=16, `ramp.csv`), catch@1% 0.876 / 0.886 so với exact 0.892 (`fraud.csv`). Fill ở chi nhánh 1 %: rls 0.04, exact-btree 1.00 (p99 2.59 ms) (`branch.csv`). **Rủi ro mở:** dưới ghi đồng thời, insert lag p99 9.09 s > 2 s (`churn-pg-hnsw-20261207-222251.json`).
2. **Cô lập chi nhánh.** RLS + `FORCE`, ứng dụng chạy bằng role `analyst` (NOBYPASSRLS), ngữ cảnh đặt bằng `SET LOCAL` trong từng transaction, fail-closed. 8/8 phép thử leak đúng kỳ vọng; 4 đường lách đều đã có cách sửa và kiểm thử CI (C4). Rủi ro còn lại: superuser và `etl_job` đọc được toàn bộ; view hoặc hàm thêm sau có thể mở lại đường rò; RLS lọc sau index nên fill hỏng im lặng (C1).
3. **Dữ liệu nhạy cảm và quyền xoá.** Lịch sử giao dịch là dữ liệu nhạy cảm (NĐ 356/2025 Đ4 k1 điểm k, k2). Embedding vẫn là dữ liệu cá nhân, vì qua lineage vẫn xác định được khách (Luật 91/2025 Đ2 k1, Đ12 k1). Xoá (Đ4 k1 điểm d, Đ14 k1) bằng một lệnh `DELETE ... WHERE id = ANY(lineage[customer_id])`: 0 ghost, erasure lag p99 8.92 s (pg) / 0.126 s (Qdrant), so với hạn 20 ngày (NĐ 356 Đ5 k4), nên nút thắt là quy trình. Dữ liệu còn trên đĩa (tuple, HNSW, WAL, backup) tới khi VACUUM (25–65 s); để đạt "biện pháp an toàn" (Đ14 k3) cần VACUUM sau mỗi lô xoá, giới hạn WAL, mã hoá backup có hạn giữ. Ngoại lệ (Đ14 k2, Đ19 k1 điểm b): chuyển vector sang kho hạn chế có log và báo chủ thể (Đ14 k5).
4. **TT 09/2020** (chưa kiểm tra văn bản sửa đổi). Cấp độ 3 vì chạy 24/7 (Đ5 k4 điểm c; cấp 4 nếu ≥ 10 triệu khách, k5 điểm b, k7). Vector là thông tin giao dịch (Đ4 k3), xếp vào loại hạn chế tiếp cận (Đ4 k4), nên mã hoá khi lưu và chống thất thoát (Đ8 k3, k4). pgvector dùng lại backup (Đ22), log 3 tháng / 1 năm (Đ26), tài khoản dịch vụ có người chịu trách nhiệm và quyền tối thiểu (Đ28, Đ30). Thêm Qdrant là làm lại tất cả cho hệ thứ hai, cộng wrapper (C5), kiểm tra trước production (Đ37, Đ42), dự phòng 4 giờ (Đ49–52).
5. **Rollback (Đ41).** Index mới tạo song song (`CREATE INDEX CONCURRENTLY`) sau feature flag; quay lại trong vài giây (tắt flag) hoặc vài phút (xoá index mới); build lại mất khoảng 60 s ở 95k dòng. Nút thắt là phát hiện, vì nhãn về chậm: chạy shadow, so với exact trên mẫu, cảnh báo theo fill.
6. **Giới hạn.** PaySim mô phỏng; Cohere chỉ là proxy; vòng kín đánh giá thấp đuôi; 100K vector nằm gọn trong RAM; một máy Windows/WSL2, ít lần chạy; race đã trượt; pháp lý theo LEGAL_NOTES, không phải tư vấn.

## Ghi chú dùng AI

**Công cụ:** Claude (Anthropic), dùng qua giao diện chat claude.ai.

**Dùng vào việc gì:** gỡ lỗi môi trường (kết nối localhost qua IPv6 trên Windows, lỗi khởi động client); soạn bản nháp câu trả lời A–E từ số đo của tôi; tính toán phụ (Little, CV, fill kỳ vọng, ngoại suy); gợi ý cơ chế; đối chiếu số liệu với mã nguồn `vlab/`; rút gọn báo cáo xuống 3–5 trang và sửa các chỗ dẫn sai nguồn.

**Phần tôi tự kiểm lại:** đối chiếu từng con số với tệp trong `results/`; chạy lại các phép tính; sửa A2 theo đúng 70 119 dòng PaySim (bản nháp đầu dùng nhầm 95 000 dòng của Cohere); sửa nguyên nhân độ trễ RLS theo `branch_search`; xác nhận lượt race trượt bằng tệp JSON; đối chiếu điều khoản với `docs/LEGAL_NOTES.md` (chưa đối chiếu bản chính thức, chưa kiểm tra văn bản sửa đổi TT 09/2020).

**Chưa kiểm chứng bằng số đo:** nguyên nhân lỗi gRPC; giả thuyết về điểm chưa index và page cache WSL2; giả thuyết tách replica làm giảm insert lag.