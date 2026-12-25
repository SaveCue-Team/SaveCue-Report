# AI Assistance — SaveCue

> Áp dụng cho cả hai repo: [SaveCue](https://github.com/SaveCue-Team/SaveCue) (tài liệu, backend `/metadata`, đánh giá) và [SaveCue-Android](https://github.com/SaveCue-Team/SaveCue-Android) (ứng dụng).
> Mỗi thành viên tự điền phần việc của mình. Mức AI của từng PR cũng ghi trong mô tả PR.

## 1. Mức hỗ trợ AI

| Mức | Ý nghĩa |
|---|---|
| **L0** | Không dùng AI |
| **L1** | AI để tra cứu, giải thích, gợi ý nhỏ; người viết gần như toàn bộ |
| **L2** | AI viết nháp code/tài liệu; người đọc kỹ, chỉnh sửa, chạy test và chịu trách nhiệm |
| **L3** | AI viết phần lớn; người chủ yếu nêu yêu cầu, kiểm tra kết quả và chạy test |

## 2. Công cụ

| Công cụ | Ai dùng | Dùng cho |
|---|---|---|
| Claude Code (Claude Opus) | QA và đánh giá | Code backend, CI/build, sửa lỗi Android, tài liệu đánh giá, phân tích số liệu |
| ChatGPT | Nhắc nhở và monitoring | Thiết kế MVP, sinh code TypeScript/Jest, hướng dẫn Firebase, Expo/EAS, phân tích số liệu và soạn báo cáo |
| ChatGPT | Android UI | phân tích Figma, xây dựng giao diện Android, phát triển component, xử lý dữ liệu, tạo Mock Data, hỗ trợ sửa lỗi |

## 3. Phần việc dùng AI

### QA và đánh giá (kèm logo, poster)

| Phần việc | Repo / PR | Mức | AI làm gì | Người làm gì |
|---|---|---|---|---|
| Bộ tài liệu đánh giá: test case, test data, kịch bản và form user test, mẫu monitoring/improvements | SaveCue #15 | L2 | Soạn khung và nội dung theo đề A3 | Chọn phạm vi, sửa theo app thật, dùng trong buổi test |
| Script tạo Google Form từ `questionnaire.md` | SaveCue #15 | L3 | Viết Apps Script | Chạy, kiểm tra form |
| Gộp backend `/metadata` vào repo, CI backend | SaveCue #16 | L3 | Viết code, test, workflow | Review, deploy lên Render |
| Sửa rate limit `X-Forwarded-For`, trả 504 khi timeout, thay `cheerio` | SaveCue #18 | L3 | Phát hiện qua test API, viết bản sửa và test | Duyệt, kiểm lại trên server |
| Kết quả test API local/production, kiểm lại bản sửa | SaveCue #19, #20 | L2 | Chạy curl, ghi log và bảng kết quả | Rà kết quả, quyết định mức độ lỗi |
| Hướng dẫn đăng ký custom definitions trên Firebase | SaveCue #21 | L2 | Liệt kê tham số từ code analytics | Chuyển cho người phụ trách Firebase |
| Ẩn log `/health` trên Render | SaveCue #22 | L3 | Viết bản sửa | Kiểm tra log Render sau deploy |
| Cập nhật monitoring, improvements, số đo APK/API | SaveCue #23 | L2 | Đo, viết nháp | Thiết lập UptimeRobot, xác nhận số liệu |
| Tổng hợp user test (SUS, U1–U7, vấn đề) | SaveCue #24 | L2 | Xuất CSV ẩn danh, tính điểm, viết nháp | Tổ chức buổi test, thu form, duyệt nhận định |
| Báo cáo kiểm thử, file này | SaveCue #25 | L2 | Chạy lại test, kiểm bản phát hành, viết nháp | Điền máy test, duyệt |
| EAS Build, CI app, phát hành APK | SaveCue-Android #1, #5, #6 | L3 | Viết `eas.json`, `ci.yml`, `app.config.js`, sửa lint, dọn file mẫu | Đăng nhập EAS, chạy build, tải lên secret |
| Gộp nhánh monitoring (giải quyết conflict) | SaveCue-Android #4 | L3 | Giải quyết conflict, chạy test | Review |
| Giảm dung lượng APK 116 → 41,8 MB | SaveCue-Android #8 | L3 | Phân tích APK, cấu hình build | Cài thử APK |
| Bấm thẻ mở nội dung, dọn Cài đặt | SaveCue-Android #9 | L3 | Viết bản sửa | Test trên máy |
| Icon ứng dụng từ logo | SaveCue-Android #10 | L2 | Script sinh các cỡ icon từ SVG | **Thiết kế logo (L0)**, duyệt icon |
| Nội dung thông báo theo bookmark, quyền exact alarm | SaveCue-Android #11 | L3 | Viết code và test | Đề xuất yêu cầu, test thông báo trên máy |
| Đồng bộ README và proposals | SaveCue-Android #12 | L2 | Viết nháp | Duyệt |
| Cập nhật user test lên 7 người, backlog sửa lỗi 25/12 | SaveCue #26, #28 | L2 | Tính lại SUS, đối chiếu góp ý với code, viết nháp backlog | Thu form, chốt mục sửa ngay và người phụ trách |
| Không trả tiêu đề trang đăng nhập Facebook/Instagram; bỏ số lượt xem và "\| Facebook" khỏi tiêu đề | SaveCue #27, #29, #34 | L3 | Thử API production, viết bản sửa và test | Phát hiện lỗi từ ảnh chụp, kiểm lại trên production |
| Sửa backlog A1–A9 (nút "+", trạng thái đã đọc, thông báo, onboarding, `save_failed`, tên tạm) | SaveCue-Android #14, #15 | L3 | Viết code, test tái hiện lỗi, ghi proposals | Tái hiện lỗi, test trên Samsung Android 13 |
| Gộp B1–B5 với A9 (giải quyết conflict) | SaveCue-Android #16 | L3 | Giải quyết conflict, sửa test | Review, test trên máy |
| Sửa góp ý test máy N1–N5 (lên lịch lại nhắc khi đổi alias, tên tạm "Bookmark Facebook 3", ẩn nút chưa dùng, ô thẻ trên bàn phím) | SaveCue-Android #18 | L3 | Viết code và test | Đưa góp ý, chọn cách đánh số, test trên máy |
| Build và phát hành v1.0.1, v1.0.2; kiểm tĩnh APK | SaveCue-Android releases; SaveCue #30, #31, #36 | L2 | Chạy EAS build, kiểm bundle và chứng chỉ ký, viết nháp kết quả | Tạo GitHub Release, cài và test trên máy, chụp ảnh minh chứng |
| Rà tài liệu monitoring, khai báo AI repo Android | SaveCue #32; SaveCue-Android #17 | L2 | Đối chiếu số liệu với code, viết nháp | Duyệt, chuyển góp ý cho người phụ trách |
| Poster A0 ([PDF](https://drive.google.com/file/d/1jMYD-mBDtI4ppfXp1bddFdgL_cZwuenh/view?usp=sharing)) | — | L2 | Viết nháp nội dung chữ; kiểm tra 3 mã QR quét đúng link | Thiết kế bố cục và đồ họa trên Figma, chỉnh nội dung, chọn hình |

### Android core

| Phần việc | Repo / PR | Mức | AI làm gì | Người làm gì |
|---|---|---|---|---|
| | | | | |

### Android UI

| Phần việc | Repo / PR | Mức | AI làm gì | Người làm gì |
|---|---|---|---|---|
| Phân tích thiết kế Figma | `SaveCue_design/`, Figma | L1 | Phân tích thiết kế, thống kê component, màn hình và các trạng thái cần triển khai. | Cung cấp thiết kế, xác định yêu cầu và quyết định các thay đổi UI/UX. |
| Xây dựng Design System | `src/theme/` | L2 | Đề xuất cấu trúc theme, viết mã nguồn colors, typography, spacing và radius. | Xác định thông số thiết kế, đối chiếu Figma và điều chỉnh theme. |
| Xây dựng Shared Components | `src/components/common/` | L2 | Viết mã nguồn Button, IconButton, TextInput, SearchBar, FilterChip, TagChip, StatusBadge và ConfirmDialog. | Xác định yêu cầu, quy tắc hiển thị và hành vi tương tác của từng component; kiểm thử và yêu cầu điều chỉnh. |
| Xử lý bàn phím và vùng nhập liệu | `src/components/common/KeyboardAwareScreen.tsx` | L2 | Phân tích lỗi bàn phím che input, triển khai cơ chế tự cuộn, xử lý focus và dismiss keyboard. | Xác định hành vi mong muốn, kiểm thử trên Android, phát hiện lỗi và yêu cầu cải tiến. |
| Xây dựng màn hình kiểm thử component | `src/screens/ComponentShowcase.tsx` | L3 | Triển khai màn hình hiển thị và kiểm thử các Shared Components. | Kiểm thử component và duyệt kết quả. |
| Xây dựng Bookmark Card | `src/components/bookmark/BookmarkCard.tsx` | L2 | Triển khai giao diện thẻ Bookmark, thumbnail, title, alias, tags, status và các sự kiện tương tác. | Xác định bố cục, quy tắc hiển thị, hành vi tương tác và kiểm thử. |
| Xây dựng HomeScreen | `src/screens/HomeScreen.tsx` | L2 | Triển khai danh sách Bookmark, thống kê, bộ lọc, tìm kiếm, sắp xếp và điều hướng. | Quyết định bố cục, luồng tương tác, kiểm thử và yêu cầu điều chỉnh. |
| Xây dựng Bottom Navigation | `src/screens/HomeScreen.tsx`, `App.tsx` | L3 | Triển khai thanh điều hướng, trạng thái tab, notification badge và xử lý vùng an toàn của Android. | Kiểm thử chuyển tab, kiểm tra hiển thị trên thiết bị và duyệt kết quả. |
| Xây dựng Search và Filter | `src/screens/HomeScreen.tsx`, `src/components/common/FilterChip.tsx` | L2 | Triển khai tìm kiếm, lọc theo Content Type, Source, Status và Tag; xử lý multi-selection. | Xác định điều kiện tìm kiếm, quy tắc kết hợp bộ lọc và kiểm thử kết quả. |
| Xử lý tương tác Dropdown | `src/screens/HomeScreen.tsx` | L2 | Triển khai cơ chế mở, đóng dropdown, quản lý trạng thái lựa chọn và xử lý xung đột giữa các vùng cuộn. | Quyết định bố cục dropdown, hành vi tap outside, scroll, gesture và kiểm thử nhiều phiên bản. |
| Xây dựng luồng thay đổi trạng thái Bookmark | `src/screens/HomeScreen.tsx`, `src/components/common/StatusBadge.tsx`, `src/components/common/ConfirmDialog.tsx` | L2 | Triển khai chuyển đổi trạng thái Bookmark, dialog xác nhận và cập nhật thống kê. | Xác định quy tắc chuyển trạng thái, điều kiện xác nhận và hành vi khi mở lại nội dung. |
| Xây dựng màn hình Bookmark Detail | `src/screens/BookmarkDetailScreen.tsx` | L2 | Triển khai hiển thị thông tin Bookmark, mở nội dung nguồn, điều hướng chỉnh sửa và xóa Bookmark. | Xác định chức năng, bố cục, hành vi tương tác và kiểm thử. |
| Xây dựng màn hình Edit Bookmark | `src/screens/EditBookmarkScreen.tsx` | L2 | Triển khai chỉnh sửa thông tin Bookmark, validation và kiểm tra thay đổi chưa lưu. | Quyết định các trường được chỉnh sửa, quy tắc lưu/hủy và điều kiện hiển thị dialog xác nhận. |
| Xây dựng chức năng xóa Bookmark | `src/screens/BookmarkDetailScreen.tsx`, `src/screens/HomeScreen.tsx` | L3 | Triển khai dialog xác nhận xóa và cập nhật danh sách Bookmark sau khi xóa. | Kiểm thử thao tác xác nhận, hủy xóa và duyệt kết quả. |
| Xây dựng giao diện Reminder | `src/components/bookmark/ReminderEditor.tsx`, `src/services/reminderService.ts`, `src/utils/reminder.ts` | L2 | Triển khai giao diện đặt lịch nhắc, validation thời gian và xử lý trạng thái reminder. | Xác định luồng tương tác, đối chiếu thiết kế và kiểm thử đặt, sửa, hủy reminder. |
| Xây dựng màn hình Notification | `src/screens/NotificationScreen.tsx`, `src/components/notification/`, `src/types/notification.ts` | L2 | Triển khai danh sách thông báo, trạng thái đã đọc/chưa đọc, badge và điều hướng từ thông báo. | Xác định các loại thông báo, quy tắc tương tác và hành vi điều hướng tương ứng. |
| Xây dựng màn hình Settings | `src/screens/SettingsScreen.tsx` | L3 | Triển khai giao diện cài đặt và các mục điều hướng liên quan. | Kiểm tra giao diện, kiểm thử điều hướng và duyệt kết quả. |
| Xây dựng Tag Management | `src/screens/TagManagementScreen.tsx`, `src/utils/tags.ts` | L2 | Triển khai thêm, đổi tên, xóa Tag và đồng bộ Tag với Bookmark. | Xác định quy tắc quản lý Tag, hành vi khi thay đổi Tag và kiểm thử tính nhất quán dữ liệu. |
| Xây dựng Loading, Empty và Error State | `src/components/states/` | L3 | Triển khai các component hiển thị trạng thái tải dữ liệu, không có dữ liệu và xảy ra lỗi. | Kiểm tra giao diện, hành vi hiển thị và duyệt kết quả. |
| Xây dựng Add Bookmark Modal | `src/screens/AddBookmarkScreen.tsx` | L2 | Triển khai modal thêm Bookmark, validation, preview và xử lý dữ liệu đầu vào. | Quyết định cấu trúc modal, các trường thông tin, luồng nhập liệu và yêu cầu điều chỉnh theo Figma. |
| Thiết kế luồng Quick Save | `src/screens/AddBookmarkScreen.tsx`, `src/types/bookmark.ts` | L2 | Triển khai giao diện dùng chung với Manual Save và cơ chế tiếp nhận thông tin điền sẵn. | Quyết định luồng Quick Save, các trường được điền tự động và hành vi tương tác với modal. |
| Hỗ trợ lưu liên kết và file cục bộ | `src/screens/AddBookmarkScreen.tsx`, `src/services/bookmarkContent.ts`, `src/types/bookmark.ts` | L2 | Triển khai lựa chọn loại nội dung, xử lý đường dẫn file và giao diện báo lỗi khi không thể truy cập nội dung. | Quyết định phương thức lưu đường dẫn file, không sao chép file gốc và quy tắc xử lý khi file không còn tồn tại. |
| Chuẩn hóa URL | `src/utils/normalizeUrl.ts`, `src/utils/bookmarkSource.ts` | L3 | Triển khai chuẩn hóa URL, bổ sung giao thức khi cần thiết, validation và nhận diện Source. | Kiểm thử với các URL thực tế, báo lỗi và duyệt kết quả. |
| Tích hợp Metadata API | `src/api/metadataApi.ts`, `src/data/metadataRepository.ts` | L3 | Phân tích API contract, triển khai request/response, lấy metadata và xử lý lỗi kết nối. | Cung cấp source Metadata API của nhóm, kiểm thử và duyệt kết quả tích hợp. |
| Xử lý Title và Thumbnail | `src/utils/bookmarkTitle.ts`, `src/utils/bookmarkDraft.ts`, `src/screens/AddBookmarkScreen.tsx` | L3 | Triển khai xử lý title, thumbnail, metadata và các trường hợp không lấy được thông tin liên kết. | Kiểm thử với các liên kết thực tế, báo lỗi và duyệt kết quả. |
| Xây dựng Data Layer | `src/data/`, `src/hooks/useLibrary.ts` | L2 | Thiết kế và triển khai Repository, Store, Hook, HTTP Client, Contract và Validation. | Quyết định hướng tích hợp dữ liệu, cung cấp Android Core tham khảo, xác định giới hạn trách nhiệm Frontend và kiểm tra kết quả. |
| Xây dựng API-first và Mock fallback | `src/data/apiBindings.ts`, `src/data/repositoryBindings.ts`, `src/data/config.ts`, `src/data/source.ts` | L3 | Triển khai cơ chế lựa chọn nguồn dữ liệu, tích hợp API có contract và sử dụng Mock Repository cho các chức năng chưa có API tương ứng. | Cung cấp yêu cầu tích hợp, kiểm thử và duyệt kết quả triển khai. |
| Xây dựng và sửa Mock Data | `src/data/mockSeed.ts`, `src/data/mockRepositories.ts` | L3 | Tạo dữ liệu mẫu Bookmark, Tag, Notification, triển khai Mock Repository và xử lý lỗi dữ liệu mẫu không hiển thị. | Kiểm tra dữ liệu hiển thị trên ứng dụng, báo lỗi và duyệt kết quả. |

### Backend và DevOps

| Phần việc | Repo / PR | Mức | AI làm gì | Người làm gì |
|---|---|---|---|---|
| | | | | |

### Nhắc nhở và monitoring

| Phần việc | Repo / PR | Mức | AI làm gì | Người làm gì |
|---|---|---|---|---|
| Xác định phạm vi MVP Reminder và Monitoring | SaveCue-Android | L2 | Đề xuất roadmap, event schema, luồng xử lý và giới hạn | Chọn phạm vi theo benchmark, đối chiếu kiến trúc nhóm |
| Firebase Analytics và Crashlytics | SaveCue-Android, `src/analytics/` | L3 | Sinh phần lớn code service, event types, helper tracking, wrapper metadata và mở nội dung | Tích hợp SDK, cấu hình Firebase, áp dụng code, chạy test và xác minh event trên thiết bị |
| Local Reminder | SaveCue-Android, `src/reminder/`, PR #13 | L3 | Sinh phần lớn code quyền, lập lịch/hủy, service, xử lý notification response và tích hợp store/UI | Áp dụng code, xử lý tích hợp, chạy test, kiểm tra thông báo trên Android thật |
| Unit test và integration test | SaveCue-Android, `__tests__/analytics/`, `__tests__/reminder/` | L3 | Sinh mock, test case và code kiểm thử | Chạy Jest, typecheck, lint; cung cấp log thực tế; kiểm tra lỗi và sửa theo kết quả |
| Môi trường và phát hành | SaveCue-Android, `app.json`, `package.json` | L1 | Hướng dẫn xử lý dependency, Android SDK, Gradle, EAS và Git | Cấu hình máy, cài thư viện, chạy build, kiểm thử APK và commit |
| Kiểm thử Monitoring và phân tích M1–M8 | SaveCue, `monitoring.md`, `monitoring-test-report.md` | L2 | Soạn quy trình, tính toán số liệu, diễn giải và viết nháp báo cáo | Thao tác trên app, thu ảnh DebugView/Analytics/Crashlytics, cung cấp số liệu và rà soát kết luận |
| Cập nhật tài liệu cải tiến và khai báo AI | SaveCue, `improvements.md`, `AI_ASSISTANCE.md` | L2 | Soạn nội dung bổ sung từ bằng chứng và kết quả đã cung cấp | Xác nhận mức AI, trạng thái kiểm thử và duyệt trước khi commit |

Các đoạn code đáng kể do AI sinh tập trung ở `src/analytics/`, `src/reminder/`, các test tương ứng và phần tích hợp vào API, store, root layout, HomeScreen. Mức L3 được khai báo cho các phần AI viết phần lớn, không đồng nghĩa toàn bộ dự án do AI thực hiện. Các PR chưa xác định số được tham chiếu theo đường dẫn mã nguồn; thành viên bổ sung liên kết PR/commit nếu cần.

## 4. Cách nhóm kiểm soát phần AI viết

- Mọi thay đổi đi qua PR, có 1 người review trước khi merge.
- Code chỉ được coi là xong khi lint, typecheck và test chạy đạt trên máy và trên CI. Tính năng native (share intent, thông báo) được test trên máy Android thật.
- Kết luận đánh giá (mức độ lỗi, vấn đề ưu tiên, cải tiến) do thành viên quyết định dựa trên số liệu; AI chỉ tính toán và viết nháp.
- Không đưa dữ liệu cá nhân của người test (tên, số điện thoại) cho AI hoặc vào repo; kết quả được ẩn danh thành P1…P5.
- Không đưa keystore, `.env`, `google-services.json` vào repo; CI chặn các file này.

## 5. Giới hạn đã gặp khi dùng AI

- AI có thể dùng API cũ của Expo/React Native; nhóm đối chiếu với tài liệu Expo SDK 58 và chạy build thật để kiểm.
- AI không tự kiểm được hành vi trên máy thật (share intent, giờ thông báo); các phần này luôn được test tay.
- Một số đề xuất của AI khác `docs/decisions.md`; nhóm ghi vào `proposals.md` và quyết định trước khi chuyển thành quyết định chính thức.

- Trong phần Monitoring, AI bỏ sót bước đăng ký Custom Definitions trước khi thu dữ liệu. Nhóm phát hiện khi phân tích M2/M3; dữ liệu lịch sử không tự được phân loại hồi tố. Không suy diễn kết quả thiếu bằng chứng.
