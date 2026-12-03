# Recipe: language teaching (bài tập tiếng Anh, phiếu từ vựng, worksheet ngoại ngữ, IELTS-style reading/writing)

When: a worksheet or test for a foreign language: vocabulary with IPA, gap-fill, choice, matching, reading, writing.

## Settings

Decide: language, level (A1…C1 or lớp 6–12), unit/topic, skills (từ vựng, ngữ pháp, đọc, viết), how many exercises,
one page or two. Never invent a coursebook page: take words and sentences from the person's file or unit; items you
write yourself are said so, each with one defensible answer.

```json
{"language": "english", "paper_size": "a4paper", "margin": "2cm", "font_size": "11pt",
 "font_family": "<a font with IPA, e.g. Noto Serif, from get_document_settings>",
 "question_numbering": {"number_only": true, "show_points": false}}
```
- `language` decides the printed labels (in the earlier app: english "Question 1." / True/False / "Answer:", vietnamese
  "Câu 1." / Đúng/Sai). A sheet for Vietnamese pupils learning English uses `english`; the instructions may still be
  Vietnamese. `number_only` prints "1." as coursebooks do.
- Font: the default serif printed IPA θ as ϑ in the earlier app; a Noto Serif-like font printed θ ð ʃ ʒ ŋ ə ɪ ʊ ɔː æ ʌ ˈ ˌ
  and full Vietnamese diacritics. Pick one from the allowed values and check the IPA on the page.
- Chinese, Japanese, Korean could not be exported offline in the earlier app (missing CJK fonts): write romanisation
  only and tell the person, or check `review_project` before promising characters on paper.

## Structure

1. `exam_header` `layout: "minimal"`: `exam_title` "ENGLISH 6 – PERSONALITY ADJECTIVES", `subject` "Tiếng Anh 6 ·
   Worksheet 1", name/class/date on.
2. `heading` level 1 per part ("A. VOCABULARY", "B. GRAMMAR", "C. READING", "D. WRITING"); `heading` level 2 per
   exercise with the instruction ("Exercise 1. Complete the sentences with the words in the box.").
3. Exercise types:

   | Exercise | Blocks |
   |---|---|
   | Vocabulary list | `table` header `["Word", "IPA", "Part of speech", "Meaning"]`, IPA between slashes `/ˈfrendli/` |
   | Word bank | `callout {kind: "plain"}` with the words in bold, separated by " – ", in a different order from the answers |
   | Gap-fill (cloze) | `short_answer`, the gap as dots "……………" in the sentence; the word in `answer_key` |
   | Choose A/B/C/D, chọn từ đúng | `multiple_choice` (one `correct`); T/F/Not Given: `multiple_choice` with those 3 choices |
   | True / False | `true_false` (two options only) |
   | Matching | `short_answer` with the instruction (`answer_lines: 0`), a `table` (left \| empty \| right, right column shuffled), the pairs "1 – c, 2 – a" in `answer_key` |
   | Reorder words | `short_answer` with the tokens separated by " / " and the sentence in `answer_key` |
   | Find the mistake | `multiple_choice` whose choices are the underlined-to-be parts; the correction in `solution` |
   | Reading passage | paragraphs (bold paragraph letters `**A**`), then the questions right after |
   | Writing | the task in `callout {kind: "plain"}`, then `free_response` with `answer_lines` 10–14; a paragraph "Word count: ……" |

4. Each item's `answer_key` (the word, the letter) right after it; explanations or an audio script in `solution`
   (teacher copy only).

## Rules that print right

- Numbering runs on through the whole sheet (no restart per exercise here): say "Questions 1–3", "4–6" in the exercise
  headings when it matters (IELTS runs on anyway).
- A matching pair counts as one table row, not one question: the key covers the whole set.
- Never type "Question 1", "A." or "a)" in a text; never put the answer word into the student's sentence.
- `**word**` in a gap sentence prints bold; `***x***` (bold italic) is not supported.
- A recording cannot play on paper and there is no audio block here: the exercise says "Listen to Track 1", the
  person plays the file in class; the audio script goes in a `solution`.
- Check every distractor is really wrong (grammar and meaning), and the word bank has no word that fits two gaps.
- IPA: check British vs American is consistent across the table.

## Check before done

`review_project`: IPA characters printed (θ not ϑ), keys linked, one correct per choice question. Then
`review_project {audience: "student"}`: gaps visible, word bank present, no answer printed, matching column shuffled.
Export `office_export {format: "pdf_student"}` and `{format: "pdf"}`; `word_student` if the teacher edits in Word.

Example: examples/language-teaching.json — an English 6 worksheet: vocabulary table with IPA, a word-bank gap-fill,
a grammar choice and a matching table with its key.
