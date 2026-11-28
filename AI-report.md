# Báo cáo dùng AI — LAB-5 (Product A)

AI dùng trong bài: Claude Code (model Opus) làm trợ lý chính, bộ skill Takumi (`tkm:*`), và các agent con chạy model Sonnet để chấm điểm hoặc review độc lập. Mọi bước theo một bộ prompt PL viết sẵn, chia P0–P7. Mỗi phần chạy xong thì dừng chờ PL duyệt rồi mới làm phần sau.

Nguyên tắc chung cho mọi bước:
- Tách rõ "AI đề xuất" và "PL quyết định". Câu hỏi cho PL đánh mã L5-xx; quyết định ghi ở cột riêng trong `PREMISE.md`.
- Mọi con số do script tính từ một nguồn (`backlog.json`, payload SWP, Project đọc lại), không gõ tay.
- Mỗi ràng buộc phải có nguồn trong spec/RFP. Không có nguồn thì gắn [GIẢ ĐỊNH] kèm câu hỏi Q-xx.

## 1. Skill và prompt cho từng việc

| Việc | Phần | Skill / agent / script | Prompt PL giao (tóm tắt đúng ý bản gốc) | Đầu ra |
|---|---|---|---|---|
| Đối chiếu đề với LAB-4, chia epic | P1 | Claude Code đọc specs LAB-4; 1 agent review độc lập | "Đọc lại specs LAB-4. §0 quy ước chia task (trần 1 issue, khi nào tách sub-issue, DoD). §1 danh sách Epic có truy vết file + mục; 完納奨励金 là epic riêng; có epic nền migration 006–014 + CI. §2 phần spec chưa thành issue và vì sao. §3 chỗ hở/mâu thuẫn LAB-4. §4 câu hỏi L5-xx cho tôi." | `PREMISE.md`, `task-breakdown.md` §1, §2.1, §4 |
| Break task chi tiết | P2 | Claude Code + script `check-and-render-backlog.py`; 1 agent review độc lập | "Break từng epic thành issue / sub-issue: ID, loại, tiêu đề, truy vết, AC kiểm chứng được (checkbox), phụ thuộc, nhãn, người phụ trách giả định. Chưa ghi SWP. Issue cha không chấm, SWP = tổng con. 完納奨励金 mỗi biến/quy tắc 1 issue, test biên riêng. Ghi vào `backlog.json` → script sinh bảng. Script kiểm ID duy nhất, phụ thuộc tồn tại, không vòng, có truy vết." | `backlog.json` (127 mục), `task-breakdown.md` §2.2, §3 |
| Tạo repo + GitHub Project | P3 | `gh` CLI + script idempotent `create-github-project-from-backlog.py`, cổng an toàn `check-public-repo-safety.py` | "Tạo repo public và Project thật bằng `gh`, chạy lại không tạo trùng (khóa = ID trong tiêu đề). Kiểm trước khi push: không file RFP / spec / xlsx, không chuỗi bí mật, không email cá nhân. Field: Status, Iteration, SWP, giờ ước lượng, giờ thực tế, Epic, người phụ trách giả định (single select, không gán tài khoản thật), Scope, Complexity. Kiểm lại bằng script." | Repo, Project #1, 137 issue có sub-issue |
| Chấm SWP | P4 | Skill **`tkm:estimate-swp`** (`--level medium --no-push-kpi`) → agent **`tkm:estimate-swp-worker`** (không có tool; 5 lô, tối đa 5 worker chạy cùng lúc; 5 sub-issue tách sau được chấm thêm 1 lô nhỏ) | "Chạy /tkm:estimate-swp trên GitHub Project vừa tạo. Skill chọn ≤ 5 issue đại diện → tôi review từng issue (mức khó → điểm SWP). Đặt file HTML vào `swp-report/`." | `swp-report/estimate-swp-report.html` (124 issue, 430 SWP) |
| Quy SWP ra giờ | P4 | Claude Code đề xuất 3 phương án, PL chọn | "Đề xuất cách quy SWP ra giờ: ước trực tiếp hay hệ số giờ/SWP. Nêu vì sao, quy tắc, cách áp nhất quán; căn cứ LAB-1 (1 ngày = 7 giờ, UT = 0,7 × Implement). Hỏi tôi chốt." | `estimate.md` §3: 2,5 giờ/SWP |
| Agent ghi SWP lên Project | P4 | Script `write-swp-and-hours-to-project.py` (gọi `gh project item-edit`), đọc lại sau khi ghi | "Script ghi SWP (đã review) + Scope + Complexity + giờ ước lượng vào field của từng issue trên Project. Đọc lại để kiểm: tổng trên Project = tổng trong payload HTML." | 522 giá trị field; đọc lại khớp 430 SWP / 1.075 giờ |
| So với LAB-1, viết estimate | P4 | Script `compare-lab1-estimate-with-lab5-epics.py`, `render-estimate-md-tables.py`; 1 agent review độc lập | "Viết estimate.md: đường dẫn HTML / issue mẫu (skill chấm · tôi chốt · lý do) / cách quy giờ / tổng theo epic / so với LAB-1 theo nhóm chức năng, cùng đơn vị giờ, ghi rõ đang so số nào." | `estimate.md` |
| Xếp sprint, gán Iteration | P5 | Script `plan-sprints-from-backlog.py`, `apply-sprint-plan-to-project.py` (GraphQL tạo field Iteration, thêm Status Blocked) | "Kế hoạch Sprint 1: chọn issue theo phụ thuộc + thứ tự migration, so capacity. Gán Iteration trên Project. Đường kế hoạch burndown theo ngày D1–D10." | 10 sprint; Sprint 1 = 15 issue / 51 SWP |
| Giả lập tiến độ, báo cáo | P5 | Script `build-sprint1-burndown-and-status.py` (vẽ burndown, sinh bảng, ghi Status + giờ thực tế lên Project); 1 agent review độc lập | "Giả lập tiến độ tới giữa sprint, ghi rõ SỐ LIỆU GIẢ LẬP. Cập nhật Status + giờ thực tế trên Project, issue Done thì đóng. progress-report.md gửi khách được: Iteration + khoảng ngày / trạng thái / burndown + giải thích lệch theo issue / rủi ro trễ (Issue · mốc · hành động · ai, khi nào), lấy từ Q-xx chưa trả lời, điểm cần kiểm tra, migration." | `progress-report.md`, `progress/sprint1-burndown.svg` |
| README, báo cáo AI, kiểm public | P6 | Script `render-readme-and-check-links.py` (mở mọi link README khi chưa đăng nhập, kiểm cặp #số–mã ở mọi file, kiểm tổng số giữa các file) | "README đủ 5 phần, bảng Spec → Epic lấy #số thật. AI-report lấy từ nhật ký AI. Chuyển Project sang public. Script kiểm link, #số, tổng số." | `README.md`, `AI-report.md` |

Cách skill chấm SWP chạy trong bài (để người đọc hiểu báo cáo HTML):
1. Đọc 137 issue bằng `gh`. Mỗi lệnh đọc qua cổng kiểm `tool_policy.py` của skill trước khi chạy.
2. `selection.py` loại 10 epic và 3 issue cha (không chấm trực tiếp), còn 124 issue lá.
3. 9 "context fact" có trích nguồn LAB-4 được gửi kèm cho worker, ví dụ "hàm Postgres SECURITY DEFINER trả jsonb {ok, code}".
4. Worker chấm Scope ∈ {1, 2, 3, 5, 8, 13} và Complexity ∈ {0, 1, 2, 3, 5, 8}. SWP tra từ bảng cố định của skill, không cộng hai trục.
5. Skill chọn 5 issue đại diện. PL review từng issue 2 vòng: chọn mức khó, rồi chọn điểm cụ thể.

## 2. Review output của AI

### 2.1 Ai review ở bước nào

| Bước | Người / agent review | Review cái gì |
|---|---|---|
| Sau P1, P2, P4, P5 và review chéo cuối P7 | Agent độc lập (Sonnet). Agent chỉ nhận file đầu ra và tài liệu gốc, không xem lý luận của AI chính | Tính lại số, đối chiếu mã truy vết với spec LAB-4, phụ thuộc, AC, giọng văn gửi khách, an toàn khi public |
| Mọi lần ghi lên GitHub | Script đọc lại (`verify-github-project-against-backlog.py`, bước đọc lại trong các script ghi) | Số item, đúng cha, đủ field, tổng SWP / giờ, Iteration, Status |
| Mọi lần push | Cổng `check-public-repo-safety.py` (đã thử âm: cài 3 lỗi, bắt đủ 3) | Loại file, email không phải noreply, khóa bí mật, mật khẩu demo, đơn giá, đoạn ≥ 25 ký tự trùng RFP |
| Cuối mỗi phần (P1–P6) | **PL** | Duyệt câu hỏi L5-xx, PREMISE, chia Dev, 5 issue đại diện SWP, hệ số giờ, cách tách issue lớn, capacity, nội dung báo cáo |

### 2.2 Lỗi của AI và cách xử lý

| Phần | Lỗi AI | Ai / cái gì bắt được | Xử lý |
|---|---|---|---|
| P1 | Coi 1 mâu thuẫn nội bộ LAB-4 (trạng thái đồng bộ thiết bị) là "chỗ hở chưa quyết", trong khi ADR-004 đã chốt | Review độc lập | Sửa G-03 thành "mâu thuẫn nội bộ, làm theo ADR-004" |
| P1 | Đọc hẹp quy tắc ca biên ngày hiệu lực (INC-EDGE-01), bỏ sót cách đọc thứ hai | Review độc lập | Ghi cả 2 cách đọc, thêm giả định PREMISE §2-1 + câu hỏi Q-38 cho khách |
| P1 | Thiếu chức năng gán vai trò / cờ trưởng bộ phận → epic 規程・料率版 không có người duyệt | Review độc lập | Thêm issue vào EP-02 |
| P1 | Đếm "20 màn" khi thực tế là 24 mã màn; viết "6/10 màn cốt lõi" khi chưa đếm | Review độc lập / AI tự kiểm | Đếm lại bằng grep, đổi thành danh sách cụ thể |
| P2 | Sót 8 mã lỗi nghiệp vụ, job 日報 thử lại + nhắc 10:30, 荷受け offline | Review độc lập đối chiếu bảng mã lỗi và 6 file TECH | Thêm issue/AC → backlog từ 108 lên 122 mục |
| P2 | ~15 phụ thuộc sai thứ tự (hàm viết trước migration cột nó dùng); 6 issue gộp nhiều hành vi | Review độc lập | Sửa phụ thuộc, tách issue; script kiểm vòng phụ thuộc chạy lại |
| P2 | AI không phát hiện LAB-4 tự mâu thuẫn về làm tròn 奨励金 | Review độc lập | Thêm G-10; PL chốt làm tròn mỗi dòng (PREMISE §2-3) |
| P3 | Lần viết đầu, chế độ chạy thử (dry-run) vẫn có nhánh gọi lệnh ghi | AI tự đọc lại trước khi chạy | Viết lại script trước lần chạy đầu |
| P3 | GitHub trả lỗi tạm thời giữa chừng, lần chạy 1 dừng | Script | Thêm thử lại 3 lần, chạy lại: 0 issue trùng, đọc lại 132/132 khớp |
| P4 | Worker chấm SWP bỏ sót issue và bịa một dòng giả (lô 2, 5); lô 3, 4 bị cắt cụt 2 lần | Validator của skill | Lô 2, 5: sửa 1 lần, đạt. Lô 3, 4: không lặp cách cũ, chia đôi 12 issue/lô, đạt ngay |
| P4 | Worker trả sai định dạng ở 12 dòng (thứ tự signature, kiểu dữ liệu, độ tin cậy) | Validator | Chuẩn hóa định dạng, **không đổi điểm**, ghi caveat trong HTML |
| P4 | Bước đọc lại báo sai "không khớp" vì `gh` trả tên field `sWP` chứ không phải `swp` | AI đối chiếu đầu ra `gh` | Sửa hàm lấy khóa, đọc lại khớp 430 SWP |
| P4 | estimate.md dùng số của bản 425 SWP cũ, cột "Lý do PL" chép lý do tiếng Anh của worker, ánh xạ LAB-1 lấy cả dòng chưa làm và sót 2 dòng, trích nguồn không tồn tại | Review độc lập | Sinh lại bảng bằng script, viết lại lý do PL, sửa ánh xạ → chênh LAB-1 −59,9 giờ (−6%) |
| P5 | Lần xếp lịch đầu để DevB rảnh nửa Sprint 1 → 11 sprint | AI xem tải từng người | Đổi cách xếp sang "issue bắt đầu được sớm nhất" → 10 sprint |
| P5 | Gõ tay sai 8 số issue trong bảng rủi ro và 2 con số SWP | Bộ kiểm cặp #số–mã | Sửa bằng script từ `github-issue-map.json` |
| P5 | Dự báo cuối sprint vượt sức làm thật (DevB 17,5 giờ trong 2 ngày); bản gửi khách lộ chữ "AI" và số nội bộ | Review độc lập | Tính lại dự báo: 3 issue / 14 SWP tràn sang Sprint 2; viết lại phần rủi ro |
| P5 | Issue "làm rõ với khách" xếp theo giờ công (D1–D3), không theo hạn khách trả lời | AI phát hiện khi giả lập | Ghi thành bài học trong `progress-report.md` (lỗi cách xếp lịch) |
| P6 | Bảng Spec → Epic in cột truy vết dạng list Python; ghi sai cách chia lô worker | AI tự đọc lại | Sửa script sinh bảng và câu mô tả |
| P7 | README sửa ở máy (kết quả kiểm ẩn danh) nhưng chưa push | Review chéo cuối (agent độc lập) | Push trước khi nộp |
| P7 | progress-report có 6 khối, không đúng 4 phần theo thứ tự đề | Review chéo cuối | Gộp đầu file + tóm tắt thành §1; kế hoạch D7–D10 thành mục con của §4 |
| P7 | Trần kích thước issue tự mâu thuẫn (SWP ≤ 8 nhưng ≤ 14 giờ, trong khi 8 SWP = 20 giờ); không nhắc 8 issue 15 giờ PL đã chấp nhận | Review chéo cuối | Đổi trần thành SWP ≤ 6, ghi ngoại lệ |
| P7 | Còn chữ "chờ L5-0x", "#số ở P3" sau khi PL đã duyệt; cột Issue / Xử lý chỉ có mã PA, thiếu #số; G-09 trỏ sai mục | Review chéo cuối | Sửa bằng `apply-p7-review-fixes.py`, #số lấy từ bản đồ issue (không gõ tay) |
| P7 | Ngày dạng "12/08" dễ đọc nhầm; thiếu chú giải cột Giờ ƯL / TT; dự báo #23 sát sức làm không nói ra; estimate và progress-report nói khác nhau về lúc kiểm rủi ro EP-05 | Review chéo cuối | Đổi sang ngày ISO, thêm chú giải, ghi rõ độ sát, thống nhất mốc theo #50 |
| P7 | Mô tả epic #1 trên GitHub còn câu "AI viết theo trí nhớ" | Review chéo cuối | Đổi thành "điểm LAB-4 ghi Cần kiểm tra" ở `backlog.json` và issue #1 |

Có 1 lần reviewer sai: reviewer P5 cho rằng hạn khách trả lời 2026-12-10 là giả định. Ngày này có trong danh sách câu hỏi của LAB-4, nên AI chỉ ghi thêm nguồn, không đổi nội dung.

## 3. Điểm đặc biệt

1. **Một nguồn, nhiều nơi hiển thị.** `backlog.json` là nguồn duy nhất. Bảng trong `task-breakdown.md`, issue trên GitHub, field Project và bảng trong `README.md` / `estimate.md` / `progress-report.md` đều do script sinh hoặc ghi, rồi đọc lại để so. Số gõ tay đã sai 2 lần (P4, P5), nên sau đó mọi bảng số đều chuyển sang sinh bằng script.
2. **Không để AI tự chấm rồi tự duyệt.** SWP do worker cô lập chấm (không có tool, chỉ thấy nội dung issue), PL duyệt 5 issue đại diện. Review mỗi phần do agent khác làm, không xem lý luận của AI chính.
3. **Issue lớn thì tách, không nâng hệ số giờ.** Hệ số 3,5 giờ/SWP làm 33 issue vượt trần 14 giờ/issue. PL chọn giữ 2,5 giờ/SWP và tách 2 issue lớn thành 5 sub-issue.
4. **完納奨励金 tách theo từng biến/quy tắc** (19 issue lá ở EP-09, mỗi biến có test giá trị biên riêng), không gộp thành một task "tính 奨励金".
5. **Repo public có cổng chặn trước mỗi lần push.** Cổng chặn file khách, đơn giá, mật khẩu demo, email cá nhân, và đoạn văn trùng RFP (so từng đoạn 25 ký tự). Người phụ trách là field giả định, không gán tài khoản GitHub của người khác.
6. **Giả lập ghi rõ là giả lập** ở đầu báo cáo, trên biểu đồ, trong README Project và trong bình luận khi đóng issue.
7. **Lệch so với prompt:** prompt yêu cầu burndown dạng PNG. Máy không có thư viện vẽ và bài không tải thêm gói, nên script vẽ SVG (GitHub hiển thị trực tiếp).

## Phụ lục: những gì chưa sửa sau review P7 (và vì sao)
- Số thập phân: phần chữ dùng dấu phẩy (127,5), một vài bảng sinh bằng script dùng dấu chấm (127.5). Không sai giá trị, nên giữ để không phải sinh lại toàn bộ bảng đã duyệt.
- Epic và issue cha không gán Iteration / người phụ trách: làm vậy có chủ ý (SWP, giờ là tổng của con), đã ghi ở `task-breakdown.md` §1.3.
