# 📉 Unemployment Analysis in India (Covid-19 Impact)

Python analysis of monthly unemployment rates across Indian states, covering data cleaning, exploration, visualization, the impact of Covid-19, seasonal patterns and policy insights.

## Objectives

- Analyze unemployment rate data (percentage of people unemployed)
- Clean, explore and visualize unemployment trends with Python
- Investigate the impact of Covid-19 on unemployment
- Identify key patterns and seasonal trends
- Present insights that can support economic and social policy

## Dataset

[Unemployment in India (Kaggle)](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)

Monthly data by state (May 2019 to October 2020), including the estimated unemployment rate, estimated employed people and labour participation rate. It comes as two CSV files:

- `Unemployment_in_India.csv`: May 2019 to June 2020, split into Rural and Urban rows
- `Unemployment_Rate_upto_11_2020.csv`: January to October 2020, one row per state, with the region of each state

The notebook combines both into one table with one row per state per month. Rural and Urban rows are merged using a labour-force-weighted average, and for overlapping months the state-level file is used.

## What the notebook does

1. Loads the data (local file, automatic Kaggle download, or Colab upload)
2. Cleans it: fixes extra spaces, parses dates, renames columns, removes blank and duplicate rows, and combines the two files
3. Explores distributions, outliers and summary statistics
4. Plots the national unemployment trend with the lockdown date marked
5. Measures Covid-19 impact: pre-Covid vs. lockdown vs. recovery, hardest-hit states, peak and recovery
6. Compares regions and shows a state-by-month heatmap
7. Compares unemployment with labour participation and employment
8. Looks for seasonal patterns (with the limits of a short dataset stated clearly)
9. Prints key findings calculated directly from the data
10. Gives policy insights and a conclusion

## Project structure

```
unemployment-analysis/
├── unemployment_analysis.ipynb   # Full analysis
├── data/                         # Optional: put the Kaggle CSV files here
├── requirements.txt
├── .gitignore
└── README.md
```

## How to run

**Option A: Google Colab (easiest)**
1. Open [colab.research.google.com](https://colab.research.google.com) and upload `unemployment_analysis.ipynb`
2. Click **Runtime → Run all**
3. If asked, upload the CSV file(s) from the Kaggle page

**Option B: Locally**
```bash
git clone https://github.com/<NikhilKashyap09>/unemployment-analysis.git
cd unemployment-analysis
pip install -r requirements.txt
jupyter notebook unemployment_analysis.ipynb
```

## Key findings

All figures are the average of the states, so every state counts equally.

- **Before Covid** (May 2019 to Feb 2020) the average unemployment rate was **9.1%**.
- **During the lockdown** (Apr to May 2020) it jumped to **22.7%**, peaking at **23.2% in May 2020** (about 2.6 times the pre-Covid level).
- **Hardest hit:** Puducherry (+65 points), Jharkhand (+41), Tamil Nadu (+39) and Bihar (+35). The South and East regions rose the most. 21 of 27 states rose by more than 5 points.
- **Labour participation** fell from **44.4%** to **37.5%** during the lockdown and was only back to **41.8%** afterwards.
- **Recovery:** by October 2020 the average was **8.0%**, below the pre-Covid level, but **9 of 27 states** were still above their own pre-Covid average (Rajasthan furthest behind).
- **Seasonality:** no clear seasonal pattern in the 10 pre-Covid months, and the data is too short to prove one.

## Limitations

- The data covers 18 months, so seasonal conclusions are only indicative
- The national figure is a simple average of states, not a population-weighted figure
- Small states (for example Puducherry) show extreme swings
- Chandigarh has no data after June 2020 and no region
- State-level averages hide differences inside states
- Monthly survey estimates have sampling error
- The data shows what happened, not why

## Tools used

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter

## Author

Your Name · [GitHub](https://github.com/<NikhilKashyap09>)
