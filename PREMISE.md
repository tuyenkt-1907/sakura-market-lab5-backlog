# PREMISE — Backlog LAB-5 khác bản LAB-4 ở đâu

> PL duyệt P1 ngày 2026-11-27. Bản LAB-4 gốc: bộ spec nộp ngày 2026-11-27 (không đưa lên repo này).
> "AI đề xuất" do AI soạn; "PL quyết định" do PL điền. Dòng nào PL chưa chốt thì chưa có hiệu lực.
> Số `#` là số issue trên GitHub Project.

## 1. Spec thêm / bỏ / sửa so với LAB-4

| # | Spec | Thêm/Bỏ/Sửa | Trước → sau | Vì sao | Issue | PL quyết định |
|---|---|---|---|---|---|---|
| 1 | SCR-002 多要素認証 (WF-00 §1) | Thêm (mức tối thiểu) | Chỉ có ở danh sách màn → 1 issue đăng ký + xác minh TOTP, không wireframe đầy đủ | Chỗ hở phát hiện khi break (task-breakdown G-01): `app_require_role` bắt AAL2 cho 照合 / 規程管理 / システム管理 (NFR-SEC-01) nhưng không có màn để đạt AAL2 → SCR-061 (例外を確定), 070, 080, 090, 100 không dùng được | [#24](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/24) PA-02-02 | L5-01: Duyệt theo đề xuất (2026-11-27) |

## 2. Giả định bổ sung

| # | Giả định | Chỗ spec / RFP để ngỏ | Ảnh hưởng tới issue / estimate | PL quyết định |
|---|---|---|---|---|
| 1 | [GIẢ ĐỊNH] INC-EDGE-01 là ca biên ngày hiệu lực của 規程版 (bản có hiệu lực đúng ngày trả được áp); bản này **không** có ngưỡng tỷ lệ giao dịch. Hỏi khách câu mới **Q-38** nêu cả 2 cách đọc | RFP C.3 INC-EDGE-01 nhắc "tỷ lệ giao dịch ở ngưỡng tối thiểu" + "áp đúng bản hiệu lực"; không quy tắc nào khác trong RFP định nghĩa ngưỡng; LAB-4 INCENTIVE_CALC §3 không có ngưỡng | EP-09: thêm 1 issue làm rõ [#123](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/123) PA-09-14; test ca biên ngày hiệu lực làm ngay. Nếu khách trả lời có ngưỡng → thêm 1–2 issue (đổi công thức + test) | L5-02: Duyệt theo đề xuất (2026-11-27) |
| 2 | [GIẢ ĐỊNH] Hủy giao dịch **không** lùi trạng thái lô; chỉ trả lại `available_qty` | DB-02 §6 ghi "hỏi PL ở P7" nhưng PL-11…22 không có quyết định | EP-05 issue hủy giao dịch [#57](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/57) PA-05-06: AC theo giả định này | L5-03: Duyệt theo đề xuất (2026-11-27) |
| 3 | [GIẢ ĐỊNH] 奨励金 làm tròn xuống một lần **mỗi dòng (người tham gia, 規程版)**; người chỉ dùng 1 bản trong kỳ thì đúng bằng "một lần mỗi người" của LAB-4 | LAB-4 INCENTIVE_CALC §3 (một lần mỗi người) mâu thuẫn với 4.3-2 (mỗi bản một dòng) — task-breakdown G-10 | [#113](https://github.com/tuyenkt-1907/sakura-market-lab5-backlog/issues/113) PA-09-18 tách riêng; test PA-09-13 có ca 1 người 2 bản. Hỏi khách kèm Q-38 | Duyệt theo đề xuất (2026-11-27) |

## 3. Hướng đã chốt

| # | Vấn đề | Các phương án ở LAB-4 | Phương án chốt (AI đề xuất) | Vì sao | PL quyết định |
|---|---|---|---|---|---|
| 1 | Nạp dữ liệu khi đổi cột (DB-02 §4 bước 4) | (a) viết `009_backfill` giữ dữ liệu demo; (b) bỏ backfill, chạy lại seed đã sửa | (b) Bỏ `009_backfill`; viết lại seed 004 theo cột mới | DB-02 §4: dữ liệu hiện tại toàn là mock (`004:1`). Bớt 1 file migration và test của nó | Duyệt theo đề xuất (2026-11-27) |
| 2 | Công cụ "thư mục migration có CI" (ADR-001 hệ quả) | LAB-4 không nêu công cụ. Có thể: (a) Supabase CLI migrations + CI dựng Postgres cục bộ chạy migration + test; (b) tiếp tục chạy tay trong SQL Editor | (a), xác minh bằng 1 spike ở Sprint 1 trước khi chuyển hết | Chạy tay là nguồn lỗi của LAB-2 (bài học: copy SQL làm vỡ chữ Nhật); DoD yêu cầu migration chạy được trên DB trống | Duyệt theo đề xuất (2026-11-27) |
| 3 | `device_sync_status` (DB-02 §1 #16) | LAB-4 tự mâu thuẫn: DB-02 §1 #16 "chỉ làm nếu PL giữ cảnh báo" ↔ ADR-004 QĐ5 + DAY_CLOSE 4.2 đã chốt cảnh báo ở màn chốt ngày | Làm, theo ADR-004 QĐ5 | ADR-004 là quyết định kiến trúc và DAY_CLOSE 4.2 đã dùng; dòng ở DB-02 là chỗ chưa cập nhật | Theo LAB-4, không cần hỏi |
| 4 | Offline tablet (ADR-004) có vào backlog không | ADR-004 thiết kế chi tiết; màn SCR-141 chỉ có ở danh sách | Có, thành EP-10; SCR-141 không vào | ADR-004 + PL-04 đã chốt phạm vi, đủ để chia task; SCR-141 chưa có thiết kế | L5-04: Duyệt theo đề xuất (2026-11-27) |
