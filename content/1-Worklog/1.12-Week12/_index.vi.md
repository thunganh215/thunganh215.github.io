---
title: "Nhật ký công việc tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

# Nhật ký công việc tuần 12 - Kiểm chứng demo nhận diện bệnh lá

**Dự án:** Nhận diện bệnh lá cà chua trên AWS  
**Thời gian:** 30/11–04/12/2026

### Mục tiêu tuần:
- Xác nhận demo phân loại lá cà chua đang dùng đúng model artifact và phiên bản container đã ghi nhận.
- Rà soát luồng từ trình duyệt tới API và các ghi chú cần thiết để tái hiện deployment trên một máy EC2.
- Đồng bộ bằng chứng dự án, bảng chi phí và hướng dẫn workshop trước khi đánh giá cuối.

### Công việc đã thực hiện:
| Ngày | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --- | --- | --- | --- |
| 2 | Đối chiếu bản phát hành trên EC2 với digest của image API, frontend và mã băm checkpoint cùng class map để xác nhận chúng thuộc cùng một phiên bản. | 30/11/2026 | 30/11/2026 | https://cloudjourney.awsstudygroup.com/ |
| 3 | Rà soát các bước kiểm tra `/health` và `/predict` với model thật, sau đó xem lại luồng tải ảnh và tạo giải thích Grad-CAM++ trên giao diện web. | 01/12/2026 | 01/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 4 | Xem log container, metrics bộ nhớ và đĩa, CORS origin cùng hướng dẫn khởi động lại EC2; ghi rõ phạm vi của demo HTTP hiện tại. | 02/12/2026 | 02/12/2026 | https://cloudjourney.awsstudygroup.com/3-operate/ |
| 5 | Chỉnh phần kiến trúc và triển khai cho khớp cấu hình một host, hai container; sắp xếp ảnh thể hiện giao diện đang chạy và phản hồi suy luận. | 03/12/2026 | 03/12/2026 | https://cloudjourney.awsstudygroup.com/ |
| 6 | So khớp chi phí giữa overview và proposal, rồi chuẩn bị kịch bản demo ngắn về giới hạn model, phát hành thủ công và khôi phục. | 04/12/2026 | 04/12/2026 | https://cloudjourney.awsstudygroup.com/ |

### Kết quả đạt được:
- Hệ thống hóa thông tin phát hành của demo EC2 qua digest container, checkpoint MobileNetV3 và class map.
- Làm rõ trong tài liệu mối liên hệ giữa thao tác gửi ảnh trên giao diện với các endpoint dự đoán và giải thích của backend.
- Ghi rõ vai trò của CloudWatch Logs và metrics máy chủ, đồng thời nêu giới hạn của deployment HTTP một host.
- Cập nhật bằng chứng và mô tả chi phí để proposal, overview và workshop thống nhất cùng một phạm vi dự án.
