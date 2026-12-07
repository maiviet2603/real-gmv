# Real GMV

Theo dõi lời/lỗ từng đơn hàng và doanh số từng sản phẩm trên TikTok Shop và Shopee.

- Kéo thả file xuất từ sàn (đơn hàng, quyết toán/doanh thu) vào tab **Nhập dữ liệu**.
- Kéo thêm file lưu lượng sản phẩm (Hiệu quả sản phẩm) để có lượt xem, click, thêm giỏ, bỏ giỏ cho bảng Top 10.
- Nhập giá vốn theo SKU (dán hàng loạt `SKU;giá`), quảng cáo theo ngày, chi phí vận hành.
- Lãi mỗi đơn = tiền sàn trả − giá vốn − đóng gói − quảng cáo phân bổ − thuế (đơn chưa đối soát).

## Dữ liệu nằm ở đâu

Toàn bộ dữ liệu lưu trong trình duyệt (localStorage) của máy đang dùng. Không có máy chủ, không gửi dữ liệu đi đâu.
Mỗi trình duyệt / mỗi máy có dữ liệu riêng. Muốn chuyển máy: tab **Nhập dữ liệu → Sao lưu → Tải file sao lưu**, rồi **Mở file sao lưu** ở máy kia.

## Chạy

Chỉ là một file `index.html` tĩnh. Mở trực tiếp, hoặc đặt lên bất kỳ hosting tĩnh nào (Hostinger, GitHub Pages…).
