---
name: best-brochure
description: Turn batches of math board photos into a dense tri-fold LaTeX brochure (PDF and .tex). Use when the user says "BEST BROCHURE" or sends board photos for a lesson brochure.
---

# BEST BROCHURE

## Content
- Transcribe the lesson from each batch of board photos fully and in order. Omit nothing.
- Continue the lesson numbering from roman IV (V.xx for the current chapter). Ask if the chapter has changed.
- Each batch is its own PDF.

## Layout
- Landscape A4, 3 columns, 0.5in margins, high density.
- Colour-coded boxes: blue Définition, red Théorème, green Propriété, orange Exemples/Exercices, grey Preuve.
- Attractive look: banner titles, pills, shadows.
- Aim for 2 full pages. Fill spare space with extras clearly labelled "Complément", "Exemples complémentaires", "À retenir" or "Exercices d'entraînement".

## Strict rules
- Each title keeps all its content below it.
- No box split across columns, no "(suite)" titles, no orphan sub-title at the bottom of a column.
- No hyphenation: move the whole word to the next line.
- No inline equation broken across lines.

## LaTeX hints
- Preamble: `\hyphenpenalty=10000 \exhyphenpenalty=10000 \binoppenalty=10000 \relpenalty=10000 \emergencystretch=3em`
- Use `multicol` with unbreakable `tcolorbox` boxes. Group each title with its content, and place `\columnbreak` by hand where needed.

## Check before delivering
1. Compile, then render every page to an image and inspect it.
2. Compare the text against the photos for omissions.
3. Verify the strict rules, fix and recompile.
4. Send both the PDF and the .tex file.
