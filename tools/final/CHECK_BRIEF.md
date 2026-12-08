# Brief: fact-check the final exam question bank (BIOL 130)

A first-year student's BIOL 130 final (all multiple choice, cumulative) is in 5 days. Other writers produced new questions and high-yield sheets. You did not write them. Check them hard, because a wrong "correct answer" teaches her the wrong thing right before the exam.

## Files to check (for the modules named in your task)
- `/home/claude/biol130-interactive-/tools/final/mc_<mod>.json`: multiple choice questions `{ch,p,src,q,opts:[[text,1|0,reason],...]}`
- `/home/claude/biol130-interactive-/tools/final/hy_<mod>.json`: `{facts:[{t,p,ch}], lists:[{title,items,p,ch}], pairs:[{a,b,diff,qs:[{q,ans}],p,ch}]}`

## Authority
- The course notes as text: `/home/claude/biol130-interactive-/read/<mod>.js` (`window.READ_DATA`; `{h,pg}` blocks give printed pages).
- Chapter list and existing data: `/tmp/claude-0/-home-claude/881106c1-29be-5aee-9e92-a7b48eda3b94/scratchpad/ctx/<mod>.json`.
- Standard intro cell biology (Campbell / Alberts / *Biology: How Life Works*), where the notes are silent.
- Where the notes and standard biology conflict, don't test that point at all. Known notes errors:
  - M7 p.113 says β-oxidation gives glycerol.
  - M7 p.101 calls substrate-level phosphorylation hydrolysis.
  - M8 p.123 reduction step.
  - M11 p.171 telomerase "primer".
  - M11 p.174 says one microtubule per kinetochore.
  - M5 p.83 says tRNA genes are in the nucleolus.

## For every multiple choice question, check
1. The marked correct option is actually correct, per the notes.
2. No wrong option is also defensibly correct, including by a strict reading. "Which is NOT" questions need exactly one option that is not true.
3. The question stem is unambiguous and its scope matches what the notes teach.
4. The reasons are accurate.
5. `p` is the right printed page (within a page or two) and `ch` is the right chapter.
6. The correct option is not a giveaway. It shouldn't be clearly longer, more specific or more hedged than the other three. If it is, rewrite the distractors (or trim the correct one) so all four are similar in length and style.

## For high-yield items, check
- Every fact and list item is accurate, with numbers exactly as the notes give them.
- Each pair's `diff` is accurate.
- Every pair prompt has exactly one right answer, and `ans` points to it.

## Fix in place
- Edit the JSON files directly: correct the answer, rewrite the option, fix the page, or delete the item if it can't be saved.
- Keep the format valid. Every question keeps exactly 4 options and exactly one correct.
- No em dashes. No HTML.
- After editing, re-run these checks with a script:
  - JSON.parse works on each file.
  - 4 options each, one correct.
  - Valid `ch` against ctx.
  - Pair `ans` is "a" or "b".

## Report (under 300 words)
- Counts checked.
- Every change you made: file, question start, and what was wrong (one line each).
- Anything you were unsure about.
Don't edit other files. Don't run git.
