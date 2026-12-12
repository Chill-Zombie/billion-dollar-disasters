# A disaster count can hide the most expensive year

I wanted to find out if the years with the most billion-dollar disasters were also the years that cost the most. I was also interested in which types of disasters made up most of the list and whether those same types accounted for most of the damage. To look into both questions, I used NOAA’s list of 403 U.S. weather and climate disasters from 1980 through 2024. Each event reached a billion dollars in estimated damage, and the amounts in the file are given in 2024 dollars. [NOAA event records archived by Gov Glance](https://archive.govglance.org/data/billion-dollar-disasters)

One thing I had to decide was where to count an event that lasted into the next year. I used the date the event started. For example, the California flooding that went into March 2023 started in December 2022, so I put it under 2022. That’s why I counted 27 events in 2023 where NOAA reported 28. [NOAA’s 2024 review](https://www.climate.gov/news-features/blogs/beyond-data/2024-active-year-us-billion-dollar-weather-and-climate-disasters)

## Comparing years with the same count

![Scatterplot of 45 years. The 2017 point sits highest at $395.9 billion and 19 events. The points for 2023 and 2024 both sit at 27 events, with 2024 about twice as high in cost.](images/events-and-damage-by-year.png)

I started with 2023 and 2024 because they both had 27 events. You can see that in the chart where the two dots line up above the same number of events. The ones that started in 2023 caused about $90.5 billion in damage, while those in 2024 caused $182.7 billion. Since the counts were the same, that also means the cost per event was about twice as high in 2024.

The year that ended up costing the most was 2017. It had 19 events and came to about $395.9 billion. Seeing 2017 at the top of the chart made me want to find out what those 19 events had in common, if anything.

## Comparing the types of disasters

![Paired bars compare each disaster type’s share of events and damage. Severe storms made up 50.4% of events and 17.6% of damage. Tropical cyclones made up 16.6% of events and 52.9% of damage.](images/event-and-damage-shares.png)

I used percentages here so I could compare the event counts and the costs on the same scale. The blue bar for severe storms is the longest because they made up 203 of the 403 events. This category includes events like hailstorms and tornado outbreaks. The orange bar for severe storms is quite a bit shorter because they accounted for under a fifth of the damage. Then there are tropical cyclones, which include hurricanes and tropical storms. They made up about one in six of the events and accounted for just over half the damage.

I checked the medians because a few especially expensive hurricanes can have a big effect on the average. Within this list, the median tropical cyclone cost about 6.9 billion dollars and the median severe storm cost about 1.9 billion dollars. That comparison gives me a better idea of how expensive an event in the middle of each group was. [NOAA’s explanation of disaster categories and costs](https://www.ncei.noaa.gov/news/calculating-cost-weather-and-climate-disasters)

## Looking closer at 2017

![Horizontal bars show Hurricane Harvey at $160.0 billion, Maria at $115.2 billion, Irma at $64.0 billion and the other 16 events combined at $56.7 billion.](images/2017-hurricane-costs.png)

When I sorted the 2017 events by cost, Harvey, Maria and Irma were the first three. Together they add up to 339.2 billion dollars, which is about 86% of the damage for that year. I put the other 16 events into one bar to see how the rest of the year compared. Even the smallest of the three hurricane bars is longer than the bar for all 16 other events.

I was curious how much those hurricanes influenced the result for the full period. After I took them out, the share of damage from tropical cyclones fell from 52.9% to 46.7%. Tropical cyclones still had the highest total, even after removing three of their most expensive events.

One thing I’d want to look at further is how these costs were spread across the places affected. The total damage helps explain why 2017 stands out in the archive. It gives me less information about what it took a family to recover or what happened after a flood that fell below the cutoff. Those are questions I’d want to keep in mind any time I see a year described by how many disasters it had. [How NOAA estimates losses](https://www.ncei.noaa.gov/news/calculating-cost-weather-and-climate-disasters)

[Methodology](methodology.md) · [Analysis notebook](analysis.ipynb) · [Source CSV](data/billion-dollar-disasters.csv)
