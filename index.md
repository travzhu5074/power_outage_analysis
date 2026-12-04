# Lights Out!

Observing how outage causes, location, and seasonal patterns relate to outage duration in the United States.

## Introduction

Do severe-weather outages last longer, on average, than outages from all other causes combined?

This project examines 1,534 major power outage records in the United States from January 2000 through July 2016. The dataset comes from
[Purdue University's Laboratory for Advancing Sustainable Critical
Infrastructure](https://engineering.purdue.edu/LASCI/research-data/outages)
and contains information about outage causes, durations, locations,
and impacts.

Understanding how outage duration differs by cause can help inform
emergency planning and restoration expectations. This analysis focuses
on major reported outages, rather than every power interruption in
the United States.

Relevant columns:

| Column | Description |
|---|---|
| `CAUSE.CATEGORY` | Broad category identifying the outage's cause, such as severe weather or equipment failure. |
| `OUTAGE.DURATION` | Recorded outage duration in minutes. |
| `U.S._STATE` | State where the outage occurred. |
| `OUTAGE.START` | Start timestamp, created by combining the recorded start date and time. |
| `OUTAGE.RESTORATION` | Restoration timestamp, created by combining the recorded restoration date and time. |
| `CUSTOMERS.AFFECTED` | Reported number of customers affected by the outage. |

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

The original Excel file includes introductory information and a units
row above the observations. I skipped these rows when loading the data
and removed the unused `variables` column.

The dataset records outage start dates and times in separate columns.
I combined them into `OUTAGE.START` and similarly created
`OUTAGE.RESTORATION`. This allowed me to compare timestamps and inspect
whether restoration occurred before an outage began.

There were no duplicate records, duplicate observation IDs, negative
durations, or restoration timestamps preceding their start timestamps.

However, I found 78 recorded zero durations. I retained them because there
was insufficient evidence to classify them as missing or erroneous.
The inspected zero-duration records also had matching start and
restoration timestamps, although this does not establish that the
reported durations are accurate. Removing zeros would disproportionately
exclude intentional-attack records, which account for 71 of the 78 zeros,
and increase the calculated mean durations.

I retained missing values in the main dataset to preserve records for
analyses that do not require those measurements. For duration comparisons, I excluded records missing duration or cause. For the customer-impact comparison, I excluded records missing duration or customers affected.

I created `DURATION.HOURS` by dividing the recorded duration in minutes
by 60. For plots, I used `log1p`, or log(1 + value), to display widely
varying values while retaining zeros. The hypothesis test uses
untransformed durations in hours.

The following table shows the first five cleaned records, restricted
to relevant columns.

| U.S._STATE   | CAUSE.CATEGORY     | OUTAGE.START        | OUTAGE.RESTORATION   |   DURATION.HOURS |
|:-------------|:-------------------|:--------------------|:---------------------|-----------------:|
| Minnesota    | severe weather     | 2011-07-01 17:00:00 | 2011-07-03 20:00:00  |            51.00 |
| Minnesota    | intentional attack | 2014-05-11 18:38:00 | 2014-05-11 18:39:00  |             0.02 |
| Minnesota    | severe weather     | 2010-10-26 20:00:00 | 2010-10-28 22:00:00  |            50.00 |
| Minnesota    | severe weather     | 2012-06-19 04:30:00 | 2012-06-20 23:00:00  |            42.50 |
| Minnesota    | severe weather     | 2015-07-18 02:00:00 | 2015-07-19 07:00:00  |            29.00 |

### Distribution of Outage Duration

<iframe
  src="assets/duration-distribution.html"
  width="100%"
  height="550"
  frameborder="0"
  title="Distribution of recorded outage durations"
></iframe>

The histogram shows a large peak at zero or very short recorded
durations, with another broad concentration at longer durations.
As the data is very heavily skewed, a log transformation was appropriate in this occasion.

### Outage Duration by Cause

<iframe
  src="assets/duration-by-cause.html"
  width="100%"
  height="650"
  frameborder="0"
  title="Outage duration by cause category"
></iframe>

Severe weather outages generally last longer than outages in most other
categories, with a median of 41 hours. Fuel supply emergencies have the
highest median at 66 hours, while intentional attacks and islanding
typically have much shorter recorded durations.

### Outage Duration and Customers Affected

<iframe
  src="assets/duration-vs-customers.html"
  width="100%"
  height="550"
  frameborder="0"
  title="Outage duration versus number of customers affected"
></iframe>

Among records with positive customer counts, outages affecting more
customers tend to have longer durations, although durations vary widely.
The vertical band at zero represents records reporting zero customers
affected; these span a wide range of durations and should be interpreted
cautiously.

### Duration Summary by Cause

The following table groups records by cause. Mean and median durations
are calculated using observed durations, including recorded zeros.

| CAUSE.CATEGORY                |   total_records |   observed_durations |   mean_hours |   median_hours |   missing_durations |
|:------------------------------|----------------:|---------------------:|-------------:|---------------:|--------------------:|
| fuel supply emergency         |           51.00 |                38.00 |       224.73 |          66.00 |               13.00 |
| severe weather                |          763.00 |               744.00 |        64.73 |          41.00 |               19.00 |
| public appeal                 |           69.00 |                69.00 |        24.47 |           7.58 |                0.00 |
| equipment failure             |           60.00 |                55.00 |        30.28 |           3.68 |                5.00 |
| system operability disruption |          127.00 |               123.00 |        12.15 |           3.58 |                4.00 |
| islanding                     |           46.00 |                44.00 |         3.34 |           1.29 |                2.00 |
| intentional attack            |          418.00 |               403.00 |         7.17 |           0.93 |               15.00 |

Fuel supply emergencies have the highest mean and median recorded
durations, followed by severe weather. Means exceed medians in every
category, indicating that unusually long events influence the averages.

Reporting completeness also differs across causes as 13 of 51 fuel supply
emergencies have missing durations, compared with 19 of 763 severe-weather
events. These differences matter because the duration summaries exclude
missing measurements.

## Assessment of Missingness

### NMAR Analysis

I believe `OUTAGE.DURATION` could be Not Missing at Random. Longer outages may still be unresolved when a report is submitted, making their durations more likely to be missing. Under this explanation, missingness depends on the unobserved duration itself.

To investigate this possibility, I would obtain reporting deadlines, whether outages were ongoing when reported, and whether follow-up reports were collected. If these observed factors explain the missingness rather than duration itself, Missing at Random would be a more appropriate explanation.

### Missingness Dependency

Of the 1,534 outage records, 58 have missing durations. I tested whether
duration missingness depends on cause category and month.

For each test, the null hypothesis was that the comparison variable
has the same distribution among records with missing and observed
durations. The alternative was that these distributions differ.
I measured the difference using total variation distance (TVD), with
larger values indicating greater differences.

I shuffled the duration-missingness labels 10,000 times and used a
significance level of 0.05. Records missing the comparison variable
were excluded from that test.

| Comparison variable | Observed TVD | P-value | Conclusion |
|---|---:|---:|---|
| Cause category | 0.2520 | 0.0012 | Reject the null |
| Month | 0.2227 | 0.2221 | Fail to reject the null |

The cause-category test provides evidence that duration missingness
depends on outage cause. Consequently, comparisons of recorded
durations may not fully represent outages whose durations are missing.

The month test did not provide sufficient evidence that duration
missingness depends on month. However, this does not establish independence
or rule out the NMAR explanation above.

<iframe 
  src="assets/missingness-cause.html" 
  width="100%" 
  height="550" 
  frameborder="0" 
  title="Permutation test of duration missingness and outage cause"
></iframe>

The observed TVD lies toward the upper end of the permutation
distribution, indicating that the difference in cause distributions
is unlikely under the null hypothesis.

## Hypothesis Testing

Do severe-weather outages last longer, on average, than outages
from all other causes combined?

**Null hypothesis:** Outage durations have the same distribution
for severe-weather outages and outages from other causes.

**Alternative hypothesis:** Severe-weather outages have a higher
mean duration than outages from other causes.

**Test statistic:** Mean severe-weather duration minus mean
duration for all other causes, measured in hours. This statistic
directly measures the difference in average duration, with larger
positive values support the alternative hypothesis.

**Significance level:** 0.05, chosen as the threshold for rejecting
the null hypothesis, allowing a 5% Type I error rate under the
test's assumptions.

I excluded records with missing causes or durations and retained
recorded zero durations. Severe-weather outages had a mean duration
of 64.73 hours, compared with 22.44 hours for other causes, giving
an observed difference of 42.30 hours.

I performed 10,000 permutations, shuffling the severe-weather labels
while preserving the group sizes. This simulates the null hypothesis
by treating group labels as interchangeable with respect to duration.

<iframe 
  src="assets/hypothesis-test.html" 
  width="100%" 
  height="550" 
  frameborder="0" 
  title="Permutation test comparing severe-weather and other outage durations"
></iframe>

The observed difference of 42.30 hours lies far to the right of
the permutation distribution, supporting the alternative that
severe-weather outages have a higher mean duration.

The resulting one-sided **p-value was approximately 0.0001**.
Since this is below 0.05, I reject the null hypothesis. The results
provide evidence that severe-weather outages have longer average
durations than other causes combined among records with observed
durations. This does not establish causation, and cause-dependent
missingness may limit how well this conclusion extends to all outages.

## Framing a Prediction Problem

For this project, I predicted the duration of a major power outage in minutes. This is a regression problem as the response variable, `OUTAGE.DURATION`, is numerical. Estimating outage duration could help utilities plan
their response and communicate restoration expectations.

The time of prediction is shortly after an outage is reported and
its broad cause is identified. The baseline model uses cause category,
state, month, and climate region, which would be available at that
time. The final model also uses transformed total customer counts
and rural population density, assuming these contextual measurements
are available from existing records before the outage.

Restoration timestamps and any features calculated from the completed outage's duration won't be used since they would not have be known
at prediction time. Records with missing response values are
also excluded from model training and evaluation.

My primary evaluation metric is root mean squared error,
measured in minutes. I chose RMSE over mean absolute error because it penalizes large prediction errors more heavily, reflecting
the potential consequences of substantially misestimating restoration
time. I also report MAE to describe average absolute prediction error,
which is less influenced by exceptionally long outages.

## Baseline Model

My baseline is a decision tree regressor with a maximum depth of 3
and a minimum of 10 training observations per leaf.

The model uses four features:

| Feature | Type | Processing |
|---|---|---|
| `CAUSE.CATEGORY` | Nominal | Most-frequent imputation and one-hot encoding |
| `U.S._STATE` | Nominal | Most-frequent imputation and one-hot encoding |
| `CLIMATE.REGION` | Nominal | Most-frequent imputation and one-hot encoding |
| `MONTH` | Ordinal | Median imputation; retained as integers 1–12 |

There are three nominal features and one ordinal feature, with no
quantitative measurements. Month represents an ordered position in
the year, although this encoding does not capture its cyclical nature.
One-hot encoding creates a separate indicator column for each category
without imposing an ordering.

All preprocessing and the decision tree are combined in a single
Pipeline. I split the data into 75% training and 25%
testing using a random seed of 42. Imputation values and encodings
are learned using only the training data.

| Test metric | Result |
|---|---:|
| RMSE | 6,826.67 minutes |
| MAE | 2,544.82 minutes |

The baseline performs better than predicting the training-set mean
for every outage, which produces a test RMSE of 7,610.25 minutes.
However, I would not consider it sufficiently accurate for practical
restoration estimates: its MAE corresponds to approximately 42.41
hours. The substantially higher RMSE suggests that some outages
produce particularly large prediction errors.

## Final Model

I retained the baseline features and added two engineered features:

- **Log total customers:** `log(1 + TOTAL.CUSTOMERS)` represents
  the size of the state's electricity customer base. A larger customer
  base may be associated with more extensive infrastructure and
  different restoration resources, providing context for outage duration.
  This measures total customers, not customers affected by the outage.
- **Log rural population density:** `log(1 + POPDEN_RURAL)` describes
  how concentrated the rural population is. Less densely populated
  areas may require repair crews to travel farther between damaged locations,
  potentially increasing restoration time.

Both features provide geographic and infrastructure context that the
baseline does not directly measure. The logarithms compress their
scales and preserve zeros. 

I used a decision tree regressor, combining feature engineering,
imputation, categorical encoding, and regression in one Pipeline.

I then selected hyperparameters using GridSearchCV with five-fold
cross-validation on the training set, minimizing mean validation RMSE.

Hyperparameters searched:

- `max_depth`: 2, 3, 4, 5, 7, 10, and unrestricted.
- `min_samples_leaf`: 5, 10, 20, and 40.

The final selected configuration used **maximum depth 2** and
**minimum leaf size 10**, with a mean cross-validation RMSE of
**4,670.91 minutes**.

The selected pipeline was refit on the full training set and evaluated
on the same test observations as the baseline.

| Model | Test RMSE (minutes) | Test MAE (minutes) |
|---|---:|---:|
| Baseline decision tree | 6,826.67 | 2,544.82 |
| Final decision tree | 6,790.48 | 2,567.49 |

The final model reduced test RMSE by **36.18 minutes (0.53%)**, though MAE increased by **22.68 minutes**, showing that the improvement
was limited to the primary metric. Since test results informed
earlier revisions, this improvement should be interpreted cautiously.

## Fairness Analysis

For the fairness analysis, I used the following groups and metric:

- **Group X:** Severe-weather outages.  
- **Group Y:** Outages from all other causes.  
- **Evaluation metric:** RMSE in minutes.

**Null hypothesis:** The model performs equally well across the
two groups, and any observed RMSE difference is due to chance.

**Alternative hypothesis:** The model's RMSE differs between
the two groups.

**Test statistic:** The absolute difference in group RMSE.  

Group X had an RMSE of 6,395.74 minutes, compared with 7,149.96
minutes for Group Y. The absolute difference was 754.22 minutes.

Using 10,000 permutations, the resulting **p-value was 1.0**, meaning that I failed to reject the null hypothesis with a significance level of 0.05. There is insufficient evidence of an RMSE disparity between these groups, but this does not prove that their prediction performance is equal.