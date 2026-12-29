# CSE 200 — Assignment 2: Affinity Diagramming (Presentation & Technical Report)

LaTeX **Beamer presentation** and **technical report** on **Affinity Diagramming** (*collaborative sensemaking through bottom-up data clustering*), completed by **Section B1 — Group 5** for **CSE 200: Technical Writing and Presentation** at Bangladesh University of Engineering and Technology (BUET).

## Deliverables

### 1. Technical Report — `report.tex` / `report.pdf`
- **Title:** *Affinity Diagramming: A Technical Report on Collaborative Sensemaking Through Bottom-Up Data Clustering*
- **Format:** `article` (`12pt`, `a4paper`, 1-inch margins, 1.5 spacing) with `amsmath`/`amsthm`/`amssymb`, `tikz`, `pgfplots`, `booktabs`, `subcaption`, `fancyhdr`, and `hyperref`
- **Sections (10):**
  1. Introduction
  2. Historical Evolution
  3. The Five-Step Process
  4. Mathematical Foundations (Bell number `B_n` groupings, `O(N^2)` vocal debate vs. `O(N)` silent sorting)
  5. The Psychology of Silence
  6. Group Dynamics in Real-World Sessions
  7. Physical versus Digital Media
  8. Applications and Evaluation (including Jaccard similarity index)
  9. The Future: AI-Assisted Clustering
  10. Conclusion

### 2. Beamer Presentation — `B1-Group5.pdf` & Member Decks
Custom sticky-note-inspired 16:9 **Beamer** theme (`URW Gothic` display, `Bitstream Charter` prose, `Helvetica` data; built with `tikz`, `pgfplots`, `tcolorbox`, `booktabs`, `colortbl`):

| File | Presenter | Section |
| :--- | :--- | :--- |
| `2305089.tex` | Dipbroto Karmokar Dip (`2305089`) | Part 1 — Foundations |
| `2305073.tex` | Mahdiat Tarannum (`2305073`) | Part 2 — Group Dynamics & Practice |
| `2305086.tex` | Anindya Nag Arghya (`2305086`) | Part 3 — Applications & Future (+ References) |
| `B1-Group5.pdf` | Combined Group 5 deck | Final compiled presentation PDF |

## Repository Structure

```text
.
├── report.tex / report.pdf        # Technical report source and compiled PDF
├── B1-Group5.pdf                  # Combined presentation slides PDF
├── 2305089.tex                    # Part 1 — Foundations (Beamer)
├── 2305073.tex                    # Part 2 — Group Dynamics & Practice (Beamer)
├── 2305086.tex                    # Part 3 — Applications & Future (Beamer)
├── images/                        # affinity_wall.jpg, with_affinity.jpg, without_affinity.jpg
├── img_*.png                      # Timeline figures (1960s cards, 1990s sticky notes, Miro, FigJam, AI)
├── anchoring_bias_image.png       # Cognitive bias illustration
├── with_affinity_diagramming.png  # Workflow illustration
└── README.md
```

## How to Compile

Run `pdflatex` **twice** (for table of contents, cross-references, and Beamer slide totals):

```bash
# Technical report
pdflatex report.tex
pdflatex report.tex

# Individual Beamer slide decks
pdflatex 2305089.tex && pdflatex 2305089.tex
pdflatex 2305073.tex && pdflatex 2305073.tex
pdflatex 2305086.tex && pdflatex 2305086.tex
```

Pre-compiled PDFs are included directly as `report.pdf` and `B1-Group5.pdf`.

## Course & Team Info

- **Course:** CSE 200 — Technical Writing and Presentation (BUET)
- **Instructor:** Ms. Novia
- **Group:** Section B1, Group 5
  - Mahdiat Tarannum (`2305073`)
  - Anindya Nag Arghya (`2305086`)
  - Dipbroto Karmokar Dip (`2305089`)
