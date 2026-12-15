# khartoum-ocr

Searchable OCR text layer for *Spoken Arabic of Khartoum (Sudanese Colloquial Arabic)*
(363 pages, scanned).

The original scan has no text layer. The process here:

1. `input.pdf` — original 363-page scan (images only).
2. GitHub Actions workflow (`.github/workflows/ocr.yml`) runs
   [OCRmyPDF](https://ocrmypdf.readthedocs.io/) with Tesseract `eng+ara`,
   using `--redo-ocr` so every page is processed.
3. The result preserves the original page scans and adds an invisible,
   positioned text layer. `output.txt` is a plain-text dump (`pdftotext -layout`).

## Run it

Actions → **OCR PDF** → **Run workflow**. When it finishes, download the
`ocr-output` artifact from the run page, which contains:

- `output.pdf` — searchable PDF
- `output.txt` — extracted text

To re-run locally: `ocrmypdf -l eng+ara --redo-ocr --jobs 2 --output-type pdf input.pdf output.pdf`.
