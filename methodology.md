# Methodology

## Data Source(s)

- The file I worked with came from Gov Glance’s archive of NOAA records. It includes information about each U.S. billion-dollar weather or climate disaster in the list from 1980 through 2024. The archive also identifies the original NOAA file. [Archive page](https://archive.govglance.org/data/billion-dollar-disasters), [CSV download](https://archive.govglance.org/datasets/billion-dollar-disasters.csv), [copy in this repository](data/billion-dollar-disasters.csv)
- I went to NOAA’s 2024 review to confirm the costs were in 2024 dollars. Additionally, I wanted to check the number NOAA reported for 2023 and see what was included in the damage estimates. [NOAA’s 2024 review](https://www.climate.gov/news-features/blogs/beyond-data/2024-active-year-us-billion-dollar-weather-and-climate-disasters), [NOAA’s explanation of its estimates](https://www.ncei.noaa.gov/news/calculating-cost-weather-and-climate-disasters)
- The Markup’s investigation into internet deals gave me an example of how to lay out the choices behind an analysis so someone else can follow what I did. [How We Uncovered Disparities in Internet Deals](https://themarkup.org/show-your-work/2022/10/19/how-we-uncovered-disparities-in-internet-deals)

## Data Preparation/Cleaning

- I started with the first few lines of the CSV. The first two explained the years covered and the cost units, so I skipped those and started reading at the third line, where the column names were. After this I had 403 rows of events and seven columns.
- I renamed a few columns so I could work with shorter names in the notebook. `Name` became `event`, `Disaster` became `type`, `Begin Date` and `End Date` became `start_date` and `end_date`, and `CPI-Adjusted Cost` became `cost_millions`.
- The dates were stored as eight-digit numbers. I converted `start_date` and `end_date` to dates, then used the starting date to make a `year` column. Checking the dates also showed me that four events lasted into a second calendar year. All the end dates were on or after their start dates.
- I needed the costs in billions to make the charts easier to read, so I divided `cost_millions` by 1,000 and called the new column `cost_billions`. NOAA had already adjusted that cost column for inflation. I left `Unadjusted Cost` and `Deaths` as they were.
- In the yearly table, I added a row for 1987 with zeros for the events and cost. There weren’t any entries in the file for that year, and I wanted it to still show up in the chart.
- I checked for missing values in the seven original columns and for rows that were exactly the same. There were zero of either. Three names were used more than once, but they had different dates, so I kept those rows. For the one comparison where I wanted to see what happened without Harvey, Maria and Irma, I left out those three rows temporarily.

## Assumptions

- I treated each row as a single event and kept the type NOAA listed. For example, if NOAA grouped several severe storms into one entry, that entire entry added one event to my count.
- I decided to count the entire cost in the year the event started. California had flooding that began in December 2022 and lasted into March 2023. The start date puts that whole event in 2022 for my comparison.
- To compare frequency and damage for each category, I worked out two percentages. I divided its count by the total number of events and its cost by the total cost. In both cases I used the same 403 records for the totals.
- I worked with estimates in billions of 2024 dollars. I rounded the numbers for the tables and article after doing the calculations.

## Limitations

- One limitation is the cutoff NOAA uses. An event has to reach a billion dollars in inflation-adjusted damage, so even a disaster that is costly for the people affected can fall below the cutoff. I can compare how many events made this list, but I would need a broader dataset to say how often severe weather of all sizes happened.
- Another concern is what counts as one event and which year it belongs to. A drought that lasts months counts once, just as a short storm does. The way I handled start dates also affects comparisons between years. I count 27 events starting in 2023, while NOAA reported 28 for that year.
- The amounts in the file are estimates of direct economic costs, which include uninsured losses where NOAA can estimate them. I can use that information to compare costs across events, but it gives me limited information about what a family has to deal with after losing their home. [NOAA’s cost methodology](https://www.ncei.noaa.gov/news/calculating-cost-weather-and-climate-disasters)
- There are also reasons for differences in cost that I can’t sort out with these records alone. A storm could hit a place with more buildings in its path or with buildings that are easier to damage. I’d need information on the property affected to look into that properly. NOAA can also revise earlier estimates as more information becomes available. [NOAA’s discussion of exposure and vulnerability](https://www.climate.gov/news-features/blogs/beyond-data/2024-active-year-us-billion-dollar-weather-and-climate-disasters)
