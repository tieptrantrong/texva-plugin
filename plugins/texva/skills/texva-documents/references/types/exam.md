# Recipe: exam (đề kiểm tra 15 phút / 45 phút, giữa kì, cuối kì, đề thi THPT 2025, ma trận, đáp án)

When: a timed paper that is graded: points per question, a header, an answer key for the teacher, a student copy.

## Settings

Ask once (one short numbered message) only if two or more of these are missing and cannot be inferred: môn, lớp, bài/chủ đề,
thời gian, format, số câu, mức độ (NB/TH/VD/VDC), đáp án/lời giải wanted. Otherwise state the assumptions and go on.

```json
{"language": "vietnamese", "paper_size": "a4paper", "margin": "2cm",
 "question_numbering": {"prefix": "Câu", "show_points": true}}
```
The ministry's own papers print no points per câu: when copying that look, `show_points: false` and put the points in the
part headings. To print "Bài 1." instead of "Câu 1.", change `prefix`. Numbering runs on across parts (Câu 1…22); there is
no setting here to restart it at each Phần.

## Structure

1. `exam_header` first. Values come from the person only (school, Sở/Phòng, năm học, mã đề): never invent a Sở, a year or
   a code; leave the field out, or use `classic` with just the school name. `layout`: `official` (Sở/Phòng left, kỳ thi
   right), `classic` (a school test), `minimal` (15-minute quiz), `graded` (Điểm | Lời phê box), `mc` (multiple-choice
   paper). Send `duration` as "90 phút"; `total_points` and `question_count` must match the questions.
2. Instructions (Hướng dẫn làm bài, the Phần II scoring rule) in the header's `note`, or one `paragraph` after it.
3. Each part: `heading` level 1, short (≤ ~45 characters), points in it: "PHẦN I. TRẮC NGHIỆM (3,0 điểm)". One level for
   all parts.
4. Each question, in this order: `question` → its figure (`draw_figure` with `after_block_id` = the question) →
   `answer_key` and/or `solution` → `rubric` (tự luận). Kinds by part:
   - Phần I trắc nghiệm: `multiple_choice`, 4 choices, ONE `correct`. Key: `answer_key {text: "B"}`.
   - Phần II đúng/sai: `true_false_multi`, 4 statements as `choices` (printed a) b) c) d)), `correct: true` on each TRUE
     one. Key: "a) Đ, b) S, c) Đ, d) Đ".
   - Phần III trả lời ngắn: `numeric_response`, `numeric_answer: "2,25"` (decimal comma, no unit), `answer_boxes: 4`.
   - Tự luận: `calculation` / `proof` / `free_response` with `answer_lines` 6–8 (fewer is too little room); the
     `solution` carries the steps, the `rubric` (with `points`) the step points: "Tính đúng $y'$: 0,5 điểm; …".
5. Ma trận / bản đặc tả only when asked: a `table` after a `page_break` at the end (or a separate document), header e.g.
   `["Chủ đề", "Nhận biết", "Thông hiểu", "Vận dụng", "Vận dụng cao", "Tổng"]`, counts that equal the paper's questions.
6. Mã đề (shuffled codes) exist only in the editor: the person uses **Xuất file → Mã đề**. No tool here shuffles; never
   shuffle or renumber by hand, never build a second document per code. Do it after the paper is final.

## Formats and scoring (THPT 2025, from Texva's own templates; the ministry's đề minh họa or the person's paper wins)

| Format | Phần I `multiple_choice` | Phần II `true_false_multi` | Phần III `numeric_response` | Time |
|---|---|---|---|---|
| Toán | 12 câu, 3,0 đ (0,25/câu) | 4 câu, 4,0 đ | 6 câu, 3,0 đ (0,5/câu) | 90 phút |
| Vật lí / Hóa học / Sinh học | 18 câu, 4,5 đ | 4 câu, 4,0 đ | 6 câu, 1,5 đ (0,25/câu) | 50 phút |
| Sử / Địa / GDKT-PL / Tin / CN | 24 câu, 6,0 đ | 4 câu, 4,0 đ | none | 50 phút |
| Ngoại ngữ | 40 câu | none | none | 50 phút |

Phần II is scored per ý: 1 ý đúng 0,1 · 2 ý 0,25 · 3 ý 0,5 · 4 ý 1,0 điểm per câu. Write that sentence in the
instructions. Traditional paper: trắc nghiệm + tự luận, total 10 (a split such as 4 / 6). Given counts but no points:
split to 10 and say so. 15 phút: 5–10 câu, one page, `minimal` header.

## Rules that print right

- Never type "Câu 1", "A.", "a)" or "(0,5 điểm)" in a text: the editor prints them ("Câu 1. Câu 1." otherwise).
- A solution is never a heading "Lời giải" + paragraphs or a callout: it prints on the student paper and is linked to
  nothing. Never put "Đáp án" in a question's text.
- Solve every question before writing it and again after (substitute the answer back). Distractors are the results of
  real mistakes (sign, forgot to square, wrong formula); no "tất cả đều đúng"; vary the correct letter.
- Đúng/sai: four statements testing four different ideas, a mix of true and false.
- Every symbol defined; no "như hình bên" without the figure right after the question.
- Easy → hard inside each part; a 20+ câu paper about NB 40 % · TH 30 % · VD 20 % · VDC 10 %.
- `\frac` inside a sentence; `\dfrac` only in a `math` block (it collides with the line above).
- A source paper without answers: leave `correct` unset and say so; never guess a key for a question you did not write.
- `page_break` only before a part heading or a tự luận question that would split, placed after the previous question's
  last answer block.

## Check before done

`review_project`: links (each key/solution under the right question), one correct choice per `multiple_choice`, points
that add up to `total_points`, solutions stored as plain text. Then `review_project {audience: "student"}`: every question
present, no solution/answer/rubric, the header and part headings on the pages, tự luận has its lines. Export
`office_export {format: "pdf"}` (teacher) and `{format: "pdf_student"}` from this ONE document.

Example: examples/exam.json — a 45-minute Toán 12 test in the 2025 shape (2 + 2 + 2 câu) plus a 6-point tự luận with
solution and rubric; total 10.
