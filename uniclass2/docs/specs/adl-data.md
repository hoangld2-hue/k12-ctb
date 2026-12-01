# Schema dữ liệu gắn nhãn — bản review

DDL: [tagging-schema.sql](tagging-schema.sql) — MariaDB 10.5, InnoDB, utf8mb4. **Chưa chạy trên server nào.**

Các bảng nằm **cùng schema `educa_k12`**, tiền tố `k12_adl_`. Câu hỏi, môn dùng thẳng bảng có sẵn
(`k12_questions`, `k12_subjects`), trỏ bằng id — **không có khoá ngoại** tới các bảng `k12_*` có sẵn.

**Danh mục hai tầng KC → lỗi sai.** Bản trước có tầng *dạng bài* (KC skill, bảng `k12_adl_kc_skills`) giữa hai tầng này;
đã bỏ: dạng bài nay chính là KC (cùng mã), KC cũ không dùng nữa, câu hỏi gắn thẳng KC (`k12_adl_kc_labels`).

## Hai nguyên tắc

- **Danh mục dùng chung theo môn.** Không còn “danh mục của khoá”. KC, nhóm lỗi, loại quan hệ mang **môn**; lỗi sai
  thừa hưởng môn qua KC cha. Mã KC / lỗi sai duy nhất trên toàn danh mục; mã nhóm lỗi duy nhất trong một môn.
- **Nhãn gắn theo câu hỏi.** Hai bảng nhãn trỏ thẳng `k12_questions.id`; mỗi câu một bộ nhãn, dù câu xuất hiện ở
  bao nhiêu buổi / khoá.

## Sơ đồ

```mermaid
erDiagram
  k12_subjects ||..o{ k12_adl_kcs : "môn"
  k12_adl_kcs ||--o{ k12_adl_kc_prerequisites : "KC cần học"
  k12_adl_kcs ||--o{ k12_adl_kc_prerequisites : "KC tiền đề"
  k12_adl_kcs ||--o{ k12_adl_misconceptions : "KC cha"
  k12_subjects ||..o{ k12_adl_error_groups : "môn"
  k12_adl_error_groups |o--o{ k12_adl_misconceptions : "nhóm lỗi chính / phụ"
  k12_subjects ||..o{ k12_adl_relation_types : "môn"
  k12_adl_relation_types |o--o{ k12_adl_misconceptions : "loại quan hệ"
  k12_adl_misconceptions |o--o{ k12_adl_misconceptions : "lỗi gốc"
  k12_questions ||..o| k12_adl_kc_labels : "KC của câu"
  k12_questions ||..o{ k12_adl_option_labels : "lỗi của phương án sai"
  k12_adl_kcs |o--o{ k12_adl_kc_labels : ""
  k12_adl_misconceptions |o--o{ k12_adl_option_labels : ""
```

Nét đứt: trỏ bằng id tới bảng có sẵn, không có khoá ngoại.

## Bảng

| Nhóm | Bảng | Một dòng là | Khoá duy nhất |
| --- | --- | --- | --- |
| Danh mục | `k12_adl_kcs` | một KC, thuộc một môn | `code` |
| | `k12_adl_kc_prerequisites` | một quan hệ tiền đề: KC `prerequisite_kc_id` là tiền đề của KC `kc_id` | `kc_id, prerequisite_kc_id` |
| | `k12_adl_misconceptions` | một lỗi sai — đúng một KC cha, 0..1 nhóm lỗi chính, 0..1 nhóm lỗi phụ, 0..1 lỗi gốc (+ loại quan hệ) | `code` |
| | `k12_adl_error_groups` | một nhóm lỗi của một môn: chiến lược ưu tiên · áp dụng khi · đổi cách khi · thông tin PH · vai trò (`primary` / `secondary` / `none`) | `subject_id, code` |
| | `k12_adl_relation_types` | một loại quan hệ lỗi gốc của một môn (Tiền đề · Cùng bài & khác dạng · Cùng cách sai & khác bài) | `subject_id, code` |
| Nhãn | `k12_adl_kc_labels` | KC của câu (0..1 / câu) | `question_id` |
| | `k12_adl_option_labels` | lỗi sai của một phương án sai (0..1 / phương án) | `question_id, option_id` |
| View | `v_k12_adl_question_labels` | câu → mã KC, môn, trạng thái | |
| | `v_k12_adl_option_labels` | phương án sai → mã lỗi sai, mã nhóm lỗi, cờ `out_of_scope` | |

## Trạng thái một nhãn

| Ý nghĩa | Cách lưu |
| --- | --- |
| Chưa gắn | không có dòng |
| “Không có mục phù hợp” (một quyết định, duyệt được) | `is_none = 1`, `kc_id` / `misconception_id` NULL |
| Gắn một mục | `kc_id` / `misconception_id` có giá trị, `is_none = 0` |
| Nháp AI chưa ai đụng | `source = 'ai'`, `status = 'draft'`, `reviewed_by` NULL |
| Đã duyệt | `status = 'verified'`, `reviewed_by` = người duyệt; `is_bulk = 1` nếu qua “duyệt nhanh” |

## Ràng buộc

**CSDL tự giữ:**
- Mỗi lỗi sai đúng một KC (FK `NOT NULL`); nhóm lỗi tuỳ chọn (FK cho phép NULL).
- Mã duy nhất **không phân biệt hoa/thường** trong từng bảng — nhóm lỗi: trong từng môn (cột sinh `code_key = LOWER(code)` trên
  `utf8mb4_bin`) — `TĐ` và `TD` vẫn là hai mã, điều `utf8mb4_unicode_ci` không làm được.
- Mã chỉ gồm chữ, số, `.` `_` `-`, tối đa 64 ký tự (CHECK).
- Một KC không làm tiền đề của chính nó (CHECK); một cặp tiền đề chỉ ghi một lần (PK). Xoá KC thì các quan hệ
  tiền đề của nó xoá theo.
- Có giá trị thì không “none” và ngược lại; `is_bulk` chỉ đi với `verified` (CHECK).
- Một câu tối đa một KC; một phương án tối đa một lỗi sai (PK / UNIQUE).
- Nhóm lỗi phụ chỉ có khi có nhóm chính và khác nhóm chính; lỗi gốc và loại quan hệ có cả hai hoặc không cái nào (CHECK).

**Ứng dụng giữ thêm cho lỗi sai** (`errorLinkProblems` trong `catalog.ts`): vai trò của nhóm lỗi (nhóm `secondary` không
làm nhóm chính, nhóm `none` không gắn lên lỗi sai); lỗi gốc **không tự trỏ, không vòng** (kể cả qua nhiều bước) —
CHECK không đọc được dòng khác. Khi đồng bộ, lỗi gốc được đặt ở lượt thứ hai (sau khi mọi lỗi sai đã có id), và lỗi sai
sắp xoá được gỡ lỗi gốc trước khi xoá.

**Đã có bảng từ bản DDL trước?** Bản này thêm cột `k12_adl_error_groups.role`, ba cột
`secondary_error_group_id` / `root_misconception_id` / `relation_type_id` (kèm FK, CHECK) ở `k12_adl_misconceptions`,
bảng `k12_adl_relation_types`, và ba cột ở view `v_k12_adl_option_labels` — chạy `ALTER` tương ứng trước khi `tag:sync-db`.

**Ứng dụng giữ (CSDL không khai báo được hoặc cố ý không chặn):**
- `subject_id` / `question_id` trỏ đúng dòng có thật trong `k12_subjects` / `k12_questions` — **không có FK** tới bảng
  có sẵn. Câu bị xoá thì nhãn của nó còn lại (mồ côi); ứng dụng lọc hoặc dọn.
- Mã duy nhất **xuyên** hai bảng KC / lỗi sai — file xuất chỉ mang mã, một mã ở hai danh sách là mơ hồ.
- Nhóm lỗi của một lỗi sai **cùng môn** với lỗi sai (môn của KC ông) — FK không so được môn qua hai tầng.
- Quan hệ tiền đề **không có vòng** (A là tiền đề của B, B lại là tiền đề của A, trực tiếp hay qua nhiều bước) —
  kiểm khi thêm một cạnh: từ KC tiền đề đi ngược theo các cạnh hiện có, gặp lại KC cần học thì từ chối.
- Lỗi sai của phương án nên thuộc KC của câu — **cố ý không chặn**: đổi KC sau khi gắn thì nhãn lỗi
  được giữ và đánh dấu (`out_of_scope`), không tự xoá.
- Chỉ phương án **sai** của câu tính điểm mới có nhãn lỗi (đáp án đúng đọc từ `k12_questions.answers`).

## Các lựa chọn cần review

- **Kiểu cột nên khớp bảng gốc.** `subject_id`, `question_id` đang để `INT UNSIGNED`; nên cùng kiểu cột `id` của
  `k12_subjects` / `k12_questions` để phép nối không phải ép kiểu.
- **Không FK tới bảng `k12_*` có sẵn** (đã chốt) — giống các bảng `k12_*` hiện nay, và bảng gốc không bị ràng gì.
  Đổi lại: `subject_id` / `question_id` sai không bị chặn, câu bị xoá để lại nhãn mồ côi. FK **bên trong** các bảng
  `k12_adl_*` vẫn giữ.
- **Schema cố ý bỏ một phần dữ liệu app đang lưu.** Schema bàn giao chỉ giữ giá trị nhãn và trạng thái duyệt;
  phần còn lại ở lại app, hệ thống nhận sẽ không có các tính năng sau:
    - `revision` của câu → **chặn lưu đè**: hai người sửa cùng một câu thì người lưu sau thắng, trừ khi hệ thống
      nhận tự so `labelled_at`.
    - Đề xuất AI (mã, lý do, model, lúc nào) → **xem AI đã đề xuất gì** sau khi người duyệt chọn khác, và cột
      “chọn khác AI” ở thống kê người duyệt.
    - Nội dung câu lúc gắn (`snapshot`) → **cảnh báo câu bị sửa** sau khi đã gắn nhãn.
    - Khoá / buổi lưu gần nhất (`savedFrom`) → **xoá nhãn theo khoá**.
    - Người và lúc lưu câu lần cuối; nhật ký lượt chạy AI của buổi → **ai lưu gần nhất, lượt AI hỏng ở đâu**.
    - Xoá mềm mục danh mục → mục đã xoá là mất.
- **Nhãn trỏ tới id, không lưu mã.** Mã không đổi được sau khi tạo; mục đang được nhãn dùng thì không xoá được
  (FK RESTRICT) — gắn lại các câu đó trước.
- **KC chỉ mang môn, không mang lớp** — một KC dùng được cho mọi lớp (ví dụ “so sánh số” lớp 2→5).
- **`option_id` là VARCHAR**, chuẩn hoá thành chuỗi trước khi ghi — `answer_id` về cả dạng số lẫn chuỗi.
- **Người duyệt là chuỗi tên** (`VARCHAR(60)`) như hiện nay; có bảng người dùng thì đổi thành FK.
- **Thời điểm lưu UTC** (`DATETIME(3)`), khác giờ +07 các bảng `k12_*` đang dùng — chọn một quy ước cho cả schema.

## Bản lưu file hiện tại và quy tắc gộp

App lưu cùng phạm vi với schema này: danh mục **theo môn** (`data/tagging/subjects/<subjectId>/catalog.json`, nhóm lỗi
nằm trong đó) và nhãn **theo câu** (`data/tagging/subjects/<subjectId>/questions/<questionId>.json`) — mỗi file câu
tương ứng một dòng `k12_adl_kc_labels` cùng các dòng `k12_adl_option_labels` của câu đó. Chuyển sang CSDL không
phải gộp, nhưng **không phải chép nguyên**: file câu còn mang `revision`, `ai`, `snapshot`, `savedFrom`,
`updatedAt` / `updatedBy`, và file buổi mang `aiRuns` — những thứ schema cố ý bỏ (xem *Các lựa chọn cần review*).

Danh mục môn Toán (môn 7) đã chuyển từ `data/tagging/124/catalog.json` sang file của môn ngày 2026-10-26; bản cũ
nằm ở `data/tagging/124/_backups/2026-10-26T10-25-29-840Z-catalog-to-subject/`.

Dữ liệu cũ lưu theo buổi đã có câu mang hai bộ nhãn đã duyệt khác nhau (buổi 36628 khoá 346 và buổi 36631 khoá 349
dùng chung 20 câu, 5 câu khác nhau — ví dụ câu 489646, phương án 3: `L4-SH-12.a.E3` ở 346, `L4-SH-12.a.E1` ở 349).
**Quy tắc đã chốt** (`chooseLegacyLabels`, lệnh `tag:migrate-labels`): các bản cùng mã → một bản; khác mã → lấy theo
khoá ưu tiên, **346 trước 349**; khác mã mà không có khoá ưu tiên phân xử → dừng, không ghi gì. Bản bị bỏ vẫn còn
nguyên trong `_backups/…-labels-to-questions/` của từng khoá, kèm `chuyen-doi.json` ghi rõ câu nào giữ bản nào. Từ
đây câu đã gắn ở một khoá thì khoá khác không gắn lại.

## Đồng bộ JSON → CSDL

```bash
npm run tag:sync-db -- <subjectId>            # chạy thử: số dòng thêm / sửa / xoá từng bảng + vấn đề
npm run tag:sync-db -- <subjectId> --apply    # ghi, một transaction
```

Cần tạo bảng trước từ [tagging-schema.sql](tagging-schema.sql) (lệnh không chạy DDL) và một tài khoản ghi riêng
trong `.env.local` (`TAGGING_SYNC_DB_*`, xem `.env.example`). **Phản chiếu theo môn** (`db-sync-plan.ts`, có test):

- **Danh mục:** mục của môn khớp theo mã (không phân biệt hoa/thường) — có trong file mà chưa có trong bảng thì thêm,
  khác thì sửa, chỉ còn trong bảng thì xoá. `sort_order` là thứ tự trong file.
- **Nhãn:** câu có trong file của môn thì khớp đúng file; câu không còn trong file của môn nào thì xoá nhãn; câu
  thuộc môn khác thì không đụng. Tất cả nhãn được đẩy lên, cả nháp lẫn đã duyệt.
- **`k12_adl_kc_prerequisites` không bao giờ bị ghi** (app chưa có tiền đề); xoá một KC thì quan hệ tiền đề của nó
  xoá theo CASCADE như schema quy định.
- **Có vấn đề thì không ghi gì:** mã KC / lỗi sai đã có ở môn khác, nhãn dùng mã không có trong danh mục,
  giá trị dài quá cột, hay xoá một mục mà câu của môn khác còn dùng. Lúc `--apply`, bảng được đọc lại có khoá dòng
  và kế hoạch lập lại trong cùng transaction.
