---
title: "Event 1"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# AWS Cloud Mastery: Xây dựng Amazon Bedrock Agent từ Prototype đến Production

Tham gia buổi workshop chuyên đề thuộc chương trình **First Cloud Journey (FCAJ) AI**, mình có dịp ngồi cùng hơn một trăm bạn sinh viên và thực tập sinh trong không khí rất sôi nổi và tập trung. Chương trình được dẫn dắt theo bốn phần nối tiếp nhau khá chặt chẽ, bắt đầu từ khoảng cách giữa làm AI thử nghiệm và vận hành thực tế (**The Gap**), đi qua bốn trụ cột kỹ thuật ngoài Model (**The Four Pillars**), đến kiến trúc giải pháp trên AWS (**The AWS Answer**), và khép lại bằng định hướng tương lai cho Agentic AI với **Amazon Bedrock AgentCore** (**The Road Ahead**).

Xuyên suốt cả buổi là một thông điệp rất thực tế: lên được một bản thiết kế AI hay một bản thử nghiệm giúp tăng năng suất mới chỉ là bước khởi đầu, còn để AI thực sự chạy ổn định trên môi trường Production lại là cả một bài toán lớn về hạ tầng, bảo mật và vận hành.

---

### Thông tin chung

* **Chương trình:** Workshop chuyên đề thuộc chương trình First Cloud AI Journey (FCAJ)
* **Chủ đề:** Xây dựng Amazon Bedrock Agent từ Prototype đến Production
* **Thời gian:**  Sáng thứ Bảy, ngày 14/11/2026
* **Vai trò:** Người tham dự
* **Địa điểm:** Văn phòng AWS Việt Nam (TP. Hồ Chí Minh)
* **Diễn giả:** Nguyễn Lâm Anh, Trần Phương Huyền, Phúc Khang, Huỳnh An Khương, Nguyễn Quốc Bảo (Thành viên AWS First Cloud AI Journey – FCAJ)
* **Đơn vị tổ chức:** AWS First Cloud AI Journey (FCAJ) & AWS Study Group
---

### Nội dung nổi bật

#### 1. The Gap: Khoảng cách giữa Academic AI và Enterprise AI
Ở phần mở đầu, diễn giả đưa ra một phép so sánh rất dễ hình dung giữa **Academic AI** và **Enterprise AI**, giống như sự khác biệt giữa nấu ăn trong bếp gia đình và vận hành cả một chuỗi nhà hàng:

* **Academic AI:** Khi làm đồ án hay nghiên cứu ở trường, mục tiêu chính thường là tối ưu độ chính xác trên tập dữ liệu sạch và cố định, chỉ có vài người dùng thử và chạy được một lần ra kết quả đúng là đạt.
* **Enterprise AI:** Khi bước sang môi trường doanh nghiệp, hệ thống phải phục vụ hàng triệu người dùng trên nền dữ liệu thật biến động liên tục, vận hành 24/7 không được phép gián đoạn, và đích đến cuối cùng phải là giá trị kinh doanh.

Ví dụ thực tế từ **Mobileye** khiến mình khá ấn tượng: với hơn **230 triệu chip EyeQ** đang hoạt động và hàng nghìn phiên ghi hình lái xe mỗi ngày, có tới **66% lượng ticket hỗ trợ** chỉ là hỏi trạng thái thông thường, nhưng các kỹ sư có chuyên môn lại phải mất khoảng **15 cú click** qua nhiều hệ thống backend mới trả lời được. Những kịch bản cứng nhắc kiểu rule-based hay cây quyết định truyền thống không xử lý nổi sự đa dạng của yêu cầu ngoài đời thực, và đó là lý do doanh nghiệp cần đến **AI Agent**.

---

#### 2. The Four Pillars: Bốn trụ cột kỹ thuật ngoài Model
Từ bài toán đó, buổi chia sẻ nhấn mạnh rằng Model chỉ là phần "công thức nấu ăn", còn để vận hành như một "chuỗi nhà hàng" thì xung quanh nó bắt buộc phải có bốn trụ cột chính, tất cả đều dựa trên nguyên tắc **chia sẻ trách nhiệm của Cloud (Shared Responsibility Model)** — AWS lo phần hạ tầng bên dưới, còn người phát triển tập trung quản lý dữ liệu và cách sử dụng:

1. **Bảo mật (Security):**
   * Dùng **AWS KMS** để bảo vệ bí mật dữ liệu và **IAM** để kiểm soát chặt ai được quyền chạm vào tài nguyên nào.
   * Trang bị **Guardrails** để sàng lọc cả đầu vào lẫn đầu ra, ngăn chặn những rủi ro đặc thù của AI như việc người dùng tìm cách đánh lừa model.
2. **Độ tin cậy (Reliability):**
   * Hệ thống cần có **health check**, gắn **request ID**, theo dõi **tracing** và triển khai dự phòng trên nhiều **Availability Zone (Multi-AZ)** để không bị sập cục bộ.
3. **Khả năng mở rộng linh hoạt (Scalability):**
   * Kết hợp giữa **Load Balancer** để chia đều lưu lượng truy cập giữa các instance, **Auto Scaling** để tự thêm hoặc bớt tài nguyên, và **AWS Lambda** để tự động nhân bản khi cần.
4. **Tối ưu chi phí (Cost Optimization):**
   * Thay vì lúc nào cũng gọi model lớn nhất gây tốn kém, đội phát triển nên chọn **model nhỏ hơn** cho những tác vụ phù hợp.
   * Kết hợp **cache** lại các truy vấn lặp đi lặp lại và theo dõi ngân sách qua **AWS Cost Explorer** cùng **AWS Budgets**.

---

#### 3. The AWS Answer: Kiến trúc tham khảo cho AI Agent trên Production
Để minh họa cụ thể hơn, diễn giả trình bày một kiến trúc tham khảo hoàn chỉnh trên AWS giúp đưa một bản thiết kế AI Agent ra chạy thật:

* **Compute & Mạng lưới:** Lập trình viên đóng gói và đẩy container image lên **Amazon ECR**, sau đó triển khai **Strands Agent** trên **Amazon ECS Fargate** nằm trong **Private Subnet** trải rộng ở **hai Availability Zone** để đảm bảo tính sẵn sàng cao.
* **Luồng lưu lượng:** Lưu lượng từ người dùng đi qua **Internet Gateway** và **Application Load Balancer (ALB)** để vào hệ thống, còn chiều gọi ra ngoài như sử dụng công cụ tìm kiếm **Tavily** hoặc gửi dữ liệu theo dõi về **LangFuse** sẽ đi qua **NAT Gateway** ở **Public Subnet**.
* **AI quản lý sẵn, Lưu trữ & Bảo vệ:** Phía sau hệ thống là **Amazon Bedrock** cung cấp các Foundation Model thông qua API được quản lý sẵn, **Amazon DynamoDB** để lưu trữ trạng thái, **Amazon CloudWatch** để giám sát, cùng **AWS WAF** và **AWS Secrets Manager** để tăng cường lớp bảo vệ.

---

#### 4. The Road Ahead: Agentic AI với Amazon Bedrock AgentCore
Phần cuối và cũng là phần mình thấy tâm đắc nhất là khi buổi học đi sâu vào Agentic AI với **Amazon Bedrock AgentCore**. Khi một tổ chức có nhiều nhóm cùng phát triển AI, việc mỗi nhóm tự dựng lại toàn bộ hạ tầng Agent từ đầu sẽ rất lãng phí, nên cần một nền tảng dùng chung để giảm lặp lại khâu thiết lập.

**Amazon Bedrock AgentCore** được giới thiệu như một lớp năng lực quản lý sẵn, đứng giữa ứng dụng Agent (viết bằng **Strands Agents SDK**) với Model và các hệ thống nghiệp vụ bên dưới, tập trung giải quyết ba thách thức lớn: bảo mật và độ tin cậy, khả năng tích hợp nhưng vẫn giữ quyền kiểm soát, và khả năng quan sát cũng như đánh giá hành vi Agent.

Hệ sinh thái này gồm **năm thành phần chính**:

* **Runtime:** Cung cấp môi trường chạy được quản lý, tự co giãn và cô lập từng phiên làm việc.
* **Gateway:** Chuẩn hóa cách Agent kết nối tới các công cụ và API bên ngoài thông qua giao thức **MCP (Model Context Protocol)**.
* **Identity:** Tách biệt rạch ròi giữa **Inbound Auth** (xác thực người dùng gọi Agent qua **Cognito**, **JWT** hoặc **IAM**) và **Outbound Auth** (cấp quyền cho Agent thay mặt người dùng gọi tới tài nguyên ngoài thông qua cơ chế đổi workload token lấy outbound **OAuth2** token).
* **Memory:** Hỗ trợ lưu cả trí nhớ ngắn hạn theo phiên lẫn trí nhớ dài hạn như sở thích hay thông tin ngữ nghĩa được mã hóa và cô lập theo từng namespace trong **VPC**.
* **Observability:** Tương thích chuẩn **OpenTelemetry** giúp theo dõi 360 độ từng bước thực thi của Agent — từ việc gọi LLM nào, dùng hết bao nhiêu token, độ trễ và chi phí ra sao, đến debug từng lần gọi tool và che giấu dữ liệu nhạy cảm.

Bên cạnh đó, diễn giả cũng điểm qua bốn mẫu điều phối **Multi-Agent** phổ biến gồm: **Routing / Supervisor**, **Sequential**, **Parallel** và **Evaluator-Optimizer**.

---

### Hoạt động ôn tập & Minigame

Khép lại buổi workshop vào khoảng 12 giờ trưa là phần minigame trên **Quiz.com** với **20 câu hỏi ôn tập** cho hơn một trăm người tham gia, xoay quanh đúng những kiến thức vừa học như mô hình chia sẻ trách nhiệm AWS, vai trò của IAM, Load Balancer, chiến lược tối ưu chi phí bằng model nhỏ và cache, mục đích của Guardrails, vai trò của Amazon Bedrock và cách phân biệt năm thành phần của AgentCore.

---

### Bài học rút ra & Cảm nhận cá nhân

Sau khi tham dự sự kiện này, điều lớn nhất mình rút ra là **sự thay đổi trong tư duy khi tiếp cận các dự án AI**. Trước đây mình thường chỉ chú tâm vào việc viết prompt hoặc chọn model sao cho thông minh, nhưng giờ mình hiểu rằng để một bản thiết kế AI thực sự bước ra được môi trường Production và mang lại hiệu quả, người kỹ sư phải tính tới **bảo mật, chi phí và khả năng giám sát ngay từ đầu**.

Việc nắm được cách kết hợp **Strands Agents SDK** cùng các dịch vụ quản lý sẵn như **Amazon Bedrock** và **Bedrock AgentCore** cũng cho mình một hướng tiếp cận thực tế và bài bản hơn rất nhiều nếu sau này muốn xây dựng các hệ thống AI Agent hoàn chỉnh.

---

### Hình ảnh tham gia sự kiện

![Ảnh tham dự buổi workshop FCJ AI về Amazon Bedrock & AgentCore](/images/4-EventParticipated/event1-fcj-bedrock-agentcore.jpg)
