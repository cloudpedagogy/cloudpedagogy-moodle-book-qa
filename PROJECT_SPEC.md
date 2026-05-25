# Moodle Book QA and Recovery Toolkit — Project Specification

## Purpose

The Moodle Book QA and Recovery Toolkit is a governance-oriented workflow system for auditing, reconstructing, and recovering exported Moodle Book IMS Content Packages offline.

The toolkit supports:

- accessibility QA
- structural inspection
- package review
- Moodle Book governance workflows
- offline accessibility triage
- recovery and preservation support
- editable DOCX reconstruction

The system is intentionally designed around:

- offline processing
- low-risk workflows
- auditability
- transparency
- human oversight

---

# Core Objectives

The project aims to:

1. Improve visibility into Moodle Book accessibility issues
2. Support scalable QA review workflows
3. Reduce risks associated with legacy Moodle Books
4. Support recovery where original editable source files no longer exist
5. Enable safer governance-oriented review processes
6. Provide export-based validation prior to Moodle re-import
7. Reconstruct editable Word representations of Moodle Books

---

# Architecture

## Current Workflow

```text
Moodle Book
→ IMS Content Package Export
→ Local Extraction
→ HTML/CSS Inspection
→ Accessibility Analysis
→ QA Reporting
→ Optional DOCX Reconstruction
```

---

# Current Features

## Accessibility Checks

Implemented checks include:

- missing image alt text
- empty alt text
- weak/generic alt text
- heading hierarchy skips
- broken image references
- weak link text
- tables without semantic headers
- inline styling risks
- CSS accessibility concerns

---

# Reporting Features

Generated outputs include:

- Markdown QA reports
- TXT QA reports
- CSV issue summaries
- package inventories
- accessibility triage summaries

---

# Package Processing

The toolkit currently supports:

- IMS ZIP extraction
- HTML parsing
- CSS inspection
- media inspection
- package inventory generation
- offline analysis workflows

---

# DOCX Reconstruction

Implemented commands:

## Separate Chapter DOCX Export

```bash
python src/moodlebook_qa/cli.py export-docx "path/to/book.zip"
```

Purpose:

- reconstruct editable chapter DOCX files
- preserve chapter ordering
- preserve embedded images/media
- recover editable representations of Moodle Books

Example outputs:

```text
01_introduction_to_r.docx
02_data_visualisation.docx
03_linear_models.docx
```

## Combined Moodle Book DOCX Export

```bash
python src/moodlebook_qa/cli.py export-docx "path/to/book.zip" --single-docx
```

Purpose:

- reconstruct a single editable Word representation of the entire Moodle Book
- preserve Moodle chapter ordering
- support offline review and redesign workflows

Expected pipeline:

```text
IMS ZIP
→ HTML extraction
→ chapter reconstruction
→ media path rewriting
→ combined HTML generation
→ Pandoc conversion
→ DOCX output
```

---

# Governance Positioning

The toolkit is intended as:

```text
screening + triage + governance + recovery support
```

It is NOT intended to replace:

- formal WCAG audits
- browser-based accessibility testing
- manual pedagogic review
- human accessibility judgement
- final accessibility sign-off

---

# Safety Principles

The current workflow operates as:

```text
read-only analysis and reconstruction
```

The toolkit:

- does not modify live Moodle content
- does not directly connect to Moodle
- does not auto-remediate content
- does not automatically re-import packages

This helps maintain:

- rollback safety
- workflow transparency
- governance alignment
- low operational risk

---

# Recovery and Preservation Positioning

One important capability of the toolkit is recovery of editable representations of Moodle Books where original source Word documents may no longer exist.

This supports:

- archival workflows
- redesign/review workflows
- offline review
- tracked changes workflows
- migration planning
- preservation of institutional learning materials

The reconstructed DOCX outputs can preserve embedded images/media from Moodle Book exports, which standard Moodle Word export workflows do not always retain reliably.

---

# Future Directions

Potential future development areas:

- bulk institutional QA
- remediation suggestion workflows
- IMS package rebuilding
- dashboard reporting
- AI-assisted alt text suggestions
- accessibility trend analysis
- publishing interoperability workflows
