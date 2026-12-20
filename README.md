# Montgomery County crime analysis

How do recorded offences vary by day, district and type of location? These five notebooks explore Montgomery County, Maryland crime records and test how well past counts predict a typical day in 2025.

Across the complete years from 2017 to 2025, weekdays averaged 140 crime records and weekends averaged 121. Counting each incident once reduced the gap from about 20 to 18 per day.

## Notebooks

| Notebook | What it covers |
| --- | --- |
| [01 · Data preparation](01_Data_Preparation_and_EDA.ipynb) | Missing values, dates, locations and the cleaned dataset |
| [02 · Research questions](02_Research_Questions.ipynb) | Ten questions about timing, geography and offence patterns |
| [03 · Additional analysis](03_Additional_Data_Analysis.ipynb) | How counting incidents instead of offences changes the results |
| [04 · Model building](04_Model_Building.ipynb) | Comparing weekday averages and Poisson regression on 2021–2024 |
| [05 · Model testing](05_Model_Testing.ipynb) | Daily forecast errors for 2025 |

The weekday average performed best during validation. In 2025, the three-year Poisson model had the lowest mean absolute error at 13.21 records per day, compared with 14.41 for the weekday average.

![Observed and forecast daily averages by month in 2025](output/figures/models/observed_vs_forecast.png)

## Run the analysis

Use Python 3.12 and Jupyter. If you cloned the repository, run `git lfs pull` to download the CSV files. From the project folder, run `python -m pip install -r requirements.txt`, then open the notebooks in numerical order and run each one from top to bottom.

The original coursework snapshot is in `input/crime_dataset.csv`. The cleaned data, figures and model results are in `output/`. Counts use recorded start dates and cannot tell us how many offences went unreported.
