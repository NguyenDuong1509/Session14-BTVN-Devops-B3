# GIẢI THÍCH CHI TIẾT: IMPORT TEMPLATE JVM (ID 4701) & FIX LỖI "NO DATA"

## 1. Thao tác Import Dashboard Template ID `4701` (JVM Micrometer)

Thay vì mất hàng tuần tự vẽ từng biểu đồ cho 5 thông số của Spring Boot, cộng đồng Grafana Labs đã cung cấp sẵn Template chuẩn **JVM (Micrometer)** với mã **ID `4701`**.

**Các bước Import cực nhanh (chỉ 30 giây):**
1. Đăng nhập vào Grafana UI tại `http://localhost:3000` (`admin` / `admin`).
2. Trên thanh điều hướng bên trái, chọn **Dashboards** → nhấn nút **New** (góc trên bên phải) → chọn **Import**.
3. Tại ô **Import via grafana.com**, nhập ID **`4701`** → nhấn nút **Load**.
4. Grafana tự động tải thông tin template **JVM (Micrometer)** về.
5. Ở phần chọn Data Source bên dưới, chọn **Prometheus** (Data Source đã tạo ở Bài 1).
6. Nhấn **Import** để hoàn tất!

---

## 2. Giải thích 3 biểu đồ quan trọng nhất đối với ứng dụng Java (Spring Boot)

Sau khi Import Dashboard `4701`, dưới đây là **3 biểu đồ sinh tử** cần theo dõi sát sao nhất khi vận hành hệ thống Java/Spring Boot:

### 2.1. JVM Heap Memory (Used / Committed / Max)
- **Metric sử dụng:** `jvm_memory_used_bytes{area="heap"}`, `jvm_memory_max_bytes{area="heap"}`.
- **Ý nghĩa:** Theo dõi lượng bộ nhớ **Heap** (nơi lưu trữ toàn bộ Object Java được tạo ra) đang được sử dụng so với giới hạn tối đa (`-Xmx`).
- **Tầm quan trọng:**
  - Nếu đường `Used` tăng liên tục theo hình bậc thang và không giảm xuống sau mỗi chu kỳ dọn rác → Dấu hiệu rõ ràng của **Memory Leak** (rò rỉ bộ nhớ).
  - Nếu `Used` chạm trần `Max` → Ứng dụng sẽ chết đột ngột với lỗi **`java.lang.OutOfMemoryError: Java heap space`**.

### 2.2. Garbage Collection (GC Pause Duration & Count)
- **Metric sử dụng:** `jvm_gc_pause_seconds_sum`, `jvm_gc_pause_seconds_count`.
- **Ý nghĩa:** Đo số lần và tổng thời gian bộ thu gom rác (Garbage Collector) phải tạm dừng ứng dụng (**Stop-The-World**) để dọn dẹp bộ nhớ.
- **Tầm quan trọng:**
  - Trong thời gian **Stop-The-World**, toàn bộ thread xử lý API của Spring Boot bị "đóng băng".
  - Nếu GC chạy quá nhiều hoặc mỗi lần pause kéo dài hàng trăm mili-giây / vài giây → **API Latency tăng vọt**, người dùng gặp tình trạng request bị treo hoặc lỗi `504 Gateway Timeout` từ Nginx.

### 2.3. HTTP Request Latency & Live Threads (I/O & Concurrency)
- **Metric sử dụng:** `http_server_requests_seconds_max` / `_sum`, `jvm_threads_live_threads`.
- **Ý nghĩa:**
  - **HTTP Request Latency:** Đo thời gian phản hồi thực tế của từng API endpoint để phát hiện truy vấn DB chậm hoặc nghẽn cổ chai.
  - **Thread Count (Live / Daemon / Peak):** Đo số lượng luồng đang hoạt động trong Tomcat/Undertow thread pool. Nếu `live threads` tăng chạm mức tối đa (`server.tomcat.threads.max`, mặc định 200) → hệ thống bị **Thread Pool Exhaustion** (treo toàn bộ request mới do tắc nghẽn I/O hoặc Deadlock).

---

## 3. Phân tích Bẫy (The Trap): Tại sao Dashboard báo "No data" và biến `application` trống rỗng?

### Hiện tượng:
Sau khi Import Dashboard `4701`, toàn bộ biểu đồ đều hiện **"No data"**. Kiểm tra thanh **Variable** trên đầu trang thấy mục `application` trống rỗng.

### Nguyên nhân kỹ thuật:
- Template `4701` định nghĩa một biến toàn cục tên là `$application` bằng câu truy vấn:
  ```promql
  label_values(jvm_memory_used_bytes, application)
  ```
- Mọi biểu đồ trong template đều lọc dữ liệu theo điều kiện `{application="$application"}`.
- Tuy nhiên, mặc định Spring Boot Actuator **KHÔNG tự động gắn label `application`** vào các metrics xuất ra. Vì vậy biến `$application` không tìm thấy giá trị nào → trống rỗng → mọi query đều không khớp dữ liệu → **"No data"**.

### Cách khắc phục trong `application.yml` của Spring Boot:
Bổ sung cấu hình sau vào `src/main/resources/application.yml`:
```yaml
spring:
  application:
    name: ecommerce-api

management:
  metrics:
    tags:
      application: ${spring.application.name}
```
- **Kết quả:** Mọi metric do Spring Boot xuất ra tại `/actuator/prometheus` sẽ có thêm nhãn `application="ecommerce-api"`, ví dụ:
  ```text
  jvm_memory_used_bytes{application="ecommerce-api",area="heap",id="G1 Eden Space"} 5.24288e+07
  ```
- Restart Spring Boot → Prometheus cào lại → Biến `application` trên Grafana tự động hiện `ecommerce-api` và toàn bộ biểu đồ sáng rực dữ liệu!
