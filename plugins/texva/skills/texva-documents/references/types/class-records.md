# Recipe: class records (nhận xét học bạ, bảng điểm tổng hợp, danh sách lớp, sổ chủ nhiệm, phiếu dự giờ)
When: a teacher's record that holds pupils' or colleagues' data: names, scores, levels, remarks, attendance.

The rule above all others: **never invent a name, a score, an attendance figure or a remark.** Take them from what the
person gave; otherwise leave empty cells, numbered empty rows (STT 1…N, N from the person: a class is 35–45, ask) or
`[CẦN BỔ SUNG: …]`, and list the blanks at the end. Ask once for: lớp, môn, học kỳ, năm học, trường, the pupil list, the
scores (or confirm a blank form), and which circular the school applies. One pupil's page (học bạ, phiếu liên lạc) and a
whole-class sheet are different documents: do not merge them.

## Settings
`set_document_settings {language: "vietnamese", paper_size: "a4paper", orientation: "landscape", margin: "1.5cm",
font_family: "Times New Roman", font_size: "12pt", line_spacing: "1.15", section_numbering: false}` for a class-wide table
(bảng điểm, danh sách, sổ chủ nhiệm: many columns). A one-pupil page or a phiếu dự giờ: `orientation: "portrait"`, `margin: "2cm"`.

## Structure
1. Head: `table` without `header`, 2 columns: `["SỞ/PHÒNG GD&ĐT …\n**TRƯỜNG …**", "**BẢNG ĐIỂM TỔNG HỢP MÔN …**\n*Lớp … · Học kỳ I · Năm học …*"]`
   (or a `heading` 1 title and an italic `paragraph` for an internal sheet).
2. The main `table` with `header`:
   - **Bảng điểm:** STT | Họ và tên | ĐĐGtx 1 … ĐĐGtx n | ĐĐGgk | ĐĐGck | ĐTBmhk (Ghi chú if asked). One row per pupil, in the person's order.
   - **Danh sách lớp:** STT | Họ và tên | Ngày sinh | Giới tính | Ghi chú (only the columns the person asks for).
   - **Nhận xét học bạ (TT22, THCS/THPT):** Môn học | Mức đạt được / ĐTB | Nhận xét; then Năng lực chung, Phẩm chất.
     **TT27 (tiểu học):** Môn học và hoạt động giáo dục | Mức đạt được (Hoàn thành tốt T · Hoàn thành H · Chưa hoàn thành C) | Nhận xét;
     Phẩm chất, năng lực | Mức (Tốt T · Đạt Đ · Cần cố gắng C) | Nhận xét. Whole class: STT | Họ và tên | Mức | Nhận xét.
   - **Sổ chủ nhiệm:** a `heading` 2 per part; the weekly table Tuần | Sĩ số / Vắng | Vi phạm | Ghi chú, one row per week (35 as a default, ask), empty cells; thi đua tổ table with the person's tổ names, scores blank.
   - **Phiếu dự giờ:** an info table (người dạy, người dự, môn, lớp, tên bài, tiết PPCT, ngày dự) then criteria | Điểm tối đa | Điểm chấm, a total row, Ưu điểm / Hạn chế và đề nghị paragraphs, signatures.
3. `callout kind: "note"` titled "Cách tính" with the formula you used (below).
4. Statistics by band: a small `table` (Mức điểm | Số HS | Tỉ lệ).
5. Signatures: `table` without `header`, one cell per signer: `["**GIÁO VIÊN BỘ MÔN**\n*(Ký, ghi rõ họ tên)*\n\n\n", "**GIÁO VIÊN CHỦ NHIỆM**\n…", "**HIỆU TRƯỞNG**\n…"]`.

## Rules that print right
- Compute averages with a script (`python3`, `Decimal`), never in your head; round half up to one decimal at the end
  (`ROUND_HALF_UP`: Python's `round()` turns 6,25 into 6,2). Print with a decimal comma: "8,3".
- TT22: **ĐTBmhk = (TĐĐGtx + 2 × ĐĐGgk + 3 × ĐĐGck) : (n + 5)**, TĐĐGtx = sum of the n regular scores of that môn in that
  học kỳ. Year: **ĐTBcn = (ĐTBmhkI + 2 × ĐTBmhkII) : 3**. Worked: tx 8; 7,5; 9; 8,5 (33), gk 8, ck 8,5 →
  (33 + 16 + 25,5) : 9 = 8,28 → **8,3**. Older hệ số 1/2/3 scheme: (Σ hệ số 1 + 2 Σ hệ số 2 + 3 × thi) : (n₁ + 2n₂ + 3).
  State the formula you used and ask the person to confirm it against the circular their school applies; ask whether ĐTBcn
  uses the rounded or the exact ĐTBmhk. A môn đánh giá bằng nhận xét has no average: "Đ" / "CĐ".
- Xếp loại only from thresholds the person gives; otherwise count by band ("Từ 8,0", "6,5 đến dưới 8,0", "5,0 đến dưới 6,5",
  "Dưới 5,0"). Counts sum to the class size; rounded percentages may total 99,9 % or 100,1 %: say so in a note, do not adjust a figure.
- Levels in a học bạ come from the teacher's record, not from you. A remark (only from facts the teacher gave): one ghi nhận
  + one định hướng, 1–2 sentences, specific to the môn ("Tính nhẩm nhanh; nên trình bày lời giải đầy đủ hơn"), positive, no
  comparison with other pupils, no labels ("lười", "yếu"), no health or family detail, about 150 characters.
- Phiếu dự giờ: the maxima of the criteria sum to 10,0; no score above its maximum; sum the scores yourself; never write
  the observer's comments for them.
- Every row of a table has the same number of cells; an empty cell is `""`.

## What the person does in the editor
Column widths (name column wider, score columns narrow), cell alignment (names left, numbers centred), merged header
cells (e.g. "ĐĐGtx" over its n columns: here each column gets its own header text), repeated header rows on later pages,
and the page number.

## Check before done
Re-read the stored cells (`read_blocks`) and recompute every average once more. `review_project`: no row shorter than the
header, every pupil row present (a 40-row table must continue on the next page: look at the page count), the signature
table not alone on the last page. Report the formula used and the blanks left. These files hold personal data: say where
the export is (`office_export {format: "pdf"}` or `word`) and do not paste pupil data anywhere else.

Example: examples/class-records.json — a TT22 bảng điểm tổng hợp (landscape) for 4 pupils with computed ĐTBmhk, the formula callout, band statistics and signatures.
