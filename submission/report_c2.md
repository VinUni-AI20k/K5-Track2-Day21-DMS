# Báo cáo clip c2 (Annotator B) · Day 21 DMS · nhóm g01

Phạm vi: task `day21-g01-state-g01-c2` (480 frame, 30 fps, kịch bản `distraction`) và task `day21-g01-landmark-g01-c2`
(3 ảnh tổng hợp `g01-c2_f00057`, `f00179`, `f00274` và 1 ảnh thật `g01-c2r_lapa_9241149237_0`).
Phiên bản: CVAT 2.75.0, dms_lab 1.1.0, guideline `dms-lab-v1.1`.

## 1. Cách làm

1. Lấy bản pre-label tự động (`Day21-G01-prelabels-C2-export/day21-g01-state-g01-c2.xml`) làm bản **before**.
2. Xem cả 480 frame trên CVAT và trên lưới ảnh. Đo biên từng đoạn bằng độ chênh điểm ảnh giữa hai frame liên tiếp,
   không ước lượng bằng mắt. Các bước nhảy nằm ở frame 20, 31, 55, 80, 118, 126, 162, 181, 211, 229, 267, 296, 331, 338, 341.
3. Gán lại theo guideline v1.1 rồi export làm bản **after**. Chạy `normalize` và `check` trên cả hai bản.

## 2. Ca khó trong c2 và cách gán

| Frame | Quan sát | Nhãn after | Lý do |
|---|---|---|---|
| 20–30 | Điện thoại trong tay, mắt vẫn nhìn thẳng | `gaze=road`, `phone_event=false` | Có điện thoại chưa đủ. Guideline chỉ cho `phone` khi thấy rõ đang nhìn điện thoại |
| 55–79 (25 f) | Cúi đầu, mắt nhìn xuống, không có điện thoại | `head=down`, `gaze=other` | Theo quy tắc "cúi đầu nhìn đùi là `other`" |
| 118–125 (8 f) | Mặt bị một khối tối che kín | mắt và miệng `occluded`, head/gaze `unknown`, 3 event `unknown`, `review_reason=occlusion`, `can_review=true` | Mặt vẫn trong khung nên không đặt `outside`. Không có bằng chứng nên event là `unknown`, không phải `false` |
| 162–180, 211–228 | Quay đầu sang phải theo ảnh, mắt liếc ngang | `head=right`, `gaze=side` | Trái/phải tính theo ảnh |
| 267–295 (29 f) | Cúi đầu, mắt nhìn điện thoại ở góc dưới trái | `head=down`, `gaze=phone`, `phone_event=false` | 29 < 30 frame (xem mục 4) |
| 331–340 | Chớp mắt: half 331–333, closed 334–337, half 338–340 | `eye` theo từng frame, `eyes_closed_event=false` | Đoạn closed chỉ 4 frame, cần ít nhất 16 |

### Landmark

Ba ảnh tổng hợp của c2 rơi đúng vào ba đoạn khó ở trên: f57 cúi đầu, f179 quay phải, f274 cúi đầu nhìn điện thoại.
Ảnh LaPa của c2 thuộc kiểu bị che (kính râm). Bản pre-label chỉ có 3 mặt tổng hợp (150 điểm), **ảnh LaPa chưa được gán**.

| Ảnh | Export after | Kết quả kiểm |
|---|---|---|
| f00057, f00179, f00274 | 1 face box `g01-c2-drv` + 7 cụm cùng group, 50/50 điểm visible | Đạt. Đối chiếu trên ảnh: điểm nằm đúng viền mắt, mi, môi, sống mũi và lông mày. Mặt hoạt hình không bị che nên không có điểm occluded |
| `g01-c2r_lapa_9241149237_0` | 1 face box `g01-c2r-drv` + 7 cụm cùng group. Mũi và môi 24 điểm visible, mắt và lông mày 26 điểm `occluded` + `sunglasses` | Đạt sau một vòng sửa (xem dưới) |

Ảnh LaPa có hai người. Mặt cần gán là của người đàn ông, tâm khoảng (262, 302). Lần export đầu có ba lỗi, `check`
báo `BAD_GROUP` (error): *9 skeleton(s) without group*.

1. Có 2 cụm thừa (`longmayphai`, `matphai`) đặt trên mặt người phụ nữ bên phải, ở trạng thái `outside`/`out_of_image`.
2. Thiếu face box `face` có `role=driver`, `face_uid=g01-c2r-drv`.
3. Không cụm nào có group.

Đã sửa trên CVAT: xóa 2 cụm thừa, vẽ face box, group face box với 7 cụm, rồi export lại. Bản export mới không còn
`BAD_GROUP`. Bản này còn 4 flag `VISIBILITY_MIN` mức review cho 4 cụm mắt và lông mày, vì các cụm này có 0 điểm visible.
Reviewer đánh dấu `false_positive` theo lý do ở đoạn sau.

Về trạng thái mắt sau kính râm: guideline mục 4.3 gợi ý `outside` ("mắt sau kính râm"). Tuy vậy, ở ảnh này vẫn nhìn
thấy hình mắt qua tròng kính, nên ước lượng được vị trí. Vì vậy dùng `occluded` (mục 4.4: "còn ước lượng được").
Ảnh LaPa chỉ được chấm vị trí, và điểm `outside` bị tính là sai vị trí, nên `occluded` có ước lượng là lựa chọn hợp lý hơn.

## 3. Số liệu trước và sau

Mẫu số là 480 frame state của c2. Một frame được đếm khi bản before và after khác nhau ở ít nhất một trường.

| Trường | Số frame bị sửa | Lỗi chính của pre-label |
|---|---:|---|
| `head` | 94 | Bỏ sót 2 đoạn cúi đầu và 2 đoạn quay đầu. Frame 118, 119, 123 bị gán `front` khi mặt bị che |
| `mouth` | 33 | Miệng nhảy `other_open`/`closed` theo nhiễu (2–3, 75–77, 269–294, 334–340), trong khi miệng luôn khép |
| `eye_left` / `eye_right` / `eye` | 11 / 10 / 11 | Mắt "open/half" ở 118–125 khi mặt bị che. Biên chớp mắt lệch. Frame 338 gán nhầm `asymmetric` |
| `eye`, `mouth` hoặc `head` (gộp) | **108 / 480 = 22,5 %** | |
| `gaze` | 472 | Pre-label để `unknown` cả clip |
| `review_reason` | 480 | Pre-label để `ambiguous_target` ở mọi frame |
| `phone_event` | 472 | Pre-label để `unknown` cả clip, kể cả khi nhìn rõ |

Chạy trên ZIP export của CVAT (`exports/before/` và `exports/after/`, đã xóa email/username trong `<owner>`):

| Chỉ số (`check`) | Before | After |
|---|---:|---|
| Flag (blocker / error / review) | 0 / 0 / 0 | 0 / 0 / 4 (`VISIBILITY_MIN` ở LaPa, đã review: `false_positive`) |
| Flag của riêng task state c2 | 0 | 0 |
| Dòng `unknown.csv` | 18 (`missing_frame`, `asymmetric`, `ambiguous_target` 0–479) | 5 (tất cả đều là `occlusion` ở 118–125) |
| Event | 0 | 0 |
| Mặt / điểm landmark | 3 / 150 | 4 / 200 (đủ 50 điểm cho mỗi mặt) |

Lượt export landmark trung gian bị `BAD_GROUP` (error) ở LaPa. Lỗi này đã sửa và export lại, như mô tả ở mục 2.
Export state sau khi sửa trùng khớp với nhãn review: so `states.csv` thì cả 480 frame giống nhau.
Review log của c2 nằm ở `submission/qc/review_log_c2.csv`, gồm 9 dòng:

* `BAD_GROUP`: `fixed`
* 4 phát hiện khi xem ảnh state: 3 `fixed`, 1 `false_positive` (đoạn phone 29 frame)
* 4 `VISIBILITY_MIN`: `false_positive`

**Nhận xét:** `check` không báo lỗi nào ở bản before, dù 22,5 % số frame sai ở mắt, miệng hoặc đầu. Lý do là các luật
chỉ kiểm cấu trúc, enum, tính nhất quán và ngưỡng, không so nhãn với ảnh. "0 flag" vì vậy không có nghĩa là nhãn đúng.
Clip c2 chỉ được xác nhận khi có người xem ảnh.

Kết quả `check` lưu ở `submission/qc/c2-evidence/before/` và `submission/qc/c2-evidence/after/`.

## 4. Ý kiến về đoạn nhìn điện thoại 29 frame (ngưỡng guideline là 30)

**Sự kiện:** đầu cúi, mắt hướng vào điện thoại và điện thoại xuất hiện từ frame 267 đến 295. Biên khớp ở cả ba tín
hiệu: ảnh nhảy rõ ở 267 và ở 296, còn 266 và 296 nhìn thẳng, không có điện thoại. Vậy n = 295 − 267 + 1 = **29 frame
= 0,967 s**, thiếu đúng 1 frame (33 ms) so với ngưỡng ≥ 1 s (≥ 30 frame).

**Cách gán:** làm đúng guideline v1.1. Trạng thái `gaze=phone` được giữ trên cả 29 frame để không mất bằng chứng, còn
`phone_event=false`. Phiên bản đối chứng xác nhận đây là cách gán duy nhất qua được `check`: nếu đặt `phone_event=true`
cho 267–295 thì `check` báo
`EVENT_DURATION error: 29 frames = 29/30s, phone needs >= 1 s (>=30 frames @30fps); shorter => false`
(xem `submission/qc/c2-evidence/variant-phone-true/`). Không gắn `review_reason=partial_event`, vì đoạn này không chạm biên clip.

**Ý kiến của tôi:** gán `false` là đúng luật, nhưng ngưỡng cứng 30 frame có ba điểm yếu với ca sát ngưỡng như thế này.

1. **Nhãn không ổn định ở biên.** Chỉ cần lệch 1 frame ở đầu hoặc cuối là event đổi từ `false` sang `true`. Với video
   thật (blur, chuyển động dần), hai người gán rất dễ lệch nhau ±1–2 frame. Một ca 29 frame vì vậy dễ thành bất đồng
   giữa các annotator, dù cả hai đều nhìn thấy cùng một hành vi.
2. **Rủi ro an toàn không đổi theo 1 frame.** Cúi đầu nhìn điện thoại gần 1 giây khi đang lái vẫn là một lần mất tập
   trung đáng kể. Nếu chỉ dùng `phone_event` làm nhãn huấn luyện, mô hình sẽ học rằng ca này là "không có gì".
3. **Thông tin bị mất.** Event chỉ có `true`/`false`. Sau khi chuẩn hóa, `events.csv` không còn dấu vết rằng ở đây có
   một lần nhìn điện thoại suýt chạm ngưỡng.

**Đề xuất cho guideline v1.2** (chỉ đề xuất, không áp dụng vào nhãn nộp bài):

* Thêm một vùng sát ngưỡng, ví dụ 27–32 frame cho `phone`/`yawn` và 14–18 frame cho `eyes_closed`. Trong vùng này,
  event vẫn gán theo luật, nhưng `check` sinh flag `review` để người thứ hai xác nhận biên.
* Giữ trạng thái từng frame (`gaze=phone`) làm nhãn chính. Event là nhãn suy ra, có thể tính lại với ngưỡng khác khi bài
  toán thay đổi. Vì nhãn trạng thái của c2 đã đủ, đổi ngưỡng sau này không cần gán lại.
* Thêm một giá trị `review_reason` riêng (ví dụ `near_threshold`) để ghi nhận ca này mà không phải dùng `other`.

## 5. Hạn chế

* Box mặt được đặt theo từng đoạn tư thế (thẳng, cúi, quay), không bám từng frame. Đủ cho task state, nhưng chưa phải box
  chính xác từng pixel.
* `gaze=side` (khi quay đầu) và `gaze=other` (khi cúi đầu ở 55–79) là cách hiểu của người gán. Guideline không phân biệt
  rõ `side`/`mirror` hay `other`/`cluster` khi chỉ thấy hướng đầu và đồng tử trên ảnh hoạt hình.
* Không có gold, nên số liệu ở mục 3 là chênh lệch giữa pre-label và nhãn sau review, không phải độ chính xác.
* Ảnh LaPa chỉ được chấm vị trí điểm. Trạng thái visible/occluded trên ảnh thật không được kiểm.

## 6. Lệnh chạy lại

```sh
python -m dms_lab normalize --input exports/before --out work/c2-before
python -m dms_lab check --input work/c2-before --out reports/c2-before
python -m dms_lab normalize --input exports/after --out work/c2-after
python -m dms_lab check --input work/c2-after --out reports/c2-after
```

`exports/before/` dùng export CVAT của task state lúc mới import pre-label (job 44) và file pre-label landmark
(`Day21-G01-prelabels-C2-export/day21-g01-landmark-g01-c2.xml`). Landmark không có lượt gán tay trước đó.
`normalize` báo NOTE "not in these exports" cho c1/c3. Điều này là bình thường với export của một thành viên.

Dòng đề xuất cho bảng đóng góp trong `submission/README.md`:

| Thành viên | Đóng góp |
|---|---|
| Hoàng Kim Chi - 2A202603172 | Gán và review c2 (state 480 frame, landmark 3 ảnh tổng hợp + 1 ảnh LaPa), đo biên đoạn bằng độ chênh ảnh, chạy `check` trước/sau cho c2, viết báo cáo c2 và đề xuất về ngưỡng sự kiện sát 30 frame. |
