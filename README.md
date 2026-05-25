# Moodle Book QA Toolkit

## Overview

The Moodle Book QA Toolkit is a Python-based command-line application for auditing exported Moodle Book IMS Content Packages.

The toolkit is designed to support:

- accessibility QA
- structural review
- Moodle Book governance
- pre-import validation
- safe offline review workflows
- long-term recovery and preservation of Moodle Book content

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

The system provides a low-risk, export-based workflow:

```text
Moodle Book
→ IMS export
→ local QA audit
→ review report
→ optional remediation workflow
→ optional re-import into Moodle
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

---

# Example Workflow

```text
Moodle Book
→ Export IMS Content Package
→ Run QA Audit
→ Review Findings
→ Optional Remediation
→ Optional Moodle Re-import
```

---

# CLI Example

```bash
python src/moodlebook_qa/cli.py audit "input/original/example_moodle_book.zip"
```

Optional advisory checks:

```bash
python src/moodlebook_qa/cli.py audit "input/original/example_moodle_book.zip" --include-optional
```

---

# Dependencies

Recommended:

- Python 3.11+
- beautifulsoup4

---

# Project Status

Current status:

```text
Working prototype
```

Implemented:

- IMS extraction
- HTML/CSS inspection
- accessibility QA reporting
- Markdown reporting
- CSV reporting

In development:

- combined HTML reconstruction
- DOCX reconstruction
- remediation workflows
