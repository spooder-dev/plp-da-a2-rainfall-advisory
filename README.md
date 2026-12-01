# Rainfall Advisory Analysis

## Project Summary

This project cleans and analyses monthly rainfall data from five Kenyan counties using NumPy. The analysis identifies annual rainfall totals, monthly averages, wettest months, dry months, and the best planting windows. A rainfall summary CSV file and planting advisory are generated to support agricultural planning.

## How to Run

Open `rainfall_analysis.ipynb` in Google Colab or Jupyter Notebook and run all cells from top to bottom.

## Planting Advisory

- Nairobi, Nakuru, Kisumu, and Mombasa have the highest combined rainfall during **April–May**, making it the recommended planting window.
- Machakos has the highest combined rainfall during **October–November** and experiences six dry months, so farmers should plan planting carefully.
- The Machakos dataset included invalid values that were imputed with the rounded average of valid rainfall readings, so recommendations should be interpreted with this data-quality consideration in mind.
