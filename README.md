# Resume (Qingliu Wu)

LaTeX source for English (`resume.tex`) and Chinese (`resume-zh.tex`) resumes.

## Latest Compiled PDFs

Automatically built by GitHub Actions on every push to `main` and published to the rolling [`latest` release](https://github.com/Micuks/resume/releases/tag/latest):

- [`Qingliu-Wu-Resume-EN.pdf`](https://github.com/Micuks/resume/releases/download/latest/Qingliu-Wu-Resume-EN.pdf) — English Resume
- [`Qingliu-Wu-Resume-ZH.pdf`](https://github.com/Micuks/resume/releases/download/latest/Qingliu-Wu-Resume-ZH.pdf) — 中文简历

## Local Build

```bash
make all      # Build both resume-en.pdf and resume-zh.pdf
make en       # Build English PDF only
make zh       # Build Chinese PDF only
make preview  # Render PNG previews into preview/
make clean    # Remove LaTeX auxiliary files
```
