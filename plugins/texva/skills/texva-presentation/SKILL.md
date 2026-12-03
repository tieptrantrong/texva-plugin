---
name: texva-presentation
description: "Tex slides (beamer) through the Texva connector: a lecture with formulas, definitions, theorems, worked examples, that the teacher also prints as a handout. Triggers: slide bài giảng Toán/Lý/Hoá có công thức, định lý, trình chiếu."
---

# Tex presentations (beamer slides)

A Tex presentation is a document of class beamer: **a slide = a level-1 heading and the blocks under it**. Every block of a
document works on a slide (math, theorem, table, list, a figure drawn with `draw_figure`). The editor shows it 16:9 with
the slide number and labels in the document's language ("Định lý 1 (Côsin)").

Make one for formulas, definitions and theorems, worked examples, a lecture the teacher also prints. Pictures,
animation, quizzes and games are another product: say so.

## 1. Tools

| Tool | Use |
|---|---|
| `create_document {title, language, kind: "presentation"}` | A NEW presentation (16:9, theme blue, slide numbers). Set `language`. |
| `build_slides {document_id, slides: […], mode?: "append" \| "replace", after_slide?}` | Write whole slides in one call (the usual way). Returns the slides' heading ids. `replace` makes the deck exactly these slides: only on a deck you just made or when the person asked. |
| `list_slides {document_id}` | Every slide: number, heading id, title, its own look, notes, how many blocks. |
| `set_slide {document_id, slide: <id or number>, title?, layout?, theme?, kicker?, takeaway?, numeral?, transition?, vertical_align?, density?, notes?}` | Change one slide; `""` gives a field (not the title) back to the deck. |
| `get_document_settings` / `set_document_settings {document_id, slide_identity?, slide_theme?, aspect_ratio?, slide_layout?, slide_transition?, slide_footer?, …}` | The whole deck's look (`slide_identity` picks an art-directed visual identity such as `seminar`, `chalkboard`, `plan-wall`, `night-lecture`, `quiz-arcade`, `code-lab`, `field-guide`, `board-readout`). |
| `get_outline`, `read_blocks`, `insert_blocks`, `update_block`, `edit_text`, `delete_blocks` | Ordinary edits inside a slide (after one of its blocks): skill `texva-documents`. |
| `draw_figure {…, after_block_id, width}` | A figure on a slide (skill `texva-figures`); `width` 6-9 cm beside or under 2-3 points. |

## 2. A slide in `build_slides`

`{title, layout?, kicker?, takeaway?, numeral?, bullets?, reveal?, blocks?, notes?, theme?, transition?, vertical_align?, density?}`. `bullets` are short
points (3-6 read best, 8 at most); `kicker` adds a short uppercase eyebrow above the title; `takeaway` anchors a one-line synthesis bar at the bottom; `reveal: true` shows them one at a time; `blocks` are the insert_blocks vocabulary
after them.

```json
{"slides": [
 {"title": "Hệ thức lượng trong tam giác", "layout": "title", "notes": "Giới thiệu bài, nhắc lại định lý Pythagore."},
 {"title": "Định lý côsin", "blocks": [
   {"type": "theorem", "env": "theorem", "title": "Côsin", "text": "Trong tam giác $ABC$ với $a = BC$, $b = CA$, $c = AB$:",
    "blocks": [{"type": "math", "latex": "a^2 = b^2 + c^2 - 2bc\\cos A"}]}]},
 {"title": "Khi nào dùng?", "bullets": ["Biết hai cạnh và góc xen giữa", "Biết ba cạnh, tìm góc", "Xét tam giác tù, vuông, nhọn"], "reveal": true},
 {"title": "Định lý sin và côsin", "layout": "two-column", "blocks": [
   {"type": "list", "ordered": false, "items": ["Định lý sin", "Định lý côsin"]},
   {"type": "horizontal_rule"},
   {"type": "math", "latex": "\\frac{a}{\\sin A} = 2R"}]}
]}
```

`theorem {env, title?, text, blocks?}`: env = definition, theorem, lemma, corollary, proposition, remark, example, proof.

## 3. Shape of the talk

1. Title slide (`layout: "title"`) → goals → content slides of **ONE idea each** → worked example(s) → practice → summary.
   A part divider: `layout: "section"`.
2. **A 16:9 slide holds about 17 lines.** A slide too long is CUT, never moved to a new page (measured: 8 long points and
   two paragraphs printed the points and half the first paragraph; the formula was lost). So: at most 6 points of about
   12 words, one formula block or one theorem per slide, a worked example over two slides rather than one crowded one.
   You cannot see the slides: count the lines yourself before you write.
3. Formulas always `$…$` or a `math` block; definitions and theorems as `theorem` blocks (numbered and labelled by the
   editor, never typed "Định lý 1:").

## 4. Layouts

| layout | the slide |
|---|---|
| `standard` (default) | title band on top, body under it |
| `title`, `section` | big centred title (opening slide, part divider) |
| `two-column`, `three-column`, `content-image`, `grid`, `flow` | the body splits into columns at each `horizontal_rule` block: ALWAYS put one between the regions |
| `quote`, `stat`, `title-boxed` | a quote, a big number, a boxed title |
| `full-image`, `blank` | no title printed |
| `agenda` | lists every slide's title (long decks overflow: write your own list instead) |

## 5. Reveal and notes

- `reveal: true` shows a slide's bullets one per click. Never type `\pause`: it prints as text.
- `notes` are for the presenter (presenter view): no PDF prints them. Say so if the person expects notes pages.

## 6. Loop

1. `create_document {kind: "presentation", language, title}`; `set_document_settings` if the deck needs another theme.
2. `build_slides` with the whole outline (one call, or one per part, each `after_slide` the last one).
3. `list_slides`: check the count and order against your outline, and re-read any crowded slide; split it with
   `build_slides` `after_slide`, or move points to a second slide.
4. Presenting, the PDF of the slides and the printed handout are done in the editor: tell the person, and ask them to look
   through the slides there.
5. Write both the slides and your reply in the person's language (Vietnamese for a Vietnamese prompt).
