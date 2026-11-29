# Airbnb Bangalore Analytics

An interactive Power BI report for exploring Airbnb listings, pricing, booking patterns, and guest experience in Bangalore.

## Dashboard previews

### Executive overview

![Executive overview showing listing KPIs, revenue and occupancy trends, and room-type comparisons](docs/images/executive-overview.png)

### Guest experience

![Guest experience page showing review activity, ratings, and guest-favorite listings](docs/images/guest-experience.png)

### Report home

![Airbnb Market Intelligence home page with navigation to the seven analysis sections](docs/images/report-home.png)

## What the report covers

- **Executive Overview** summarizes the market.
- **Pricing & Revenue Analytics**, **Occupancy & Booking**, and **Booking** explore rates and booking activity.
- **Guest Experience**, **Host Performance**, and **Property** break down reviews, hosts, and listing characteristics.

## Open the report

Download [airbnb.pbix](Powerbi%20Dashboard/airbnb.pbix) and open it in Power BI Desktop. The report uses Power Query for data preparation and DAX for calculations. To refresh it on another computer, point the Power Query sources to your local copies of the CSVs in [Data](Data/).

## Data files

| Input | Files |
| --- | --- |
| Original and prepared listings | [LSITING.csv](Data/LSITING.csv), [updated listing.csv](Data/updated%20listing.csv) |
| Availability and booking calendars | [past calender.csv](Data/past%20calender.csv), [future calender.csv](Data/future%20calender.csv) |
| Guest reviews | [review.csv](Data/review.csv) |
