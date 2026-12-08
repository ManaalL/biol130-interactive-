# Brief: final exam question bank and high-yield sheets (BIOL 130)

Manaal's BIOL 130 final exam (University of Waterloo, Introductory Cell Biology) is on **Monday, December 14, 2026**. It is **all multiple choice**, cumulative over all 11 modules. Most questions come from the course notes, the lectures, and readings in *Biology: How Life Works* (4th ed.). Review questions for each module "directly correspond to concepts covered in the lectures."

Her study site (`/home/claude/biol130-interactive-/`) is getting a Final exam page. Your job is to write, for the modules named in your task, (1) about 30 new exam-style multiple-choice questions and (2) a high-yield sheet.

## Sources (read all of them for your module)
- **The notes, as complete text with page numbers and filled blanks:** `/home/claude/biol130-interactive-/read/<mod>.js`. It defines `window.READ_DATA={mod, chapters:[{ch, blocks:[...]}]}`. Blocks: `{h,pg}` heading with printed page, `p`, `ul`, `qa`, `mem` (things the notes say to memorize), `table`. `[[key|text]]` is a glossary link; read it as the text. This is your primary source.
- **Context:** `/tmp/claude-0/-home-claude/881106c1-29be-5aee-9e92-a7b48eda3b94/scratchpad/ctx/<mod>.json`. It holds the chapter list (`ch` indices you must use), the learning outcomes, the EXISTING multiple-choice questions (don't duplicate them), the prof's review questions with model answers, and the glossary.
- **The scanned notes PDF**, only if something in the read file is unclear: `/mnt/user-data/attachments/881106c1-29be-5aee-9e92-a7b48eda3b94/0f2159b5-Biol_130_Course_Notes.pdf`.
  - Read it with the Read tool and `pages`, 2–4 pages at a time.
  - For Modules 6–11, the PDF page is the printed page minus 2.
  - Modules 1–5 in the site use a newer edition's page numbers, so trust `read/<mod>.js` for those.

## Output 1: `/home/claude/biol130-interactive-/tools/final/mc_<mod>.json`
A JSON array of about 30 questions:
```json
[{"ch":0,"p":"91","src":"review","q":"...","opts":[["correct text",1,"why it's right"],["wrong text",0,"why it's wrong"],["...",0,"..."],["...",0,"..."]]}]
```
- **Mix:**
  - About 1/3 `"src":"review"`: multiple-choice versions of the prof's review questions. Pick the review questions that test the most exam-likely concepts. One MC per review question, and make it test the same idea.
  - About 2/3 `"src":"new"`: cover every chapter in proportion to how much it contains, as a real exam would.
- **Real exam difficulty for a first-year university course.** Not trivia, not trick wording. Include:
  - application and scenario questions (for example: a mutation or drug blocks X, what happens?)
  - "Which is NOT…" and "Which statement is correct?" with four full statements
  - questions that make her tell apart concepts students mix up
  - ordering questions written as four orderings
  - questions about what a described figure or graph shows
  - number and count questions only where the notes give the number
- **Exactly 4 options and exactly one correct.**
  - Wrong options must be plausible (common misconceptions, neighbouring concepts) but clearly wrong by the notes.
  - Every option gets a short reason (one sentence).
  - Shuffle where the correct answer sits; don't always put it first in the array. The site shuffles at display anyway.
  - No "all of the above" or "none of the above".
  - Keep options similar in length so the longest one isn't always correct.
- `ch` = the 0-based chapter index from ctx. `p` = the printed notes page (string), as given in the read file's `pg`.
- Don't repeat the existing questions in ctx. A new angle on the same concept is fine.
- **Accuracy is everything.** Follow the notes. Where the notes are silent and the textbook would cover it, standard intro-biology facts are fine, but stay inside the module's scope.
  - Where the notes contain a known error, follow standard biology and don't test that point. Known errors:
    - M7 p.113 says β-oxidation makes glycerol.
    - M7 p.101 calls substrate-level phosphorylation hydrolysis.
    - M8 p.123 reduction step.
    - M11 p.171 telomerase "primer".
    - M11 p.174 one microtubule per kinetochore.

## Output 2: `/home/claude/biol130-interactive-/tools/final/hy_<mod>.json`
```json
{"facts":[{"t":"Short fact line, as she'd write on a cheat sheet.","p":"91","ch":0}],
 "lists":[{"title":"Four stages of cellular respiration, in order","items":["Glycolysis (cytosol)","..."],"p":"100","ch":0}],
 "pairs":[{"a":"Exergonic","b":"Endergonic","diff":"Exergonic releases free energy (ΔG < 0, spontaneous); endergonic needs an input (ΔG > 0).","qs":[{"q":"A reaction has ΔG = +5 kcal/mol. It is…","ans":"b"},{"q":"…","ans":"a"}],"p":"94","ch":5}]}
```
- **facts:** 15–25 of the highest-yield facts in the module, the things most likely to be tested. Short, specific, with the numbers and names exactly as the notes give them.
- **lists:** 3–8 things to know in order or as a set (stages, steps, components, the table rows that matter). Items are short.
- **pairs:** 6–10 pairs students confuse.
  - `diff` is one or two sentences on how to tell them apart.
  - `qs` has 2–4 short scenario or statement prompts whose answer is `"a"` or `"b"`. Include at least one of each. Each must be unambiguous.

## Style
Plain, direct, specific. No em dashes anywhere (use commas, colons, periods). No emoji. Unicode for chemistry (H₂O, NAD⁺, ΔG, 5′, α, β). No HTML.

## Checks before you finish (script them)
1. `JSON.parse` works on both files.
2. Every MC question has exactly 4 options and exactly one with `1`, and every reason is non-empty.
3. Every `ch` is a valid index from ctx and every `p` is non-empty.
4. No text duplicates (or nearly duplicates) an existing question in ctx. Compare lowercased question text.
5. Every pair question has `ans` of "a" or "b", and both answers occur.
6. No "—" character anywhere.
7. Count `src` values: about 1/3 "review".

Don't edit any other file. Don't run git. Report back in under 200 words: counts per module, and any point where the notes were unclear or wrong.
