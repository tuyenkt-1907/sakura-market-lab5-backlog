# Estimate — Product A (LAB-5)

## 1. Báo cáo HTML của skill chấm SWP

- Đường dẫn trong repo: [`swp-report/estimate-swp-report.html`](swp-report/estimate-swp-report.html) (tải về rồi mở bằng trình duyệt, chạy offline). Mở trực tiếp: https://tuyenkt-1907.github.io/sakura-market-lab5-backlog/swp-report/estimate-swp-report.html
- Báo cáo chụp ngày 2026-11-28, trước khi giả lập Sprint 1, nên ghi "0 closed". Hiện trên Project có 2 issue đã đóng theo kịch bản giả lập (xem `progress-report.md`); SWP không đổi.
- Skill: `tkm:estimate-swp` (Sun Estimate v1.7.0, ma trận `swp-matrix-v2`), nguồn: GitHub Project #1, mức xử lý `medium`, không đẩy sang KPI Insight.
- Kết quả: **124 issue lá, tổng 430 SWP**, 13 container (10 epic + 3 issue cha) lấy tổng của con. Trạng thái hiệu chỉnh: `accepted`.
- Mọi số trong file này sinh bằng `lab5-build/render-estimate-md-tables.py` từ payload đã qua bộ kiểm của skill. Không cộng tay.

## 2. Issue mẫu skill chọn để kiểm

Skill tự chọn tối đa 5 issue đại diện bằng thuật toán cố định: nhỏ nhất, trung vị, lớn nhất, lệch xa trung vị, độ tin cậy thấp nhất. PL duyệt từng issue qua 2 vòng: chọn mức khó, rồi chọn điểm cụ thể trong mức đó.

Có 2 lượt review:
1. **Lượt 1** (121 issue): đại diện là #25, #102, #30, #33, #49. PL giữ nguyên cả 5. Sau đó PL chọn hệ số 2,5h/SWP. Với hệ số này, #30 (10 SWP = 25h) và #33 (8 SWP = 20h) vượt trần 14h của nguyên tắc chia task (task-breakdown §1.1), nên PL quyết định tách 2 issue này.
2. **Lượt 2** (124 issue, sau khi tách): skill chọn lại 5 đại diện. #25, #49 đã duyệt ở lượt 1; 3 issue mới (#105, #135, #18) được duyệt bổ sung. Bảng dưới là bộ đại diện cuối cùng.

Thay đổi duy nhất từ lượt review là **tách #30 và #33** (vì trần giờ, không phải vì chấm sai). Điểm của cả hai trước khi tách được PL giữ nguyên: #30 = 10 SWP (S5 × C3), #33 = 8 SWP (S5 × C2). Sau khi tách: #30 → #133 (3) + #134 (5) + #135 (6) = 14 SWP; #33 → #136 (5) + #137 (4) = 9 SWP. Tổng tăng từ 425 lên 430 SWP.

<!-- GEN:REPRESENTATIVES -->
| Issue | Lý do skill chọn | Skill chấm (Scope × Complexity → SWP) | PL chốt | Lý do PL |
|---|---|---|---|---|
| [#25](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/25) [PA-02-03] app_audit nhận client_op_id, request_id | issue nhỏ nhất | S1 × C1 → **1** (rất dễ) | 1 (giữ) | Giữ: 1 SWP = 2.5h, đúng mốc §3 của mức rất dễ |
| [#105](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/105) [PA-09-01] 奨励金: kiểm vai trò và định dạng kỳ YYYY-MM | mức trung vị | S2 × C1 → **3** (dễ) | 3 (giữ) | Giữ: 3 SWP = 7.5h, đúng mốc §3 của mức dễ |
| [#135](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/135) [PA-02-08c] Migration 013b: RLS đọc theo vai trò — bàn giao, chốt ngày, điều chỉnh, quy chế, thanh toán, 奨励金, audit, bảng mới | issue lớn nhất | S5 × C1 → **6** (vừa) | 6 (giữ) | Giữ: 6 SWP = 15.0h, đúng mốc §3 của mức vừa |
| [#18](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/18) [PA-01-08] Migration 012a: NOT NULL, CHECK, unique, index mới | lệch xa trung vị | S3 × C3 → **6** (vừa) | 6 (giữ) | Giữ: 6 SWP = 15.0h, đúng mốc §3 của mức vừa |
| [#49](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/49) [PA-04-08] Làm rõ với khách: Q-28 bước 公開, Q-36 chứng từ, Q-37 lô dư cuối ngày | độ tin cậy thấp nhất | S1 × C1 → **1** (rất dễ) | 1 (giữ) | Giữ: 1 SWP = 2.5h, đúng mốc §3 của mức rất dễ |
<!-- /GEN -->

**Vì sao không sửa issue nào:** PL so điểm với mốc giờ đã dùng để chọn hệ số (§3). Issue 3 SWP là 1 hàm có vài mã lỗi kèm test, khoảng 1 ngày công; issue 1 SWP là sửa nhỏ, khoảng nửa ngày. Cả 8 issue được xem đều nằm đúng mức đó. Không có issue nào lệch cả mức khó, nên không có điều chỉnh nào để lan sang các issue cùng nhóm.

Phần AI chấm còn một điểm yếu: 4 issue "làm rõ với khách" (PL) không có discipline kỹ thuật, nên skill xếp vào `Unknown` với độ tin cậy thấp. Điểm 1–2 SWP của nhóm này chỉ là công PL hỏi khách và cập nhật tài liệu; thời gian chờ khách trả lời không được tính.

## 3. Cách quy ra giờ

| Nội dung | Chốt |
|---|---|
| Cách chọn | Quy ước đổi SWP ra giờ bằng **một hệ số cố định**, không ước giờ riêng từng issue |
| Hệ số | **Giờ ước lượng = SWP × 2,5h** (PL duyệt 2026-11-28) |
| Vì sao chọn hệ số, không ước trực tiếp | SWP đã chấm theo cùng một ma trận cho mọi issue. Ước giờ riêng 124 issue sẽ đưa vào lại cái lệch tay mà SWP vừa loại bỏ, và không kiểm được tính nhất quán |
| Căn cứ của 2,5h | PL ước từ 2 mốc, dựa trên kinh nghiệm làm prototype LAB-2 (không có số giờ đo được): issue 3 SWP (1 hàm Postgres có sẵn, thêm vài mã lỗi + test SQL) ≈ 1 ngày = 7h, tức ≈ 2,3h/SWP. Issue 1 SWP (thêm 2 tham số tùy chọn + test) ≈ 2–3h. Làm tròn lên 2,5h. Đơn vị ngày = 7h, theo Appendix của estimate LAB-1 |
| Phương án đã bỏ | 2h/SWP (860h): dễ ước thấp phần test biên. 3,5h/SWP = nửa ngày (1.505h): 33 issue ≥ 5 SWP vượt trần 14h, phải tách lại khoảng một phần tư backlog (số tính trên 430 SWP sau khi tách) |
| Giờ này gồm gì | Công làm issue theo DoD: code + test của chính issue + đạt AC. **Không gồm** review PR, quản lý, họp, buffer rủi ro |
| Áp dụng nhất quán | Một script (`lab5-build/write-swp-and-hours-to-project.py`) ghi `Giờ ước lượng = SWP × 2,5` cho mọi issue lá trên Project. Issue cha và epic: SWP và giờ là tổng của con. Script đọc lại từ Project và so với payload |
| Trần kích thước | ≤ 14h/issue. Theo hệ số này, 8 issue 6 SWP = 15h (7 issue ban đầu + #135 sau khi tách): PL chấp nhận (≈ 2 ngày, vượt 1h). Issue 8–10 SWP đã tách |

## 4. Tổng theo epic

<!-- GEN:EPIC-TOTALS -->
| Epic | Số issue lá | Tổng SWP | Tổng giờ (×2.5) | Ghi chú |
|---|---|---|---|---|
| [#1](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/1) EP-01 — Nền DB + CI migration | 12 | 51 | 127.5 | 1 issue 6 SWP (15h, PL chấp nhận) |
| [#2](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/2) EP-02 — Khung chung: lỗi, audit, quyền | 15 | 54 | 135.0 | 1 issue 6 SWP (15h, PL chấp nhận) |
| [#3](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/3) EP-03 — 参加者・資格 | 7 | 26 | 65.0 |  |
| [#4](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/4) EP-04 — ロット受付・目利き | 8 | 25 | 62.5 |  |
| [#5](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/5) EP-05 — 取引 (相対 / せり) | 12 | 40 | 100.0 | 1 issue 6 SWP (15h, PL chấp nhận) |
| [#6](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/6) EP-06 — 引渡し・荷受け | 12 | 49 | 122.5 | 1 issue 6 SWP (15h, PL chấp nhận) |
| [#7](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/7) EP-07 — 日次照合・締め・訂正 | 19 | 69 | 172.5 | 1 issue 6 SWP (15h, PL chấp nhận) |
| [#8](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/8) EP-08 — 規程・料率版 | 12 | 28 | 70.0 |  |
| [#9](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/9) EP-09 — 完納奨励金 | 19 | 53 | 132.5 | ràng buộc đặc thù của đề; 1 issue 6 SWP (15h, PL chấp nhận) |
| [#10](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/10) EP-10 — Offline tablet | 8 | 35 | 87.5 | 2 issue 6 SWP (15h, PL chấp nhận) |
| **Tổng** | **124** | **430** | **1075.0** | ≈ 153.6 ngày công (7h/ngày) |
<!-- /GEN -->

## 5. So với estimate LAB-1

**Cách so:** LAB-1 ước theo chức năng (sheet `01_Server`, 60 dòng). Mình lấy các dòng LAB-1 thuộc phần LAB-5 có làm, rồi gom theo epic, lấy màn hình làm khóa ghép. Bảng ghép ở `lab5-build/compare-lab1-estimate-with-lab5-epics.py`. Có 2 dòng chỉ khớp một phần nhưng vẫn tính vào LAB-1: #16 (danh sách + chi tiết lô; LAB-5 chỉ làm phần chi tiết / trạng thái) và #26 (trạng thái bàn giao; LAB-5 chỉ làm phần tính trạng thái, không làm bảng SCR-060). Dòng #57 (xử lý xung đột khi đồng bộ, SCR-141) không tính vì LAB-5 chưa làm.
- LAB-1 tính theo **Implement + Unit Test**, với Unit Test = 0,7 × Implement theo Appendix của LAB-1, đổi ra giờ ×7. Như vậy hai bên cùng nội dung: code + test.
- **Không tính** ở cả hai bên: Fixbug (0,3), Management (0,2), buffer 30%, hệ số AIDD.
- Cột LAB-5 Dev lấy giờ của các issue không thuộc QA, không thuộc PL. QA và PL tách sang cột riêng, vì LAB-1 ước QA ở sheet khác (159 MD cho cả dự án).
- Phạm vi LAB-5 nhỏ hơn LAB-1: chỉ phần LAB-4 có thiết kế chi tiết (task-breakdown §2.3). Vì vậy không so tổng 914,7 MD của LAB-1.

<!-- GEN:LAB1-COMPARE -->
| Epic | LAB-1 (dòng 01_Server) | LAB-1 Impl+UT (giờ) | LAB-5 Dev (giờ) | Chênh | LAB-5 QA (giờ) | LAB-5 PL (giờ) |
|---|---|---|---|---|---|---|
| EP-01 | — | 0.0 | 115.0 | +115.0 | 12.5 | 0.0 |
| EP-02 | #2, #3, #51, #53 | 89.2 | 112.5 | +23.2 | 22.5 | 0.0 |
| EP-03 | #5, #6, #7, #9 | 77.4 | 52.5 | -24.9 | 12.5 | 0.0 |
| EP-04 | #11, #12, #13, #16 | 89.2 | 52.5 | -36.7 | 7.5 | 2.5 |
| EP-05 | #8, #14, #18, #19, #20, #21, #24 | 184.5 | 87.5 | -97.0 | 12.5 | 0.0 |
| EP-06 | #26, #27, #28, #29 | 101.2 | 105.0 | +3.8 | 12.5 | 5.0 |
| EP-07 | #32, #34, #35, #36, #37, #46, #49, #50 | 232.1 | 147.5 | -84.6 | 25.0 | 0.0 |
| EP-08 | #41, #42 | 47.6 | 55.0 | +7.4 | 12.5 | 2.5 |
| EP-09 | #38, #39, #40 | 77.3 | 107.5 | +30.2 | 22.5 | 2.5 |
| EP-10 | #55, #56 | 71.4 | 75.0 | +3.6 | 12.5 | 0.0 |
| **Tổng** | | **969.9** | **910.0** | **-59.9** | **152.5** | **12.5** |
LAB-5 tổng giờ (Dev+QA+PL) = 1075.0
<!-- /GEN -->

**Vì sao chênh:**

| Phần | Chênh | Vì sao |
|---|---|---|
| EP-01 Nền DB + CI | +115h, LAB-1 không có dòng tương ứng | LAB-1 ước dựng mới trên AWS (sheet `03_Infrastructure`). LAB-4 đổi sang giữ stack prototype (PL-03 trong PREMISE của LAB-4, không đưa lên repo); hướng chốt ở PREMISE §3-1 (bỏ backfill) và §3-2 (migration có CI), nên phát sinh việc chuyển 001–005 sang migration có CI, 006–014, seed mới, và 2 spike xác minh (task-breakdown G-07) |
| EP-02 Khung chung | xem bảng | Thêm màn TOTP tối thiểu (PREMISE §1-1). RLS theo vai trò là 3 issue sau khi tách. Mã lỗi jsonb + audit khi bị chặn (ADR-005) là việc LAB-1 chưa có |
| EP-05 取引 | lệch âm lớn nhất | LAB-1 ước dựng mới hàm chốt + màn nhập (2,5 + 2 + 3 MD Implement). LAB-5 là **sửa** hàm `confirm_trade` / `app_create_trade` đã chạy ở prototype. AI chấm dựa trên sự thật nền "prototype đã có 23 hàm". **Rủi ro ước thấp**: theo dõi ở rủi ro R4 của `progress-report.md`: so giờ thực tế với ước lượng khi xong issue EP-05 đầu tiên ([#50](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/50) PA-05-01) |
| EP-07 照合・締め | xem bảng | Prototype đã có chốt ngày và điều chỉnh. Phần tranh chấp (SCR-071, dòng #33 LAB-1) không vào LAB-5 vì `disputes` chưa thiết kế |
| EP-04 ロット | xem bảng | Màn danh sách lô (SCR-031) chưa có thiết kế chi tiết nên chưa vào backlog. Phần còn lại là sửa hàm có sẵn |
| EP-06 引渡し | xem bảng | LAB-4 thêm 荷受け 2 bước, 例外を確定, cảnh báo tư cách lúc bàn giao (PL-06, PL-11, PL-21 trong PREMISE của LAB-4, không đưa lên repo); đường offline cho 荷受け (PA-06-12) |
| EP-09 完納奨励金 | xem bảng | Tách theo từng biến (task-breakdown §3.1): thêm nạp CSV 入金 (PL-12 trong PREMISE của LAB-4), test vector RFP, giả định làm tròn theo dòng (PREMISE §2-3), đo timeout. LAB-1 chỉ có 3 dòng gộp |
| EP-03, EP-10 | xem bảng | Sửa hàm có sẵn (EP-03). EP-10 vào backlog theo PREMISE §3-4; màn SCR-141 chưa có thiết kế nên không làm |

**Đọc kết quả:** tổng Dev LAB-5 thấp hơn LAB-1 khoảng 6% (−59,9h trên 969,9h). Nhìn từng epic thì lệch nhiều hơn thế: LAB-5 tốn thêm ở phần LAB-4 đổi thiết kế (nền, 奨励金, khung chung) và bớt ở phần prototype đã làm sẵn (取引, 照合). Không nên đọc mức −6% là ước đúng: nếu giả định "sửa hàm có sẵn" sai, EP-05 và EP-07 thiếu tới khoảng 182h (97,0 + 84,6).
