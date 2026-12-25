# Crashlytics — bổ sung minh chứng non-fatal

Ảnh: [firebase-crashlytics-nonfatal.png](firebase-crashlytics-nonfatal.png), file người kiểm thử đã bổ sung vào repository; giữ nguyên nội dung ảnh.

## Nội dung quan sát

- Trends: 4 non-fatal, 2 người dùng; hai cột ngày 22/12 và 23/12.
- Issue `metadata:operation_failed`: 3 event, 1 người dùng.
- Issue `reminder:operation_failed`: 1 event, 1 người dùng.
- Cả hai issue hiển thị Versions `1.0.0–1.0.0`.
- Dashboard hiển thị crash-free users và sessions 100%.
- Khoảng 19–25/12 được thể hiện ở ảnh tổng quan liền trước; ảnh bổ sung này hiển thị trục ngày và danh sách Issues.

## Kết luận và giới hạn

Đã xác minh Crashlytics nhận non-fatal. Người kiểm thử xác nhận dữ liệu thuộc các bản v1.0.0/v1.0.1; do versionName/versionCode trùng nhau, ảnh không phân biệt được chính xác release nào cho từng event. Không gán các lỗi này cho v1.0.2, không coi là kiểm thử fatal có kiểm soát và không suy ra nguyên nhân gốc từ tên lỗi giản lược.

Không đồng nhất 3 non-fatal metadata ở Crashlytics với 4 event metadata_failed của Analytics. Ảnh `firebase-crashlytics.webp` trước đó chỉ lọc Crashes; giữ làm lịch sử, không dùng để kết luận không có non-fatal.
