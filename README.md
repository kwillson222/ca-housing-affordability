# Regional Differences in California Housing Affordability 

## Overview
As a Californian who hopes to own a home someday, I wanted to know where in the state buying one is most within reach. To that end, this project explores single-family home prices compared with wages across eight regions in California. Using 2023-2025 wage data from the Quarterly Census of Employment and Wages (QCEW), population data from the U.S. Census Bureau, and housing price data from the California Association of Realtors (CAR), a price-to-wage ratio was calculated for each region, providing a means to compare the approximate number of years it takes to own a home.

## Key Findings
It takes the typical Californian approximately 10 years or more to own a home, assuming no taxes or other expenses. This holds true for California's largest metropolitan areas (LA Metro, San Diego, and the San Francisco Bay Area). The most affordable of these is the San Francisco Bay Area: though its average house prices are roughly a third higher than those of the next-most expensive area, it also has the highest wages of all regions. The Central Coast is the second-most expensive region, but its average wages are the fourth lowest, giving it the highest price-to-wage ratio of all regions by a wide margin. Rural areas of California, such as the Far North, Central Valley, and Sacramento Area, have relatively lower wages but significantly more affordable housing, giving them the lowest price-to-wage ratios.

The average yearly wage increase among all regions is largely consistent at $2,000-$3,000 per year, except for the S.F. Bay Area, which shows an increase of around $11,000. The average yearly house price shows a split between the most affordable regions and the least: the four most affordable regions show a yearly change between $6,500 and $13,700, and this range rises sharply for the four least affordable regions to between $43,000 and $61,000.

Data sourced from the Quarterly Census of Employment and Wages (QCEW) 2023-2025, [available for download on California Open Data.](https://data.ca.gov/@california-employment-development-department/quarterly-census-of-employment-and-wages/r/119eef38-3b59-499f-8f7c-9bea4768469d)


## Data sources (with links)

[California Open Data - Quarterly Census of Employment and Wages 2023-2025](https://publish.data.ca.gov/api/3/action/datastore_search?resource_id=119eef38-3b59-499f-8f7c-9bea4768469d)<br>
[(CSV Download)](https://data.ca.gov/@california-employment-development-department/quarterly-census-of-employment-and-wages/r/119eef38-3b59-499f-8f7c-9bea4768469d)
  
[California Association of Realtors - Median Prices of Single-Family Homes](https://carorg.sharepoint.com/:x:/s/CAR-RE-PublicProducts/EQr6lTtx5_hCmRawI-XHBkoBt0otrc47S8XAem4f8UAMrw?e=thXabK)

[U.S. Census Bureau - County Population Totals and Components of Change: 2020-2025](https://www.census.gov/data/tables/time-series/demo/popest/2020s-counties-total.html)

## Method
### Wage Data
The QCEW 2023-2025 provides data across all industries, including average weekly wages, number of establishments, and number of employees by year, county, and industry. The raw data is broken up quarterly, but was aggregated to yearly for this project. Level 6 data 

### Housing Data
The regions were based on those established by the California Association of Realtors (CAR) but were modified for more granular insights. For instance, CAR's LA Metro area overlaps with the Inland Empire, so the two were separated due to likely differences, corroborated by the data. 


### Population Data
The U.S. Census Bureau provided population data by county, which was filtered to include only 2023-2025 data, and then aggregated by region.

### Calculations


County and region wages use the all-industry "Total Covered" rows, because the level 6 detail leaves out withheld data. Level 6 is used only for the industry breakdown.
Regional wages are weighted by employment.
Regional prices are weighted by population and described as an estimate, since county medians can't be combined into a true regional median.
Monthly prices are averaged to a yearly figure.
Ratio = regional price divided by average yearly wage.

Limitations

Average wages, not medians. Median household income would be the better measure of typical affordability.
One person's pay against a home price, ignoring taxes and other expenses.
Five small counties have no price data and are shown as Unassigned.

Repository contents

The dashboard uses only data/clean/regions.csv.
The other cleaned files, including wages.csv, are included for reference.
The housing and population raw files are included.
The raw QCEW file is excluded because of its size.

Running it

wages_script.ipynb filters data into annual, private industries at NAICS Level 4 or Level 6. (More specificity at higher NAICS levels.)


Data can optionally be loaded directly from the API. To load from the API, comment "df = pd.read_csv('data/raw/qcew-2023-2025q4.csv')" in the first cell and remove the ''' '''; surrounding the contents of the second cell.

The notebook uses the local QCEW CSV if present and otherwise downloads it from the API. Say that the API returns the current dataset, which may differ from the snapshot the dashboard was built on.
Rerunning overwrites the files in data/clean/.
The Power BI source path is fixed to your machine. Tell people to update it under Data source settings > Change Source after cloning.
Required Python libraries.

Notes

The regional map image was made once from Census county boundaries and isn't part of the pipeline.
Update the repo name and clone instructions if you renamed it.
