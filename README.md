# Moodle Book QA and Recovery Toolkit

## Overview

The Moodle Book QA and Recovery Toolkit is a Python-based command-line application for auditing, reconstructing, and recovering exported Moodle Book IMS Content Packages.

The toolkit is designed to support:

- accessibility QA
- structural review
- Moodle Book governance
- offline accessibility triage
- Moodle Book recovery workflows
- Word document reconstruction
- long-term preservation of Moodle Book content

The system works entirely offline against exported IMS packages and does not directly modify live Moodle content.

---

# Project Goals

The toolkit was developed to address common institutional challenges associated with Moodle Books, including:

- inconsistent accessibility practices
- missing source Word documents
- direct editing inside Moodle over multiple academic years
- lack of scalable QA workflows
- risks associated with updating legacy Moodle Books
- limited visibility into accessibility and structural issues
- difficulty recovering editable source material

The system provides a low-risk export-based workflow:

```text
Moodle Book
→ IMS export
→ local QA audit
→ review report
→ optional DOCX reconstruction
→ optional remediation workflow
→ optional Moodle re-import
```

---

# Current Capabilities

## Accessibility QA

The toolkit currently checks:

- missing image alt text
- empty image alt text
- weak/generic alt text
- broken image references
- heading hierarchy skips
- tables without semantic headers
- link visibility risks
- weak link text
- inline styling risks
- CSS accessibility concerns
- optional semantic heading review

## Reporting

The toolkit generates:

- Markdown QA reports
- plain text QA reports
- CSV issue summaries
- package inventories
- accessibility triage summaries

## IMS Package Handling

The toolkit can:

- extract Moodle IMS ZIP packages
- inspect HTML content
- inspect CSS files
- inspect media assets
- preserve package structure
- analyse Books offline without Moodle access

## DOCX Reconstruction

The toolkit can reconstruct editable Word documents directly from Moodle Book exports.

Supported workflows include:

- separate chapter DOCX reconstruction
- combined Moodle Book DOCX reconstruction
- image/media preservation during reconstruction
- chapter title-based file naming

Example outputs:

```text
01_introduction_to_r.docx
02_data_visualisation.docx
03_linear_models.docx
```

Combined output example:

```text
phm102_moodle_book_import_v2_test_combined.docx
```

---

# Example Workflow

```text
Moodle Book
→ Export IMS Content Package
→ Run QA Audit
→ Review Findings
→ Optional DOCX Reconstruction
→ Optional Remediation
→ Optional Moodle Re-import
```

---

# CLI Examples

## Run QA Audit

```bash
python src/moodlebook_qa/cli.py audit "input/original/example_moodle_book.zip"
```

Optional advisory checks:

```bash
python src/moodlebook_qa/cli.py audit "input/original/example_moodle_book.zip" --include-optional
```

## Export Separate DOCX Files

```bash
python src/moodlebook_qa/cli.py export-docx "input/original/example_moodle_book.zip"
```

## Export Combined DOCX File

```bash
python src/moodlebook_qa/cli.py export-docx "input/original/example_moodle_book.zip" --single-docx
```

---

# Dependencies

Recommended:

- Python 3.11+
- beautifulsoup4
- pandoc

---

# Project Status

Current status:

```text
Advanced working prototype
```

Implemented:

- IMS extraction
- HTML/CSS inspection
- accessibility QA reporting
- Markdown reporting
- TXT reporting
- CSV reporting
- combined HTML reconstruction
- DOCX reconstruction
- image-preserving Word reconstruction
- combined Moodle Book reconstruction
- chapter-based DOCX exports

Potential future directions:

- remediation suggestion workflows
- IMS package rebuilding
- bulk institutional QA
- dashboard reporting
- AI-assisted alt text suggestions
- accessibility trend analysis
