---
title: "Nhật ký công việc tuần 13"
date: 2026-12-07
weight: 13
chapter: false
pre: " <b> 1.13. </b> "
---

# Nhật ký công việc tuần 13 - Hoàn tất báo cáo và bàn giao dự án

**Dự án:** Nhận diện bệnh lá cà chua trên AWS  
**Thời gian:** 07–14/12/2026

### Mục tiêu tuần:
- Hoàn thiện báo cáo Plant Disease Detection như bản ghi đúng phạm vi demo đã triển khai, không mở rộng thành thiết kế production chưa thực hiện.
- Kiểm tra điều hướng và cách hiển thị trang, sơ đồ, ảnh sự kiện cùng hai worklog mới.
- Chuẩn bị nội dung bàn giao về workflow model, giới hạn deployment và các bước đánh giá còn thiếu.

### Công việc trong tuần:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | Rà soát các trang dự án và sửa điều hướng hoặc đường dẫn media, gồm mục Worklog tuần 12–13 và ba ảnh sự kiện. | 07/12/2026 | 07/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | Đối chiếu mô tả deployment trong báo cáo với workflow và run guide của repository; giữ nội dung đúng với quy trình phát hành image thủ công và demo EC2 hiện tại. | 08/12/2026 | 08/12/2026 | https://cloudjourney.awsstudygroup.com/3-operate/ |
| 4 | So sánh bản tiếng Anh và tiếng Việt ở phần tổng quan, workshop và chi phí để thống nhất model, runtime, region và ngân sách. | 09/12/2026 | 09/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 5 | Chuẩn bị bài trình bày theo luồng từ tải ảnh lá đến dự đoán và giải thích Grad-CAM++; nêu rõ giới hạn của kết quả trên dữ liệu bên ngoài. | 10/12/2026 | 10/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | Đóng gói báo cáo và bằng chứng dự án để bàn giao, đồng thời ghi lại các việc tiếp theo: đánh giá trên dữ liệu gán nhãn rộng hơn, đo latency lặp lại và rà soát bảo mật production. | 11/12/2026 | 14/12/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được:
- Bổ sung hai worklog gắn với dự án và cập nhật điều hướng để báo cáo có đủ nhật ký của mười ba tuần.
- Rà soát lại phạm vi demo được mô tả: một EC2, hai container Next.js và FastAPI, model artifact lưu riêng và triển khai thủ công.
- Chuẩn bị nội dung bàn giao, phân biệt kết quả đo trên mẫu thử với độ chính xác thực địa và mức sẵn sàng production chưa được xác minh.
- Xác định các bước tiếp theo cụ thể về đánh giá dữ liệu độc lập, đo latency, bảo mật và khả năng sẵn sàng.
