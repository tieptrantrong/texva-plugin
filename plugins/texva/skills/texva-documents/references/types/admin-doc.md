# Recipe: administrative document (văn bản hành chính: thông báo, công văn, biên bản, tờ trình, kế hoạch, báo cáo, quyết định, giấy mời, đơn)
When: a school or office paper that follows the thể thức of Nghị định 30/2020/NĐ-CP.

Ask once if missing: cơ quan chủ quản and cơ quan ban hành, loại văn bản, trích yếu, nội dung, nơi nhận, người ký
(chức vụ + họ tên), địa danh, ngày. **Never invent** an official number, a person's name, a legal citation or a date:
write `Số: …/TB-THCS` for the number the văn thư fills, `[CẦN BỔ SUNG: …]` for any fact the person did not give, and list
every blank at the end of your answer. Căn cứ only the documents the person names; never cite Điều/Nghị định numbers from
memory. Check given dates: the weekday must match the date; on a conflict keep the person's wording and flag it.

## Settings
`set_document_settings {language: "vietnamese", paper_size: "a4paper", orientation: "portrait", margin: "2cm",
font_family: "Times New Roman", font_size: "14pt", line_spacing: "1.25", section_numbering: false}`.
NĐ30 asks top and bottom 20–25 mm, left 30–35 mm, right 15–20 mm; `margin` sets all four sides to one value, so "2cm" is
a compromise: tell the person to set the exact margins in the editor. NĐ30 body type is 13–14 pt; 13pt is not an allowed
size here, so use 14pt.

## Structure
1. Head: a `table` without `header`, 2 columns, 2 rows:
   row 1 `["SỞ GIÁO DỤC VÀ ĐÀO TẠO …\n**TRƯỜNG THCS …**", "**CỘNG HOÀ XÃ HỘI CHỦ NGHĨA VIỆT NAM**\n**Độc lập - Tự do - Hạnh phúc**"]`,
   row 2 `["Số: …/TB-THCS", "*Hà Nội, ngày 05 tháng 02 năm 2027*"]`.
   Left = cơ quan chủ quản (in hoa, thường) over the issuing body (in hoa, đậm); right = Quốc hiệu (in hoa, đậm) over Tiêu ngữ (đậm).
   The parent body is always the FIRST line, even as a placeholder: "[CẦN BỔ SUNG: tên cơ quan chủ quản]" above "**TRƯỜNG THCS …**" (a run put it under the school).
2. Tên loại + trích yếu: `paragraph` "**THÔNG BÁO**\n**Về việc …**" (biên bản, quyết định, kế hoạch, báo cáo, tờ trình, giấy mời the same).
   A **công văn** has no tên loại: put "V/v …" under the Số in the head's left cell, then a `paragraph` "**Kính gửi:** …".
3. Body: `paragraph` with the reason or căn cứ ("Thực hiện kế hoạch năm học …, Trường … thông báo như sau:"), the points as
   an ordered `list` (or bold section paragraphs "**I. …**" for a longer paper), then the closing paragraph ending "./.".
4. Nơi nhận + chữ ký: a `table` without `header`, 2 columns, 1 row:
   `["**Nơi nhận:**\n- Như trên;\n- …;\n- Lưu: VT.", "**HIỆU TRƯỞNG**\n*(Ký, ghi rõ họ tên)*\n\n\n\n**[CẦN BỔ SUNG: họ tên]**"]`.
   Signing for someone: "**KT. HIỆU TRƯỞNG**\n**PHÓ HIỆU TRƯỞNG**" or "**TM. BAN GIÁM HIỆU**".

Skeletons by type:
- **Thông báo:** reason → points (thời gian, địa điểm, đối tượng, yêu cầu) → "Đề nghị … thực hiện./.".
- **Công văn:** Kính gửi → why you write → the request or reply → "Rất mong nhận được sự quan tâm./.".
- **Biên bản:** "**BIÊN BẢN**\n**Về việc họp …**" → I. Thời gian, địa điểm → II. Thành phần tham dự → III. Nội dung
  (người phát biểu → ý kiến; only what the person gave, else `[CẦN BỔ SUNG: …]`, never invented opinions) → IV. Kết luận →
  "Biên bản kết thúc vào … giờ …, đã đọc lại cho mọi người nghe và nhất trí./." → signature table **THƯ KÝ | CHỦ TOẠ**.
  An internal meeting with no number: leave the Số line out (an empty left cell).
- **Quyết định:** "**QUYẾT ĐỊNH**\n**Về việc …**" → the issuer's title in capitals → "Căn cứ …;" lines (only those given) →
  "**QUYẾT ĐỊNH:**" → "**Điều 1.** …", "**Điều 2.** …", "**Điều 3.** … chịu trách nhiệm thi hành Quyết định này./.".
- **Kế hoạch:** Căn cứ → I. MỤC ĐÍCH, YÊU CẦU → II. NỘI DUNG (a `table` with header Thời gian | Nội dung | Phụ trách | Ghi chú) → III. TỔ CHỨC THỰC HIỆN.
- **Báo cáo:** I. Tình hình (the person's real numbers) → II. Đánh giá → III. Phương hướng.
- **Tờ trình:** "**TỜ TRÌNH**\n**Về việc …**" → Kính gửi → lý do → nội dung đề nghị → "Kính trình … xem xét, phê duyệt./.".
- Lighter school papers (giấy mời phụ huynh, phiếu liên lạc, đơn xin phép) keep the Quốc hiệu head and the signature table,
  without Số.

## Rules that print right
- Số, ký hiệu: TB thông báo · BB biên bản · QĐ quyết định · KH kế hoạch · BC báo cáo · TTr tờ trình · GM giấy mời ·
  HD hướng dẫn · CTr chương trình; công văn: `Số: 45/THCS-VP` (no loại).
- Date: "Địa danh, ngày DD tháng MM năm YYYY" in italics; days below 10 and months 1–2 take a leading 0 ("ngày 05 tháng 02").
- Section titles ("I. Thời gian", "Điều 1.") are **bold paragraphs**, typed numerals, `section_numbering` off: a heading
  prints much larger than the body.
- Never write bold-italic as `***…***`; use `**…**` or `*…*`. Runs of spaces collapse: use newlines.
- Nơi nhận: one recipient per line "- …;", the last "- Lưu: VT.".
- The signature space is blank lines inside the cell (newlines); leave the name `[CẦN BỔ SUNG: họ tên]` if not given.

## What the person does in the editor
Exact NĐ30 margins and 13 pt type; centring the head cells, tên loại and signature; removing the table borders of the
head and signature tables if they print; underlining the Tiêu ngữ (with the short rule under it); the page number
(none on a one-page paper; NĐ30 hides it on page 1); the signature and seal.

## Check before done
`review_project`: the head and signature tables each have 2 cells per row; the date has its leading zeros and matches
any weekday; every `[CẦN BỔ SUNG]` is listed in your answer; one page for a short thông báo (look at the page count).
Export `office_export {format: "pdf"}` to send, `word` when the recipient must edit.

Example: examples/admin-doc.json — a school thông báo about a parents' meeting, with NĐ30 head, ordered points and the Nơi nhận / chữ ký table.
