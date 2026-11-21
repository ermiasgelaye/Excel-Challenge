# Kickstarter Campaign Analysis

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?logo=microsoftexcel&logoColor=white)
![Pivot tables](https://img.shields.io/badge/Pivot_tables-✓-success)
![Statistics](https://img.shields.io/badge/Descriptive_statistics-✓-success)
![Last commit](https://img.shields.io/github/last-commit/ermiasgelaye/Excel-Challenge)

What makes a Kickstarter campaign succeed? An Excel analysis of **4,000 past campaigns** by category, launch date, funding goal and number of backers.

📊 **[Workbook](excel-challenge.xlsx)** · 📄 **[Written report](Report.docx)**

## Key findings

| # | Finding |
|---|---|
| 1 | **Theater** is the most common category, followed by **music** and **film & video**. |
| 2 | **Music** has the highest success rate (**77%**), followed by theater (**60%**). Music also has the fewest failed and canceled campaigns. |
| 3 | Overall, successful launches peak in **May**. Theater peaks in **February**, while most other categories peak early in the year. |
| 4 | Backer counts are **right-skewed** with upper-bound outliers in both successful and failed groups, so the **median** describes them better than the mean. Successful campaigns vary more. |

## Analysis

### Campaign outcomes, with conditional formatting

The `state` and `Percent Funded` columns are color-coded by outcome: successful, failed, canceled or live. New calculated columns add **Percent Funded**, **Average Donation** (pledged ÷ backers), and a split of `Category / Sub-Category` into two fields.

![Conditional formatting](images/Conditional_formating.png)

### Outcomes by category

A pivot table and stacked column chart that can be filtered by country.

![Outcomes by category](images/Outcome_based_on_category.png)

### Outcomes by sub-category

The same view, broken down by sub-category and filterable by country and parent category.

![Outcomes by sub-category](images/Outcome_based_on_sub_category.png)

### Outcomes by launch date

Unix timestamps in `deadline` and `launched_at` are converted to Excel dates. A line chart shows outcomes by launch month and can be filtered by parent category and year.

![Outcomes by launch date](images/Outcome_based_on_date.png)

### Outcomes by funding goal

`COUNTIFS()` buckets campaigns by goal size and compares the success, failure and cancellation rate in each bucket.

![Outcomes by goal](images/Bonus_Outcome_based_on_goal.png)

### Backer statistics

Mean, median, min, max, variance, standard deviation, quartiles and an IQR outlier test for successful vs. failed campaigns.

![Statistical analysis](images/Bonus_statistical_analysis.png)

## Limitations

- **Sample size.** 4,000 of 300,000+ campaigns. The results are directional, not conclusive.
- **Currencies.** Campaigns come from several countries, and the dataset doesn't document how goals and pledges were normalized to one currency.
- **Distribution.** The data isn't normally distributed and contains outliers, e.g. in `Percent Funded` and backer counts.

## Next steps

- Repeat the analysis with outliers excluded.
- Compare outcomes by quarter and year, and across countries.
- Compare average donation across campaign outcomes.
- Test whether the differences between categories are statistically significant.

## Repository contents

```
Excel-Challenge/
├── excel-challenge.xlsx   # data, formulas, pivot tables and charts
├── Report.docx            # written findings
└── images/                # chart screenshots used in this README
```

## Author

**Ermias Gelaye** · [Portfolio](https://ermiasgelaye.github.io) · [GitHub](https://github.com/ermiasgelaye)
