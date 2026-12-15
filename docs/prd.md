# PRD — Hệ thống gợi ý Top-10 phim cho người dùng mới

**Phiên bản:** 1.0
**Mã sinh viên:** 23BI14434
**Ngày:** 2026-12-15
**Tài liệu liên quan:** `brief.md`, `tasks.md`, `diagrams.drawio`

---

## 1. Mục tiêu

Xây dựng và đánh giá một hệ thống gợi ý Top-10 phim phục vụ riêng cho người dùng mới, đo bằng thực nghiệm offline xem bước onboarding thu thập 3 phim ưa thích có cải thiện chất lượng gợi ý so với baseline độ phổ biến gần đây hay không.

Mục tiêu học thuật của project là hiểu cách **thiết kế** một recommender system, nên mọi quyết định thiết kế phải có lý do và bằng chứng kèm theo, không chỉ là chạy thư viện.

## 2. Người dùng và tình huống sử dụng

**Người dùng mục tiêu:** Người xem phim lần đầu mở ứng dụng, chưa có lịch sử nào trên hệ thống.

| ID | Tình huống | Mô tả |
|---|---|---|
| UC-1 | Vào app lần đầu, bỏ qua onboarding | Hệ thống chưa biết gì. Phải hiển thị được Top-10 ngay, không để màn hình trống. |
| UC-2 | Hoàn thành onboarding chọn 3 phim | Hệ thống có 3 tín hiệu dương. Phải cập nhật Top-10 theo sở thích. |
| UC-3 | Chấm điểm phim đầu tiên sau gợi ý | Tín hiệu mới được ghi nhận để phục vụ lần gợi ý sau. |

## 3. Định nghĩa bài toán

Đã chốt ở `brief.md` mục 5. Nhắc lại hai điểm quan trọng nhất:

- **Bài toán là xếp hạng Top-K, không phải dự đoán rating.** RMSE không phải metric chính.
- **Nhãn relevant:** phim được người dùng chấm `rating >= 4` trong test window.

## 4. Yêu cầu chức năng

### 4.1 Module dữ liệu

| ID | Yêu cầu | Tiêu chí chấp nhận |
|---|---|---|
| FR-1.1 | Nạp file ratings và movies từ MovieLens | Đọc đúng 4 cột `userId, movieId, rating, timestamp`; log số dòng, số user, số item |
| FR-1.2 | Làm sạch dữ liệu | Loại bản ghi trùng `(userId, movieId)`, giữ bản ghi có timestamp mới nhất; loại item không có metadata |
| FR-1.3 | Sinh báo cáo EDA | Xuất độ thưa ma trận, phân phối rating, histogram số rating mỗi user, đường cong long-tail của item |

### 4.2 Module chia dữ liệu cold-start

Đây là module quan trọng nhất của project. Thiết kế sai ở đây làm toàn bộ kết quả vô giá trị.

| ID | Yêu cầu | Tiêu chí chấp nhận |
|---|---|---|
| FR-2.1 | Chọn mốc thời gian cắt `T_split` toàn cục | Mọi tương tác có `timestamp < T_split` thuộc train pool; `>= T_split` thuộc vùng đánh giá |
| FR-2.2 | Xác định tập user cold start | User có tương tác đầu tiên xảy ra sau `T_split` và có tối thiểu `3 + N_min` phim relevant trong test window |
| FR-2.3 | Tách seed set | Với mỗi cold-start user, sắp xếp tương tác theo timestamp tăng dần; lấy 3 phim relevant sớm nhất làm seed |
| FR-2.4 | Tách test set | Phần relevant còn lại của user đó, có timestamp lớn hơn seed cuối cùng, là ground truth |
| FR-2.5 | Chống rò rỉ | Khẳng định bằng assertion: không tương tác nào trong train pool có timestamp lớn hơn seed đầu tiên của bất kỳ cold-start user nào được dùng để tính điểm cho user đó |
| FR-2.6 | Loại seed khỏi danh sách gợi ý | 3 phim seed không được xuất hiện trong Top-10 trả về |

Cảnh báo kỹ thuật: bước FR-2.5 là nơi dễ sai nhất. Nếu popularity được tính trên toàn bộ dataset bao gồm cả giai đoạn test, baseline sẽ nhìn thấy tương lai và kết quả so sánh mất ý nghĩa. Phải tính popularity trên một cửa sổ thời gian kết thúc trước `T_split`.

### 4.3 Module gợi ý

| ID | Phương án | Đầu vào | Mô tả |
|---|---|---|---|
| FR-3.1 | Random | Danh mục phim | Chọn ngẫu nhiên 10 phim. Sàn dưới của kết quả. |
| FR-3.2 | Popularity toàn cục | Train pool | Xếp theo tổng số lượt rating. |
| FR-3.3 | Popularity gần đây | Train pool, cửa sổ `W` ngày trước `T_split` | Baseline chính được so sánh trong câu hỏi nghiên cứu. Giá trị `W` phải được chọn trên validation, không phải test. |
| FR-3.4 | Item-KNN có seed | 3 phim seed + ma trận đồng xuất hiện từ train pool | Với mỗi seed, lấy item tương tự nhất; gộp điểm; xếp hạng. Độ tương tự dùng cosine trên vector item, có chuẩn hóa để giảm ưu thế của phim phổ biến. |
| FR-3.5 | Content-based | 3 phim seed + `genres` | Xây profile thể loại từ seed, xếp hạng phim theo độ tương đồng TF-IDF. Không cần lịch sử người khác, nên chạy được cả khi train pool rỗng. |
| FR-3.6 | Hybrid | Đầu ra FR-3.4 và FR-3.5 | Kết hợp tuyến tính có trọng số, trọng số chọn trên validation. |

Mọi phương án phải trả về đúng 10 phim, không trùng, không chứa seed.

### 4.4 Module đánh giá

| ID | Yêu cầu | Tiêu chí chấp nhận |
|---|---|---|
| FR-4.1 | Recall@10 | `số phim relevant trong Top-10 / tổng số phim relevant của user`, lấy trung bình trên các user |
| FR-4.2 | NDCG@10 | Báo cáo kèm, đo chất lượng thứ tự chứ không chỉ sự hiện diện |
| FR-4.3 | Coverage | Tỷ lệ item trong danh mục từng xuất hiện ở Top-10 của ít nhất một user |
| FR-4.4 | Xếp hạng trên toàn danh mục | Không dùng negative sampling để tính metric. Lý do: Krichene và Rendle (KDD 2020) cho thấy sampled metric có thể làm đảo thứ hạng giữa các mô hình. |
| FR-4.5 | Khoảng tin cậy | Chạy lại với ít nhất 5 seed ngẫu nhiên khác nhau, báo cáo trung bình và độ lệch chuẩn |
| FR-4.6 | Ablation số seed | Chạy với 1, 3, 5 phim seed để xem lợi ích tăng theo số tín hiệu như thế nào |

### 4.5 Giao diện

| ID | Yêu cầu |
|---|---|
| FR-5.1 | Màn hình Home ở trạng thái lạnh hiển thị Top-10 popularity kèm nhãn giải thích lý do gợi ý |
| FR-5.2 | Màn hình Onboarding cho phép chọn phim, có bộ đếm tiến độ, nút Xong chỉ bật khi đủ 3 phim |
| FR-5.3 | Màn hình Home cá nhân hóa hiển thị Top-10 mới kèm lý do ("vì bạn thích X") |
| FR-5.4 | Cho phép bỏ qua onboarding — đây là điều kiện để UC-1 tồn tại |

Giao diện ở mức wireframe phục vụ mô tả luồng, không yêu cầu triển khai đầy đủ.

## 5. Yêu cầu phi chức năng

| ID | Yêu cầu |
|---|---|
| NFR-1 | Tái lập được: mọi thực nghiệm cố định seed ngẫu nhiên, ghi lại version thư viện |
| NFR-2 | Một lần chạy toàn bộ pipeline đánh giá trên `ml-latest-small` hoàn thành dưới 10 phút trên CPU |
| NFR-3 | Mã nguồn tách module: `data/`, `split/`, `models/`, `eval/` độc lập, mỗi module test được riêng |
| NFR-4 | Kết quả xuất ra file CSV có cấu trúc để dựng bảng báo cáo tự động, không chép tay số liệu |

## 6. Kiến trúc hệ thống

Chi tiết sơ đồ trong `diagrams.drawio`, trang *3. Architecture*.

Hệ thống chia làm 3 tầng:

**Tầng offline** — nạp dữ liệu, làm sạch, chia cold-start, dựng ma trận đồng xuất hiện item-item và ma trận TF-IDF thể loại. Kết quả là các artifact được lưu lại để tầng serving nạp.

**Tầng serving** — chia 2 giai đoạn theo mẫu của Covington et al. (RecSys 2016):
- *Candidate generation*: thu hẹp từ toàn bộ danh mục xuống vài trăm ứng viên. Nguồn ứng viên khác nhau tùy trạng thái: popularity pool khi chưa có seed, item-KNN neighbors khi đã có seed.
- *Ranking*: chấm điểm lại tập ứng viên nhỏ và cắt Top-10.

Lý do tách 2 giai đoạn: chấm điểm toàn danh mục cho mỗi request không khả thi về latency khi danh mục lớn. Trong phạm vi project với dataset nhỏ, việc tách tầng là để thể hiện hiểu biết thiết kế, không phải vì bị giới hạn tài nguyên — điều này cần nói rõ trong báo cáo.

**Tầng đánh giá** — nhận Top-10 của mọi phương án, đối chiếu ground truth, xuất bảng metric.

## 7. Tiêu chí nghiệm thu toàn project

Project đạt khi tất cả các điều kiện sau thỏa mãn:

1. Pipeline chạy được từ đầu đến cuối bằng một lệnh, cho ra bảng kết quả.
2. Assertion chống rò rỉ ở FR-2.5 pass.
3. Bảng kết quả có đủ: Random, Popularity toàn cục, Popularity gần đây, Item-KNN seed, Content-based, Hybrid — trên cùng split, cùng metric, kèm độ lệch chuẩn.
4. Có bảng ablation theo số seed (1/3/5).
5. Có phân tích lỗi nêu được ít nhất một nhóm user hoặc nhóm phim mà phương án đề xuất thất bại.
6. Kết luận trong báo cáo tương xứng với bằng chứng. Nếu Popularity gần đây thắng, phải kết luận đúng như vậy.

## 8. Những điều chủ động không làm

Ghi lại để tránh phình phạm vi:

- Không dùng mô hình neural trước khi matrix factorization và item-KNN đã có kết quả đầy đủ.
- Không thêm metric mới sau khi đã nhìn thấy kết quả.
- Không tối ưu latency khi chưa có bằng chứng về nút thắt.
