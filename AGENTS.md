# CV update instructions

## Repo and branches
- Make changes on `main` first, then merge `main` into `submitted`.
- `submitted` is the version for job applications. It differs from `main` only by submission-status comments in the bib: "Submitted to…" and "Under revision at…".
- Commit locally. **Ask before pushing**, and run `git fetch` first because the owner sometimes edits on GitHub.
- Don't revert the owner's edits. Where their GitHub changes and yours overlap, keep theirs.

## Source of truth
- `epperly_ethan.bib` is the only place to edit publications. `cv/publications.tex`, `cv/selected.tex`, `README.md` and `cv.pdf` are generated; never edit them by hand.
- Other sections are hand-edited in `cv/*.tex`.
- Every section is ordered newest first. Sort by end year, then start year.

## Bib conventions
- Alphabetical fields; page ranges use `--`; arXiv links are `https` and unversioned.
- "To appear" papers use "…, to appear" in the journal or booktitle. Once published, add volume, issue, pages and DOI, and drop "to appear".
- Free-text lines after an entry's closing `}` become notes. These comment lines also work:
  - `% bold` makes the note bold-italic.
  - `% selected` puts the paper in the Selected Publications list.
  - `% submitted: X` prints "Submitted to X."
  - `% under revision: X` prints "Under revision at X."
- Keep the submission comments on `submitted`, and remove them once a paper is accepted.
- Keep the name variants exactly as they are: "Ethan N. W. Epperly" and "Ethan N. Epperly" are deliberate.
- Take details from Crossref, arXiv, or the journal page. Don't guess anything you can't verify.

## Build
- Run `./build.sh` with the sandbox disabled. It regenerates the publication files and README, then builds with xelatex.
- `make_cvpubs.py` and `readme/` are gitignored and exist only locally. Cloud checkouts won't have them.
- The build stops on a FontAwesome error and drops the contact-line icons. To fix that, run `xelatex cv.tex` twice more with `TEXINPUTS` pointing at a copy of `fontawesome.sty` whose `\newfontfamily{\FA}` line has `[Extension=.otf]`. The error "Command \FA already defined" afterwards is harmless.
- `./build.sh` builds `cv.pdf`, `publications.pdf` (publication list only) and `README.md`; all three are tracked. `publications.tex` and `cv.tex` share `cv/preamble.tex` (layout, fonts, name and contact info) and both read `cv/publications.tex`. The FontAwesome workaround applies to `publications.tex` too.
- Check that `cv.pdf` is 6 pages, both PDFs still have FontAwesome, and shows the changes.
- On merge conflicts in `cv.pdf`, `README.md` or `cv/publications.tex`, rebuild instead of merging by hand. Check that the submission statuses survived.

## Copying the CV
- Job-folder copies, for example `~/Documents/Jobs/2027/Stanford CS/ethan_epperly_cv.pdf`, come from the `submitted` build. Ask before overwriting.
