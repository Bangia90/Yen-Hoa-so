# YÊN HÒA SỐ – PWA 1.0

Bản thử nghiệm, chưa phải ứng dụng được UBND phường phê duyệt. Không thu thập dữ liệu cá nhân, không có tài khoản người dùng, cơ sở dữ liệu máy chủ hoặc trang quản trị trực tuyến. Chỉ đăng nội dung được phép công khai.

## 1. Đưa lên GitHub Pages
1. Giải nén ZIP. Tạo repository công khai tên `yen-hoa-so` trên https://github.com/new.
2. Upload tất cả các tệp nằm trong ZIP vào **thư mục gốc** của repository (không upload nguyên ZIP). Commit changes.
3. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save.
4. Khi GitHub báo triển khai thành công, mở `https://TEN-TAI-KHOAN.github.io/yen-hoa-so/`. HTTPS là điều kiện cần để service worker hoạt động (trừ localhost).
5. Android: mở Chrome, menu → Cài đặt ứng dụng/Thêm vào màn hình chính. iPhone: mở Safari, Chia sẻ → Thêm vào màn hình chính, bật Mở dưới dạng ứng dụng web nếu có.

## 2. Chỉnh sửa nội dung
- `data.js`: nội dung tin, học liệu, văn bản, địa điểm, liên hệ, các link chính thức. Sửa các chuỗi trong dấu nháy, thêm phần tử cùng cấu trúc. Các bài tin hiện được chọn lọc thủ công, không tự đồng bộ.
- `style.css`: bố cục và màu sắc. `app.js`: chức năng và điều hướng. `index.html`: khung ứng dụng.
- `icon-192.png`, `icon-512.png`: biểu tượng tạm thiết kế riêng, không phải biểu trưng chính thức.
- `manifest.webmanifest`, `sw.js`: cấu hình cài đặt và bộ nhớ đệm. Khi phát hành bản mới, đổi tên CACHE trong `sw.js` (ví dụ `yen-hoa-so-v1.0.1`).

### Thêm điểm trên bản đồ
Trong `data.js`, thêm vào mảng `support`, `heritage` hoặc `shopping`:
```js
{name:'Tên điểm đã xác minh',address:'Địa chỉ đã xác minh, Hà Nội',description:'Thông tin đã được duyệt',source:'https://...'}
```
Có thể bổ sung `query` (từ khóa địa điểm chính xác) và `placeId` (Google Place ID đã xác minh). Mặc định mỗi điểm có bản đồ tìm kiếm theo tên/địa chỉ, mở Google Maps và chỉ đường; không tự đặt tọa độ. Bản đồ nhúng có thể phụ thuộc Google, kết nối mạng và trình duyệt, nên luôn có liên kết mở ngoài.

### Bản đồ tổng hợp nhiều ghim (Google My Maps)
1. Truy cập https://www.google.com/mymaps, tạo 3 bản đồ hoặc 3 bản đồ chuyên đề riêng: điểm hỗ trợ số, di tích, mua sắm.
2. Thêm các ghim từ danh sách tọa độ đã kiểm tra, chọn chế độ chia sẻ công khai phù hợp.
3. Chọn Nhúng vào trang web, lấy URL trong thuộc tính `src` của iframe, dạng `https://www.google.com/maps/d/embed?mid=...`.
4. Dán URL vào `maps.support`, `maps.heritage` hoặc `maps.shopping` trong `data.js`. App tự chuyển sang bản đồ tổng hợp; danh sách và nút chỉ đường vẫn hoạt động. Khi có bản đồ tổng hợp, nút chọn điểm không đổi ghim trong iframe My Maps; người dùng chọn trực tiếp trên bản đồ hoặc dùng nút chỉ đường.
5. Không đưa vị trí nhạy cảm hoặc dữ liệu cá nhân lên bản đồ công khai. Chỉ công bố điểm đã được cơ quan xác nhận. Bản mẫu chỉ có một số điểm khởi tạo, chưa phải danh sách đầy đủ.

### Học liệu và văn bản
Thêm phần tử mới trong `learning` với `id` duy nhất (chữ không dấu và gạch ngang), `title`, `tag`, `text`, `steps` (mảng chuỗi), `url` nếu có nguồn và `file` nếu có liên kết HTTPS trực tiếp tới tài liệu PDF. Chỉ chia sẻ tài liệu được phép công khai. Mảng `policy` và `business` dùng `title`, `text`, `url`. Bản mẫu không tự kết luận điều kiện hưởng chính sách.

## 3. Kiểm tra trước khi công khai
- Kiểm tra bản đồ từng địa điểm, vị trí thực tế, số điện thoại và các URL; bổ sung danh sách các điểm hỗ trợ số cộng đồng, các di tích và cơ sở mua sắm đã được xác minh.
- Kiểm tra nội dung học liệu, thông tin pháp lý, bản quyền và thẩm quyền công bố; không dùng danh nghĩa chính thức nếu chưa được chấp thuận.
- Kiểm thử trên Android, iPhone, máy tính; mở thử bản đồ và dịch vụ công. Bản đồ và liên kết ngoài yêu cầu Internet. Dữ liệu nội bộ, định danh, hồ sơ dịch vụ công không được lưu trong mã nguồn.
- Không có tự động cập nhật tin, thông báo đẩy, nhận hồ sơ hoặc hệ thống đăng nhập trong phiên bản này. App dẫn sang hệ thống chính thức thay vì xử lý hồ sơ.

## 4. Nguồn
Các URL nguồn được ghi ngay trong `data.js` và hiển thị ở các chuyên mục có liên kết. Địa chỉ, điện thoại, email UBND phường lấy từ https://yenhoa.hanoi.gov.vn/tong-quan-ve-phuong-yen-hoa. Cổng dịch vụ công: https://dichvucong.gov.vn/. Học liệu ngắn là nội dung tham khảo tự biên soạn, cần thẩm định trước khi sử dụng chính thức.
