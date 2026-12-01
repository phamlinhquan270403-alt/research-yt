# Nghiên cứu niche YouTube

Tất cả nghiên cứu niche (faceless, long-form, thị trường Mỹ) nằm ở đây.
Tool làm video nằm ở `G:\qhstudio\tools\threejs-youtube` (xem cuối file).

## Cấu trúc

```
research niches/
├── README.md              ← file này
├── niche-tracker.csv      ← BẢNG TỔNG: mọi niche đã xét, trạng thái, bằng chứng (mở bằng Excel)
├── 01-bao-cao/            ← báo cáo để đọc, đánh số theo thứ tự đọc
│   ├── 0_niche-faceless-paint-style_2026-10-29.md   (Claude Code – hướng A)
│   ├── 1_round1-shortlist-8-niche_2026-11-02.html    (Codex – hướng B, vòng 1)
│   ├── 2_data-report-171-video_2026-11-02.html       (Codex – dữ liệu vòng 1)
│   ├── 3_round2-validation_2026-11-02.html           (Codex – vòng 2, kết luận mới nhất)
│   ├── youtube_niche_data_report.xlsx                (toàn bộ số liệu dạng bảng)
│   └── charts/                                       (ảnh từng sheet của file xlsx)
├── 02-data/               ← dữ liệu thô + tổng hợp (csv/json), logs/ là log chạy script
├── 03-scripts/            ← script cào + phân tích (PowerShell, gap_scan.py, cine_scan.py), workbook-build/ dựng file xlsx
└── .claude/skills/cinematic-script/   ← skill viết kịch bản kiểu phim (xem dưới)
```

## Skill viết kịch bản: `cinematic-script`

Mở Claude Code trong folder này rồi gõ `/cinematic-script` hoặc nói "viết kịch bản về …". Quy trình 7 bước: fact-sheet → story spine → beat sheet → viết → tự chấm → giao.
- Khung beat + 6 thể loại (survival, escape, spy, heist, mystery, disaster): `references/structure.md`, `references/genres.md`
- Giọng người kể, danh sách cụm từ AI bị cấm: `references/narration-voice.md`
- Học từ 5 video thật (Lume, LEMMiNO, Barely Sociable, Eclesso) và 11 phim: `references/learned-from-youtube.md`, `references/film-study.md`
- Tự chấm: `python .claude/skills/cinematic-script/scripts/lint_script.py <file>` + `references/checklist.md`

## Đang ở đâu (cập nhật 05/11/2026)

Có **2 hướng nghiên cứu** song song, tiêu chí khác nhau:

| | Hướng A – Paint / que diêm | Hướng B – Remotion / Three.js |
|---|---|---|
| Người làm | Claude Code, 28–29/10 | Codex, 01–02/11 |
| Hình | Vẽ tay kiểu MS Paint, doodle | Bản đồ động, 3D, mô phỏng, data viz |
| Kết luận | Làm trước: **Tâm lý học kiểu Paint** hoặc **Thần thoại "Every X Explained"** | Ứng viên chính: **AI physical infrastructure** (data center, chip, điện, làm mát). Dự phòng: Water & civic systems, Business mechanics |
| Bước tiếp | Chọn 1 niche rồi làm video thử | **Vòng 3 đang chờ duyệt**: phân tích 8–12 video đối thủ, khóa format hình, backlog 12 chủ đề |

Ngoài ra có concept riêng **"Đảo 10 người"** (kinh tế qua câu chuyện trên đảo) đang làm demo, chưa xác thực thị trường: `G:\qhstudio\research\researchyt\context.md`.

Cảnh báo chung từ cả hai báo cáo:
- YPP hiện cần 1.000 sub + 4.000 giờ xem/12 tháng; **từ 01/02/2027 tăng lên 8.000 giờ** cho kênh mới.
- Chính sách "inauthentic content": không dùng một template chỉ thay chữ, mỗi video phải có kịch bản và hình riêng.

## Đọc file data thế nào

Chỉ số chính **VPD** = view hiện tại ÷ số ngày từ lúc đăng (tối thiểu 7). Đây là tốc độ view, không phải CTR, retention hay RPM.

Tên file trong `02-data/` theo tiền tố:

| Tiền tố | Bước | File nên mở |
|---|---|---|
| `query-`, `discovery-`, `expansion-`, `longform-` | Vòng 1: quét tìm kiếm, lọc video dài | `combined-video-observations.csv`, `microtheme-summary.csv` |
| `channel-` | Vòng 1: theo dõi 18 kênh (đang lên / dừng) | `channel-outcomes.csv` |
| `round2-` | Vòng 2: kiểm chứng 4 ứng viên | `round2-validated-candidate-summary.csv`, `round2-channel-evidence.csv` |
| `*-raw.*` | Dữ liệu thô từ yt-dlp | chỉ cần khi tính lại |
| `*-summary.json`, `*-errors.json` | Thống kê / lỗi của từng lần chạy | |

## Chạy lại script

Cần `yt-dlp` trong PATH. Các script mặc định đọc/ghi vào `G:\qhstudio\research\research niches\02-data` (đổi bằng tham số `-DataDir` / `-OutDir`).

```powershell
cd "G:\qhstudio\research\research niches\03-scripts"
.\collect-public-youtube.ps1      # quét tìm kiếm
.\enrich-public-youtube.ps1       # lấy ngày đăng, view chi tiết
.\combine-and-cluster.ps1         # gộp + chia cụm vi-niche
.\collect-channel-cohort.ps1; .\analyze-channel-cohort.ps1
# vòng 2: build-round2-validation-frame → collect-round2-channel-history → analyze-round2-validation
node workbook-build\build-workbook.mjs   # dựng lại file xlsx + charts
```

## Còn thiếu

- Dữ liệu thô của hướng A (`reference/thi-truong-2026-10/`: `scan1-3.json`, `chans*.json`, `sel.json`) **không có trên máy này**. Báo cáo `0_...md` vẫn đầy đủ kết luận.
- Bản gốc `0_...md` nằm trong git repo `G:\qhstudio\tools\threejs-youtube\capcut-automation\docs\nghien-cuu-niche.md`; bản ở đây là bản sao ngày 05/11. Sửa thì sửa bản gốc.

## Tool YouTube (ở `G:\qhstudio\tools\threejs-youtube`)

| Tool | Làm gì |
|---|---|
| `capcut-automation/` | Dựng video comment + meme ra CapCut draft, làm thumbnail, học style từ video YouTube. Có thumbnail mẫu của 20 kênh "What If" |
| `tools/long-tieng-quangdong/` | Thử nghiệm lồng tiếng video ngắn tiếng Trung sang tiếng Quảng Đông + phụ đề |
| `tools/ban-do-dong-bytheclock/` | Demo bản đồ động kiểu "By The Clock" (Napoleon 1812), hợp niche lịch sử/địa lý |
