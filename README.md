# Nhắc Lịch Làm Việc (v8 – Tối giản • Bảo mật PIN • Đồng bộ 2 chiều • Offline PWA)

## Các nâng cấp cốt lõi ở bản v8
- **Khóa PIN bảo mật (`MA_PIN_BAO_MAT`):** Không lưu mã PIN trong `index.html`; chỉ đặt trong `Code.gs` trên Google Apps Script. Khi mở trên thiết bị mới, chỉ cần nhập PIN 1 lần.
- **Đồng bộ 2 chiều toàn diện (`sync_two_way`) + `LockService`:** Tự đẩy cả công việc không có email & danh sách vừa nhập từ Excel lên Google Sheets, chống ghi đè đồng thời và hỗ trợ xóa đồng bộ khi offline.
- **Chạy Offline hoàn chỉnh (`sw.js`):** Mở được trực tiếp từ màn hình chính điện thoại kể cả khi mất mạng; lưu bền bỉ nút Hoãn 10p (Snooze) qua `localStorage`.
- **Kiểm soát hạn mức Gmail & Chuông Calendar:** Hiển thị số lượt Gmail còn lại trong ngày, tự cập nhật Calendar khi đổi giờ và tự lên lịch Calendar cho kỳ lặp tiếp theo.

## Cách đưa lên GitHub Pages (3 bước)
1. Mở `Cong_Cu_Dong_Goi_Nhac_Lich_v8.html` trên máy tính → đặt mã PIN của bạn → Copy mã `Code.gs` dán vào **script.google.com** → chạy `caiDatNhacTuDongMoiNgay` 1 lần → **Triển khai Web App (Tôi / Bất kỳ ai)**.
2. Dán link `.../exec` vào Công cụ đóng gói → bấm **Kiểm tra** → bấm **📦 Đóng gói trọn bộ ZIP** (gồm `index.html`, `manifest.json`, `sw.js`).
3. Giải nén và tải 3 file đó lên kho GitHub Pages → bật **Settings → Pages → `main` / `/ (root)`**.
