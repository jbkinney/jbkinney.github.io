Process PDF files that have been placed in `publications/files_to_process/`.

For each PDF:

1. Read the first page to identify the publication (title, authors, journal/preprint server).
2. Determine whether it is a main paper PDF or supplementary information (SI).
3. Match it to a row in `backend/all_publications.csv` using the title and authors.
3a. **Check whether this is the published version of an existing preprint row.** A preprint row has a `preprint` URL but no `paper` URL. If the new PDF is the journal-published version of such a row (same title and authors, now appearing in a journal), treat it as a *preprint-to-published replacement*:
    - Confirm the replacement with the user before proceeding.
    - Assign a new `pub_id` reflecting the publication year and an updated short description (the old preprint's `pub_id` becomes obsolete). Example: `Petti2025_gaussian` → `Petti2026_gaugefixing`.
    - Create `publications/files/{new_pub_id}/` and move the new PDF there as `{new_pub_id}_main.pdf`.
    - For posterity, move the old preprint PDF from `publications/files/{old_pub_id}/{old_pub_id}_main.pdf` to `publications/files/{new_pub_id}/{new_pub_id}_preprint.pdf` (and any `_si.pdf` similarly to `{new_pub_id}_preprint_si.pdf`).
    - Delete the now-empty `publications/files/{old_pub_id}/` directory.
    - Replace the old preprint row in the CSV with a new row for the published version. Update: `date` (publication date — `YYYY-MM-DD` if known, else `YYYY-MM` or `YYYY`; use the CrossRef API at `https://api.crossref.org/works/{doi}` to find the exact date), `short_cite` (the year in parens must match the publication year, e.g., `Petti et al. (2026)`), `venue`, `paper` (journal URL), `pub_id`, `doi`. Preserve the original arXiv/bioRxiv URL in the `preprint` column. **Keep `led_by_kinney` unchanged from the preprint row** — do not re-evaluate it based on changes in author order between preprint and published version.
    - Because the publication year (and so `date`) and `short_cite` change, the new row will move out of the preprint's year-section into the publication year's year-section. The final sort step at the end of this prompt handles row placement automatically.
    - Drop the old preprint row entirely (do not keep it as a separate "superseded" entry).
    - Skip steps 4–7 below for this PDF (they are subsumed by this replacement workflow); then continue to step 8.
3b. **Check whether this is an accepted/in-press update for an existing preprint row.** If the paper has been accepted by a journal but there is not yet a final journal article URL/PDF/DOI, do **not** treat it as a preprint-to-published replacement. Instead, treat it as an *in-press preprint update*:
    - Confirm the journal name and in-press status with the user if they did not state it explicitly.
    - Keep the existing `pub_id`; do not create a new publication directory and do not move old files to `_preprint.pdf`.
    - Replace the existing local preprint PDFs in `publications/files/{pub_id}/` with the new PDFs from `files_to_process/`, using the normal names `{pub_id}_main.pdf` and `{pub_id}_si.pdf`.
    - Update the CSV row: set `status` to `in_press`, set `venue` to `{Journal}, in press; bioRxiv`, keep `paper` empty, preserve/update `preprint` to the latest bioRxiv URL, keep the bioRxiv DOI in `doi`, and use the latest bioRxiv posted date in `date`.
    - If the bioRxiv URL/version is not provided, query the bioRxiv API at `https://api.biorxiv.org/details/biorxiv/{doi}` and use the latest version's URL and `date`.
    - Keep PDF link labels generic on the site (e.g., `Main+SI PDF`, `Main PDF`, `SI PDF`); do not prefix them with `bioRxiv`.
4. If the matched row does not yet have a `pub_id`, assign one using the convention below and add it to the CSV.
5. Create the directory `publications/files/{pub_id}/` if it does not exist.
6. Move the file there as `{pub_id}_main.pdf` or `{pub_id}_si.pdf` (do not copy — remove from `files_to_process/`).
7. Update the CSV: set `has_pdf` or `has_si` to `TRUE` for that row. If you are creating a new row, also populate the `date` column with the most precise date available (`YYYY-MM-DD`, else `YYYY-MM`, else `YYYY`). The `date` column is the source of truth for both year and within-year ordering — there is no separate `year` column. To find the exact publication date, query the CrossRef API: `https://api.crossref.org/works/{doi}` — look for `published-online` (preferred) or `published-print` date-parts in the JSON response. If CrossRef lacks a day, try `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&id={pmid}&retmode=json` (get the PMID first via `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term={doi}[doi]&retmode=json`). For preprints, use the server's posted date.
8. Delete any duplicate files (e.g., `file (1).pdf`) from `files_to_process/`.
8b. If a publication now has both `{pub_id}_main.pdf` and `{pub_id}_si.pdf`, combine them into `{pub_id}_all.pdf` using `pdfunite` (available at `/usr/local/bin/pdfunite`).

After all PDFs have been processed:

9. For each newly processed PDF where `led_by_kinney` is TRUE, read the full text (or at least the first and last pages, data availability section, and any code/software section) to look for:
   - **GitHub links** (e.g., github.com/...) — add to the `github` column if not already populated.
   - **ReadTheDocs links** (e.g., *.readthedocs.io) — add to the `readthedocs` column if not already populated.
   - **PyPI package names** that might imply a ReadTheDocs site — flag these for the user.
   - Only populate `github` and `readthedocs` for `led_by_kinney=TRUE` publications.
10. **Re-sort the CSV globally by running `uv run --no-project backend/sort_publications.py`.** This is the final step on the CSV — do not hand-sort rows. The script sorts within each year by: (1) `led_by_kinney=TRUE` first, (2) preprints (row has a `preprint` URL but no `paper` URL) before published, (3) most recent `date` first, with rows missing month/day falling to the end of their subgroup. Year-level ordering on the website is automatic; the CSV's year-section ordering is preserved by the script.
11. **Start a local preview server so the user can check the changes.** If anything on the website was altered (CSV rows, PDFs, etc.), check whether a server is already running with `lsof -nP -iTCP:8000 -sTCP:LISTEN`; if not, start one from the repository root in the background with `python3 -m http.server 8000`. Then give the user the link to the publications page: <http://localhost:8000/publications/> (remind them to hard-refresh, Cmd+Shift+R, since the browser may cache the CSV).
12. Report to the user what was processed, what links were found, and any issues.

Notes:
- PDFs and SI should be stored for ALL publications AND preprints (both led_by_kinney=TRUE and FALSE).
- Any `preprint` URL pointing to bioRxiv should always point to the latest available manuscript version, not an older version. Query `https://api.biorxiv.org/details/biorxiv/{doi}` when needed and use the highest version number's URL and posted date.
- GitHub and ReadTheDocs links should only be populated for `led_by_kinney=TRUE` entries.

Reference files:
- CSV: `backend/all_publications.csv`
- File storage: `publications/files/{pub_id}/{pub_id}_main.pdf` and `{pub_id}_si.pdf`
- pub_id convention: `FirstauthorYEAR_shortdesc` (e.g., `Kinney2010_sortseq`)
