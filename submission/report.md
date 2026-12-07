# Báo cáo Day 21 — BTSD

## 1. Dữ liệu

Nhóm thực hiện gán nhãn 3 clip DMS, tổng cộng 1440 frame,
9 ảnh synthetic và 3 ảnh LaPa, với 50 landmark mỗi mặt.

## 2. Kết quả Before / After

| Chỉ số | Before | After |
|---|---:|---:|
| State frames | 1440 | 1440 |
| Landmark | 450 | 600 |
| Faces | 9 | 12 |
| Events | 3 | 4 |
| Unknown records | 22 | 13 |
| Review flags | 11 | 6 |
| Blocker | 0 | 0 |
| Error flags | 0 | 0 |

Số cảnh báo giảm 45,45%.
Review Log hoàn thành 21/21.
QC Form gồm 51 Pass và 3 N/A theo xác nhận của nhóm.

## 3. Replica Agreement

Quyền phụ trách C1, Bách rà soát replica và phân xử.

- State Agreement: 87,71%.
- Landmark trong dung sai: 149/150.
- NME: 0,011969.
- Event F1: 1,0.
- Temporal IoU của hai event khớp: 1,0.

Có 55 frame bất đồng gaze/phone và 4 frame mouth.
Một landmark tại frame 143 vượt dung sai.
Nhóm thống nhất giữ bản After làm reference C1.

## 4. Ca khó

- C1: event 468–479 giữ pending do chạm biên clip.
- C2: xử lý occlusion, head, mouth và group landmark.
- C2: phone 29 frame không đủ ngưỡng 30 frame.
- C3: bổ sung visibility_reason cho điểm bị che khuất.

## 5. QC Verdict

| Phase | Verdict |
|---|---|
| Before | Hold |
| After | Release |

Release áp dụng cho mẫu C1 được nhóm phê duyệt,
gồm 480 state frames, 150 landmark và 2 event.
Theo xác nhận của nhóm, không còn lỗi trên mẫu này.

## 6. Hạn chế và kết luận

Replica có hỗ trợ tự động và được rà soát,
chưa tương đương gán nhãn độc lập hoàn toàn.
Tỷ lệ lỗi Before chưa được đánh giá đầy đủ.
Kết quả Release không đại diện cho accuracy độc lập
của toàn bộ dataset.

Quy trình QC giúp hoàn thiện dữ liệu, giảm cảnh báo
và tăng khả năng truy vết nhãn.
