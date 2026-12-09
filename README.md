# YÊN HÒA SỐ – PWA 2.0 (bản thử nghiệm)

Giữ nguyên giao diện, 9 chuyên mục, địa chỉ ứng dụng và biểu tượng bản 1.0. Thêm đồng bộ nguồn công khai Google Sheets, cấu hình My Maps qua bảng dữ liệu, tìm kiếm nội dung, nút cập nhật, trạng thái đồng bộ và trang trợ giúp cấu hình. Không phải ứng dụng chính thức của UBND phường khi chưa được phê duyệt.

## A. Nâng cấp repository hiện tại
1. Giải nén ZIP và chọn toàn bộ tệp bên trong (không tải nguyên ZIP, không tạo thư mục con).
2. Mở https://github.com/bangia90/Yen-Hoa-so/upload/main, kéo các tệp vào trang, Commit changes. Các tệp trùng tên được cập nhật. Không tạo repository mới, không đổi Settings → Pages.
3. Kiểm tra Actions → pages build and deployment; khi thành công mở https://bangia90.github.io/Yen-Hoa-so/ . Nếu vẫn thấy bản 1.0, tải lại trang, trên điện thoại đóng và mở app. Kiểm tra dòng trạng thái đồng bộ và phiên bản 2.0 ở cuối trang.
4. Nếu cần quay về bản cũ, khôi phục commit trước đó trên GitHub.

## B. Kết nối Google Sheets (chỉ một lần)
1. Mở https://bangia90.github.io/Yen-Hoa-so/admin.html hoặc liên kết Cấu hình nguồn dữ liệu cuối trang.
2. Tải bảng mẫu `du-lieu-mau.csv`. Mở https://sheets.google.com/ tạo bảng tính trống, đặt tên Yên Hòa Số – Nội dung công khai.
3. Tệp (File) → Nhập (Import) → Tải lên (Upload) → chọn CSV. Chọn thay thế trang tính, dấu phân cách dấu phẩy hoặc tự động. Bỏ chọn chuyển đổi văn bản thành số, ngày tháng và công thức nếu có. Giữ nguyên dòng tiêu đề, số điện thoại có 0 đầu.
4. Tệp → Chia sẻ → Xuất bản lên web (Publish to web). Chọn đúng tab chứa nội dung, CSV (Comma-separated values), nhấn Xuất bản và bật tự động xuất bản lại khi thay đổi. Link có dạng https://docs.google.com/spreadsheets/d/e/.../pub?gid=0&single=true&output=csv. Nếu cơ quan chặn xuất bản công khai, cần quản trị viên phê duyệt hoặc dùng dữ liệu tĩnh; không đổi quyền trái quy định.
5. Dán link CSV vào admin.html; link chỉnh sửa là tùy chọn, không thay thế link CSV. Bấm Kiểm tra kết nối. Nếu báo thành công, Tải config.js.
6. Chỉ upload file config.js mới vào gốc repository và Commit changes. Sau khi Pages triển khai, app sẽ tải dữ liệu. Người dùng không cần cài lại.
7. Sau đó chỉnh nội dung ngay trên Google Sheets. Ứng dụng tải khi mở, khi trở lại foreground, khi có mạng lại, khi nhấn Cập nhật, và mỗi 5 phút lúc đang mở. Google có thể xuất bản chậm vài phút; không đảm bảo thời gian thực. Khi lỗi mạng/CSV, app dùng bản đồng bộ hợp lệ gần nhất trên thiết bị, hoặc dữ liệu khởi tạo nếu chưa từng đồng bộ. Nếu cần gỡ nội dung khẩn cấp phải lưu ý bộ nhớ ngoại tuyến có thể còn bản cũ. Không đưa thông tin cần thu hồi bí mật lên app.

## C. Cách nhập dữ liệu
Mỗi dòng là một mục; giữ nguyên tên các cột, không nhập nội dung nhạy cảm kể cả status=draft/hidden (CSV công khai toàn bộ). `published` hiển thị, `hidden`/`draft` không hiện trên app nhưng KHÔNG phải bảo mật. Hãy lưu bản nháp nội bộ ở bảng riêng không xuất bản. Không được dùng app làm nơi xử lý hồ sơ hành chính hoặc lưu thông tin cá nhân.

| category | Ý nghĩa | Cột cần điền |
|---|---|---|
| news | Tin tức | id, title, tag, date, text, url |
| learning | Học liệu | id, title, tag, text, steps (các bước ngăn bằng dấu `\|`), url, file (PDF/video công khai nếu có) |
| business | Hỗ trợ hộ kinh doanh, doanh nghiệp | id, title, text, url/file |
| policy | Văn bản – Chính sách | id, title, date, text, url/file |
| support | Điểm hỗ trợ số | id, title (tên), address, text, source; query/placeId nếu đã xác minh |
| heritage | Di tích | như support |
| shopping | Trung tâm thương mại, siêu thị | như support |
| contact | Liên hệ | id=ubnd, title, address, phone, displayPhone, email, source; chỉ 1 dòng published |
| map | Bản đồ tổng hợp | id=support/heritage/shopping, title, url (link nhúng), status=published |

- Cột `status` và `id` bắt buộc; id duy nhất trong từng category, chỉ chữ không dấu/số/gạch ngang/gạch dưới. Mỗi URL nếu điền phải HTTPS. Thêm dòng mới dưới dòng cuối, giữ nguyên thứ tự cột. App hiển thị theo thứ tự trong bảng, 3 tin đầu là tin nổi bật. Kéo tin mới lên đầu nhóm news. Các nhóm nội dung được thay thế hoàn toàn bằng bản CSV hợp lệ; nếu không có dòng published thì nhóm trống. Nếu không có contact published thì giữ thông tin liên hệ mặc định.
- Dữ liệu nguồn từ v1 được giữ làm khởi tạo và trong bảng mẫu. Rà soát lại mọi địa chỉ, điện thoại, nguồn, thời gian, tính pháp lý trước khi công bố chính thức; các học liệu ngắn là nội dung tham khảo chưa thẩm định. Không tự thêm số liệu hay địa điểm mới.
- Dịch vụ công vẫn dẫn tới https://dichvucong.gov.vn/. Tin tức chưa tự lấy từ website phường, chỉ cập nhật theo bảng và có liên kết đến trang chính thức. Chưa tích hợp RSS/API, thông báo đẩy, phân tích lượt truy cập, tài khoản người dân hay tải PDF lên máy chủ. Có thể dán link PDF công khai vào cột file.

## D. Bản đồ nhiều ghim
Tạo 3 bản đồ ở https://www.google.com/mymaps. Thêm địa chỉ/toạ độ đã xác nhận, công khai phù hợp, chọn Nhúng vào trang web, lấy URL src dạng https://www.google.com/maps/d/embed?mid=... . Trong bảng mẫu có 3 dòng category=map, điền URL tương ứng vào cột url và đổi status thành published. Khi không có My Maps, app dùng bản đồ từng địa điểm. Bản đồ và liên kết ngoài cần Internet; không tự gắn ghim ước đoán. Bản đồ nhúng có thể gửi yêu cầu tới Google theo chính sách của Google.

## E. Kiểm tra lỗi
- Nếu CSV không đọc được: kiểm tra đúng link Xuất bản CSV, mở link trong cửa sổ ẩn danh, xem có yêu cầu đăng nhập hay lỗi mạng/CORS không. Đừng bật quyền chỉnh sửa công khai. Kiểm tra tiêu đề cột và lỗi dòng trong admin.html. Nếu môi trường Google không cho phép đọc công khai từ trình duyệt, tiếp tục dùng dữ liệu tĩnh hoặc thiết lập backend được cơ quan phê duyệt.
- Nếu không thấy bản 2.0: kiểm tra Actions, file index.html và sw.js ở thư mục gốc; tải lại app. Service worker mới thay bộ nhớ đệm phiên bản cũ.
- Chỉ người có quyền Google Sheets được sửa bảng, chỉ người có quyền GitHub được cập nhật config.js. admin.html là công cụ cấu hình công khai, không phải trang quản trị bảo mật. Không nhúng token/khóa API vào mã nguồn.

Tài liệu Google: https://support.google.com/docs/answer/183965 ; GitHub: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
