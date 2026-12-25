# SaveCue — Báo cáo Assignment 3

Báo cáo tiếng Việt, phiên bản nộp dự kiến **v1.0.2**, nhóm **5 người**. Nội dung được chuyển và hiệu chỉnh từ `report.docx`, bổ sung bằng chứng reminder/monitoring và đối chiếu benchmark Assignment 3. File Word nguồn được giữ nguyên.

## Biên dịch

Dùng XeLaTeX (không dùng pdfLaTeX). Font ưu tiên Times New Roman, Arial, Consolas; máy không có dùng TeX Gyre/Latin Modern thay thế.

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error -file-line-error main.tex
```

Hoặc chạy `xelatex -interaction=nonstopmode -halt-on-error main.tex` hai lần, thêm lần thứ ba nếu log còn yêu cầu cập nhật mục lục/tham chiếu. Kết quả `main.pdf`; bản sao để đọc là `SaveCue_report.pdf`.

## Các file chính

- `cover.tex`, `preamble.tex`: bìa khung đôi, bố cục và font theo phong cách báo cáo DACN nhóm cung cấp.
- `sections/01_...` đến `08_...`: nội dung tám chương; `05_supplement.tex` bổ sung kiểm thử reminder và monitoring.
- `figures/image2.png` đến `image5.png`: sơ đồ kế thừa từ Word; cần xác nhận các chi tiết ảnh/file của v1.0.2.
- `figures/evidence/`: ảnh thực tế chuyển từ WebP sang PNG để LaTeX dùng được; không chỉnh nội dung ảnh nguồn.
- `references.tex`: tài liệu tham khảo đang dùng. `references.bib` giữ từ template, hiện chưa được gọi.
- `appendices/evidence.tex`: chỉ mục bằng chứng và các điểm chờ xác nhận.
- `REVIEW_NOTES.md`: các khác biệt với Word và việc cần nhóm chốt.

Các đoạn **Cần xác nhận/bổ sung** là nội dung chưa đủ bằng chứng. Hoàn thiện trước khi nộp: APK v1.0.2, retest N1, F08 ảnh/file, ảnh UI thật, poster/Figma/Behance và khai báo AI. Kết quả v1.0.0/v1.0.1 không tự trở thành kết quả PASS v1.0.2.

CI `.github/workflows/build-report.yml` biên dịch XeLaTeX và xuất artifact PDF (tên file workflow có thể theo template gốc). Nếu tên nhóm đăng ký khác SaveCue, đổi PDF theo `GROUP_NAME_report.pdf`.

Source ứng dụng: https://github.com/SaveCue-Team/SaveCue-Android
