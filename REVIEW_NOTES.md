# Các nội dung cần chốt trước khi nộp

- Nhóm **5 người** theo xác nhận mới nhất. Nguyễn Vũ Mai Anh: **2310133**. Không loại thành viên khỏi bản Word.
- Đã bổ sung v1.0.2: commit **61d4fc3**, EAS **3b326165**, log/checksum và xác nhận Samsung retest N1–N5/A2/A5/A1/B2. Các mục không có ảnh chỉ dựa trên xác nhận người test, không giả làm bằng chứng ảnh.
- 236 test app/55 test API là log 25/12 của các commit ghi trong báo cáo, không phải tự nhận là kết quả v1.0.2.
- Phạm vi F08: chờ nhóm xác nhận. Các mô tả ảnh/file và schema/sơ đồ kế thừa Word chưa phải kết luận triển khai.
- Samsung Android 13: giữ kết quả người kiểm thử xác nhận; không dùng ảnh Xiaomi làm ảnh Samsung. Model cụ thể còn thiếu.
- A2/A5/N1 đã được người kiểm thử xác nhận PASS trên v1.0.2. A8/A9 chưa tự suy thành PASS.
- I-09 đã có ảnh ngày 25/12 xác nhận **8 dimensions + 3 metrics**, không phải 11 dimensions như bản Word. Đã xác minh cấu hình; chưa có dữ liệu tổng hợp mới sau đăng ký, không hồi tố số liệu cũ.
- Đã bỏ khẳng định thông báo bảo đảm khi vuốt tắt/force-stop; retest chỉ chứng minh các trạng thái và độ chính xác theo phút đã quan sát.
- AI: giữ các mức L3 đã khai trong repository, không hạ xuống L2 như một số dòng Word. Core/UI và người phụ trách phân tích cần xác nhận; bản soạn LaTeX lần này có khai báo AI riêng.
- Chương 3 vẫn cần ảnh UI thật; không tự tạo ảnh app để thay bằng chứng. Đã giữ bốn sơ đồ Word, thêm ảnh reminder/DebugView/Analytics/Crashlytics.
- Không nhúng ảnh màn hình khóa có hình nền vào PDF; chỉ dẫn chỉ mục bằng chứng theo yêu cầu giữ nguyên ảnh hiện tại.
- Điền poster A0, Figma, Behance, kênh phản hồi; kiểm link công khai và các Issue còn thiếu.

Nguồn: `report.docx` ngày 25/12/2026, benchmark Assignment 3, các tài liệu `D:/SaveCue/evaluation`, `docs/decisions.md`, `AI_ASSISTANCE.md` và xác nhận trong cuộc trao đổi. Không chỉnh sửa file Word nguồn.

## Cập nhật I-11: ảnh non-fatal bổ sung

Crashlytics đã nhận **4 lượt non-fatal từ 2 người dùng** trong khoảng 19–25/12: `metadata:operation_failed` có **3 lượt / 1 người dùng**, `reminder:operation_failed` có **1 lượt / 1 người dùng**. Cột Versions của cả hai nhóm hiển thị `1.0.0–1.0.0`; theo xác nhận người kiểm thử, dữ liệu thuộc các bản v1.0.0/v1.0.1 dùng chung versionName/versionCode, không phải minh chứng kiểm thử v1.0.2.

Đã xác minh đường truyền nhận non-fatal thực tế trên Firebase. Chưa xác minh fatal có kiểm soát hoặc kiểm thử chủ động trên v1.0.2; chưa suy ra nguyên nhân gốc, lỗi xảy ra tự nhiên hay lỗi tạo để test chỉ từ tên đã giản lược. Crash-free users/sessions 100% không đồng nghĩa không có non-fatal. Đã cập nhật chương 5, M7 chương 6 và chỉ mục bằng chứng. I-09 đã có ảnh sau đăng ký: 8 dimensions + 3 metrics; chờ báo cáo dữ liệu mới.
