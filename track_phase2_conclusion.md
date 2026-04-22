# Kết luận Track Phase 2 - Nhóm 26

Dựa trên quá trình phân tích và đánh giá tại Worksheet 5, Nhóm 26 đã thống nhất định hướng cho Phase 2 của dự án **University Admissions & Student Support Agent**.

## 1. Tự đánh giá Năng lực Nhóm
Nhóm đã đánh giá năng lực hiện tại trên 3 trụ cột chính:
- **Business / Product (4/5):** Mạnh ở mảng xác định bài toán, chân dung người dùng (thí sinh, sinh viên, cán bộ), và thiết kế logic sản phẩm.
- **AI Engineering / Application (4/5):** Đây là thế mạnh lớn nhất của nhóm, đặc biệt trong việc thiết kế luồng AI assistant, kiến trúc RAG, prompting và xử lý agent.
- **Infra / Data / Ops (2.5/5):** Nhóm hiểu cơ chế cơ bản (hybrid, queue, fallback) nhưng chưa mạnh ở mảng triển khai hệ thống lớn (MLOps, vLLM, data pipelines).

## 2. Định hướng Track Phase 2
Nhóm quyết định chọn **Track 3 – AI Application**.

### Lý do lựa chọn:
1. **Phù hợp với tính chất dự án:** Bài toán AI Tư vấn Tuyển sinh mang đậm tính chất ứng dụng (AI application), yêu cầu thiết kế Agent linh hoạt, trích xuất dữ liệu (RAG) hiệu quả và xử lý hội thoại tốt thay vì tập trung vào hạ tầng GPU hay chiến lược kinh doanh đơn thuần.
2. **Phát huy tối đa thế mạnh:** Lựa chọn Track 3 tận dụng trực tiếp điểm mạnh cốt lõi của nhóm (AI Engineering - 4/5) để đào sâu vào Advanced Agent Patterns, Long-term Memory, và Evaluation.
3. **Tại sao không chọn Track 1 hay 2:** 
   - Không chọn *Track 1 (Business)* vì concept sản phẩm và trải nghiệm UX cơ bản đã được định hình tốt.
   - Không chọn *Track 2 (Infra)* vì bài toán hiện tại chưa đòi hỏi phải scale hạ tầng lên mức quá phức tạp (như cluster vLLM lớn hay Data Lakehouse).

## 3. Các kỹ năng trọng tâm cần bổ sung trong Phase 2
Để biến hệ thống từ một "công cụ trả lời câu hỏi" thành "người đồng hành cá nhân hóa", nhóm xác định cần hoàn thiện 3 nhóm kỹ năng:
1. **Production Evaluation:** Biết cách thiết kế hệ thống đánh giá tự động để đo lường tỷ lệ ảo giác (hallucination), chất lượng retrieval và độ chính xác của câu trả lời.
2. **Memory & Long-term Context Management:** Xây dựng cơ chế bộ nhớ để Agent có thể theo dõi tiến trình làm hồ sơ của thí sinh/sinh viên qua nhiều phiên chat khác nhau mà không bị mất ngữ cảnh.
3. **Observability (Monitoring/Logging cơ bản):** Thiết lập hệ thống theo dõi luồng RAG và fallback để giám sát độ ổn định của bot trong những ngày cao điểm tuyển sinh.
