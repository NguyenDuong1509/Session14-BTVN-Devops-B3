# Session 14 - Bài tập 3: Đứng trên vai người khổng lồ (Import Template JVM ID 4701)

Dự án hướng dẫn triển khai nhanh hệ thống giám sát ứng dụng Spring Boot bằng cách Import Template cộng đồng **JVM (Micrometer) - ID `4701`** trên Grafana và khắc phục lỗi **"No data"** do thiếu tag `application`.

---

## 🚀 1. Thao tác Import Dashboard ID `4701` trên Grafana

1. Truy cập Grafana (`http://localhost:3000`, đăng nhập `admin` / `admin`).
2. Vào **Dashboards** → nhấn **New** → chọn **Import**.
3. Nhập ID **`4701`** vào ô **Import via grafana.com** → nhấn **Load**.
4. Chọn Data Source là **Prometheus** → nhấn **Import**.

---

## 📊 2. 3 biểu đồ quan trọng nhất cho ứng dụng Java / Spring Boot

| Biểu đồ | Metric cốt lõi | Ý nghĩa vận hành |
| :--- | :--- | :--- |
| **1. JVM Heap Memory** | `jvm_memory_used_bytes{area="heap"}` | Phát hiện sớm **Memory Leak** và ngăn chặn crash **`OutOfMemoryError`**. |
| **2. Garbage Collection (GC Pause)** | `jvm_gc_pause_seconds_sum` | Theo dõi thời gian **Stop-The-World** làm đóng băng ứng dụng và tăng vọt API latency. |
| **3. HTTP Latency & Thread Count** | `http_server_requests_seconds_*`, `jvm_threads_live_threads` | Đo tốc độ phản hồi API và phát hiện nghẽn **Thread Pool Exhaustion** / Deadlock. |

---

## ⚠️ 3. Khắc phục Bẫy "No data" (Biến `application` trống rỗng)

File `application.yml` của Spring Boot **bị thiếu dòng khai báo tag `application`** ở mục `management.metrics.tags`:

```yaml
spring:
  application:
    name: ecommerce-api

management:
  metrics:
    tags:
      application: ${spring.application.name}   # <--- DÒNG BẮT BUỘC PHẢI CÓ!
```

---

## 🖼️ Minh chứng hoàn thành (Proofs)

Các ảnh chụp màn hình minh chứng trong `homework/session_14/exercise_03/`:
1. `grafana_import_dashboard_4701_proof.png`: Thao tác Import Dashboard ID `4701` (JVM Micrometer) thành công.
2. `spring_boot_missing_application_tag_fix_proof.png`: So sánh metric trước và sau khi thêm `management.metrics.tags.application` trong `application.yml`.
3. `jvm_micrometer_charts_and_metrics_proof.png`: Kiểm chứng dữ liệu Heap Memory, GC Pause và Live Threads với label `application="ecommerce-api"`.
