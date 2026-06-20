# World Cup Pulse 2026

Dashboard tỷ số và dự đoán World Cup 2026 bằng HTML/CSS/JavaScript thuần.

## Chạy dự án

Mở PowerShell tại thư mục này và chạy:

```powershell
python -m http.server 8080
```

Sau đó mở `http://localhost:8080`.

## Realtime và dự đoán

- Dữ liệu trận đấu dùng cửa sổ tự trượt 3 ngày trước + 7 ngày tới và tự làm mới mỗi 30 giây, nên qua ngày mới không cần sửa code.
- Trận kết thúc hiển thị đồng thời dự đoán đã lưu và kết quả chung cuộc để đối chiếu. Trận cũ chưa từng được dự đoán sẽ hiện dấu `—`, tránh giả mạo dự đoán hồi tố.
- Khi nguồn ngoài lỗi, giao diện tự chuyển sang dữ liệu dự phòng và hiện nhãn rõ ràng.
- Xác suất dùng mô hình Elo đơn giản, điều chỉnh thêm tỷ số và thời gian khi trận đang diễn ra.
- Dự đoán cả tỷ số và expected goals (xG mô phỏng).
- Dự đoán trước trận được lưu bằng `localStorage`. Khi có kết quả thật, sai số tự hiệu chỉnh hệ số sức mạnh đội cho những lần sau trên cùng trình duyệt.
- Mô hình ensemble kết hợp Elo, phong độ 5 trận, hiệu số, lịch sử đối đầu, trạng thái trực tiếp và bộ nhớ sai số. Lịch sử đội được cache 6 giờ.
- Dự đoán chỉ mang tính tham khảo, không bảo đảm kết quả và không phải lời khuyên cá cược.

Để triển khai production ổn định, nên đặt API qua backend/proxy có cache và thay bảng Elo tĩnh bằng dữ liệu xếp hạng/phong độ cập nhật định kỳ.
