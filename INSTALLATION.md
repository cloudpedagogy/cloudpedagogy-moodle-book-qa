# Installation Guide

# Requirements

Recommended:

```text
Python 3.11+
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

Future planned dependency:

```text
pandoc
```

for DOCX reconstruction support.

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

# Run Audit

```bash
python src/moodlebook_qa/cli.py audit "input/original/example_moodle_book.zip"
```

Optional advisory checks:

```bash
python src/moodlebook_qa/cli.py audit "input/original/example_moodle_book.zip" --include-optional
```

---

# Generated Outputs

Reports generated in:

```text
output/reports/<book_id>/
```

Includes:

- qa_report.md
- qa_summary.csv

---

# Safety Notes

The toolkit currently operates as:

```text
read-only analysis
```

It:

- does not modify live Moodle content
- does not directly connect to Moodle
- does not overwrite exported packages
- does not automatically re-import content
