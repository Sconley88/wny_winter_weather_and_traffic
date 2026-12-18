# wny_winter_weather_and_traffic

**Status: In progress — data collection & SQL cleaning**

Looking at the effect of WNY winter weather on travel to see how much the snow affects daily commutes.

**Questions:**
1. What is the average snowfall in inches for the last 10 years?
2. What months produce the most snow?
3. Were there any outliers where snowfall was more than usual?
4. How was traffic affected by the snowfall?
5. What months had traffic come to a complete halt? If not a complete halt, how was traffic affected?

## Sources
* **Weather Data:** NOAA National Centers for Environmental Information (NCEI) — Global Historical Climatology Network Daily (GHCND) (`https://www.ncei.noaa.gov/`)
  * **Date Range:** 2015-01-01 to 2025-12-31 (11 calendar years)
  * **Stations Used:**
    * `USW00014733` — Buffalo Niagara International Airport (baseline)
    * `US1NYER0102` — Cheektowaga 2.7 NE
    * `US1NYER0098` — Amherst 5.4 NNE
    * `US1NYER0104` — Williamsville 2.2 NNW
    * `US1NYER0075` — Elma Center 0.7 SE
    * `USC00304564` — Lake View 1 NE
