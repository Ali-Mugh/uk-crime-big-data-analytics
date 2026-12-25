# Testing three crime claims against 65 million UK police records

A 2018 ITV documentary, *Ross Kemp and the Armed Police*, made three claims about crime in the UK. I tested each one with PySpark on 65,078,250 street-level crime records covering December 2010 to May 2021.

| Claim | Result |
|---|---|
| Burglary is steadily increasing | **Not supported overall.** It fell by about 957 recorded cases a year from 2011 to August 2018, but rose for part of 2016 to early 2018 |
| Liverpool has the most firearms incidents per capita | **Not supported by the proxy.** Liverpool ranks 22nd of 348 areas |
| Firearms offenses are strongly linked to drug crime | **Partly supported.** The correlation drops from 0.66 to 0.35 after accounting for overall crime |

> **What "firearms" means here:** the public data has no firearms category. I used a proxy: weapons possession offenses where the offender was sent to prison. This includes knives, so it is not a count of gun crime.

## Findings

### 1. Burglary was falling, but not steadily

![Monthly recorded burglary with the long-term trend](images/burglary-trend.png)

Two trend tests (linear regression and Seasonal Mann-Kendall) both show a decline before the broadcast, marked by the green line. The chart also shows a rise from mid-2016 to early 2018, which may be what the documentary meant.

### 2. Liverpool was high, but not the highest

![Weapons proxy rate by area, with Liverpool highlighted](images/weapons-rate-by-area.png)

Liverpool had 6.1 proxy incidents per 100,000 residents a year. Among areas with at least 100,000 people it ranks 17th of 244, and its 95% confidence interval is fully below those of Westminster and Derby.

### 3. Drugs and weapons offenses are linked, but not strongly on their own

![Drug offense rate against weapons proxy rate by area](images/drugs-vs-weapons.png)

Areas with more drug offenses also have more proxy incidents, even after controlling for other crime (incidence rate ratio 1.46, 95% CI 1.30 to 1.64). But adding drug rates to a prediction model improved it by only 0.003 PR-AUC, and none of this shows that one causes the other.

## Method

1. Loaded the data in PySpark with a fixed schema and checked missing values, dates and categories.
2. Matched crimes to 348 local authorities using small-area (LSOA) codes and 2011 Census population.
3. Tested trends, compared rates with exact Poisson confidence intervals, and used partial correlation and quasi-Poisson regression to control for overall crime.
4. Trained a logistic regression model, keeping each area entirely in either the training or the test set to avoid leakage.

**Tools:** PySpark, pandas, SciPy, statsmodels, scikit-learn and matplotlib, run on a single Azure virtual machine.

## Limits

- Recorded crime is not all crime. It also reflects policing and reporting.
- The proxy depends on court results being matched to police records, which may vary between police forces.
- Claims 2 and 3 cover England and Wales only, because the population data does not include Scotland or Northern Ireland.
- Population is fixed at the 2011 Census.

## Run it

The results are saved in the [notebook](uk-crime-analysis.ipynb), so you can read it without running anything. To run it, use Python 3.9 and Java 8 or 11:

```
pip install -r requirements.txt
jupyter notebook uk-crime-analysis.ipynb
```

The data is too large to include. The notebook expects two files in a `dataset/` folder:

- `all_crimes21_hdr.txt.gz`: a combined extract of the monthly street-level files from [data.police.uk](https://data.police.uk/)
- `LSOA_pop_v2.csv`: 2011 Census usual residents by LSOA, available from [Nomis](https://www.nomisweb.co.uk/census/2011)

## About

By Ali Almughamis. Originally university coursework at Northumbria University, edited for publication.

Contains public sector information licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).
