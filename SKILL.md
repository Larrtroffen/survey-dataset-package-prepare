---
name: survey-dataset-package-prepare
description: "Prepare a complete research-ready dataset package from a pile of raw survey files (exports, datamaps, questionnaires, drafts, codebooks): individual-level data, aligned codebooks, formal Word/PDF questionnaires, Excel/CSV/SPSS/Stata/R exports, clean file metadata, and verified deliverables."
---

# Prepare Survey Dataset Package

Use this skill when given a pile of raw survey materials — platform exports, datamaps, original or draft questionnaires, old codebooks, partial datasets — and asked to produce a professional, research-ready dataset package. Also use it to audit or rebuild an existing package.

The goal is a reproducible, self-describing package where **data, codebook, and questionnaire describe the same instrument and variables**, in ready-to-use formats for research.

## 0. Non-negotiables

- Work from a reproducible pipeline (scripts + master metadata), not one-off manual cell edits. A rebuild from raw files must reproduce all outputs.
- Never invent question text, option labels, value codes, sample sizes, or questionnaire wording. Every label comes from a source file, explicit user instruction, or documented inference; mark any inference clearly in notes and keep raw codes.
- Never silently discard raw items or observations. If a source instrument and the raw export disagree, keep the **fielded codes present in the raw data**, resolve the wording from the best source, and record the decision in the data-processing notes.
- Do not include sample sizes, percentages, or findings in the questionnaire itself; it is an instrument. Sample counts belong in the codebook's descriptive sheet and data documentation.
- Keep the package free of internal/processing columns (`source_file`, `batch`, `IP`, `submit_time`, `duration_sec`, `raw_id`, `raw_total_score`, platform-specific internal fields, etc.).
- Raw data remain individual-level unless aggregation is explicitly requested.
- Author/creator metadata is whatever the commissioning organization specifies; comments/descriptions/subjects/keywords are cleared on all generated files.

## 1. Intake: turn the pile into an inventory

Before building anything, inventory every provided file and classify it:

1. Raw response exports (`.xlsx`, `.csv`, `.sav`, `.dta`, platform exports).
2. Data dictionaries/datamaps (variable names, question numbers, value labels, item texts).
3. Instruments: original questionnaire DOCX/PDF, fielded online survey pages, draft versions, translations.
4. Older datasets, prior codebooks, city/geography lists, experiment/scenario protocols, prompts, READMEs.
5. Duplicate or superseded versions; note dates, hashes, row counts, and which file is authoritative.

Write a small intake note (or `DECISIONS.md`) recording:
- which files were used and why;
- which questions/options came from which source;
- any draft-vs-fielded discrepancy (renumbered items, option codes, missing/extra questions, changed scale);
- unresolved gaps and how they were handled.

At the end the intake note can become the concise “数据清洗与处理说明” for the package; it should not be embedded as clutter inside Excel data sheets.

## 2. Reconcile data, instruments, and definitions

- Identify the unit of observation (respondent-level wide table normally) and all identifier/geography columns required by the user (`id`, `country`, `province`, `city`, city/country codes, etc.).
- Confirm question numbering and matrix item naming from the datamap/export (`Q1`, `Q2r1`, `Q4_1r1`, `S1_Q32`, etc.). Never renumber variables silently; if the requested questionnaire order differs from dataset variable numbers, show variable codes separately in the questionnaire/documentation.
- Check every raw field: dtype, observed range, value counts, missingness, impossible values, constant fields.
- Distinguish structural skips from nonresponse by crosstabs/routing checks. Verify the instrument's skip logic against the actual data and carry the validated routing into the codebook and questionnaire.
- Watch for encoded option indices: raw values may be option order codes rather than substantive values (e.g. year dropdown codes); verify with the instrument/distribution, keep raw codes, put the code→label mapping in value labels.
- Check code-order reversals between matrix/branch questions; never assume the same order across instrument versions.
- Watch for country/context-dependent wording and pipe text; capture both base wording and context variants in the codebook.
- Check multi-select/mutually exclusive “don't know/other” options; preserve missing categories as codes with labels rather than converting them to NA.
- Check duplicates and geography coverage; verify city lists and overlaps when multiple raw batches are combined.
- For experimental modules: identify assignment arms/markers and scenario values; include complete scenario/protocol texts in the questionnaire if they exist in source materials; do not leave placeholders.

## 3. Package structure

Create one package per distinct instrument/sample so questionnaires are not forced together. Adapt names to the user's requested naming, but keep the professional layout:

```text
<Dataset>/
  01_问卷/                 # Word + PDF questionnaires (languages as requested)
  02_Codebook/             # Full codebook workbook
  03_Dataset/formats/
    Excel/                 # data sheet + Codebook sheet
    CSV/
    SPSS/
    Stata/
    R/
  README_数据说明.md
  数据清洗与处理说明.md
```

If the user asks for multiple formats: always supply Excel, CSV, SPSS, Stata, and R. SPSS/Stata/R must embed variable labels and value labels; no separate label spreadsheets should be needed to read them.

## 4. Dataset build

- Keep all raw item values unchanged (only blank/empty text → system missing unless the user sets another rule); preserve row order.
- Clean open text minimally: strip whitespace; map placeholders like `(空)`/`无` to missing only when appropriate; preserve substantive text.
- Use the dataset `id` from the source identifier or sequential stable ID as appropriate; avoid leaking emails/IPs/internal platform IDs.
- Remove processing/provenance/score/source columns.
- Construct one master metadata object per dataset containing for every variable: variable name, question number, question text (language variants), value labels (variants), item/subitem label, routing, country context, notes.
- Use the same metadata object to generate:
  1. the cleaned dataset,
  2. the codebook,
  3. embedded labels for SPSS/Stata/R,
  4. questionnaire variable/routing annotations.
- Validate every output against raw data row-by-row (shape, column order, values, missing masks). Use deterministic scripts and argparse/config where helpful.

## 5. Codebook

The standalone codebook workbook must have exactly two sheets:

1. `1_Descriptive` — dataset overview, sample counts by country/region/province/city, city coverage, etc. Plain black-and-white tables; no colored boxes, no merged cells, no decorative banners or metadata rows like “数据日期：…”.
2. `2_Codebook` — one row per variable, including:
   - variable name
   - question number
   - variable label (all requested languages)
   - full question text (all requested languages)
   - value labels (all requested languages)
   - skip/routing logic
   - country/context wording (if applicable)
   - valid n and missing n (from the dataset)
   - short notes (material decisions only; not sample counts or prose essays)

The dataset Excel workbook must also include a `Codebook` sheet containing the exact variable-level rows from `2_Codebook` (one row per data column), so the data file is self-describing. The full two-sheet codebook still remains in `02_Codebook/`.

Keep codebook labels complete for every non-missing numeric code; verify this programmatically.

## 6. Questionnaires (Word + PDF)

The questionnaire is a formal instrument, not a results report.

- Use a clean black-and-white A4 layout, formal Chinese/English typography, page numbers only.
- **Match the authoritative original document design**:
  - exact title;
  - exact preface/卷首语;
  - right-aligned institution/signature line;
  - original question sequence, numbering, section flow, and closing placement;
  - original scale anchors, matrix styles, and option wording.
- Remove self-invented subtitles, bullet instruction blocks, or decorative section headings unless they come from the original instrument; retain only necessary instructions/routing.
- Remove headers from every Word and PDF questionnaire; keep footer page numbers only.
- Put variable names and routing rules in restrained blue notes under each question/block so the instrument maps to the dataset and codebook. These notes must contain **logic only**: no sample sizes, counts, percentages, findings, or “本数据中…”.
- For branching instruments, print each branch clearly (phone/online; hotline/platform; screening branches) and preserve variable codes for all branches.
- If the source questionnaire omits items that exist in the raw data, add them back in their logical place, adjust numbering, and record the decision. Do not drop real variables to force a draft match.
- Preserve complete experiment/scenario texts and all 8/16 factorial combinations if the dataset records scenario assignments; use compact tables or grouped descriptions rather than placeholder notes.
- Render-check every questionnaire after the final build:
  - A4, page count, readable typography;
  - no question prompt stranded from its options across a page break;
  - no overflowing tables or clipped blue notes;
  - page 2 has no header;
  - cover title/preface/signature exact;
  - every dataset variable appears in the text.

## 7. Format exports

Generate from the verified CSV/DataFrame plus the metadata object, never from separate hand-maintained labels.

- Excel dataset: `data` sheet first, `Codebook` sheet second; values as values (no formulas), freeze header row, filters optional.
- CSV: UTF-8 with BOM for Chinese/Unicode labels or plain UTF-8 as convention; consistent column order with codebook.
- SPSS/Stata/R: export with R (`haven` etc) using generated schema/var-label/value-label files; embed labels and value labels.
- Re-read every format programmatically and validate: dimensions, variable order, labels, value labels, missingness, sentinel rows.

## 8. Metadata sanitization

Run a dedicated sanitizer after all deliverables are assembled and wire it into the pipeline:

- Set author/creator/last-modified-by to the user-specified organization name for all Word/Excel/PDF files.
- Clear comments, descriptions, subject, keywords, category, content status, and similar note fields.
- PDF: set Author/Creator/Producer to the organization, keep the document title, clear Subject/Keywords, remove XMP metadata.
- DOCX/XLSX: rewrite `docProps/core.xml` and blank tool/company fields in `docProps/app.xml`; remove traces of `python-docx`, `openpyxl`, `generated by …`, template dates.
- SPSS/Stata/R/CSV: keep variable/value labels; clear dataset comments if present; do not add notes or author fields as dataset labels.
- Clean filesystem extended attributes where the OS permits.

## 9. Verification and delivery

Provide and run one-command build and verification scripts. Verification must be assertions over actual files, not manual eyeballing alone:

- row/column counts, unique IDs, no forbidden processing columns;
- codebook row count/order equals dataset columns; valid/missing counts match;
- all observed numeric codes covered by value labels;
- raw equality for item columns (modulo documented missing-text normalization);
- every questionnaire variable code present; title/preface/signature checked; headers empty; sample-size text absent;
- dataset Excel has `data` + `Codebook` sheets with equal field rows;
- SPSS/Stata/R readback: shapes, labels, value labels, sentinel values;
- metadata audit: author set, comments/descriptions empty, no tool-name traces;
- rendered page inspection and page count.

Report only observed results. Include a short `README_数据说明.md` describing the package structure, sample coverage, format contents, and known limitations, and a concise data-cleaning note for decisions.

If and only if the user asks, copy the final deliverables to their requested archive/second machine and verify with a dry-run/checksum; archive destinations are a delivery choice, not part of the reusable dataset-building contract.
