# Privacy policies cho các game

Repo chứa các trang HTML tĩnh dành cho link Privacy Policy trong Google Play Console và trong từng game.

| Game | Trang trong repo | URL GitHub Pages sau khi xuất bản |
| --- | --- | --- |
| Dreadfold | [docs/dreadfold/index.html](docs/dreadfold/index.html) | https://2landhnal.github.io/privacy-policy/dreadfold/ |

## Xuất bản trên GitHub Pages

1. Trong repo GitHub, mở **Settings → Pages**. Chọn **Deploy from a branch**, nhánh **main**, thư mục **/docs**, rồi bấm **Save**.
2. Khi Pages báo đã deploy, mở URL của Dreadfold ở trên trong cửa sổ ẩn danh. Kiểm tra trang tải qua HTTPS mà không yêu cầu đăng nhập.
3. Dán URL của Dreadfold vào mục **Privacy policy** trong Play Console và gắn cùng URL trong game, ví dụ ở **Settings → Privacy Policy**.

[Xem hướng dẫn cấu hình GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Thêm game

1. Tạo `docs/<game-slug>/index.html` theo bố cục của Dreadfold. Giữ liên kết `../style.css` để dùng CSS chung.
2. Cập nhật nội dung theo SDK, cách xử lý dữ liệu và email liên hệ của game mới. Thêm link trong `docs/index.html`.
3. Sau khi deploy, dùng URL `https://2landhnal.github.io/privacy-policy/<game-slug>/` cho game mới.

## Đối chiếu trước khi nộp Dreadfold

So sánh policy và mục Data safety với bản Android thực tế. Xác nhận cấu hình AdMob, consent và mediation, sự kiện và thời hạn lưu của Firebase Analytics, dữ liệu bổ sung trong Crashlytics, cách xử lý giao dịch và thời hạn lưu dữ liệu hỗ trợ. Cập nhật chính sách nếu game có thêm tài khoản, lưu đám mây, dịch vụ hoặc dữ liệu khác. Nếu Google Play khai báo game nhắm tới trẻ em, kiểm tra thêm yêu cầu Families.

[Chính sách User Data của Google Play](https://support.google.com/googleplay/android-developer/answer/10144311) · [Hướng dẫn Data safety](https://support.google.com/googleplay/android-developer/answer/10787469) · [Dữ liệu AdMob](https://developers.google.com/admob/android/privacy/play-data-disclosure) · [Dữ liệu Firebase](https://firebase.google.com/support/privacy/)

## Xem local

Chạy `python3 -m http.server 8000 --directory docs` rồi mở `http://localhost:8000/dreadfold/`.
