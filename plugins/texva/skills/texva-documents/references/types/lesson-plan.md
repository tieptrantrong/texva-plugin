# Recipe: lesson plan (giáo án, kế hoạch bài dạy, KHBD, bài soạn)
When: a teacher wants the plan for one lesson (one or more tiết) in the Công văn 5512 format (Phụ lục IV).

Ask once, in one numbered message, for what you cannot infer: môn, lớp, **bộ sách** (Kết nối tri thức / Chân trời sáng
tạo / Cánh diều), tên bài, số tiết, trường/tổ, người soạn. If the request says "just do it", state your assumptions in the
answer instead. Unknown lesson number in the textbook: leave the "BÀI n." prefix out and say so. Never cite textbook page
or exercise numbers you cannot check; write your own examples instead.

## Settings
`set_document_settings {language: "vietnamese", paper_size: "a4paper", margin: "2cm", font_family: "Times New Roman",
font_size: "14pt", line_spacing: "1.25", section_numbering: false, question_numbering: {prefix: "Bài", show_points: false}}`.
Schools usually ask 13 pt; it is not an allowed size (8, 9, 10, 11, 12, 14, 17, 20pt): pick 14pt (or 12pt) and say so.
`section_numbering` stays off: "I.", "II.", "Hoạt động 1" are typed in the headings.

## Structure
1. `paragraph` "**KẾ HOẠCH BÀI DẠY**", then `heading` level 1 with the lesson name ("BÀI 6. HÀM SỐ BẬC HAI").
2. `paragraph` with the key/value lines, one per line: "**Môn học:** Toán – Lớp 10\n**Thời gian thực hiện:** 3 tiết\n**Người soạn:** …".
   Add "Ngày soạn: …… / Ngày dạy: ……" only if the teacher wants the traditional head.
3. `heading` 2 "I. MỤC TIÊU", then three `paragraph` + `list` pairs: "**1. Về kiến thức:**", "**2. Về năng lực:**"
   (năng lực chung + năng lực đặc thù), "**3. Về phẩm chất:**". One list item = one observable outcome.
4. `heading` 2 "II. THIẾT BỊ DẠY HỌC VÀ HỌC LIỆU": a `list` "**Giáo viên:** …", "**Học sinh:** …".
5. `heading` 2 "III. TIẾN TRÌNH DẠY HỌC", then for each of the four activities:
   - `heading` 3 "Hoạt động 1: Mở đầu (… phút)" / "Hoạt động 2: Hình thành kiến thức mới" / "Hoạt động 3: Luyện tập" / "Hoạt động 4: Vận dụng";
   - `paragraph` "**a) Mục tiêu:** …\n**b) Nội dung:** …\n**c) Sản phẩm:** …" (or three paragraphs when they are long);
   - `paragraph` "**d) Tổ chức thực hiện:**", then a `table` with `header: ["Hoạt động của GV và HS", "Sản phẩm dự kiến"]` and
     one row per step: "**Bước 1. Chuyển giao nhiệm vụ:** …", "**Bước 2. Thực hiện nhiệm vụ:** …", "**Bước 3. Báo cáo, thảo luận:** …",
     "**Bước 4. Kết luận, nhận định:** …". Without the table, the four steps are an unordered `list`.
6. Exercises of Luyện tập / Vận dụng: `question` blocks (`kind` calculation, short_answer…, `answer_lines: 0` so no
   handwriting lines print in a plan), each with its expected answer in the Sản phẩm column or a `callout kind: "example"`.
7. Optional `heading` 2 "IV. RÚT KINH NGHIỆM" and an empty `paragraph` for the teacher. A phiếu học tập for the pupils:
   `page_break`, `heading` 2 "PHIẾU HỌC TẬP SỐ 1", the task text and a `table` with a header and empty cells.

Older schools use the two-column "Hoạt động của GV | Hoạt động của HS" plan: same headings, the table header becomes
`["Hoạt động của GV", "Hoạt động của HS"]`, one row per step.

## Rules that print right
- **The minutes add up to 45 × the number of tiết.** Write each activity's minutes in its heading ("Hoạt động 2: Hình thành kiến thức mới (20 phút)"); a 2-tiết plan has 90 minutes of activities (a run wrote 45). For 2 tiết, say which activities belong to Tiết 1 and Tiết 2 (a heading or a line "Tiết 2" before them). review_project measures it (`[measured/lesson-time]`).
- Time: 45 phút per tiết (THCS, THPT), 35 phút (tiểu học). The minutes of the activities add up to số tiết × duration;
  write them in the activity headings. For 2+ tiết say which activities fall in which tiết ("Tiết 1: HĐ1–HĐ2 · Tiết 2: HĐ2 (tiếp)–HĐ4").
- Mục tiêu use measurable verbs: *nêu được, nhận biết được, tính được, viết được, giải thích được, so sánh được, vận dụng
  được*; never "hiểu", "biết". Năng lực chung: tự chủ và tự học · giao tiếp và hợp tác · giải quyết vấn đề và sáng tạo.
  Năng lực đặc thù is the subject's (Toán: tư duy và lập luận toán học · mô hình hóa toán học · giải quyết vấn đề toán học ·
  giao tiếp toán học · sử dụng công cụ, phương tiện học toán). Phẩm chất: yêu nước · nhân ái · chăm chỉ · trung thực · trách nhiệm.
- Sản phẩm is the concrete expected answer, with the actual numbers or sentences, never "HS trả lời đúng".
- Hoạt động 1 gives the actual situation or question that creates the need for the new idea. Hoạt động 2 is the longest.
- Questions are numbered "Bài 1, Bài 2…" by the editor through the whole plan: never type the number in the text.
- Formulas in `$…$` with the decimal comma `{,}` ($1{,}5$); a definition box is a `callout kind: "definition"`.
- Runs of spaces collapse: separate items on a line with " · " or a newline, never with spaces.
- A figure goes through `draw_figure` (skill `texva-figures`), right after the text that uses it.

## What the person does in the editor
Centring the title lines, the page-number footer, exact 13 pt type, and removing the table borders if the school wants a
plain layout. Slides for the lesson are not made here.

## Check before done
`review_project`: the outline reads I → II → III with four Hoạt động, each with a) b) c) d); every table row has two
cells; the minutes add up; every question has its expected answer somewhere; no "$" printed literally.
Export `office_export {format: "word"}` when the school collects Word files, `pdf` for printing.

Example: examples/lesson-plan.json — a one-tiết Toán 9 plan "Hàm số y = ax²" with the 4 activities, step tables and two exercises.
