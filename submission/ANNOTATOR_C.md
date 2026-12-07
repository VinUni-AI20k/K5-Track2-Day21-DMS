# Bàn giao Annotator C — 2A202603024

Phần việc: gán trạng thái video `g01-c3` và landmark cho ba ảnh tổng hợp cùng một ảnh thật `g01-c3r`.

`exports/before/` và `exports/after/` mỗi thư mục có hai ZIP annotations-only của c3. Bản after gồm các chỉnh sửa sau khi tự xem lại; chưa thay thế review của nhóm. Các ZIP đã loại thông tin tài khoản, ID task và đường dẫn CVAT cục bộ.

Kiểm tra riêng c3 sau khi làm sạch ZIP: 480 frame, 4 ảnh, 200 điểm landmark, 0 flag tự động. Báo thiếu c1, c2 và tám ảnh còn lại là bình thường khi kiểm riêng phần C. Công cụ không kiểm chứng độ chính xác của điểm hoặc ý nghĩa hành động.

```sh
python -m dms_lab normalize --input submission/exports/before --out work/submission_c3_before
python -m dms_lab check --input work/submission_c3_before --out reports/submission_c3_before
python -m dms_lab normalize --input submission/exports/after --out work/submission_c3_after
python -m dms_lab check --input work/submission_c3_after --out reports/submission_c3_after
```

Nhờ reviewer kiểm tra ảnh thật và đoạn miệng mở frame 282–311; cập nhật bản after nếu nhóm xác nhận cần sửa. Nhóm cần gom thêm phần A, B, overlap, manifest, QC và báo cáo theo `SUBMISSION.md` trước khi nộp.

Môi trường đã dùng: CVAT 2.83.0; guideline `dms-lab-v1.1`. Repo ghi nhận đã thử CVAT 2.75.x; cần kiểm tra tương thích khi gộp bài.
