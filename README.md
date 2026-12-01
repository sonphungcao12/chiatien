# Chia tiền — Android APK Project

Dự án Android hoàn chỉnh đóng gói ứng dụng **Chia tiền (VietQR)** vào Android WebView, kèm cầu nối native (`AndroidBridge`) để tải và chia sẻ thẳng ảnh QR 1 trang lên **Zalo**.

## Cách 1: Tạo file `.apk` miễn phí trên Cloud (không cần cài Android Studio)
1. Tạo 1 repository mới trên GitHub (Private hoặc Public).
2. Giải nén file zip này và upload toàn bộ thư mục lên repository đó.
3. Vào tab **Actions** → chọn workflow **Build Chia Tien Android APK** → bấm **Run workflow** (hoặc tự chạy ngay khi push).
4. Chờ ~90 giây → tải artifact **ChiaTien-Android-APK** (`app-debug.apk`) về điện thoại Android và cài đặt.

## Cách 2: Build trên máy tính bằng Android Studio
1. Mở thư mục này bằng **Android Studio**.
2. Chọn menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Lấy file cài đặt tại `app/build/outputs/apk/debug/app-debug.apk` và chép sang điện thoại Android.
