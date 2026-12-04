# Meme Sea Value & Trade Calculator

Ứng dụng web tra cứu giá trị giao dịch (**Value List**), tính toán trao đổi (**Trade Calculator W/F/L**) và quy đổi tiền tệ cho tựa game **Meme Sea**. Toàn bộ giao diện được xây dựng dưới dạng một file HTML/CSS/JS độc lập, dễ chạy và dễ tùy chỉnh.

## ✨ Tính năng chính

- **Bảng giá đầy đủ 4 danh mục:** Hỗ trợ tra cứu **Trái (Fruits/Powers)**, **Phụ Kiện (Accessories)**, **Vật Phẩm (Items)** và **Vũ Khí (Weapons)**.
- **Tìm kiếm, lọc và sắp xếp nhanh:** Lọc theo từng danh mục, tìm kiếm theo tên món đồ và sắp xếp theo **Gems**, **Demand** hoặc **Tên (A–Z)**.
- **Máy tính Trade (W/F/L):** Thêm tối đa 6 vật phẩm ở mỗi bên (*Bạn đưa* và *Bạn nhận*), tự động cộng tổng Gems, quy đổi Tiền ($) và đánh giá mức độ lời/lỗ của kèo giao dịch.
- **Công cụ Quy đổi & Copy nhanh:** Quy đổi qua lại giữa **Gems ↔ Tiền ($)** theo tỷ lệ quy đổi mặc định của cộng đồng (`1 Gem = $100`) và sao chép nhanh danh sách giá theo từng nhóm hoặc toàn bộ dữ liệu.
- **Chạy độc lập (Zero External Dependencies):** Sử dụng thuần HTML, CSS và JavaScript nội bộ cùng inline SVG, không phụ thuộc vào thư viện CDN bên ngoài.

## 📁 Cấu trúc dự án

```text
.
├── index.html    # Toàn bộ giao diện, dữ liệu bảng giá và logic xử lý
└── README.md     # Tài liệu hướng dẫn sử dụng và thông tin dự án
```

## 🚀 Cách sử dụng

1. Tải hoặc clone dự án về máy.
2. Mở trực tiếp file `index.html` bằng bất kỳ trình duyệt web hiện đại nào (Chrome, Edge, Firefox, Safari...).
3. Chọn tab mong muốn trên thanh điều hướng:
   - **Bảng Giá:** Xem giá trị Gems, Tiền ($) ước tính, chỉ số Demand và bấm **Copy** từng mục.
   - **Tính Trade:** Chọn vật phẩm hai bên để kiểm tra chênh lệch giá trị và kết quả kèo.
   - **Quy Đổi:** Tính nhanh giữa Gems và Tiền ($) hoặc xuất/copy text bảng giá.

## 💡 Lưu ý về tỷ lệ quy đổi & giá giao dịch

- Tỷ lệ quy đổi mặc định sử dụng trong ứng dụng là **`1 Gem = $100`** theo mặt bằng chung của cộng đồng.
- Giá trị giao dịch thực tế trong game có thể biến động tùy theo **Demand**, độ hiếm, sự kiện cập nhật và thỏa thuận trực tiếp giữa người chơi (đặc biệt với các Trái/Vật phẩm/Vũ khí hiếm có nhu cầu cao).

## 🛠️ Cập nhật dữ liệu

Mở file `index.html` và tìm đến mảng dữ liệu chứa các mục (`name`, `category`, `gems`, `demand`, `money` / ghi chú giá thực tế) để chỉnh sửa hoặc bổ sung vật phẩm mới khi game có bản cập nhật.
