# Predicting Major Power Outage Duration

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

<iframe src="assets/missingness-cause.html" width="100%" height="550" frameborder="0" title="Permutation test of duration missingness and outage cause"></iframe>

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

<iframe src="assets/hypothesis-test.html" width="100%" height="550" frameborder="0" title="Permutation test comparing severe-weather and other outage durations"></iframe>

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
## Baseline Model
## Final Model
## Fairness Analysis