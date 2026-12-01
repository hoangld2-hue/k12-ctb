# Uniclass 2.0 – Câu tiến bộ (bối cảnh cho Claude Code)

## Sản phẩm
- Uniclass: Online Tutoring mô hình Big Class (lớp đông). Mục tiêu 2.0: sát sao từng học sinh như Small Class / 1-1.
- Đầu ra cốt lõi: **câu tiến bộ** = vòng học khép kín: "con vướng ở [KC]" → "cô đã…" → "con tự làm được".
  Số câu tiến bộ đạt chuẩn là North Star Metric (chỉ số định hướng cốt lõi). Gửi phụ huynh nằm ngoài phạm vi.
- Phase 1: pilot lớp Toán 4 CB, một chu trình hoàn chỉnh ở phạm vi hẹp; không có làn Giáo viên/TA và AI TA.

## Nhiệm vụ hiện tại
Mô tả **quy trình sinh câu tiến bộ** theo từng bước: luồng xử lý, input / output, thông tin dữ liệu, kèm quyết định đã chốt.
- **Nguồn chuẩn duy nhất: `docs/quy-trinh/tong-quan.html`** – trang HTML tự chứa, mở trực tiếp bằng trình duyệt.
  Tab: Bước 0 → 4 và "Quản lý câu tiến bộ". Mỗi tab: tóm tắt · sơ đồ chia làn (swimlane) có nút Tiếp/Trước · chi tiết
  Input / Xử lý / Output từng bước con · (tuỳ bước) timeline buổi học, bảng logic · thông tin dữ liệu · chỗ còn mở.
- Cách sửa nội dung: toàn bộ nội dung nằm trong mảng `STEPS` ở cuối file. Mỗi bước: `goal, actors, input, output, lanes,
  subs[] {id, lane, col, title, who, input, process, output, rules?, table?, tables?}, edges, fanIn?, fanOut?, exit?,
  timeline?, sections?, open, dataNote, groups, entities[], rels, flowData`. Cạnh đặc biệt: `'back'` (quay lại), `'skip'`
  (vòng qua). Màu 4 loại câu hỏi dùng hằng `QT`. Sau khi sửa, kiểm tra cú pháp: trích phần `<script>` ra file rồi `node --check`.
- Làm việc theo cách: soạn nháp một bước từ tài liệu → hỏi người phụ trách các chỗ mở → cập nhật trang. Ở mức **tổng quan**,
  không đưa dữ liệu mẫu chi tiết. Không còn mô phỏng bằng code.

## Quy ước thuật ngữ (dùng thống nhất trong trang)
- "Quan sát" (không dùng "Phát hiện"); "Can thiệp" (không dùng "Kê đơn"); "dữ liệu trả lời" (không dùng "dữ liệu làm bài").
- Learning Engine **trả** câu cho Hệ thống sản phẩm; Hệ thống sản phẩm **giao** câu cho học sinh.
- **Loại câu hỏi** (4 loại, mỗi câu đúng 1 loại): Buổi học · Xác minh · Can thiệp · Kiểm chứng.
- **Nhóm lỗi**: TĐ, QN, QT, TT (nguyên nhân) · N1, N2, N3, N5 (bước Newman) · SS, GĐ (trạng thái làm bài).
- **Tổ hợp lỗi**: mã chính (nhóm lỗi chạm mức Cao) ghép với nhóm lỗi khác trong nhật ký. Ca TT = TT · QT + TT · TT + TĐ.
- **Điểm chạm**: lúc Hệ thống sản phẩm hỏi Learning Engine "học sinh này có câu cho điểm chạm này không?".
- **Slot**: mỗi học sinh, mỗi buổi tối đa 1 xác minh hoặc 1 can thiệp.

## Kiến trúc hệ thống (đã chốt)
- **CMS**: kho gốc câu hỏi (`k12_questions` + cột loại câu hỏi mới) và danh mục / nhãn (`k12_adl_*`, xem `docs/specs/adl-data.md`).
  Đẩy theo lô qua API sang Learning Engine. Hệ thống sản phẩm lấy câu Buổi học từ CMS.
- **Hệ thống sản phẩm**: giao bài; hỏi Learning Engine tại các điểm chạm; gửi dữ liệu trả lời + trạng thái hiển thị về LPS.
  Không tự quyết can thiệp.
- **LPS**: chỉ thu thập, lưu nguyên vẹn, đẩy sang Learning Engine gần như tức thì. Không gắn KC, không phân loại, không kết luận.
- **Learning Engine**: ngân hàng câu hỏi; tra mã câu → KC, loại câu hỏi; chẩn đoán; quản lý ca, slot, A/B; trả câu tại điểm chạm;
  kiểm chứng; quản lý câu tiến bộ.

## Quyết định chính theo bước (chi tiết trong trang)
- **B0 Chuẩn bị học liệu:** Học liệu nhập danh mục, câu hỏi + loại câu hỏi, nhãn (AI gợi ý, người duyệt). Chỉ nhãn đã duyệt được dùng;
  nhãn `out_of_scope` bị bỏ; thứ tự KC theo `sort_order`; lỗi gốc nhiều tầng được hỗ trợ.
- **B1 Quan sát:** thu dữ liệu trả lời của cả 4 loại câu hỏi → LPS → Learning Engine; Learning Engine chuyển luồng theo loại câu hỏi.
  Dữ liệu Can thiệp và Kiểm chứng không vào Chẩn đoán.
- **B2 Chẩn đoán:** Chẩn đoán HT là **hộp đen** (hợp đồng vào/ra: `docs/specs/02a-chan-doan-dau-vao-dau-ra.md`). Chạy ngay khi có
  dữ liệu, input là toàn bộ lượt của học sinh trong cửa sổ nhật ký (+ lượt cả lớp để tính trung vị). Output = học sinh × KC ×
  nhóm lỗi được cộng điểm (chỉ từ lượt mới) → cộng vào **nhật ký nhóm lỗi** (khoá học sinh × câu; bằng chứng cũ mờ dần).
  Nhóm lỗi chạm Cao → suy tổ hợp → tổ hợp trong phạm vi (ca TT) thì khoá và tạo bản nháp câu tiến bộ; ngoài phạm vi thì không tạo.
  Thấp/Vừa → CANTHIEP7 (mỗi KC × nhóm lỗi hỏi tối đa 1 lần). Nghi GĐ → loại khỏi nhật ký, chờ lượt sau.
- **B3 Can thiệp:** chỉ CANTHIEP5 (game 60 giây cuối BTVN) và CANTHIEP6 (câu riêng game đầu giờ). B4 → gói 5; C3, C4 → gói 6;
  chưa đạt lần 1 đổi 5 ↔ 6. A/B theo học sinh, cố định, chia ở máy chủ; nhóm Đối chứng không nhận gói, kiểm chứng luôn, rồi câu
  tiến bộ Hủy. Tối đa 1 ca mở / học sinh. Trùng slot → ưu tiên can thiệp. Logic trả câu tại điểm chạm mô tả dạng chuỗi kiểm tra.
- **B4 Kiểm chứng:** mốc 1 (gói 6: BTVN buổi n; gói 5: buổi n+1), mốc 2 (n+2 nếu đủ D ngày, không thì n+3); chỉ mốc 2 là bằng chứng.
  Sai bất kỳ câu kiểm chứng nào = chưa đạt; đạt = đúng tất cả. Không mở ca khác. Kiểm chứng lại vẫn sai → Hủy câu tiến bộ.
- **Quản lý câu tiến bộ:** mỗi học sinh × KC tối đa 1 câu đang chạy; tạo bản nháp khi xác lập tổ hợp, chốt dần 3 mệnh đề
  (mỗi mệnh đề là chốt chặn cho bước sau); mệnh đề 1 chỉ là KC; mệnh đề 2 ghi mọi gói đã can thiệp; Học thuật duyệt; từ chối → Hủy.

## Còn mở
- B0: tên cột / mã giá trị loại câu hỏi; lịch chạy và định dạng API đẩy sang Learning Engine.
- B1: BTLT nằm ở thời điểm nào trong buổi.
- Câu tiến bộ: Học thuật duyệt từng câu hay theo lô; câu đã Hủy khi nào được mở câu mới.
- Các tham số cấu hình (ngưỡng, số câu, số ngày, tỉ lệ đối chứng…) – chưa có giá trị.

## Quy ước làm việc
- Trả lời tiếng Việt, ngắn gọn; thuật ngữ tiếng Anh có giải thích trong ngoặc.
- Không đưa dữ liệu thực tế (ngưỡng, số liệu cụ thể) vào tài liệu; để dạng tham số.
- Gặp mâu thuẫn giữa tài liệu: hỏi người phụ trách, ghi quyết định vào trang.

## Tài liệu
- `docs/quy-trinh/tong-quan.html` – **nguồn chuẩn**.
- `docs/specs/02a-chan-doan-dau-vao-dau-ra.md` – hợp đồng vào/ra Chẩn đoán HT. `docs/specs/adl-data.md` – schema dữ liệu gắn nhãn.
- Tài liệu gốc (chỉ để tham khảo, **có thể đã lỗi thời** so với trang): `docs/specs/00–03`, `docs/diagrams/`, `docs/project-knowledge/`.
- Nguồn Confluence (qua công cụ k12-kb): trang "3. CAN THIỆP" (198705180) và trang con CANTHIEP5/6/7, TỔNG HỢP;
  "Tài liệu nghiệp vụ Kiểm chứng CTB V1" (v3.9, người dùng gửi dạng PDF).
