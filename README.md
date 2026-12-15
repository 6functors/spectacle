# Mathematics as Spectacle

A print edition of the essay by Yun-Hai Hsiang. All text, bibliography records,
and illustrations are local. The project builds independently of the website.

## Build

Use a full TeX Live or MacTeX installation with LuaLaTeX, Biber, and latexmk.
From the repository root, run

    latexmk -lualatex -jobname=spectacle main.tex

This creates **spectacle.pdf**. Alternatively, open **main.tex** in an editor
and build with LuaLaTeX and Biber. The default job name then gives **main.pdf**.
The fonts are EB Garamond and Source Sans Pro from TeX Live. The project
was tested with TeX Live 2024.

## Editing

- **essay.tex** contains the four sections, block quotations, captions, and closing lines.
- **cover.tex** contains the title page, epigraph, and original TikZ drawing.
- **references.bib** retains the citation keys from the web edition.
  Citation numbers link to entries and the titles link to the original sources.
- **spectacle.sty** controls the 176 × 246 mm page, typography, running heads, and bibliography.
- **figures/** contains the two historical photographs used by the essay.

The source files are tracked in Git. The generated PDF and build files are ignored.
Edits in this repository are independent of the Hugo manuscript.

## Illustrations

The 1937 magazine spread is from [German History in Documents and Images](https://germanhistorydocs.org/en/nazi-germany-1933-1945/ghdi:image-3252),
© bpk / Staatsbibliothek zu Berlin. The exhibition photograph is from the
[United States Holocaust Memorial Museum](https://encyclopedia.ushmm.org/content/en/photo/degenerate-art-exhibition),
courtesy of bpk-Bildagentur. The original credits are also printed on the plate.
