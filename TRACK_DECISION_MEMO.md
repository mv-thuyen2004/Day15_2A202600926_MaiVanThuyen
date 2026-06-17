# TRACK DECISION MEMO - Day 15

*   **Họ tên:** Mai Văn Thuyên
*   **Mã học viên:** 2A202600926
*   **Pathway:** [ ] A / [x] B / [ ] C / [ ] D *(Lựa chọn Pathway B - Data & Infrastructure)*

---

### 1. ĐỊNH HƯỚNG
*Vài job/role mình hướng tới + kỹ năng mỗi job đòi hỏi (từ JD thật + report)*

*   **Job 1:** MLOps Engineer / AI Platform Engineer
    *   *Kỹ năng cần:* Quản lý container (Docker, Kubernetes), thiết lập CI/CD pipelines (GitHub Actions, GitLab CI), am hiểu các nền tảng Cloud (AWS, GCP), triển khai model server (Triton Inference Server, vLLM), giám sát hệ thống (Prometheus, Grafana, Langfuse), API Gateway & Load Balancing.
*   **Job 2:** Data Engineer / Platform Engineer
    *   *Kỹ năng cần:* Lập trình Python & SQL, xây dựng và tối ưu data pipelines (Apache Airflow, Prefect), lưu trữ dữ liệu (BigQuery, Snowflake, PostgreSQL, Redis), tối ưu hóa truy vấn và bảo mật thông tin.
*   **Job 3:** Cloud DevOps Engineer (AI/ML Focus)
    *   *Kỹ năng cần:* Thiết lập hạ tầng dưới dạng mã (Terraform), quản trị hệ điều hành Linux, thiết kế hệ thống Stateless/High Availability, xử lý và bảo vệ dữ liệu nhạy cảm (PII Redaction, Guardrails).

---

### 2. ĐỐI CHIẾU BẢN THÂN
*Đối chiếu năng lực và sở thích từ Phase 1*

*   **Những việc mình đã làm được (liệt kê tự do, không giới hạn):**
    *   Xây dựng API, container hóa ứng dụng với Docker, tối ưu hóa kích thước Docker Image từ ~1.02 GB (Single-stage) xuống còn ~160 MB (Multi-stage + Slim base), giảm 84% dung lượng.
    *   Triển khai thực tế ứng dụng AI Agent lên các nền tảng Cloud (Render, Railway).
    *   Thiết kế hệ thống bảo mật API toàn diện: Cấu hình API Key, xác thực qua JWT Token, giới hạn tần suất yêu cầu (Rate Limiting).
    *   Xây dựng hệ thống Stateless Design lưu trữ session và budget qua Redis, tích hợp Cost Guard để kiểm soát chặt chẽ ngân sách LLM token cho từng user.
    *   Cài đặt Observability Stack hoàn chỉnh: Structured JSON logging, cơ chế truyền mã định danh (Correlation ID propagation), loại bỏ dữ liệu nhạy cảm (PII scrubbing), tracing chi tiết với Langfuse, định nghĩa SLOs (latency, error rate, cost) và cấu hình Alerting rules.
    *   Thiết kế hệ thống chịu tải cao: Chạy 3 replica sau Nginx Load Balancer (Round-Robin), cấu hình Graceful Shutdown bắt tín hiệu SIGTERM để không ngắt quãng request.
    *   Triển khai hệ thống phòng thủ đa lớp (Defense-in-Depth Pipeline) kết hợp Regex Guardrails, Topic Filter, Output Content Filter và NeMo Guardrails để chống Prompt Injection, Jailbreak và rò rỉ dữ liệu.
*   **Loại công việc cho mình năng lượng, muốn làm tiếp:**
    *   Thiết kế kiến trúc hệ thống, cấu hình hạ tầng mạng, bảo mật thông tin và tối ưu hóa hệ thống lưu trữ/truy vấn.
    *   Tự động hóa quy trình triển khai (CI/CD), thiết lập hệ thống giám sát (Monitoring/Observability) để phát hiện sự cố nhanh chóng.
    *   Tối ưu hóa tài nguyên phần cứng, quản lý chi phí vận hành ứng dụng AI ở quy mô lớn.

---

### 3. KỸ NĂNG MÌNH ĐỊNH PHÁT TRIỂN TỚI
*Xác định các kỹ năng trọng tâm cần nâng cấp*

*   **Kỹ năng định phát triển:** Kubernetes (K8s) & Container Orchestration, Infrastructure as Code (Terraform), nâng cao kiến thức MLOps (Feature Store, Model Registry, Model Monitoring).
*   **Gap lớn nhất + thứ mình sẽ build để cho thấy tiến bộ:**
    *   *Gap lớn nhất:* Kinh nghiệm thực tế trong việc vận hành cụm Kubernetes ở môi trường sản xuất thực tế và quản lý hạ tầng Cloud một cách tự động qua Terraform.
    *   *Thứ mình sẽ build:* Một hệ thống AI Agent hoàn chỉnh được chạy trên Kubernetes cục bộ (Minikube hoặc K3s), cấu hình tự động mở rộng (Autoscaling) dựa trên tải thực tế, và tự động hóa toàn bộ quá trình provisioning tài nguyên cloud bằng Terraform.

---

### 4. QUYẾT ĐỊNH TRACK
*Lựa chọn track phát triển dài hạn*

*   **Track chọn:** **T2 - Data & Infrastructure**
    *   *Vì:* Qua các bài thực hành và lab thực tế, tôi nhận ra mình có niềm đam mê lớn và thế mạnh rõ rệt trong việc làm việc với hệ thống (Docker, Redis, Nginx, Linux, cloud hosting) và bảo mật hơn là phát triển mô hình hoặc làm sản phẩm. Cảm giác thiết lập một hệ thống tự động, bảo mật, hoạt động trơn tru và có khả năng chịu tải tốt mang lại cho tôi nhiều năng lượng và sự hào hứng nhất.
*   **Track cân nhắc nhưng KHÔNG chọn + lý lẽ mạnh nhất cho nó:**
    *   *T3 - AI Engineering:* Dù việc thiết kế Agentic workflows hay RAG rất thú vị, nhưng tôi nhận thấy giá trị cốt lõi mình muốn mang lại là xây dựng một nền móng hạ tầng vững chắc, đáng tin cậy để các ứng dụng AI đó có thể vận hành ổn định và an toàn trên môi trường production.
*   **Dấu hiệu sẽ khiến mình xem lại lựa chọn:**
    *   Nếu công việc liên quan đến hạ tầng trở nên quá thủ công, thiếu đi sự ứng dụng của các công cụ tự động hóa hoặc MLOps hiện đại, hoặc khi tôi nhận thấy bản thân có mong muốn trực tiếp thiết kế giải thuật và logic thông minh cho AI Agent nhiều hơn là tối ưu hóa hệ thống chạy nó.

---

### 5. ĐỊNH HƯỚNG & CHUẨN BỊ
*Kế hoạch hành động trong thời gian tới*

*   **Định hướng tiếp theo:** Tập trung học sâu vào các công cụ Data Engineering, Data Pipeline và thực hành triển khai các mô hình AI trên nền tảng MLOps.
*   **Những thứ cần chuẩn bị:** Học tập và ôn luyện để thi chứng chỉ AWS Certified Cloud Practitioner / Solutions Architect, thực hành viết code Terraform và làm chủ các công cụ CI/CD nâng cao.
*   **Plan nếu có:** Thiết lập một dự án cá nhân tích hợp đầy đủ quy trình MLOps: từ thu thập dữ liệu tự động, lưu trữ vào Database, tự động hóa build/test/deploy bằng Docker và GitHub Actions, đến giám sát hiệu năng thực tế.
*   **Câu hỏi còn mở:** Làm thế nào để tối ưu hóa chi phí hạ tầng (compute & storage) một cách hiệu quả nhất khi triển khai các hệ thống LLM / VLM đòi hỏi tài nguyên GPU lớn đối với các doanh nghiệp vừa và nhỏ?
