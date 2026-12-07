# Bài nộp Day 21 · DMS · nhóm g01

Phiên bản: CVAT 2.75.0, dms_lab 1.1.0, guideline `dms-lab-v1.1`.

## Thành viên và đóng góp

| Thành viên | GitHub | Đóng góp |
|---|---|---|
| Hoàng Kim Chi | Cheese1501 | Annotator B: gán và rà soát C2 (480 state frames, 3 ảnh synthetic và 1 ảnh LaPa), kiểm tra Before/After, xử lý lỗi annotation, lập Review Log và viết báo cáo C2. |
| Phạm Gia Bách | bachpham2611 | Rà soát bản replica C1 (480 state frames và 150 landmark), đối chiếu kết quả Agreement, phối hợp phân xử các trường hợp bất đồng và xác nhận kết quả QC. |
| manhdepzai123 | manhdepzai123 | Annotator C: gán và rà soát C3 (480 state frames, 3 ảnh synthetic và 1 ảnh LaPa), kiểm tra Before/After, xử lý visibility_reason và lập Review Log C3. |
| Hoàng Quang Quyền | quyenhoang0712 | Annotator A và Data Engineer: gán và rà soát C1 (480 state frames, 3 ảnh synthetic và 1 ảnh LaPa), tổng hợp dữ liệu nhóm, Normalize, Automated QC, Agreement, Adjudication, QC Form, QC Verdict, báo cáo tổng hợp và hoàn thiện hồ sơ submission. |

## Lệnh chạy lại

_(Nhóm bổ sung khi gộp đủ 6 ZIP: `normalize`, `check`, `compare --intersect`, `qc`.)_

Phần c2: xem mục 6 của [report_c2.md](report_c2.md).

## QC Final Results

- Before: Hold
- After: Release (mẫu C1)
- State frames: 1440
- Landmark: 600
- QC Form: 51 Pass, 3 N/A
- Quyền: Annotation C1 và tổng hợp QC.
- Bách: Rà soát replica và phân xử.
- Replica có hỗ trợ tự động, không phải gán độc lập.

