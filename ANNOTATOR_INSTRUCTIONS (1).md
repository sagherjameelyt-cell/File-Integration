# SafeApply annotation - instructions (for the two annotators)

Thank you for helping. This takes about 2-3 hours for 150 cases (about 1 minute each). Work alone; do not talk to the other annotator about the cases.

## What you do
1. Open `annotator_X.html` in Chrome or Edge (double-click; no internet needed). X is your number (1 or 2).
2. For each case you see: (1) an **update snippet** written by an AI assistant, and (2) a **diff** showing how a program merged that snippet into the original file.
3. Decide: is the merged file exactly what the snippet asks for?
   - **CORRECT**: every new or changed line from the snippet is in the file at the right place, the lines marked `... existing code ...` are kept, and nothing else was changed, lost or added.
   - **WRONG**: a change is missing or in the wrong place, original code was lost, extra or unrelated lines appear, a `... existing code ...` line was left in the file, or the code is broken.
   - **UNSURE**: you truly cannot decide. Use it rarely.
4. If WRONG, choose the main reason from the list.
5. Ignore differences that are only spaces, tabs or blank lines, **unless indentation carries meaning** (Python, YAML, Makefile, reStructuredText, Markdown lists). There, moving a line to another indentation level is WRONG.
   - **Instruction comments:** some snippets contain notes like `# remove foo()` or `// removed X`. They are instructions, not code. The named code must be gone, and the note itself must NOT appear in the merged file (if it does: WRONG).
   - **Duplicates:** if the same block now appears twice, choose WRONG.
6. Press **Save my answers (CSV)** at the end (you can also press it earlier and later again). Send back the file `annotator_X.csv`.

Your answers are saved automatically in your browser, so you can close the page and continue later **on the same computer and browser**. Keys: 1 = CORRECT, 2 = WRONG, 3 = UNSURE, N = next, P = back.

## Tips
- Read the snippet first, then the diff. Green lines (+) were added, red lines (-) were removed.
- A snippet line that is a comment like `// ... rest of code ...` is a *placeholder*: it means "keep the original lines here". It must NOT appear in the merged file.
- If the snippet changes a line, the old version of that line must be gone (red -) and the new one present (green +).
- You do not need to run the code. Judge from what you see.
