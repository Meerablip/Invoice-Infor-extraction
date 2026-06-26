# Receipt Information Extraction Pipeline
### NLP & Computer Vision Research Internship — COEP Pune

## What This Does
End-to-end pipeline that automatically extracts structured fields —
company name, date, address, and total amount — from scanned receipt images.

## Dataset
SROIE (Scanned Receipts OCR and Information Extraction)
- 627 training receipts (Malaysian retail)
- Ground truth: 4 fields per receipt in JSON format

## Approach
Built and iterated through 3 versions of the extraction pipeline:
- **V1** — Basic regex patterns
- **V2** — Improved keyword matching and broader patterns  
- **V3** — Smart matching with fuzzy address comparison and largest-price heuristic for totals

## Results (50 receipts, EasyOCR + GPU)
| Field   | V1 Baseline | V3 Final | Improvement |
|---------|------------|---------|-------------|
| Company | 10.0%      | 18.0%   | +8.0%       |
| Date    | 76.0%      | 76.0%   | —           |
| Address | 0.0%       | 34.0%   | +34.0%      |
| Total   | 22.0%      | 32.0%   | +10.0%      |
| **Avg** | **27.0%**  | **40.0%**| **+13.0%** |

## Key Findings
- Iterated through 3 pipeline versions via systematic error analysis
- Date extraction strongest at 76% using regex alone
- Address accuracy jumped 34 points by switching to fuzzy partial matching
- Total accuracy improved by taking the largest price on the receipt instead of pattern matching
- Processed at 0.8 receipts/sec on GPU

## Stack
Python · EasyOCR · Regex · pandas · matplotlib · Google Colab

## Files
- `receipt_extraction_pipeline.ipynb` — full notebook with all code, outputs and charts
- `results/results.csv` — per-image predictions vs ground truth
- `results/metrics.json` — aggregated accuracy numbers
- `results/chart.png` — results visualisation
