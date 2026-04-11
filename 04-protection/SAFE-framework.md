# SAFE — Framework Dự phòng & Xử lý Khủng hoảng

> **Hệ thống cảnh báo sớm và xử lý sự cố giúp bảo vệ thương hiệu cá nhân của bạn trước những rủi ro truyền thông không đáng có.**

## Tổng quan

Khủng hoảng truyền thông với cá nhân thường đến từ sự bất ngờ và mất kiểm soát. Framework SAFE được thiết kế để một người có thể bình tĩnh dò tìm rủi ro, phân tích tình hình và đưa ra phản hồi nhân văn, hiệu quả nhất.

```mermaid
graph TD
    S["S: Scan (Dò tìm)"] --> A["A: Analyze (Phân tích)"]
    A --> F["F: Frame (Định khung)"]
    F --> E["E: Evolve (Cải thiện)"]
    E --> S
    
    subgraph Actions ["Hành động"]
        S1["Lắng nghe & Hệ thống cảnh báo"]
        A1["Đánh giá mức độ & Thang điểm"]
        F1["Thông điệp & La bàn 4 điểm"]
        E1["Sửa sai & Nâng cấp hệ thống"]
    end
    
    S -.-> S1
    A -.-> A1
    F -.-> F1
    E -.-> E1

    style S fill:#fff0f0,stroke:#ffcccb,stroke-width:2px
    style A fill:#f0f0ff,stroke:#ccccff,stroke-width:2px
    style F fill:#f0fff0,stroke:#ccffcc,stroke-width:2px
    style E fill:#fffcf0,stroke:#fff4cc,stroke-width:2px
```

Triết lý của SAFE là: **"Nhìn nhận vấn đề bằng con mắt của nạn nhân và giải quyết bằng thái độ của người có trách nhiệm."**

---

## Các thành phần

### S — Scan (Dò tìm)
Thiết lập hệ thống lắng nghe cộng đồng và bản thân.
- **Hành động:** Sử dụng Google Alerts, theo dõi các group cộng đồng trong ngành, lắng nghe phản hồi từ khách hàng và nhân viên.
- **Câu hỏi:** Có dấu hiệu nào của một sự bất mãn đang âm ỉ không?

### A — Analyze (Phân tích)
Đánh giá mức độ nghiêm trọng trước khi phản ứng. Không phải mọi "lùm xùm" đều cần lên tiếng.
- **Hành động:** Thống kê mức độ lan truyền, xác định ai là nạn nhân, kiểm tra tính đúng đắn của thông tin.
- **Thang điểm:** Sử dụng [Bảng chấm điểm rủi ro](#-bang-cham-diem-rui-ro) (1-25 điểm).

### F — Frame (Định khung)
Xây dựng thông điệp phản hồi lấy nạn nhân làm trung tâm.
- **Hành động:** Sử dụng **La bàn 4 điểm**: Nhận trách nhiệm → Thấu cảm nạn nhân → Khắc phục & Bồi thường → Cam kết ngăn tái diễn.
- **Công thức:** Xin lỗi đầy đủ 6 phần (Không dùng từ "nhưng/tuy nhiên").

### E — Evolve (Cải thiện)
Biến biến cố thành cơ hội để trưởng thành và nâng cấp hệ thống.
- **Hành động:** Hoàn tất các cam kết sửa sai, công khai lộ trình thay đổi, tích hợp bài học vào vận hành cá nhân/doanh nghiệp.

---

## Cách áp dụng

1. **Giai đoạn bình thường:** Tập trung vào **S** (Scan). Luôn để chuông báo cháy ở trạng thái sẵn sàng.
2. **Giai đoạn chớm sự cố:** Kích hoạt **A** (Analyze) để biết nên Im lặng, Giải thích hay Xin lỗi.
3. **Giai đoạn xử lý:** Dùng **F** (Frame) để viết thông điệp. Đừng để cái tôi lấn át sự thấu cảm.
4. **Giai đoạn phục hồi:** Thực hiện **E** (Evolve) để lấy lại niềm tin từ nhóm trung lập.

---

## 🔥 Bảng chấm điểm rủi ro
| Điểm | Mức độ | Hành động đề xuất |
|---|---|---|
| 5-8 | Nhẹ | Theo dõi, phản hồi nội bộ hoặc ngắn gọn nếu cần. |
| 9-12 | Trung bình | Giải thích công khai, đính chính thông tin nhanh. |
| 13-16 | Cao | Xin lỗi công khai, đưa ra phương án khắc phục ngay. |
| 17-25 | Khẩn cấp | Ngừng mọi hoạt động, xử lý pháp lý & bồi thường triệt để. |

---

## Ví dụ thực tế
Một chuyên gia đào tạo bị tố cáo nội dung khóa học có sai sót về số liệu. 
- **Scan:** Phát hiện bài đăng trong group chuyên môn.
- **Analyze:** Thông tin đúng, ảnh hưởng đến uy tín chuyên môn (14 điểm).
- **Frame:** Đăng bài nhận lỗi, xác định rõ số liệu đúng, tặng lại tài liệu cập nhật cho học viên cũ.
- **Evolve:** Thiết lập quy trình kiểm duyệt nội dung kỹ hơn trước khi xuất bản.

---

## Template/Công cụ
- [ ] [Crisis Response Checklist](../resources/templates/crisis_response_checklist.md)
- [ ] Mẫu kịch bản phản hồi (Frame template)

---
*Nguồn: Sách "Xây 1 Đời Sập 1 Đêm" | Hạ Hồng Việt*
