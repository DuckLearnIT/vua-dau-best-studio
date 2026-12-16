# Vua Đầu Best — Multicam Director Studio

Web chỉnh kịch bản & xem đa góc máy (5 camera đã đồng bộ sóng âm kiểu Adobe Premiere + 2.923 câu thoại Whisper), kết nối Google Drive API trực tiếp trên trình duyệt (không cần backend).

## Cách Deploy lên GitHub Pages (30 giây)
1. Tạo repo mới trên GitHub (ví dụ: `vua-dau-best-studio`).
2. Giải nén và upload file `index.html` (và `README.md`) lên nhánh `main` (có thể kéo thả trực tiếp trên web GitHub → **Add file → Upload files**).
3. Vào **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Chờ ~30 giây để lấy link `https://<username>.github.io/vua-dau-best-studio/`.

## Bật xem video trực tiếp từ Google Drive (OAuth2)
1. Mở **Google Cloud Console → APIs & Services → Library**, bật **Google Drive API**.
2. Vào **Credentials → Create Credentials → OAuth client ID (Web application)**.
3. Thêm `https://<username>.github.io` vào mục **Authorized JavaScript origins**.
4. Mở web đã deploy → bấm **Google Drive API** ở góc trên bên phải → dán **OAuth Client ID** → chọn chế độ **Google Drive API Stream** hoặc **Google Drive Embed Preview** → bấm **Đăng nhập**.
