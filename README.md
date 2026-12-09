# blackstudy-pdfs

PDF files for [BlackStudy](https://blackstudy.pages.dev), served straight to the
browser from jsDelivr:

```
https://cdn.jsdelivr.net/gh/blackstudy/blackstudy-pdfs@main/subjects/<slug>/<file>.pdf
```

## Layout

```
blackstudy-pdfs/
└── subjects/
    └── <subject-slug>/          matches the slug in blackstudy-resources
        ├── unit-1-notes.pdf
        └── unit-2-normalisation-v2.pdf
└── exams/                       programme-wide documents (date sheets)
    ├── bca-iii-dec-2026.pdf
    └── cbse-xii-2027.pdf
```

Subject slugs are defined in
[`blackstudy-resources/subjects/`](https://github.com/blackstudy/blackstudy-resources).
Keep them identical or the manifest and the file will drift apart.

## Hard rules

1. **Max 20 MB per file.** That is jsDelivr's documented default for GitHub
   files. Compress first (`ghostscript`, `pdftoppm -jpeg -r 150`); if a file
   genuinely needs more, open an issue at `jsdelivr/jsdelivr` to raise the limit
   for this repo. Files over 100 MB are rejected by git outright.
2. **Never rewrite history to replace a PDF.** Old blobs stay in git forever
   anyway, so force-pushing buys nothing and breaks everyone's clone. Add a new
   file with a version suffix instead: `unit-1-notes-v2.pdf`, then delete the old
   file in a normal commit.
3. **kebab-case ASCII filenames.** `unit-2-normalisation.pdf`, not
   `Unit 2 (Final) FINAL.pdf`. No spaces, brackets, or non-ASCII characters —
   they become %XX in URLs and everyone shares the ugly link.
4. **One folder per subject, no nesting below it.** 2000 subjects in flat
   directories is unmanageable; deeper trees are unshareable.
5. **Keep the repo under 4 GB.** Past that we split by programme
   (`blackstudy-pdfs-bca`, `-btech`, …) rather than by subject.

## This repo is public and permanent

jsDelivr copies every file it serves into permanent storage — it keeps serving
the PDF even after you delete it here. So:

- **Never commit paid or premium material.** It becomes free forever.
- **Never commit anything you would take down.** Assume it is archived.
- No personal data, no answer keys you do not have the right to distribute.

## Adding a PDF

```powershell
copy your.pdf subjects\my-subject\unit-3-transactions.pdf
git add -A
git commit -m "Add DBMS unit 3 notes"
git push
```

Branch URLs are cached by jsDelivr for up to 12 hours. Tag a release
(`git tag pdfs-YYYY-MM-DD && git push --tags`) if a file must be live at once.
