# Recipe: teaching plan (kế hoạch dạy học của tổ chuyên môn, kế hoạch giáo dục của giáo viên, phân phối chương trình, kế hoạch chủ nhiệm)
When: a year or term plan on the forms a school checks (Phụ lục 1 / Phụ lục 3 of Công văn 5512), not a single lesson
(that is lesson-plan.md).

These are forms with fixed columns: the layout is ours, the content is the school's. **Never invent** số lớp, số học sinh,
học sinh chuyên biệt, số giáo viên, trình độ, thiết bị, phòng bộ môn, bài học and số tiết/tuần, kiểm tra dates, the name
of a signer. Never cite a regulation article from memory; say "theo mẫu Phụ lục … mà sở/trường gửi" and ask the person to
check the columns against the form their school attached (schools add or drop columns). Ask once: năm học, môn, khối/lớp,
tổ, số tiết/tuần and số tuần, the school's PPCT (pasted list of bài), the kiểm tra schedule, who signs. Missing facts:
`[CẦN BỔ SUNG: …]`, listed at the end.

## Settings
`set_document_settings {language: "vietnamese", paper_size: "a4paper", orientation: "landscape", margin: "1.5cm",
font_family: "Times New Roman", font_size: "12pt", line_spacing: "1.15", section_numbering: false}`.
Landscape for the whole document: the PPCT table has 5–6 columns. A short Phụ lục 3 without a wide table can stay portrait
with `margin: "2cm"`. There is no way to make one page landscape and the rest portrait here: the person does that in the editor.

## Structure
**Phụ lục 1 — Kế hoạch dạy học của tổ chuyên môn**
1. Head: `table` without `header`, 2 columns: `["TRƯỜNG …\n**TỔ …**", "**CỘNG HOÀ XÃ HỘI CHỦ NGHĨA VIỆT NAM**\n**Độc lập - Tự do - Hạnh phúc**"]`.
2. `paragraph` "**KẾ HOẠCH DẠY HỌC CỦA TỔ CHUYÊN MÔN**\n**MÔN HỌC: … – KHỐI LỚP: …**\n*(Năm học 20… – 20…)*".
3. `paragraph` "**I. Đặc điểm tình hình**", then "**1. Số lớp; số học sinh; số học sinh học chuyên đề lựa chọn (nếu có)**" and a
   `table` with `header: ["Khối", "Số lớp", "Số học sinh", "Học sinh chuyên biệt"]`, one row per khối the tổ teaches;
   "**2. Tình hình đội ngũ**" (số giáo viên, trình độ đào tạo) and "**3. Thiết bị dạy học; phòng học bộ môn**": paragraphs or tables
   from the person's figures.
4. `paragraph` "**II. Kế hoạch dạy học**", "**1. Phân phối chương trình**" and the PPCT `table` with
   `header: ["Tuần", "Bài học / Chủ đề", "Số tiết", "Yêu cầu cần đạt", "Thiết bị dạy học", "Địa điểm"]`, one row per bài or tuần as
   the PPCT gives it ("Tuần" may be a range "3 – 4").
5. `paragraph` "**III. Kiểm tra, đánh giá định kỳ**" and a `table` with
   `header: ["Bài kiểm tra, đánh giá", "Thời gian", "Thời điểm", "Yêu cầu cần đạt", "Hình thức"]` (giữa kỳ I, cuối kỳ I, giữa kỳ II, cuối kỳ II).
6. `paragraph` "**IV. Các nội dung khác (nếu có)**", the date line `paragraph` "*…, ngày … tháng … năm …*" and the signature
   `table` without `header`: `["**TỔ TRƯỞNG**\n*(Ký và ghi rõ họ tên)*\n\n\n", "**HIỆU TRƯỞNG**\n*(Ký và đóng dấu)*\n\n\n"]`.

**Phụ lục 3 — Kế hoạch giáo dục của giáo viên**: same head; "**KẾ HOẠCH GIÁO DỤC CỦA GIÁO VIÊN**\n**MÔN HỌC: … – LỚP: …**\n*(Năm học …)*";
"Họ và tên giáo viên: … · Tổ: …"; **I. Kế hoạch dạy học**: 1. Phân phối chương trình (STT | Bài học | Số tiết | Thời điểm (tuần) |
Thiết bị dạy học), 2. Chuyên đề lựa chọn (STT | Chuyên đề | Số tiết | Thời điểm; drop the section if it does not apply);
**II. Nhiệm vụ khác** (chủ nhiệm, bồi dưỡng học sinh giỏi, phụ đạo, hoạt động trải nghiệm: lớp + thời lượng, as a `list`);
**III. Kế hoạch tự bồi dưỡng** (Nội dung | Hình thức | Thời gian | Kết quả dự kiến); signatures TỔ TRƯỞNG | GIÁO VIÊN.
Copy the bài, tiết and tuần from the tổ plan or the person's PPCT; never re-derive them.

**Kế hoạch chủ nhiệm (tháng)**: "Lớp … · Tháng … · GVCN …", `heading` 2 "Mục tiêu trong tháng" + `list` (3–5 measurable
items; numbers from the person), `heading` 2 "Kế hoạch từng tuần" + `table` Tuần | Hoạt động chính | Người phụ trách,
"Việc cần làm" + `list`. School events and dates come from the person; draft generic items only labelled as a draft.

## Rules that print right
- Arithmetic, in a script: the sum of "Số tiết" = the môn's tiết per year the person states (35 tuần × số tiết/tuần
  unless told otherwise); per-học-kỳ totals if given; no tuần beyond the year's last; every kiểm tra week exists in the PPCT.
  Print the sums in your answer.
- A PPCT has about 35 rows: insert it in one table, every row with the same number of cells; empty cells `""`.
- Section titles are bold paragraphs with typed numerals ("**II. Kế hoạch dạy học**"), `section_numbering` off.
- A list of objectives is a `list` block, never paragraphs starting with "-" or "1.".
- Dates: write "ngày … tháng …" as blanks if unknown; a weekday must match its date.

## What the person does in the editor
Column widths (Yêu cầu cần đạt wide, Số tiết narrow), repeated header rows when the PPCT runs over pages, a landscape PPCT
inside an otherwise portrait file, centring the head and title, removing the borders of the head and signature tables,
page numbers, and comparing the columns with the official form of their sở/trường.

## Check before done
`review_project`: every table's rows match its header length, no section left empty (a heading without content looks
unfinished: write the placeholder), the signature table not alone on the last page. Report the sums, the blanks left,
and "cột … theo mẫu, thầy cô đối chiếu với mẫu của sở/trường". Export `office_export {format: "word"}` (schools usually
collect Word) and `pdf`.

Example: examples/teaching-plan.json — the start of a Phụ lục 1 plan for Toán 10: head, I. Đặc điểm tình hình, an excerpt of the PPCT table, III. Kiểm tra định kỳ and signatures.
