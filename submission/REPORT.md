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
