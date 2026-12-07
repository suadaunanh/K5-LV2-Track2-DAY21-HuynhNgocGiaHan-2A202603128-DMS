# Báo cáo Day 21 · DMS — Nhóm 29

> Khung báo cáo 1–2 trang. Thay mọi `TODO` bằng số liệu thật lấy từ `qc/before/summary.json`,
> `qc/after/summary.json`, `qc/agreement.json`, `qc/qc_summary.json` và `qc/review_log.csv`. Xoá khối ghi chú này
> và các gợi ý in nghiêng trước khi nộp.

## 1. Phạm vi

- Dữ liệu: 3 clip (`g01-c1`, `g01-c2`, `g01-c3`; 16 s, 30 fps), 12 ảnh landmark (9 ảnh tổng hợp + 3 ảnh thật LaPa).
- Overlap: `g01-c1` và 3 ảnh tổng hợp của c1, gán độc lập bởi P2 (bản `-r2`).
- Phân vai: P1 gán c1, c3 và làm QC; P2 gán c2, c1-r2 và review.

## 2. Ca khó và cách xử lý

*Gợi ý: mỗi dòng một ca. Ghi clip/ảnh và frame, mô tả hiện tượng, nhãn đã chọn và lý do theo guideline.*

| Clip / ảnh | Frame | Hiện tượng | Nhãn đã chọn | Lý do (mục guideline) |
|---|---|---|---|---|
| TODO | TODO | ví dụ: chớp mắt 15 frame sát ngưỡng | `eye=closed`, `eyes_closed_event=false` | §4.2: cần ≥ 16 frame |
| TODO | TODO | ví dụ: khẩu trang che miệng | `mouth=occluded`, `yawn_event=unknown`, `review_reason=occlusion` | §4.1, §4.2 |
| TODO | — | ảnh LaPa c1: mặt quay nghiêng | điểm má khuất = `occluded`/`outside` + `visibility_reason` | §4.4 |
| TODO | — | ảnh LaPa c2: bị che | TODO | §4.3 |
| TODO | — | ảnh LaPa c3: há miệng / biểu cảm mạnh | TODO | §4.3 |

## 3. Số liệu trước / sau

### 3.1 Kết quả `check`

| | Before | After |
|---|---:|---:|
| Blocker | TODO | TODO |
| Flag `error` | TODO | TODO |
| Flag `review` | TODO | TODO |
| Luật xuất hiện nhiều nhất | TODO | TODO |

### 3.2 Tỉ lệ lỗi đã xác nhận theo tầng

*Mẫu số tính riêng từng tầng, không cộng dồn. Chỉ đếm lỗi có `status` là `confirmed` hoặc `fixed` trong review log.*

| Tầng | Mẫu số (n) | Lỗi before | Tỉ lệ before | Lỗi after | Tỉ lệ after |
|---|---:|---:|---:|---:|---:|
| A_state_frames | TODO | TODO | TODO % | TODO | TODO % |
| A_landmark_points | TODO | TODO | TODO % | TODO | TODO % |
| B_events | TODO | TODO | TODO % | TODO | TODO % |

Cách tính mẫu số: TODO (ví dụ: số frame state của 3 clip; 12 ảnh × 50 điểm; số event đã gán).

### 3.3 Review

- Số flag đã review: TODO. Trong đó `fixed` TODO, `confirmed` TODO, `false_positive` TODO, `unresolved` TODO.
- Ví dụ một false positive và lý do: TODO.
- Flag còn `unresolved` và vì sao: TODO.

## 4. Đồng thuận và phân xử (c1 và c1-r2)

| Chỉ số (từ `qc/agreement.json`) | Giá trị |
|---|---:|
| Đồng thuận state theo frame | TODO |
| Event khớp (tIoU ≥ 0,5, sai biên ≤ 3 frame) | TODO |
| Sai lệch landmark trung bình (px) | TODO |
| Đồng thuận trạng thái điểm | TODO |

Các chỗ khác nhau chính:

| Vị trí | Bản P1 | Bản P2 | Quyết định | Căn cứ |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

Cách phân xử: hai người cùng mở frame/ảnh trên CVAT, đối chiếu guideline v1.1 và chọn nhãn có căn cứ. Khi vẫn không
thống nhất, nhãn được đặt `unknown` kèm `review_reason`. Kết quả phân xử được sửa vào task gốc c1 trước khi export
lượt after.

## 5. Quyết định QC

| | Before | After |
|---|---|---|
| Quyết định (`qc_summary.json`) | TODO | TODO |
| Tầng quyết định | TODO | TODO |

Lý do: TODO. *Gợi ý: Release khi mọi tầng ≤ 5 % và review xong; Rework một phần khi một tầng > 5 % đến 10 %; Rework
toàn lô khi > 10 % hoặc có lỗi hệ thống; Hold khi thiếu quyền/reference hoặc còn lỗi nghiêm trọng chưa phân xử.*

## 6. Hạn chế

- **Không có người phân xử trung lập.** P1 là một bên của bất đồng c1, P2 vừa gán bản độc lập vừa
  review. Có thể thiên về bản của người phân xử. Cách giảm: phân xử chung, ghi căn cứ cho từng quyết định.
- **Mỗi người gán hai phần** (khoảng 2 giờ gán mỗi người). Clip gán sau có thể chịu ảnh hưởng của mệt mỏi.
  TODO: có thấy khác biệt tỉ lệ lỗi giữa clip gán trước và sau không.
- **Overlap chỉ trên c1.** Đồng thuận không đại diện cho c2, c3 và ảnh LaPa.
- **Checker chỉ báo flag**, không đo accuracy so với gold. Lỗi không vi phạm luật (ví dụ điểm lệch nhưng vẫn hợp lệ)
  không được phát hiện.
- **Dữ liệu tổng hợp** không đại diện cho NIR hay khuôn mặt thật trong xe; chỉ 3 ảnh LaPa là ảnh thật.
- TODO: hạn chế khác nhóm gặp (công cụ, CVAT, guideline chưa rõ).

## 7. Bài học

- TODO (1–3 ý ngắn).
