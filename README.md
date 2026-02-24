# AI-Powered Financial Statement Audit Model

A professional, notebook-based financial audit solution that combines the analytical capabilities of **Anthropic Claude 3.5 Sonnet** and **Groq Llama 3.3 70B** to deliver automated, intelligent auditing of financial statements. Designed for accountants, financial analysts, and auditors who require a rigorous, AI-assisted review process without reliance on pre-loaded sample data.

---

## Overview

This model processes financial documents uploaded directly by the user and performs a multi-stage audit pipeline — from raw data extraction through anomaly detection, ratio analysis, visualisation, and final report generation. Every analysis is performed exclusively on the data you provide.

---

## Key Features

- **Multi-format file support** — Accepts `.xlsx`, `.xls`, `.csv`, `.pdf`, `.txt`, and `.json` financial documents
- **AI-driven data extraction** — Claude AI parses and structures raw financial data from complex, unformatted documents
- **Rule-based error detection** — Nine mathematical and logical consistency checks applied to identify discrepancies
- **Forensic anomaly detection** — Groq AI performs deeper pattern analysis to surface irregularities beyond standard rule checks
- **Comprehensive ratio analysis** — Over 30 financial ratios computed, covering liquidity, profitability, leverage, and efficiency
- **Professional visualisations** — Ten audit-grade charts generated automatically
- **Full audit report** — A ten-section structured report with seven independent AI-generated analyses
- **Exportable output** — All charts and reports packaged into a downloadable ZIP archive

---

## Workflow

The audit is structured as a sequential ten-cell notebook pipeline:

| Step | Description |
|------|-------------|
| 1 — Install | Installs all required dependencies automatically |
| 2 — Configure | Initialises API clients for Claude and Groq |
| 3 — Upload | Accepts your financial file via file upload |
| 4 — Extract | Claude AI reads and structures the financial data |
| 5 — Detect | Nine rule-based checks identify mathematical errors |
| 6 — Analyse | Groq AI performs forensic anomaly and pattern detection |
| 7 — Ratios | Thirty-plus financial ratios are calculated and evaluated |
| 8 — Charts | Ten professional audit charts are generated |
| 9 — Report | A complete ten-section audit report is compiled |
| 10 — Export | Charts and report are bundled and made available for download |

---

## Requirements

- Python 3.8 or above
- Google Colab (recommended) or a local Jupyter environment
- An active **Anthropic API key** (Claude 3.5 Sonnet)
- An active **Groq API key** (Llama 3.3 70B)

### Python Dependencies

The following packages are installed automatically in Cell 1:

`anthropic` · `groq` · `pandas` · `numpy` · `matplotlib` · `seaborn` · `openpyxl` · `pdfplumber` · `xlrd` · `tabulate`

---

## Getting Started

**1. Open the notebook**

Upload `Financial_Audit_Model_FIXED.ipynb` to Google Colab or open it in your local Jupyter environment.

**2. Add your API keys**

In Cell 2, replace the placeholder values with your actual credentials:

```
ANTHROPIC_API_KEY = "your-anthropic-api-key"
GROQ_API_KEY      = "your-groq-api-key"
```

**3. Run the cells in order**

Execute each cell sequentially from Cell 1 through Cell 10. When prompted in Cell 3, upload your financial statement file.

**4. Review and download results**

Upon completion, Cell 10 provides access to all generated charts and a full audit report, available as a ZIP download.

---

## Supported File Formats

| Format | Extension |
|--------|-----------|
| Microsoft Excel | `.xlsx`, `.xls` |
| Comma-Separated Values | `.csv` |
| Portable Document Format | `.pdf` |
| Plain Text | `.txt` |
| JSON | `.json` |

---

## Output Deliverables

Upon successful completion of the pipeline, the following outputs are produced:

- Ten audit-grade charts saved as high-resolution image files
- A structured ten-section audit report with AI-generated commentary
- A consolidated ZIP archive containing all outputs, ready for download or archiving

---

## Important Notes

- This model does not include or rely on any pre-loaded or sample financial data. All analysis is performed exclusively on the file you upload.
- API usage costs apply according to the pricing policies of Anthropic and Groq respectively. Please review their documentation before use.
- Ensure that any financial documents processed comply with your organisation's data handling and confidentiality policies before uploading.

---

## API Documentation

- [Anthropic Claude API](https://docs.anthropic.com)
- [Groq API](https://console.groq.com/docs)

---

## License

This project is intended for professional and educational use. Please review and apply an appropriate open-source licence before distributing.

---

## Contributing

Contributions, suggestions, and issue reports are welcome. Please open an issue or submit a pull request with a clear description of the proposed change.
