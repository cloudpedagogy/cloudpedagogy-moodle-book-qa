# Moodle Book QA Toolkit — Project Specification

## Purpose

The Moodle Book QA Toolkit is a governance-oriented workflow system for auditing exported Moodle Book IMS Content Packages offline.

The toolkit supports:

- accessibility QA
- structural inspection
- package review
- Moodle Book governance workflows
- recovery and preservation support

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

---

# Architecture

## Current Workflow

```text
Moodle Book
→ IMS Content Package Export
→ Local Extraction
→ HTML/CSS Inspection
→ Accessibility Analysis
→ Markdown + CSV Reporting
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

# Planned Features

## HTML Reconstruction

Planned command:

```bash
python src/moodlebook_qa/cli.py build-html "path/to/book.zip"
```

Purpose:

- reconstruct ordered combined HTML
- preserve chapter ordering
- support recovery workflows

---

## DOCX Reconstruction

Planned command:

```bash
python src/moodlebook_qa/cli.py export-docx "path/to/book.zip"
```

Purpose:

- reconstruct editable Word documents
- recover legacy Moodle Book content
- support Books where source files no longer exist

Expected pipeline:

```text
IMS ZIP
→ HTML extraction
→ chapter reconstruction
→ media path rewriting
→ Pandoc conversion
→ DOCX output
```

---

# Governance Positioning

The toolkit is intended as:

```text
screening + triage + governance support
```

It is NOT intended to replace:

- formal WCAG audits
- browser-based accessibility testing
- manual pedagogic review
- human accessibility judgement

---

# Safety Principles

The current workflow operates as:

```text
read-only analysis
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

# Future Directions

Potential future development areas:

- bulk institutional QA
- remediation suggestion workflows
- IMS package rebuilding
- dashboard reporting
- AI-assisted alt text suggestions
- accessibility trend analysis
- publishing interoperability workflows
