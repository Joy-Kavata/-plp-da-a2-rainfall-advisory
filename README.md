
# County Rainfall and Planting Advisory

This project cleans monthly rainfall records across five Kenyan counties (Nairobi, Nakuru, Kisumu, Mombasa, and Machakos), computes annual totals, monthly averages, wettest months, dry-month counts (< 50 mm), and peak two-month planting windows using NumPy, and exports `rainfall_summary.csv` for SMS farmer advisories.

## How to Run the Notebook

1. Open `rainfall_analysis.ipynb` in Google Colab (or upload it to Jupyter after installing dependencies from `requirements.txt` via `pip install -r requirements.txt`).
2. Click **Runtime > Restart and run all** so every cell executes sequentially from top to bottom with outputs visible.
3. Download the generated `rainfall_summary.csv` file from the Colab file browser and place it in the root of `plp-da-a2-rainfall-advisory` alongside `README.md`, `rainfall_analysis.ipynb`, and `requirements.txt`.

## Planting Advisory

- Most counties (Nairobi, Nakuru, Kisumu, and Mombasa) peak in combined two-month rainfall between March and May, whereas Machakos peaks later in October to December, so SMS planting alerts should be scheduled by county rather than sent on a single calendar date.
- Counties experiencing multiple dry months (< 50 mm), particularly Machakos and Mombasa, should pair planting windows with drought-tolerant crop choices and soil-moisture retention practices.
- Because Machakos had missing entries (`"N/A"` in April and `""` in September) imputed with the rounded mean of its valid readings, treat Machakos advisory timing as an initial guide until primary station records are confirmed.
