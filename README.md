# EuroEstates: European Property Market Dashboard

A 3-page Power BI dashboard about **5,000 property listings in 10 European countries**. I built it for FP20 Analytics Challenge 36.

**[Open the live dashboard](https://app.powerbi.com/view?r=eyJrIjoiNDBiNDY5MDItMjZhMi00N2EzLTk5ZWYtZmRlMTI0MDIyMjg1IiwidCI6ImNjMmRjNWY0LWMwYzgtNGNiZS05NGUzLWRiMDNmYjEwYTVhMiJ9)** (the first load can take up to a minute)

![Portfolio page](Snap%20Shots/1.png)

## The question

A property company has thousands of listings. Which prices are normal, which amenities go with higher prices, and which listings stay too long on the market?

## What the data shows

- **The average price is misleading.** The average sale price is EUR 1.05M, but the median is EUR 646K. A few very expensive properties pull the average up. Rent shows the same: EUR 3,660 average, EUR 2,432 median.
- **Sales lead the portfolio.** 2,955 listings are for sale (59%) and 2,045 are for rent (41%).
- **Listings move slowly.** The median listing stays 166 days on the market.

## Pages

| Page | What you can do |
|---|---|
| Portfolio | See the whole portfolio at a glance |
| Pricing | Compare median and average prices by country, bedrooms, and amenities |
| Details | Search one property and see its price, energy rating, and days on market |

![Pricing page](Snap%20Shots/2.png)
![Details page](Snap%20Shots/3.png)

## How I built it

- **Model:** a star schema with 4 tables.
- **Power Query:** I cleaned the data and fixed duplicated rows that came from a Cartesian join.
- **DAX:** KPIs for prices, days on market, and amenities, with SVG badges in the details table.

## Limits

The challenge data has one city for each country, so a country result is really a city result. The data shows links between amenities and price. It does not prove that an amenity causes a higher price.

## Files

| Folder | Content |
|---|---|
| `DashBoard` | The Power BI file (`Dashboard.pbix`) |
| `RawData` | The dataset (`EU_Real_Estate_Dataset.xlsx`) |
| `Project Documentation` | The challenge brief |
| `Snap Shots` | Screenshots |

To open it, download `DashBoard/Dashboard.pbix` and use Power BI Desktop.

**Author:** Shehab El-Batanouny · [LinkedIn](https://www.linkedin.com/in/shehapelbatanouny)
