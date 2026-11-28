# Báo cáo tiến độ — Sprint 1 (Product A)

> **SỐ LIỆU GIẢ LẬP.** Dự án chưa chạy thật. Trạng thái, giờ thực tế và ngày xong dưới đây là kịch bản giả lập để luyện viết báo cáo (LAB-5). Kế hoạch (issue, SWP, giờ ước lượng, ngày dự kiến) là số thật của backlog.

## 1. Iteration và khoảng thời gian (giả lập)

| Mục | Nội dung |
|---|---|
| Iteration trên Project | **Sprint 1** — field `Iteration` của [GitHub Project #1](https://github.com/users/tuyenkt-1907/projects/1) |
| Khoảng thời gian sprint | 2026-11-30 (thứ Hai) → 2026-12-11 (thứ Sáu), 10 ngày làm việc D1–D10 |
| Mốc báo cáo (giả lập) | Hết ngày **D6 = 2026-12-07** |
| Đội | 1 PL + 2 Dev (DevA, DevB) + 1 QA. Sức làm issue 56h/người/sprint (10 ngày × 7h × 80%) |
| Kế hoạch toàn dự án | 124 issue, 430 SWP, 10 sprint (Sprint 10 kết thúc 2027-04-16) |
| Thuật ngữ | **SWP** (Standard Work Point): điểm khối lượng chuẩn của mỗi issue, 1 SWP ≈ 2,5 giờ. **EP-xx**: nhóm chức năng (epic). **PREMISE**: file tiền đề, ghi các giả định đã thống nhất. **D1…D10**: ngày làm việc thứ 1…10 của sprint |

### Tóm tắt tại D6

<!-- GEN:SUMMARY -->
Hết D6: xong **8 / 51 SWP** (kế hoạch tới D6 là 31 SWP, thiếu 23 SWP). Dự báo hết D10 còn **14 SWP** chưa xong, chuyển sang Sprint 2.
<!-- /GEN -->

- **Lệch do 2 nguyên nhân cụ thể, không phải do chậm đều:**
  - 4 issue "làm rõ với khách" (5 SWP) được xếp xong ở D1–D3, nhưng AC của chúng cần câu trả lời của khách, mà hạn trả lời ghi trong danh sách câu hỏi đã gửi khách là 2026-12-10 (D9). Lỗi nằm ở **cách xếp lịch**: lẽ ra phải xếp các issue này theo ngày khách trả lời, không theo giờ công.
  - Spike CI #11 PA-01-01 vượt 5,5h (18h so với 12,5h), làm chuỗi việc của DevA (PA-01-02 → 01-03 → 01-04 → 01-05) lùi khoảng 2 ngày.
- **Dự báo:** 3 issue (#15 PA-01-05, #24 PA-02-02, #137 PA-02-11b, tổng 14 SWP) tràn sang Sprint 2. Phần còn lại xong trong Sprint 1 nếu khách trả lời đúng hạn 2026-12-10.
- **Cần khách:** trả lời Q-23…Q-38 trước **2026-12-10** (danh sách ở §4, R1).

## 2. Trạng thái

Sprint 1 (15 issue). Mọi số được tính tự động từ kế hoạch và file giả lập (script trong thư mục `lab5-build` của nhóm, không gõ tay).

<!-- GEN:STATUS -->
| Trạng thái | Số issue | Tổng SWP | Giờ ước lượng | Giờ thực tế | Ghi chú |
|---|---|---|---|---|---|
| Done | 2 | 8 | 20.0 | 27.0 | cả 2 là spike, vượt tổng 7h (PA-01-01 +5,5h, PA-10-01 +1,5h) |
| In Progress | 2 | 11 | 27.5 | 18.0 | trễ 1–2 ngày so với kế hoạch |
| Blocked | 4 | 5 | 12.5 | 6.5 | chờ khách trả lời Q-xx, hạn 2026-12-10 |
| Todo | 7 | 27 | 67.5 | 0.0 | 3 issue dự báo tràn sang Sprint 2 |
| **Tổng Sprint 1** | **15** | **51** | **127.5** | **51.5** | |
<!-- /GEN -->

Ngoài Sprint 1: 109 issue còn lại ở trạng thái Todo, đã gán Iteration Sprint 2–10 trên Project.

### Chi tiết từng issue Sprint 1

Giờ ƯL = giờ ước lượng, Giờ TT = giờ thực tế (giả lập), Ngày KH = ngày dự kiến xong theo kế hoạch.

<!-- GEN:ISSUES -->
| Issue | Người | SWP | Giờ ƯL | Giờ TT | Ngày KH | Trạng thái D6 | Dự báo xong | Nguyên nhân lệch |
|---|---|---|---|---|---|---|---|---|
| [#49](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/49) PA-04-08 Làm rõ với khách: Q-28 bước 公開, Q-36 chứng từ, Q-37 lô dư cuối ngày | PL | 1 | 2.5 | 1.5 | D1 | Blocked | D9 | Đã gửi Q-28, Q-36, Q-37 ngày 2026-12-01; hạn khách trả lời 2026-12-10. AC cần câu trả lời nên không thể Done trước D9 |
| [#73](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/73) PA-06-10 Làm rõ với khách: Q-23 荷受け/引渡し, Q-25 tạm dừng, Q-32 danh mục ngoại lệ | PL | 2 | 5.0 | 2.0 | D2 | Blocked | D9 | Đã gửi Q-23, Q-25, Q-32 ngày 2026-12-01; chờ khách tới 2026-12-10 |
| [#104](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/104) PA-08-11 Làm rõ với khách: Q-30 cách đếm 4 lần/năm, Q-24 締め解除 | PL | 1 | 2.5 | 1.0 | D2 | Blocked | D9 | Đã gửi Q-30, Q-24 ngày 2026-12-01; chờ khách tới 2026-12-10 |
| [#125](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/125) PA-10-01 Spike: IndexedDB + Service Worker trên trình duyệt tablet | DevB | 3 | 7.5 | 9.0 | D2 | Done | D3 | Chưa có tablet thật của khách, thử trên trình giả lập iPadOS/Android, ghi lại để thử lại trên máy thật (+1,5h) |
| [#11](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/11) PA-01-01 Spike: chọn cách chạy migration bằng CLI + CI | DevA | 5 | 12.5 | 18.0 | D3 | Done | D4 | Spike CI vượt 5,5h: dựng Postgres cục bộ trong CI cần Docker, phải thử 2 cấu hình runner |
| [#123](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/123) PA-09-14 Làm rõ với khách: Q-38 ngưỡng INC-EDGE-01, Q-31 kỳ nhận chênh lệch, Q-34 CSV 入金 | PL | 1 | 2.5 | 2.0 | D3 | Blocked | D9 | Đã gửi Q-38 (mới) và nhắc Q-31, Q-34 ngày 2026-12-02; chờ khách tới 2026-12-10 |
| [#12](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/12) PA-01-02 Chuyển migration 001–005 vào thư mục CLI, CI chạy trên mỗi PR | DevA | 5 | 12.5 | 8.0 | D5 | In Progress | D7 | Bắt đầu trễ 1 ngày vì chờ kết luận PA-01-01 |
| [#126](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/126) PA-10-02 Hàng đợi offline: 受付, 目利き, 引渡し / 荷受け / ngoại lệ kèm client_op_id, operated_at | DevB | 6 | 15.0 | 10.0 | D5 | In Progress | D7 | Đúng tiến độ giờ, còn phần lưu lại khi tắt app |
| [#13](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/13) PA-01-03 Spike: xác minh btree_gist, security_invoker, Realtime, statement timeout, pg_cron | DevA | 3 | 7.5 | 0.0 | D6 | Todo | D9 | DevA còn bận PA-01-02 tới D7; 7,5h cần 1,5 ngày (5,6h/ngày) nên xong D9 |
| [#127](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/127) PA-10-03 Mã hóa và xóa dữ liệu trên tablet khi đăng xuất | DevB | 4 | 10.0 | 0.0 | D6 | Todo | D9 | Nối tiếp PA-10-02 |
| [#14](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/14) PA-01-04 Migration 006: enum mới + giá trị returned, withdrawn | DevA | 3 | 7.5 | 0.0 | D8 | Todo | D10 | Nối tiếp PA-01-03 |
| [#23](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/23) PA-02-01 app_require_role kiểm AAL2 cho settlement, rule_admin, sys_admin | DevB | 3 | 7.5 | 0.0 | D8 | Todo | D10 | DevB làm PA-10-03 (10h) ở D8–D9 trước; PA-02-01 (7,5h) chỉ còn khoảng 6,8h ở D9–D10 nên rất sát: nếu trễ thì tràn sang Sprint 2 |
| [#137](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/137) PA-02-11b Test hàm ghi: từ chối sai vai trò và chưa AAL2, có audit | QA | 4 | 10.0 | 0.0 | D9 | Todo | Sprint 2 | Cần PA-02-01 (xong D10) → tràn sang Sprint 2; QA dùng D7–D10 viết khung test |
| [#15](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/15) PA-01-05 Migration 007a: đổi tên rule_versions + cột mới nhóm người tham gia, lô | DevA | 5 | 12.5 | 0.0 | D10 | Todo | Sprint 2 | Dự báo tràn sang Sprint 2 do chuỗi DevA trễ 2 ngày |
| [#24](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/24) PA-02-02 Màn SCR-002 tối thiểu: đăng ký và xác minh TOTP | DevB | 5 | 12.5 | 0.0 | D10 | Todo | Sprint 2 | Dự báo tràn sang Sprint 2 do PA-02-01 lùi |
<!-- /GEN -->

## 3. Burndown

![Sprint 1 burndown](progress/sprint1-burndown.svg)

<!-- GEN:BURNDOWN -->
| Ngày | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | D9 | D10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Kế hoạch (SWP còn lại) | 51 | 50 | 44 | 38 | 38 | 27 | 20 | 20 | 14 | 10 | 0 |
| Thực tế | 51 | 51 | 51 | 48 | 43 | 43 | 43 |  |  |  |  |
| Dự báo |  |  |  |  |  |  | 43 | 32 | 32 | 20 | 14 |
<!-- /GEN -->

**Thực tế lệch kế hoạch ở đâu:**
- **D1–D3:** đường kế hoạch giảm 13 SWP, thực tế chỉ giảm 3 SWP (#125 PA-10-01 xong D3). Thiếu 10 SWP, chia đôi: 4 issue làm rõ với khách (5 SWP) đã gửi câu hỏi ngày 2026-12-01 và 2026-12-02 nhưng chưa Done được vì chờ khách; spike CI #11 PA-01-01 (5 SWP) xong D4 thay vì D3.
- **D4–D6:** kế hoạch giảm thêm 18 SWP, thực tế giảm 5 SWP. #12 PA-01-02 (CI) và #126 PA-10-02 (hàng đợi offline) đang làm, lùi về D7. #13 PA-01-03 (spike xác minh Supabase) chưa bắt đầu vì DevA còn bận CI.
- **Dự báo D7–D10:** D7 −11 SWP (CI và hàng đợi offline xong), D9 −12 SWP (khách trả lời nên 4 issue làm rõ xong, kèm #127 PA-10-03 và #13 PA-01-03), D10 −6 SWP (#14 PA-01-04, #23 PA-02-01). Dự báo đã tính theo sức làm 5,6h/người/ngày. Hết D10 còn 14 SWP chuyển sang Sprint 2.
- **Giờ thực tế:** 51,5h đã dùng. Hai spike vượt tổng 7h (#11 PA-01-01 +5,5h, #125 PA-10-01 +1,5h). Các việc khác đang đúng tiến độ giờ.

## 4. Rủi ro trễ tiến độ

| # | Rủi ro | Issue | Ảnh hưởng tới mốc nào | Hành động | Ai, khi nào |
|---|---|---|---|---|---|
| R1 | Khách trả lời Q-23…Q-38 sau 2026-12-10 | #49 PA-04-08, #73 PA-06-10, #104 PA-08-11, #123 PA-09-14 (đang Blocked). Kéo theo: #52 PA-05-03 (Q-26, Sprint 4), #118 PA-09-09 (Q-34, Sprint 3), #63 PA-06-11 (Q-32, Sprint 6), #96 PA-08-04 (Q-30, Sprint 7), #116 PA-09-08a (Q-31, Sprint 9) | Kết thúc Sprint 1 (2026-12-11): 5 SWP. Sprint 3–9: các hàm đang làm theo giả định trong PREMISE | Nhắc khách 2026-12-08. Họp Q&A 30 phút 2026-12-10. Câu nào chưa có trả lời thì làm theo giả định đã ghi trong PREMISE, tách phần phụ thuộc thành hàm riêng để đổi sau | PL — nhắc 2026-12-08, họp 2026-12-10 |
| R2 | Chuỗi nền DB/CI của DevA trễ 2 ngày | #11 PA-01-01 (vượt 5,5h), #12 PA-01-02, #13 PA-01-03, #14 PA-01-04, #15 PA-01-05 | Mọi hàm DB của EP-03…EP-09 cần migration 007 (#15). #15 tràn sang Sprint 2 thì Sprint 2 mất khoảng 1 ngày DevA | Đổi thứ tự: làm #13 PA-01-03 ngay sau #12 (đã theo dự báo). DevB không chờ CI: làm tiếp EP-10 (#127 PA-10-03). Nếu #12 chưa xong hết D7 thì PL xem lại phạm vi Sprint 2 | DevA — xong #12 trong 2026-12-08. PL — kiểm 2026-12-08 |
| R3 | Spike #13 PA-01-03 kết luận một tính năng Supabase không dùng được (`btree_gist`, `security_invoker`, Realtime, statement timeout, `pg_cron`) | #13 PA-01-03 → #29 PA-02-07 (Sprint 2), #34 PA-02-12 (Sprint 3), #36 PA-03-02 (Sprint 4), #19 PA-01-09 (Sprint 5), #80 PA-07-19 (Sprint 7), #79 PA-07-18 (Sprint 8) | Sprint 2–8: phải đổi thiết kế các issue trên, thêm issue mới | Có kết luận spike trước lập kế hoạch Sprint 2. Điểm nào không dùng được thì PL ghi vào PREMISE và tạo issue thay thế trước 2026-12-11 | DevA — kết luận 2026-12-10. PL — cập nhật backlog 2026-12-11 |
| R4 | Ước thấp EP-05 取引 / EP-07 照合: khối lượng hai nhóm này được ước với giả định tận dụng chức năng đã có ở bản prototype. Nếu phải làm lại nhiều hơn thì tăng tới khoảng 182h (so với ước lượng ở giai đoạn đề xuất) | EP-05: #50 PA-05-01 trở đi (Sprint 2–6). EP-07: #84 PA-07-07 trở đi (Sprint 3–8) | Kết thúc dự án (Sprint 10, 2027-04-16): nếu sai thì thiếu tới ~182h ≈ 1,6 sprint của 2 Dev | Khi xong issue EP-05 đầu tiên, so giờ thực tế với giờ ước lượng. Nếu vượt quá 30% (bằng mức dự phòng 30% của ước lượng giai đoạn đề xuất) thì chấm lại SWP của EP-05/EP-07 và xếp lại sprint | PL — cuối Sprint 4 (2027-01-22), khi #50 PA-05-01 Done |
| R5 | Ngày nghỉ chưa trừ trong kế hoạch (mọi sprint đang tính đủ 10 ngày): Tết Nguyên đán 2027 của đội phát triển rơi vào Sprint 6 (2027-02-08 → 02-19) [GIẢ ĐỊNH khoảng 5 ngày, cần xác nhận lịch nghỉ]; Tết Dương lịch 2027-01-01 rơi vào Sprint 3; nghỉ cuối năm (年末年始) phía khách cũng rơi vào Sprint 3, làm chậm trả lời câu hỏi và duyệt [GIẢ ĐỊNH lịch nghỉ của khách] | Sprint 3 (37 SWP) và Sprint 6 (42 SWP) theo kế hoạch | Sprint 6 mất khoảng một nửa sức làm, dồn khoảng 20 SWP sang Sprint 7–10 → kết thúc lùi khoảng 1 tuần | Lấy lịch nghỉ thật của đội và của khách, xếp lại lịch với sức làm Sprint 3, 6 giảm. Báo khách mốc mới trong báo cáo Sprint 2 | PL — 2026-12-11 |

### Kế hoạch D7–D10 để giảm trễ (giả lập)

Theo sức làm 5,6h/người/ngày.

| Ngày | DevA | DevB | QA | PL |
|---|---|---|---|---|
| D7 (2026-12-08) | Xong #12 PA-01-02 (CI, còn 4,5h) | Xong #126 PA-10-02 (còn 5h) | Viết khung test quyền cho #137 PA-02-11b | Nhắc khách các câu Q-23…Q-38. Kiểm R2 |
| D8 (2026-12-09) | #13 PA-01-03 spike Supabase | #127 PA-10-03 | Khung test | — |
| D9 (2026-12-10) | Xong #13 PA-01-03 → kết luận (R3); bắt đầu #14 PA-01-04 | Xong #127 PA-10-03 | Khung test | Họp Q&A với khách; đóng các issue làm rõ đã có câu trả lời |
| D10 (2026-12-11) | Xong #14 PA-01-04 | #23 PA-02-01 AAL2 | Khung test | Lập kế hoạch Sprint 2: chuyển #15 PA-01-05, #24 PA-02-02, #137 PA-02-11b sang; cập nhật backlog theo kết luận spike (R3) |
