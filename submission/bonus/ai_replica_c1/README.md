# C1 Replica — Day 21 DMS

## 1. Phân công

- Quyền: gán nhãn C1 chính và tổng hợp QC.
- Bách: rà soát replica và phân xử bất đồng.

## 2. Dữ liệu

- 480 frame, 30 FPS, 640x480.
- 3 ảnh synthetic.
- 3 face boxes.
- 21 skeleton.
- 150 landmark.

## 3. Kết quả kiểm tra

| Chỉ số | Kết quả |
|---|---:|
| Normalize issues | 0 |
| Blocker | 0 |
| Error | 0 |
| State agreement | 87,71% |
| Landmark trong dung sai | 149/150 |
| NME | 0,011969 |
| Event F1 | 1,0 |

## 4. Phân xử

Quyền và Bách thống nhất giữ bản After làm
reference cho mẫu C1.

Sự kiện nhắm mắt tại frame 468-479 được giữ
pending theo guideline v1.1.

## 5. Kết luận

QC Verdict: Release trên mẫu C1 được nhóm duyệt.

Replica ban đầu được tạo bằng phương pháp tự động
từ dữ liệu synthetic, sau đó được Bách rà soát.
Kết quả không thay thế phép đo đồng thuận giữa
hai lượt gán nhãn độc lập.

Nguồn dữ liệu: day21-g01-package(2).zip.
