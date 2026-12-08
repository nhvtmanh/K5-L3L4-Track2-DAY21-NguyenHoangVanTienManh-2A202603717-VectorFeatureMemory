# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Hoàng Văn Tiến Mạnh · MSSV: 2A202603717 · Mã học viên (`--team`): `2A202603717`

Máy đo dùng AMD Ryzen 5 5600H (6 lõi vật lý, 12 luồng), RAM 16 GiB, Windows 11 (build 22631) và Python 3.12.16. Docker Desktop (Engine 29.9.3) báo 12 vCPU và 6,70 GiB RAM. `docker inspect d21lab-pg` xác nhận container dùng `compose.yaml`, ghim vào 4 vCPU (`cpuset=0-3`), giới hạn RAM 3 GiB, `/dev/shm` 2 GiB và không đặt CPU quota.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Ngân sách thiết kế 100 ms cho luồng phê duyệt thẻ.

| Bước trong luồng phê duyệt     | Ước lượng (ms) | Lý do                                                      |
| ------------------------------ | -------------: | ---------------------------------------------------------- |
| Mạng và gateway                |             20 | Nhận yêu cầu, chuyển tiếp và trả phản hồi.                 |
| Rule engine                    |             15 | Kiểm tra hạn mức và áp dụng các luật phê duyệt.            |
| Tra vector                     |       25 (p99) | Dành tối đa 25 ms cho truy vấn kNN lấy giao dịch tương tự. |
| Model scoring                  |             25 | Ghép đặc trưng và tính điểm rủi ro.                        |
| Ghi log và hoàn tất quyết định |             15 | Ghi dấu vết kiểm toán và hoàn tất phản hồi.                |
| **Tổng**                       |        **100** | Ngân sách thiết kế của cả luồng.                           |

Mean có thể che khuất các truy vấn chậm. p99 cho biết ngưỡng thời gian mà khoảng 99% truy vấn hoàn thành trong đó. Tại `conc=32`, mean là 15,23 ms nhưng p99 là 38,97 ms, vượt ngân sách tra vector 25 ms. Bảng trên phân bổ thời gian theo thiết kế. Để xác nhận SLO của cả luồng, cần đo p99 end-to-end trực tiếp vì p99 của các bước không cộng được thành p99 của cả luồng. [`results/ramp.csv`, dòng 7](../results/ramp.csv)

**A2.** Exact kNN trên PaySim, một client, lượt 09:23:45 ngày 2026-12-08 (`index=none`, `setting=exact`). Tập tra cứu có 70.119 dòng, 10 chiều. Lượt chạy gửi 9.526 query, gồm 4.526 query fraud, với `k=10`. Recall@10 = 1,0000, catch@1% = 0,8915, precision = 0,346 và AUC = 0,9796. p50 = 10,07 ms, p99 = 14,28 ms. So với ngân sách 25 ms, p99 còn dư 10,72 ms, nên ở quy mô và tải một client đã đo, exact đáp ứng ngân sách tra vector. Số dòng và query được đối chiếu từ tập đầu vào của `_fraud_data()`. [`results/fraud.csv`, dòng 2](../results/fraud.csv) · [`lab.py`](../lab.py)

Giả sử p99 của exact scan tỉ lệ tuyến tính với số dòng và giữ nguyên phần cứng, số chiều, `k` và tải. Dùng p99 gốc 14,284 ms trong CSV, `p99(N) ≈ 14,284 × N / 70.119`.

| Quy mô so với lượt đo | Số dòng | p99 ngoại suy (ms) |
| --------------------- | ------: | -----------------: |
| 2×                    | 140.238 |              28,57 |
| 5×                    | 350.595 |              71,42 |
| 10×                   | 701.190 |             142,84 |

Ngưỡng dự kiến chạm ngân sách là `70.119 × 25 / 14,284 ≈ 122.723` dòng. Nên thử ANN khi tiến gần khoảng 123.000 dòng nếu vẫn giữ ngân sách 25 ms, rồi đo lại p99 và recall ở tải mục tiêu. Đây là ngoại suy từ một điểm đo. Thay đổi cache, băng thông bộ nhớ hoặc concurrency có thể dịch chuyển ngưỡng. [`results/fraud.csv`, dòng 2](../results/fraud.csv)

**A3.** PostgreSQL HNSW trên bộ Cohere với `ef_search=40`: 95.000 live rows, build 66,2 giây, bảng 380,8 MB, index 371,1 MB và `plan_uses_index=true`. Bảy điểm ramp bên dưới thuộc lượt 09:25:07–09:26:26 ngày 2026-12-08. [`results/state.json`, `pg.metrics`](../results/state.json) · [`results/ramp.csv`, dòng 2–8](../results/ramp.csv) · [`results/ramp.png`](../results/ramp.png)

| `conc` |     QPS | Mean (ms) | p99 (ms) | Little’s L | `server_cores` | `errors` |
| -----: | ------: | --------: | -------: | ---------: | -------------: | -------: |
|      1 |   524,5 |      1,91 |     3,15 |       1,00 |           0,67 |        0 |
|      2 | 1.012,2 |      1,98 |     3,85 |       2,00 |           1,36 |        0 |
|      4 | 1.820,1 |      2,20 |     4,11 |       4,00 |           2,69 |        0 |
|      8 | 2.243,7 |      3,57 |     8,10 |       8,01 |           3,81 |        0 |
|     16 | 2.205,0 |      7,26 |    17,36 |      16,01 |           3,96 |        0 |
|     32 | 2.104,2 |     15,23 |    38,97 |      32,05 |           3,94 |        0 |
|     64 | 2.031,5 |     31,59 |   100,82 |      64,18 |           3,96 |        0 |

**Đầu gối và CPU.** Đầu gối nằm trong vùng `conc=4–8`. Từ 4 lên 8 client, QPS tăng 23,3% trong khi p99 tăng từ 4,11 lên 8,10 ms. Từ 8 lên 16 client, QPS giảm còn 2.205,0 và p99 tăng lên 17,36 ms. Ở 32 và 64 client, p99 vượt 25 ms. PostgreSQL dùng trung bình 2,69 lõi tại `conc=4`, 3,81 tại `conc=8` và 3,94–3,96 từ `conc=16` trở lên, sát mức 4 vCPU đã xác minh. `throttled_pct=0` ở cả bảy điểm, phù hợp với container dùng cpuset và không đặt CPU quota. Các số đo cho thấy PostgreSQL tiến tới bão hòa CPU trong phạm vi cpuset. Chọn `conc=8` vì đây là điểm có QPS cao nhất trong các mức đã đo và vẫn đạt ngân sách p99. [`results/ramp.csv`, dòng 2–8](../results/ramp.csv)

**Định luật Little.** Với closed loop, `L = QPS × mean_ms / 1.000`. Tại `conc=8`, `L = 2.243,7 × 3,57 / 1.000 ≈ 8,01`, sát 8. Tính lại cho cả bảy điểm cho ra cột Little’s L trong bảng. [`results/ramp.csv`, dòng 2–8](../results/ramp.csv) · [`docs/GUIDE.md`, mục 2.6](../docs/GUIDE.md#26-phục-vụ-dưới-tải)

**Replica cho 2.000 TPS.** Giả sử mỗi giao dịch gửi một vector query, tải phân phối đều và các replica có năng lực tương đương. Tại `conc=8`, một replica đạt 2.243,7 QPS, p99 = 8,10 ms và `errors=0`. Số replica tối thiểu theo bài lab là `ceil(2.000 / 2.243,7) = 1`. Capacity planning production cần đo tải open loop gồm các đợt tăng tải và tải nền, đồng thời tính phần dự phòng khi mất replica. Closed loop tự giảm tốc độ gửi khi phản hồi chậm, nên p99 đo được có thể thấp hơn dưới tải giao dịch thực tế. [`results/ramp.csv`, dòng 5](../results/ramp.csv) · [`docs/GUIDE.md`, mục 2.6](../docs/GUIDE.md#26-phục-vụ-dưới-tải)

## Phần B: index và đánh đổi

**B1.** Cohere, 8 client. Bảng chọn tham số search nhỏ nhất đã đo đạt recall ≥ 0,90 cho từng engine. CSV có 18 điểm sweep và 3 lượt B2, tất cả `errors=0`. Tham số build trong bảng là mặc định của lab. [`results/sweep.csv` ngày 2026-12-08, 09:42:58–09:59:55](../results/sweep.csv) · [`results/pareto.png`](../results/pareto.png) · [`vlab/engines.py`](../vlab/engines.py)

| engine        | `--opt`                              | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall |     QPS |
| ------------- | ------------------------------------ | --------: | --------------: | -------: | --------------------------------- | -----: | ------: |
| `pg-hnsw`     | `m=16,ef_construction=64`            |      66,2 |           371,1 |    866,0 | `ef_search=20`                    | 0,9068 | 3.525,2 |
| `pg-vchordrq` | `lists=300,build_threads=4`          |      10,9 |           394,3 |    876,9 | `probes=10`                       | 0,9070 | 2.389,4 |
| `qd-int8`     | `m=16,ef_construct=64,quantile=0.99` |       7,0 |         1.147,0 |    600,2 | `ef=32`                           | 0,9061 | 3.064,5 |

Tại các điểm trong bảng, recall sát nhau. VectorChord build nhanh gấp `66,2 / 10,9 ≈ 6,07` lần HNSW, đổi lại QPS thấp hơn, p99 cao hơn (7,94 so với 5,58 ms) và dùng thêm 23,2 MB index cùng 10,9 MB RAM container. Qdrant có p99 5,73 ms và RAM thấp nhất trong ba cấu hình. Cột dung lượng ghi **index size** cho PostgreSQL và **collection disk size** cho Qdrant. Mốc build 7,0 giây của Qdrant là thời gian chờ optimizer sau upload. [`results/sweep.csv` lúc 09:43:10, 09:54:46 và 09:59:16](../results/sweep.csv) · [`results/state.json`](../results/state.json)

`qd-int8` ở `ef=64` đáng cân nhắc khi cần recall cao hơn. Recall đạt 0,9517, QPS 3.080,4 và p99 5,48 ms. QPS quan sát cao hơn `ef=32` khoảng `(3.080,4 / 3.064,5 − 1) × 100 ≈ 0,52%`. Hai điểm đo đơn lẻ chưa đủ quy mức tăng này cho `ef`. Lựa chọn phụ thuộc vào ngưỡng recall, chi phí build và tài nguyên của workload. [`results/sweep.csv` lúc 09:59:16 và 09:59:29](../results/sweep.csv) · [Biểu đồ recall–QPS](../results/pareto.png)

**B2.** Ba lượt độc lập `pg-hnsw`, `ef_search=40`, 8 client, 8 giây, cùng một index. QPS lần lượt là 2.380,8 / 2.248,5 / 2.153,8. p99 lần lượt là 8,78 / 7,92 / 9,26 ms. Recall là 0,9546 và `errors=0` ở cả ba lượt. [`results/sweep.csv` lúc 09:44:47, 09:45:02 và 09:45:16](../results/sweep.csv)

| Metric    |     Min |     Max |     Mean | Range (max − min) |
| --------- | ------: | ------: | -------: | ----------------: |
| QPS       | 2.153,8 | 2.380,8 | 2.261,03 |             227,0 |
| Recall@10 |  0,9546 |  0,9546 |   0,9546 |            0,0000 |
| p99 (ms)  |    7,92 |    9,26 |     8,65 |              1,34 |

Range tương đối của QPS là `227 / 2.261,03 × 100 ≈ 10,04%`. Chênh lệch QPS cùng cỡ 227 QPS ở điểm này cần thêm lượt đo của cả hai cấu hình trước khi xếp hạng. Range mô tả ba quan sát tại một cấu hình. Mẫu này chưa đủ để thiết lập ngưỡng khác biệt có ý nghĩa thống kê cho cấu hình khác.

**B3.** Bảng PaySim gồm baseline và các điểm dùng trong phân tích bên dưới. Exact dùng 70.119 dòng, 9.526 query và `k=10`. Baseline có precision hiệu chỉnh 0,3459 và p50 10,067 ms. CSV chứa 19 lượt đo tham số, gồm một exact và 18 ANN. `uses_index=True` ở mọi dòng ANN. [`results/fraud.csv` ngày 2026-12-08, 09:23:45–10:10:27](../results/fraud.csv) · [Thông số tập đầu vào ở A2](#phần-a-ngân-sách-slo)

| index   | tham số                                         | recall@k |   fill | catch@1% |    AUC | p99 (ms) |
| ------- | ----------------------------------------------- | -------: | -----: | -------: | -----: | -------: |
| Exact   | `index=none`                                    |   1,0000 | 1,0000 |   0,8915 | 0,9796 |   14,284 |
| HNSW    | `m=16,ef_construction=64,ef_search=5`, build 1  |   0,4891 | 0,5007 |   0,8774 | 0,9644 |    0,778 |
| HNSW    | `m=16,ef_construction=64,ef_search=5`, build 2  |   0,4801 | 0,5003 |   0,8564 | 0,9638 |    0,775 |
| HNSW    | `m=4,ef_construction=16,ef_search=5`, build 1   |   0,4552 | 0,5004 |   0,8599 | 0,9573 |    0,748 |
| HNSW    | `m=4,ef_construction=16,ef_search=5`, build 2   |   0,4538 | 0,5006 |   0,8851 | 0,9655 |    0,741 |
| HNSW    | `m=16,ef_construction=64,ef_search=40`, build 1 |   0,9768 | 1,0000 |   0,8809 | 0,9768 |    0,879 |
| HNSW    | `m=16,ef_construction=64,ef_search=40`, build 2 |   0,9697 | 1,0000 |   0,8871 | 0,9784 |    0,982 |
| HNSW    | `m=4,ef_construction=16,ef_search=40`, build 1  |   0,8838 | 1,0000 |   0,8856 | 0,9787 |    0,828 |
| HNSW    | `m=4,ef_construction=16,ef_search=40`, build 2  |   0,8921 | 1,0000 |   0,8911 | 0,9789 |    0,862 |
| IVFFlat | `lists=265,probes=2`                            |   0,9779 | 1,0000 |   0,8917 | 0,9796 |    1,039 |
| IVFFlat | `lists=265,probes=4`                            |   0,9983 | 1,0000 |   0,8913 | 0,9796 |    1,341 |
| IVFFlat | `lists=265,probes=8`                            |   0,9998 | 1,0000 |   0,8915 | 0,9796 |    1,985 |
| IVFFlat | `lists=265,probes=32`                           |   1,0000 | 1,0000 |   0,8915 | 0,9796 |    4,454 |

- **B3a.** Với `ef_search=5` và `k=10`, danh sách ứng viên hẹp nên truy vấn trả trung bình khoảng 5 dòng. Fill nằm trong 0,5003–0,5007 ở cả hai cấu hình và hai lần build. SQL trả ít hơn `LIMIT 10` vẫn thành công. Fill đo số hàng trả về chia cho `k`. Recall của PaySim chỉ đếm hàng có khoảng cách nằm trong ngưỡng của hàng xóm exact thứ `k`, có xét đồng hạng. Để phát hiện trong production, đo tỷ lệ query có số hàng trả về dưới `k`. Fill trung bình chỉ cho biết mức thiếu trung bình. [`results/fraud.csv`, HNSW `ef_search=5`](../results/fraud.csv) · [Cách tính recall](../vlab/bank.py)
- **B3b.** Với `m=16,ef_search=5` ở build 1, so với exact, recall giảm 51,09 điểm phần trăm (pp), còn catch giảm 1,41 pp. Tại `ef_search=40`, recall trung bình là 97,325% (`m=16`) và 88,795% (`m=4`), giảm lần lượt 2,675 và 11,205 pp so với exact. Chênh lệch 8,53 pp giữa hai cấu hình lớn hơn range giữa hai lần build của từng cấu hình (0,71 và 0,83 pp). Catch trung bình là 88,400% và 88,835%, giảm 0,750 và 0,315 pp so với exact. Chênh lệch catch 0,435 pp nhỏ hơn hai range 0,62 và 0,55 pp. Ở `ef_search=5`, catch của `m=16` cao hơn ở build 1 (87,74% so với 85,99%) và thấp hơn ở build 2 (85,64% so với 88,51%). Dữ liệu chưa đủ để xếp `m=4` cao hơn về bắt fraud. Vì `m` và `ef_construction` cùng thay đổi, đây là so sánh hai cấu hình build. [`results/fraud.csv`, các dòng HNSW từ 10:04:50 đến 10:08:26](../results/fraud.csv)

  Fraud score là tỷ trọng nhãn fraud có trọng số `1 / (distance + 0,001)` trên hàng xóm trả về. Hàng xóm thiếu có trọng số 0. Catch@1% dùng ngưỡng ở phân vị 99 của điểm giao dịch hợp lệ. Do đó thay đổi tập hàng xóm có thể làm recall giảm mạnh trong khi điểm và tỷ lệ vượt ngưỡng thay đổi ít. CSV chỉ ghi số tổng hợp nên chưa xác định được hàng xóm nào gây ra chênh lệch. Nên theo dõi cả recall để phát hiện suy giảm tìm kiếm và catch@FPR để kiểm soát chất lượng bắt fraud ở ngân sách cảnh báo. [Cách tính fraud score và catch](../vlab/bank.py)

- **B3c.** Exact đạt ngân sách 25 ms với p99 14,284 ms và fill = 1. IVFFlat (`lists=265`) build 0,48 giây, index 5,0 MB và fill = 1 ở cả năm điểm. `probes=4` cho recall 0,9983, catch 0,8913 và p99 1,341 ms. `probes=8` cho recall 0,9998, catch 0,8915 và p99 1,985 ms. Hai điểm này cân bằng chất lượng và latency trên lượt PaySim đã đo. Tăng tới `probes=32` đạt recall 1,0000 với p99 4,454 ms. Nếu giữ nguyên số chiều, `k`, phần cứng, tải và giả định p99 exact tăng tuyến tính theo số dòng, tại 100 triệu vector ta có `14,284 × 100.000.000 / 70.119 ≈ 20.371 ms ≈ 20,37 s`. Đây là ước lượng từ baseline exact. Kết luận cho ANN ở quy mô đó cần số đo riêng. [`results/fraud.csv`, exact và IVFFlat](../results/fraud.csv)
- **B3d.** Tỷ lệ fraud thay đổi theo tuần. Nếu đặc trưng hoặc nhãn của giao dịch mới dịch chuyển theo thời gian, hàng xóm lịch sử có thể kém đại diện, làm catch tại cùng ngân sách FPR suy giảm. Giới hạn `insert_lag_p99_s ≤ 2 s` ở Phần D giúp giao dịch mới sớm xuất hiện trong kết quả tra cứu. Catch vẫn cần được theo dõi theo thời gian để phát hiện drift. Benchmark hiện tại chỉ có một temporal split, nên chưa có số catch theo tuần. [`docs/GUIDE.md`, mục 3](../docs/GUIDE.md#3-dữ-liệu-ba-tầng-ba-câu-hỏi) · [`docs/LAB.md`, B3d và bảng SLO Phần D](../docs/LAB.md)

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C dùng 21 dòng của lượt 10:28:57–10:29:13 ngày 2026-12-08. Tập tra cứu có 180.000 vector, 300 query, `k=10` và `ef=40`. Lượt chạy ghi nhận HNSW build 7,03 giây, index 58,8 MB và Qdrant load 12,5 giây. Ba tỷ lệ trong bảng được tính từ số vector từng chi nhánh chia cho 180.000. Sáu dòng đo bổ sung chỉ dùng ở C3. [`results/branch.csv`, dòng 2–22](../results/branch.csv)

| chi nhánh (tỉ lệ) | chế độ              |  fill | recall | p99 (ms) | `foreign_rows` | `plan`                     |
| ----------------- | ------------------- | ----: | -----: | -------: | -------------: | -------------------------- |
| 1 (9,781%)        | `post-filter`       | 0,389 | 0,3647 |    1,113 |              0 | HNSW index scan            |
| 1 (9,781%)        | `iterative-strict`  | 1,000 | 0,9257 |    1,765 |              0 | HNSW index scan            |
| 1 (9,781%)        | `iterative-relaxed` | 1,000 | 0,9320 |    1,427 |              0 | HNSW index scan            |
| 1 (9,781%)        | `exact-btree`       | 1,000 | 1,0000 |   11,637 |              0 | btree bitmap + sort        |
| 1 (9,781%)        | `rls`               | 0,389 | 0,3647 |    3,277 |              0 | HNSW index scan            |
| 1 (9,781%)        | `rls-iterative`     | 1,000 | 0,9257 |    4,293 |              0 | HNSW index scan            |
| 1 (9,781%)        | `qdrant`            | 1,000 | 1,0000 |    4,124 |              0 | filtered HNSW              |
| 18 (1,036%)       | `post-filter`       | 0,045 | 0,0447 |    1,077 |              0 | HNSW index scan            |
| 18 (1,036%)       | `iterative-strict`  | 1,000 | 0,9120 |    8,593 |              0 | HNSW index scan            |
| 18 (1,036%)       | `iterative-relaxed` | 1,000 | 0,9493 |    5,604 |              0 | HNSW index scan            |
| 18 (1,036%)       | `exact-btree`       | 1,000 | 1,0000 |    2,043 |              0 | btree bitmap + sort        |
| 18 (1,036%)       | `rls`               | 0,045 | 0,0447 |    3,158 |              0 | HNSW index scan            |
| 18 (1,036%)       | `rls-iterative`     | 1,000 | 0,9120 |   10,300 |              0 | HNSW index scan            |
| 18 (1,036%)       | `qdrant`            | 1,000 | 1,0000 |    3,282 |              0 | payload-index scan (exact) |
| 95 (0,199%)       | `post-filter`       | 1,000 | 1,0000 |    0,975 |              0 | btree bitmap + sort        |
| 95 (0,199%)       | `iterative-strict`  | 1,000 | 1,0000 |    0,953 |              0 | btree bitmap + sort        |
| 95 (0,199%)       | `iterative-relaxed` | 1,000 | 1,0000 |    0,998 |              0 | btree bitmap + sort        |
| 95 (0,199%)       | `exact-btree`       | 1,000 | 1,0000 |    0,982 |              0 | btree bitmap + sort        |
| 95 (0,199%)       | `rls`               | 1,000 | 1,0000 |    3,164 |              0 | btree bitmap + sort        |
| 95 (0,199%)       | `rls-iterative`     | 1,000 | 1,0000 |    3,193 |              0 | btree bitmap + sort        |
| 95 (0,199%)       | `qdrant`            | 1,000 | 1,0000 |    2,340 |              0 | payload-index scan (exact) |

- **C1.** Nếu tỷ lệ chi nhánh trong tập ứng viên gần với tỷ lệ toàn bảng, số ứng viên còn lại xấp xỉ `ef × share` và fill xấp xỉ `min(1, ef × share / k)`. Với chi nhánh 1, `40 × 17.605 / 180.000 ≈ 3,912` ứng viên, tương đương fill 39,12%. Cả `post-filter` và `rls` đo được fill 0,389 và recall 0,3647. Với chi nhánh 18, `40 × 1.864 / 180.000 ≈ 0,414` ứng viên, tương đương fill 4,14%. Cả hai chế độ đo được fill 0,045 và recall 0,0447, tức màn hình chỉ nhận trung bình 0,45 kết quả mỗi query. Với chi nhánh 95, cả hai đạt fill và recall bằng 1 vì planner lọc bằng btree rồi mới xếp hạng exact, nên mô hình HNSW post-filter không áp dụng cho plan này. `foreign_rows=0` kiểm tra phạm vi truy cập. Một query trả rỗng vẫn có thể đạt kiểm tra đó dù chất lượng tra cứu thấp. Thời gian RLS đo cả transaction, thiết lập role và ngữ cảnh chi nhánh, cùng truy vấn và kiểm tra policy. [`results/branch.csv`, lượt chính](../results/branch.csv) · [Cách đo PostgreSQL](../vlab/txstore.py)
- **C2.** Cả sáu chế độ PostgreSQL ở chi nhánh 95 dùng `btree bitmap + sort`. Planner lọc 358 vector theo chi nhánh rồi tính khoảng cách chính xác trong tập đó, nên đều đạt recall 1. Cả ba điểm `exact-btree` có fill và recall bằng 1. Ở lượt chính, p99 exact so với iterative relaxed lần lượt là **11,637 / 1,427 ms** tại chi nhánh 1, **2,043 / 5,604 ms** tại chi nhánh 18 và **0,982 / 0,998 ms** tại chi nhánh 95. Dùng filter-first exact khi tập khớp nhỏ. Với tập lớn, cân nhắc iterative ANN nếu đạt SLO recall. Ba kích thước đã đo chưa xác định được ngưỡng chuyển chính xác. [`results/branch.csv`, lượt chính](../results/branch.csv)
- **C3.** Lượt bổ sung 10:40:00–10:40:04 ngày 2026-12-08 giữ nguyên HNSW và chỉ chạy hai chế độ iterative. Bảng ghi p99 riêng của từng lượt. Recall giữ nguyên giữa hai lượt và mọi điểm iterative đều có fill = 1, `foreign_rows=0`. [`results/branch.csv`, dòng 2–22 và 23–28](../results/branch.csv)

  | Chi nhánh | Chế độ  | p99 lượt 1 (ms) | p99 lượt 2 (ms) | Recall cả hai lượt |
  | --------- | ------- | --------------: | --------------: | -----------------: |
  | 1         | strict  |           1,765 |           2,615 |             0,9257 |
  | 1         | relaxed |           1,427 |           2,034 |             0,9320 |
  | 18        | strict  |           8,593 |           7,567 |             0,9120 |
  | 18        | relaxed |           5,604 |           6,440 |             0,9493 |
  | 95        | strict  |           0,953 |           0,974 |             1,0000 |
  | 95        | relaxed |           0,998 |           1,162 |             1,0000 |

  Relaxed đạt p99 thấp hơn và recall cao hơn ở cả hai lượt tại chi nhánh 1 và 18. Chi nhánh 95 dùng cùng đường exact nên không phản ánh hiệu năng quét HNSW. Strict giữ thứ tự khoảng cách trong kết quả quét. Relaxed cho phép lệch thứ tự để mở rộng tìm kiếm linh hoạt hơn. Sau khi chốt tập ứng viên bằng CTE `MATERIALIZED`, `ORDER BY d + 0` ở ngoài sắp xếp lại theo khoảng cách, tránh trả hàng xa trước hàng gần. Bước sort chỉ xếp lại các hàng đã lấy được. [`docs/GUIDE.md`, mục 2.3](../docs/GUIDE.md) · [SQL trong `vlab/txstore.py`](../vlab/txstore.py)

- **C4.** Harness lúc 10:48:12 ngày 2026-12-08 có 8 probe khác nhau, cả 8 đều `pass=true`. `expected_foreign=0` yêu cầu 0 dòng ngoài chi nhánh, còn `expected_foreign=1` yêu cầu phát hiện ít nhất một dòng ngoài chi nhánh. Vì vậy các ca đối chứng có `foreign_rows > 0` vẫn có thể pass. [`results/leak-20261208-104812.json`](../results/leak-20261208-104812.json)

| phép thử                                              | số dòng thấy | dòng chi nhánh khác | ý nghĩa                                                          |
| ----------------------------------------------------- | -----------: | ------------------: | ---------------------------------------------------------------- |
| `analyst + SET LOCAL branch`                          |        1.864 |                   0 | Ngữ cảnh đúng, analyst chỉ thấy chi nhánh 18.                    |
| `analyst, quên đặt branch`                            |            0 |                   0 | Thiếu ngữ cảnh thì policy đóng quyền truy cập.                   |
| `pool: request trước SET (session), request sau quên` |       17.605 |              17.605 | Ca đối chứng phát hiện ngữ cảnh cũ còn trên kết nối.             |
| `view của superuser (security_invoker=false)`         |      180.000 |             178.136 | View của fixture dùng quyền owner, làm lộ dòng ngoài chi nhánh.  |
| `view security_invoker=true`                          |        1.864 |                   0 | View theo quyền người gọi và giữ đúng phạm vi RLS.               |
| `hàm SECURITY DEFINER (top-k)`                        |           10 |                   8 | Hàm đối chứng dùng quyền owner, trả cả hàng xóm ngoài chi nhánh. |
| `hàm SECURITY INVOKER (top-k)`                        |            2 |                   0 | Giữ cô lập nhưng chỉ trả 2 trong 10 hàng yêu cầu.                |
| `role BYPASSRLS (etl_job)`                            |      180.000 |             178.136 | ETL có quyền rộng theo fixture, cần tách khỏi role ứng dụng.     |

Biện pháp phòng thủ và kiểm thử hồi quy **đề xuất cho CI**. Các kiểm thử dưới đây chưa được chạy trong lượt harness.

| Nhóm            | Biện pháp                                                                                   | Kiểm thử CI đề xuất                                                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Connection pool | Giới hạn ngữ cảnh đã xác thực trong transaction của request, dọn kết nối khi trả về pool.   | Trên kết nối tái sử dụng của ứng dụng, xác nhận request kế tiếp thiếu ngữ cảnh nhận 0 dòng và request có ngữ cảnh hợp lệ chỉ thấy chi nhánh của mình. |
| Quyền của view  | Dùng `security_invoker=true` cho view phục vụ ứng dụng và cấp quyền theo phạm vi tối thiểu. | Dùng role ứng dụng đọc view đã cấu hình an toàn, kiểm tra mọi dòng trả về thuộc chi nhánh được cấp quyền.                                             |
| Quyền của hàm   | Dùng `SECURITY INVOKER` cho hàm top-k của ứng dụng và giới hạn quyền thực thi.              | Gọi hàm an toàn qua role ứng dụng và xác nhận mọi hàng xóm thuộc chi nhánh được cấp quyền. Theo dõi fill riêng.                                       |
| Role đặc quyền  | Tách role ETL khỏi ứng dụng, rà soát membership và danh sách role được phép bypass.         | Kiểm tra catalog để xác nhận role ứng dụng không là superuser, không có `BYPASSRLS` và không có đường membership tới role ETL.                        |

Hai snapshot trước và sau giống nhau từng byte. Phạm vi đối chiếu gồm 180.000 dòng `tx_branch`, cả ENABLE và FORCE RLS đều bật, policy `branch_isolation` giữ nguyên, `analyst` là `NOLOGIN` và không có `BYPASSRLS`, `etl_job` là `NOLOGIN` và có `BYPASSRLS` theo fixture, cùng 10 định nghĩa index. Kết luận giữ nguyên chỉ áp dụng cho các mục đã kiểm kê. [`results/c4-before.txt`](../results/c4-before.txt) · [`results/c4-after.txt`](../results/c4-after.txt)

- **C5.** Lab quy đổi `full_scan_threshold` thành `100 × 1.024 / (10 × 4) = 2.560` vector. Chi nhánh 1 có 17.605 vector khớp nên được gắn nhãn filtered HNSW. Chi nhánh 18 và 95 có 1.864 và 358 vector khớp nên được gắn nhãn payload-index exact. Cả ba có fill và recall bằng 1, p99 lần lượt 4,124 / 3,282 / 2,340 ms. Nhãn là suy luận từ số vector và ngưỡng trong code lab. Qdrant không cung cấp execution plan trực tiếp cho các lượt này. Quy tắc cùng hướng với C2: tính exact trên tập khớp nhỏ và cân nhắc ANN khi tập lớn. Backend phải xác thực danh tính, tra quyền chi nhánh, từ chối yêu cầu thiếu quyền và tự gắn filter bắt buộc từ phạm vi đã cấp. Branch ID từ client chỉ được dùng sau khi đối chiếu quyền. Giữ Qdrant sau backend để mọi truy vấn đi qua kiểm tra này. Cách đó thêm chi phí kiểm tra quyền, vận hành và kiểm thử các đường gọi. [`results/branch.csv`, các dòng Qdrant](../results/branch.csv) · [Cách tạo nhãn Qdrant](../vlab/txstore.py)

## Phần D: cuộc đua giờ cao điểm

Dùng **Official Race #1**, dòng 2 lúc **11:28:30 ngày 2026-12-08**, team `2A202603717`, engine `qd-int8`, build mặc định (`opt=""`), `ef=64`. Lượt chạy có 16 client closed loop trong 60 giây, với 50 insert/giây và xoá 4 khách/giây. Hoàn thành 163.990 query ở **2.733,2 QPS**. Mean/p50/p95 lần lượt là 5,85 / 5,44 / 9,40 ms, Little’s L = 15,99. Leaderboard cục bộ ghi `slo_met=True`, `failed` trống và **score = 2.733,2**. Đã dùng 1/3 lượt. Thứ hạng cuối do giảng viên chạy lại cấu hình. [`results/leaderboard.csv`, dòng 2](../results/leaderboard.csv) · [Race JSON](../results/race-2A202603717-qd-int8-20261208-112830.json) · [`results/race-attempts.csv`, dòng 2](../results/race-attempts.csv)

| SLO                     |  Ngưỡng | Official Race #1 | Kết quả |
| ----------------------- | ------: | ---------------: | ------- |
| Recall@10 trên tập sống |  ≥ 0,90 |           0,9504 | PASS    |
| Query p99               | ≤ 25 ms |     12,134066 ms | PASS    |
| Insert lag p99          |   ≤ 2 s |    0,100119190 s | PASS    |
| Ghost hits              |     = 0 |                0 | PASS    |
| Query errors            |     = 0 |                0 | PASS    |
| Write ratio             |  ≥ 0,95 |     0,9958333333 | PASS    |

`insert_lag_p99_s` = **0,100119190 s** · `erasure_lag_p99_s` = **0,083220366 s** · `write_ratio` = **0,9958333333**. Insert đạt 2.995/3.000 = 99,8333%, xoá đạt 239/240 khách = 99,5833%, tương ứng 656 vector. Write ratio lấy giá trị nhỏ hơn của hai tỷ lệ. CSV làm tròn thành 0,996. Sáu check trên dùng số gốc trong JSON. [Race JSON](../results/race-2A202603717-qd-int8-20261208-112830.json) · [`results/leaderboard.csv`](../results/leaderboard.csv)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:

1. A3 cho thấy PostgreSQL HNSW đã qua đầu gối ở 16 client, với QPS giảm từ 2.243,7 tại 8 client xuống 2.205,0 và p99 tăng từ 8,10 lên 17,36 ms, rồi vượt ngân sách 25 ms tại 32 client (38,97 ms), nên em dùng churn để kiểm tra trực tiếp p99 của Qdrant ở tải đua. [`results/ramp.csv`, dòng 5–7](../results/ramp.csv)
2. Ở B1, `qd-int8 ef=64` đạt recall 0,9517 so với 0,9061 của `ef=32`, tạo thêm khoảng cách tới ngưỡng 0,90 trong lượt đọc thuần ở 8 client. [`results/sweep.csv`, 09:59:16 và 09:59:29](../results/sweep.csv)
3. B1 ghi nhận 3.080,4 QPS tại `ef=64`, cao hơn 2.697,5 và 2.223,8 QPS ở `ef=128` và `ef=256`, nên em chọn thử `ef=64` để giữ cân bằng recall và thông lượng. [`results/sweep.csv`, 09:59:29–09:59:55](../results/sweep.csv)
4. Ba lượt HNSW ở B2 có recall 0,9546 và range QPS tương đối 10,04%, nên em xem mức chênh 0,52% giữa hai điểm Qdrant `ef=32` và `ef=64` là quan sát đơn lẻ, chưa đủ để quy thay đổi QPS cho núm `ef`. [`results/sweep.csv`, 09:44:47–09:45:16 và 09:59:16–09:59:29](../results/sweep.csv)
5. Phần C đo Qdrant có fill và recall bằng 1 tại cả ba chi nhánh, p99 lần lượt 4,124 / 3,282 / 2,340 ms, cùng 27 dòng `foreign_rows=0` và 8 ca isolation khớp kỳ vọng, nên em dùng bằng chứng Phần C để đánh giá cô lập chi nhánh và dùng ghost hits của race để kiểm tra hiệu lực xoá. [`results/branch.csv`](../results/branch.csv) · [Isolation JSON](../results/leak-20261208-104812.json)

**Tập dượt và quyết định dừng.** Churn dùng cùng cấu hình và tải, đạt 6/6 theo cùng ngưỡng. Từ churn sang race, QPS giảm 7,39% (2.951,2 → 2.733,2), p99 tăng 13,20% (10,719456 → 12,134066 ms), recall giảm 0,27 điểm phần trăm và write ratio giữ nguyên. Em dừng sau lượt 1 vì race đạt đủ SLO với khoảng dư 5,04 điểm phần trăm recall, 12,866 ms p99, 1,900 s insert lag và 4,583 điểm phần trăm write ratio. Hai lượt 60 giây mô tả workload này, chưa đủ để xác lập nguyên nhân chênh lệch hay khả năng giữ SLO dài hạn. [Churn JSON](../results/churn-qd-int8-20261208-112039.json) · [Race JSON](../results/race-2A202603717-qd-int8-20261208-112830.json)

**Timeline và tài nguyên.** Cả hai lượt đều có QPS thấp hơn và latency cao hơn ở cuối cửa sổ đo. Trong race, từ cửa sổ 5–10 s đến 55–60 s, QPS giảm 24,81% (3.120,8 → 2.346,6), mean tăng từ 5,12 lên 6,81 ms và p99 tăng 62,90% (9,92 → 16,16 ms). Mọi cửa sổ race đều dưới 25 ms. Sau tải và trước restore, bộ đếm live rows là `95.000 + 2.995 − 656 = 97.339` (+2,46%), RAM snapshot tăng 431,0 → 853,1 MB (+97,94%) và đĩa 417 → 768 MB (+84,17%). Trong churn, lần chờ optimizer mất 0,27 s, RAM sau maintenance là 435,9 MB và recall giữ 0,9531. Ghi đồng thời, xử lý segment và bộ nhớ tạm có thể góp phần vào biến động. Các snapshot không xác định được nguyên nhân hay peak memory. `size_mb=1.147,0` trong leaderboard lấy từ lần build đã lưu trong `state.json`. [Churn JSON](../results/churn-qd-int8-20261208-112039.json) · [Race JSON](../results/race-2A202603717-qd-int8-20261208-112830.json) · [Build metadata](../results/state.json)

**Sau restore.** Count API với `exact=true` trả đúng 95.000 point, collection `green`, optimizer `ok` và `state.json` không có cờ `dirty`. Collection Info hiển thị `points_count=95.000` và `indexed_vectors_count=97.083`. Hai trường này là bộ đếm gần đúng của storage nội bộ. Chênh 2.083 chưa xác định được nguyên nhân từ telemetry hiện có. Kiểm tra này xác nhận số lượng point và trạng thái collection. Tập ID, vector và payload chưa được đối chiếu từng phần tử. [`results/state.json`](../results/state.json) · [Qdrant: bộ đếm collection và Count API](https://qdrant.tech/documentation/manage-data/collections/#approximate-point-and-vector-counts)

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất kết hợp.** Giữ hồ sơ gốc và bảng lineage trong PostgreSQL. Dùng Qdrant INT8 (`ef=64`) làm chỉ mục tra cứu tách riêng cho luồng phê duyệt thẻ, chấp nhận thêm chi phí đồng bộ và vận hành để tách tải vector khỏi kho giao dịch.

1. **Số đo.** Race đạt 2.733,2 QPS, recall 0,9504, p99 12,134 ms trong ngân sách 25 ms, insert lag p99 0,100 s và 0 ghost hit. Qdrant có fill 1 tại chi nhánh 1,036%. Trên PaySim, IVFFlat `probes=4` đạt catch@1% 0,8913, so với exact 0,8915. Đây là mốc nghiệp vụ của PaySim. Catch@1% của Qdrant INT8 còn cần đo trên dữ liệu có nhãn trước khi mở tải. [Race](../results/race-2A202603717-qd-int8-20261208-112830.json) · [Chi nhánh](../results/branch.csv) · [PaySim](../results/fraud.csv)
2. **Cô lập.** Backend tra quyền từ danh tính đã xác thực, tự gắn filter chi nhánh, từ chối thiếu ngữ cảnh và chặn truy cập trực tiếp Qdrant. PostgreSQL dùng RLS với ngữ cảnh theo transaction và quyền tối thiểu. Tám ca C4 khớp kỳ vọng, bao gồm đối chứng về pool, view, hàm và role đặc quyền. CI cần giữ các kiểm tra này và kiểm mọi đường gọi backend vì lỗi gắn filter vẫn có thể làm lộ dữ liệu. [Phần C](#phần-c-lọc-theo-chi-nhánh-và-rls)
3. **Quyền xoá.** Bảo vệ embedding còn liên kết khách như dữ liệu nhạy cảm theo Điều 4 khoản 1 điểm k và khoản 2 NĐ 356. Dùng lineage `customer_id → vector IDs` để thực hiện yêu cầu xoá (Điều 4 khoản 1 điểm d Luật 91) và phát lại lệnh xoá trước khi mở bản khôi phục. Erasure p99 0,083220366 s chỉ đo thao tác ghi. So với mốc 20 ngày tại Điều 5 khoản 4 NĐ 356, cần kiểm chứng quy trình xác minh, phê duyệt và xử lý bản sao. VACUUM và optimizer thu hồi hoặc hợp nhất vùng lưu trữ. Xoá an toàn theo Điều 14 khoản 3 còn cần kiểm soát khả năng phục hồi trái phép. Nếu pháp chế xác nhận ngoại lệ theo Điều 14 khoản 2 và Điều 19, chẳng hạn căn cứ phòng chống tội phạm tại khoản 1 điểm b, cách ly hồ sơ bắt buộc giữ và loại vector khỏi tra cứu trực tuyến. Thông báo chủ thể theo Điều 14 khoản 5 khi không thể xoá vì lý do chính đáng. [Luật 91](https://congbao.chinhphu.vn/van-ban/luat-so-91-2025-qh15-45578/57730.htm) · [NĐ 356](https://congbao.chinhphu.vn/van-ban/nghi-dinh-so-356-2025-nd-cp-468371.htm)
4. **Vận hành.** Giả định luồng phục vụ 24/7, không chấp nhận dừng ngoài kế hoạch, lấy cấp 3 làm mức thiết kế ban đầu theo Điều 5 khoản 4 điểm c TT 09. Xác nhận cấp cao hơn nếu đạt tiêu chí khoản 5 hoặc 7. Với embedding còn liên kết giao dịch, đề xuất quản lý như thông tin cá nhân hạn chế truy cập và mã hoá khi lưu theo chính sách thiết kế (Điều 4, 8). Qdrant cần backup tự động trong 24 giờ, bản sao ngoài nơi vận hành, thử khôi phục hằng năm, log tập trung, tài khoản dịch vụ có người chịu trách nhiệm và kiểm soát truy cập quản trị (Điều 22, 26, 28). Hồ sơ an toàn, kiểm thử và phê duyệt thay đổi phải bao phủ cả hệ thống thứ hai (Điều 37, 41–42). [TT 09/2020](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm)
5. **Rollback.** Giữ bản chỉ mục đã duyệt đồng bộ cả ghi và xoá. Nếu catch giảm khi chạy canary, ngừng mở tải và chuyển tuyến đọc về bản cũ sau khi kiểm tra freshness và cô lập. Ước tính vài phút nếu bản cũ đã sẵn sàng. Cần diễn tập để đo thời gian thực.
6. **Giới hạn.** PaySim là mô phỏng, Cohere là proxy và 100.000 vector còn vừa RAM. Race closed loop 60 giây có thể đánh giá thấp tail latency. Trước production, cần đo tải open loop kéo dài, catch@FPR, lag và tài nguyên khi index bảo trì.

## Ghi chú dùng AI

Tôi dùng ChatGPT để giải thích kiến thức, phân tích benchmark, tính metric và lập kế hoạch. Codex hỗ trợ đọc repo, kiểm tra CLI, mã nguồn, artifact và phép tính. Tôi trực tiếp thực hiện các benchmark và kiểm thử chính trên môi trường lab cục bộ.
