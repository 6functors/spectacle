# Mathematics as Spectacle

A print edition of the essay by Yun-Hai Hsiang. All text, bibliography records,
and illustrations are local. The project builds independently of the website.

## Build

Use a full TeX Live or MacTeX installation with pdfLaTeX, Biber, and latexmk.
From the repository root, run

    latexmk -pdf -jobname=spectacle main.tex

This creates **spectacle.pdf**. Alternatively, open **main.tex** in an editor
and build with pdfLaTeX and Biber. The default job name then gives **main.pdf**.
The design uses the standard 10 pt article class, Computer Modern, and US
Letter paper. The project was tested with TeX Live 2024. Its layout follows
[Bhargav Bhatt’s lecture notes](https://arxiv.org/pdf/2611.13877), with the
epigraph set between the table of contents and the opening paragraph.

## Editing

- **essay.tex** contains the four sections, block quotations, captions, and closing lines.
- **cover.tex** contains the opening epigraph. Edit the title and author in **main.tex**.
- **references.bib** retains the citation keys from the web edition.
  Citations link to their entries. The domain names and DOIs link to the
  original sources, and the page numbers return to the citing pages.
- **spectacle.sty** controls margins, typography, quotations, figures, and the bibliography.
- **figures/** contains the two historical images used by the essay.

The source files are tracked in Git. The generated PDF and build files are ignored.
Edits in this repository are independent of the Hugo manuscript.

## Illustrations

The 1937 magazine spread is from [German History in Documents and Images](https://germanhistorydocs.org/en/nazi-germany-1933-1945/ghdi:image-3252),
© bpk / Staatsbibliothek zu Berlin. The exhibition photograph is from the
[United States Holocaust Memorial Museum](https://encyclopedia.ushmm.org/content/en/photo/degenerate-art-exhibition),
courtesy of bpk-Bildagentur. The original credits are also printed in the figure captions.
