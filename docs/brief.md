# Brief — Gợi ý Top-K phim cho người dùng mới (User Cold Start)

**Mã sinh viên:** 23BI14434
**Ngày:** 2026-12-15
**Trạng thái:** Đã chốt phạm vi

---

## 1. Bối cảnh

Hệ thống gợi ý phim dựa trên collaborative filtering hoạt động tốt khi đã có lịch sử tương tác của người dùng. Với người dùng mới, hệ thống không có vector sở thích nào để so khớp — đây là bài toán **user cold start**.

Trong thực tế, nhiều hệ thống xử lý tình huống này bằng cách hiển thị danh sách phim phổ biến gần đây. Đây là phương án an toàn nhưng không cá nhân hóa. Một phương án thay thế là bước onboarding: yêu cầu người dùng chọn một vài phim họ đã thích, rồi dùng tín hiệu đó để gợi ý.

Project này đo xem bước onboarding đó có thực sự mang lại cải thiện đo được hay không.

## 2. Vấn đề

Khi người dùng mới vào hệ thống, có hai thời điểm:

- **Thời điểm A** — người dùng chưa chấm phim nào. Hệ thống chỉ có lịch sử chấm điểm của những người dùng khác.
- **Thời điểm B** — người dùng vừa cung cấp 3 phim họ thích trong bước onboarding.

Câu hỏi là liệu tín hiệu ở thời điểm B có đủ để vượt qua gợi ý theo độ phổ biến ở thời điểm A hay không.

## 3. Câu hỏi nghiên cứu

> Với người dùng mới, việc biết 3 phim họ thích có giúp hệ thống đưa được nhiều phim họ sẽ chấm cao vào Top-10 hơn so với gợi ý theo độ phổ biến gần đây không?

Đây là câu hỏi có thể bác bỏ được (falsifiable): nếu Recall@10 của hệ thống có seed không cao hơn baseline độ phổ biến một cách ổn định qua các seed ngẫu nhiên, giả thuyết bị bác bỏ.

## 4. Giả thuyết

**H1:** Gợi ý có seed (3 phim ưa thích) đạt Recall@10 cao hơn baseline độ phổ biến gần đây.

**H0:** Không có khác biệt có ý nghĩa giữa hai phương án.

Lưu ý: H0 là kết quả hoàn toàn chấp nhận được và cần được báo cáo trung thực nếu xảy ra. Tài liệu Dacrema et al. (RecSys 2019) cho thấy baseline đơn giản thường mạnh hơn kỳ vọng.

## 5. Định nghĩa bài toán

| Thành phần | Định nghĩa |
|---|---|
| User | Người xem phim lần đầu sử dụng hệ thống |
| Item | Một bộ phim trong danh mục có thể gợi ý tại thời điểm đó |
| Interaction | Lượt chấm điểm trực tiếp (explicit feedback), bản ghi gồm `userId, movieId, rating, timestamp` |
| Đầu vào | Lịch sử chấm điểm đã có trên hệ thống; nếu người dùng mới đã cung cấp, thêm danh sách phim họ thích |
| Đầu ra | Danh sách K phim được xếp hạng, K = 10 |
| Nhãn liên quan (relevant) | Phim được người dùng chấm từ 4 sao trở lên trong giai đoạn kiểm tra |
| Metric chính | Recall@10 |

## 6. Phạm vi

**Trong phạm vi**
- Dữ liệu MovieLens (schema `userId, movieId, rating, timestamp`)
- Mô phỏng người dùng cold start bằng cách chia dữ liệu theo thời gian
- Baseline: Random, Popularity gần đây
- Phương án đề xuất: Item-KNN có seed, Content-based theo thể loại, Hybrid
- Đánh giá offline: Recall@10, NDCG@10, Coverage
- Wireframe mô tả luồng onboarding

**Ngoài phạm vi**
- A/B test online, đo CTR hay retention thực tế
- Triển khai production, tối ưu latency ở quy mô lớn
- Mô hình sequential (SASRec, BERT4Rec) và LLM-based recommender
- Xử lý item cold start (phim mới chưa ai chấm)

## 7. Tiêu chí thành công

Project được coi là hoàn thành khi:

1. Có bảng kết quả so sánh tất cả phương án trên cùng một split, cùng một metric, có ghi seed ngẫu nhiên.
2. Mỗi lựa chọn thiết kế (cách chia dữ liệu, ngưỡng relevant, số seed) đều có lý do được ghi lại.
3. Câu hỏi nghiên cứu được trả lời bằng số liệu, kể cả khi câu trả lời là "không có cải thiện".
4. Có phân tích lỗi: phương án đề xuất thất bại với nhóm người dùng nào, nhóm phim nào.

## 8. Dữ liệu

MovieLens, bản có schema `userId, movieId, rating, timestamp` cho file ratings và `movieId, title, genres` cho file movies. Bản `ml-latest-small` đủ cho phát triển; bản lớn hơn dùng khi cần kiểm chứng kết quả ổn định.

Cần xác nhận bằng EDA trước khi dùng: số user, số item, độ thưa của ma trận, phân phối rating, độ dài lịch sử mỗi user, phân phối long-tail của item.

## 9. Rủi ro chính

| Rủi ro | Tác động | Giảm thiểu |
|---|---|---|
| Rò rỉ dữ liệu khi chia random thay vì theo thời gian | Kết quả vô giá trị | Bắt buộc chia theo timestamp, seed phải nằm trước test window |
| Baseline popularity được tính trên toàn bộ dữ liệu gồm cả tương lai | Baseline bị thổi phồng hoặc hạ thấp sai | Chỉ tính popularity trên train window |
| Tune hyperparameter trên test set | Kết quả không tái lập được | Tách validation set riêng |
| Số user cold start sau khi lọc quá ít | Kết quả không có ý nghĩa thống kê | Kiểm tra cỡ mẫu ở bước EDA, báo cáo khoảng tin cậy |
| Chỉ báo cáo Recall@10 | Bỏ sót popularity bias | Báo cáo kèm Coverage và Novelty |

## 10. Tài liệu tham khảo

- Dacrema, Cremonesi, Jannach (RecSys 2019). *Are We Really Making Much Progress? A Worrying Analysis of Recent Neural Recommendation Approaches.*
- Rendle et al. (RecSys 2020). *Neural Collaborative Filtering vs. Matrix Factorization Revisited.*
- Krichene, Rendle (KDD 2020). *On Sampled Metrics for Item Recommendation.*
- Hu, Koren, Volinsky (ICDM 2008). *Collaborative Filtering for Implicit Feedback Datasets.*
