# Vietnamese conventions and the printed-page checklist

Rules every document type shares. The tools accept a breach of most of them without an error: the page is wrong, not the
call. So write them right, then look at the page with `review_project`.

## Numbers, maths, units

| Write | Prints | Rule |
|---|---|---|
| `$x = 3{,}5$` | x = 3,5 | Decimal comma inside maths is `{,}`; `$3,5$` prints "3, 5" with a space. Plain text: "3,5". |
| `$5\ \text{cm}$`, `$9{,}8\ \text{m/s}^2$` | 5 cm, 9,8 m/s² | Units upright in `\text{}` after `\ `. `numeric_answer` has no unit: "2,5". |
| `$\mathrm{CO_2}$`, `$\mathrm{H_2SO_4}$` | CO₂ | Chemistry in `\mathrm{}`; no Unicode ₂ ² (they print in an odd font). |
| `$(-1; 3)$`, `$[2; +\infty)$`, `$\{1; 2\}$`, `$A(1; -2)$` | | Intervals, sets and coordinates separate by `;` in Vietnamese. |
| `$25^\circ\mathrm{C}$`, `$\widehat{ABC} = 30^\circ$` | 25 °C | |
| `5%` | 5% | Do not escape `%`. |
| `$y_{\text{CĐ}}$` | y_CĐ | Vietnamese letters in maths go inside `\text{}`. |

- Every variable, index, exponent, symbol and number-with-unit in `$…$`; a bare `x^2` prints "x^2".
- A formula alone on its line is a `math` block. `\frac` in a sentence, `\dfrac` only in a `math` block.
- JSON doubles every backslash: `"\\frac"`, `"\\text"`. A single `\f`, `\t`, `\n` becomes a control character and the
  formula breaks.
- Never two literal `$` in one text (prices): write "5 USD" / "50 000 đồng".
- Only LaTeX maths goes in `$…$`. No `\hspace`, `\hfill`, `\_`, `\makebox`, `\hline` (in a formula), `tikzpicture`,
  exam-package macros (`\begin{ex}`, `\choice`, `\loigiai`): figures are `draw_figure`, blanks are dots "……".

## Points and scoring

- `points` is a number (0.25, 0.5, 1); the editor prints "Câu 1 (0,5 điểm)" itself. Never type points or "Câu 1" in a text.
- In headings, instructions and rubrics write the Vietnamese way: "3,0 điểm", "0,25 điểm"; inside a step "(0,25 đ)" is
  accepted. Part totals with one decimal ("1,0 điểm"), the paper total 10.
- Points of the questions add up to the header's `total_points` and to each part heading.
- Đúng/sai keys: "a) Đ, b) S, c) Đ, d) S"; multiple choice: a capital letter "B".

## Text, dates, capitalisation

- Vietnamese with full precomposed diacritics, SGK terminology. No Cyrillic or Greek look-alikes (`а е о р с` for
  `a e o p c`): one such character changes the font of the whole document.
- School-paper capitals: header names "TRƯỜNG THPT …", "SỞ GD&ĐT …"; titles "KIỂM TRA GIỮA HỌC KÌ I", part headings
  "PHẦN I. TRẮC NGHIỆM". Normal headings and body: sentence case ("Tóm tắt lý thuyết").
- Dates: in a sentence or signature line `Hà Nội, ngày 05 tháng 02 năm 2027` (days below 10 and months 1–2 get a 0);
  in tables `05/02/2027`; năm học "2026–2027" with an en dash. Check a weekday against its date. Never invent a date, a
  school year, a Sở or a mã đề: ask, or leave a marked blank.
- Markup: `**bold**`, `*italic*`; `***x***` is not supported; bold around a formula (`**$x$**`) loses the bold.
- Do not type what the editor prints: "Câu 1", "A.", "a)", "Định nghĩa 1", "Hình 1", list bullets "-", "•", "1.".
- One language per document; set `language` before writing questions (it chooses Câu/Đúng/Sai/Lời giải).

## Checklist: what the reviewer must catch on the printed pages

Run `review_project` (teacher pages) and `review_project {audience: "student"}` (student pages) and go down this table.

| Symptom on the page | Cause | Fix |
|---|---|---|
| "Câu 1. Câu 1." or "A. A." | label typed in the text | `edit_text` the typed label away |
| "x^2", "a_1", "sqrt" as letters | maths outside `$…$` | `edit_text` to wrap in `$…$` |
| "3, 5" with a space | `3,5` inside maths | `edit_text` to `3{,}5` |
| "?hline", "?hspace", a missing formula | unsupported LaTeX command | rewrite without it (dots for blanks, `table` for rules) |
| formula reads "rac", "ext", "eq" | single backslash in JSON | `update_block` with doubled backslashes |
| a solution or "Đáp án" on the student pages | answer written as paragraph/callout/heading or in the question text | `delete_blocks` it; re-insert as `solution` / `answer_key` under its question |
| a solution under the wrong question | inserted after the wrong block | delete and re-insert with `after_block_id` = its question (or `question_id`) |
| a question shows no correct answer in the key | no `correct` choice / no `answer` | `update_block` the question with the checked answer |
| two choices marked, or a wrong one | `multiple_choice` with 0 or 2+ `correct` | re-solve; `update_block` with ONE `correct` (or `multi_select` if meant) |
| part totals ≠ header total | `points` missing or wrong | fix `points`; `update_block` the header's `total_points` |
| header shows an invented Sở, year or mã đề | values not from the person | remove the field or mark it blank, and say so |
| a tự luận with no room to write | `answer_lines` 0 or too few | `update_block` with `answer_lines` 6–8 |
| a handout twice as long as expected | default answer lines under each question | `answer_lines: 0` |
| a figure under the wrong exercise | drawn after the wrong block | delete and `draw_figure` again after its question |
| θ printed as ϑ, boxes instead of letters | font without the glyphs | `set_document_settings {font_family}` with a fuller font |
| a whole document in an odd font | one Cyrillic/Greek look-alike letter | find and retype the word |
| English labels on a Vietnamese paper (or the reverse) | `language` not set | `set_document_settings {language}` |
| a part heading split from its first question | page break falls between them | `page_break` before the heading (after the previous question's last answer block) |
| a page with a lone line or signature | spacing | remove a `page_break`, fewer `answer_lines`, or move the break |

The editor prints maths without `\limits` (it shows a grey box): write `\max_{[-1; 3]} y`, not `\max\limits_{[-1; 3]} y`.

**Fonts.** `font_family` takes the editor's fonts only (the tool refuses others: an unknown name used to print in the default
sans). For the Times look of official and school papers: `"Times New Roman"` (the editor prints its Times clone, TeX Gyre
Termes, with Vietnamese). Others: "Latin Modern Roman" (the classic maths look), "Noto Serif" (Greek, Cyrillic, IPA), "Be
Vietnam Pro", "EB Garamond", "Palatino", "Roboto"… (`get_document_settings` lists them).
