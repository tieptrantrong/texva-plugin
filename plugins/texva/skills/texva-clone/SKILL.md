---
name: texva-clone
description: "Làm lại y như bản gốc, clone đề, số hoá bản scan: rebuild an exam, worksheet or lesson plan from a photo, scan or PDF the person attached into an editable Texva document through the Texva connector, with an honest list of what differs."
---

# Rebuild a paper as a Texva document

The person attaches a photo, a scan or a PDF and wants **the same paper, editable**: same content, same structure
(header, parts, questions, tables, figures). You read the pages yourself and build the document with the connector's
block tools, then report honestly what differs.

A Word, LaTeX, Markdown or Overleaf file is not cloned by hand: the editor's own import reads it exactly. Tell the person
to import it in Texva (and offer to fix the result afterwards with skill `texva-documents`).

## 1. Read before writing

1. Read every page. More than ~30 pages: ask which part first.
2. Write an outline: the header, the parts (PHẦN I/II/III), and **count the questions** per part.
3. A word, number, sign or formula you cannot read is NOT guessed: write what you can and list the spot ("Câu 7, dòng 2:
   không đọc được số mũ").

## 2. Build it

`create_document {title, language}` (the paper's language: `vietnamese` for a Vietnamese paper), then
`set_document_settings` to match the paper (a Vietnamese paper is usually `a4paper`, `margin: "2cm"`, font "Times New
Roman", `font_size: "12pt"` (13 pt is not one of the editor's sizes), `question_numbering: {prefix: "Câu", show_points: true}` when it prints points), then `insert_blocks` a
part at a time, each after the last block you wrote. Block types and rules: skill `texva-documents`.

| On the paper | Block |
|---|---|
| Masthead (Sở/Trường, kỳ thi, môn, thời gian, mã đề) | `exam_header` (first block) |
| PHẦN I / II / III | `heading` level 2 |
| Trắc nghiệm A B C D | `question` `multiple_choice`, `correct` ONLY when the paper prints the answer |
| Đúng/Sai a) b) c) d) | `question` `true_false_multi` |
| Trả lời ngắn (số) | `question` `numeric_response` |
| Tự luận, chứng minh, tính | `question` `free_response` / `proof` / `calculation` |
| A table, a formula on its own line | `table`, `math` |
| A diagram, a graph, a solid, a variation table, a circuit | a figure right after its question (skill `texva-figures`), measured from the picture |
| A photo, an illustration, a logo | a `paragraph` placeholder `[[Hình N — cần thêm ảnh trong trình soạn, trang X]]` |

A clone adds NOTHING the original does not have: no answer marked, no answer key, no points, no solution, no title,
unless the person asks. Never type the labels "Câu 1.", "A." into the text: the editor numbers questions and choices
itself. If the person wants answers the paper does not print, ask first, and mark them "đáp án do AI giải, cần thầy cô
kiểm tra".

## 3. Check

`get_outline`: the number of `question` blocks per part equals your count from step 1 (say both numbers). Then re-read
your blocks against the pages: numbers, signs, formulas, answer choices, question order.

You cannot see how the document prints and you did not measure the figures against the original: never say "đã đối
chiếu" or "khớp x%". Say what you checked, and ask the person to open the document beside the original.

## 4. Report

Reply in the person's language, as a short table: what was rebuilt, what is a placeholder (pictures), what could not be
read, and every difference you know of (an unusual font, a page break, a text box placed freely).
