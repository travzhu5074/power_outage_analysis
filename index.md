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



## Assessment of Missingness
## Hypothesis Testing
## Framing a Prediction Problem
## Baseline Model
## Final Model
## Fairness Analysis