# Bảng tiến độ công việc

**Project:** Gợi ý Top-10 phim cho người dùng mới (User Cold Start)
**Mã sinh viên:** 23BI14434
**Ngày lập:** 2026-12-15

Ký hiệu trạng thái: `TODO` / `WIP` / `DONE` / `BLOCKED`

---

## 1. Bảng tổng hợp

| ID | Công việc | Input | Output | Dependencies | Ước lượng | Trạng thái |
|---|---|---|---|---|---|---|
| T1 | Chốt bài toán và tiêu chí đánh giá | Đề bài môn học | `brief.md`, `prd.md` đã duyệt | — | 0.5 ngày | DONE |
| T2 | Tải và kiểm tra dữ liệu MovieLens | Link dataset | `data/raw/ratings.csv`, `data/raw/movies.csv`, checksum | T1 | 0.5 ngày | TODO |
| T3 | EDA | `data/raw/*` | `notebooks/01_eda.ipynb`, `reports/data_report.md`, 5 biểu đồ | T2 | 1.5 ngày | TODO |
| T4 | Làm sạch dữ liệu | `data/raw/*` | `data/clean/interactions.parquet` + log số dòng bị loại | T3 | 0.5 ngày | TODO |
| T5 | Chọn `T_split` và cửa sổ `W` | `reports/data_report.md` | Quyết định có lý do, ghi trong `reports/split_design.md` | T3 | 0.5 ngày | TODO |
| T6 | Module chia cold-start | `data/clean/*`, `T_split` | `src/split.py`, `data/split/{train_pool, seed, ground_truth}.parquet` | T4, T5 | 1.5 ngày | TODO |
| T7 | Assertion chống rò rỉ | `data/split/*` | `tests/test_no_leakage.py` chạy pass | T6 | 0.5 ngày | TODO |
| T8 | Module metric | Định nghĩa relevant `rating >= 4` | `src/metrics.py` (Recall@K, NDCG@K, Coverage) + unit test trên ví dụ tính tay | T1 | 1 ngày | TODO |
| T9 | Baseline Random | `data/split/*` | `results/random.csv` | T6, T8 | 0.25 ngày | TODO |
| T10 | Baseline Popularity toàn cục | `train_pool` | `results/pop_global.csv` | T6, T8 | 0.25 ngày | TODO |
| T11 | Baseline Popularity gần đây | `train_pool`, `W` | `results/pop_recent.csv` | T5, T6, T8 | 0.5 ngày | TODO |
| T12 | Ma trận tương tự item-item | `train_pool` | `artifacts/item_sim.npz` | T6 | 1 ngày | TODO |
| T13 | Item-KNN có seed | `artifacts/item_sim.npz`, `seed.parquet` | `results/itemknn_seed.csv` | T8, T12 | 1 ngày | TODO |
| T14 | Content-based theo thể loại | `movies.csv`, `seed.parquet` | `artifacts/genre_tfidf.npz`, `results/content.csv` | T6, T8 | 1 ngày | TODO |
| T15 | Hybrid | `results/itemknn_seed.csv`, `results/content.csv`, validation set | `results/hybrid.csv` + trọng số đã chọn | T13, T14 | 1 ngày | TODO |
| T16 | Ablation số seed (1/3/5) | `src/split.py` tham số hóa `n_seed` | `results/ablation_nseed.csv` | T13 | 0.5 ngày | TODO |
| T17 | Chạy lặp 5 seed ngẫu nhiên | Toàn bộ pipeline | `results/all_runs.csv` có cột `random_seed` | T9–T16 | 0.5 ngày | TODO |
| T18 | Bảng kết quả tổng hợp | `results/all_runs.csv` | `reports/results_table.md` (trung bình ± độ lệch chuẩn) | T17 | 0.5 ngày | TODO |
| T19 | Phân tích lỗi và popularity bias | `results/all_runs.csv`, `ground_truth` | `reports/error_analysis.md` | T18 | 1 ngày | TODO |
| T20 | Wireframe và UI flow | `prd.md` mục 4.5 | `diagrams.drawio` trang 1 | T1 | 0.5 ngày | DONE |
| T21 | Sơ đồ data flow và architecture | `prd.md` mục 6 | `diagrams.drawio` trang 2 và 3 | T1 | 0.5 ngày | DONE |
| T22 | Báo cáo cuối | Tất cả output trên | `report.pdf` | T18, T19, T20, T21 | 2 ngày | TODO |
| T23 | Slide trình bày | `report.pdf` | `slides.pdf` | T22 | 1 ngày | TODO |

**Tổng ước lượng:** khoảng 18 ngày công.

---

## 2. Đường găng (critical path)

```
T1 → T2 → T3 → T5 → T6 → T7 → T12 → T13 → T15 → T17 → T18 → T19 → T22 → T23
```

T8 (metric) nằm ngoài đường găng nhưng chặn mọi task đánh giá, nên nên làm song song ngay từ đầu.

T9, T10, T11, T14 độc lập với nhau, chạy song song được sau khi T6 và T8 xong.

---

## 3. Cổng kiểm tra bắt buộc

Không được chuyển sang nhóm task tiếp theo nếu cổng tương ứng chưa qua.

| Cổng | Sau task | Điều kiện qua |
|---|---|---|
| G1 — Dữ liệu | T3 | Biết rõ số user, số item, độ thưa, số cold-start user ước tính. Nếu số cold-start user quá nhỏ, quay lại T5 chọn lại `T_split`. |
| G2 — Không rò rỉ | T7 | `tests/test_no_leakage.py` pass. Đây là cổng chặn cứng: mọi kết quả sinh ra trước khi cổng này qua đều phải bỏ. |
| G3 — Metric đúng | T8 | Unit test khớp với kết quả tính tay trên ít nhất 2 ví dụ nhỏ. |
| G4 — Baseline có số | T11 | Có số Recall@10 của Popularity gần đây. Chỉ sau mốc này mới được bắt đầu T13. |
| G5 — Kết quả ổn định | T17 | Độ lệch chuẩn qua 5 seed được báo cáo. Nếu độ lệch lớn hơn chênh lệch giữa các phương án, kết luận phải là "không phân biệt được". |

---

## 4. Chi tiết nội dung EDA (T3)

EDA (Exploratory Data Analysis) là bước khảo sát dữ liệu trước khi mô hình hóa, nhằm trả lời: dữ liệu có đúng như giả định không, và những ràng buộc nào của dữ liệu sẽ buộc thiết kế phải thay đổi. Với project này, T3 phải tạo ra các con số sau:

| Hạng mục | Đại lượng cần tính | Ảnh hưởng tới thiết kế |
|---|---|---|
| Quy mô | Số user, số item, số interaction | Quyết định chọn dataset nhỏ hay lớn |
| Độ thưa | `1 - interactions / (n_user × n_item)` | Độ thưa cao ⇒ item-KNN cần chuẩn hóa mạnh hơn |
| Phân phối rating | Histogram 0.5–5.0, tỷ lệ `rating >= 4` | Xác nhận ngưỡng relevant = 4 có hợp lý không; nếu 80% rating đều ≥ 4 thì ngưỡng này gần như vô nghĩa và phải chọn lại |
| Hoạt động user | Histogram số rating mỗi user, phân vị 50/90/99 | Quyết định `N_min` số phim ground truth tối thiểu của cold-start user |
| Long-tail item | Đường tích lũy: bao nhiêu % item chiếm 80% lượt rating | Dự đoán mức độ popularity bias, làm cơ sở cho metric Coverage |
| Trục thời gian | Số interaction theo tháng, ngày đầu và ngày cuối | Chọn `T_split` và cửa sổ `W` |
| Số cold-start user | Đếm user có tương tác đầu tiên sau các mốc `T_split` ứng viên | Nếu quá nhỏ, kết quả không có ý nghĩa thống kê, phải lùi `T_split` |
| Metadata thể loại | Số thể loại, số phim mỗi thể loại, số phim thiếu genres | Quyết định content-based có khả thi không |

Kết quả T3 là đầu vào trực tiếp cho T5. Nếu bỏ qua T3 thì `T_split` chỉ là con số đoán, và toàn bộ thiết kế thực nghiệm mất cơ sở.

---

## 5. Rủi ro theo dõi trong quá trình thực hiện

| Rủi ro | Dấu hiệu phát hiện | Hành động |
|---|---|---|
| Số cold-start user sau lọc quá ít | G1 cho thấy dưới vài trăm user | Lùi `T_split` về sớm hơn hoặc giảm `N_min` |
| Popularity gần đây thắng mọi phương án có seed | Bảng T18 | Đây là kết quả hợp lệ. Báo cáo đúng như vậy, kèm phân tích vì sao. Không được đổi metric để tìm kết quả đẹp hơn. |
| Ngưỡng relevant = 4 lọc quá gắt hoặc quá lỏng | G1, phân phối rating | Ghi lại và thảo luận; nếu đổi ngưỡng, phải đổi trước khi chạy T9 trở đi, không đổi sau khi đã thấy kết quả |
| Độ lệch chuẩn lớn hơn chênh lệch giữa các phương án | G5 | Tăng số lần lặp hoặc kết luận không phân biệt được |
