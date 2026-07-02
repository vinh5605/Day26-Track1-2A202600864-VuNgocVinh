# Market Positioning Memo

**Idea:** AI trợ lý cảnh báo sớm & hỗ trợ quyết định lâm sàng cho bệnh viện tuyến tỉnh tại Việt Nam
**Câu hỏi trọng tâm:** Idea của tôi có fundable trong bối cảnh gọi vốn hiện tại không, và tôi cần bằng chứng gì để chứng minh điều đó?

## 1. Bối cảnh thị trường

Vietnam VC đang trong giai đoạn điều chỉnh rõ rệt: tổng giá trị và số lượng deal giảm liên tục, khoảng 30% vào cuối 2025 so với đỉnh 2021, đi kèm check size trung bình co lại đáng kể từ 2023 sang 2025. Idea của tôi **không** nằm trong 3 sector nhiều deal nhất hiện tại theo sector heatmap (Ecommerce, Edtech, Climate Tech) — nghĩa là sẽ không thể dựa vào câu chuyện "hot sector" để gọi vốn dễ dàng. Ngược lại, idea rơi đúng vào xu hướng đang tăng mạnh toàn cầu: funding cho AI agent/AI-native service tăng vọt (162 deal, 3,8 tỷ USD tính tới 2024), và khớp trực tiếp với 2 trong 4 trục "Request for Startups" mới nhất của YC — **AI-Native Service Companies** (thay thế công việc chuyên môn tốn nhân lực bằng AI) và **AI + Deeptech**. Bài toán "hỗ trợ quyết định lâm sàng liên tục" chính là dạng AI-native service — thay một phần công việc theo dõi/rà soát mà trước đây chỉ điều dưỡng/bác sĩ trực mới làm được.

## 2. Fundable hay không?

Ở giai đoạn **Pre-idea** hiện tại, câu trả lời trung thực là: **chưa đủ điều kiện gọi 1 vòng institutional Seed**, nhưng **đủ điều kiện pitch pre-seed/idea-stage check** (kiểu Antler, Ascend Vietnam Ventures, hoặc Medexel Accelerator của Zafar VC — xem [02-investor-mapping-table.md](02-investor-mapping-table.md)), với điều kiện chứng minh được 3 nhóm bằng chứng: unit economics sơ bộ hợp lý, kế hoạch dùng vốn rõ ràng, và một cơ chế an toàn lâm sàng đáng tin (external validation + human-veto) — vì đây chính là điểm mà cả 3 case đã học ở Day24 (Epic Sepsis Model, Optum, UnitedHealth nH Predict) đều thất bại.

## 3. Unit economics sơ bộ (ước tính, có giả định)

Mô hình giả định: B2B SaaS bán theo giường bệnh cho bệnh viện tuyến tỉnh quy mô ~300 giường.

- **Doanh thu/tháng/bệnh viện (ước tính):** 300 giường × 200.000 VND/giường/tháng = **60.000.000 VND** (~2.400 USD). *Giả định: mức giá tham khảo theo phân khúc SaaS y tế B2B tại Việt Nam, chưa có hợp đồng thật.*
- **Chi phí phục vụ/tháng/bệnh viện (ước tính):** hạ tầng suy luận mô hình (inference, không dùng LLM cỡ lớn mà dùng model risk-scoring nhẹ) + tích hợp HIS/EMR + hỗ trợ vận hành ≈ **25.000.000 VND** (~1.000 USD). *Giả định: chưa gồm chi phí bán hàng — chu kỳ bán cho bệnh viện thường 6-12 tháng — và chưa gồm chi phí tuân thủ/chứng nhận thiết bị y tế.*
- **Contribution margin ước tính:** 60.000.000 − 25.000.000 = **35.000.000 VND/tháng/bệnh viện (~58%)**. Đây là con số lạc quan cho giai đoạn đầu; cần validate lại bằng ít nhất 1 hợp đồng pilot thật.

## 4. Cash needs

Ước tính cần **3,5–5 tỷ VND (~150.000–210.000 USD)** cho 12-15 tháng runway để: (1) xây prototype risk-scoring trên dữ liệu retrospective đã ẩn danh từ 1 bệnh viện đối tác, (2) chạy 1 nghiên cứu validation hồi cứu **độc lập** (external validation) — bài học trực tiếp từ thất bại của Epic Sepsis Model, (3) trả lương đội core 3 người (1 clinical/product lead, 1 ML engineer, 1 cố vấn lâm sàng bán thời gian). Mức này khớp với ticket size pre-seed của Antler (120.000 USD) hoặc Medexel Accelerator của Zafar VC (tới 250.000 USD) — không khớp với ticket 1 triệu USD của AVV, nên cần cân nhắc gọi ít hơn nhu cầu lý thuyết hoặc kết hợp 2 investor.

## 5. KPI tới vòng tiếp theo (pre-seed → seed)

1. Ký được ít nhất **1 bệnh viện pilot** triển khai thử nghiệm có giám sát.
2. Đạt ngưỡng độ nhạy/độ đặc hiệu tối thiểu đã thống nhất trước với cố vấn lâm sàng, đo trên tập dữ liệu **validation độc lập** (không phải tập đã dùng để train).
3. Ghi log đầy đủ **tỷ lệ bác sĩ chấp nhận cảnh báo** (alert acceptance rate) và chứng minh cơ chế human-veto có hoạt động thực chất — vì "alert fatigue" và "veto hình thức" chính là 2 điểm mà cả Epic Sepsis Model và UnitedHealth nH Predict đều thất bại.

## 6. Kết luận

Idea fundable ở đúng stage (pre-seed/idea-stage), với đúng investor (fund chuyên healthtech hoặc fund nhận founder từ giai đoạn ý tưởng), miễn là pitch đi kèm bằng chứng cụ thể — không phải "AI sẽ giúp bệnh viện tốt hơn" mà là số ước tính unit economics, số tiền cần và mốc thời gian, và đặc biệt là cơ chế an toàn (external validation, human-veto) được thiết kế ngay từ đầu chứ không phải thêm vào sau khi xảy ra sự cố.
