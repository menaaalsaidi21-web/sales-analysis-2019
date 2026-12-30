# Electronics Store Sales 2019

Sales analysis of an online electronics store, 12 monthly files

![Preview](images/preview.jpg)

## Key findings
- Revenue was $34,456,867.65 from 178,406 orders, an average of $193.14 per order.
- December is the best month with $4.61M (13.4% of the year). October to December together make 33.5% of annual sales.
- Sales peak twice a day: at 12:00 and at 19:00.
- MacBook Pro is 2.3% of units sold but 23.3% of revenue. Cheap accessories sell the most units but earn little.
- San Francisco is the largest city with 23.9% of sales, followed by Los Angeles (15.8%) and New York City (13.5%).

## What I did
- Merging 12 monthly CSV files and validating the result
- KPIs, monthly trend, hourly pattern, city and product analysis
- Business insights and recommendations (stock planning, timing of promotions)

## Project files
- `sales_analysis_2019.ipynb`: the full analysis
- `Sales/`: the dataset

## How to run
```bash
pip install -r requirements.txt
jupyter notebook sales_analysis_2019.ipynb
```

## Data
The 12 monthly sales files (in `Sales/`) were provided in the data analysis course. It is used here for learning purposes only.

## Limitations
One year of data only, with no cost or profit information. The notebook explanations are written in Arabic.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn

## Author
Mena Allah Alsaidi · [GitHub](https://github.com/menaaalsaidi21-web)
