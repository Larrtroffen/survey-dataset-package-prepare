# Survey Dataset Package Cleanup

An agent skill for turning a pile of raw survey materials — platform exports, datamaps, original or draft questionnaires, old codebooks, partial datasets — into a complete, research-ready dataset package.

## What it covers

- Intake and reconciliation of messy raw files and conflicting questionnaire versions
- Individual-level dataset cleaning with stable IDs and no processing/provenance columns
- Two-sheet codebook (`1_Descriptive`, `2_Codebook`) plus a `Codebook` sheet inside the dataset Excel workbook
- Formal Word/PDF questionnaires aligned to the original instrument: title, preface, signature, question order, options, routing logic, and scenario texts
- Excel, CSV, SPSS, Stata, and R exports with embedded variable/value labels
- Document metadata sanitization (configurable author, cleared comments/descriptions)
- Reproducible pipeline, programmatic verification, and rendered-layout checks

## Files

- `SKILL.md` — the complete skill instructions and workflow

## Installation

Copy `SKILL.md` into your agent's skills directory, or keep this repository checked out and point your skill loader at it. The skill follows the standard `SKILL.md` frontmatter format (`name`, `description`).

## Design principles

- Data, codebook, and questionnaire must describe the same instrument and variables.
- Keep raw item codes; map labels through one master metadata source.
- Never put sample sizes or findings in a questionnaire; it is an instrument, not a results report.
- Match the authoritative instrument's cover/preface/order rather than inventing a new questionnaire style.
- Verify every output from the actual files, not from assumptions.
