# iMuse AI v1.1.2 Unlimited — Android APK (GitHub Actions)

Dự án Android hoàn chỉnh cho **iMuse AI v1.1.2 Unlimited**, biên dịch tự động thành file `.apk` trên GitHub Actions (hỗ trợ Android 7.0+ / Android 8–12+).

## Tính năng tích hợp trong APK
- **Giao diện iMuse AI đầy đủ & tối ưu điện thoại:** Tạo video hàng loạt (không giới hạn lượt/ngày `∞`), Shopee AFF 3 cảnh × 10s, Trợ lý kịch bản, Clone Video, Lồng tiếng, Workflow kéo thả cảm ứng, Thư viện và Quản lý tài khoản.
- **Trình duyệt Muse AI tích hợp (`MuseWebActivity`):** Bấm nút **🌐 Muse AI** hoặc **Mở Muse** để đăng nhập trực tiếp `muse.ai` ngay trong app, tự lưu cookie đăng nhập và hỗ trợ chọn ảnh từ thư viện máy.
- **Liên kết nhanh Windscribe VPN:** Bấm nút **Windscribe** để mở thẳng ứng dụng Windscribe VPN trên điện thoại và kiểm tra IP thực tế.
- **Lưu dữ liệu cục bộ:** Tự động lưu tài khoản, khoá Gemini, nhân vật và thư viện trên máy.

## Cách tạo file `.apk` tự động trên GitHub
1. Tạo repository mới trên GitHub.
2. Giải nén file ZIP này và tải toàn bộ nội dung bên trong thư mục `iMuse-AI-APK/` lên nhánh **`main`** (đảm bảo thư mục `.github/workflows/build-android-apk.yml` nằm đúng gốc repo).
3. Vào tab **Actions** trên GitHub → chọn workflow **Build iMuse AI Android APK** (tự động chạy khi push hoặc bấm **Run workflow**).
4. Chờ khoảng 2–3 phút build xong, bấm vào lượt chạy thành công và tải **`iMuse-AI-v1.1.2-Unlimited-APK`** ở mục **Artifacts**, giải nén và cài trực tiếp lên điện thoại Android.
