# Recipe: study materials (đề cương ôn tập, tóm tắt lý thuyết, chuyên đề, bài giảng in, bảng công thức)

When: material that is read and revised, not filled in: theory, worked examples, practice with hidden solutions.

## Settings

Decide: môn, lớp, bộ sách, chủ đề, and the shape (đề cương / tóm tắt / chuyên đề / bảng công thức). Facts come from the
person's text or the textbook they name; theory written from memory is said so in the answer. Never cite page, bài or
exercise numbers you cannot check.

```json
{"language": "vietnamese", "paper_size": "a4paper", "margin": "2cm",
 "question_numbering": {"prefix": "Câu", "show_points": false}, "section_numbering": false}
```
A one-page bảng công thức: smaller `font_size` (10 pt; not below 9) and `margin` 1.5cm. `two_column: true` packs more
inline formulas per page. A long chuyên đề may use `title`, `subtitle`, `author` and `show_title_page`.

## Structure

1. Title: `heading` level 1 (one only), then a `paragraph` "Toán 10 · Tài liệu ôn tập" (môn · lớp · purpose).
2. `heading` level 2 per part: "I. Tóm tắt lý thuyết", "II. Các dạng bài tập", "III. Bài tập tự luyện". With
   `section_numbering` off, type "I.", "1." yourself; with it on, never.
3. Theory: one `theorem` per definition / theorem / property (`env` definition|theorem|lemma|corollary|proposition|remark;
   the editor prints "Định nghĩa 1 (title)." itself: put only the name in `title`); one `callout` per
   cần nhớ (`important`), lưu ý (`note`), sai lầm thường gặp (`warning`); a `table` for a two-way comparison
   (a > 0 | a < 0, ưu | nhược); `math` blocks for the key formulas.
4. Per dạng: `heading` level 3 "Dạng 1. …", a short method in a paragraph or list, then:
   - a worked example everyone should read: `theorem {env: "example"}` with the solution in its `blocks`;
   - practice: `question` (`calculation`/`proof`/`short_answer`, `answer_lines: 0` in a handout) + `hint` (students see
     it) + `solution` (teacher only). 2–3 questions of rising difficulty per dạng.
5. Figures (parabola, variation, solids): `draw_figure` right after the paragraph or question that refers to it.

## Rules that print right

- The same file serves both copies: a solution in a `solution` block is hidden by `pdf_student`; a solution written in a
  `theorem` example or paragraph is printed for everyone. Choose on purpose.
- `answer_lines: 0` on every question of a handout: dotted lines double the length (3 questions ran to 2 pages).
- Bold around a formula loses the bold: `**$a>0$**` prints plain. Write "**Trường hợp** $a > 0$".
- Do not type the numbers the editor prints ("Định nghĩa 1", "Câu 1", "Hình 1").
- One heading level per kind of heading; do not skip levels (1 → 3).
- A bảng công thức: inline `$…$` formulas in `list` items (one formula per item), grouped by use under bold labels or
  level-3 headings; display `math` blocks are tall (about 16 mm each) and fill a page fast.
- Verify every formula by a number (vertex of $y = x^2 - 4x + 3$ is $(2; -1)$): a wrong formula is copied by the class.
- Intervals and points with `;`: $(-\infty; 2)$, $I(2; -1)$.

## Check before done

`review_project`: heading levels, every solution linked to its question, formulas typeset, page count (a one-page sheet
must be one page). `review_project {audience: "student"}`: theory, examples and hints present; no practice solution
visible. Export `office_export {format: "pdf_student"}` for pupils and `{format: "pdf"}` for the teacher, and say which
is which: the plain `pdf` prints every lời giải. Tell the person which parts came from their text and which you wrote.

Example: examples/study-materials.json — a đề cương ôn tập on hàm số bậc hai: definition, cần nhớ, a comparison table,
two dạng with a worked example and practice questions (hint + hidden solution), a common-mistakes callout.
