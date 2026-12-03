# Recipe: thesis and long report (khóa luận, luận văn, đồ án, báo cáo thực tập, sáng kiến kinh nghiệm, đề tài NCKH)
When: a long academic or professional document organised in chapters, with a title page and a reference list.

Ask once (skip when the brief covers it or says "just do it", then state assumptions): loại tài liệu, trường/khoa, tên
đề tài, tác giả (+ MSSV), người hướng dẫn, năm, the school's **quy định trình bày** (it overrides every default here), the
chapter outline (or offer one), length, the sources the person has. Order of work: settings → front matter → chapters
(one `insert_blocks` call per chapter, each after the previous one) → references → check.

## Settings
`set_document_settings {language: "vietnamese", paper_size: "a4paper", margin: "2.5cm", font_family: "Times New Roman",
font_size: "14pt", line_spacing: "1.5", section_numbering: true, show_title_page: true, title: "TÊN ĐỀ TÀI",
subtitle: "KHÓA LUẬN TỐT NGHIỆP\nKhoa … – Trường …", author: "Sinh viên: … – MSSV: …\nGiảng viên hướng dẫn: TS. …", date: "Hà Nội, 2027"}`.
Usual rules are left 35 mm (binding), right 20, top and bottom 20 mm, 13 pt: `margin` sets one value for all four sides and
13pt is not an allowed size, so use 2.5cm and 14pt (or 12pt) and tell the person to set the exact margins in the editor.

## Structure
1. Title page: from the settings above (`show_title_page`), not from blocks. Then the front matter, each on its own page
   (`page_break` before each): Lời cam đoan, (Lời cảm ơn, Danh mục từ viết tắt, Tóm tắt only if the person asked or has them).
   Danh mục từ viết tắt: a `table` with `header: ["Ký hiệu", "Ý nghĩa"]`.
2. Chapters: `heading` level 1 = chương, 2 = mục, 3 = tiểu mục. With `section_numbering` on, the editor numbers them:
   **never type "Chương 1", "1.1" or "I."** in the heading text. Body: a few substantial `paragraph`s per mục, not bullet lists.
   - Mở đầu: lý do chọn đề tài, mục tiêu, đối tượng và phạm vi, phương pháp, bố cục (matching the chapters really written).
   - Kết luận: answers the objectives one by one; hướng phát triển (kiến nghị for a sáng kiến kinh nghiệm).
3. Sáng kiến kinh nghiệm (the usual school form): Mở đầu (lý do, mục đích, đối tượng, phạm vi, phương pháp) · Nội dung
   (cơ sở lý luận · thực trạng · các giải pháp · hiệu quả, with the person's before/after figures in a `table`) · Kết luận và kiến nghị.
   Báo cáo thực tập: giới thiệu đơn vị thực tập · nội dung công việc · kết quả và bài học · kết luận.
4. Formulas: `math` blocks; tables of data: `table` with `header`; figures: `draw_figure` (skill `texva-figures`) right
   after the paragraph that refers to them.
5. Tài liệu tham khảo: at the end, `page_break`, then a bold `paragraph` "**TÀI LIỆU THAM KHẢO**" and an ordered `list`,
   one source per item, in the school's style (e.g. "Bộ Giáo dục và Đào tạo (2018), *Chương trình giáo dục phổ thông môn
   Toán*, Hà Nội."). Cite in the text by the item's number: "[1]", "[2, tr. 15]".
6. Phụ lục: a `heading` 1 "PHỤ LỤC" after the references; long listings in `code` blocks, questionnaires as lists or tables.

## Rules that print right
- Unnumbered titles (LỜI CAM ĐOAN, MỞ ĐẦU when the school does not number it, KẾT LUẬN, TÀI LIỆU THAM KHẢO): with
  `section_numbering` on, a `heading` gets a number. Write such a title as a bold `paragraph`, or as a heading and tell the
  person to switch its numbering off in the editor (a bold paragraph does not appear in the mục lục).
- One chapter per call keeps an error to one chapter; read `get_outline` after each and check the heading levels never jump
  (1 → 3).
- **Never invent** references, data, quotations, survey results or experiment numbers: mark what the person must supply
  `[CẦN BỔ SUNG: …]` and list it at the end. Cite only sources that exist and the person gave or confirmed; never invent
  authors, titles, years, DOIs or page numbers. Paraphrase and cite, never copy a source as original text.
- Formulas in `$…$` or `math`, decimal comma `{,}` in Vietnamese text.

## What the person does in the editor
The mục lục (table of contents), list of figures and tables, figure and table captions with automatic numbers ("Hình 2.1",
"Bảng 2.1"), the exact cover layout (logo, institution line, frame), exact margins and 13 pt, page numbers (front matter
in Roman numerals if the school asks), running headers, and automatic citations from a bibliography database. None of
these exist as blocks or settings here: say so and leave the place for them (e.g. a `page_break` where the mục lục goes).

## Check before done
`get_outline`: chapter order and levels as planned, no typed numbers in headings. `review_project`: no empty mục, every
"[n]" in the text has an item n in the reference list, every `[CẦN BỔ SUNG]` listed. Export `office_export {format: "pdf"}`;
`word` when the school wants Word; `latex_zip` for a LaTeX project.

Example: examples/thesis.json — the skeleton of a sáng kiến kinh nghiệm: Lời cam đoan, numbered chapters with mục, a before/after table with blanks, and the reference list.
