# Quản Lý Dự Án — Work & Internal

Ứng dụng web quản lý dự án hỗ trợ 2 loại dự án (`Work` và `Internal`) với giao diện **Light / Dark**, chế độ xem **Board** (kéo thả chuyển trạng thái) và **Timeline**, lưu trữ `localStorage` và đồng bộ 2 chiều với **Google Sheets** qua Apps Script.

## Tính năng chính
- **Dự án `Work`**:
  - Quản lý Feature theo 3 trạng thái: `Đang chờ test`, `Test done (chưa release)`, `Cancelled` (kèm lý do).
  - Tạo Task thuộc bất kỳ Feature nào, hỗ trợ Task con (Subtask), ghi chú, start/end date.
  - Kéo thả Feature giữa các cột trạng thái hoặc kéo thả Task giữa các Feature.
  - Xem **Timeline** hiển thị Feature kèm các Task trực thuộc.
- **Dự án `Internal`**:
  - Giao diện tinh gọn chỉ gồm **Task** và **Task con** (không có Feature) trên cả Board và Timeline.
- **Đồng bộ Google Sheets**:
  - Hỗ trợ Pull / Push dữ liệu 2 chiều thông qua Google Apps Script Web App URL.

## Cách sử dụng
Mở trực tiếp file `index.html` trên trình duyệt hoặc bật GitHub Pages cho nhánh `main`.
