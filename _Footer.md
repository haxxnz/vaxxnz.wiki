# Scraper jobs architecture

![Scraper job architecture](https://i.imgur.com/gE4jE7H.png)

We have 3 scraper jobs:
- fetching `uniqLocations.json` (all bookable vaccination sites from MOH)
- fetching `availability/*.json` (slots data for vaccination sites from MOH)
- fetching `healthpointLocations.json` (walk-ins and drive-thru vaccination sites)