# Recipe: worksheet (phiếu bài tập, phiếu học tập, bài tập về nhà, phiếu tiểu học)

When: a sheet the pupil writes on: tasks, room to write, answers kept for the teacher's copy.

## Settings

Decide (ask once only if missing and not inferable): môn, lớp, bài/chủ đề, số bài, one page or more, teacher copy wanted.

```json
{"language": "vietnamese", "paper_size": "a4paper", "margin": "2cm",
 "question_numbering": {"prefix": "Bài", "show_points": false}}
```
`font_size`: 13–14 pt for lớp 1–5, 12 pt above (take the exact value from `get_document_settings`). A phiếu học tập used
in class groups may keep `prefix: "Câu"`.

## Structure

1. Header: `exam_header` with `layout: "minimal"` (title + subject + the name/class/date lines) or `classic` when the
   school name must print (in the earlier app `minimal` did not print `school`: check the page). `exam_title`
   "PHIẾU BÀI TẬP TUẦN 8", `subject` "Toán 5 – Số thập phân", `show_student_name`, `show_class`, `show_date` true.
   Or, for a simple sheet, a `heading` level 1 + a paragraph "Họ và tên: …………… Lớp: ……".
2. Optional short reminder of the rule: `callout {kind: "tip", title: "Ghi nhớ"}` (a few lines, not a lesson).
3. Tasks, easy → hard, one idea per bài, each a `question` with the kind that fits:

   | Task | Block |
   |---|---|
   | Tính, viết số, trả lời ngắn | `short_answer` (`answer_lines` 1–2) |
   | Đặt tính rồi tính, bài toán có lời văn | `calculation` / `free_response`, `answer_lines` 4–6 |
   | Khoanh vào chữ đặt trước câu trả lời đúng | `multiple_choice`, ONE `correct` |
   | Đúng ghi Đ, sai ghi S (one statement) | `true_false` with `answer` |
   | Đúng/sai nhiều ý | `true_false_multi` |
   | Điền số / điền từ | `short_answer` with the gap as dots "……" in the text |
   | Bảng điền | the `question` (`answer_lines: 0`), then a `table` with `header` and empty `""` cells |
   | Nối cột | the `question` (`answer_lines: 0`), then a 3-column `table`: items, an EMPTY middle column, results |
   | Vẽ hình, đồ thị | the `question`, then `draw_figure` after it (skill texva-figures) |

4. After each task its `answer_key` (short result) and/or `solution` (steps); a `hint` (Gợi ý) when the pupil should see it.
5. A stretch task at the end under `heading` "Bài tập nâng cao" / "Vận dụng" if the class has a range.

## Rules that print right

- Never type "Bài 1." / "Câu 1." / "A." in a text: `prefix` prints the label and renumbers after a reorder.
- Instructions as verbs the pupil knows: Tính, Điền số, Nối, Khoanh vào, Viết, Sắp xếp, Đúng ghi Đ, sai ghi S.
- Every number in maths: `$35{,}6 + 7{,}48$`; a blank to fill is dots "……" outside the formula (`$67 + 25 =$ ……`) or
  `\square` inside it. Never `\_`, `\hspace`, `\hline`, `\makebox` (they print as "?hspace"/text).
- Vertical sums (đặt tính): leave room with `answer_lines`; do not draw them with `\hline` (prints "?hline").
- The answers go ONLY in `answer_key` / `solution` blocks: an answer written in a paragraph or a table cell prints on
  the pupil's sheet.
- A matching table lists the right column in a different order from the left; its key ("1 – c, 2 – a") goes in the
  `answer_key` under the question.
- A full name needs room ("Nguyễn Thị Phương Anh" is about 7 cm of line).
- One page: a full A4 at 14 pt / 2 cm margins is two pages. Knobs in this order: fewer `answer_lines`, `font_size` 13,
  `margin` 1.5cm, fewer tasks. The teacher copy is longer (solutions) and may take a second page.
- Every answer computed and checked before it goes in: a wrong key is copied for a whole class.
- Pictures: there are no stock images offline; a drawing is `draw_figure`, a photo is added by the person in the editor.

## Check before done

`review_project`: each key/solution linked to its task, the choices marked, the page count. Then
`review_project {audience: "student"}`: blanks and lines printed, no answer visible, name line on the page, empty table
cells still empty. Export `office_export {format: "pdf_student"}` (to print) and `{format: "pdf"}` (teacher).

Example: examples/worksheet.json — a Toán 5 phiếu bài tập on số thập phân: short answers, a choice, Đúng/Sai, đặt tính,
a fill-in table and a word problem with hint and solution.
