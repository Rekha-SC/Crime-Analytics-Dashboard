# Crime Analytics Dashboard | Power BI

A 3-page interactive Power BI report on 2,500 crime records from 13 European countries, covering September 2021 to early November 2023. It shows where and when crimes happen, and which crime types are hardest to resolve.

**Tools:** Power BI Desktop, Power Query, DAX

## Key findings

- **Resolution:** 70.0% of crimes were resolved. Theft from a Person has the highest rate (75.4%) and Robbery and Mugging the lowest (64.4%).
- **Time of day:** Crime peaks at 11 PM (264 crimes) and is lowest at 11 AM (36). About 39% of crimes happen between 10 PM and 3 AM.
- **Crime type:** Violence and Sexual Offences is the largest category, with 959 crimes and 2,833 people involved.
- **Location:** Austria has the most records (879), followed by Finland (331) and the United Kingdom (219).

## Dashboard pages

### 1. Overview and geographic distribution
KPI cards, a map of crimes by country and a year slicer.

![Overview page](screenshots/overview.png)

### 2. Crime trends
Crimes by year, month and hour of day.

![Crime trends page](screenshots/trends.png)

### 3. Crime categories and resolution
A treemap of crimes by type and a table of resolution rates.

![Resolution page](screenshots/resolution.png)

## How it was built

1. **Power Query:** set data types, split the date-time column to get the crime time, and removed columns that were not needed.
2. **Data model:** linked the crime records table to a crime types lookup table (many-to-one).
3. **DAX:** added Crime Hour and Crime Year columns, and these measures:

```dax
Total Crimes = COUNT(Crime_Data[Crime ID])

Total People Involved = SUM(Crime_Data[People Involved])

Resolution Rate =
DIVIDE(
    CALCULATE([Total Crimes], Crime_Data[Resolved] = 1),
    [Total Crimes],
    0
)
```

## Data limitations

- 2022 is the only full year. The data starts in September 2021 and ends in early November 2023, so yearly totals are not directly comparable.
- September and October appear in three years, while the other months appear in two or have only a few days in 2023. The higher October and Quarter 4 totals mainly reflect this and do not prove a seasonal pattern.
- Counts are not adjusted for population, so they do not show which country is least safe.

## Data

Practice dataset from my course, in the `data` folder: `Crimes_Data.xlsx` (2,500 records) and `Crime_Types.xlsx` (12 crime types).

## Author

Rekha S C | [LinkedIn](https://www.linkedin.com/in/rekha-s-c-406084388/) | [GitHub](https://github.com/Rekha-SC) | [Medium](https://medium.com/@rekharaju1016)
