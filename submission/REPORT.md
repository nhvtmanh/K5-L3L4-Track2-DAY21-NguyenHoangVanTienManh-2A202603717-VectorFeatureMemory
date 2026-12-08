# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: _(điền)_ · MSSV: _(điền)_ · Mã học viên (`--team`): _(điền)_

Máy đo dùng AMD Ryzen 5 5600H (6 lõi vật lý, 12 luồng), RAM 16 GiB, Windows 11 (build 22631) và Python 3.12.16. Docker Desktop (Engine 29.9.3) báo 12 vCPU và 6,70 GiB RAM. `docker inspect d21lab-pg` xác nhận container dùng `compose.yaml`, ghim vào 4 vCPU (`cpuset=0-3`), giới hạn RAM 3 GiB, `/dev/shm` 2 GiB và không đặt CPU quota.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Ngân sách thiết kế 100 ms cho luồng phê duyệt thẻ.

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng và gateway | 20 | Nhận yêu cầu, chuyển tiếp và trả phản hồi. |
| Rule engine | 15 | Kiểm tra hạn mức và áp dụng các luật phê duyệt. |
| Tra vector | 25 (p99) | Dành tối đa 25 ms cho truy vấn kNN lấy giao dịch tương tự. |
| Model scoring | 25 | Ghép đặc trưng và tính điểm rủi ro. |
| Ghi log và hoàn tất quyết định | 15 | Ghi dấu vết kiểm toán và hoàn tất phản hồi. |
| **Tổng** | **100** | Ngân sách thiết kế của cả luồng. |

Mean có thể che khuất các truy vấn chậm. p99 cho biết ngưỡng thời gian mà khoảng 99% truy vấn hoàn thành trong đó. Tại `conc=32`, mean là 15,23 ms nhưng p99 là 38,97 ms, vượt ngân sách tra vector 25 ms. Bảng trên phân bổ thời gian theo thiết kế. Để xác nhận SLO của cả luồng, cần đo p99 end-to-end trực tiếp vì p99 của các bước không cộng được thành p99 của cả luồng. [`results/ramp.csv`, dòng 7](../results/ramp.csv)

**A2.** Exact kNN trên PaySim, một client, lượt 09:23:45 ngày 2026-12-08 (`index=none`, `setting=exact`). Tập tra cứu có 70.119 dòng, 10 chiều. Lượt chạy gửi 9.526 query, gồm 4.526 query fraud, với `k=10`. Recall@10 = 1,0000, catch@1% = 0,8915, precision = 0,346 và AUC = 0,9796. p50 = 10,07 ms, p99 = 14,28 ms. So với ngân sách 25 ms, p99 còn dư 10,72 ms, nên ở quy mô và tải một client đã đo, exact đáp ứng ngân sách tra vector. Số dòng và query được đối chiếu từ tập đầu vào của `_fraud_data()`. [`results/fraud.csv`, dòng 2](../results/fraud.csv) · [`lab.py`](../lab.py)

Giả sử p99 của exact scan tỉ lệ tuyến tính với số dòng và giữ nguyên phần cứng, số chiều, `k` và tải. Dùng p99 gốc 14,284 ms trong CSV, `p99(N) ≈ 14,284 × N / 70.119`.

| Quy mô so với lượt đo | Số dòng | p99 ngoại suy (ms) |
|---|---:|---:|
| 2× | 140.238 | 28,57 |
| 5× | 350.595 | 71,42 |
| 10× | 701.190 | 142,84 |

Ngưỡng dự kiến chạm ngân sách là `70.119 × 25 / 14,284 ≈ 122.723` dòng. Nên thử ANN khi tiến gần khoảng 123.000 dòng nếu vẫn giữ ngân sách 25 ms, rồi đo lại p99 và recall ở tải mục tiêu. Đây là ngoại suy từ một điểm đo. Thay đổi cache, băng thông bộ nhớ hoặc concurrency có thể dịch chuyển ngưỡng. [`results/fraud.csv`, dòng 2](../results/fraud.csv)

**A3.** PostgreSQL HNSW trên bộ Cohere với `ef_search=40`: 95.000 live rows, build 66,2 giây, bảng 380,8 MB, index 371,1 MB và `plan_uses_index=true`. Bảy điểm ramp bên dưới thuộc lượt 09:25:07–09:26:26 ngày 2026-12-08. [`results/state.json`, `pg.metrics`](../results/state.json) · [`results/ramp.csv`, dòng 2–8](../results/ramp.csv) · [`results/ramp.png`](../results/ramp.png)

| `conc` | QPS | Mean (ms) | p99 (ms) | Little’s L | `server_cores` | `errors` |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 524,5 | 1,91 | 3,15 | 1,00 | 0,67 | 0 |
| 2 | 1.012,2 | 1,98 | 3,85 | 2,00 | 1,36 | 0 |
| 4 | 1.820,1 | 2,20 | 4,11 | 4,00 | 2,69 | 0 |
| 8 | 2.243,7 | 3,57 | 8,10 | 8,01 | 3,81 | 0 |
| 16 | 2.205,0 | 7,26 | 17,36 | 16,01 | 3,96 | 0 |
| 32 | 2.104,2 | 15,23 | 38,97 | 32,05 | 3,94 | 0 |
| 64 | 2.031,5 | 31,59 | 100,82 | 64,18 | 3,96 | 0 |

**Đầu gối và CPU.** Đầu gối nằm trong vùng `conc=4–8`. Từ 4 lên 8 client, QPS tăng 23,3% trong khi p99 tăng từ 4,11 lên 8,10 ms. Từ 8 lên 16 client, QPS giảm còn 2.205,0 và p99 tăng lên 17,36 ms. Ở 32 và 64 client, p99 vượt 25 ms. PostgreSQL dùng trung bình 2,69 lõi tại `conc=4`, 3,81 tại `conc=8` và 3,94–3,96 từ `conc=16` trở lên, sát mức 4 vCPU đã xác minh. `throttled_pct=0` ở cả bảy điểm, phù hợp với container dùng cpuset và không đặt CPU quota. Các số đo cho thấy PostgreSQL tiến tới bão hòa CPU trong phạm vi cpuset. Chọn `conc=8` vì đây là điểm có QPS cao nhất trong các mức đã đo và vẫn đạt ngân sách p99. [`results/ramp.csv`, dòng 2–8](../results/ramp.csv)

**Định luật Little.** Với closed loop, `L = QPS × mean_ms / 1.000`. Tại `conc=8`, `L = 2.243,7 × 3,57 / 1.000 ≈ 8,01`, sát 8. Tính lại cho cả bảy điểm cho ra cột Little’s L trong bảng. [`results/ramp.csv`, dòng 2–8](../results/ramp.csv) · [`docs/GUIDE.md`, mục 2.6](../docs/GUIDE.md#26-phục-vụ-dưới-tải)

**Replica cho 2.000 TPS.** Giả sử mỗi giao dịch gửi một vector query, tải phân phối đều và các replica có năng lực tương đương. Tại `conc=8`, một replica đạt 2.243,7 QPS, p99 = 8,10 ms và `errors=0`. Số replica tối thiểu theo bài lab là `ceil(2.000 / 2.243,7) = 1`. Capacity planning production cần đo tải open loop gồm các đợt tăng tải và tải nền, đồng thời tính phần dự phòng khi mất replica. Closed loop tự giảm tốc độ gửi khi phản hồi chậm, nên p99 đo được có thể thấp hơn dưới tải giao dịch thực tế. [`results/ramp.csv`, dòng 5](../results/ramp.csv) · [`docs/GUIDE.md`, mục 2.6](../docs/GUIDE.md#26-phục-vụ-dưới-tải)

## Phần B: index và đánh đổi

**B1.** Cohere, 8 client. Bảng chọn tham số search nhỏ nhất đã đo đạt recall ≥ 0,90 cho từng engine. CSV có 18 điểm sweep và 3 lượt B2, tất cả `errors=0`. Tham số build trong bảng là mặc định của lab. [`results/sweep.csv` ngày 2026-12-08, 09:42:58–09:59:55](../results/sweep.csv) · [`results/pareto.png`](../results/pareto.png) · [`vlab/engines.py`](../vlab/engines.py)

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | `m=16,ef_construction=64` | 66,2 | 371,1 | 866,0 | `ef_search=20` | 0,9068 | 3.525,2 |
| `pg-vchordrq` | `lists=300,build_threads=4` | 10,9 | 394,3 | 876,9 | `probes=10` | 0,9070 | 2.389,4 |
| `qd-int8` | `m=16,ef_construct=64,quantile=0.99` | 7,0 | 1.147,0 | 600,2 | `ef=32` | 0,9061 | 3.064,5 |

Tại các điểm trong bảng, recall sát nhau. VectorChord build nhanh gấp `66,2 / 10,9 ≈ 6,07` lần HNSW, đổi lại QPS thấp hơn, p99 cao hơn (7,94 so với 5,58 ms) và dùng thêm 23,2 MB index cùng 10,9 MB RAM container. Qdrant có p99 5,73 ms và RAM thấp nhất trong ba cấu hình. Cột dung lượng ghi **index size** cho PostgreSQL và **collection disk size** cho Qdrant. Mốc build 7,0 giây của Qdrant là thời gian chờ optimizer sau upload. [`results/sweep.csv` lúc 09:43:10, 09:54:46 và 09:59:16](../results/sweep.csv) · [`results/state.json`](../results/state.json)

`qd-int8` ở `ef=64` đáng cân nhắc khi cần recall cao hơn. Recall đạt 0,9517, QPS 3.080,4 và p99 5,48 ms. QPS quan sát cao hơn `ef=32` khoảng `(3.080,4 / 3.064,5 − 1) × 100 ≈ 0,52%`. Hai điểm đo đơn lẻ chưa đủ quy mức tăng này cho `ef`. Lựa chọn phụ thuộc vào ngưỡng recall, chi phí build và tài nguyên của workload. [`results/sweep.csv` lúc 09:59:16 và 09:59:29](../results/sweep.csv) · [Biểu đồ recall–QPS](../results/pareto.png)

**B2.** Ba lượt độc lập `pg-hnsw`, `ef_search=40`, 8 client, 8 giây, cùng một index. QPS lần lượt là 2.380,8 / 2.248,5 / 2.153,8. p99 lần lượt là 8,78 / 7,92 / 9,26 ms. Recall là 0,9546 và `errors=0` ở cả ba lượt. [`results/sweep.csv` lúc 09:44:47, 09:45:02 và 09:45:16](../results/sweep.csv)

| Metric | Min | Max | Mean | Range (max − min) |
|---|---:|---:|---:|---:|
| QPS | 2.153,8 | 2.380,8 | 2.261,03 | 227,0 |
| Recall@10 | 0,9546 | 0,9546 | 0,9546 | 0,0000 |
| p99 (ms) | 7,92 | 9,26 | 8,65 | 1,34 |

Range tương đối của QPS là `227 / 2.261,03 × 100 ≈ 10,04%`. Chênh lệch QPS cùng cỡ 227 QPS ở điểm này cần thêm lượt đo của cả hai cấu hình trước khi xếp hạng. Range mô tả ba quan sát tại một cấu hình. Mẫu này chưa đủ để thiết lập ngưỡng khác biệt có ý nghĩa thống kê cho cấu hình khác.

**B3.** Bảng PaySim gồm baseline và các điểm dùng trong phân tích bên dưới. Exact dùng 70.119 dòng, 9.526 query và `k=10`. Baseline có precision hiệu chỉnh 0,3459 và p50 10,067 ms. CSV chứa 19 lượt đo tham số, gồm một exact và 18 ANN. `uses_index=True` ở mọi dòng ANN. [`results/fraud.csv` ngày 2026-12-08, 09:23:45–10:10:27](../results/fraud.csv) · [Thông số tập đầu vào ở A2](#phần-a-ngân-sách-slo)

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | `index=none` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 14,284 |
| HNSW | `m=16,ef_construction=64,ef_search=5`, build 1 | 0,4891 | 0,5007 | 0,8774 | 0,9644 | 0,778 |
| HNSW | `m=16,ef_construction=64,ef_search=5`, build 2 | 0,4801 | 0,5003 | 0,8564 | 0,9638 | 0,775 |
| HNSW | `m=4,ef_construction=16,ef_search=5`, build 1 | 0,4552 | 0,5004 | 0,8599 | 0,9573 | 0,748 |
| HNSW | `m=4,ef_construction=16,ef_search=5`, build 2 | 0,4538 | 0,5006 | 0,8851 | 0,9655 | 0,741 |
| HNSW | `m=16,ef_construction=64,ef_search=40`, build 1 | 0,9768 | 1,0000 | 0,8809 | 0,9768 | 0,879 |
| HNSW | `m=16,ef_construction=64,ef_search=40`, build 2 | 0,9697 | 1,0000 | 0,8871 | 0,9784 | 0,982 |
| HNSW | `m=4,ef_construction=16,ef_search=40`, build 1 | 0,8838 | 1,0000 | 0,8856 | 0,9787 | 0,828 |
| HNSW | `m=4,ef_construction=16,ef_search=40`, build 2 | 0,8921 | 1,0000 | 0,8911 | 0,9789 | 0,862 |
| IVFFlat | `lists=265,probes=2` | 0,9779 | 1,0000 | 0,8917 | 0,9796 | 1,039 |
| IVFFlat | `lists=265,probes=4` | 0,9983 | 1,0000 | 0,8913 | 0,9796 | 1,341 |
| IVFFlat | `lists=265,probes=8` | 0,9998 | 1,0000 | 0,8915 | 0,9796 | 1,985 |
| IVFFlat | `lists=265,probes=32` | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 4,454 |

- **B3a.** Với `ef_search=5` và `k=10`, danh sách ứng viên hẹp nên truy vấn trả trung bình khoảng 5 dòng. Fill nằm trong 0,5003–0,5007 ở cả hai cấu hình và hai lần build. SQL trả ít hơn `LIMIT 10` vẫn thành công. Fill đo số hàng trả về chia cho `k`. Recall của PaySim chỉ đếm hàng có khoảng cách nằm trong ngưỡng của hàng xóm exact thứ `k`, có xét đồng hạng. Để phát hiện trong production, đo tỷ lệ query có số hàng trả về dưới `k`. Fill trung bình chỉ cho biết mức thiếu trung bình. [`results/fraud.csv`, HNSW `ef_search=5`](../results/fraud.csv) · [Cách tính recall](../vlab/bank.py)
- **B3b.** Với `m=16,ef_search=5` ở build 1, so với exact, recall giảm 51,09 điểm phần trăm (pp), còn catch giảm 1,41 pp. Tại `ef_search=40`, recall trung bình là 97,325% (`m=16`) và 88,795% (`m=4`), giảm lần lượt 2,675 và 11,205 pp so với exact. Chênh lệch 8,53 pp giữa hai cấu hình lớn hơn range giữa hai lần build của từng cấu hình (0,71 và 0,83 pp). Catch trung bình là 88,400% và 88,835%, giảm 0,750 và 0,315 pp so với exact. Chênh lệch catch 0,435 pp nhỏ hơn hai range 0,62 và 0,55 pp. Ở `ef_search=5`, catch của `m=16` cao hơn ở build 1 (87,74% so với 85,99%) và thấp hơn ở build 2 (85,64% so với 88,51%). Dữ liệu chưa đủ để xếp `m=4` cao hơn về bắt fraud. Vì `m` và `ef_construction` cùng thay đổi, đây là so sánh hai cấu hình build. [`results/fraud.csv`, các dòng HNSW từ 10:04:50 đến 10:08:26](../results/fraud.csv)

  Fraud score là tỷ trọng nhãn fraud có trọng số `1 / (distance + 0,001)` trên hàng xóm trả về. Hàng xóm thiếu có trọng số 0. Catch@1% dùng ngưỡng ở phân vị 99 của điểm giao dịch hợp lệ. Do đó thay đổi tập hàng xóm có thể làm recall giảm mạnh trong khi điểm và tỷ lệ vượt ngưỡng thay đổi ít. CSV chỉ ghi số tổng hợp nên chưa xác định được hàng xóm nào gây ra chênh lệch. Nên theo dõi cả recall để phát hiện suy giảm tìm kiếm và catch@FPR để kiểm soát chất lượng bắt fraud ở ngân sách cảnh báo. [Cách tính fraud score và catch](../vlab/bank.py)
- **B3c.** Exact đạt ngân sách 25 ms với p99 14,284 ms và fill = 1. IVFFlat (`lists=265`) build 0,48 giây, index 5,0 MB và fill = 1 ở cả năm điểm. `probes=4` cho recall 0,9983, catch 0,8913 và p99 1,341 ms. `probes=8` cho recall 0,9998, catch 0,8915 và p99 1,985 ms. Hai điểm này cân bằng chất lượng và latency trên lượt PaySim đã đo. Tăng tới `probes=32` đạt recall 1,0000 với p99 4,454 ms. Nếu giữ nguyên số chiều, `k`, phần cứng, tải và giả định p99 exact tăng tuyến tính theo số dòng, tại 100 triệu vector ta có `14,284 × 100.000.000 / 70.119 ≈ 20.371 ms ≈ 20,37 s`. Đây là ước lượng từ baseline exact. Kết luận cho ANN ở quy mô đó cần số đo riêng. [`results/fraud.csv`, exact và IVFFlat](../results/fraud.csv)
- **B3d.** Tỷ lệ fraud thay đổi theo tuần. Nếu đặc trưng hoặc nhãn của giao dịch mới dịch chuyển theo thời gian, hàng xóm lịch sử có thể kém đại diện, làm catch tại cùng ngân sách FPR suy giảm. Giới hạn `insert_lag_p99_s ≤ 2 s` ở Phần D giúp giao dịch mới sớm xuất hiện trong kết quả tra cứu. Catch vẫn cần được theo dõi theo thời gian để phát hiện drift. Benchmark hiện tại chỉ có một temporal split, nên chưa có số catch theo tuần. [`docs/GUIDE.md`, mục 3](../docs/GUIDE.md#3-dữ-liệu-ba-tầng-ba-câu-hỏi) · [`docs/LAB.md`, B3d và bảng SLO Phần D](../docs/LAB.md)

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
