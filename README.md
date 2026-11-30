# Sàn bán buôn Sakura — Backlog và quản lý tiến độ (LAB-5)

| Mục | Nội dung |
|---|---|
| Tên dự án | Hệ thống quản lý giao dịch chợ bán buôn thủy sản (Product A, khách giả lập 株式会社桜水産市場) |
| Mã học viên | <!-- MA-HOC-VIEN -->tuyenkt-1907 (tài khoản GitHub)<!-- /MA-HOC-VIEN --> |
| Đề | **Đề A** — khóa AIDD for PL, LAB-5 |

Toàn bộ nội dung repo là tự viết. Repo không chứa RFP, bộ spec LAB-4, file ước lượng LAB-1, đơn giá hay dữ liệu thật. Mã truy vết (SCR-xxx, API-xxx, ADR-xxx, Q-xx…) trỏ về bộ thiết kế LAB-4 không đưa lên đây.

## 1. Tổng quan

<!-- GEN:OVERVIEW -->
| Mục | Nội dung |
|---|---|
| Đầu vào | Bộ thiết kế LAB-4 (bản tiếng Việt), **nộp ngày 2026-11-27** |
| PREMISE có thay đổi so với LAB-4 không | **Có.** Thêm 1 spec (màn đăng ký TOTP tối thiểu), 3 giả định bổ sung, 4 hướng đã chốt. Mọi điểm đều có quyết định của PL ngày 2026-11-27 — xem `PREMISE.md` |
| Backlog | **10 epic**, 124 issue lá + 3 issue cha (đã tách sub-issue), tổng 137 issue trên Project |
| Ước lượng | 430 SWP (chấm bằng `tkm:estimate-swp`, PL review 5 issue đại diện) → 1.075 giờ theo hệ số 2,5 giờ/SWP |
| Kế hoạch | 10 sprint × 2 tuần, 2026-11-30 → 2027-04-16; đội 1 PL + 2 Dev + 1 QA (người phụ trách giả định) |
| Sprint giả lập đã chạy | **Sprint 1** (2026-11-30 → 2026-12-11), giả lập tới hết D6 = 2026-12-07: xong 8 / 51 SWP. **Trạng thái và giờ thực tế là SỐ LIỆU GIẢ LẬP** — xem `progress-report.md` |
<!-- /GEN -->

## 2. Liên kết

| Mục | Link | Ghi chú |
|---|---|---|
| Repo (public) | https://github.com/tuyenkt-1907/sakura-market-lab5-backlog | 6 file Markdown ở gốc + báo cáo HTML |
| GitHub Project (public) | https://github.com/users/tuyenkt-1907/projects/1 | Epic / issue / sub-issue, Status, Iteration, người phụ trách giả định, SWP, giờ ước lượng, giờ thực tế |
| Báo cáo HTML của skill chấm SWP | https://tuyenkt-1907.github.io/sakura-market-lab5-backlog/swp-report/estimate-swp-report.html | Mở trực tiếp qua GitHub Pages. File gốc trong repo: [swp-report/estimate-swp-report.html](swp-report/estimate-swp-report.html) |

<!-- INCOGNITO -->**Đã mở thử bằng cửa sổ ẩn danh (không đăng nhập) ngày 2026-11-29:** repo, GitHub Project và báo cáo HTML đều mở được.<!-- /INCOGNITO -->

## 3. File và thư mục ở gốc repo

| File / thư mục | Nội dung |
|---|---|
| `README.md` | File này: thông tin chung, liên kết, danh mục file, bảng Spec → Epic |
| `PREMISE.md` | Backlog khác bộ thiết kế LAB-4 ở đâu: spec thêm/bỏ/sửa, giả định bổ sung, hướng đã chốt (kèm quyết định PL) |
| `task-breakdown.md` | Nguyên tắc chia task và DoD, Spec → issue (cả phần chưa thành issue), hạng mục 完納奨励金 tách riêng, chỗ hở/mâu thuẫn LAB-4 |
| `estimate.md` | Ước lượng: đường dẫn báo cáo HTML, issue mẫu skill chọn và PL chốt, cách quy SWP ra giờ, tổng theo epic, so với LAB-1 |
| `swp-report/` | `estimate-swp-report.html`: báo cáo của skill `tkm:estimate-swp` (Scope × Complexity → SWP cho 124 issue) |
| `progress-report.md` | Báo cáo tiến độ Sprint 1 (**số liệu giả lập** tới D6): trạng thái, burndown, giải thích lệch, rủi ro trễ |
| `progress/` | `sprint1-burndown.svg`: biểu đồ burndown Sprint 1 (kế hoạch / thực tế / dự báo), vẽ bằng script |
| `AI-report.md` | AI đã dùng skill và prompt nào cho từng việc, ai review ở bước nào, lỗi AI và cách xử lý, điểm đặc biệt |

## 4. Spec → Epic

Số issue, SWP và giờ đọc từ backlog đã chấm (giờ = SWP × 2,5). Chi tiết từng issue ở `task-breakdown.md` §2.2 và trên Project.

<!-- GEN:EPICS -->
| Epic (#số — tên) | Spec LAB-4 chính | Số issue lá | SWP | Giờ ước lượng |
|---|---|---|---|---|
| [#1](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/1) — EP-01 Nền DB + CI migration | DB-02 §4, DB-02 §6, ADR-001, DB-01 §5 | 12 | 51 | 127,5 |
| [#2](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/2) — EP-02 Khung chung: lỗi, audit, quyền | ADR-005, ADR-006, _common, DB-02 §2.1, DB-02 §3, PL-22 | 15 | 54 | 135 |
| [#3](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/3) — EP-03 参加者・資格 | SCR-020, API-PTY-01..03, DB-02 §1 #3 | 7 | 26 | 65 |
| [#4](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/4) — EP-04 ロット受付・目利き | SCR-030, SCR-032, API-LOT-01/02, API-FILE-01, PL-16, PL-20 | 8 | 25 | 62,5 |
| [#5](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/5) — EP-05 取引 (相対 / せり) | SCR-040, SCR-050, TRADE_CONFIRM_TECH, API-TRD-01..03, ADR-006 | 12 | 40 | 100 |
| [#6](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/6) — EP-06 引渡し・荷受け | SCR-061, DELIVERY_RECORD_TECH, API-DEL-01..03, PL-06, PL-11, PL-21 | 12 | 49 | 122,5 |
| [#7](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/7) — EP-07 日次照合・締め・訂正 | SCR-070, SCR-080, DAY_CLOSE_TECH, CORRECTION_DECIDE_TECH, ADR-003, PL-19 | 19 | 69 | 172,5 |
| [#8](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/8) — EP-08 規程・料率版 | SCR-100, RULE_VERSION_TECH, ADR-002, API-RUL-01..05, PL-13, PL-22 | 12 | 28 | 70 |
| [#9](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/9) — EP-09 完納奨励金 | SCR-090, INCENTIVE_CALC_TECH, API-INC-01, API-STL-03, PL-12, PL-14 | 19 | 53 | 132,5 |
| [#10](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/10) — EP-10 Offline tablet | ADR-004, API-SYNC-01, DB-02 §1 #16, PL-04 | 8 | 35 | 87,5 |
| **Tổng** | | **124** | **430** | **1.075** |
<!-- /GEN -->
