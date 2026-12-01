# Thuật toán chẩn đoán HT — đầu vào và đầu ra

> Nguồn: do người dùng cung cấp (2026-12-01). Tài liệu này chỉ mô tả đầu vào (input) và đầu ra (output) của Chẩn đoán, chưa mô tả công thức. Mã nguồn gốc `src/server/reports/ht-scoring.ts` **không có** trong repo này
> và không tìm thấy trong các repo GitLab nội bộ đã đồng bộ. Chi tiết luật 1–6 chưa có văn bản.

Thuật toán: `HtScorer` trong `src/server/reports/ht-scoring.ts`.

Đây là hàm thuần: không đọc CSDL, không đọc file nhãn. Thuật toán chấm **từng học sinh độc lập**. Ngoại lệ duy nhất là
trung vị thời gian làm đúng của từng câu, được tính trên cả mẫu.

---

## Đầu vào

### 1. Câu hỏi — `HtQuestion[]`

| Trường | Ý nghĩa |
| --- | --- |
| `question_id` | Mã câu |
| `options[]` | `{ id, text, correct }`: các phương án, đánh dấu phương án đúng |
| `correct_answer` | Đáp án đúng dạng chữ (chỉ để hiển thị) |

### 2. Lượt làm — `HtResponse[]`

Thuật toán **chỉ dùng lượt đầu** (`first = true`) của mỗi cặp (học sinh, câu).

| Trường | Dùng cho |
| --- | --- |
| `profile_id`, `lesson_id` | Gom theo học sinh; xét gián đoạn theo từng buổi |
| `part` | `Quiz…` (trong buổi) hay `BTVN` |
| `question_id`, `position` | Câu nào, thứ tự trong bài |
| `answered` | Có trả lời không (để nhận ra bỏ trống) |
| `chosen_option_ids` | Phương án đã chọn, dùng để tra nhãn lỗi |
| `correct` | Đúng / sai |
| `start_at`, `submitted_at` | Sắp các lượt theo thời gian; đo thời gian nộp BTVN; phát hiện giờ nộp khuya |
| `question_duration_s` | Đo trả lời quá nhanh và làm đúng nhưng chậm |
| `sitting_id` | Một lần làm BTVN, để đo thời gian từ lúc mở tới lúc nộp |

### 3. Nhãn lỗi của phương án sai — `HtLabels`

Dạng `question_id → option_id → { loi, name, codes }`:

- `loi`: mã lỗi sai.
- `codes`: `[mã nhóm lỗi chính, mã nhóm lỗi phụ]`. Các mã có thể là TĐ, QN, QT, TT, SS, N1, N2, N3, N5.
- Phương án gắn "không có lỗi phù hợp" mang `loi = 'CPL'`, `codes = []`, và không được cộng điểm.
- Phương án chưa gắn nhãn không có mặt trong bảng, và cũng không được cộng điểm.

### 4. KC của câu — `kcQuestions`

Dạng `KC → [question_id…]`. **Thứ tự KC có ý nghĩa**: KC đứng trước là KC nền, được ưu tiên khi chọn KC cho BTVN.

### 5. Cặp lỗi gốc — `HtRoot[]`

Mỗi cặp là `{ child, root, relation }`, trong đó `relation` là một trong ba giá trị: *Tiền đề* · *Cùng bài, khác dạng* ·
*Cùng cách sai, khác bài*. Truyền danh sách rỗng thì thuật toán chỉ chạy luật 1–5.

Chuỗi nhiều tầng (A gốc B, B gốc C): đã được hỗ trợ (cập nhật 2026-12-02 theo người phụ trách).

### 6. Tham số — `HtConfig` (có mặc định)

| Tham số | Mặc định | Luật |
| --- | --- | --- |
| `fastSec` / `fastMin` | 1,2 s / 3 câu | Tín hiệu trả lời quá nhanh |
| `blankMin` | 2 câu | Tín hiệu bỏ trống |
| `btvnSec` | 60 s | Tín hiệu nộp BTVN quá nhanh |
| `lateFrom` / `lateTo` | 23h / 5h | Tín hiệu nộp khuya |
| `slowRatio` | 2 × trung vị | Làm đúng nhưng chậm thì TT +1 |
| `againN` | 2 câu | Điều kiện "đúng lại" |

---

## Đầu ra

### Kết quả một học sinh — `HtLearnerResult`

```ts
{
  profile_id: number,
  buoi: Array<{ lesson_id, day, signals: string[], excluded: boolean }>, // luật 1: tín hiệu gián đoạn từng buổi, buổi bị loại hay không
  kcs:  Map<KC, HtKcResult>,                                            // kết luận từng KC
  todo: string  // "KC1, KC2" | "Hỏi lại HS trước" | "Không giao thêm" — tối đa 2 KC cho BTVN tới, KC nền trước
}
```

### Kết luận một KC — `HtKcResult`

| Trường | Ý nghĩa |
| --- | --- |
| **`row`** | **Dòng kết luận** (xem bảng giá trị bên dưới) |
| `text` | Diễn giải, ví dụ “B2 (mã chính QN Vừa): đối chiếu, trực quan, giải thích lại khái niệm” |
| `why` | `{ n, main, sub }`: bước Newman, mã chính, mã phụ đã quyết định dòng |
| `score` | Mã → điểm (luật 2) |
| `main_cnt` | Số lần mỗi mã đứng ở vị trí nhóm chính, dùng để phá hoà |
| `again` | Các mã đã “đúng lại” (luật 4) |
| `n`, `n_ok` | Số câu được chấm, số câu đúng (không tính buổi bị loại) |
| `events[]` | Diễn giải từng lượt: câu, chọn gì, lỗi, cộng mã nào; có đánh dấu lượt mượn từ KC khác qua lỗi gốc (`cross`, `root_add`) và lượt đã gộp sang KC gốc (`merged_to`) |
| `unlabeled` | Số lượt sai vào phương án chưa có nhãn |
| `flags[]` | Chỗ luật còn mơ hồ, cần Học thuật xác nhận |
| `goc`, `row_before_goc`, `score_after_goc` | Luật 6: KC này là gốc hay con, dòng và điểm trước/sau khi gộp |
| `summary` | Một câu tóm tắt, ví dụ “KC: đúng x/y câu. QN 3 điểm (Vừa), …” |

### Giá trị của `row`

| Dòng | Khi nào |
| --- | --- |
| `A1` | Mọi buổi có câu của KC đều bị loại vì gián đoạn |
| `A2` | Không có mã nguyên nhân, nhưng SS ≥ 2 (nghi sơ suất) |
| `B1`–`B4` | Một mã chính ở mức Vừa (TĐ, QN, QT, TT); hoặc mã chính ở mức Cao nhưng không có mã phụ |
| `B5` | Không có lỗi nào được cộng điểm, tức là đã vững |
| `C1`–`C4` | Mã chính ở mức Cao và mã phụ ≥ Vừa |
| `D1` | Mới có 1 điểm, cần hỏi thêm 1 câu |
| `D2`–`D4` | Hai mã cùng ở mức Vừa |
| `E1`–`E7` | Bước Newman ≥ Vừa (bài lời văn), được ưu tiên trước mọi dòng khác |
| `AGAIN` | Đã đúng lại, chưa can thiệp, kiểm tra lại sau 7–10 ngày |
| `GOC` | Đã gộp vào can thiệp ở KC gốc, không chiếm suất BTVN |

Quy ước dùng trong bảng:

- **Mức độ:** 1 điểm là Thấp, 2–3 là Vừa, ≥ 4 là Cao.
- **Dòng chiếm suất BTVN:** B (trừ B5), C, D2–D4 và E.
- **Có KC ở dòng A1:** `todo` là “Hỏi lại HS trước”.

### Đầu ra chung cho cả lượt chạy

`rootWarnings: string[]`: các cặp lỗi gốc không dùng được. Ví dụ: chuỗi nhiều tầng, hoặc lỗi không xuất hiện trong các
câu đang chấm.
