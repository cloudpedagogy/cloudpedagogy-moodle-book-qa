# Moodle Book QA and Recovery Toolkit — Installation Guide

# Requirements

Recommended:

```text
Python 3.11+
Pandoc
```

---

# Clone Repository

```bash
git clone https://github.com/cloudpedagogy/cloudpedagogy-moodle-book-qa.git
```

Enter the project folder:

```bash
cd cloudpedagogy-moodle-book-qa
```

---

# Create Virtual Environment

## macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

---

# Install Dependencies

```bash
pip install beautifulsoup4
```

---

# Pandoc Requirement

Pandoc is required for DOCX reconstruction support.

Check installation:

```bash
pandoc --version
```

---

# Example Input Structure

Place exported Moodle IMS ZIP files into:

```text
input/original/
```

Example:

```text
input/original/example_moodle_book.zip
```

---

# Run QA Audit

```bash
python src/moodlebook_qa/cli.py audit "input/original/example_moodle_book.zip"
```

Optional advisory checks:

```bash
python src/moodlebook_qa/cli.py audit "input/original/example_moodle_book.zip" --include-optional
```

---

# QA Outputs

Reports generated in:

```text
output/reports/<book_id>/
```

Generated files:

```text
qa_report.md
qa_report.txt
qa_summary.csv
```

---

# Export Separate DOCX Files

```bash
python src/moodlebook_qa/cli.py export-docx "input/original/example_moodle_book.zip"
```

Example outputs:

```text
01_introduction_to_r.docx
02_data_visualisation.docx
03_linear_models.docx
```

---

# Export Combined DOCX File

```bash
python src/moodlebook_qa/cli.py export-docx "input/original/example_moodle_book.zip" --single-docx
```

Example output:

```text
output/docx/<book_id>/<book_id>_combined.docx
```

---

# Safety Notes

The toolkit currently operates as:

```text
read-only analysis and reconstruction
```

It:

- does not modify live Moodle content
- does not directly connect to Moodle
- does not overwrite exported packages
- does not automatically re-import content

All workflows operate against exported Moodle Book copies only.
