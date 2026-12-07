# Báo cáo Day 21 · DMS — Nhóm 29

## 1. Phạm vi và phân vai

Nhóm gán 3 clip `g01-c1`, `g01-c2`, `g01-c3` (mỗi clip 480 frame, 30 fps) và 12 ảnh landmark (9 ảnh tổng hợp, 3 ảnh LaPa). Hân (P1) gán c1, c3 và tổng hợp QC; Phong (P2) gán c2, gán độc lập c1-r2 và review. Overlap gồm clip c1 và 3 ảnh tổng hợp c1. Các số liệu dưới đây lấy từ [QC](qc/qc_summary.json), [so sánh trước](qc/agreement_before.json), [so sánh sau](qc/agreement.json) và [nhật ký phân xử](qc/review_log.csv).

## 2. Ca khó và cách xử lý

| Clip / ảnh | Frame | Nhãn và căn cứ |
|---|---:|---|
| c1 | 140–147 | Một mắt nhắm, một mắt mở: `eye=unknown`, `review_reason=asymmetric`, `eyes_closed_event=false`. Mắt mở là bằng chứng loại trừ event nhắm cả hai mắt; bản before để event `unknown` đã sửa (§4.1–4.2). |
| c1 | 18–33; 278–293 | Mỗi đoạn nhắm mắt đủ 16 frame tính cả hai đầu: `eyes_closed_event=true` (§4.2). |
| c1 | 331–359 | Miệng ngáp 29 frame: giữ state `mouth=yawn`, `yawn_event=false` vì ngưỡng là 30 frame (§4.2). |
| c1 | 468–479 | Mắt nhắm 12 frame tới cuối clip: `review_reason=partial_event`; event được chuẩn hóa là `pending`, không tính positive vì không thấy phần tiếp theo (§4.2). |
| c2 | 267–295 | `gaze=phone` trong 29 frame, `phone_event=false` vì chưa đủ 30 frame (§4.2). |
| c3 | 15–29; 282–311 | Nhắm mắt 15 frame nên `eyes_closed_event=false`; ngáp 30 frame nên `yawn_event=true` (§4.2). |
| c3 | 70–99; 349–381 | Khẩu trang che miệng: `mouth=occluded`, `yawn_event=unknown`, `review_reason=occlusion`; không suy diễn event qua đoạn bị che (§4.1–4.2). |
| c3, ảnh `f00170` | — | Tay che mắt trái theo ảnh: 8 điểm mắt 14–21 là `occluded` + `hand` vì còn căn cứ ước lượng; điểm khoé môi 30 cũng mang trạng thái/lý do này trong export (§4.3). |
| c3, ảnh `f00217` | — | Kính râm: 16 điểm không đủ căn cứ là `outside`, 1 điểm còn ước lượng được là `occluded`; cùng lý do `sunglasses` (§4.3). |
| LaPa c1r / c2r / c3r | — | C1r quay nghiêng: 13 điểm `outside/pose`, 4 điểm `occluded/glasses`. C2r đeo kính râm: 26 điểm mắt/lông mày `outside/sunglasses`, 24 điểm mũi/môi `visible`. C3r biểu cảm mạnh: 6 điểm `occluded` do tóc/kính, 44 điểm `visible`. Chỉ gán mặt được chỉ định, xét trạng thái từng điểm (§4.3–4.4). |

## 3. Kết quả trước và sau

| Chỉ số | Before | After |
|---|---:|---:|
| `check`: blocker / error / review | 0 / 0 / 2 | 0 / 0 / 2 |
| Hai luật phát review | `EVENT_DURATION`: 1; `VISIBILITY_MIN`: 1 | `EVENT_DURATION`: 1; `VISIBILITY_MIN`: 1 |
| Lỗi state đã xác nhận | 8 / 1440 frame = 0,56 % | 0 / 1440 = 0 % |
| Lỗi landmark đã xác nhận | 51 / 600 điểm = 8,5 % | 0 / 600 = 0 % |
| Lỗi event đã xác nhận | 0 / 4 = 0 % | 0 / 4 = 0 % |

Mẫu số theo tầng: 3 clip × 480 frame; 12 ảnh × 50 điểm; 4 event được trích xuất (3 `confirmed`, 1 `pending`). Hai flag review xuất hiện trong `issues.csv` ở cả hai lượt nhưng [review log](qc/review_log.csv) đã phân xử đều là `false_positive`: `EVENT_DURATION` của c1 468–479 là event chạm biên hợp lệ ở trạng thái `pending`; `VISIBILITY_MIN` của ảnh c3 `f00170` là cụm mắt bị tay che nhưng còn căn cứ ước lượng nên 8 điểm `occluded/hand` được giữ. Nhật ký có 4 mục: 2 `fixed`, 2 `false_positive`, 0 `confirmed` còn mở và 0 `unresolved`.

## 4. Đồng thuận c1 và c1-r2, rồi phân xử

| Chỉ số | Before | After |
|---|---:|---:|
| Frame c1 có ít nhất một nhãn state được so sánh khác r2 | 8 / 480 = 1,7 % | 0 / 480 = 0 % |
| Event confirmed khớp; F1 | 2 / 2; 1,0 | 2 / 2; 1,0 |
| Landmark trong dung sai ±5 px; NME | 106 / 150; 0,0193 | 106 / 150; 0,0193 |
| Trạng thái visible của điểm | 150 / 150 khớp | 150 / 150 khớp |

Hai event confirmed đều là nhắm mắt 18–33 và 278–293, khớp biên; event 468–479 `pending` bị loại khỏi F1. NME là sai lệch chuẩn hóa giữa hai người gán, không phải sai số pixel trung bình hay độ chính xác so với gold.

| Bất đồng | Phân xử và căn cứ |
|---|---|
| c1 140–147: P1 before để `eyes_closed_event=unknown`, P2 để `false` | Chọn `false`, vì quan sát rõ một mắt mở; sửa task c1 và export after. `eye=unknown/asymmetric` vẫn giữ. |
| Landmark c1-r2: 44 / 150 điểm ngoài dung sai, tập trung ở lông mày, sống mũi, môi dưới | Giữ bản c1 của P1 làm reference sau khi cùng xem ảnh; không lấy r2 làm gold. Lỗi hệ thống cùng kiểu ở landmark c2 được rework riêng (51 điểm trong mẫu 600). |
| `review_reason=occlusion` trên r2 ở 19–34, 193–198, 279–294 | Bỏ cách giải thích bị che khi phân xử: frame 25 và 195 cho thấy mặt không bị che. Khi mắt nhắm kín, `gaze=road` theo quyết định nhóm là suy luận từ hướng mặt và frame lân cận, không phải quan sát trực tiếp đồng tử. |

So sánh sau phân xử dùng **snapshot r2 độc lập trong `exports/overlap/`** và c1 đã sửa trong `exports/after/`. Tỉ lệ lệch state 0 % chỉ áp dụng cho các trường mà `compare` đánh giá; không có nghĩa mọi `review_reason` trong r2 đều đúng. Bản task r2 trên CVAT được chỉnh thêm sau khi chốt snapshot, không dùng để tính đồng thuận độc lập.

## 5. Quyết định QC

**Before: Rework (batch).** Có 51/600 điểm landmark c2 lệch có hệ thống ở lông mày, sống mũi và viền môi; lỗi hệ thống buộc sửa cả lô dù tỉ lệ tầng landmark là 8,5 %. Tám frame state sai ở c1 140–147 cũng đã được sửa.

**After: Release.** Ba tầng đều 0 lỗi đã xác nhận, không còn blocker/error, hai flag review đã được phân xử. Quyết định áp dụng cho mẫu đã kiểm và guideline v1.1; không suy ra hiệu năng sản phẩm thực tế.

## 6. Hạn chế và bài học

P1 là một bên của bất đồng, P2 vừa gán r2 vừa review, nên không có trọng tài độc lập. Overlap chỉ bao phủ c1 và ba ảnh tổng hợp; các kết quả đồng thuận không đại diện cho c2, c3 hoặc ảnh LaPa. Bộ dữ liệu chủ yếu là tổng hợp, không đại diện ảnh NIR trong xe; chỉ ba ảnh LaPa là ảnh thật. `check` phát hiện lỗi cấu trúc và ca cần duyệt, không phát hiện được điểm lệch nhưng vẫn hợp lệ. Số liệu tổng hợp hiện có không đủ để kết luận clip gán sau sai nhiều hơn do mệt mỏi.

Bài học: đếm frame **inclusive** trước khi quyết định event; phân biệt `occluded` (còn căn cứ ước lượng) với `outside` (mất căn cứ); và luôn xem điểm trên ảnh vì nhãn đặt bằng khuôn skeleton có thể hợp lệ theo schema nhưng lệch viền. Giữ bản r2 trước phân xử để phép đo đồng thuận có ý nghĩa.
