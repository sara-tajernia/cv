# Sara Tajernia - CVs

This repository contains two focused versions of Sara Tajernia's CV:

- [Educational CV](education/sara-tajernia-educational-cv.pdf) - education, research, teaching assistance, and academic projects
- [Work CV](work/work-cv.pdf) - AI development, computer vision, RAG, multimodal systems, and related experience

The LaTeX sources use the ModernCV banking style and are compiled with XeLaTeX.

## Build

Run XeLaTeX twice from the relevant folder so document metadata and links are stable:

```bash
xelatex -interaction=nonstopmode -halt-on-error sara-tajernia-educational-cv.tex
xelatex -interaction=nonstopmode -halt-on-error sara-tajernia-educational-cv.tex
```

```bash
xelatex -interaction=nonstopmode -halt-on-error work-cv.tex
xelatex -interaction=nonstopmode -halt-on-error work-cv.tex
```

Portfolio: [sara-tajernia.github.io](https://sara-tajernia.github.io/)  
Academic profile: [sara-tajernia.github.io/educational](https://sara-tajernia.github.io/educational/)
