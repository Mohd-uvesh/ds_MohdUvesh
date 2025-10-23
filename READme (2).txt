---

## Data Preprocessing Note
- *Trader Data*: Original time column was in timestamp format.
- *Manually changing Date* using Excel → Split datetime into date column (YYYY-MM-DD).
- Saved as trader_data.csv in csv_files/.
- *Sentiment Data*: Date column already clean → used directly.

> This step ensured *accurate daily merging* with Fear & Greed index.

---

## How to Run
1. Open [notebook_1.ipynb](<https://colab.research.google.com/drive/1uuqDg2_dKs6sDojdtAzOMi-gXx5BYn2P?usp=sharing>) in Google Colab.
2. Upload csv_files/trader_data.csv and csv_files/sentiment_data.csv when prompted.
3. Run all cells → All graphs will be saved in outputs/ folder.
4. Download the entire folder structure and upload to GitHub.

---

## Key Insights (Summary)
- Traders take *higher leverage in Greed* → leads to *higher losses*.
- *Fear periods* show *better win rates* on small positions.
- *High volume + Greed = Overtrading signal* → Avoid FOMO entries.
- Suggested Strategy: *Buy dips in Fear with low leverage*.

---

## Tools Used
- Python (Pandas, Matplotlib, Seaborn)
- Google Colab
- Excel (for initial date extraction)

---

*All code and outputs are reproducible. Colab link has 'Anyone with the link can view' access.*

---