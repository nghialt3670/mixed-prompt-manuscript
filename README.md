# Mixed-Prompt

**Working draft for the International Journal of Computer Vision**

Open [main.tex](main.tex) in Overleaf or compile it locally. The source tree contains only the current paper and its dependencies. The central question is whether a visual reference helps a frozen image editor select an instance that a listener can already identify from text.

## Reading and editing

Teal **Draft plan** paragraphs describe missing evidence or writing tasks. Set \showplansfalse in main.tex to hide them for a reading copy. Empty table cells marked with dashes await measurements. Hiding the notes does not make the manuscript ready for submission.

| File | Purpose | Next revision |
|---|---|---|
| [Abstract](sections/00-abstract.tex) | State the question and approach | Add the measured effect and scope |
| [1. Introduction](sections/01-introduction.tex) | Motivate the work with the bench example | Select a paired teaser |
| [2. Related work](sections/02-related-work.tex) | Position the approach | Expand the literature on referring expressions and spatial control |
| [3. Method](sections/03-method.tex) | Define the slot, attention distribution and losses | Verify attention settings and add pseudocode |
| [4. Benchmark](sections/04-benchmark.tex) | Explain reference verification and sampling | Replace development counts with the locked evaluation split |
| [5. Experimental design](sections/05-experimental-design.tex) | Define comparisons, scores and pairing | Finalize the primary outcome and baseline protocols |
| [6. Results](sections/06-results.tex) | Test the relationship between length and paired gain | Populate the table and add plots with uncertainty |
| [7. Analysis](sections/07-analysis.tex) | Test target switching and robustness | Run controls, ablations and timing measurements |
| [8. Human evaluation](sections/08-human-evaluation.tex) | Validate difficulty and judgments | Confirm study design, approvals and consent |
| [9. Discussion](sections/09-discussion.tex) | Delimit interpretation | Add measured failure frequencies |
| [10. Conclusion](sections/10-conclusion.tex) | Connect the method to the question | Summarize supported findings |
| [Declarations](sections/declarations.tex) | Record disclosures and availability | Confirm details with all authors |

## Build

Run the following inside this directory with TeX Live and BibTeX installed.

    latexmk -pdf main.tex

Alternatively run pdfLaTeX, BibTeX on main, then pdfLaTeX twice. The generated main.pdf is ignored by Git. The author list is in [authors.tex](authors.tex). The Springer class and author–year bibliography style are beside main.tex. Edit [references.bib](references.bib) for citations.

The figures directory contains portable PDF exports. Update the editable diagrams in the project documentation and refresh the matching PDF copies here. Check the rendered captions, references and figures after each export.

Before submission, replace all planning notes and provisional values, verify the references, confirm the applicable declarations and prepare the source bundle following the [IJCV submission guidelines](https://link.springer.com/journal/11263/submission-guidelines).
