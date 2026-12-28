# TPC Design System

Quy tắc thiết kế giao diện TPC Workforce Portal · Phiên bản 1.0 · 01/12/2026

## Màu thương hiệu

| Màu        | HEX       | Vai trò   |
| ---------- | --------- | --------- |
| TPC Orange | `#F45137` | Chủ đạo   |
| Charcoal   | `#3C3C3C` | Thứ cấp   |
| Warm Beige | `#F9EFE8` | Điểm nhấn |

## Thang màu chủ đạo

| Bậc | HEX       |
| --- | --------- |
| 50  | `#FFF1ED` |
| 100 | `#FFD9CE` |
| 200 | `#FFAD98` |
| 300 | `#FF8065` |
| 400 | `#FA684D` |
| 500 | `#F45137` |
| 600 | `#DB4029` |
| 700 | `#C93623` |
| 800 | `#A72B1B` |
| 900 | `#842317` |

## Màu trung tính

| Màu            | HEX       |
| -------------- | --------- |
| White          | `#FFFFFF` |
| Background     | `#F8F9FA` |
| Border         | `#E5E7EB` |
| Muted          | `#9CA3AF` |
| Text Primary   | `#3C3C3C` |
| Text Secondary | `#6B7280` |
| Disabled       | `#D1D5DB` |

## Tông màu lạnh

Dùng nhóm màu phụ cho nền nhẹ và chuỗi dữ liệu. Khi dùng trên biểu đồ, kết hợp màu với nhãn hoặc chú giải.

| Màu           | HEX       | Gợi ý sử dụng                 |
| ------------- | --------- | ----------------------------- |
| Xanh băng     | `#E0F2FE` | Nền nhẹ cho khối nội dung phụ |
| Xanh lam      | `#2563EB` | Chuỗi dữ liệu so sánh         |
| Xanh ngọc     | `#0F766E` | Phân nhóm dữ liệu             |
| Chàm          | `#4338CA` | Chuỗi đối chiếu trong biểu đồ |
| Tím oải hương | `#DDD6FE` | Nền nhấn cho ghi chú          |
| Xám lam       | `#475569` | Chuỗi dữ liệu tham chiếu      |

## Token giao diện sáng và tối

Dùng bề mặt trung tính làm nền. Dành màu cam cho thao tác chính, mục đang chọn, focus và điểm nhấn dữ liệu. Dùng chữ màu tối trên nền TPC Orange để đạt tương phản WCAG AA cho chữ cỡ thường.

| Vai trò               | Sáng      | Tối       |
| --------------------- | --------- | --------- |
| Nền trang             | `#F8F9FA` | `#171717` |
| Bề mặt                | `#FFFFFF` | `#242424` |
| Bề mặt phụ            | `#F3F4F6` | `#2D2D2D` |
| Viền                  | `#E5E7EB` | `#404040` |
| Đường phân cách       | `#EAECF0` | `#383838` |
| Viền điều khiển       | `#858B95` | `#858585` |
| Chữ chính             | `#3C3C3C` | `#F5F5F5` |
| Chữ phụ               | `#6B7280` | `#C4C4C4` |
| Chữ giảm nhấn         | `#6B7280` | `#A3A3A3` |
| Vô hiệu hóa           | `#D1D5DB` | `#525252` |
| Nền nút chính         | `#F45137` | `#F45137` |
| Chữ nút chính         | `#171717` | `#171717` |
| Nền khi rê chuột      | `#DB4029` | `#FF8065` |
| Chữ khi rê chuột      | `#171717` | `#171717` |
| Nền khi nhấn          | `#C93623` | `#C93623` |
| Chữ khi nhấn          | `#FFFFFF` | `#FFFFFF` |
| Chữ thao tác          | `#B83220` | `#FFAD98` |
| Nền mục đang chọn     | `#FFF1ED` | `#40251F` |
| Chữ mục đang chọn     | `#B83220` | `#FFAD98` |
| Nền hàng khi rê chuột | `#FFF8F5` | `#332622` |
| Viền focus            | `#B83220` | `#FFAD98` |

## Màu trạng thái

Luôn hiển thị nhãn tiếng Việt. Dùng màu nguy hiểm cho lỗi và thao tác phá hủy.

| Nhãn           | Điểm nhấn | Sáng (nền / chữ)      | Tối (nền / chữ)       |
| -------------- | --------- | --------------------- | --------------------- |
| Đã duyệt       | `#16A36A` | `#E9F7F0` / `#12633F` | `#173B2B` / `#86EFAC` |
| Chờ xử lý      | `#E9A23B` | `#FFF6E5` / `#854D0E` | `#422F16` / `#FCD34D` |
| Từ chối        | `#E5484D` | `#FDEDEE` / `#A61B29` | `#482126` / `#FCA5A5` |
| Đang thực hiện | `#3985D6` | `#EDF5FE` / `#1D5B99` | `#1C344D` / `#93C5FD` |
| Nháp           | `#9CA3AF` | `#F3F4F6` / `#4B5563` | `#333333` / `#D1D5DB` |

## Kiểu chữ và kích thước

- **Kiểu chữ**. Inter. Tiêu đề trang 24–28 px, tiêu đề mục 16–20 px, cả hai dùng độ đậm 600. Nội dung và điều khiển 14 px, chú thích 12 px.
- **Khoảng cách**. Lưới 4 px với các bước 4, 8, 12, 16, 20, 24 và 32 px.
- **Bo góc**. Điều khiển 8 px, thẻ 12 px, hộp thoại nhỏ 16 px. Dùng viền mảnh và bóng nhẹ.

## Thành phần và bố cục

- **Thao tác**. Nút chính màu cam, nút phụ trung tính, thao tác cấp ba dạng chữ. Thể hiện rõ trạng thái rê chuột, nhấn, focus, vô hiệu hóa và đang tải.
- **Biểu mẫu**. Giữ nhãn luôn hiển thị. Dấu bắt buộc khớp với xác thực. Đặt lỗi cạnh trường liên quan.
- **Trang danh sách**. Breadcrumb, thanh công cụ ba vùng, tổng số và phân trang, rồi đến bảng có thể cuộn ngang. Bộ lọc nâng cao mở trong popover.
- **Chi tiết và chỉnh sửa**. Dùng drawer bên phải cho chi tiết và dialog cho biểu mẫu ngắn. Có tiêu đề, nút đóng và quản lý focus.
- **Responsive**. Giữ các thao tác cần thiết ở mọi kích thước. Mốc kiểm tra đề xuất là 1440, 768 và 390 px.
- **Biểu đồ**. Dùng dải cam cho mức độ của một chỉ số. Với nhiều nhóm, giữ màu nhất quán giữa các biểu đồ và bổ sung nhãn, đơn vị hoặc chú giải.

## Kiểm tra trước khi bàn giao

- [ ] Kiểm tra tương phản WCAG AA, tối thiểu 4,5:1 cho chữ thường và 3:1 cho chữ lớn hoặc điều khiển áp dụng.
- [ ] Kiểm tra điều hướng bằng bàn phím, focus hiển thị, nhãn truy cập, giao diện sáng và tối.
- [ ] Kiểm tra trạng thái đang tải, trống, lỗi, vô hiệu hóa và thành công khi có trong luồng.
- [ ] Dùng token ngữ nghĩa với PrimeNG Aura. Giữ thuật ngữ và dữ liệu nhất quán giữa các màn hình, đồng thời ghi nhãn dữ liệu mẫu.
