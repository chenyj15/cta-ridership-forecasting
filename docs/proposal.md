# Project Proposal

- **Course:** ADSP 31006 IP02 — Time Series Analysis and Forecasting (University of Chicago)
- **Group members:** Ginger Zhou, Lin Xi, Vicky Chen, Lucy Lu
- **Project title:** Time Series Analysis and Forecasting of CTA Daily Boarding Totals

## Proposal

This project analyzes the "CTA - Ridership - Daily Boarding Totals" dataset, which is a daily time series recording Chicago Transit Authority (CTA) ridership from January 2001 to November 2025. It contains 9,069 observations across 5 variables: date, day type (6,332 Weekdays, 1,292 Saturdays, and 1,445 Sundays/Holidays), and ridership counts for bus and rail. The data reflects a long-term urban transit history, with total daily rides averaging 1.2 million and peaking at 2.05 million.

Public transit usage has become increasingly volatile due to shifting remote work trends and the long-term impact of the COVID-19. Traditional scheduling often fails to align with new commuting realities, leading to resource waste or overcrowding. This project aims to analyze historical trends and seasonal patterns to forecast future ridership, providing data-driven recommendations to assist the Chicago Transit Authority in resource allocation and infrastructure planning.

**Dataset:** <https://data.cityofchicago.org/Transportation/CTA-Ridership-Daily-Boarding-Totals/6iiy-9s97/about_data>

## Data cleaning summary

1. **Date formatting:** converted `service_date` into datetime objects to ensure chronological order for time series analysis.
2. **Numeric conversion:** removed commas from `bus`, `rail_boardings`, and `total_rides` and converted them to integers.
3. **Categorization:** mapped the raw `day_type` codes to descriptive labels:
   - **W** → Weekday
   - **A** → Saturday
   - **U** → Sunday/Holiday
4. **Sorting:** sorted the dataset chronologically by `service_date`.

The cleaned dataset contains 9,100 observations from January 1, 2001 to November 2025.
