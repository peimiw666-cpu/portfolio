# Digital Portfolio VNU1001 – Christmas Edition

## Cấu trúc
    index.html          khung trang
    css/style.css       giao diện (đổi màu ở :root)
    js/content.js       nội dung mặc định
    js/app.js           chức năng
    js/published.js     dữ liệu công khai (tạo bằng nút Xuất bản)
    images/  documents/ ảnh, PDF tải thủ công

12 trang: Trang chủ, Giới thiệu, Hành trình, Bài 1–6, Thư viện, Tổng kết, Lời kết.

## Chạy
Giải nén rồi mở index.html, hoặc chạy `python -m http.server` và vào http://localhost:8000.

## Sửa nội dung
1. Bấm **Edit mode**, nhấn vào chữ có viền đứt để sửa. Thêm/xóa dòng, hàng, liên kết, ô tệp, dự án bằng các nút hiện ra.
2. Đổi trạng thái hoàn thành ở đầu mỗi trang bài tập (thanh tiến trình và cây thông đổi theo).
3. Bấm **Lưu**. **Xem trước** tắt chế độ sửa để bạn xem như người đọc.

## Ảnh, video, PDF
- Trong Edit mode bấm chọn tệp ở ô minh chứng (tối đa 10 MB, lưu vào IndexedDB).
- Hoặc chép tệp vào images/, documents/ rồi bấm "Nhập đường dẫn".
- Video lớn: đưa lên YouTube/Drive và thêm liên kết.

## Cập nhật bản công khai (quan trọng)
Nút Lưu chỉ lưu trên trình duyệt của bạn, người khác không thấy.
1. Bấm **Xuất bản** để tải published.js.
2. Chép đè vào js/published.js rồi commit lên GitHub.
Nếu tệp published.js quá lớn (nhiều ảnh), hãy dùng cách "Nhập đường dẫn".

## Sao lưu
**Xuất dữ liệu** tạo tệp JSON gồm chữ và tệp; **Nhập dữ liệu** để khôi phục.
**Bỏ bản nháp** xóa dữ liệu trên trình duyệt (hãy xuất sao lưu trước).

## Đưa lên GitHub Pages
1. Tạo repository Public, ví dụ digitalportfolio-MSSV.
2. Add file → Upload files: kéo toàn bộ nội dung thư mục (index.html nằm ngoài cùng), Commit.
3. Settings → Pages → Deploy from a branch → main / (root) → Save.
4. Sau ít phút: https://TEN-TAI-KHOAN.github.io/digitalportfolio-MSSV/

Lưu ý: Edit mode không phải trang quản trị. Người xem có thể sửa trên máy họ nhưng không đổi được website của bạn. Đừng đưa thông tin nhạy cảm lên.
