# HTGV Hosting

Thư mục `public` chứa bản phát hành tĩnh khôi phục từ site `htgvvt`, phiên bản `78c7056d4e1bae2c`. Tệp `app.js` đã được đóng gói và rút gọn. Repo chưa có mã React gốc hoặc mã máy chủ.

Sau khi đăng nhập Firebase CLI, chạy từ thư mục gốc của repo.

```sh
node --check public/app.js
firebase deploy --only hosting --project htgvvt-core
```

Cấu hình chỉ triển khai lên https://htgvvt.web.app. Site phụ `htgvvt-core` quản lý chuyển hướng riêng.
