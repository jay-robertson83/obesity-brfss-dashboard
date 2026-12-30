# Physical inactivity and obesity across the United States

Where, and among whom, is physical inactivity highest in the U.S., and does it track with obesity? This interactive Tableau dashboard explores the question using CDC survey data.

[![Dashboard with a state map, a bar chart by age and a scatter plot](dashboard.png)](https://public.tableau.com/views/NutritionPhysicalActivityandObesity_17944232252610/Dashboard1)

**[Open the interactive dashboard](https://public.tableau.com/views/NutritionPhysicalActivityandObesity_17944232252610/Dashboard1)**

## What I found

- **Inactivity varies widely by state.** In 2025, the share of adults with no leisure-time physical activity ranged from 13.0% in Washington, DC to 29.3% in West Virginia. The national figure was 22.3%.
- **States with more inactivity tend to have more obesity** (r = 0.71 across 47 states and DC, 2025). Obesity ranged from 24.2% in DC to 39.7% in Alabama.
- **Income and education gaps are large.** In 2023, 19.8% of adults earning under $15,000 met both the aerobic and muscle-strengthening guidelines, compared with 32.8% of those earning $75,000 or more. By education, it was 18.1% of adults without a high school diploma and 35.6% of college graduates.

## How to use it

- Pick a year to update the map and scatter plot.
- Click a state to see its breakdown in the bar chart. Click it again for national figures.
- Switch the breakdown between age, education, income, sex and race/ethnicity.

## Data

[Nutrition, Physical Activity, and Obesity: Behavioral Risk Factor Surveillance System](https://data.cdc.gov/Nutrition-Physical-Activity-and-Obesity/Nutrition-Physical-Activity-and-Obesity-Behavioral/hn4x-zwk7), Centers for Disease Control and Prevention. Covers 2011 to 2025. Accessed November 2026 under the Open Database License (ODbL).

The values are the CDC's published, survey-weighted estimates. I did not recalculate them.

## Limitations

- **The data are self-reported.** People tend to overstate activity and understate weight.
- **The scatter plot compares states, not people.** It does not show that inactive individuals are more likely to have obesity, or that one causes the other.
- **Some data are missing.** California, Mississippi and Nevada have no 2025 estimates.
- **Years differ between charts.** The question about meeting both guidelines is not asked every year, so the bar chart uses 2023, the most recent year available.

## Files

| File | What it is |
|---|---|
| `Nutrition, Physical Activity, and Obesity.twbx` | Tableau workbook with the data included |
| `dashboard.png` | Screenshot of the dashboard |

## Credits

Created by Jay Robertson for Health Systems 412 at Northern Arizona University, Fall 2026. Built with Tableau Public.
