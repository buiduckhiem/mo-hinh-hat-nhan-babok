# Mô hình Hạt nhân BABOK v3

Trang web tương tác minh họa mối liên hệ giữa 6 khái niệm cốt lõi BACCM và 6 Nhóm Kiến thức của BABOK® Guide v3.

Toàn bộ nằm trong **một tệp duy nhất: `index.html`**, có thanh chuyển giữa ba phiên bản:

- **2D (chi tiết):** sơ đồ phẳng hai vòng kèm luồng Input – Output
- **3D:** quả cầu tương tác (Three.js)
- **3D (VIP):** quả cầu tương tác 3D kèm thư viện tra cứu trọn bộ 50 kỹ thuật (10.1 – 10.50)

Có thể mở thẳng liên kết dạng `#2d`, `#3d` hoặc `#3dvip` để vào đúng phiên bản (ví dụ `.../mo-hinh-hat-nhan-babok/#3dvip`).

Nút **☀ Sáng / ☾ Tối** ở góc phải thanh trên cùng chuyển chế độ sáng/tối cho cả 3 mục (mặc định là tối, lựa chọn được nhớ lại lần sau); riêng khung quả cầu 3D vẫn giữ nền tối để các hạt neon nhìn rõ.

Các nút bấm làm theo phong cách Apple: nút tròn bầu (pill), viền mảnh, không còn phát sáng chói, trạng thái đang chọn chỉ tô màu nhạt; chữ trong tab "3D (VIP)" ở chế độ sáng dùng vàng đậm để vẫn đọc rõ.

Đây là trang web tĩnh, không cần cài đặt hay build. Cần kết nối Internet để tải phông chữ, Three.js và Lucide từ CDN.

## Đưa lên GitHub Pages

1. Tạo repository mới trên GitHub (ví dụ `mo-hinh-hat-nhan-babok`).
2. Đưa các tệp trong thư mục này lên nhánh `main` (nhớ cả tệp `.nojekyll`).
3. Vào **Settings → Pages**, chọn **Deploy from a branch**, nhánh `main`, thư mục `/ (root)`, rồi **Save**.
4. Sau ít phút, trang sẽ có địa chỉ `https://<tên-người-dùng>.github.io/mo-hinh-hat-nhan-babok/`.

Nguồn ý tưởng: buiduckhiem.vn@gmail.com
