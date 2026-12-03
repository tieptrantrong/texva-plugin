# Recipe: print products (giấy khen, giấy chứng nhận, thẻ tên, nhãn vở, thời khoá biểu, nội quy lớp học)
When: something a school prints, cuts or posts, where the page itself is the design.

Facts the person gives (names, class, year, achievement, who signs) go in as given; what is missing is `[CẦN BỔ SUNG: …]`,
listed at the end. Never invent a pupil's achievement, a rank or a class list. Be honest about the limits: these blocks
have no frame, no font size per line, no colour, no alignment and no picture. What can be done here is the content and
the grid; the look (big type, frame, logo, centring) is finished by the person in the editor.

## Settings
- Giấy khen / giấy chứng nhận, thời khoá biểu: `set_document_settings {language: "vietnamese", paper_size: "a4paper",
  orientation: "landscape", margin: "2cm", font_family: "Times New Roman", font_size: "14pt"}` (timetable: `margin: "1.5cm"`).
- Thẻ tên, nhãn vở: portrait A4, `margin: "1cm"`, `font_size: "12pt"`.
- Nội quy lớp học (poster): portrait A4 (or `paper_size: "a3paper"` for a bigger poster), `font_size: "20pt"` (the largest
  allowed), `line_spacing: "1.5"`, `margin: "2cm"`.
- `show_title_page: false` and `section_numbering: false` for all of them.

## Structure
1. **Giấy khen / chứng nhận** (one landscape page): `paragraph` "**TRƯỜNG …**\n*Năm học …*", `heading` 1 "GIẤY KHEN",
   `paragraph` "*Tặng học sinh*", `heading` 2 with the name, `paragraph` "Lớp … · Đã đạt danh hiệu **…** trong học kỳ …",
   then the signature `table` without `header`, 2 columns: `["", "*…, ngày … tháng … năm …*\n**HIỆU TRƯỞNG**\n\n\n\n**[CẦN BỔ SUNG: họ tên]**"]`.
   Many certificates: one page per pupil in the same document, `page_break` between them, the same wording, the names
   from the person's list.
2. **Thẻ tên / nhãn vở** (12 per A4): one `table` without `header`, 2 columns × 6 rows; the grid lines are the cut lines.
   Thẻ tên cell: "*Trường …*\n\n**NGUYỄN VĂN AN**\n\nLớp 3A · Năm học 2026 – 2027". Nhãn vở cell:
   "**NHÃN VỞ**\n**Môn:** …\n**Họ và tên:** …\n**Lớp:** …\n**Trường:** …". Generate the rows with a script from the class list
   (an odd last cell is `""`); one table per 6 rows with a `page_break` between tables, so no row splits across two pages.
3. **Thời khoá biểu** (one landscape page): `heading` 1 "THỜI KHOÁ BIỂU LỚP …", `paragraph` "*Học kỳ … · Năm học … · GVCN: …*",
   `table` with `header: ["Buổi", "Tiết", "Thứ Hai", "Thứ Ba", "Thứ Tư", "Thứ Năm", "Thứ Sáu"]` (add "Thứ Bảy" if the school
   teaches on Saturday), one row per tiết: "Sáng" in the first morning row and `""` in the others, the same for "Chiều";
   then a `paragraph` "*Áp dụng từ ngày …*".
4. **Nội quy lớp học**: `heading` 1 "NỘI QUY LỚP …", `paragraph` "*Năm học …*", an ordered `list` of 6–8 one-line rules (the
   person's rules, positive and short: "Giữ trật tự trong giờ học"), a closing bold `paragraph`.

## Rules that print right
- A table taller than the page may be cut or split: count the rows per page and put a `page_break` between tables yourself.
- Table cells hold text only: use newlines inside a cell for the lines of a tag or label.
- Empty timetable periods stay `""`: the timetable is the school's, not yours. Several classes: one document per class.
- Several items on one sheet = a table, never several paragraphs with spaces (runs of spaces collapse).
- A weekday written next to a date must match it.

## What the person does in the editor
The certificate frame and big type (title around 40 pt, name around 28 pt), colours, the school logo, centring every line,
merging the "Sáng" / "Chiều" cells and the column widths of the timetable, removing the page number (a certificate, tag
sheet or poster must not print one), and removing the borders of the signature table. Print advice to give: A4, scale
100 %, 160–200 gsm card for certificates and tags; an A3 poster needs an A3 printer.

## Check before done
`review_project`: page count = the sheets you meant (one certificate per page, 12 tags per page), every table row has
the same number of cells, nothing cut at the right edge of the landscape timetable. List every `[CẦN BỔ SUNG]`.
Export `office_export {format: "pdf"}` for printing.

Example: examples/print-products.json — a landscape thời khoá biểu for one class (5 morning + 3 afternoon periods) with its title and note.
