# Day 21 · DMS — Bài nộp Nhóm 29 (gói `day21-g01`)

## Phiên bản

| Thành phần | Phiên bản |
|---|---|
| CVAT | CVAT Community 2.74.1, chạy local (P1 và P2) |
| Toolkit | dms_lab 1.1.0 |
| Guideline | dms-lab-v1.1 (`config/taxonomy.v1.1.yaml`, `config/skeleton50.yaml`) |
| Python | 3.11.18 (máy P1); máy P2: 3.12.10 |
| Hệ điều hành | macOS (P1); Windows 11 Home Single Language, build 26300 (P2) |
| Định dạng export | CVAT for video 1.1 (state), CVAT for images 1.1 (landmark), annotations-only |

`preflight --cvat on` trên máy P1: 29 mục, 0 FAIL, 1 WARN (CVAT 2.74.1, toolkit đã kiểm trên 2.75).

## Phân vai và đóng góp

| Thành viên | Vai | Đóng góp |
|---|---|---|
| P1_Hân | Annotator c1, c3 · Data engineer / QC | Gán `g01-c1` và `g01-c3` (video + 4 ảnh landmark mỗi clip); sửa c1 sau phân xử (frame 140–147); gom 6 ZIP mỗi lượt, làm sạch `<owner>` trong ZIP; chạy `normalize`, `check`, `compare`, `qc`; điền `qc_form.csv`; gom bài nộp. |
| P2_Phong | Annotator c2 · Annotator độc lập c1-r2 · Reviewer | Gán `g01-c2` (video + 4 ảnh); gán độc lập `g01-c1-r2` (video + 3 ảnh tổng hợp); review flag và ghi `review_log.csv`; rework landmark c2 (lỗi hệ thống); viết `report.md`. |
| P1 + P2 | Adjudication | Phân xử các chỗ c1 và c1-r2 khác nhau theo guideline v1.1, có đối chiếu frame/ảnh (chi tiết trong `report.md`). |

Bản c1 của P1 được export lượt before lúc 12:24 (7/12); bản c1-r2 của P2 được gán trên CVAT riêng
và export lúc 20:51. Snapshot r2 trong `exports/overlap/` được tạo trước khi đối chiếu với c1 của P1;
các sửa task r2 sau phân xử không dùng để tính đồng thuận độc lập. Các sửa c1 sau lượt before
được ghi trong `qc/review_log.csv`.

## Lệnh chạy lại

Chạy từ gốc repo, với gói nhóm đã giải nén vào `data/` và `.env` trỏ tới CVAT local.

```bash
# Chuẩn bị (mỗi thành viên)
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on

# Tạo task (dry-run trước, rồi --apply)
python -m dms_lab create-tasks --clips c1,c3 --apply          # P1
python -m dms_lab create-tasks --clips c2 --apply             # P2
python -m dms_lab create-tasks --clips c1 --replica 2 --apply # P2, bản độc lập

# Lượt before: mỗi người export, P1 gom 6 ZIP
python -m dms_lab export --out exports/before
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before

# Overlap và phân xử
python -m dms_lab export --replica 2 --out exports/overlap    # máy P2
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/before --pred work/overlap --intersect --out qc/agreement_before.json

# Lượt after: sửa trên CVAT, export vào thư mục mới
python -m dms_lab export --out exports/after
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json

# Quyết định QC và phiếu QC
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

Trước khi `normalize`, giá trị `<username>` và `<email>` trong `<owner>` của `annotations.xml` đã được xoá khỏi các
ZIP; tên task, frame và nhãn giữ nguyên. Mọi kết quả trong thư mục này sinh từ đúng các ZIP đã làm sạch. Trong
`normalized/normalization_report.json`, đường dẫn tuyệt đối trên máy được đổi thành đường dẫn tương đối.

## Nội dung thư mục

| Đường dẫn | Nội dung |
|---|---|
| `manifest/` | `clips.csv`, `frame_map.csv` từ gói nhóm |
| `exports/before/`, `exports/after/` | 6 ZIP annotations-only mỗi lượt (3 state + 3 landmark) |
| `exports/overlap/` | 2 ZIP `-r2` của c1 gán độc lập |
| `normalized/` | Đầu ra `normalize` từ `exports/after/` |
| `qc/before/`, `qc/after/` | `issues.csv`, `summary.json`, `report.html` mỗi lượt |
| `qc/review_log.csv` | 4 mục đã review: 2 `false_positive`, 2 `fixed`, có quyết định và bằng chứng |
| `qc/agreement_before.json`, `qc/agreement.json` | `compare --intersect` c1 vs c1-r2, trước và sau phân xử |
| `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml` | Số lỗi đã xác nhận và mẫu số theo tầng |
| `qc/qc_summary.json` | Quyết định before / after |
| `qc/qc_form.csv` | Phiếu QC: 3 clip × A1–A8, B1–B7 và 3 ảnh LaPa × A6–A8 |
| `report.md` | Ca khó, số liệu trước/sau, phân xử, hạn chế |

## Kết quả tóm tắt

| | Before | After |
|---|---:|---:|
| Blocker / error / review (`check`) | 0 / 0 / 2 | 0 / 0 / 2 (cả 2 đã xác nhận `false_positive`) |
| Lỗi state đã xác nhận | 8 / 1440 frame (0,56 %) | 0 / 1440 |
| Lỗi landmark đã xác nhận | 51 / 600 điểm (8,5 %), **lỗi hệ thống** | 0 / 600 |
| Lỗi event đã xác nhận | 0 / 4 | 0 / 4 |
| Đồng thuận c1 vs c1-r2 (state, frame lệch) | 1,7 % | 0 % |
| Đồng thuận c1 vs c1-r2 (event F1) | 1,0 | 1,0 |
| Quyết định QC | **Rework (batch)**: lỗi hệ thống landmark c2 | **Release**: mọi tầng ≤ 5 %, review xong |

Chi tiết và lý do: xem [report.md](report.md).

Không nộp ảnh, video, gói đề hay `.env`. Ảnh LaPa chỉ dùng trong bài lab theo `data/ATTRIBUTION.md`.
