# Google Maps Scraper

> Extract business listings, reviews, ratings, and contact info from Google Maps at scale

[![Try on Apify](https://img.shields.io/badge/Try_on-Apify_Store-00C853?style=for-the-badge)](https://apify.com/thirdwatch)
[![Website](https://img.shields.io/badge/Website-thirdwatch.dev-000?style=for-the-badge)](https://thirdwatch.dev)

## What it does

Scrapes Google Maps for business listings including names, addresses, phone numbers, websites, ratings, review counts, opening hours, and categories. Supports any location and business type search. Essential for lead generation and local business data.

## Output fields

| Field | Type | Description |
|-------|------|-------------|
| name | String | Business name |
| address | String | Full street address |
| phone | String | Phone number |
| website | String | Business website URL |
| rating | Number | Google rating (1-5) |
| reviewCount | Number | Total number of reviews |
| category | String | Business category |
| openingHours | Object | Weekly opening hours |
| latitude | Number | GPS latitude |
| longitude | Number | GPS longitude |
| placeId | String | Google Place ID |
| url | String | Google Maps URL |

## Input parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| queries | Array | Search terms (e.g., "restaurants in NYC") |
| location | String | City, area, or coordinates |
| maxResults | Number | Maximum results per query |
| zoom | Number | Map zoom level for precision |

## Example output

```json
{
  "name": "Joe's Pizza",
  "address": "7 Carmine St, New York, NY 10014",
  "phone": "+1-212-366-1182",
  "website": "https://joespizzanyc.com",
  "rating": 4.5,
  "reviewCount": 8432,
  "category": "Pizza restaurant",
  "openingHours": {
    "monday": "10:00 AM - 2:00 AM",
    "tuesday": "10:00 AM - 2:00 AM"
  },
  "latitude": 40.7305,
  "longitude": -74.0023,
  "placeId": "ChIJhz8mADZZwokR...",
  "url": "https://maps.google.com/?cid=..."
}
```

## Pricing

| Plan | Price |
|------|-------|
| Pay per result | $0.002/result |
| Free tier | Available on Apify |

## Use cases

- Local business lead generation and prospecting
- Market research and competitive analysis by location
- Real estate area analysis and amenity mapping
- Sales territory planning and coverage optimization
- Business directory and listing aggregation

## Getting started

1. Go to the [Apify Store](https://apify.com/thirdwatch)
2. Find the **Google Maps Scraper**
3. Enter business type and location
4. Run and download results as JSON, CSV, or Excel

## Related scrapers by Thirdwatch

- [JustDial Scraper](https://github.com/thirdwatch-dev/justdial-scraper) -- India business listings
- [Trustpilot Scraper](https://github.com/thirdwatch-dev/trustpilot-scraper) -- Business reviews
- [Amazon Scraper](https://github.com/thirdwatch-dev/amazon-scraper) -- Product data
- [Craigslist Scraper](https://github.com/thirdwatch-dev/craigslist-scraper) -- Classifieds
- [IndiaMart Scraper](https://github.com/thirdwatch-dev/indiamart-scraper) -- B2B suppliers

## About Thirdwatch

[Thirdwatch](https://thirdwatch.dev) builds production-ready web scraping APIs. 18 scrapers for jobs, e-commerce, reviews, social media, and business data.

## License

MIT
