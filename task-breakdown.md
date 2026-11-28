# Task breakdown — Product A (LAB-5)

> PL duyệt 2026-11-27. Bảng issue §2.2 sinh từ `lab5-build/backlog.json` bằng script (không gõ tay); số `#` là số issue trên GitHub Project.
> Nguồn thiết kế: bộ spec LAB-4 nộp ngày 2026-11-27 (không đưa lên repo này; mã file/mục ghi để truy vết).
> Cột "AI đề xuất" do AI soạn; "PL quyết định" do PL điền.

## 1. Nguyên tắc chia task

### 1.1 Độ hạt

| Cấp | Là gì | Ví dụ |
|---|---|---|
| Epic | Một cụm nghiệp vụ có màn hình / detail design riêng ở LAB-4 | EP-09 完納奨励金 |
| Issue | **Một hành vi nghiệp vụ kiểm chứng được độc lập**: 1 nhánh của detail design, hoặc 1 hàm Postgres + API route của nó, hoặc 1 nhóm trạng thái của 1 màn | "Tính lại kỳ đã có kết quả → sinh dòng 調整 ở kỳ sau" |
| Sub-issue | Phần việc của 1 issue khi issue vượt trần, tách theo lớp: DB (hàm + test SQL) · API route · UI · test tích hợp | "UI SCR-090: bảng dòng 調整" |

**Dừng chia khi** issue thỏa cả 3:
1. SWP ≤ 6 (tra ma trận của `tkm:estimate-swp`, vd. Scope 3 × Complexity 3 → 6). Issue 8 SWP trở lên phải tách (8 SWP × 2,5h = 20h, vượt trần giờ).
2. Một người làm xong trong ≤ 2 ngày (≤ 14 giờ, 1 ngày = 7 giờ như LAB-1). Ngoại lệ PL chấp nhận: 8 issue 6 SWP = 15h (xem `estimate.md` §3).
3. Có acceptance criteria kiểm được bằng test hoặc thao tác trên màn hình.

**Tách sub-issue khi** issue vượt một trong 3 điều trên, hoặc khi 2 người khác vai trò cùng làm (Dev làm hàm, QA viết test biên).
Issue cha **không chấm SWP trực tiếp** — SWP cha = tổng SWP con (quy tắc của skill).

**Không chia** theo kiểu "làm màn hình X" một khối, và không gộp nhiều quy tắc nghiệp vụ vào một issue.

### 1.2 Định nghĩa xong (DoD)

1. Code merge vào nhánh chính qua PR, có 1 người review.
2. Migration chạy được từ đầu trên DB trống (CI), không sửa tay trong SQL Editor.
3. Test của issue xanh: test SQL cho hàm (cả nhánh lỗi trả `jsonb {ok:false, code}` theo ADR-005), unit test cho logic TypeScript.
4. Mỗi AC trong issue đã tick, có bằng chứng (link test hoặc ảnh màn).
5. Thao tác bị chặn có dòng audit (ADR-005).
6. Không còn nhãn [GIẢ ĐỊNH] chưa ghi vào PREMISE.

### 1.3 Cách dùng trên GitHub Project

| Thành phần | Dùng thế nào |
|---|---|
| Epic | Issue `[EP-xx] <tên>`, nhãn `epic` |
| Issue / sub-issue | Issue `[PA-ee-nn] <tên>` (ee = số epic), gắn làm sub-issue của epic; sub-issue cấp 2 thêm chữ cái (`PA-09-08a`) |
| Nhãn | Lớp: `db`, `api`, `ui`, `test`, `spike`, `ci`, `offline`, `performance` · Làm rõ: `clarify`, `blocked-by-customer` · Ràng buộc: `constraint:incentive` (bắt buộc theo đề), `constraint:rule-version`, `constraint:qualification`, `constraint:day-close`, `constraint:delivery`, `constraint:auth` |
| Field | Status (Todo / In Progress / Blocked / Done) · Iteration · SWP · Scope · Complexity · Giờ ước lượng · Giờ thực tế · Người phụ trách giả định (PL / DevA / DevB / QA) |
| Phụ thuộc | Dòng "Phụ thuộc: #số" trong mô tả issue |
| Epic và issue cha | Không gán Iteration và người phụ trách: SWP, giờ là tổng của issue con; tiến độ xem theo issue lá |

## 2. Spec → issue

### 2.1 Spec → Epic

| Epic | Mục tiêu | Truy vết LAB-4 |
|---|---|---|
| EP-01 Nền DB + CI | Đưa migration 006–014 + seed mới vào thư mục migration có CI; xác minh các điểm "Cần kiểm tra" trước khi viết hàm | DB-LAB4-02 §4, §6; ADR-001 (hệ quả, Cần kiểm tra); DB-LAB4-01 §5.3 |
| EP-02 Khung chung: lỗi, audit, quyền | Hàm trả `jsonb {ok, code}`, chặn vẫn ghi audit, AAL2 cho 3 vai trò + màn TOTP tối thiểu (L5-01), RLS theo vai trò, chống gửi trùng, `set_user_role` + cờ `is_department_head` (PL-22, EP-08 cần) | ADR-005, ADR-006, `_common/audit-and-error-conventions`, DB-02 §2.1, §2.2, §3 |
| EP-03 参加者・資格 | Vòng đời tư cách, chống trùng khoảng hiệu lực, 参加上限 | SCR-020, API-PTY-01..03, DB-02 §1 #3 |
| EP-04 ロット受付・目利き | Bên bán + chứng từ 1 trong 2, trạng thái lô, 目利き sau khi đã giao dịch | SCR-030, SCR-032, API-LOT-01/02, API-FILE-01, PL-16, PL-20 |
| EP-05 取引 (相対 / せり) | Chốt 相対 có kiểm tư cách 2 bên lúc chốt; せり chỉ ghi kết quả; hủy | SCR-040, SCR-050, TRADE_CONFIRM_TECH, API-TRD-01..03, ADR-006 |
| EP-06 引渡し・荷受け | 引渡し và 荷受け 2 bước, ngoại lệ, 例外を確定, bàn giao sau chốt ngày | SCR-061, DELIVERY_RECORD_TECH, API-DEL-01..03, PL-06, PL-11, PL-21, D3 |
| EP-07 日次照合・締め・訂正 | Kiểm trước khi chốt, chốt 業務日, 日報 trước 11:00 + CSV kế toán, điều chỉnh delta sau chốt có duyệt | SCR-070, SCR-080, DAY_CLOSE_TECH (4.4), CORRECTION_DECIDE_TECH, ADR-003, API-STL-01/02, API-RPT-01/02, API-COR-01..03, PL-19, D2 |
| EP-08 規程・料率版 | Bộ tham số có phiên bản, lập ≠ duyệt, 照合部門長 duyệt, 4 lần/năm, rollback, 取下げ | SCR-100, RULE_VERSION_TECH, ADR-002, API-RUL-01..05, PL-13, PL-22, D5, D6 |
| **EP-09 完納奨励金** | Tính 奨励金 đúng từng biến, không ghi đè, dòng 調整, nạp 入金 | SCR-090, INCENTIVE_CALC_TECH, API-INC-01, API-STL-03, PL-12, PL-14, D1 |
| EP-10 Offline tablet | Hàng đợi 受付・目利き・引渡し khi mất mạng, đồng bộ lại, báo số thao tác chưa gửi (L5-04) | ADR-004, API-SYNC-01, DB-02 §1 #16, PL-04 |

Test: mỗi issue có test của chính nó (DoD 3). Không làm epic "kiểm thử" riêng. Test biên của ràng buộc đặc thù là issue riêng (xem §3).
Hàm Postgres: mỗi issue tự `drop` + tạo lại hàm của mình trong file migration theo cụm epic (thay cho 1 file `010` + `011` lớn ở DB-02 §4 bước 5–6), để mỗi file < 200 dòng và deploy cùng route.

### 2.2 Danh sách issue

<!-- BACKLOG:BEGIN -->
_Sinh bởi `lab5-build/check-and-render-backlog.py` từ `backlog.json` — không sửa tay._

#### Số lượng theo epic

| Epic | Tên | Số mục (issue + sub-issue) | Issue lá (được chấm SWP) |
|---|---|---|---|
| EP-01 | Nền DB + CI migration | 12 | 12 |
| EP-02 | Khung chung: lỗi, audit, quyền | 17 | 15 |
| EP-03 | 参加者・資格 | 7 | 7 |
| EP-04 | ロット受付・目利き | 8 | 8 |
| EP-05 | 取引 (相対 / せり) | 12 | 12 |
| EP-06 | 引渡し・荷受け | 12 | 12 |
| EP-07 | 日次照合・締め・訂正 | 19 | 19 |
| EP-08 | 規程・料率版 | 12 | 12 |
| EP-09 | 完納奨励金 | 20 | 19 |
| EP-10 | Offline tablet | 8 | 8 |
| **Tổng** | | **127** | **124** |

Issue lá theo người phụ trách giả định: PL 4, DevA 54, DevB 52, QA 14 (cân tải lại ở P5). Nhãn `constraint:incentive`: 17 mục.

#### Danh sách issue

| Epic | Issue / sub-issue | Loại | Truy vết LAB-4 | Phụ thuộc | Người phụ trách giả định |
|---|---|---|---|---|---|
| EP-01 | PA-01-01 Spike: chọn cách chạy migration bằng CLI + CI | Issue | ADR-001 hệ quả, PREMISE LAB-5 §3-2 | — | DevA |
| EP-01 | PA-01-02 Chuyển migration 001–005 vào thư mục CLI, CI chạy trên mỗi PR | Issue | DB-02 §4, ADR-001 hệ quả | PA-01-01 | DevA |
| EP-01 | PA-01-03 Spike: xác minh btree_gist, security_invoker, Realtime, statement timeout, pg_cron | Issue | DB-02 §6, DB-01 §5, ADR-001 Cần kiểm tra, task-breakdown G-07 | PA-01-01 | DevA |
| EP-01 | PA-01-04 Migration 006: enum mới + giá trị returned, withdrawn | Issue | DB-02 §4 bước 1 | PA-01-02 | DevA |
| EP-01 | PA-01-05 Migration 007a: đổi tên rule_versions + cột mới nhóm người tham gia, lô | Issue | DB-02 §4 bước 2, DB-02 §1 #1–#5, #10 | PA-01-04 | DevA |
| EP-01 | PA-01-06 Migration 007b: cột mới nhóm giao dịch, bàn giao, chốt ngày, thanh toán, audit | Issue | DB-02 §4 bước 2, DB-02 §1 #6–#9, #11–#13 | PA-01-04 | DevA |
| EP-01 | PA-01-07 Migration 008: bảng business_events, request_dedup, device_sync_status | Issue | DB-02 §4 bước 3, DB-02 §1 #14–#16, PREMISE LAB-5 §3-3 | PA-01-04 | DevA |
| EP-01 | PA-01-08 Migration 012a: NOT NULL, CHECK, unique, index mới | Issue | DB-02 §4 bước 7, DB-01 §4 | PA-01-05, PA-01-06, PA-01-10, PA-04-01, PA-05-02 | DevA |
| EP-01 | PA-01-09 Migration 012b: 3 view đọc với security_invoker | Issue | DB-02 §4 bước 7, DB-01 §5 | PA-01-08, PA-01-03 | DevA |
| EP-01 | PA-01-10 Viết lại seed 004 theo cột mới (bỏ 009_backfill) | Issue | DB-02 §4 bước 10, PREMISE LAB-5 §3-1 | PA-01-05, PA-01-06, PA-01-07 | DevA |
| EP-01 | PA-01-11 Test SQL: mọi CHECK và unique mới từ chối dữ liệu vi phạm | Issue | DB-02 §4 Kiểm sau migration, DB-01 §4 | PA-01-08 | QA |
| EP-01 | PA-01-12 Migration 014: drop cột cũ sau khi route mới chạy ổn | Issue | DB-02 §4 bước 9 | PA-05-05, PA-06-01, PA-08-01, PA-09-07, PA-06-04, PA-07-01, PA-07-03, PA-07-04, PA-05-09, PA-06-07, PA-08-08, PA-05-12, PA-06-11 | DevA |
| EP-02 | PA-02-01 app_require_role kiểm AAL2 cho settlement, rule_admin, sys_admin | Issue | DB-02 §2.1, NFR-SEC-01, E-AUTH-03 | PA-01-02 | DevB |
| EP-02 | PA-02-02 Màn SCR-002 tối thiểu: đăng ký và xác minh TOTP | Issue | WF-00 §1 SCR-002, ARC INT-03, PREMISE LAB-5 §1-1 (L5-01) | PA-02-01 | DevB |
| EP-02 | PA-02-03 app_audit nhận client_op_id, request_id | Issue | DB-02 §2.1, _common §audit | PA-01-06 | DevB |
| EP-02 | PA-02-04 app_ensure_day_open: ngày đã chốt thì ghi audit rồi trả lỗi, không raise | Issue | ADR-005, DB-02 §2.1, D2, E-DAY-01 | PA-02-03 | DevB |
| EP-02 | PA-02-05 Lớp API chung: 1 route gọi 1 hàm, ánh xạ mã lỗi sang HTTP | Issue | ADR-001, _common §API, E-SYS-01 | PA-01-02 | DevB |
| EP-02 | PA-02-06 Chống gửi trùng dùng chung bằng request_dedup | Issue | DB-02 §5, TRADE_CONFIRM 4.1 | PA-01-07 | DevB |
| EP-02 | PA-02-07 Ghi business_events dùng chung + bật Realtime theo kết luận spike | Issue | DB-02 §1 #14, ARC điểm mở rộng | PA-01-07, PA-01-03 | DevB |
| EP-02 | PA-02-08 Migration 013: RLS đọc theo vai trò thay chính sách đọc chung | Issue cha | DB-02 §3, DB-01 §5.3, DB-02 §4 bước 8 | PA-01-05, PA-01-06 | DevB |
| EP-02 | PA-02-08a Hàm vai trò dùng trong RLS thay app_is_active_staff | Sub-issue | DB-02 §2.1, DB-01 §5.3 | PA-01-05, PA-01-06 | DevB |
| EP-02 | PA-02-08b Migration 013a: RLS đọc theo vai trò — profiles, participants, qualifications, lots, judgements, trades | Sub-issue | DB-02 §3, DB-01 §5.3, DB-02 §4 bước 8 | PA-02-08a | DevB |
| EP-02 | PA-02-08c Migration 013b: RLS đọc theo vai trò — bàn giao, chốt ngày, điều chỉnh, quy chế, thanh toán, 奨励金, audit, bảng mới | Sub-issue | DB-02 §3, DB-01 §5.3, DB-02 §4 bước 8 | PA-02-08a, PA-01-07 | DevB |
| EP-02 | PA-02-09 set_user_role nhận cờ 照合部門長, trả jsonb | Issue | DB-02 §2.2, PL-22, PL-17 | PA-02-03, PA-01-05, PA-02-01 | DevB |
| EP-02 | PA-02-10 Storage attachments: policy theo vai trò | Issue | API-FILE-01, DB-02 §3 | PA-02-08 | DevB |
| EP-02 | PA-02-11 Test quyền: RLS từng vai trò + hàm ghi từ chối sai vai trò, chưa AAL2 | Issue cha | DB-01 §5.3, ADR-006, E-AUTH-02, E-AUTH-03 | PA-02-01, PA-02-08 | QA |
| EP-02 | PA-02-11a Test RLS: ma trận vai trò × bảng cho quyền đọc | Sub-issue | DB-01 §5.3, ADR-006 | PA-02-08b, PA-02-08c | QA |
| EP-02 | PA-02-11b Test hàm ghi: từ chối sai vai trò và chưa AAL2, có audit | Sub-issue | ADR-005, ADR-006, E-AUTH-02, E-AUTH-03 | PA-02-01 | QA |
| EP-02 | PA-02-12 Job xóa request_dedup quá 30 ngày | Issue | DB-02 §1 #15 [GIẢ ĐỊNH 30 ngày] | PA-02-06, PA-01-03 | DevB |
| EP-03 | PA-03-01 create_participant trả jsonb, lỗi E-PTY-01/04 | Issue | SCR-020, DB-02 §2.2, E-PTY-01, E-PTY-04 | PA-02-04, PA-01-05 | DevB |
| EP-03 | PA-03-02 add_qualification: đúng căn cứ 許可/承認, chống trùng khoảng hiệu lực, 参加上限 | Issue | SCR-020, DB-02 §2.2, ADR-006, E-QUAL-05, E-QUAL-06, Q-26 | PA-03-01, PA-01-03, PA-01-05 | DevB |
| EP-03 | PA-03-03 change_qualification_status: chuyển trạng thái theo loại người tham gia | Issue | SCR-020 §6, API-PTY-03, FIG-004, FIG-010, E-QUAL-08, E-PTY-02, E-PTY-03 | PA-03-01, PA-01-05 | DevB |
| EP-03 | PA-03-04 Route API-PTY-01..03 | Issue | API-PTY-01, API-PTY-02, API-PTY-03 | PA-03-01, PA-03-02, PA-03-03, PA-02-05 | DevB |
| EP-03 | PA-03-05 UI SCR-020: danh sách + chi tiết, trạng thái tư cách, cảnh báo sắp hết hạn | Issue | SCR-020, WF-01 SCR-020, PL-09 | PA-03-04, PA-08-01 | DevB |
| EP-03 | PA-03-06 UI SCR-020: thêm tư cách, đổi trạng thái, hiện lỗi theo mã | Issue | SCR-020, WF-01 SCR-020 | PA-03-04 | DevB |
| EP-03 | PA-03-07 Test bảng chuyển trạng thái tư cách theo từng loại người tham gia | Issue | FIG-004, FIG-010, ADR-006 | PA-03-03 | QA |
| EP-04 | PA-04-01 register_lot: bên bán đã 市場登録, chứng từ 1 trong 2, lô trạng thái received | Issue | SCR-030, DB-02 §2.2, PL-20, E-LOT-03, E-LOT-04, E-LOT-05 | PA-01-05, PA-02-04 | DevB |
| EP-04 | PA-04-02 register_lot nhận client_op_id, operated_at cho đường offline | Issue | DB-02 §2.2, ADR-004 | PA-04-01, PA-02-06 | DevB |
| EP-04 | PA-04-03 record_judgement: received→inspected; sau 取引中 bắt lý do và audit riêng | Issue | SCR-032, DB-02 §2.2, PL-16, E-JDG-01, E-JDG-02 | PA-01-05, PA-02-04 | DevB |
| EP-04 | PA-04-04 Route API-LOT-01/02 + tải ảnh 伝票 | Issue | API-LOT-01, API-LOT-02, API-FILE-01 | PA-04-01, PA-04-03, PA-02-10, PA-02-05 | DevB |
| EP-04 | PA-04-05 UI SCR-030 (tablet): bên bán / 荷主, 送り状番号 hoặc ảnh | Issue | SCR-030, WF-01 SCR-030 | PA-04-04 | DevB |
| EP-04 | PA-04-06 UI SCR-032 (tablet): trạng thái lô, 目利き, lý do khi đã 取引中 | Issue | SCR-032, WF-01 SCR-032, FIG-011 | PA-04-04 | DevB |
| EP-04 | PA-04-07 Test register_lot và record_judgement: nhánh lỗi + chuyển trạng thái | Issue | SCR-030, SCR-032, E-LOT-03..05, E-JDG-01/02 | PA-04-01, PA-04-03 | QA |
| EP-04 | PA-04-08 Làm rõ với khách: Q-28 bước 公開, Q-36 chứng từ, Q-37 lô dư cuối ngày | Issue | REQ §8 Q-28, Q-36, Q-37 | — | PL |
| EP-05 | PA-05-01 Chốt giao dịch: kiểm tư cách bên mua tại lúc chốt theo căn cứ 許可/承認 | Issue | TRADE_CONFIRM 4.3, BR-PERM-01, ADR-006, E-QUAL-01, E-QUAL-02 | PA-03-03, PA-02-04, PA-01-05 | DevA |
| EP-05 | PA-05-02 Chốt giao dịch: kiểm 市場登録 bên bán lúc chốt, chép seller_id | Issue | TRADE_CONFIRM 4.3, FR-PARTY-02, E-LOT-04 | PA-05-01, PA-04-01 | DevA |
| EP-05 | PA-05-03 Chốt giao dịch: 参加上限 của 売買参加者 (theo giả định Q-26) | Issue | TRADE_CONFIRM 4.3, E-QUAL-03, Q-26 | PA-05-01 | DevA |
| EP-05 | PA-05-11 Chốt giao dịch: 卸売業者 không làm bên mua (theo giả định Q-27) | Issue | TRADE_CONFIRM 4.3, E-QUAL-04, Q-27 | PA-05-01 | DevA |
| EP-05 | PA-05-04 Chốt giao dịch: khóa lô, kiểm số lượng, trạng thái lô trading, chống trùng | Issue | TRADE_CONFIRM 4.2, TRADE_CONFIRM 4.4, TRADE_CONFIRM 4.5, BR-LOT-02, E-LOT-01 | PA-05-01, PA-02-06, PA-02-07 | DevA |
| EP-05 | PA-05-05 confirm_trade: kiểm dữ liệu nhập, lô phải của 業務日 hiện tại | Issue | TRADE_CONFIRM 4.1, TRADE_CONFIRM 4.2, API-TRD-01, E-TRD-01, E-TRD-02, E-TRD-03, E-LOT-02 | PA-05-04 | DevA |
| EP-05 | PA-05-12 record_seri_result: người xác nhận là tài khoản, giờ 落札 trong 業務日, 買出人 không vào せり | Issue | SCR-050, DB-02 §2.2, E-TRD-04, E-TRD-06, E-QUAL-07, Q-33 | PA-05-04 | DevA |
| EP-05 | PA-05-06 cancel_trade: trả jsonb, trả lại số lượng, không lùi trạng thái lô | Issue | API-TRD-03, DB-02 §2.2, PREMISE LAB-5 §2-2, E-TRD-05 | PA-02-04 | DevA |
| EP-05 | PA-05-07 Route API-TRD-01..03 | Issue | API-TRD-01, API-TRD-02, API-TRD-03 | PA-05-05, PA-05-06, PA-02-05, PA-05-12 | DevA |
| EP-05 | PA-05-08 UI SCR-040 相対取引の確定: bên bán, lý do chặn chi tiết | Issue | SCR-040, WF-01 SCR-040 | PA-05-07 | DevA |
| EP-05 | PA-05-09 UI SCR-050 せり結果入力: chọn người xác nhận, giờ 落札 | Issue | SCR-050, WF-01 SCR-050 | PA-05-07 | DevA |
| EP-05 | PA-05-10 Test tư cách lúc chốt: loại người tham gia × trạng thái × biên ngày hiệu lực | Issue | TRADE_CONFIRM 4.3, BR-PERM-01, ADR-006 | PA-05-01, PA-05-02, PA-05-03, PA-05-11 | QA |
| EP-06 | PA-06-01 record_delivery: ghi 引渡し theo số lượng còn lại, ngày nghiệp vụ lúc bàn giao | Issue | DELIVERY_RECORD 4.1–4.3, D3, E-DEL-01, E-DEL-02, E-TRD-01 | PA-01-06, PA-02-04, PA-02-06 | DevB |
| EP-06 | PA-06-11 record_delivery: ghi ngoại lệ (loại, lý do, người nhận, ảnh) | Issue | DELIVERY_RECORD 4.3, E-DEL-03, Q-32 | PA-06-01 | DevB |
| EP-06 | PA-06-12 record_delivery và confirm_receipt nhận client_op_id, operated_at (đường offline) | Issue | ADR-004 QĐ1, ADR-004 QĐ3, DB-02 §5 | PA-06-01, PA-06-04, PA-02-06 | DevB |
| EP-06 | PA-06-02 Đánh giá hoàn tất bàn giao (BR-DEL-03) và trạng thái lô 引渡し完了 | Issue | DELIVERY_RECORD 4.4, BR-DEL-03, SCR-032 §chuyển trạng thái lô | PA-06-01 | DevB |
| EP-06 | PA-06-03 Cảnh báo người mua hết tư cách lúc bàn giao, cho ghi ngoại lệ 資格失効 | Issue | PL-21, FIG-014, Q-25 | PA-06-01, PA-03-03 | DevB |
| EP-06 | PA-06-04 confirm_receipt 荷受け: đủ / thiếu / trả hàng; thiếu, trả tự sinh ngoại lệ | Issue | DELIVERY_RECORD 4.5, PL-06, API-DEL-02, E-DEL-04, E-DEL-05 | PA-06-01, PA-06-02 | DevB |
| EP-06 | PA-06-05 confirm_exception 例外を確定 (照合, AAL2) | Issue | DELIVERY_RECORD 4.6, PL-11, API-DEL-03, E-DEL-06 | PA-06-04, PA-02-01, PA-06-02 | DevB |
| EP-06 | PA-06-06 Route API-DEL-01..03 + ảnh bàn giao | Issue | API-DEL-01, API-DEL-02, API-DEL-03, API-FILE-01 | PA-06-01, PA-06-04, PA-06-05, PA-02-10, PA-06-02, PA-06-03, PA-06-11, PA-02-05 | DevB |
| EP-06 | PA-06-07 UI SCR-061 (tablet): 引渡し và 荷受け 2 bước, ngoại lệ, ảnh | Issue | SCR-061, WF-02 SCR-061 | PA-06-06 | DevB |
| EP-06 | PA-06-08 UI SCR-061: phần 例外を確定 cho 照合 | Issue | SCR-061, PL-11 | PA-06-06 | DevB |
| EP-06 | PA-06-09 Test luồng giao nhận: chia lần qua ngày đã chốt, thiếu → ngoại lệ → xác nhận → hoàn tất | Issue | D3, FIG-029, FR-DEL-05, PL-11 | PA-06-02, PA-06-05, PA-06-11 | QA |
| EP-06 | PA-06-10 Làm rõ với khách: Q-23 荷受け/引渡し, Q-25 tạm dừng, Q-32 danh mục ngoại lệ | Issue | REQ §8 Q-23, Q-25, Q-32 | — | PL |
| EP-07 | PA-07-01 settlement_precheck: giao dịch chưa hoàn tất, ngoại lệ, thao tác offline chưa gửi | Issue | DAY_CLOSE 4.2, API-STL-02, ADR-004 QĐ5 | PA-06-02, PA-01-07, PA-07-06 | DevA |
| EP-07 | PA-07-02 close_business_day: còn tồn thì bắt lý do, khóa ngày | Issue | DAY_CLOSE 4.1, DAY_CLOSE 4.3, E-DAY-02..05, BR-CLOSE-01 | PA-07-01 | DevA |
| EP-07 | PA-07-03 日報 (RPT-01) từ dữ liệu đã chốt, giá trị hiệu lực | Issue | DAY_CLOSE 4.4, API-RPT-01, NFR-PERF-02 | PA-07-02, PA-01-09, PA-07-08 | DevA |
| EP-07 | PA-07-04 CSV kế toán IF-ACC-01: bảng cột D.2 và dòng giao dịch đã chốt | Issue | DAY_CLOSE 4.4, API-RPT-02, PL-19, PL-05 | PA-07-02, PA-07-08 | DevA |
| EP-07 | PA-07-15 CSV kế toán: dòng điều chỉnh (ADJUSTED), dòng 保留 (HELD), cột thuế | Issue | DAY_CLOSE 4.4 cột 6–7, PL-19, consumption_tax_bp [GIẢ ĐỊNH] | PA-07-04, PA-07-08, PA-08-01 | DevA |
| EP-07 | PA-07-18 Job dựng 日報 + CSV khi chốt ngày: thử lại 3 lần, báo lỗi cho 照合 trong 5 phút | Issue | DAY_CLOSE 4.4, FR-NOTIFY-02, NFR-PERF-02 | PA-07-03, PA-07-15, PA-02-07, PA-01-03 | DevA |
| EP-07 | PA-07-19 Nhắc 10:30 khi ngày hôm qua chưa chốt | Issue | DAY_CLOSE 4.4-2 [GIẢ ĐỊNH], NFR-PERF-02 | PA-07-02, PA-01-03 | DevA |
| EP-07 | PA-07-05 Đo thời gian dựng 日報 với dữ liệu tải tham chiếu (trước 11:00) | Issue | NFR-PERF-02, RFP C.5 | PA-07-03, PA-07-04, PA-07-18 | QA |
| EP-07 | PA-07-06 request_correction: chỉ giao dịch ngày đã chốt, bắt chứng cứ, 1 đơn chờ mỗi giao dịch | Issue | CORRECTION_DECIDE 4.1, API-COR-01, E-COR-01, E-COR-02, E-COR-05, E-COR-09 | PA-02-04, PA-02-10 | DevA |
| EP-07 | PA-07-16 request_correction: kiểm mục và giá trị điều chỉnh | Issue | CORRECTION_DECIDE 4.1, E-COR-06, E-COR-10, E-COR-11 | PA-07-06 | DevA |
| EP-07 | PA-07-07 decide_correction: duyệt / từ chối / trả lại, người duyệt ≠ người lập | Issue | CORRECTION_DECIDE 4.2, API-COR-02, E-COR-03, E-COR-04, E-COR-08, E-COR-12 | PA-07-06 | DevA |
| EP-07 | PA-07-08 Duyệt điều chỉnh: tính delta và chọn ngày áp dụng (ngày đang mở, hoặc D+1 nếu đã chốt) | Issue | CORRECTION_DECIDE 4.3-1,3,4,5, ADR-003, CORRECTION_DECIDE §5 ca bắt buộc | PA-07-07 | DevA |
| EP-07 | PA-07-17 Duyệt điều chỉnh: cập nhật số lượng còn của lô, phát sự kiện cho 奨励金 | Issue | CORRECTION_DECIDE 4.3-2,6, E-COR-06, E-COR-07 | PA-07-08 | DevA |
| EP-07 | PA-07-09 resubmit_correction: gửi lại đơn bị trả lại | Issue | CORRECTION_DECIDE 4.4, API-COR-03 | PA-07-07 | DevA |
| EP-07 | PA-07-10 Route API-STL-01/02, API-RPT-01/02 | Issue | API-STL-01, API-STL-02, API-RPT-01, API-RPT-02 | PA-07-02, PA-07-03, PA-07-04, PA-02-05, PA-07-15 | DevA |
| EP-07 | PA-07-11 Route API-COR-01..03 + chứng cứ đính kèm | Issue | API-COR-01, API-COR-02, API-COR-03, API-FILE-01 | PA-07-06, PA-07-07, PA-07-09, PA-02-10, PA-07-08, PA-07-17, PA-07-16, PA-02-05 | DevA |
| EP-07 | PA-07-12 UI SCR-070 日次照合・締め: mục còn tồn, chốt có lý do, tải 日報 / CSV | Issue | SCR-070, WF-02 SCR-070 | PA-07-10 | DevA |
| EP-07 | PA-07-13 UI SCR-080 訂正申請・承認: chứng cứ, 3 kết quả, gửi lại | Issue | SCR-080, WF-02 SCR-080 | PA-07-11 | DevA |
| EP-07 | PA-07-14 Test ADR-003: ghi vào ngày đã chốt bị chặn + có log; điều chỉnh ra giá trị hiệu lực đúng | Issue | ADR-003, ADR-005, D2, FR-CORR-03 | PA-07-08, PA-02-04, PA-07-03, PA-07-17 | QA |
| EP-08 | PA-08-01 create_rule_version nhận bộ tham số jsonb, 税係数 khóa 110 | Issue | RULE_VERSION 4.1, PL-09, PL-14, E-RUL-04, D5 | PA-01-05, PA-02-04 | DevB |
| EP-08 | PA-08-02 approve_rule_version: người duyệt là 照合部門長, khác người lập | Issue | RULE_VERSION 4.2, RULE_VERSION 4.3, PL-22, E-RUL-01, E-RUL-06 | PA-08-01, PA-02-09 | DevB |
| EP-08 | PA-08-03 Duyệt 規程版: ngày hiệu lực phải sau hôm nay | Issue | RULE_VERSION 4.2, FR-INC-02, D6, E-RUL-02 | PA-08-02 | DevB |
| EP-08 | PA-08-04 Duyệt 規程版: tối đa 4 lần đổi mỗi năm (đếm theo giả định Q-30) | Issue | RULE_VERSION 4.2, NFR-OPS-02, E-RUL-03, Q-30 | PA-08-02 | DevB |
| EP-08 | PA-08-05 rollback_rule_version: tạo bản mới trỏ về bản cũ | Issue | RULE_VERSION 4.1, API-RUL-03, D5, E-RUL-05 | PA-08-02 | DevB |
| EP-08 | PA-08-06 取下げ bước 1: yêu cầu rút bản đã duyệt chưa tới ngày hiệu lực | Issue | RULE_VERSION 4.4, PL-13, API-RUL-04, E-RUL-07 | PA-08-02 | DevB |
| EP-08 | PA-08-12 取下げ bước 2: 照合部門長 duyệt rút bản | Issue | RULE_VERSION 4.4, PL-13, PL-22, API-RUL-05 | PA-08-06 | DevB |
| EP-08 | PA-08-07 Route API-RUL-01..05 | Issue | API-RUL-01..05 | PA-08-03, PA-08-04, PA-08-05, PA-08-06, PA-02-05, PA-08-12 | DevB |
| EP-08 | PA-08-08 UI SCR-100: danh sách bản, bộ tham số, trạng thái | Issue | SCR-100, WF-02 SCR-100 | PA-08-07 | DevB |
| EP-08 | PA-08-09 UI SCR-100: duyệt, rollback, 取下げ, số lần đổi còn lại | Issue | SCR-100, WF-02 SCR-100 | PA-08-07 | DevB |
| EP-08 | PA-08-10 Test 規程版: điều kiện duyệt, biên ngày hiệu lực, đếm 4 lần | Issue | RULE_VERSION, ADR-002, GOV-RULE-01 | PA-08-03, PA-08-04, PA-08-05, PA-08-06, PA-08-12 | QA |
| EP-08 | PA-08-11 Làm rõ với khách: Q-30 cách đếm 4 lần/năm, Q-24 締め解除 | Issue | REQ §8 Q-30, Q-24, PL-07 | — | PL |
| EP-09 | PA-09-01 奨励金: kiểm vai trò và định dạng kỳ YYYY-MM | Issue | INCENTIVE_CALC 4.1, E-INC-02, E-AUTH-03 | PA-02-01, PA-02-04 | DevA |
| EP-09 | PA-09-16 奨励金: chặn khi kỳ còn ngày nghiệp vụ chưa chốt [GIẢ ĐỊNH] | Issue | INCENTIVE_CALC 4.1-2, E-INC-03 [GIẢ ĐỊNH] | PA-09-01 | DevA |
| EP-09 | PA-09-02 奨励金: khóa kỳ khi 2 người tính cùng lúc | Issue | INCENTIVE_CALC 4.2 | PA-09-01, PA-09-16 | DevA |
| EP-09 | PA-09-03 奨励金: điều kiện 対象 — trả đủ và đúng hạn, không ân hạn, quá hạn = 0 | Issue | INCENTIVE_CALC 4.3-1, BR-INC-01 | PA-01-06 | DevA |
| EP-09 | PA-09-04 奨励金: chọn 規程版 theo ngày trả, không theo cuối kỳ | Issue | INCENTIVE_CALC §3, INCENTIVE_CALC 4.3-2, GOV-RULE-01, E-INC-01 | PA-09-03, PA-08-01 | DevA |
| EP-09 | PA-09-17 奨励金: gom theo (người tham gia, 規程版) — đổi bản giữa kỳ ra nhiều dòng | Issue | INCENTIVE_CALC 4.3-2, FR-AUDIT-03 | PA-09-04 | DevA |
| EP-09 | PA-09-05 奨励金: 料率 theo loại người tham gia | Issue | INCENTIVE_CALC §3, PL-09, Q-05 | PA-09-04, PA-09-17 | DevA |
| EP-09 | PA-09-06 奨励金: nhân 税係数 / 100 bằng số chính xác | Issue | INCENTIVE_CALC §3, PL-14, BR-INC-01 | PA-09-05 | DevA |
| EP-09 | PA-09-18 奨励金: làm tròn xuống yên một lần mỗi dòng (người, bản) | Issue | INCENTIVE_CALC §3 [GIẢ ĐỊNH], INC-EDGE-03, task-breakdown G-10 | PA-09-06 | DevA |
| EP-09 | PA-09-07 奨励金: ghi kết quả lần đầu, bỏ ghi đè của prototype | Issue | INCENTIVE_CALC 4.4, D1, FR-INC-03 | PA-09-02, PA-09-18, PA-01-06 | DevA |
| EP-09 | PA-09-08 奨励金: tính lại kỳ đã có kết quả → dòng 調整 ở kỳ sau | Issue cha | INCENTIVE_CALC 4.5, FR-INC-03, INC-EDGE-02, Q-31 | PA-09-07 | DevA |
| EP-09 | PA-09-08a Hàm: so kết quả đã lưu, ghi dòng 調整 khi có chênh lệch | Sub-issue | INCENTIVE_CALC 4.5-1..3 | PA-09-07 | DevA |
| EP-09 | PA-09-08b Test: tính lại kỳ N sinh 調整 ở N+1; tính N+1 lần đầu vẫn ra dòng 通常 | Sub-issue | INCENTIVE_CALC §5 Ca kiểm thử bắt buộc, INC-EDGE-02 | PA-09-08a | QA |
| EP-09 | PA-09-09 import_payments: nạp CSV 入金 từ kế toán | Issue | PL-12, API-STL-03, E-PAY-01, Q-34 | PA-01-06, PA-02-04, PA-02-01 | DevA |
| EP-09 | PA-09-10 Route API-INC-01, API-STL-03 | Issue | API-INC-01, API-STL-03 | PA-09-07, PA-09-08, PA-09-09, PA-02-05 | DevA |
| EP-09 | PA-09-11 UI SCR-090: tính kỳ, bảng kết quả có dòng 通常 / 調整 | Issue | SCR-090, WF-02 SCR-090 | PA-09-10 | DevA |
| EP-09 | PA-09-12 UI SCR-090: nạp CSV 入金, báo lỗi theo dòng | Issue | SCR-090 D, PL-12 | PA-09-10 | DevA |
| EP-09 | PA-09-13 Test vector 奨励金 của RFP: INC-EDGE-02, -03 và ca biên ngày hiệu lực | Issue | RFP C.3 DS-INC-EDGE-01, PREMISE LAB-5 §2-1 | PA-09-06, PA-09-08b, PA-09-18 | QA |
| EP-09 | PA-09-14 Làm rõ với khách: Q-38 ngưỡng INC-EDGE-01, Q-31 kỳ nhận chênh lệch, Q-34 CSV 入金 | Issue | PREMISE LAB-5 §2-1, Q-31, Q-34 | — | PL |
| EP-09 | PA-09-15 Đo thời gian tính 奨励金 1 tháng so với statement timeout | Issue | ADR-001 Cần kiểm tra, RFP C.5 | PA-09-07, PA-01-03 | QA |
| EP-10 | PA-10-01 Spike: IndexedDB + Service Worker trên trình duyệt tablet | Issue | ADR-004 Cần kiểm tra, NFR-COMP-01 | — | DevB |
| EP-10 | PA-10-02 Hàng đợi offline: 受付, 目利き, 引渡し / 荷受け / ngoại lệ kèm client_op_id, operated_at | Issue | ADR-004 QĐ1, ADR-004 QĐ2, PL-04 | PA-10-01 | DevB |
| EP-10 | PA-10-03 Mã hóa và xóa dữ liệu trên tablet khi đăng xuất | Issue | ADR-004 hệ quả, NFR-SEC-04 | PA-10-02 | DevB |
| EP-10 | PA-10-04 API-SYNC-01: gửi lại thao tác theo op, không trùng | Issue | API-SYNC-01, ADR-004, DB-02 §5 | PA-02-06, PA-04-02, PA-04-03, PA-06-01, PA-06-12, PA-06-11, PA-02-05 | DevB |
| EP-10 | PA-10-05 Kiểm giờ máy tablet lệch với server (E-SYNC-01) | Issue | E-SYNC-01 [GIẢ ĐỊNH], ADR-004 QĐ5 | PA-10-04 | DevB |
| EP-10 | PA-10-06 report_sync_status: tablet báo số thao tác chưa gửi | Issue | DB-02 §2.3, ADR-004 QĐ5, DB-01 §4.16 | PA-01-07, PA-02-04 | DevB |
| EP-10 | PA-10-07 UI tablet: trạng thái mạng và số thao tác đang chờ gửi | Issue | ADR-004, WF-00 §2 | PA-10-02 | DevB |
| EP-10 | PA-10-08 Test offline: mất mạng → ghi → có mạng → đồng bộ, không trùng, ngày đã chốt bị chặn | Issue | ADR-004, NFR-AVL-02 | PA-10-04, PA-10-05, PA-10-06 | QA |
<!-- BACKLOG:END -->

### 2.3 Phần spec LAB-4 chưa thành issue

| Phần spec | Vì sao chưa thành issue |
|---|---|
| 24 mã màn chỉ có ở danh sách (WF-00 §1): SCR-001/002, 003, 010–012, 024, 031, 034, 041/051, 042/043, 060, 062, 071, 110–112, 120, 121, 130, 140, 141 | LAB-4 chỉ thiết kế chi tiết 10 màn cốt lõi (PL-01). Chưa có wireframe / BM-51 thì chưa chia được task đủ nhỏ. Ngoại lệ: API hủy giao dịch (API-TRD-03, màn SCR-042) thuộc EP-05; hàm `set_user_role` (màn SCR-010..012) thuộc EP-02 vì EP-08 cần 照合部門長; SCR-002 xem L5-01. CSV kế toán (API-RPT-02) dùng ở SCR-070 nên thuộc EP-07; màn SCR-121 chưa thành issue |
| 12 báo cáo TBL-REPORT-01 (RPT-02..12) | Chưa có thiết kế báo cáo; chỉ có báo cáo ngày (API-RPT-01, GIỮ) |
| Chuyển dữ liệu (MIG-*), e-mail, thông báo | Không có detail design ở LAB-4 |
| `disputes` / SCR-071 | DB-02 §2.3: "chưa thiết kế" |
| Hàm xử lý thao tác offline bị từ chối (SCR-141) | DB-02 §2.3: ngoài 10 màn cốt lõi |
| Options OP1–OP5, gói upsale LAB-3 | Ngoài phạm vi hợp đồng (PREMISE LAB-4 §2) |
| Thời hạn lưu + job xóa `audit_logs`, `business_events` | DB-02 §6: chưa thiết kế (§4 G-09). `request_dedup` có giả định 30 ngày ở DB-02 §1 #15 → PA-02-12 |

## 3. Hạng mục chịu ràng buộc đặc thù của đề

### 3.1 完納奨励金 (bắt buộc theo đề) — EP-09

Không gộp thành "làm chức năng tính 奨励金". Mỗi biến / quy tắc là 1 issue, vì mỗi cái sai theo một cách khác nhau và có test riêng:

| Biến / quy tắc | Issue | Nguồn | Vì sao tách riêng |
|---|---|---|---|
| Kiểm vai trò + định dạng kỳ | PA-09-01 | INCENTIVE_CALC 4.1 | Nhánh lỗi đơn giản, tách khỏi quy tắc giả định |
| Chặn khi kỳ còn ngày chưa chốt (E-INC-03 [GIẢ ĐỊNH]) | PA-09-16 | INCENTIVE_CALC 4.1-2 | Tính trên kỳ còn ngày mở → số sai mà không ai biết; là giả định nên phải tắt được |
| Khóa kỳ khi 2 người bấm tính cùng lúc | PA-09-02 | 4.2 | Lỗi chạy song song, cần test riêng |
| Điều kiện 対象: trả đủ **và** đúng hạn, không ân hạn; quá hạn = 0 | PA-09-03 | 4.3-1, BR-INC-01 | Prototype chỉ xét ngày trả (sửa) |
| Chọn 規程版 theo ngày trả, không theo cuối kỳ | PA-09-04 | §3 | Prototype lấy theo cuối kỳ (sửa) |
| Gom theo (người, 規程版): đổi bản giữa kỳ ra nhiều dòng | PA-09-17 | 4.3-2 | Mỗi dòng phải truy được bản đã dùng (FR-AUDIT-03) |
| 料率 theo loại người tham gia | PA-09-05 | §3, PL-09 | Prototype một tỷ lệ chung |
| Nhân 税係数 110/100 bằng số chính xác | PA-09-06 | §3, PL-14 | Dùng float là lệch 1 yên |
| Làm tròn xuống **một lần** mỗi dòng (người, bản) | PA-09-18 | §3, INC-EDGE-03, G-10 | Làm tròn sai chỗ lệch 1 yên — lỗi khó thấy nhất; LAB-4 tự mâu thuẫn (G-10) |
| Ghi lần đầu: bỏ ghi đè, unique mới | PA-09-07 | 4.4, D1 | Prototype ghi đè (lỗi D1) |
| Tính lại → dòng 調整 ở kỳ sau | PA-09-08 (cha), PA-09-08a, PA-09-08b | 4.5, FR-INC-03, INC-EDGE-02 | Nhánh phức tạp nhất; kỳ nhận delta còn chờ Q-31 |
| Nạp CSV 入金 | PA-09-09 | PL-12, API-STL-03 | Định dạng chờ Q-34 |
| Route + màn SCR-090 | PA-09-10, PA-09-11, PA-09-12 | SCR-090 | UI tách khỏi logic |
| Test vector INC-EDGE-01..03 của RFP | PA-09-13 | RFP C.3 | QA làm riêng, đối chiếu kỳ vọng của khách; EDGE-01 đọc được 2 cách (§4 G-02) |
| Làm rõ Q-38, Q-31, Q-34 với khách | PA-09-14 | PREMISE §2-1 | Câu trả lời đổi công thức / kỳ nhận chênh lệch / định dạng nạp |
| Thời gian tính 1 tháng so với statement timeout | PA-09-15 | ADR-001 Cần kiểm tra | Tính cả tháng trong 1 hàm có thể vượt giới hạn |

### 3.2 Ràng buộc khác của Product A (bẫy LAB-1/LAB-4, cũng tách riêng)

| Ràng buộc | Issue | Vì sao tách riêng |
|---|---|---|
| 規程・料率 có phiên bản, lập ≠ duyệt, 照合部門長, 4 lần/năm | PA-08-01 … PA-08-06, PA-08-12, test PA-08-10 | Mỗi điều kiện chặn có mã lỗi riêng; 4 lần/năm còn chờ Q-30 |
| Kiểm 許可 / 承認 tại lúc chốt, cả bên bán lẫn bên mua | PA-05-01, PA-05-02, PA-05-03, PA-05-11, test PA-05-10 | Hai cấp tư cách khác căn cứ; kiểm sai thời điểm là lỗi pháp lý |
| Chốt 業務日 02:00, sau chốt chỉ điều chỉnh delta (D+1 khi ngày hiện tại đã chốt), 日報 trước 11:00 | PA-02-04, PA-07-02, PA-07-06, PA-07-16, PA-07-07, PA-07-08, PA-07-17, PA-07-18, PA-07-19, test PA-07-14 | Sửa trực tiếp ngày đã chốt là sai ADR-003 |
| 受付 · 荷受け · 引渡し là 3 nghiệp vụ | PA-04-01, PA-06-01, PA-06-11, PA-06-04, PA-06-05, PA-06-02, test PA-06-09 | Gộp lại thì mất KPI-05 và ngoại lệ 不足 / 返品 |
| 相対 là luồng chính, せり chỉ ghi kết quả | PA-05-04, PA-05-05, PA-05-12, PA-05-09 | Không sinh task "sàn đấu giá" |

## 4. Chỗ hở / mâu thuẫn của spec LAB-4 phát hiện khi break

| # | Spec | Chỗ hở / mâu thuẫn | Xử lý (AI đề xuất) |
|---|---|---|---|
| G-01 | DB-02 §2.1 `app_require_role`, ARC INT-03 | Bắt AAL2 (MFA) cho 照合 / 規程管理 / システム管理, nhưng màn SCR-002 多要素認証 không có thiết kế chi tiết → không có màn thì 3 vai trò này không thao tác được SCR-061 (例外を確定), 070, 080, 090, 100 | Sửa thiết kế: thêm issue tối thiểu đăng ký + xác minh TOTP → PREMISE §1 dòng 1 (L5-01, PL duyệt 2026-11-27); [#24](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/24) PA-02-02 |
| G-02 | INCENTIVE_CALC §3; RFP C.3 INC-EDGE-01 | Ca INC-EDGE-01: "tỷ lệ giao dịch ở đúng ngưỡng tối thiểu", kỳ vọng "áp đúng bản hiệu lực". Đọc được 2 cách: (1) có ngưỡng tỷ lệ giao dịch quyết định 奨励金 — LAB-4 không có; (2) ca biên ngày hiệu lực của 規程版 — LAB-4 đã có (`effective_from ≤ paid_date`) | Giả định → PREMISE §2 dòng 1 (L5-02, PL duyệt 2026-11-27); issue làm rõ [#123](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/123) PA-09-14 gửi Q-38 hỏi cả 2 cách; test cách (2) làm ngay, chỉ cách (1) để Blocked |
| G-03 | DB-02 §1 #16 ↔ ADR-004 QĐ5, DAY_CLOSE 4.2 | LAB-4 tự mâu thuẫn: DB-02 ghi `device_sync_status` "chỉ làm nếu PL giữ cảnh báo", nhưng ADR-004 QĐ5 đã chốt cảnh báo ở màn chốt ngày và DAY_CLOSE 4.2 đã đưa vào precheck | Hướng chốt → PREMISE §3 dòng 3: làm, theo ADR-004 |
| G-04 | DB-02 §6 | Hủy giao dịch có lùi trạng thái lô không: "[GIẢ ĐỊNH] không lùi; hỏi PL ở P7" — PL-11…22 không có quyết định này | Giả định → PREMISE §2 dòng 2 (L5-03, PL duyệt 2026-11-27); [#57](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/57) PA-05-06 |
| G-05 | DB-02 §4 bước 4 | Backfill "chỉ cần nếu giữ dữ liệu demo" — 2 phương án | Hướng chốt → PREMISE §3 dòng 1 |
| G-06 | ADR-001 hệ quả, DB-02 §4 | "Thư mục migration có CI" nhưng không nói công cụ | Hướng chốt → PREMISE §3 dòng 2 |
| G-07 | ADR-001, ADR-004, DB-01 §5, DB-02 §6 | 5 điểm LAB-4 ghi "Cần kiểm tra" (chưa xác minh trên Supabase): `btree_gist`, `security_invoker`, Realtime publication, statement timeout, IndexedDB trên tablet; thêm `pg_cron` cho job xóa `request_dedup` | Issue làm rõ (spike) [#13](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/13) PA-01-03, [#125](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/125) PA-10-01; xếp sớm trước các hàm phụ thuộc |
| G-08 | REQ-LAB4-01 §8 | 15 câu Q-23…Q-37 hạn trả lời 2026-12-10, rơi vào giữa Sprint 1 | Để mở: không chặn issue Sprint 1 (Sprint 1 làm nền); câu hỏi theo dõi ở issue làm rõ [#49](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/49) PA-04-08, [#73](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/73) PA-06-10, [#104](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/104) PA-08-11, [#123](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/123) PA-09-14 (nhãn `blocked-by-customer`). Theo dõi ở progress-report |
| G-09 | DB-02 §6 | Thời hạn lưu `audit_logs`, `business_events` và job xóa: "chưa thiết kế" | Để mở: cần thiết kế thời hạn lưu trước; không vào Sprint 1–2, ghi ở §2.3 |
| G-10 | INCENTIVE_CALC §3 ↔ 4.3-2 | §3 nói làm tròn "một lần ở tổng mỗi người", 4.3-2 nói 1 người dùng 2 bản trong kỳ thì ra 2 dòng — một người có 2 dòng thì không thể chỉ có 1 lần làm tròn | Giả định → PREMISE §2 dòng 3: làm tròn mỗi dòng (người, bản); [#113](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/113) PA-09-18 |

L5-xx = câu hỏi AI gửi PL trong LAB-5; câu trả lời ghi ở cột "PL quyết định" của PREMISE.md. Q-38 = câu hỏi mới gửi khách, nối tiếp Q-23…Q-37 của LAB-4.
